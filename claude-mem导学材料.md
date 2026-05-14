# Claude-Mem — 导学指南

> 原始项目：https://github.com/thedotmack/claude-mem

## 项目简介

**Claude-Mem 是 Claude Code 的"私人日记本"。**

这个项目解决一个很具体的问题：每次你新开一个 Claude Code 会话，Claude 不记得之前和你一起做过什么。你每次都要重新解释项目结构、上次做到哪里了、有哪些坑等等。

Claude-Mem 的做法是：
1. **自动记录**：每次 Claude 使用工具（读文件、编辑、执行命令），它自动记录一条简短"观察笔记"
2. **AI 压缩**：用 AI 把原始工具调用数据压缩成结构化的记忆（标题 + 叙述 + 事实 + 概念标签）
3. **自动注入**：下次你在同一个项目开新会话，相关记忆自动出现在 Claude 的上下文中
4. **向量搜索**：内置 ChromaDB + FTS5 全文搜索，能按语义查找历史记忆

一句话：**装上就忘不了，每次新会话都像续写上一段对话。**

---

## 核心概念

### 什么是 Observation（观察）？

Observation 是 claude-mem 记忆的基本单元。每次 Claude 使用一个工具（比如读了一个文件、编辑了一段代码），系统会捕获这个事件，然后交给一个 AI 模型来"压缩"：

```
原始数据：{ tool: "Edit", file: "server.ts", old: "...", new: "..." }
       ↓ AI 压缩
Observation：{
  type: "bugfix",
  title: "修复 server.ts 中的端口绑定错误",
  narrative: "将硬编码的端口 3000 改为从环境变量 PORT 读取...",
  facts: ["端口号不能硬编码", "使用 process.env.PORT"],
  concepts: ["server-config", "environment-variables"],
  files: ["server.ts"]
}
```

### 什么是 Progressive Disclosure（渐进式披露）？

这是一个非常聪明的设计：记忆不是一次性全部塞进上下文的（那样太费 token），而是分三层逐步加载：

1. 先加载一个"目录"——只有 ID、时间、标题、类型（约 50-100 tokens/条）
2. 如果觉得某条记忆相关，再加载它的"时间线上下文"
3. 最后才加载完整的记忆内容（约 500-1000 tokens/条）

这样大约能省 10 倍的 token 消耗，把昂贵的上下文窗口用在刀刃上。

### 什么是生命周期钩子（Lifecycle Hooks）？

Claude Code 有 6 个"钩子"事件，claude-mem 在每个事件上挂了处理逻辑：

| 钩子事件 | 触发时机 | claude-mem 做了什么 |
|---------|---------|-------------------|
| Setup | Claude Code 启动 | 版本检查 |
| SessionStart | 新会话开始 | 注入历史记忆到上下文 |
| UserPromptSubmit | 用户发消息 | 注册会话，启动 AI 压缩器 |
| PreToolUse | 工具使用前 | 提供文件上下文信息 |
| PostToolUse | 工具使用后 | 捕获工具调用数据，排队等待压缩 |
| Stop | 会话结束 | 生成会话摘要，排空处理队列 |

### 什么是 Bun Bridge？

Claude Code 的钩子系统只能调用 Node.js 脚本。但 claude-mem 的 worker 进程跑在 Bun 上（Bun 是一种比 Node.js 更快的 JavaScript 运行时，原生支持 SQLite）。为了桥接两者，claude-mem 设计了一个"桥接脚本"——Node 脚本启动后，自动查找系统中的 Bun 二进制文件，然后用 Bun 来运行实际的 worker 代码。

### 什么是优雅降级（Graceful Degradation）？

claude-mem 的核心设计哲学：**Worker 出问题绝不能阻塞 Claude Code 的正常使用**。

- 如果 Worker 没启动 → 静默跳过，Claude 照样工作
- 如果网络超时 → 返回 0（非阻塞错误码），Claude 继续
- 只有代码 bug（如 TypeError）才返回错误码 2（需要修复）

---

## 项目结构

```
claude-mem/
├── src/                          # 所有 TypeScript 源代码
│   ├── services/
│   │   ├── worker-service.ts     # 主入口—— WorkerService 类
│   │   ├── worker/               # 核心 Worker 逻辑
│   │   │   ├── SessionManager    # 会话生命周期管理
│   │   │   ├── SearchManager     # 搜索编排
│   │   │   └── sdk-agent.ts      # AI 压缩器（Claude Agent SDK）
│   │   ├── sqlite/               # SQLite 数据层
│   │   │   ├── Database.ts       # 主数据库（WAL 模式）
│   │   │   ├── Observations.ts   # 观察笔记存储
│   │   │   ├── Summaries.ts      # 会话摘要存储
│   │   │   └── Migrations.ts     # 数据库迁移
│   │   ├── sync/                 # ChromaDB 向量同步
│   │   ├── context/              # 上下文注入逻辑
│   │   └── infrastructure/       # 进程管理、健康监控
│   ├── hooks/                    # 钩子处理函数
│   │   └── hook-command.ts       # 钩子命令分发器
│   ├── npx-cli/                  # CLI 命令（install, search, server...）
│   ├── ui/viewer/                # Web 记忆浏览器（localhost:37777）
│   └── supervisor/               # 进程管理器
├── plugin/                       # 已编译的插件文件
│   ├── hooks/hooks.json          # 6 个钩子定义
│   ├── scripts/                  # bun-runner 桥接 + worker 二进制
│   ├── skills/                   # 13 个技能定义
│   └── ui/viewer.html            # 单文件 Web 浏览器
├── CLAUDE.md                     # 项目自身的开发指南
├── docs/                         # 架构文档
│   ├── architecture-overview.md  # 系统架构全景
│   └── SESSION_ID_ARCHITECTURE.md # 双会话 ID 设计
└── README.md                     # 完整使用文档
```

---

## 值得借鉴的地方

### 1. 双会话 ID 架构

claude-mem 使用两个独立 ID：

- `contentSessionId`：Claude Code 的用户会话 ID（全程不变）
- `memorySessionId`：AI 压缩器的内部会话 ID（Worker 重启时会变）

记忆数据按 `memorySessionId` 存储，但通过 `contentSessionId` 关联。这样即使压缩器进程崩溃重启，记忆数据也不会丢失——新进程会检测到 "之前已经有一个 memorySessionId，需要恢复续写"。

**对你的启示**：miao_v2 的记忆系统也可能面临 Agent 进程重启的问题。参考双 ID 设计，把"用户会话"和"处理会话"分开，可以保证进程崩溃后的记忆连续性。

### 2. 内容哈希去重

claude-mem 用 `SHA256(session_id + title + narrative)[:16]` 生成 16 字符哈希。如果 30 秒内出现相同哈希，自动跳过重复写入。

**对你的启示**：miao_v2 的记忆系统可能产生重复记忆（同一件事被多次记录）。加入内容哈希去重可以防止记忆膨胀。

### 3. 三层搜索工作流

```
search（目录） → timeline（时间线） → get_observations（全文）
   50-100t/条          上下文              500-1000t/条
```

这是 token 预算管理的典范。

**对你的启示**：miao_v2 的混合记忆评分管道（SQLite + FTS5 + 时间衰减 + 混合评分）可以叠加这种"渐进式加载"策略——先用轻量查询筛选 Top-N，再加载完整内容。

### 4. 多 AI 供应商容错

claude-mem 的观察生成优先级：Claude → Gemini → OpenRouter → 放弃。一个供应商挂了自动接下一个。

**对你的启示**：miao_v2 的 CLAUDE.md 提到了 DeepSeek 主用 + 备用 LLM，但缺少自动 fallback 逻辑。claude-mem 的供应商容错链是一个很好的实现参考。

### 5. <private> 标签过滤

用户可以把敏感内容用 `<private></private>` 包裹。过滤发生在钩子层——数据还没到达存储就被剥离了。这是"边缘计算"思想的体现。

**对你的启示**：HREvalAgent 处理干部评估材料时，可以在文档解析阶段就做敏感信息剥离，而不是存库后再试图清理。

### 6. 实时 Web 记忆浏览器

claude-mem 自带一个 Web 界面（`localhost:37777`），实时展示所有观察记忆的生成过程，支持搜索和筛选。这对调试非常有用。

**对你的启示**：miao_v2 的记忆系统可以做一个类似的调试面板——实时展示"现在加载了哪些记忆"、"每条记忆的分数"、"为什么选了这条"。

---

## 对我方项目的参考价值

### 对 miao_v2（漆小喵角色扮演桌面应用）

| 借鉴点 | 应用场景 | 优先级 |
|--------|---------|--------|
| 渐进式记忆加载 | 角色扮演场景中记忆注入的 token 优化——先目录后全文 | 高 |
| 内容哈希去重 | 防止记忆系统中重复存储相同事件 | 高 |
| 双会话 ID 架构 | Agent 进程重启后记忆恢复的连续性保证 | 中 |
| 多供应商容错 | DeepSeek → 备用 LLM 的自动 fallback 实现 | 中 |
| 记忆调试面板 | 实时展示记忆评分和加载情况 | 中 |
| 生命周期钩子 | 参考 Claude Code 的钩子系统扩展 miao_v2 的事件系统 | 低 |

### 对 HREvalAgent（干部评估报告生成系统）

| 借鉴点 | 应用场景 | 优先级 |
|--------|---------|--------|
| <private> 边缘脱敏 | 干部材料的敏感信息在入库前剥离 | 高 |
| 三层搜索工作流 | 范文相似度匹配的 token 优化 | 中 |
| 实时 Web 面板 | Agent 管道执行过程的实时可视化 | 中 |

### 对 HRwriter（旧版干部评估工具）

- claude-mem 的自动记忆捕获机制可以启发 HRwriter 加入"使用记录"——每次生成的报告自动存档、索引、可搜索

### 对 project_miao（v1 旧版）

- claude-mem 的记忆架构可以作为理解 miao_v2 记忆系统演进的参考——v1 用的是简单的内存存储，v2 升级到了 SQLite + FTS5，未来可以进一步借鉴 ChromaDB 向量搜索
