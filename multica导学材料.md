# Multica — 导学指南

> 原始项目：https://github.com/multica-ai/multica

## 项目简介

**Multica 是一个"AI 员工管理平台"**——把 AI 编程代理当成真正的团队成员来管理。

想象一下：你面前有一个看板（像 Jira 或 Linear），上面列着各种任务（issues）。有些任务是分配给人类同事的，有些是分配给 AI Agent 的。AI Agent 会自动认领任务、写代码、报告进度、标记完成——整个流程和人类同事一模一样。

Multica 的口号是：**"Your next 10 hires won't be human."**（你下一批招的 10 个员工不会是人类。）

支持的 AI Agent 运行环境包括：Claude Code、Codex、GitHub Copilot CLI、Cursor Agent、Gemini、Hermes 等 11 种。

---

## 核心概念

### 什么是 Agent Daemon？

Agent Daemon（代理守护进程）是运行在你电脑上的一个后台程序。它负责：
- 和 Multica 服务器保持连接
- 轮询有没有新任务分配给你本地的 Agent
- 为新任务创建隔离的工作环境（独立的文件夹）
- 启动 Claude Code 或其他 Agent 来执行任务
- 把执行结果回传给服务器

简单说：**Daemon 是 Agent 的"手脚"**，让服务器端分配的任务能在你的电脑上落地执行。

### 什么是 Squad？

Squad（小队）是 Multica 的一个独特概念：把多个 Agent（和人类）编排在一个"队长 Agent"下面。分配任务时只需 `@FrontendTeam`，队长会自动决定由谁来执行。

这在团队规模变大时非常实用——你不需要记住每个人的名字，只需要对着"团队"喊话。

### 什么是 Skill（技能）？

Skill 是 Multica 中的可复用能力单元。每次 Agent 成功完成一个任务，解决方案可以被"捕捉"为一个 Skill。以后遇到类似任务，Skill 会被自动加载，让 Agent 直接复用之前的经验。

这和你 miao_v2 中的"记忆系统"异曲同工——都是"做过一次，下次就会"。

### 什么是 Internal Packages 模式？

Multica 的前端源码采用了一种精巧的 monorepo 组织方式：

- `packages/core/` —— 纯逻辑层（Zustand stores、React Query hooks、API client），零 UI 依赖
- `packages/ui/` —— 纯 UI 组件层（shadcn/BaseUI），零业务逻辑
- `packages/views/` —— 业务页面层，零框架依赖（不引入 Next.js 或 React Router）

这三层严格单向依赖。好处是：同一套代码可以同时产出 **Web 应用** 和 **Electron 桌面应用**。

---

## 项目结构

```
multica/
├── server/                    # Go 后端
│   ├── cmd/                   # CLI 入口（migrate, serve, daemon）
│   ├── internal/
│   │   ├── handler/           # HTTP 请求处理器（issue, agent, skill, squad...）
│   │   ├── daemon/            # 本地 Agent 守护进程
│   │   │   └── execenv/       # 隔离执行环境管理
│   │   ├── service/           # 业务逻辑层（TaskService, AutopilotService）
│   │   ├── realtime/          # WebSocket + Redis 实时事件系统
│   │   ├── auth/              # JWT + PAT 认证
│   │   └── middleware/        # HTTP 中间件
│   └── migrations/            # PostgreSQL 数据库迁移
├── apps/
│   ├── web/                   # Next.js 16 Web 应用
│   └── desktop/               # Electron 桌面应用
├── packages/
│   ├── core/                  # 共享逻辑层（状态管理、API 客户端）
│   ├── ui/                    # 共享 UI 组件库
│   └── views/                 # 共享业务页面
├── CLAUDE.md                  # 给 Claude Code 的详细工程指南（25KB+，非常详尽）
├── AGENTS.md                  # 给 AI Agent 的简要指针
├── Makefile                   # 统一开发命令入口
└── docker-compose.yml         # Docker 部署配置
```

---

## 值得借鉴的地方

### 1. 用 PostgreSQL + pgvector 做向量搜索

Multica 选择 PostgreSQL（而不是独立的向量数据库）作为主存储，用 `pgvector` 扩展来支持向量相似性搜索。这样做的好处是：
- 不需要运维两套数据库
- 向量搜索和 SQL 查询可以在同一个事务中完成
- 运维和备份更简单

**对你的启示**：miao_v2 目前使用 SQLite + FTS5 做全文搜索，用 SentenceTransformer 做嵌入。如果你的向量检索需求增长，可以考虑迁移到 PostgreSQL + pgvector（HREvalAgent 用的是 ChromaDB，也可以考虑把 ChromaDB 换掉以减少依赖）。

### 2. Parse, Don't Cast（解析，不要断言）

Multica 前端有一条铁律：**所有 API 响应都要经过 Zod Schema 验证，永远不要用 `as` 强制类型转换**。原因是 Electron 桌面应用是安装在本地的二进制文件，它可能和任何版本的后端通信——后端 API 字段可能已经改了，但桌面端还是旧版本。

这是一个从三次线上事故（#2143, #2147, #2192）中总结出来的血的教训。

**对你的启示**：如果你的 miao_v2 前后端是独立部署升级的，一定要加入响应数据校验层。

### 3. Agent 身份双重验证

Multica 的安全设计中有个非常精妙的设计：Agent 在认领任务时必须同时提供 `X-Agent-ID` 和 `X-Task-ID` 两个请求头。因为 Agent ID 是公开的（团队成员都能看到），单独靠它不能证明身份。加上 Task ID（只有被分配到的 Agent 才能拿到），才能确保是合法的执行者。

**对你的启示**：HREvalAgent 中有多 Agent 协作（Master → Strategy → Political → Synthesis），可以考虑加入类似的"任务令牌"机制来确保 Agent 之间的调用链是合法且有序的。

### 4. 心跳批处理（Batched Heartbeat）

Daemon 需要定期向服务器发送心跳（"我还活着"）。如果每个心跳都同步写数据库，大规模部署时数据库压力会很大。Multica 把心跳排队后**批量写入**。

**对你的启示**：miao_v2 的知识获取循环或 Agent 心跳机制如果频繁写库，可以参考这种批量写入模式。

### 5. 隔离执行环境（execenv）

每个 Agent 任务都在 `~/multica_workspaces/` 下拥有独立的文件夹，包含独立的上下文文件、代码仓库、技能信息。任务完成后可以干净地清理。这种文件系统级别的隔离保证了多个 Agent 可以并行工作而不互相干扰。

**对你的启示**：你的项目中如果有多个 Agent 同时读写文件（比如 miao_v2 中的 MiaoCoder 和文件阅读器），可以考虑给每个 Agent 分配独立的临时工作区。

---

## 对我方项目的参考价值

### 对 miao_v2（漆小喵角色扮演桌面应用）

| 借鉴点 | 应用场景 | 优先级 |
|--------|---------|--------|
| skill 可复用机制 | 角色扮演中的"对话技能"管理——好的回复模式存为 skill | 高 |
| 统一前后端状态管理 | 参考 core/ui/views 三层分离，重构 miao_v2 的 React 前端 | 中 |
| 心跳批处理 | miao_v2 的 Agent 心跳优化 | 低 |
| 隔离执行环境 | MiaoCoder 的代码执行沙箱 | 中 |

### 对 HREvalAgent（干部评估报告生成系统）

| 借鉴点 | 应用场景 | 优先级 |
|--------|---------|--------|
| Squad 概念 | 多 Agent 管道编排——Master → Strategy → Political → Synthesis 就是一个天然的 Squad | 高 |
| 任务令牌传递 | Agent 间调用链的安全验证 | 高 |
| PostgreSQL + pgvector | 替代 ChromaDB，减少数据库依赖 | 中 |
| Parse, Don't Cast | 前后端 API 响应校验 | 中 |
| Internal Packages 模式 | HREvalAgent 前端代码组织——如果未来也要做桌面版 | 低 |

### 对 HRwriter（旧版干部评估工具）

- 如果未来要重写 HRwriter，Multica 的 Go + React 架构是一个很好的参考模板

### 对 project_miao（v1 旧版）

- Daemon 的设计思路可以帮助理解 miao_v2 中后台服务的架构选择
