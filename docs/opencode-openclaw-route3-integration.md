# OpenCode & OpenClaw 与路线三的结合分析

> 调研时间：2026 年 4 月 | 版本：v1.0

---

## 目录

- [重要更正：OpenClaw 的归属](#重要更正openclaw-的归属)
- [两个项目当前状态对比](#两个项目当前状态对比)
- [OpenClaw：已经走在路线三上](#openclaw已经走在路线三上)
- [OpenCode：路线三改造的空白画布](#opencode路线三改造的空白画布)
- [具体结合方案](#具体结合方案)
- [两者的互补关系](#两者的互补关系)
- [量化预期收益](#量化预期收益)
- [总结](#总结)

---

## 重要更正：OpenClaw 的归属

**OpenClaw 并非字节跳动/Volcengine 的产品。** 它是由奥地利开发者 Peter Steinberger 开发的开源个人 AI 助手平台（`github.com/openclaw/openclaw`，MIT 许可证）。字节跳动/火山引擎是 **OpenClaw 生态的核心贡献者**，为其构建了：

- **OpenViking**：上下文数据库（路线三的核心组件）
- **ArkClaw**：基于火山引擎的云托管版本

这种"独立开源项目 + 大厂贡献核心插件"的模式，使得 OpenClaw 成为路线三技术验证的理想平台。

---

## 两个项目当前状态对比

| 维度 | OpenCode | OpenClaw |
|------|----------|----------|
| **定位** | Go 编写的终端 AI 编程助手（类 Claude Code） | Python 的个人 AI 助手平台 |
| **存储方案** | SQLite（对话历史） + 文件系统（上下文） | 内置 memory-core + 多后端插件 |
| **MCP 支持** | 原生支持（stdio/SSE） | 支持但作者倾向 CLI |
| **上下文管理** | 自动压缩（compaction） | OpenViking 插件（LOD + 会话归档） |
| **核心痛点** | **compaction 后丢失上下文**（社区最大抱怨） | 多 Agent 编排复杂度高 |
| **多 Agent** | 内置 3 种 Agent（coder/task/title） | 广播组 + 多 Agent 路由 |
| **路线三成熟度** | **未开始**（SQLite + compaction） | **已完成**（OpenViking 插件生产就绪） |

---

## OpenClaw：已经走在路线三上

OpenClaw 是**路线三最成熟的实践案例**。它不仅集成了 OpenViking，还支持多种记忆后端：

### OpenClaw 的记忆后端生态

| 后端 | 类型 | 关键特性 |
|------|------|---------|
| **memory-core**（默认） | 内置 | SQLite；关键词 + 向量 + 混合搜索；零配置 |
| **Markdown 文件** | 内置 | MEMORY.md（长期）、daily notes、DREAMS.md（实验性） |
| **QMD** | 内置 | Query Markdown Documents；本地优先 + reranking |
| **OpenViking** | 插件 | 上下文数据库；L0/L1/L2 分层加载；文件系统范式 |
| **LanceDB** | 插件/社区 | 嵌入式本地向量库 |
| **Redis** | 插件/社区 | 网络可访问的 Agent 记忆服务器 |
| **Cognee** | 插件/社区 | 知识图谱结构化记忆 |
| **Mem0** | 插件/社区 | AI 原生跨会话记忆 + 用户建模 |
| **Honcho** | 插件 | 多 Agent 感知的跨会话记忆 |

### OpenViking 插件架构详解

```
OpenClaw Gateway
┌──────────────────────────────────────────────────────┐
│  Plugin System (Slots)                                │
│  ┌──────────────────────────────────────────────────┐ │
│  │     contextEngine Slot → OpenViking              │ │
│  │                                                   │ │
│  │  四重角色:                                        │ │
│  │  1. Context Engine: assemble/afterTurn/compact   │ │
│  │  2. Hook Layer: before_prompt_build 等           │ │
│  │  3. Tool Provider: 4 个记忆工具                   │ │
│  │  4. Runtime Manager: 本地子进程管理               │ │
│  │                                                   │ │
│  │  自动召回流程 (before_prompt_build):              │ │
│  │    → 提取用户文本                                 │ │
│  │    → 并行查询 viking://user/memories              │ │
│  │                + viking://agent/memories          │ │
│  │    → 去重 + 阈值过滤 + rerank                     │ │
│  │    → 注入 <relevant-memories> 块                 │ │
│  └──────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────┘
         │                           │
    ┌────▼────┐               ┌──────▼──────┐
    │  Local  │               │   Remote    │
    │  Mode   │               │   Mode      │
    │ (子进程) │               │ (HTTP API)  │
    └─────────┘               └─────────────┘
```

### Session 生命周期三层模型

| 阶段 | 方法 | 职责 | 阻塞性 |
|------|------|------|--------|
| 会话组装 | `assemble()` | 从 OpenViking 读回压缩历史 → 归档摘要 + 索引 + 活跃消息 | 非阻塞 |
| 轮次追加 | `afterTurn()` | 只追加增量 → 达到 token 阈值后**异步** commit | 非阻塞 |
| 显式压缩 | `compact()` | **同步** commit + 阻塞等待归档完成 | 阻塞 |

关键设计：OpenClaw 看到的不是"不断增长的原始 transcript"，而是"压缩历史摘要 + 归档索引 + 活跃消息"。

### Rerank 策略（非纯向量排序）

OpenViking 的 rerank 逻辑不仅依赖向量相似度，还考虑：

- 是否是叶子记忆（level == 2）
- 是否是偏好型记忆
- 是否是事件型记忆
- 与当前查询的词汇重叠度

### 暴露给 LLM 的 4 个记忆工具

| Tool | 说明 | 典型使用场景 |
|------|------|-------------|
| `memory_recall` | 显式长期记忆搜索 | Agent 主动查询历史决策 |
| `memory_store` | 写入 + 触发 commit | 立即持久化重要信息 |
| `memory_forget` | 按 URI 删除或搜索删除 | 清理过时记忆 |
| `ov_archive_expand` | 展开具体归档 | 摘要不够细时回到原始对话 |

### 内置记忆机制（不依赖 OpenViking）

即使不使用 OpenViking，OpenClaw 也有完善的内置记忆：

- **MEMORY.md**：持久化长期事实/偏好，会话开始时自动加载
- **Daily notes**：`memory/YYYY-MM-DD.md`，今天 + 昨天自动加载
- **DREAMS.md**（实验性）：后台记忆整合，通过评分/召回频率门控
- **Auto memory flush**：compaction 前自动保存重要上下文
- **Dreaming**（实验性）：短时信号 → 长期记忆的后台整合，支持人工审核

### OpenClaw 当前局限

| 局限 | 说明 |
|------|------|
| 时间分散处理 | 时间相关逻辑分散在 Gateway Session、Memory、LLM 三层，无统一时序管理中心 |
| 历史不可逆性 | 现有历史记录支持修改/删除，无法保证时间线单向性，审计合规困难 |
| 无隐含状态 | "模型只记得保存到磁盘的内容" — 记忆写入失败 = 永久丢失 |
| 压缩粒度 | 默认用户无 `ov_archive_expand` 等效工具，摘要过粗时无法回退 |
| 安全隔离 | Gateway、Tools、Agent 在单进程中运行，记忆/上下文数据无隔离层 |

---

## OpenCode：路线三改造的空白画布

### 当前架构

OpenCode 是 Go 编写的终端 AI 编程助手，架构如下：

```
┌────────────────────────────────────────────┐
│  CLI Entry (cmd/root.go)                   │
└───────────────────┬────────────────────────┘
                    │
     ┌──────────────┴──────────────┐
     ▼                             ▼
┌──────────┐              ┌──────────────┐
│ Config   │              │  TUI Layer   │
│ (.json)  │              │ (Bubble Tea) │
└────┬─────┘              └──────┬───────┘
     │                           │
     ▼                           ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│   LLM    │  │ App Logic│  │ Database │
│ Layer    │  │          │  │ (SQLite) │
└────┬─────┘  └──────────┘  └──────────┘
     │
┌────┴────┬──────────┬──────────┐
▼         ▼          ▼          ▼
Provider  Tools      LSP        MCP
(多厂商)  (File/Bash) (代码智能) (stdio/SSE)
```

### 存储方案

- **SQLite 数据库**：`~/.local/share/opencode/opencode.db`
- **表结构**：conversations、messages、tool_calls、files、context
- **自动压缩**：对话超过上下文窗口时触发 compaction（**有损**）

### 核心痛点：Compaction 丢数据

这是 OpenCode 社区公认的**最大问题**：

- [Reddit: "I built a plugin to fix OpenCode's most annoying problem — losing context"](https://www.reddit.com/r/opencodeCLI/comments/1sgx0ld/)
- [GitHub Issue #14259: 让 agent 能在 compaction 后查询历史](https://github.com/anomalyco/opencode/issues/14259)
- [Context Mode 插件](https://github.com/mksglu/context-mode)：社区方案，用独立 SQLite 持久化事件日志

### 改造方向

```
OpenCode 当前:                         改造后:
┌───────────────────────┐             ┌───────────────────────┐
│  Config → LLM → Tools │             │  Config → LLM → Tools │
│          ↓             │             │       ↓       ↓       │
│   SQLite (对话存储)    │             │  ┌─────────────────┐  │
│   Auto-compaction      │             │  │ Memory Layer    │  │
│   (压缩丢数据)         │             │  │ (MCP / 内嵌)    │  │
└───────────────────────┘             │  ├─────────────────┤  │
                                      │  │ before: 召回     │  │
                                      │  │ after: 增量写入   │  │
                                      │  │ compact: 同步归档 │  │
                                      │  └────────┬────────┘  │
                                      │           │           │
                                      │  ┌────────▼────────┐  │
                                      │  │ SQLite + 记忆   │  │
                                      │  │ 中间件           │  │
                                      │  └─────────────────┘  │
                                      └───────────────────────┘
```

---

## 具体结合方案

### 方案 A：通过 MCP 协议桥接（最小侵入）

OpenCode 已原生支持 MCP，最简单的路线是开发一个 **Memory MCP Server**：

```
OpenCode ← MCP (stdio/SSE) → Memory MCP Server → Mem0/OpenViking/Zep
```

**需要实现的 MCP Tools：**

| Tool | 说明 | 对标 OpenClaw |
|------|------|--------------|
| `memory_recall` | 语义搜索长期记忆 | `memory_recall` |
| `memory_store` | 主动存储重要事实 | `memory_store` |
| `memory_forget` | 删除指定记忆 | `memory_forget` |
| `session_archive` | 归档当前会话 | `ov_archive_expand` |

**优势**：零修改 OpenCode 源码，只需在 `.opencode.json` 中配置 MCP Server。

**局限**：MCP 是工具层，无法拦截 OpenCode 的 compaction 流程。

### 方案 B：Fork OpenCode + 嵌入记忆层（深度集成）

参考 OpenClaw 的插件架构，在 OpenCode 的消息流中嵌入记忆管理：

| 改造点 | 当前行为 | 改造后 |
|--------|---------|--------|
| compaction 前 | 直接摘要 → 丢数据 | 写入 OpenViking → 生成归档摘要 + 保留索引 |
| prompt 组装 | 只加载最近 N 条 + compaction 摘要 | 自动召回语义相关记忆 + 用户偏好 |
| 跨会话 | 每个会话独立 | 会话结束自动提取关键事实 → 写入长期记忆 |

### 方案 C：独立记忆 MCP Server（自建，类似 Context Mode 增强版）

社区已有 Context Mode 插件先例，可在此基础上升级为路线三：

| 能力 | Context Mode（现有） | 路线三升级 |
|------|---------------------|-----------|
| 存储方式 | SQLite 事件日志 | 向量数据库语义索引 |
| 检索方式 | 关键词 | 语义召回 + rerank |
| 分层加载 | 无 | LOD 按需加载 |
| 记忆提取 | 无 | 自动提取关键事实 |
| 跨会话 | 无 | 跨会话 + 跨项目 |

---

## 两者的互补关系

```
                    ┌─────────────────────┐
                    │    路线三记忆中间件    │
                    │  (OpenViking/Mem0)   │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                                 │
    ┌─────────▼──────────┐          ┌──────────▼─────────┐
    │      OpenCode       │          │      OpenClaw       │
    │                      │          │                      │
    │ 编程场景：            │          │ 通用助手场景：        │
    │ - 代码上下文记忆      │          │ - 用户偏好记忆       │
    │ - 项目结构理解        │          │ - 会话历史归档       │
    │ - 重构决策追踪        │          │ - 多 Agent 协作     │
    │ - Bug 修复经验       │          │ - 自进化记忆        │
    │                      │          │                      │
    │ 接入方式:             │          │ 接入方式:            │
    │ 1. MCP Server (快)   │          │ OpenViking Plugin   │
    │ 2. Fork + 嵌入 (深)  │          │ (已实现)            │
    └──────────────────────┘          └──────────────────────┘
```

**共享同一记忆中间件后的跨平台记忆共享**：
- 在 OpenClaw 里积累的项目知识，OpenCode 编码时也能召回
- OpenCode 的代码上下文理解可以增强 OpenClaw 的项目级对话

---

## 量化预期收益

### OpenCode 改造收益

| 指标 | 当前 (SQLite + compaction) | 接入路线三后 | 改善幅度 |
|------|--------------------------|------------|---------|
| 长会话 token 消耗 | 线性增长（全量或压缩丢数据） | LOD 按需加载 | **降低 90-96%** |
| compaction 后信息保留 | 摘要（有损） | 归档索引 + 可展开 | **接近无损** |
| 跨会话记忆 | 无 | 语义检索长期记忆 | **从 0 到 1** |
| 跨项目知识共享 | 无 | 统一记忆层 | **从 0 到 1** |

### OpenClaw 已验证的收益（OpenViking 基准数据）

| 配置 | 任务完成率 | 总输入 Token |
|------|-----------|-------------|
| OpenClaw (memory-core only) | 35.65% | 24,611,530 |
| OpenClaw + LanceDB | 44.55% | 51,574,530 |
| **OpenClaw + OpenViking (+memory-core)** | **51.23%** | **2,099,622** |
| **OpenClaw + OpenViking (-memory-core)** | **52.08%** | **4,264,396** |

> 来源：[OpenViking GitHub README](https://github.com/volcengine/OpenViking)

---

## 总结

| 维度 | OpenClaw | OpenCode |
|------|----------|----------|
| 路线三成熟度 | **已完成**（OpenViking 插件生产就绪） | **未开始**（SQLite + compaction） |
| 最佳结合方式 | 继续深化（图记忆、多模态） | MCP Server 快速接入 → 长期 Fork 深度集成 |
| 可借鉴价值 | 插件架构是路线三的**最佳参考实现** | Go + MCP 的技术栈是**编程 Agent 的蓝海** |
| 核心价值 | 证明了路线三的可行性和效果（96% token 降低） | 验证路线三在编程场景下的增量价值 |

**OpenClaw 是路线三的"教科书"，OpenCode 是路线三的"试验田"。**

---

## 参考来源

- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw Memory 文档](https://github.com/openclaw/openclaw/blob/main/docs/concepts/memory.md)
- [OpenViking GitHub](https://github.com/volcengine/OpenViking)
- [OpenViking OpenClaw Plugin README](https://github.com/volcengine/OpenViking/blob/main/examples/openclaw-plugin/README.md)
- [OpenCode Architecture (Mintlify)](https://mintlify.com/opencode-ai/opencode/core-concepts/architecture)
- [OpenCode GitHub](https://github.com/opencode-ai/opencode)
- [Context Mode 插件](https://github.com/mksglu/context-mode)
- [Reddit: Fix OpenCode context loss](https://www.reddit.com/r/opencodeCLI/comments/1sgx0ld/)
- [OpenClaw Multi-Agent 部署指南](https://medium.com/h7w/openclaw-multi-agent-deployment-from-single-agent-to-team-architecture-the-complete-path-353906414fca)
- [OpenClaw 安全分析 (arXiv)](https://arxiv.org/html/2603.27517v1)
