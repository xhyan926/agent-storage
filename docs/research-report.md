# Agent Storage / Agent Filesystem 业界调研报告

> 调研时间：2026 年 4 月 | 版本：v1.0

---

## 目录

- [一、OpenViking：Agent 上下文数据库](#一openvikingagent-上下文数据库)
- [二、业界开源项目](#二业界开源项目)
- [三、主流厂商动态](#三主流厂商动态)
- [四、Agent Storage 核心概念与架构模式](#四agent-storage-核心概念与架构模式)
- [五、Agent Storage 与向量数据库的结合](#五agent-storage-与向量数据库的结合)
- [六、Agentic RAG：从简单检索到智能检索](#六agentic-rag从简单检索到智能检索)
- [七、关键趋势（2024-2026）](#七关键趋势2024-2026)
- [八、总结与建议](#八总结与建议)

---

## 一、OpenViking：Agent 上下文数据库

### 是什么

OpenViking 是由**字节跳动火山引擎 (Volcengine)** 开源的**面向 AI Agent 的上下文数据库**，与 OpenClaw Agent 框架深度集成。

### 核心理念

- **文件系统范式**：不使用传统向量数据库的"扁平块"方式，而是用 `viking://` URI 体系组织记忆和上下文
- **上下文统一管理**：将 memory（记忆）、resources（资源）、skills（技能）统一在一个结构化体系中
- **多 Agent 隔离**：原生支持多 Agent 的上下文隔离层

### 技术特点

| 特性 | 说明 |
|------|------|
| URI 体系 | `viking://` 协议，类似文件路径的层级上下文组织 |
| 层级加载 | 支持按需加载不同粒度的上下文（LOD） |
| 会话管理 | 自动压缩、归档历史对话 |
| 可视化调试 | 提供检索轨迹可视化 |
| 许可证 | Apache 2.0（v0.3 起计划切换 AGPLv3） |

### 项目地址

- GitHub: `https://github.com/volcengine/OpenViking`
- 文档: `https://openviking.ai/docs`

---

## 二、业界开源项目

### 2.1 Agent 存储框架

| 项目 | 类型 | 说明 |
|------|------|------|
| **OpenViking** | 上下文数据库 | 文件系统范式的 Agent 上下文管理（字节跳动） |
| **AgentFS** (Turso) | 文件系统 | 基于 SQLite 的 Agent 文件系统，支持隔离访问和审计 |
| **Mem0** | 记忆系统 | 持久化 Agent 记忆，LOCOMO 基准测试 58.10%，21+ 集成 |
| **Zep** | 记忆检索 | 面向 Agent 的长期记忆搜索与检索 |
| **Griptape** | Agent 框架 | 模块化 Python 框架，内置持久化记忆存储 |

### 2.2 MCP (Model Context Protocol) 存储服务

| 项目 | 说明 |
|------|------|
| **Fast.io MCP Server** | 连接 AI Agent 到持久化文件存储，支持本地和云端后端 |
| **Store MCP Server** | 轻量级 KV 存储，跨会话管理信息 |
| **Pure Storage FlashBlade MCP** | 本地存储的 MCP 集成 |
| **NetApp MCP Server** | 存储编排的 MCP 服务 |

### 2.3 Agent 框架内置存储

| 框架 | 存储方案 |
|------|----------|
| **LangChain/LangGraph** | Buffer/Summary/VectorStore 三类记忆模块 + 状态持久化 |
| **CrewAI** | 短期 + 长期记忆，基于角色的结构化记忆，内置 RAG |
| **AutoGen (Microsoft)** | 多 Agent 分布式存储与状态共享 |
| **Google ADK** | Artifact 系统，Agent 生成文件的外部存储 |

---

## 三、主流厂商动态

### 3.1 云计算厂商

#### AWS

**Amazon Bedrock AgentCore Memory（2025.10 GA）**

四层持久化架构：

1. **Persistent Session Storage** — 文件和项目状态的持久化
2. **Short-Term Memory** — 会话内工作记忆
3. **Long-Term Memory** — 持久化洞察和用户偏好
4. **State Cache** — 运行时状态管理

三种内置记忆策略：语义检索 (Semantic)、摘要 (Summary)、用户偏好 (User Preferences)。支持分支 (Branching) 和检查点 (Checkpointing)，可保存/恢复对话状态。分层命名空间：`/org_id/user_id/preferences` 格式组织记忆。集成 AWS KMS 客户管理密钥加密。

**Amazon S3 Vectors**
- 专用向量存储容器（Vector Buckets）+ 向量索引（Vector Indexes）+ 查询 API 三层架构
- 针对 AI 向量数据优化的专用存储

**Amazon MemoryDB + OpenSearch**
- MemoryDB：微秒级读取、毫秒级写入的超低延迟向量搜索
- OpenSearch：2024 新增磁盘向量搜索、对话式 AI 搜索、多模态支持

---

#### Google Cloud

**Vertex AI Agent Engine**
- 长期记忆存储 (Long-term Memory Bank)
- 跨云 Agent-to-Agent (A2A) 通信协议
- 动态生成基于用户对话的长期记忆
- 支持 HIPAA 合规的医疗场景

**Google ADK (Agent Development Kit)**
- **Artifacts Service**：Agent 生成文件的多模态二进制存储，内置版本控制
- 结构化状态与非结构化产物的分离架构
- 跨会话持久化 + MCP 集成
- 与 Cognee 图记忆层集成

---

#### Microsoft Azure

**Azure AI Foundry Agent Service**
- 统一 Agent 部署平台，集成 Azure OpenAI
- 对话线程存储于 Cosmos DB
- Azure Monitor 运行指标集成
- 数据驻留控制 + 内置记忆管理

**Microsoft AutoGen**
- 多 Agent 对话管理 + 工具调用持久化
- 复杂工作流的状态管理
- Human-in-the-loop 能力

---

#### 阿里云

**无影 AgentBay**
- 四种运行环境：浏览器、云电脑、代码空间、云手机
- 秒级弹性伸缩，千级并发
- 企业级安全容器

**Tablestore Agent Memory**
- SDK 框架覆盖 Memory 和 Knowledge 场景
- 持久化高性能记忆存储 + 语义检索
- 比传统方案降本 30%

**百炼 (Model Studio)**
- MCP 服务部署（5 分钟搭建）
- 知识库集成 + 多 Agent 架构
- 模型日均调用量增长 15 倍

**PolarDB**
- 数据 + AI 混合负载优化

---

#### 火山引擎 / 字节跳动

**OpenViking**
- 上下文数据库，文件系统范式（viking:// URI）
- L0/L1/L2 三级 LOD 加载
- 目录递归检索：目录定位 + 语义搜索结合
- 自进化记忆：自动会话管理和记忆提取
- 可观测检索轨迹
- 多后端存储：LocalFS（默认）、S3FS
- 性能：任务完成率提升 43-49%，token 成本降低 83-96%

**OpenClaw**
- 本地优先 AI Agent 平台，支持 Mac/Windows/Linux
- 集成 OpenViking 记忆
- 最小部署：2C4G 云服务器

**M3-Agent（字节跳动研究）**
- 多模态图结构记忆（节点 + 边）
- "Memory-Control" 双线程并行处理
- 以实体为中心的多模态记忆系统
- 7×24 小时持续学习

---

#### 华为云

**盘古 Agent**
- 零代码/低代码混合开发
- 可视化工作流编排 + RAG 知识库
- 向量数据库记忆存储 + 多格式文档导入

**Versatile 智能体平台**
- NL2Agent 技术（AI 自动创建 Agent）
- Agent Web 共享能力
- 多模态交互（图像、语音）

**AI-Native 智算存储**
- OceanStor Smart Matrix 架构
- FusionCube A1000 边缘 AI 超融合一体机

---

### 3.2 存储厂商

#### MinIO

**AIStor MCP Server**（GitHub: `minio/mcp-server-aistor`）
- 通过 MCP 协议桥接 AI Agent 与 MinIO 对象存储
- 自主系统可读写管理对象
- 面向 Exascale 数据工作负载设计
- 定位为 MinIO 企业对象存储的下一代演进

#### Pure Storage

**FlashBlade MCP Server**
- 本地存储的 Agent 化管理（通过 MCP）
- FlashBlade//S R2：AI 工作负载性能提升 30%
- 专注基因组测序、AI、工业仿真等非结构化数据场景
- Q1 2025 AI 工作负载创纪录增长

#### NetApp

**ONTAP MCP Server**（GitHub: `NetApp/ontap-mcp`）
- Agent 可通过高级命令编排存储操作
- 自助服务存储供给
- 集成 LangGraph 工作流系统
- Harvest MCP 提供 AI 就绪的可观测性
- MCP 生态 2025.4 已超 1000 个开源服务端

#### Dell/EMC

**Dell AI Data Platform**
- PowerStore AI 驱动存储：自适应真实工作负载
- 定位为 "2025 AI 文件和对象存储市场与创新领导者"
- CTO John Roese：Agent AI 将在 2025 年底部署到各大企业
- 将 Agent AI 视为存储合作伙伴的巨大机遇

#### Ceph

**IBM Storage Ceph**
- 定位为 AI 革命的核心存储
- 原生多模态 AI 服务
- CephFS 生产就绪的 AI/ML 工作负载支持
- 2025.11 发布第 20 个稳定版 (Tentacle v20.2.0)
- 端到端 AI 存储流水线，支持 PB 级扩展

---

### 3.3 大模型厂商

#### Anthropic

**Claude Memory 四层架构**

| 层级 | 说明 |
|------|------|
| **Project 级记忆** | CLAUDE.md 项目文件 |
| **User 级记忆** | 用户偏好文件 |
| **Rule 文件** | 规则配置 |
| **Auto-Memory** | 自动累积的记忆 |

- Memory Tool (Beta)：跨对话存储/检索信息
- Claude Code Auto-Memory：跨会话持久化
- 记忆导入/导出功能
- 第三方集成：Claude-Mem (SQLite + Chroma 混合)、Cognee、Zep

#### OpenAI

**ChatGPT Memory**
- 2024 推出跨对话持久记忆
- 混合存储：图 + 向量 + KV 存储组合
- 选择性记忆存储（非全量保存）
- 相关概念自动合并以改善检索
- 性能基准：向量数据库查询延迟 10-100ms，存储成本 ~$0.23/GB/月
- Mem0 平台在 LOCOMO 基准上准确率超 OpenAI 原生记忆 26%

#### Google DeepMind

**Gemini Agent Memory**
- Vertex AI Agent Engine Memory Bank
- Firestore 存储长期情景记忆和结构化数据
- Gemini 2.0（2024.12）专为 Agent 应用设计
- 与 Cognee 图记忆层集成
- 多层记忆引擎自定义开发

#### 国内大模型厂商

| 厂商 | 产品 | 记忆/存储能力 |
|------|------|---------------|
| **智谱 AI** | GLM Coding Agent | 跨任务/会话持久化上下文，理解项目结构和开发规范 |
| **月之暗面** | Kimi API | 记忆存储与检索系统，对话历史 + 用户偏好持久化 |
| **百川智能** | 百小应 | 长期记忆存储用户信息和交互历史，基于行为历史个性化 |

---

### 3.4 Agent 厂商/框架

#### LangChain

**LangGraph + LangMem SDK**
- 短期记忆：线程级检查点（Thread-scoped Checkpoints）
- 长期记忆：LangMem SDK（2025 初发布），三种长期记忆类型
- 图状态持久化为检查点
- 集成 Cognee 持久化语义记忆
- 被评为 2026 顶级 AI Agent 记忆框架之一

#### CrewAI

**统一记忆系统**
- 单一 Memory 类替代多种独立记忆类型
- 对话历史 + 持久化存储
- 默认存储：ChromaDB (RAG) + SQLite (持久化)
- 集成 Mem0 解决持久化问题
- 原生云存储能力 + 多用户环境支持

#### Mem0

**记忆中心架构**
- 可扩展记忆系统：动态提取、整合、检索
- 混合架构：图 + 向量 + KV 存储
- **LOCOMO 基准性能**：比 OpenAI 记忆准确率高 26%，比全上下文方案快 91%，token 使用降低 90%
- 2025.4 发表 ArXiv 研究论文
- 21+ 平台集成

#### AutoGen (Microsoft)

- RAG 模式查询检索
- 多 Agent 对话系统
- 多种存储后端集成

#### 国内 Agent 平台

**Dify**
- Memory Block 作为"一等公民变量"
- Conversation Variables 短期记忆 + Schema 定义的记忆结构
- v0.7.0 引入 Variable Assigner 节点
- 独立于 LLM 上下文窗口管理

**FastGPT**
- 企业级 AI Agent 构建平台
- Agentic RAG + 可视化工作流 + MCP 协议
- 存储栈：MongoDB (非向量) + PostgreSQL/Milvus (向量) + OneAPI (模型聚合)

---

## 四、Agent Storage 核心概念与架构模式

### 4.1 记忆分类

```
Agent Memory
├── 短期记忆 (Short-term)  — 当前任务的上下文缓冲区
├── 长期记忆 (Long-term)   — 跨会话持久化（向量数据库）
├── 情景记忆 (Episodic)    — 特定事件和交互的记录
├── 语义记忆 (Semantic)    — 知识和事实
└── 过程记忆 (Procedural)  — 学到的技能和流程
```

### 4.2 三层存储架构（业界主流模式）

```
Layer 1: 索引层 (MEMORY.md) — 始终加载，快速概览
Layer 2: 搜索层 — 高效检索，embedding + 时间线
Layer 3: 持久化层 — 完整数据，对象存储/数据库
```

### 4.3 OpenViking 的差异化

OpenViking 与传统方案的核心区别：

| 维度 | 传统 RAG | OpenViking |
|------|----------|------------|
| 组织方式 | 将上下文视为随机分块 | 文件系统隐喻，层级化结构 |
| 检索模型 | 扁平向量库 | 模拟人类组织方式 |
| 组织能力 | 弱 | 强 |

---

## 五、Agent Storage 与向量数据库的结合

### 5.1 向量数据库在 Agent 中的角色

```
Agent Storage 架构
├── 向量存储层 (Vector Layer)
│   ├── 语义记忆 — 嵌入存储，相似度检索
│   ├── 知识库 — RAG 文档检索
│   └── 多模态索引 — 图像/代码/音频 embedding
├── 结构化存储层 (Structured Layer)
│   ├── 元数据 — 文件属性、标签、时间戳
│   ├── 关系数据 — Agent 间协作状态
│   └── 会话状态 — 当前任务上下文
└── 文件存储层 (File Layer)
    ├── Agent 产物 — 生成的代码、文档、图片
    ├── 配置文件 — Agent 配置和技能定义
    └── 审计日志 — 操作记录
```

### 5.2 各向量数据库的 Agent 集成方案

| 向量数据库 | Agent 集成方式 | 特点 |
|------------|----------------|------|
| **LanceDB** | OpenClaw 插件式集成，嵌入式部署 | 无需独立服务，与工作文件共存，支持多模态 |
| **ChromaDB** | LangChain VectorMemory 类集成 | 开源 AI 原生，内存/持久化双模式，简单易用 |
| **Pinecone** | 企业级长期记忆托管服务 | 全托管，生产级扩展性，编码/解码一体化 |
| **Qdrant** | Agentic RAG 专用，路由 Agent 模式 | 支持路由决策是否查询向量库，集成 LangGraph/CrewAI |
| **Weaviate** | 多模态 + GraphQL 灵活查询 | 跨模态检索，文本搜图/图搜文 |
| **Milvus** | 大规模 Agent 集群共享向量存储 | 分布式架构，支持海量 Agent 并发检索 |

### 5.3 OpenViking 与向量存储的结合

OpenViking 并非完全替代向量数据库，而是**在向量检索之上叠加了文件系统的组织范式**：

```
传统方案:  Query → Embedding → Vector Search → Top-K Results
                    ↑ 扁平、无结构

OpenViking: Query → viking://path/定位 → 层级过滤 → 精准语义检索
                    ↑ 有结构、有上下文
```

**层级加载机制 (LOD - Level of Detail)**：

| 层级 | 名称 | 说明 |
|------|------|------|
| **L0** | 抽象层 | 仅加载摘要/标题，快速判断相关性 |
| **L1** | 概览层 | 加载关键信息，适度详情 |
| **L2** | 详细层 | 完整内容，仅在必要时加载 |

**性能对比（OpenClaw 中 OpenViking vs LanceDB）**：

| 指标 | OpenViking | LanceDB |
|------|-----------|---------|
| 任务完成率 | **52.08%** | 44.55% |
| Token 消耗 | **~2M tokens** | ~51M tokens |
| 成本降幅 | **96%** | 基线 |
| 记忆一致性 | 稳定 | 随会话衰减 |

核心优势：通过文件系统范式的结构化组织，大幅减少无效检索，将 token 消耗降低 96%。

### 5.4 混合架构模式

当前业界最前沿的做法是**混合存储架构**，而非单一依赖向量数据库：

**模式一：向量 + 文件系统（OpenViking 模式）**

```
viking://memories/          → 记忆目录
viking://resources/         → 资源目录
viking://skills/            → 技能目录
    ↓ 每个目录下
  ├── 元数据索引 (结构化)
  ├── 向量索引 (语义检索)
  └── 原始内容 (文件存储)
```

**模式二：向量 + 图数据库**

```
Agent 记忆图谱
├── 节点: 实体/概念 → 向量嵌入
├── 边: 关系/时序 → 图数据库
└── 查询: 图遍历 + 语义相似度混合检索
```

**模式三：向量 + SQL（企业常用）**

```
Agent 数据管理
├── 结构化数据 → PostgreSQL/MySQL
├── 向量索引 → pgvector / 专用向量库
├── 全文检索 → Elasticsearch
└── 联合查询 → 结构化过滤 + 语义排序
```

---

## 六、Agentic RAG：从简单检索到智能检索

传统 RAG 和 Agent 结合后的演进：

```
传统 RAG:  Query → Retrieve → Generate (线性流程)

Agentic RAG:  Query → 决策(是否检索) → 改写查询 → 多路检索
              → 结果评估 → 补充检索 → 综合生成 (非线性，可迭代)
```

关键技术：

| 技术 | 说明 |
|------|------|
| **查询改写** | Agent 在检索前优化查询语句 |
| **多集合路由** | Agent 决定查询哪个向量库/分区 |
| **结果摘要** | Agent 对检索结果进行压缩提炼 |
| **混合搜索** | 稀疏检索(关键词) + 稠密检索(向量) 结合 |

---

## 七、关键趋势（2024-2026）

1. **从纯向量到文件系统范式**：OpenViking 证明层级化组织比扁平向量库更高效（token 消耗降低 96%）
2. **混合架构成为主流**：向量 + 文件系统/图/SQL 的混合存储方案取代单一向量数据库
3. **Agentic RAG 崛起**：从线性检索演进为 Agent 驱动的迭代式智能检索
4. **Agent 原生存储**：从通用数据库转向专门为 Agent 设计的存储系统
5. **MCP 标准化**：Model Context Protocol 成为 Agent 与存储交互的标准接口
6. **多模态记忆**：文本、图像、代码等多类型数据的统一存储与检索
7. **多 Agent 隔离**：企业级多 Agent 管道中的上下文隔离与安全
8. **基准标准化**：LOCOMO 等基准测试推动评估体系成熟

---

## 八、总结与建议

### 当前格局

- **字节跳动（火山引擎）** 在 Agent 存储领域动作最大，OpenViking 是目前最完整的 Agent 上下文数据库开源方案
- **MCP 协议** 正在成为 Agent 与存储交互的事实标准
- **混合架构**（文件系统 + 向量检索）正在替代纯向量数据库成为主流
- **Mem0** 在独立记忆层领域领先，提供最广泛的集成
- **LanceDB** 作为嵌入式向量库是个人 Agent 的首选，但正在被 OpenViking 的文件系统范式超越

### 潜在方向

如果要在 `agent-storage` 项目上进行实践，可以考虑：

1. 基于 MCP 协议构建 Agent 存储中间件
2. 集成 OpenViking 的文件系统范式 + 向量检索混合架构
3. 实现多 Agent 上下文隔离与共享机制
4. 对接主流向量数据库（Milvus/ChromaDB/Pinecone）
5. 实现 LOD 层级加载，优化 token 消耗
6. 构建 Agentic RAG 管道，支持查询改写和多路检索

---

## 附录：参考链接

### 开源项目

| 项目 | 链接 |
|------|------|
| OpenViking | https://github.com/volcengine/OpenViking |
| OpenClaw | https://github.com/volcengine/OpenClaw |
| Mem0 | https://github.com/mem0ai/mem0 |
| Zep | https://github.com/getzep/zep |
| AgentFS (Turso) | https://github.com/tursodatabase/agentfs |
| Griptape | https://github.com/griptape-ai/griptape |

### MCP 存储服务

| 项目 | 链接 |
|------|------|
| MinIO AIStor MCP | https://github.com/minio/mcp-server-aistor |
| NetApp ONTAP MCP | https://github.com/NetApp/ontap-mcp |

### Agent 框架

| 框架 | 链接 |
|------|------|
| LangChain | https://github.com/langchain-ai/langchain |
| LangGraph | https://github.com/langchain-ai/langgraph |
| CrewAI | https://github.com/crewAIInc/crewAI |
| AutoGen | https://github.com/microsoft/autogen |
| Google ADK | https://github.com/google/adk-python |
| Dify | https://github.com/langgenius/dify |
| FastGPT | https://github.com/labring/FastGPT |

### 向量数据库

| 数据库 | 链接 |
|--------|------|
| LanceDB | https://github.com/lancedb/lancedb |
| ChromaDB | https://github.com/chroma-core/chroma |
| Milvus | https://github.com/milvus-io/milvus |
| Qdrant | https://github.com/qdrant/qdrant |
| Weaviate | https://github.com/weaviate/weaviate |
| Pinecone | https://www.pinecone.io |
