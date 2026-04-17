# Agent Storage

Agent Storage / Agent Filesystem 调研与实验项目。

## 文档索引

| 文档 | 说明 |
|------|------|
| [docs/research-report.md](docs/research-report.md) | 业界调研报告（OpenViking、主流厂商、架构模式、向量数据库结合方案） |
| [docs/local-disk-vs-memory-middleware.md](docs/local-disk-vs-memory-middleware.md) | 本地磁盘 vs 独立记忆中间件：场景化对比分析（含量化数据） |
| [docs/openviking-plugin-deep-dive.md](docs/openviking-plugin-deep-dive.md) | OpenViking 插件详细实现机制（源码级分析） |
| [docs/opencode-openclaw-route3-integration.md](docs/opencode-openclaw-route3-integration.md) | OpenCode & OpenClaw 与路线三的结合分析 |
| [docs/architecture/landscape.md](docs/architecture/landscape.md) | 架构全景图（ASCII 可视化） |
| [docs/implementation-plan.md](docs/implementation-plan.md) | AI Storage Service 实施计划（基于 OpenViking 二次开发） |

## 流程图（Excalidraw）

可在 [excalidraw.com](https://excalidraw.com) 中打开编辑。

| 图名 | 说明 |
|------|------|
| [01-openviking-data-flow-full-pipeline.excalidraw](docs/diagrams/01-openviking-data-flow-full-pipeline.excalidraw) | OpenViking 插件数据流全链路（用户消息 → before_prompt_build → assemble → Agent Loop → afterTurn → compact → 回复） |
| [02-session-lifecycle-three-phases.excalidraw](docs/diagrams/02-session-lifecycle-three-phases.excalidraw) | Session 生命周期三阶段（assemble / afterTurn / compact 职责与阻塞关系对比） |
| [03-rerank-multi-factor-scoring.excalidraw](docs/diagrams/03-rerank-multi-factor-scoring.excalidraw) | Rerank 多因子评分流程（查询意图画像 → 五因子加权评分 → 去重 → 选择） |
| [04-hybrid-storage-architecture.excalidraw](docs/diagrams/04-hybrid-storage-architecture.excalidraw) | 混合存储架构对比（向量+文件系统 / 向量+图 / 向量+SQL 三种模式） |
| [05-agentic-rag-flow.excalidraw](docs/diagrams/05-agentic-rag-flow.excalidraw) | Agentic RAG 流程（决策 → 查询改写 → 多路检索 → 结果评估 → 可迭代补充检索 → 综合） |
| [06-opencode-integration-options-comparison.excalidraw](docs/diagrams/06-opencode-integration-options-comparison.excalidraw) | OpenCode 接入路线三方案对比（MCP 桥接 / Fork+嵌入 / 自建 MCP Server） |
| [07-ai-storage-overall-architecture.excalidraw](docs/diagrams/07-ai-storage-overall-architecture.excalidraw) | AI Storage Service 整体架构图（四层：Agent 框架 → API Gateway → OpenViking Core → 自有存储） |
| [08-agent-openviking-llm-full-interaction.excalidraw](docs/diagrams/08-agent-openviking-llm-full-interaction.excalidraw) | Agent + OpenViking + LLM 全链路交互时序图（四阶段：初始化 → 推理 → 追加 → 压缩） |
