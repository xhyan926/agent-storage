# AI Storage Service 实施计划（基于 OpenViking 二次开发）

> **版本**：v1.0
> **日期**：2026-04-13
> **状态**：规划中

---

## 一、项目概述

### 1.1 目标

基于 OpenViking (volcengine/OpenViking) 进行二次开发，集成自有的向量存储、对象存储、文件存储服务，对外提供一个统一的 AI Storage 服务。

### 1.2 已有基础设施

- 文件服务、向量存储服务、对象存储服务（均通过 SDK 接入）
- 技术栈：TypeScript/Node.js（API 网关层）+ Python（OpenViking 核心层）

### 1.3 集成目标

- MCP 协议 + REST API + OpenCode/OpenClaw/Dify 深度集成

### 1.4 规模目标

- 企业级（千级 Agent 并发、多租户隔离、审计合规）

---

## 二、OpenViking 现有架构分析

### 2.1 核心代码结构

```
openviking/
├── session/
│   ├── session.py              # Session 生命周期 (1431 行)
│   ├── compressor.py           # 会话压缩
│   ├── compressor_v2.py        # 压缩 V2
│   ├── memory_archiver.py      # 归档管理
│   └── memory/
│       ├── extract_loop.py     # 记忆提取管线
│       ├── core.py             # 记忆核心
│       └── merge_op/           # 记忆合并操作
├── core/
│   ├── context.py              # Context 类 (LOD 支持)
│   └── directories.py          # 目录工具
├── storage/
│   ├── viking_fs.py            # VikingFS 抽象层
│   ├── vectordb_adapters/      # 向量存储适配器
│   │   ├── base.py             # CollectionAdapter 抽象基类
│   │   ├── factory.py          # 适配器注册表
│   │   ├── local_adapter.py    # 本地向量存储
│   │   ├── http_adapter.py     # HTTP 远程向量存储
│   │   └── volcengine_adapter.py
│   └── transaction/            # 事务管理
├── retrieve/
│   ├── hierarchical_retriever.py  # 层级检索器
│   ├── intent_analyzer.py         # 意图分析
│   └── memory_lifecycle.py        # 热度评分
├── pyagfs/
│   └── client.py              # AGFS 客户端 (文件系统)
└── service/                    # 业务逻辑层
```

### 2.2 存储后端抽象机制

**向量存储** — `CollectionAdapter` 抽象基类 + 注册表模式：

```python
# openviking/storage/vectordb_adapters/factory.py
_ADAPTER_REGISTRY: dict[str, type[CollectionAdapter]] = {
    "local": LocalCollectionAdapter,
    "http": HttpCollectionAdapter,
    "volcengine": VolcengineCollectionAdapter,
    "vikingdb": VikingDBPrivateCollectionAdapter,
}
```

**文件存储** — AGFS 插件模型（Go 后端）：

```python
# openviking/pyagfs/client.py
class AGFSClient:
    def mount(fstype, path, config)    # 挂载文件系统插件
    def unmount(path)                  # 卸载
    def load_plugin(library_path)      # 加载外部插件
```

当前后端：localfs, s3fs, memfs

**配置格式** (`ov.conf`)：

```json
{
  "storage": {
    "vectordb": { "backend": "local", ... },
    "agfs": { "backend": "local", ... }
  }
}
```

### 2.3 可直接复用的组件

| 组件 | 文件路径 | 复用方式 |
|------|---------|---------|
| Session 生命周期 | `session/session.py` | 直接复用，存储后端通过适配器切换 |
| LOD 上下文系统 | `core/context.py` | 直接复用，ContextLevel 枚举 + LOD 文件映射 |
| URI 命名空间 | `storage/viking_fs.py` | 直接复用 viking:// 解析和路由 |
| 层级检索器 | `retrieve/hierarchical_retriever.py` | 直接复用，向量查询通过适配器 |
| 记忆提取 | `session/memory/` | 直接复用，8 类记忆提取 |
| 压缩器 | `session/compressor.py` | 直接复用，阈值触发 + LLM 摘要 |
| Rerank 客户端 | `retrieve/` 中的 RerankClient | 直接复用，支持多 provider |

### 2.4 需要开发的部分

| 需要开发 | 说明 |
|---------|------|
| 自定义向量存储适配器 | 实现 CollectionAdapter，对接自有向量存储 SDK |
| 自定义文件存储适配器 | 实现 AGFS 插件或 Python 客户端，对接自有文件服务 SDK |
| 自定义对象存储适配器 | 对接自有对象存储 SDK（存 L2 详情和归档原文） |
| API 网关层 (Node.js) | MCP Server + REST API + 框架集成 |
| Embedding 适配器 | 如果自有向量存储有不同 embedding 接口 |
| 多租户隔离增强 | 分层命名空间 `/org/{org_id}/...` |

---

## 三、整体架构

```
                    Agent 框架
          ┌──────────┬──────────┬──────────┐
          OpenCode   OpenClaw   Dify/其他
              │         │          │
         MCP(stdio)  Plugin     REST/gRPC
              │         │          │
     ┌────────┴─────────┴──────────┴────────┐
     │      API Gateway (TypeScript/Node)    │
     │                                      │
     │  ┌──────────┐ ┌─────┐ ┌───────────┐ │
     │  │ MCP      │ │REST │ │ gRPC      │ │
     │  │ Server   │ │ API │ │ Gateway   │ │
     │  └─────┬────┘ └──┬──┘ └─────┬─────┘ │
     │        └─────┬────┴──────────┘       │
     │              │                        │
     │  ┌───────────▼─────────────────────┐ │
     │  │   Protocol Translation Layer    │ │
     │  │   (MCP/REST → OpenViking API)   │ │
     │  └───────────┬─────────────────────┘ │
     └──────────────┼───────────────────────┘
                    │ HTTP (localhost)
     ┌──────────────▼───────────────────────┐
     │   OpenViking Core (Python)           │
     │   (二次开发，替换存储后端)            │
     │                                      │
     │  ┌──────────────────────────────┐    │
     │  │ Session  │ LOD     │ Rerank  │    │  ← 直接复用
     │  │ 压缩     │ 检索    │ 记忆提取│    │
     │  └──────────────────────────────┘    │
     │  ┌──────────────────────────────┐    │
     │  │     Storage Adapter Layer    │    │  ← 二次开发重点
     │  │  ┌────────┐┌───────┐┌─────┐  │    │
     │  │  │Custom  ││Custom ││Custom│  │    │
     │  │  │Vector  ││File   ││Object│  │    │
     │  │  │Adapter ││Store  ││Store │  │    │
     │  │  └───┬────┘└──┬────┘└──┬───┘  │    │
     │  └──────┼────────┼────────┼───────┘    │
     └─────────┼────────┼────────┼────────────┘
               │        │        │
        自有向量存储  自有文件服务  自有对象存储
```

---

## 四、存储适配器开发详细设计

### 4.1 自定义向量存储适配器

**继承**：`openviking/storage/vectordb_adapters/base.py` → `CollectionAdapter`

**必须实现的方法**：

```python
class CustomVectorAdapter(CollectionAdapter):
    """对接自有向量存储服务的适配器"""

    @classmethod
    def from_config(cls, config) -> "CustomVectorAdapter":
        """从配置创建实例（连接自有向量存储 SDK）"""

    def _load_existing_collection_if_needed(self) -> None:
        """加载已有集合"""

    def _create_backend_collection(self, meta: Dict) -> Collection:
        """创建新集合"""

    # 还需实现 CollectionAdapter 的其他抽象方法：
    # - 向量插入/更新/删除
    # - 向量相似度搜索
    # - 元数据过滤
    # - 批量操作
```

**注册到工厂**：

```python
# openviking/storage/vectordb_adapters/factory.py
_ADAPTER_REGISTRY["custom_vector"] = CustomVectorAdapter
```

**配置**：

```json
{
  "storage": {
    "vectordb": {
      "backend": "custom_vector",
      "custom_param1": "...",
      "custom_param2": "..."
    }
  }
}
```

### 4.2 自定义文件存储适配器

**方案 A**：实现 AGFS Python 客户端（推荐，改动最小）
- 在 `openviking/pyagfs/` 下新增自定义客户端
- 将 `viking://` URI 映射到自有文件服务的路径
- 保留 OpenViking 的 URI 解析和文件操作逻辑

**方案 B**：替换 VikingFS 层
- 修改 `openviking/storage/viking_fs.py` 中的存储调用
- 将 AGFS 调用替换为自有文件服务 SDK 调用
- 需要实现文件读写、目录列表、元数据操作等接口

### 4.3 自定义对象存储适配器

用于存储 L2 详情内容和归档原文：
- 在对象存储中按 `ast/{agent_id}/{category}/{path}` 组织
- LOD 引擎在加载 L2 时从对象存储读取
- 归档管线将完整会话数据写入对象存储

---

## 五、API 网关层设计 (TypeScript/Node)

### 5.1 为什么需要独立的 API 网关

- **多协议支持**：OpenViking 原生只暴露 REST API，需要额外支持 MCP/gRPC
- **Agent 框架集成**：OpenClaw 插件、OpenCode MCP、Dify 工具等各自有不同的协议需求
- **认证/鉴权**：企业级多租户需要在入口层统一处理
- **限流/监控**：API 层面的流量控制和可观测性

### 5.2 MCP Server

使用 `@modelcontextprotocol/sdk` 实现：

```
MCP Tools:
  memory_recall     → 语义搜索长期记忆
  memory_store      → 持久化记忆
  memory_forget     → 删除记忆
  archive_expand    → 展开归档详情

MCP Resources:
  viking://sessions/{id}/context  → 当前会话上下文
  viking://memories/{agent_id}/   → Agent 记忆空间

Transport: stdio (本地) + SSE/Streamable HTTP (远程)
```

内部转发到 OpenViking 的 REST API：

| MCP Tool | → | OpenViking REST API |
|----------|---|---------------------|
| `memory_recall` | → | `GET /api/v1/search` |
| `memory_store` | → | `POST /api/v1/sessions/{id}/commit` |
| `memory_forget` | → | `DELETE /api/v1/resources/{uri}` |
| `archive_expand` | → | `GET /api/v1/sessions/{id}/archive` |

### 5.3 REST API（透传 + 增强）

**OpenViking 原有端点（透传）**：

```yaml
POST   /api/v1/sessions                    # 创建会话
GET    /api/v1/sessions/{id}               # 获取会话
POST   /api/v1/sessions/{id}/messages      # 追加消息
POST   /api/v1/sessions/{id}/commit        # 提交会话
POST   /api/v1/sessions/{id}/archive       # 归档会话
GET    /api/v1/search                       # 语义搜索
GET    /api/v1/resources/{uri}             # 按 URI 读取资源
```

**新增企业级端点**：

```yaml
GET    /api/v1/health                       # 健康检查（增强版）
GET    /api/v1/metrics                      # Prometheus 指标
POST   /api/v1/admin/namespaces            # 命名空间管理
GET    /api/v1/admin/agents                 # Agent 注册列表
POST   /api/v1/auth/token                  # 认证令牌
```

### 5.4 OpenClaw 插件适配

直接复用 OpenViking 的 OpenClaw 插件 (`examples/openclaw-plugin/`)，修改连接配置指向本服务。

### 5.5 OpenCode 集成

通过 MCP 协议接入：

```json
// .opencode.json
{
  "mcpServers": {
    "ai-storage": {
      "command": "npx",
      "args": ["ai-storage-mcp-server"],
      "env": {
        "AST_ENDPOINT": "http://localhost:1933"
      }
    }
  }
}
```

### 5.6 Dify/FastGPT 集成

通过 REST API + 工具节点接入：
- 注册 AI Storage 为 Dify 的 API Tool
- 提供 OpenAPI Schema 描述

---

## 六、项目结构

```
ai-storage-service/
├── gateway/                              # API 网关 (TypeScript/Node)
通过 REST API + 工具节点接入：
- 注册 AI Storage 为 Dify 的 API Tool
- 提供 OpenAPI Schema 描述

---

## 六、项目目录结构

```
ai-storage-service/
├── gateway/                              # API 网关 (TypeScript)
│   ├── src/
│   │   ├── index.ts                     # 服务入口
│   │   ├── server.ts                     # Fastify HTTP 服务器
│   │   ├── protocol/
│   │   │   ├── mcp/
│   │   │   │   ├── server.ts            # MCP 服务端
│   │   │   │   ├── tools.ts             # MCP Tool 定义
│   │   │   │   └── resources.ts         # MCP Resource 定义
│   │   │   ├── rest/
│   │   │   │   ├── routes/              # REST 路由
│   │   │   │   ├── middleware/           # 认证/限流/日志
│   │   │   │   └── proxy.ts             # OpenViking API 代理
│   │   │   └── grpc/                    # gRPC (Phase 4)
│   │   ├── auth/                        # 认证/鉴权
│   │   ├── tenant/                      # 多租户管理
│   │   └── config/                      # 网关配置
│   ├── package.json
│   └── tsconfig.json
│
├── openviking/                           # OpenViking 核心 (Python，Fork)
│   ├── storage/
│   │   ├── vectordb_adapters/
│   │   │   ├── custom_adapter.py        # [新增] 自有向量存储适配器
│   │   │   └── factory.py              # [修改] 注册 custom 适配器
│   │   ├── custom_filestore/            # [新增] 自有文件存储适配器
│   │   │   ├── client.py               # 文件服务 SDK 客户端
│   │   │   └── adapter.py              # VikingFS 接口适配
│   │   ├── custom_objectstore/            # [新增] 自有对象存储适配器
│   │   │   └── client.py               # 对象存储 SDK 客户端
│   │   └── viking_fs.py                # [修改] 集成自定义文件存储
│   ├── config/
│   │   └── ov.conf                      # [修改] 自定义后端配置
│   └── ...                              # 其他 OpenViking 代码保持不变
│
├── plugins/                              # Agent 框架插件
│   ├── openclaw/                        # OpenClaw 插件（复用 + 修改配置）
│   ├── opencode/                        # OpenCode MCP 配置模板
│   └── dify/                            # Dify 工具定义
│
├── deploy/
│   ├── Dockerfile.gateway               # 网关 Docker 镜像
│   ├── Dockerfile.openviking            # OpenViking Docker 镜像
│   ├── docker-compose.yaml              # 一键部署
│   └── k8s/                             # Kubernetes manifests
│
├── test/
│   ├── unit/                            # 适配器单元测试
│   ├── integration/                     # 集成测试
│   └── benchmark/                       # 性能基准
│
├── docs/
│   ├── api/                             # API 文档
│   ├── integration/                     # 各框架集成指南
│   └── adapter-development.md           # 适配器开发指南
│
├── pnpm-workspace.yaml
└── README.md
```

---

## 七、实施阶段与排期

### Phase 1: 存储适配器开发 (Week 1-4)

**目标**：OpenViking 核心通过自定义适配器对接自有存储服务。

| 序号 | 任务 | 说明 | 修改/新增 |
|------|------|------|----------|
| 1.1 | Fork OpenViking | 克隆仓库，搭建开发环境 | - |
| 1.2 | 分析适配器接口 | 精确记录 CollectionAdapter 所有抽象方法签名 | - |
| 1.3 | 自定义向量存储适配器 | 实现 CollectionAdapter，对接自有向量存储 SDK | 新增 |
| 1.4 | 注册到工厂 | 在 `_ADAPTER_REGISTRY` 注册 custom 适配器 | 修改 |
| 1.5 | 自定义文件存储适配器 | 实现文件服务 SDK 客户端，映射 viking:// URI | 新增 |
| 1.6 | 集成到 VikingFS | 修改 viking_fs.py 支持自定义文件存储后端 | 修改 |
| 1.7 | 对象存储集成 | 实现对象存储 SDK 客户端，用于 L2 详情和归档 | 新增 |
| 1.8 | 配置文件 | 编写 ov.conf 对接自有服务的配置 | 修改 |
| 1.9 | 集成测试 | 验证 Session CRUD、向量检索、文件操作全流程 | 新增 |

**Phase 1 验证标准**：
- 启动修改后的 OpenViking 服务
- 通过 OpenViking 原有 API 执行：创建 session → 写入消息 → commit → 语义检索 → 验证数据存储在自有服务中

### Phase 2: API 网关 + MCP Server (Week 5-8)

**目标**：TypeScript API 网关层，支持 MCP 和 REST 协议。

| 序号 | 任务 | 说明 |
|------|------|------|
| 2.1 | 网关脚手架 | Fastify 服务器、TypeScript 配置、pnpm workspace |
| 2.2 | OpenViking API 代理 | 透传所有 OpenViking 原有端点 |
| 2.3 | MCP Server | 4 个 MCP Tools (memory_recall/store/forget/expand) |
| 2.4 | MCP Transport | stdio + SSE 两种传输方式 |
| 2.5 | 认证中间件 | API Key / JWT 认证 |
| 2.6 | 限流中间件 | 基于 Agent ID 的速率限制 |
| 2.7 | 健康检查 | 聚合网关 + OpenViking + 存储服务状态 |
| 2.8 | Docker Compose | 网关 + OpenViking + 存储服务一键部署 |

**Phase 2 验证标准**：
- MCP 客户端连接 → 调用所有 Tool → 验证响应
- curl REST API → 验证代理正确性
- 认证测试 → 无 token 请求被拒绝

### Phase 3: Agent 框架集成 (Week 9-12)

**目标**：OpenCode、OpenClaw、Dify 等框架通过各自协议接入。

| 序号 | 任务 | 说明 |
|------|------|------|
| 3.1 | OpenClaw 插件适配 | 修改 OpenClaw OpenViking 插件配置，指向本服务 |
| 3.2 | OpenCode MCP 配置 | 编写 .opencode.json 模板 + 接入文档 |
| 3.3 | Dify 工具定义 | OpenAPI Schema + Dify 工具节点配置 |
| 3.4 | FastGPT 工具定义 | REST API + 工具描述 |
| 3.5 | Prompt 前置召回 | 在网关层实现 before_prompt_build 等效逻辑 |
| 3.6 | 多 Agent 隔离 | Agent ID 路由 + 命名空间校验 |
| 3.7 | Transcript Ingest | 检测粘贴对话、自动触发记忆提取 |
| 3.8 | 端到端测试 | 每个框架的完整接入流程测试 |

**Phase 3 验证标准**：
- OpenCode 通过 MCP 完成一个编码任务 → 验证记忆跨会话保持
- OpenClaw 插件完成多轮对话 → 验证 session 生命周期
- Dify 工作流调用 AI Storage → 验证 RAG 增强

### Phase 4: 企业级加固 (Week 13-18)

**目标**：生产就绪。

| 序号 | 任务 | 说明 |
|------|------|------|
| 4.1 | 多租户 | 分层命名空间 `/org/{org_id}/user/{user_id}/...` |
| 4.2 | 可观测性 | OpenTelemetry 日志/指标/链路追踪 |
| 4.3 | 韧性设计 | 存储服务不可用时优雅降级、重试、熔断 |
| 4.4 | 性能优化 | L0/L1 缓存、批量向量操作、连接池 |
| 4.5 | 审计日志 | 所有写操作记录审计 trail |
| 4.6 | K8s 部署 | Helm chart + HPA + PDB |
| 4.7 | 运维工具 | Admin API（命名空间管理、记忆检查、归档浏览） |
| 4.8 | 文档 & SDK | API 文档、集成指南、Go/Python/TS SDK |
| 4.9 | 安全加固 | 输入校验、注入防护、加密传输 |

**Phase 4 验证标准**：
- 负载测试：100 并发 Agent → 延迟 p95 < 500ms
- 混沌测试：kill 向量存储 → 验证优雅降级
- 72h Soak 测试 → 无内存泄漏
- 安全审计 → 未授权访问被拒绝

---

## 八、关键技术决策

### 8.1 为什么双层架构（Node 网关 + Python 核心）

| 维度 | 说明 |
|------|------|
| OpenViking 是 Python | 核心逻辑、存储适配器、记忆提取等全部 Python 实现 |
| MCP SDK 生态 | TypeScript 的 `@modelcontextprotocol/sdk` 最成熟 |
| 关注点分离 | Python 专注存储/记忆核心，Node 专注协议/集成/网关 |
| 独立扩缩 | 网关层和核心层可独立水平扩展 |

### 8.2 适配器模式 vs 直接修改

- **优先使用适配器**：CollectionAdapter 注册表模式，无需修改核心逻辑
- **最小化修改**：仅修改 factory.py 注册表和 viking_fs.py 存储调用
- **保持上游兼容**：尽量减少 diff，便于后续合并 OpenViking 更新

### 8.3 Embedding 提供方

- 如果自有向量存储有内置 embedding 能力 → 直接使用
- 否则 → 通过 OpenViking 的 VectorizerFactory 注册自定义 provider
- 配置中选择 embedding provider

---

## 九、技术依赖

### 网关层 (TypeScript)

```json
{
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.x",
    "fastify": "^5.x",
    "@fastify/cors": "^10.x",
    "@fastify/jwt": "^9.x",
    "zod": "^3.x"
  }
}
```

### 核心层 (Python，OpenViking 已有)

```
# OpenViking 已有依赖，额外添加自有服务的 SDK
your-vector-store-sdk
your-file-service-sdk
your-object-storage-sdk
```

---

## 十、参考来源

| 文件 | 参考 |
|------|------|
| `docs/openviking-plugin-deep-dive.md` | Rerank 公式、Session 生命周期、4 个 Tool 设计 |
| `docs/research-report.md` | 混合架构模式、向量数据库集成 |
| `docs/local-disk-vs-memory-middleware.md` | LOD Token 消耗量化、成本分析 |
| `docs/opencode-openclaw-route3-integration.md` | MCP 集成模式、框架对接方案 |
| OpenViking `storage/vectordb_adapters/base.py` | CollectionAdapter 抽象接口 |
| OpenViking `storage/vectordb_adapters/factory.py` | 适配器注册表 |
| OpenViking `storage/viking_fs.py` | VikingFS 存储抽象 |
| OpenViking `pyagfs/client.py` | AGFS 文件系统客户端 |
| OpenViking `session/session.py` | Session 生命周期管理 |
| OpenViking `core/context.py` | LOD 上下文系统 |
| OpenViking `retrieve/hierarchical_retriever.py` | 层级检索器 |
| OpenViking `session/memory/` | 记忆提取管线 |
