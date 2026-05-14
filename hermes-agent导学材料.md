# Hermes Agent — 导学指南

> 原始项目：https://github.com/NousResearch/hermes-agent

## 项目简介

Hermes Agent 是由 Nous Research 开发的一个**开源、自学习、全平台 AI 代理系统**。

你可以把它理解为："一个能记住事情、会自己学新技能、可以从微信/钉钉/飞书/TG/Discord 等 25+ 平台和你对话的 AI 助手"。

它的核心卖点有三个：
1. **自学习**：Agent 会从使用经验中自动创建和优化"技能"（skills），越用越聪明
2. **全平台**：同一个 Agent 可以从终端、桌面 TUI、浏览器、Telegram、微信、钉钉等 25+ 渠道同时接入
3. **省钱**：支持 200+ 模型供应商，可以选最便宜的模型；空闲时几乎不花钱

---

## 核心概念

### 什么是"自学习 Agent"？

普通 AI 助手的"知识"是固定的——你怎么训练它，它就怎么回答。Hermes 的做法不同：
- 每次你让它做一件事，它会把成功经验记录为**技能（Skill）**
- 下次遇到类似任务，它会调出之前的技能来参考
- 技能在使用中会被**持续优化**（curation）
- 太久没用或过时的技能会被自动归档

这其实非常像人类的学习过程——"做过一次，下次就会了"。

### 什么是"工具注册"？

Hermes 的一大创新是**工具自注册系统**。开发者写一个新工具（比如"查天气"），只需在一个 `.py` 文件里调用 `registry.register(...)`，系统就会自动发现和加载它——不需要手动改配置文件或注册表。

这个系统用到了 **AST 解析**（抽象语法树）来扫描代码——先"看"文件内容是否包含工具注册代码，如果没有就不加载。这样做既安全又高效。

### 什么是 MCP（Model Context Protocol）？

MCP 是 Anthropic 制定的一个标准协议，让 AI 助手可以调用外部工具。Hermes 内置了 MCP 服务器，意味着其他支持 MCP 的应用可以直接使用 Hermes 的能力。

### 什么是 ACP（Agent Communication Protocol）？

Hermes 支持 ACP 协议，可以直接集成到 VS Code、Zed、JetBrains 等 IDE 中，作为编辑器内的 AI 助手使用。

---

## 项目结构

```
hermes-agent/
├── run_agent.py          # 核心 Agent 循环（~12000 行）——对话管理、API 调用、重试逻辑
├── cli.py                # 交互式命令行界面（~11000 行）——主题皮肤、斜杠命令
├── model_tools.py        # 工具调度层——连接 Agent 和工具
├── hermes_state.py       # 会话数据库——SQLite WAL + FTS5 全文搜索
├── agent/                # Agent 内部模块（40+ 文件）
│   ├── prompt_builder.py # 系统提示词构建
│   ├── memory_manager.py # 记忆管理
│   └── ...               # 缓存、错误处理、安全守卫等
├── tools/                # 工具实现（60+ 工具文件，自动注册）
│   └── registry.py       # 工具注册表——AST 扫描 + 自注册
├── gateway/              # 消息网关——25+ 平台适配器
│   ├── run.py            # 网关主程序
│   └── platforms/        # Telegram, Discord, Slack, WhatsApp, 微信, 钉钉, 飞书...
├── plugins/              # 插件系统——记忆后端、模型供应商、图片生成等
├── skills/               # 内置技能
├── ui-tui/               # Ink/React 终端 UI
├── web/                  # FastAPI + React 仪表盘
├── cron/                 # 定时任务调度器
├── environments/         # RL 强化学习训练环境
└── acp_adapter/          # IDE 集成适配器（VS Code / Zed / JetBrains）
```

---

## 值得借鉴的地方

### 1. 自注册工具系统（Tools Registry）

这可能是整个项目最精彩的设计。工具通过 AST 扫描自动发现和注册，开发者只需要写一个 `.py` 文件调用 `registry.register()`，系统自动找到它。

```python
# 开发者写一个新工具只需要这样：
registry.register(
    name="web_search",
    description="Search the web",
    handler=search_handler,
    toolsets=["core", "web"]
)
# 系统会通过 AST 解析自动发现这个工具！
```

**为什么好**：你的 miao_v2 中有 MiaoCoder 函数调用代理，它的工具注册目前可能是手动维护的。借鉴这种自注册模式，可以大幅降低添加新工具的维护成本。

### 2. 渐进式提示词注入

Skills 被注入为用户消息（user message）而不是系统提示（system prompt），这样做可以保留 **prompt caching**：（Anthropic API 的提示词缓存机制）。因为 system prompt 变了会破坏缓存，而 user message 不会。

**对你的启示**：miao_v2 中给 DeepSeek 发角色扮演上下文时，可以把动态变化的"记忆片段"放在 user message 层，把固定的"角色设定"放在 system prompt 层，这样可以最大化缓存利用率。

### 3. 多层错误分类与重试策略

项目有一套精细的错误分类系统：`transient`（临时故障→重试）、`rate_limit`（限流→退避等待）、`auth_invalid`（认证失败→停止）、`quota_exhausted`（配额耗尽→停止）。

**对你的启示**：miao_v2 和 HREvalAgent 都有 LLM API 调用。如果你的 LLM 调用也加上这种分类重试逻辑，稳定性会大幅提升。

### 4. 私有标签过滤

Hermes 支持 `<private>...</private>` 标签——用户可以把敏感内容用标签包起来，这些内容在到达数据库之前就会被剥离。

**对你的启示**：HREvalAgent 处理的是党干部评估材料，有极高的隐私要求。这种"在边缘层就完成脱敏"的设计思路非常值得借鉴。

### 5. 优雅降级（Graceful Degradation）

当记忆系统或工具不可用时，Agent 不会崩溃，而是静默降级——工具调用失败返回错误码 0（非阻塞），继续正常工作。

**对你的启示**：你的项目中的 Agent 循环也可以加入这种"能力衰减但不断线"的设计。比如 miao_v2 中如果向量搜索挂了，就回退到关键词搜索，而不是直接报错。

### 6. 多平台消息网关

Hermes 用一个统一的 `GatewayEvent` 格式归一化所有平台的消息。Telegram、微信、钉钉、Discord 发来的消息都先转成统一格式再处理，回复时再转回各平台格式。

**对你的启示**：如果你的 miao_v2 未来要接入多个前端（Web、Electron、移动端），可以借鉴这种"统一消息格式 + 平台适配器"的模式。

---

## 对我方项目的参考价值

### 对 miao_v2（漆小喵角色扮演桌面应用）

| 借鉴点 | 应用场景 | 优先级 |
|--------|---------|--------|
| 自注册工具系统 | miao_v2 的 MiaoCoder 工具代理——让工具自动发现和注册 | 高 |
| 渐进式提示词注入 | 角色扮演记忆注入——固定人设用 system，动态记忆用 user message | 高 |
| 错误分类+重试 | DeepSeek API 调用的稳定性增强 | 中 |
| 优雅降级 | 记忆系统/网络搜索不可用时的 fallback | 中 |
| 多平台网关 | 未来 Web + Electron 双前端的一致性 | 低 |

### 对 HREvalAgent（干部评估报告生成系统）

| 借鉴点 | 应用场景 | 优先级 |
|--------|---------|--------|
| 私有标签过滤 | 干部材料的隐私脱敏——在数据入库前剥离敏感信息 | 高 |
| 错误分类+重试 | 多 Agent 管道的稳定性——某个 Agent 失败不影响整体 | 中 |
| 渐进式提示词 | 多 Agent 的 System Prompt 分层设计 | 中 |

### 对 HRwriter（旧版干部评估工具）

- Tkinter GUI 可以被 Hermes 的多终端架构思路启发，考虑升级为更现代化的前端

### 对 project_miao（v1 旧版）

- 工具注册系统的自注册模式可以回移植到旧版 demo 工具中
