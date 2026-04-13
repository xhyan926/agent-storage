# Agent Storage 架构全景图

本文档以可视化方式呈现 Agent Storage 领域的架构全景。

## 1. 市场格局

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Agent Storage 市场格局                         │
├─────────────┬────────────────┬──────────────┬──────────────────────┤
│  云计算厂商  │   存储厂商     │  大模型厂商   │   Agent 框架/平台    │
├─────────────┼────────────────┼──────────────┼──────────────────────┤
│ AWS         │ MinIO          │ Anthropic    │ LangChain/LangGraph  │
│ Google      │ Pure Storage   │ OpenAI       │ CrewAI               │
│ Azure       │ NetApp         │ Google       │ AutoGen (Microsoft)  │
│ 阿里云      │ Dell/EMC       │ 智谱 AI      │ Dify                 │
│ 火山引擎    │ Ceph (IBM)     │ 月之暗面     │ FastGPT              │
│ 华为云      │                │ 百川智能     │ Mem0 / Zep           │
└─────────────┴────────────────┴──────────────┴──────────────────────┘
```

## 2. 混合存储架构（业界主流模式）

```
                    ┌──────────────────────┐
                    │    Agent 应用层       │
                    │  (多 Agent 协作)      │
                    └──────────┬───────────┘
                               │ MCP / API
                    ┌──────────┴───────────┐
                    │   存储中间件 / 编排层  │
                    │  (上下文管理 + LOD)    │
                    └──────────┬───────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
    ┌─────────▼──────┐ ┌──────▼───────┐ ┌──────▼──────┐
    │  向量存储层     │ │ 结构化存储层  │ │ 文件存储层   │
    │  (语义检索)     │ │ (元数据/关系) │ │ (产物/配置)  │
    ├────────────────┤ ├──────────────┤ ├─────────────┤
    │ Milvus         │ │ PostgreSQL   │ │ S3/MinIO    │
    │ ChromaDB       │ │ MySQL        │ │ LocalFS     │
    │ Pinecone       │ │ Cosmos DB    │ │ S3FS        │
    │ LanceDB        │ │ SQLite       │ │ Artifacts   │
    │ Qdrant         │ │              │ │             │
    │ Weaviate       │ │              │ │             │
    └────────────────┘ └──────────────┘ └─────────────┘
```

## 3. OpenViking 文件系统范式

```
viking://                                    ← 根命名空间
├── memories/                                ← 记忆目录
│   ├── short-term/                          ← 短期记忆
│   │   └── session_{id}/                    ← 按会话隔离
│   ├── long-term/                           ← 长期记忆
│   │   ├── preferences/                     ← 用户偏好
│   │   └── insights/                        ← 洞察总结
│   └── episodic/                            ← 情景记忆
│       └── {timestamp}_{event}.ctx          ← 按时间组织
├── resources/                               ← 资源目录
│   ├── knowledge/                           ← 知识库
│   │   ├── L0_summary.ctx                   ← 抽象层 (LOD)
│   │   ├── L1_overview.ctx                  ← 概览层 (LOD)
│   │   └── L2_detail.ctx                    ← 详细层 (LOD)
│   └── documents/                           ← 文档资源
└── skills/                                  ← 技能目录
    ├── coding/                              ← 编程技能
    └── analysis/                            ← 分析技能

LOD 加载流程:
  Query → L0 (判断相关性) → L1 (获取概览) → L2 (加载详情)
           ↓ 不相关则跳过      ↓ 已足够则停止     ↓ 按需加载
```

## 4. Agent 记忆分类体系

```
Agent Memory
│
├── 短期记忆 (Short-term)
│   ├── 当前任务上下文缓冲区
│   ├── 会话内对话历史
│   └── 临时工作变量
│
├── 长期记忆 (Long-term)
│   ├── 向量数据库持久化
│   ├── 跨会话用户偏好
│   └── 累积知识库
│
├── 情景记忆 (Episodic)
│   ├── 特定事件记录
│   ├── 交互历史片段
│   └── 时间线组织
│
├── 语义记忆 (Semantic)
│   ├── 知识和事实
│   ├── 概念关系图
│   └── 文档知识库
│
└── 过程记忆 (Procedural)
    ├── 学到的技能/流程
    ├── 工具使用经验
    └── 任务执行模板
```

## 5. Agentic RAG 流程

```
                    ┌─────────┐
                    │  Query   │
                    └────┬────┘
                         │
                    ┌────▼────┐
                    │ 决策节点 │ ──── 不需要检索 ───→ 直接生成
                    └────┬────┘
                         │ 需要检索
                    ┌────▼────┐
                    │ 查询改写 │
                    └────┬────┘
                         │
              ┌──────────┼──────────┐
              │          │          │
         ┌────▼───┐ ┌───▼────┐ ┌──▼───┐
         │ 向量库  │ │ 关键词  │ │ 图DB  │
         │ 检索   │ │ 检索    │ │ 检索  │
         └────┬───┘ └───┬────┘ └──┬───┘
              │         │         │
              └─────────┼─────────┘
                        │
                   ┌────▼────┐
                   │ 结果评估 │ ──── 不充分 ───→ 补充检索 (循环)
                   └────┬────┘
                        │ 充分
                   ┌────▼────┐
                   │ 综合生成 │
                   └────┬────┘
                        │
                   ┌────▼────┐
                   │  结果    │
                   └─────────┘
```

## 6. 厂商技术栈对比

```
┌─────────────┬───────────────────────────────────────────────────┐
│ 厂商        │ 技术栈                                            │
├─────────────┼───────────────────────────────────────────────────┤
│ AWS         │ Bedrock AgentCore + S3 Vectors + MemoryDB         │
│ Google      │ Vertex AI Agent Engine + Firestore + ADK          │
│ Azure       │ AI Foundry + Cosmos DB + AutoGen                  │
│ 阿里云      │ AgentBay + Tablestore + 百炼 + PolarDB            │
│ 火山引擎    │ OpenViking + OpenClaw + M3-Agent                  │
│ 华为云      │ 盘古 Agent + Versatile + OceanStor                │
│ Anthropic   │ Claude Memory (4层) + MCP                         │
│ OpenAI      │ ChatGPT Memory (图+向量+KV)                       │
│ LangChain   │ LangGraph + LangMem + ChromaDB                    │
│ CrewAI      │ Unified Memory + ChromaDB + SQLite                │
│ Mem0        │ 图 + 向量 + KV 混合存储                            │
│ Dify        │ Memory Block + Variable Assigner                  │
└─────────────┴───────────────────────────────────────────────────┘
```
