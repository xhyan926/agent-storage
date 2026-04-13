# OpenViking 插件详细实现机制

> 基于 volcengine/OpenViking 仓库 `examples/openclaw-plugin/` 源码分析
> 版本：v2026.3.25 | 调研时间：2026 年 4 月

---

## 目录

- [设计哲学：职责分离](#设计哲学职责分离)
- [源码结构](#源码结构)
- [四重角色注册机制](#四重角色注册机制)
- [配置系统](#配置系统)
- [身份路由与多 Agent 隔离](#身份路由与多-agent-隔离)
- [Prompt 前置召回流程（核心机制）](#prompt-前置召回流程核心机制)
- [Rerank 策略源码级详解](#rerank-策略源码级详解)
- [Session 生命周期三阶段](#session-生命周期三阶段)
- [四个暴露给 LLM 的工具](#四个暴露给-llm-的工具)
- [运行时模式（Local/Remote）](#运行时模式localremote)
- [数据流全链路](#数据流全链路)
- [设计亮点与借鉴价值](#设计亮点与借鉴价值)

---

## 设计哲学：职责分离

```
┌─────────────────────────────────────────────────────────────────┐
│                         OpenClaw                                 │
│  负责：Agent 运行时、Prompt 编排、工具执行、用户交互              │
└───────────────────────────┬─────────────────────────────────────┘
                            │ 插件接口
┌───────────────────────────┼─────────────────────────────────────┐
│        OpenViking Plugin（集成层）                                │
│  负责：长期记忆检索、会话归档、归档摘要、记忆提取                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │ HTTP
┌───────────────────────────┼─────────────────────────────────────┐
│        OpenViking Service（数据层）                               │
│  负责：viking://user/*、viking://agent/*、viking://session/*      │
│        向量索引、LOD 分层、Phase 2 记忆提取                       │
└─────────────────────────────────────────────────────────────────┘
```

**关键原则**：插件不接管 Agent 执行，只负责上下文供给。OpenClaw 保持推理和编排的控制权。

---

## 源码结构

```
examples/openclaw-plugin/
│
│  核心实现（TypeScript）
├── index.ts                    (54,874 bytes) 主入口：注册、hooks、tools、before_prompt_build
├── context-engine.ts           (41,020 bytes) 上下文引擎：assemble、afterTurn、compact、会话映射
├── client.ts                   (16,537 bytes) OpenVikingClient HTTP 客户端、本地缓存
├── config.ts                   (14,923 bytes) 配置类型、解析器、Schema、UI 提示
├── process-manager.ts          (10,923 bytes) 本地子进程管理、健康检查
├── memory-ranking.ts            (7,768 bytes) 重排序、去重、评分、注入逻辑
├── text-utils.ts               (14,814 bytes) 文本提取、清洗、对话记录检测
├── tool-call-id.ts             (10,533 bytes) 工具调用 ID 管理
├── session-transcript-repair.ts(16,057 bytes) 消息 transcript 修复/配对
│
│  配置与清单
├── package.json                  (519 bytes)  @openclaw/openviking, engine >=2026.3.7
├── openclaw.plugin.json         (7,754 bytes) 插件清单：UI 提示 + 配置 Schema
├── install-manifest.json          (732 bytes) 安装元数据、文件列表、兼容性
├── tsconfig.json                  (224 bytes)
├── vitest.config.ts               (140 bytes)
│
│  部署与运维
├── install.sh                  (80,964 bytes) 一键安装脚本
├── setup-helper/                              安装辅助
├── __tests__/                                 测试文件
├── tests/                                     额外测试
├── health_check_tools/                        流水线健康检查
├── skills/                                    技能定义
├── upgrade_scripts/                           升级/清理脚本
└── images/                                    架构图
```

**代码规模**：核心 TypeScript 约 170K bytes（9 个核心文件），以 `index.ts` 为最大单体文件。

---

## 四重角色注册机制

### 插件清单注册

**文件：`openclaw.plugin.json`**

```json
{
  "id": "openviking",
  "kind": "context-engine"
}
```

- `id: "openviking"` — 插件唯一标识
- `kind: "context-engine"` — 告诉 OpenClaw 此插件填充 contextEngine 插槽

### 包配置

**文件：`package.json`**

```json
{
  "name": "@openclaw/openviking",
  "version": "2026.3.25",
  "type": "module",
  "engines": { "openclaw": ">=2026.3.7" },
  "openclaw": {
    "extensions": ["./index.ts"]
  },
  "dependencies": { "@sinclair/typebox": "0.34.48" }
}
```

`"openclaw.extensions": ["./index.ts"]` 告诉 OpenClaw 加载 `index.ts` 作为主入口。插件安装到 `~/.openclaw/extensions/`。

### 四重角色

| 角色 | 实现接口 | 主要源文件 |
|------|---------|-----------|
| **Context Engine** | `assemble`, `afterTurn`, `compact` | `context-engine.ts` |
| **Hook Layer** | `before_prompt_build`, `session_start/end`, `agent_end`, `before_reset` | `index.ts` |
| **Tool Provider** | `memory_recall`, `memory_store`, `memory_forget`, `ov_archive_expand` | `index.ts` |
| **Runtime Manager** | Local 模式下子进程启停、健康检查 | `process-manager.ts` |

---

## 配置系统

**文件：`config.ts`（14,923 bytes）**

`MemoryOpenVikingConfig` 类型定义了所有可配置参数，每个参数都有默认值和 UI 提示：

| 参数 | 默认值 | 用途 |
|------|--------|------|
| `mode` | `"local"` | local 子进程 vs remote HTTP 客户端 |
| `configPath` | `~/.openviking/ov.conf` | OpenViking 服务配置路径 |
| `port` | `1933` | 本地服务端口 |
| `agentId` | `"default"` | Agent 身份前缀 |
| `targetUri` | `viking://user/memories` | 默认搜索目标 |
| `autoCapture` | `true` | 自动捕获对话 |
| `autoRecall` | `true` | 自动注入记忆 |
| `captureMode` | `"semantic"` | `"semantic"` 捕获所有；`"keyword"` 用触发正则 |
| `recallLimit` | `6` | 最大注入记忆数 |
| `recallScoreThreshold` | `0.15` | 注入最低分数 |
| `recallTokenBudget` | `2000` | 召回 token 预算 |
| `recallMaxContentChars` | `500` | 单条记忆最大字符数 |
| `commitTokenThreshold` | `20000` | pending_tokens 达到阈值后触发自动 commit |
| `bypassSessionPatterns` | `[]` | 完全绕过 OpenViking 的会话 key glob 列表 |
| `ingestReplyAssist` | `true` | 对话粘贴辅助 |
| `ingestReplyAssistMinSpeakerTurns` | — | 触发辅助的最少说话人轮次 |
| `ingestReplyAssistMinChars` | — | 触发辅助的最少字符数 |
| `logFindRequests` | `false` | 记录检索请求详情 |
| `emitStandardDiagnostics` | `false` | 发出标准诊断日志 |

配置系统还提供 `uiHints`（标签、帮助文本、占位符、高级标记），用于 OpenClaw 的设置界面渲染。

---

## 身份路由与多 Agent 隔离

**文件：`context-engine.ts` — `mapSessionKeyToOVSessionId()`**

### Session ID 映射算法

```
输入: sessionId 或 sessionKey
    │
    ├── sessionId 已经是 UUID？
    │   → 直接复用为 ovSessionId
    │
    ├── sessionKey 可用？
    │   │
    │   ├── 安全字符 [A-Za-z0-9_-]？
    │   │   → 直接使用: openclaw_{readable}
    │   │
    │   ├── 含不安全字符？
    │   │   → 剥离后附加 MD5 片段防碰撞:
    │   │     openclaw_{readable}_{md5short}
    │   │
    │   └── 无可读部分？
    │       → openclaw_session_{md5short}
    │
    └── 都不可用？
        → 回退到 SHA-256 稳定哈希
```

### Agent 路由

```
X-OpenViking-Agent 解析（按会话，非按进程）:

config.agentId == "default"?
    ├── 是 → 只发送 ctx.agentId
    └── 否 → 前缀拼接: <configAgentId>_<sessionAgent>
              (清洗为 [a-zA-Z0-9_-])

最终 HTTP 请求携带三个 Header:
    X-OpenViking-Account:  账户标识
    X-OpenViking-User:     用户标识
    X-OpenViking-Agent:    Agent 标识
```

### 会话绕过

`bypassSessionPatterns`（glob 模式如 `agent:*:cron:**`）允许特定会话完全绕过 OpenViking。通过 `shouldBypassSession()` 检查。

---

## Prompt 前置召回流程（核心机制）

发生在 `before_prompt_build` 钩子中：

```
用户发送消息
    │
    ▼
Step 1: extractLatestUserText()           [text-utils.ts]
    │  从 messages 或 prompt 中提取最新用户文本
    │
    ▼
Step 2: 解析路由身份                       [context-engine.ts]
    │  根据当前 sessionId/sessionKey 确定记忆空间
    │
    ▼
Step 3: quickRecallPrecheck()             [process-manager.ts]
    │  快速可用性预检，OpenViking 不在线则跳过
    │
    ▼
Step 4: 并行查询记忆                       [client.ts]
    │
    │  ┌────────────────────────────┐
    │  │  viking://user/memories    │  用户级记忆（偏好、历史）
    │  └────────────┬───────────────┘
    │               │  并行
    │  ┌────────────┴───────────────┐
    │  │  viking://agent/memories   │  Agent 级记忆（经验、技能）
    │  └────────────────────────────┘
    │
    ▼
Step 5: pickMemoriesForInjection()       [memory-ranking.ts]
    │
    │  1. buildRecallQueryProfile() — 查询意图画像
    │     - wantsPreference: 正则匹配偏好类词汇（中英文）
    │     - wantsTemporal: 正则匹配时间类词汇
    │     - tokens: 去停用词后的查询 token
    │
    │  2. rankForInjection() — 多因子加权排序
    │     - 基础分: clampScore(item.score)  (向量相似度, 0-1)
    │     - 叶子记忆加分: +0.12 (level === 2)
    │     - 事件记忆加分: +0.10 (wantsTemporal && isEvent)
    │     - 偏好记忆加分: +0.08 (wantsPreference && isPreference)
    │     - 词汇重叠加分: up to +0.20
    │
    │  3. getMemoryDedupeKey() — 去重
    │     - 非事件记忆: abstract:category:normalized_abstract
    │     - 事件记忆: uri:item.uri
    │
    │  4. 叶子优先选择 + 分数阈值过滤
    │
    │  5. recallTokenBudget (2000 tokens) 裁剪
    │     recallMaxContentChars (500 chars/条) 限制
    │
    ▼
Step 6: 注入 Prompt                       [index.ts]
       在消息前部插入:
       <relevant-memories>
         ... 选中的记忆 ...
       </relevant-memories>
```

---

## Rerank 策略源码级详解

**文件：`memory-ranking.ts`（7,768 bytes）**

这是插件最精巧的部分。`rankForInjection()` 的评分公式：

```
最终分数 = 向量相似度(0-1)
          + 叶子记忆加分(0 或 0.12)
          + 事件记忆加分(0 或 0.10)
          + 偏好记忆加分(0 或 0.08)
          + 词汇重叠加分(0 ~ 0.20)

理论最大分: 1.0 + 0.12 + 0.10 + 0.08 + 0.20 = 1.50
```

### 查询意图画像 (`buildRecallQueryProfile`)

| 意图 | 检测方式 | 影响的加分 |
|------|---------|-----------|
| `wantsPreference` | 正则匹配偏好相关词汇（中英文） | 偏好记忆 +0.08 |
| `wantsTemporal` | 正则匹配时间相关词汇（when, what time, date, yesterday 等） | 事件记忆 +0.10 |
| `tokens` | 去停用词后的查询 token 集合 | 词汇重叠加分 up to +0.20 |

### 去重策略 (`getMemoryDedupeKey`)

| 记忆类型 | 去重 Key | 说明 |
|----------|---------|------|
| 非事件记忆 | `abstract:category:normalized_abstract` | 相同摘要和分类的去重 |
| 事件/案例记忆 | `uri:item.uri` | 按 URI 精确去重 |

### 选择策略

1. **叶子优先**：优先选择 level==2 的叶子记忆
2. **分数过滤**：低于 `recallScoreThreshold`（默认 0.15）的丢弃
3. **预算裁剪**：总 token 不超过 `recallTokenBudget`（默认 2000），单条不超过 `recallMaxContentChars`（默认 500 字符）

### Transcript Ingest 辅助

当检测到用户粘贴的内容像多人对话记录时：

```
isTranscriptLikeIngest() 检测逻辑:
    │
    ├── 过滤: 移除元数据块、命令文本、纯问题文本
    ├── 检查: 说话人轮次 ≥ ingestReplyAssistMinSpeakerTurns
    ├── 检查: 文本长度 ≥ ingestReplyAssistMinChars
    │
    └── 匹配 → 插入 <ingest-reply-assist> 轻量指令
        目的: 防止模型对粘贴的对话回复 "NO_REPLY"
              而是正确触发记忆提取
```

---

## Session 生命周期三阶段

**文件：`context-engine.ts`（41,020 bytes）**

### 阶段一：`assemble()` — 会话组装

```typescript
// 伪代码
assemble(sessionKey) {
    // 从 OpenViking 读取压缩后的上下文
    sessionContext = client.readSession(ovSessionId)

    // 映射到 OpenClaw 消息格式
    messages = [
        // 1. 归档摘要 → [Session History Summary]
        { role: "system", content: sessionContext.latest_archive_overview },

        // 2. 归档索引 → [Archive Index]
        { role: "system", content: sessionContext.pre_archive_abstracts },

        // 3. 活跃消息保持原样
        ...sessionContext.active_messages,

        // 4. 工具调用格式转换
        //    assistant toolUse → toolUse 类型
        //    tool 输出 → toolResult 类型
    ]

    // 5. toolUse/toolResult 配对修复
    messages = repairToolUseResultPairing(messages)

    return { messages, estimatedTokens, systemPromptAddition? }
}
```

**OpenClaw 看到的是**："压缩历史摘要 + 归档索引 + 活跃消息"，**不是**不断增长的原始 transcript。

### 阶段二：`afterTurn()` — 增量追加

```typescript
// 伪代码
afterTurn(sessionKey, messages, prePromptMessageCount) {
    // 1. 只切片新增的消息
    newMessages = messages.slice(prePromptMessageCount)

    // 2. 过滤
    capturedText = newMessages
        .filter(msg => msg.role == "user" || msg.role == "assistant")
        .map(msg => {
            // 保留 toolUse / toolResult 内容
            // 剥离 <relevant-memories> 注入块
            // 剥离元数据噪声
            return sanitizeForCapture(msg)
        })

    // 3. 捕获决策
    if (getCaptureDecision(capturedText, captureMode)) {
        client.addSessionMessage(ovSessionId, capturedText)
        client.commitSession(ovSessionId, { wait: true })
    }

    // 4. 检查 pending_tokens
    if (pendingTokens > commitTokenThreshold) {
        // 触发异步 commit (归档生成 + Phase 2 记忆提取)
        // 不阻塞当前轮次
    }
}
```

**关键设计**：
- `captureMode` 支持两种模式：`"semantic"` 捕获所有内容；`"keyword"` 使用触发正则选择性捕获
- commit 后日志记录：archived count、memories extracted、task_id

### 阶段三：`compact()` — 同步压缩边界

```typescript
// 伪代码
compact(sessionKey) {
    // 尝试委托给 OpenClaw 内置压缩
    result = tryLegacyCompact(sessionKey)

    if (result.available) {
        return result  // 使用内置压缩
    }

    // 回退：同步 commit + 等待
    archive = client.commitSession(ovSessionId, { wait: true })
    overview = client.readArchiveOverview(archive.id)

    return {
        ok: true,
        compacted: true,
        estimatedTokens: overview.tokenCount,
        archiveId: archive.id,
        summary: overview.content
    }
}
```

### 三阶段对比

| 方法 | 阻塞性 | 触发条件 | 数据写入 | 记忆提取 |
|------|--------|---------|---------|---------|
| `assemble()` | 非阻塞 | 会话开始 | 只读 | 无 |
| `afterTurn()` | 非阻塞 | 每轮对话后 | 增量追加 | 达阈值异步触发 |
| `compact()` | 阻塞 | OpenClaw 显式触发 | 全量归档 | 同步等待完成 |

---

## 四个暴露给 LLM 的工具

### `memory_recall` — 显式长期记忆搜索

```
输入: query (查询文本)
流程:
  → client.findMemories(query)
  → postProcessMemories(): 去重 + 分数过滤
  → 返回格式化结果: category + abstract + confidence score
用途: 模型需要主动追问某个具体话题
```

### `memory_store` — 立即持久化

```
输入: text (要存储的文本)
流程:
  → client.addSessionMessage(ovSessionId, text)
  → client.commitSession(ovSessionId)
用途: 模型判断某信息需要立即持久化（不能等 afterTurn）
```

### `memory_forget` — 删除记忆

```
输入: uri (直接删除) 或 query (搜索后删除)
流程:
  有 URI → 直接按 URI 删除
  无 URI → 搜索 → 移除单个最强匹配
用途: 清理过时或错误的记忆
```

### `ov_archive_expand` — 展开归档

```
输入: archive_id (从 [Archive Index] 中获取)
流程:
  → client.expandArchive(archive_id)
  → 返回完整原始消息
用途: assemble() 返回的摘要不够详细时的逃生通道
```

**设计层次**：

```
自动层（无需模型主动调用）:
  before_prompt_build → 自动召回相关记忆

半自动层（模型按需调用）:
  memory_recall   → 自动召回不够，模型想追查
  memory_store    → 模型主动记住重要信息

逃生通道:
  ov_archive_expand → 摘要太粗，回到原始对话
  memory_forget    → 记忆有误，主动清除
```

---

## 运行时模式（Local/Remote）

**文件：`process-manager.ts`（10,923 bytes）**

### Local 模式（插件管理子进程）

```
┌─ OpenClaw Process ──────────────────────────────┐
│                                                  │
│  Plugin (Runtime Manager):                      │
│    │                                             │
│    ├── resolvePythonCommand()                    │
│    │   优先级: OPENVIKING_PYTHON → env 文件      │
│    │           → 系统默认 Python                  │
│    │                                             │
│    ├── 端口管理                                   │
│    │   配置端口 → 被占用? → 移到下一个空闲端口     │
│    │                                             │
│    ├── 清理旧进程                                 │
│    │   kill 目标端口上的残留 OpenViking 进程       │
│    │                                             │
│    ├── spawn("python", ["-m", "openviking"])     │
│    │   通过 node:child_process 启动子进程         │
│    │                                             │
│    ├── waitForHealthOrExit()                      │
│    │   轮询 /health 端点，返回 200 后标记就绪     │
│    │                                             │
│    └── localClientCache                          │
│        缓存 client 实例，防止重复创建进程          │
│        使用 localClientPendingPromises           │
│        处理并发请求                               │
│                                                  │
│  跨平台支持: IS_WIN 标志 + withTimeout() 超时    │
└──────────────────────────────────────────────────┘
```

### Remote 模式（纯 HTTP 客户端）

```
┌─ OpenClaw ──┐     HTTP     ┌─ Remote OpenViking ─┐
│              │ ──────────→ │                      │
│  纯客户端:   │             │  共享服务实例         │
│  baseUrl     │             │  多 OpenClaw 实例    │
│  apiKey      │             │  可共享同一后端       │
│  无子进程    │ ←────────── │                      │
└──────────────┘             └──────────────────────┘
```

**两种模式的上层逻辑完全相同**，区别仅在"谁负责拉起 OpenViking 服务"。

---

## 数据流全链路

```
用户消息 ──────────────────────────────────────────────────────────→
    │                                                              │
    ▼                                                              │
before_prompt_build                                               │
    ├── extractLatestUserText()     提取用户文本                   │
    ├── mapSessionKeyToOVSessionId() 解析路由身份                  │
    ├── quickRecallPrecheck()        可用性预检                    │
    ├── 并行查询 user/memories + agent/memories                    │
    ├── rankForInjection()           多因子 rerank                 │
    │     向量分 + 叶子(0.12) + 事件(0.10) + 偏好(0.08) + 词重叠(0.20) │
    ├── getMemoryDedupeKey()         去重                         │
    └── 注入 <relevant-memories>     token 预算裁剪                │
    │                                                              │
    ▼                                                              │
assemble()                                                         │
    ├── 读取: 归档摘要 + 归档索引 + 活跃消息                       │
    ├── 格式转换: toolUse / toolResult 配对修复                    │
    └── 返回重建的 OpenClaw 消息列表                               │
    │                                                              │
    ▼                                                              │
OpenClaw Agent Loop                                                │
    ├── LLM 推理 (带 <relevant-memories> + 压缩历史)              │
    ├── 可能调用工具:                                              │
    │   ├── memory_recall: 主动追查记忆                            │
    │   ├── memory_store:  立即记住重要信息                        │
    │   ├── memory_forget: 清除过时记忆                            │
    │   └── ov_archive_expand: 展开归档详情                       │
    └── 生成回复                                                   │
    │                                                              │
    ▼                                                              │
afterTurn()                                                        │
    ├── 切片新增消息 (prePromptMessageCount 之后)                  │
    ├── sanitizeForCapture(): 剥离注入块和噪声                    │
    ├── getCaptureDecision(): semantic/keyword 模式判断            │
    ├── client.addSessionMessage()  追加到 OpenViking session      │
    ├── client.commitSession()      提交当前轮次                   │
    └── pending_tokens > 20000? → commit(wait=false) 异步触发      │
    │                                                              │
    ▼                                                              │
compact() (OpenClaw 触发压缩时)                                   │
    ├── tryLegacyCompact() 尝试委托内置压缩                       │
    ├── commit(wait=true)   同步等待归档完成                       │
    ├── Phase 2 记忆提取 (提取用户偏好/Agent 经验到长期记忆)        │
    └── 返回归档摘要 + 索引 + token 估算                           │
    │                                                              │
    ▼                                                              │
用户收到回复 ← ← ← ← ← ← ← ← ← ← ← ← ← ← ← ← ← ← ← ← ← ←
```

---

## 设计亮点与借鉴价值

| 设计点 | 源码实现 | 为什么这样设计 | 借鉴价值 |
|--------|---------|---------------|---------|
| **异步 commit + 同步 compact** | afterTurn 异步写入，compact 同步等待 | 兼顾性能和可靠性 | 所有 Agent 框架都可复用 |
| **多因子 rerank** | 向量 + 叶子(0.12) + 事件(0.10) + 偏好(0.08) + 词重叠(0.20) | 比纯向量排序更精准 | 加权策略可调参 |
| **归档索引 + 展开** | 默认摘要，ov_archive_expand 逃生通道 | 平衡 token 消耗和信息完整性 | LOD 分层思想的具体实现 |
| **Transcript ingest 辅助** | 说话人轮次 + 长度阈值检测 | 用户贴聊天记录时自动提取记忆 | 处理非结构化输入的好模式 |
| **身份按会话解析** | UUID/SHA-256/前缀拼接，非固定 agent ID | 多 Agent 安全隔离 | 企业级多 Agent 必备 |
| **可用性预检** | quickRecallPrecheck() → 不在线则跳过 | 优雅降级，不阻塞 prompt | 插件式架构的标准做法 |
| **剥离注入块** | sanitizeForCapture() 移除 `<relevant-memories>` | 防止记忆自引用循环 | 所有记忆系统都需要 |
| **Local/Remote 双模式** | process-manager.ts vs 纯 HTTP 客户端 | 个人开发用 Local，企业用 Remote | 灵活适配不同规模 |
| **查询意图画像** | wantsPreference + wantsTemporal 正则检测 | 让不同类型查询偏好不同记忆 | 可扩展为更复杂的意图识别 |
| **captureMode 语义/关键词** | semantic 捕获所有，keyword 触发正则 | 控制 token 消耗 vs 信息完整性的平衡 | 成本敏感场景的实用设计 |

---

## 参考来源

- [OpenViking GitHub](https://github.com/volcengine/OpenViking)
- [OpenViking OpenClaw Plugin README](https://github.com/volcengine/OpenViking/blob/main/examples/openclaw-plugin/README.md)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw Memory 文档](https://github.com/openclaw/openclaw/blob/main/docs/concepts/memory.md)
