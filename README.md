# learning-accumulation

[English](README.en.md) | 简体中文

`learning-accumulation` 是一个持续维护的前后端分离管理平台后端，面向权限管理、工作流、知识管理和可复用业务模块开发。项目基于 Spring Boot 3.5、MyBatis-Plus、Sa-Token、Warm-Flow 和 Spring AI，支持 PostgreSQL 17 与 MySQL 8。

配套前端：[learning-accumulation-vue](https://gitee.com/438704315/learning-accumulation-vue)

> 项目目前处于积极开发阶段，适合学习、二次开发和功能验证。用于生产环境前，请完成测试、安全、监控、备份及发布流程评估，详见[上线可用框架缺口清单](docs/production-readiness-checklist.md)。

## 项目目标

- 提供用户、角色、菜单、部门、岗位和字典等通用管理能力。
- 提供可视化流程设计、任务办理和流程实例管理能力。
- 探索 AI 对话、文档总结和知识库问答在管理系统中的实际应用。
- 保持后端 API 与 Vue 管理端解耦，便于按业务模块扩展。

## 已实现功能

| 模块 | 能力 |
| --- | --- |
| 认证与权限 | Sa-Token 登录认证，用户、角色、菜单、部门、岗位与动态权限 |
| 工作流 | 流程分类、流程定义、可视化设计、实例、待办、已办、抄送及请假示例 |
| 知识库 | Markdown 文章、版本历史、批注、文件导入、AI 总结与文章问答 |
| AI 助手 | 通过 Spring AI 接入 OpenAI 兼容接口，提供基础对话能力 |
| 文件中心 | 文件上传、批量查询、预览、下载及扩展名/MIME 类型校验 |
| 内容管理 | CMS 内容维护和富文本编辑数据接口 |
| 家庭相册 | 相册、照片和视频管理，标签、移动/复制、离线导出 |
| 代码生成 | 数据表读取、生成配置、代码预览和下载 |
| 系统审计 | 登录日志、操作日志、Trace 上下文、慢 SQL 与索引审计 |
| 运维基础 | Actuator 健康检查、OpenAPI、Druid 和多环境配置开关 |

## 技术栈

| 分类 | 技术 |
| --- | --- |
| 核心框架 | Java 17、Spring Boot 3.5.9 |
| 数据访问 | MyBatis-Plus 3.5.16、Druid、动态数据源 |
| 数据存储 | PostgreSQL 17 / MySQL 8、Redis |
| 认证授权 | Sa-Token |
| 工作流 | Warm-Flow 1.8.5 |
| AI | Spring AI 1.1.2、OpenAI 兼容接口 |
| 接口文档 | Springdoc OpenAPI |
| 工具 | MapStruct Plus、Lombok、Hutool |

前端采用 Vue 3、TypeScript、Vite、Element Plus、Pinia 和 Vue Router，具体版本见 [learning-accumulation-vue](https://gitee.com/438704315/learning-accumulation-vue)。

## 项目结构

```text
learning-accumulation/
├── src/main/java/com/quinn/hboot/
│   ├── ai/          # AI 对话
│   ├── codegen/     # 代码生成
│   ├── common/      # 通用模型、异常、日志和 Trace
│   ├── knowledge/   # 知识库
│   ├── photo/       # 相册与媒体管理
│   ├── system/      # 认证、权限及系统管理
│   └── workflow/    # 工作流
├── src/main/resources/
│   ├── mapper/      # MyBatis Mapper XML
│   └── templates/   # 代码生成模板
├── docs/            # 设计、启动和上线文档
└── sql/             # MySQL 与 PostgreSQL 初始化/迁移脚本
```

## 快速开始

### 1. 环境要求

- JDK 17
- PostgreSQL 17 或 MySQL 8
- Redis 6+
- Maven Wrapper（仓库已包含，无需单独安装 Maven）
- Node.js 20.19+ 或 22.12+（运行配套前端时需要）

### 2. 获取代码

```bash
git clone https://gitee.com/438704315/learning-accumulation.git
git clone https://gitee.com/438704315/learning-accumulation-vue.git
```

### 3. 初始化 PostgreSQL

开发环境默认使用 PostgreSQL：

```bash
createdb h_boot
psql -X -d h_boot -f sql/postgresql/import.sql
```

MySQL 用户可导入 `sql/h_boot.sql`，并通过环境变量切换 JDBC 地址和账号。

### 4. 配置环境变量

配置项模板见 [.env.example](.env.example)。至少根据本机环境设置数据库与 Redis：

```bash
export SPRING_PROFILES_ACTIVE=dev
export HBOOT_DB_URL='jdbc:postgresql://localhost:5432/h_boot'
export HBOOT_DB_USERNAME='your-user'
export HBOOT_DB_PASSWORD='your-password'
export ENGINE_DB_URL="$HBOOT_DB_URL"
export ENGINE_DB_USERNAME="$HBOOT_DB_USERNAME"
export ENGINE_DB_PASSWORD="$HBOOT_DB_PASSWORD"
export REDIS_HOST='localhost'
export REDIS_PORT='6379'
```

AI 功能不是启动系统的前置条件。需要使用时，再配置 `AI_BASE_URL`、`AI_API_KEY`、`AI_MODEL` 和
`AI_EMBEDDING_MODEL`。知识库全局问答默认使用“关键词 + 向量”混合检索：PostgreSQL 需安装
`pgvector`，本地 Ollama 可执行 `ollama pull bge-m3`。embedding 或 pgvector 不可用时系统会自动退回关键词检索。

### MacBook 本地依赖启动

以下命令适用于通过 Homebrew 安装的 PostgreSQL 17 和 Redis。命令均为手动启动，不会设置开机自动启动；`brew --prefix` 会自动适配 Apple Silicon 和 Intel Mac 的安装路径。

安装依赖（首次使用）：

```bash
brew install postgresql@17 redis
```

#### PostgreSQL

```bash
# 启动
PG_BIN="$(brew --prefix postgresql@17)/bin"
PG_DATA="$(brew --prefix)/var/postgresql@17"
PG_LOG="$(brew --prefix)/var/log/postgresql@17.log"
"$PG_BIN/pg_ctl" -D "$PG_DATA" -l "$PG_LOG" start

# 检查状态
"$PG_BIN/pg_ctl" -D "$PG_DATA" status
"$PG_BIN/pg_isready" -h localhost -p 5432

# 连接项目数据库
"$PG_BIN/psql" -h localhost -U pingguo -d h_boot

# 停止
"$PG_BIN/pg_ctl" -D "$PG_DATA" stop
```

#### Redis

```bash
REDIS_BIN="$(brew --prefix redis)/bin"
REDIS_CONF="$(brew --prefix)/etc/redis.conf"

# 后台启动
"$REDIS_BIN/redis-server" "$REDIS_CONF" --daemonize yes

# 检查状态，返回 PONG 表示已启动
"$REDIS_BIN/redis-cli" ping

# 停止后台 Redis
"$REDIS_BIN/redis-cli" shutdown
```

### 5. 启动后端

```bash
./mvnw spring-boot:run
```

默认地址：

- 后端 API：`http://localhost:8080`
- 健康检查：`http://localhost:8080/actuator/health`
- Swagger UI（`dev` 环境）：`http://localhost:8080/swagger-ui/index.html`

### 6. 启动前端

```bash
cd ../learning-accumulation-vue
npm install
npm run dev
```

前端默认运行在 `http://localhost:5173`，开发服务器会把 `/api`、`/warm-flow` 和 `/warm-flow-ui` 代理到后端 `8080` 端口。

更完整的环境变量和生产启动说明见[环境变量与启动说明](docs/environment-and-startup.md)。

## 架构概览

项目采用前后端分离的模块化单体架构。Vue 管理端负责页面、状态和路由，Spring Boot 应用负责统一 API、认证授权和业务编排。业务模块在同一个后端进程内按领域拆分，通过统一的 Service 层访问数据库、缓存、文件系统和可选的 AI 能力。

### 系统架构图

```mermaid
flowchart TB
    subgraph client["客户端"]
        direction TB
        browser["浏览器"]
        spa["Vue 3 SPA<br/>TypeScript + Element Plus"]
        state["Pinia + Vue Router<br/>动态菜单与路由守卫"]
        request["Axios 请求层<br/>Bearer Token / 统一错误处理"]
        browser --> spa
        spa --> state
        spa --> request
    end

    http["HTTP / JSON<br/>开发由 Vite 代理，生产由反向代理"]

    subgraph backend["Spring Boot 后端（单体进程）"]
        direction TB
        api["REST API :8080"]
        security["Web 入口<br/>CORS + TraceIdFilter + Sa-Token"]
        modules["业务模块<br/>system / workflow / knowledge / ai<br/>photo / family / productivity / codegen / schedule"]
        service["Service 层<br/>参数校验、事务与领域编排"]
        persistence["数据访问层<br/>MyBatis-Plus + Mapper XML"]
        api --> security --> modules --> service --> persistence
    end

    subgraph infrastructure["基础设施与外部能力"]
        direction TB
        db[("PostgreSQL 17 / MySQL 8<br/>动态数据源 hboot / engine")]
        cache[("Redis<br/>Sa-Token 会话与共享数据")]
        local["本地文件存储<br/>上传、附件与媒体资源"]
        flow["Warm-Flow<br/>流程定义、实例与任务"]
        model["Spring AI<br/>OpenAI 兼容模型或 Ollama"]
        quartz["Quartz<br/>定时任务与执行日志"]
        observe["Actuator / OpenAPI / Druid<br/>健康检查、接口文档与 SQL 观测"]
    end

    request --> http --> api
    persistence --> db
    service --> cache
    service --> local
    service --> flow
    service --> model
    service --> quartz
    api -.-> observe
```

### 分层架构图

分层图强调请求从展示层向下经过接口、安全、应用编排和基础设施适配，最终访问数据存储或外部能力。各业务模块保持领域内聚，基础设施细节由适配组件隔离。

```mermaid
flowchart TB
    subgraph presentation["展示层"]
        web["Vue 3 页面<br/>views / components"]
        state["Pinia + Vue Router<br/>页面状态与动态路由"]
        web --> state
    end

    subgraph access["接口与安全层"]
        req["Axios 请求封装<br/>JSON / FormData / 下载"]
        controller["Spring MVC Controller<br/>/api、/warm-flow"]
        guard["CORS / TraceIdFilter / Sa-Token<br/>认证与权限"]
        req --> controller --> guard
    end

    subgraph application["应用与领域层"]
        service["Service 编排<br/>事务、校验与异常转换"]
        domain["领域模块<br/>system / workflow / knowledge / ai<br/>photo / family / productivity / codegen / schedule"]
        service --> domain
    end

    subgraph infrastructure["基础设施适配层"]
        orm["MyBatis-Plus + Mapper XML"]
        cache["Redis + Caffeine"]
        file["FileService<br/>本地文件存储适配"]
        workflow["Warm-Flow 适配"]
        ai["Spring AI 适配"]
        scheduler["Quartz 调度适配"]
    end

    subgraph resources["数据与外部资源层"]
        db[("PostgreSQL / MySQL")]
        redis[("Redis")]
        fs["上传目录与媒体文件"]
        model["OpenAI 兼容模型 / Ollama"]
    end

    state --> req
    guard --> service
    domain --> orm --> db
    domain --> cache --> redis
    domain --> file --> fs
    domain --> workflow
    domain --> ai --> model
    domain --> scheduler
```
### 架构说明

| 层次 | 主要职责 | 代码位置或实现 |
| --- | --- | --- |
| 客户端层 | 页面展示、表单交互、动态菜单、路由守卫和状态管理 | `learning-accumulation-vue/src/views`、`src/api`、`src/store`、`src/router` |
| 请求接入层 | 统一处理 JSON、文件上传下载、Bearer Token、超时和错误提示 | `learning-accumulation-vue/src/utils/request` |
| Web 安全层 | 跨域、Trace ID、登录校验和无权限响应 | `CorsConfig`、`TraceIdFilter`、`SaTokenConfig`、`GlobalExceptionHandler` |
| 业务模块层 | 按领域组织控制器、DTO/VO、实体、Mapper 和 Service | `com.quinn.hboot.system`、`workflow`、`knowledge`、`ai`、`photo`、`family` 等 |
| 持久化层 | 统一的分页、实体映射、SQL 和多数据源路由 | MyBatis-Plus、`src/main/resources/mapper`、Druid 动态数据源 |
| 基础设施层 | 会话与缓存、文件、工作流、定时任务、AI 和运维观测 | Redis、Caffeine、Warm-Flow、Quartz、Spring AI、Actuator、Druid |

后端是模块化单体，模块之间通过 Spring Service 调用协作，部署时只需要启动一个 Spring Boot 应用。`system` 模块提供用户、角色、菜单、部门、岗位、字典、文件、日志和备份等通用能力。`workflow` 模块封装 Warm-Flow 的流程分类、定义、实例和任务。`knowledge`、`ai`、`photo`、`family` 和 `productivity` 面向知识、智能问答、媒体、家庭资产和效率场景。`codegen` 和 `schedule` 分别提供代码生成与任务调度能力。

数据访问默认使用 PostgreSQL，也兼容 MySQL。动态数据源配置中 `hboot` 用于业务数据，`engine` 用于流程引擎，开发环境可以指向同一个数据库。Redis 保存 Sa-Token 会话和共享数据，Caffeine 保存菜单、权限、字典等热点数据。文件默认写入本地目录，后续可通过文件服务抽象扩展到对象存储。AI 能力通过 Spring AI 的 OpenAI 兼容协议接入云端模型或 Ollama，未配置 embedding 时知识库会退回关键词检索。

普通 JSON 业务接口统一返回 `R<T>`，包含 `code`、`message`、`data` 和 `traceId`。前端请求层只将 `code = 200` 的响应解包为业务数据，遇到 `401` 会清理本地会话并跳转登录，其他错误会显示后端消息。后端的全局异常处理器会把参数校验、业务异常、认证异常和未处理异常转换成同一响应结构，便于前端处理和通过 `traceId` 排查问题。

### 信息交互图

下面的时序以登录后访问一个业务页面为例，也覆盖了菜单加载、缓存和持久化的主要路径。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant V as Vue 页面
    participant R as Axios 请求层
    participant B as Spring Boot API
    participant A as Sa-Token
    participant C as Controller
    participant S as Service
    participant K as Redis / Caffeine
    participant M as MyBatis Mapper
    participant D as PostgreSQL / MySQL
    participant X as 文件、Warm-Flow 或 AI 能力

    U->>V: 打开登录页并提交账号密码
    V->>R: loginApi -> POST /api/auth/login
    R->>B: HTTP JSON
    B->>A: 校验登录信息并创建会话
    A-->>B: Token 与过期时间
    B-->>R: R with LoginRespVO
    R-->>V: 返回 token、用户和基础信息
    V->>R: GET /api/auth/me
    R->>B: Authorization Bearer token
    B->>A: 校验 Token
    A-->>B: 放行
    B->>C: AuthController
    C->>S: 查询用户、权限和菜单
    S->>K: 读取菜单与权限缓存
    alt 缓存未命中
        K-->>S: 未命中
        S->>M: 查询用户、角色、菜单关系
        M->>D: 执行 SQL
        D-->>M: 返回记录
        M-->>S: 组装权限与菜单树
        S->>K: 写入缓存
    else 缓存命中
        K-->>S: 返回缓存结果
    end
    S-->>C: AuthMeVO
    C-->>B: R with AuthMeVO
    B-->>R: 200 JSON + traceId
    R-->>V: 解包 payload.data
    V-->>U: 生成动态路由并展示首页

    U->>V: 查询、保存或办理业务
    V->>R: 调用 src/api 下的业务接口
    R->>B: HTTP JSON / FormData + Bearer Token
    B->>A: 校验 Token 和权限
    A-->>B: 放行
    B->>C: 路由到对应 Controller
    C->>S: 参数校验与业务编排
    opt 需要读写数据
        S->>M: 读写业务数据
        M->>D: 执行 SQL
        D-->>M: 返回结果
        M-->>S: 返回实体或分页数据
    end
    opt 文件、流程或 AI 场景
        S->>X: 调用文件服务、Warm-Flow 或模型适配
        X-->>S: 返回资源、流程或模型结果
    end
    S-->>C: 返回 VO 或操作结果
    C-->>B: R with data and traceId
    B-->>R: 200 JSON 或文件响应
    R-->>V: 更新 Pinia 状态或页面数据
    V-->>U: 展示结果

    alt 未登录、Token 失效或无权限
        B-->>R: 401/403 + R(code, message, traceId)
        R-->>V: 清理会话并提示错误
        V-->>U: 跳转登录页或显示无权限提示
    end
```

交互约定如下：

1. 前端开发环境由 Vite 将 `/api`、`/warm-flow` 和 `/warm-flow-ui` 代理到后端 `8080` 端口，生产环境可由 Nginx 或其他反向代理提供同样的路径转发。
2. 登录成功后，前端把 Sa-Token 保存到本地会话，同时同步给 Warm-Flow 页面。后续 Axios 请求自动追加 `Authorization: Bearer <token>`。
3. 登录后的菜单和权限来自后端数据库，并在前端转换为动态路由。后端同时使用 Redis 会话和 Caffeine 热点缓存减少重复查询。
4. 业务请求经过认证、权限、参数校验和 Service 编排后，按需访问数据库、文件、流程引擎或 AI 服务。响应统一带有 `traceId`，便于关联日志。
5. 文件上传使用 `FormData`，下载和预览使用二进制或公开预览接口，普通业务接口使用 JSON。

RBAC 数据模型：

![RBAC ER 图](mermaid-diagram.png)

## 文档

- [环境变量与启动说明](docs/environment-and-startup.md)
- [生产就绪检查清单](docs/production-readiness-checklist.md)
- [AI 集成方案](docs/ai-integration-plan.md)
- [家庭相册实现方案](docs/family-album-implementation-plan.md)
- [PostgreSQL 初始化脚本说明](sql/postgresql/README.md)

## 维护记录与路线图

项目自 2025 年 12 月开始公开维护，主要里程碑包括：

- `2025-12`：系统管理、文件中心、CMS 与日志模块。
- `2026-01` 至 `2026-05`：工作流设计、流程办理和代码生成持续完善。
- `2026-06`：认证迁移至 Sa-Token，并补充 AI 与安全治理能力。
- `2026-08`：增加知识库和家庭相册模块。

后续重点：

- 增加核心认证、权限和工作流链路的自动化测试。
- 完善数据库迁移、监控告警、备份与回滚流程。
- 推进数据权限、对象存储适配和知识库检索能力。
- 逐步清理历史兼容代码，完善模块化扩展机制。

路线图表示维护方向，不构成发布时间承诺。

## 参与贡献

欢迎通过 Issue 和 Pull Request 参与项目：

1. Fork 仓库并从 `master` 创建功能分支。
2. 保持改动聚焦，并为关键逻辑补充测试或验证说明。
3. 提交前运行 `./mvnw test`。
4. 在 Pull Request 中说明问题、实现方式和验证结果。

提交安全问题时，请不要在公开 Issue 中附带真实密钥、生产地址或敏感数据。

## 开源致谢

本项目使用并参考了 Spring Boot、MyBatis-Plus、Sa-Token、Warm-Flow、Spring AI、Vue、Element Plus 等开源项目。部分管理系统设计思路参考了 [RuoYi-Vue-Plus](https://gitee.com/dromara/RuoYi-Vue-Plus)。请在使用及分发时同时遵守本项目与各上游依赖的许可证条款。

## 许可证

本项目基于 [Apache License 2.0](LICENSE) 开源。
