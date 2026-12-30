# SkyWalking 11.1.0 部署与使用指南

Apache SkyWalking 是一个开源的可观测性平台（APM），专为微服务、云原生和容器化架构设计，支持分布式追踪、指标聚合、服务拓扑、日志关联与性能剖析。

---

## 一、整体架构

| 组件 | 职责 | 关键技术 |
|------|------|----------|
| Agent（探针） | 部署在应用侧，采集 Trace、Metrics、Log 数据 | 基于 ByteBuddy 字节码增强，无侵入 |
| OAP Server | 接收、分析、聚合数据，提供查询接口 | 流式计算 + OAL 分析语言 |
| Storage | 持久化存储 | 支持 ES、MySQL、TiDB、H2、BanyanDB |
| UI | 可视化展示 | 基于 GraphQL 查询，展示拓扑图、链路、指标 |

**数据流向：**

```text
Agent --(gRPC 11800)--> OAP Server --(存储)--> BanyanDB --(查询)--> Horizon UI / CLI
```

**核心原理简述：**

1. **Agent 无侵入采集**：通过 `-javaagent` 挂载，利用 ByteBuddy 在类加载时修改字节码，自动生成 EntrySpan / LocalSpan / ExitSpan。
2. **OAP 流式分析**：OAL（Observability Analysis Language）实时处理原始 Trace，聚合服务、实例、端点的吞吐量、延迟等指标，并自动构建服务拓扑。
3. **BanyanDB 专用存储**：针对 Trace 和 Metric 优化，采用列式 TSDB + 倒排索引；Trace 按 `trace_id` 分组排序，提升完整链路查询性能。
4. **展示查询**：Horizon UI 或 CLI/API 通过 GraphQL 查询 OAP，展示拓扑、链路、指标与日志。

---

## 二、组件与版本说明

下载地址：<https://skywalking.apache.org/downloads/>

| 组件名称 | 核心定位 / 版本 | 作用说明 | 是否必须 |
|----------|----------------|----------|----------|
| `skywalking-apm` | OAP Server / 11.1.0 | 监控体系中枢，接收 Agent 数据，流式分析、指标聚合、告警计算、提供 GraphQL 查询接口 | 必须 |
| `skywalking-java-agent` | 无侵入探针 / 9.8.0 | 通过 `-javaagent` 挂载业务进程，采集链路、JVM 指标并上报 OAP | 必须 |
| `skywalking-banyandb` | 存储数据库 / 0.11.2 | 持久化 Trace、Metrics、Log 数据，支持高吞吐写入和 TTL 自动清理 | 必须 |
| `skywalking-horizon-ui` | Web UI / 1.1.0 | 独立前端，展示拓扑图、链路瀑布图、仪表盘 | 必须（需要界面时） |
| `skywalking-cli` | 命令行工具 `swctl` / 0.16.0 | 终端或脚本查询服务、链路，管理性能剖析任务 | 可选 |
| `argon2` | 密码哈希工具 | 为 Horizon UI 生成 `passwordHash`，保障登录凭证安全 | 可选（生成密码时） |

**默认端口参考：**

| 服务 | 端口 | 说明 |
|------|------|------|
| BanyanDB | `17912` | gRPC 端口（OAP 连接使用） |
| BanyanDB | `17913` | Liaison HTTP 端口 |
| OAP Server | `11800` | Agent gRPC 上报端口 |
| OAP Server | `12800` | GraphQL / HTTP 查询端口 |
| Horizon UI | `8081` | 前端访问端口（以实际配置为准） |

---

## 三、安装并启动 BanyanDB

> 建议将 BanyanDB 部署在 Ubuntu/Linux 服务器。

### 1. 解压安装包

```bash
tar -zxvf skywalking-banyandb-0.11.2-banyand.tgz
```

### 2. 启动 BanyanDB

```bash
cd skywalking-banyandb-0.11.2-banyand/bin
./banyand-server-static-linux-amd64 standalone
```

启动成功后，日志中会出现：

```text
Listening to :17912
Start liaison http server :17913
```

说明 BanyanDB 已成功运行，保持该终端窗口开启（生产环境建议使用 systemd / Docker / nohup 托管）。

---

## 四、配置并启动 OAP Server

### 1. 修改 BanyanDB 连接配置

进入解压后的 `apache-skywalking-apm-bin` 目录，编辑 `config/bydb.yaml`：

```yaml
global:
  # 替换为 BanyanDB 所在机器的实际 IP
  targets: ${SW_STORAGE_BANYANDB_TARGETS:192.168.x.x:17912}
```

> 说明：从 SkyWalking 10.2.0 开始，BanyanDB 的连接配置从 `application.yml` 分离到了独立的 `bydb.yaml`，只需修改此文件。

### 2. 启动 OAP 与 UI

- **Linux：**

```bash
bin/startup.sh
```

- **Windows：**

```bat
bin\startup.bat
```

Windows 启动相对较慢。启动后检查 OAP 日志，若没有 BanyanDB 连接错误，即表示 OAP 已成功连接 BanyanDB。

---

## 五、接入 Java Agent 与日志 Tid 配置

### 1. 引入日志工具包依赖

为了让日志中正确打印 SkyWalking TraceId（`tid`），需要在业务项目的 `pom.xml` 中引入对应日志框架的工具包，版本建议与 Agent 版本保持一致（如 `9.8.0` 或 `11.1.0`）。

**Logback：**

```xml
<dependency>
  <groupId>org.apache.skywalking</groupId>
  <artifactId>apm-toolkit-logback-1.x</artifactId>
  <version>9.8.0</version>
</dependency>
```

**Log4j2：**

```xml
<dependency>
  <groupId>org.apache.skywalking</groupId>
  <artifactId>apm-toolkit-log4j-2.x</artifactId>
  <version>9.8.0</version>
</dependency>
```

### 2. 修改 `logback-spring.xml`

#### 方式一：使用 SkyWalking 专用 Layout

```xml
<configuration>
  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
      <layout class="org.apache.skywalking.apm.toolkit.log.logback.v1.x.TraceIdPatternLogbackLayout">
        <!-- 注意使用 %tid，而不是 %X{traceId} -->
        <pattern>[%-5level] [%date{yyyy-MM-dd HH:mm:ss}] [%tid] %logger{96} [%line] - %msg%n</pattern>
      </layout>
      <charset>UTF-8</charset>
    </encoder>
  </appender>
</configuration>
```

#### 方式二：注册转换器并继续使用原 Encoder

```xml
<configuration>
  <!-- 注册 tid 转换器 -->
  <conversionRule conversionWord="tid"
      converterClass="org.apache.skywalking.apm.toolkit.log.logback.v1.x.LogbackPatternConverter"/>

  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level [%tid] %logger{36} - %msg%n</pattern>
    </encoder>
  </appender>
</configuration>
```

> 注意：不要使用 `%X{traceId}`，应使用 `%tid`。

### 3. 启动业务 Jar（挂载 Java Agent）

Agent 连接的是 **OAP Server**，而不是 BanyanDB。OAP 的 gRPC 端口默认是 `11800`。

**Linux 示例：**

```bash
java -javaagent:/path/to/skywalking-agent/skywalking-agent.jar \
  -Dskywalking.agent.service_name=your-service-name \
  -Dskywalking.collector.backend_service=192.168.x.x:11800 \
  -jar your-app.jar
```

**Windows 示例：**

```bat
java -javaagent:D:\skywalking\apache-skywalking-java-agent-9.8.0\skywalking-agent\skywalking-agent.jar ^
  -Dskywalking.agent.service_name=zgb-service ^
  -Dskywalking.collector.backend_service=192.168.x.x:11800 ^
  -jar zgb-phm-1.0-SNAPSHOT.jar
```

> 若 OAP 与业务进程在同一台 Windows 机器上，`backend_service` 可填 `127.0.0.1:11800`。  
> 注意：Windows 下可能遇到 Jar 包加载问题，导致 `logback-spring.xml` 中配置的 `tid` 显示为 `N/A`。建议在 Ubuntu/Linux 环境运行，或确认 Agent、Toolkit、依赖版本一致。

---

## 六、安装并启动 Horizon UI

> 建议部署在 Ubuntu 22 环境。

### 1. 解压 UI 安装包

```bash
tar -zxvf apache-skywalking-horizon-ui-1.1.0-bin.tar.gz
cd apache-skywalking-horizon-ui-1.1.0-bin
```

### 2. 安装 Node.js（需要 Node 24）

使用 NodeSource 仓库安装：

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
```

验证：

```bash
node -v
npm -v
```

### 3. 生成 `passwordHash`

#### 方式一：在线生成

访问 <https://argon2.online/> 生成 Argon2 哈希。

#### 方式二：命令行生成

```bash
mkdir horizon-hash-tool
cd horizon-hash-tool
npm install argon2

node -e "const argon2 = require('argon2'); argon2.hash('123456', { type: argon2.argon2id, memoryCost: 65536, timeCost: 3, parallelism: 4 }).then(console.log)"
```

将输出中的 `123456` 替换为你自己的密码。

### 4. 修改 `horizon.yaml`

#### 配置登录用户

```yaml
auth:
  backend: local
  local:
    users:
      - username: admin
        passwordHash: "${argon2id\$v=19\$m=65536,t=3,p=4\$你生成的哈希值...}"
        roles: [admin]
```

> 注意 YAML 中 `$` 的转义，保持与文档/模板一致。

#### 允许其他机器访问 UI

```yaml
server:
  host: "${HORIZON_SERVER_HOST:0.0.0.0}"
```

> SkyWalking >= 10.2.0 有独立 UI 服务，前端端口以 `horizon.yaml` 中的 `port` 配置为准。

### 5. 启动 Horizon UI

```bash
node server.js
```

修改配置保存后，需要重启 `node server.js`。

### 6. 访问 UI

```text
http://<UBUNTU_IP>:8081
```

示例：

```text
http://192.168.x.x:8081/layer/general/trace
```

---

## 七、验证与使用

### 1. 查看链路与拓扑

- 进入 Horizon UI，查看 **服务拓扑图**、**链路 Trace**、**指标仪表盘**。
- 通过日志中的 `tid`（TraceId）在 UI 中搜索对应接口调用链。

### 2. 异步线程池 / Disruptor 日志验证

用于确认异步任务中 `%tid` 或 `%X{tid}` 是否能正确输出与主线程一致的 TraceId：

1. 在异步任务中打印日志；
2. 检查日志中的 `tid` 是否与主线程一致；
3. 若显示 `N/A`，依次检查：
   - `apm-toolkit-logback-1.x` 依赖是否引入；
   - `logback-spring.xml` 是否使用 `%tid` 及正确 Layout / ConversionRule；
   - Agent 是否成功挂载；
   - Windows 下是否存在 Jar 包加载问题；
   - 跨线程/线程池场景下 Trace 上下文是否正确透传。

### 3. 常见排查场景

| 场景 | 排查方式 |
|------|----------|
| 接口慢 | 查看 Endpoint 的 P99/P95 响应时间，下钻到具体 Trace |
| 慢 SQL | 通过 `db.statement` + 耗时 TopN 定位 |
| 外部依赖慢 | 查看第三方调用 Span 耗时 |
| 长尾延迟 | 百分位图对比 P99 与 P95 |
| 错误追踪 | 从成功率指标下钻，查看错误状态 Trace 与异常类型 |
| 指标异常 | Trace-Metrics 关联，查看异常峰值对应慢 Trace |
| 方法级瓶颈 | 开启 Profiling，查看线程栈采样 / 火焰图 |

---

## 八、Docker 化建议

生产环境建议将以下组件分别打包为 Docker 镜像，统一编排管理：

- `skywalking-banyandb`
- `skywalking-oap-server`
- `skywalking-horizon-ui`
- 业务应用（内置或挂载 `skywalking-java-agent`）

挂载配置目录与数据目录，并配置健康检查、重启策略与日志轮转。

---

## 九、常见问题

**Q1：BanyanDB 启动后 OAP 连接失败？**  
检查 `config/bydb.yaml` 中的 `targets` 是否指向 BanyanDB 实际 IP 和 `17912` 端口，并确认防火墙放行。

**Q2：日志中 `tid` 显示 `N/A`？**  
确认已引入 `apm-toolkit-logback-1.x`，配置了 `%tid`，并且 Agent 成功挂载；Windows 环境建议排查 Jar 加载兼容性问题。

**Q3：Horizon UI 无法外部访问？**  
检查 `horizon.yaml` 中 `server.host` 是否为 `0.0.0.0`，以及端口是否放行。

**Q4：Windows 启动 OAP 很慢？**  
属于常见现象，等待启动完成并检查日志是否有 BanyanDB 连接错误即可。