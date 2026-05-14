# Andrej Karpathy Skills — 导学指南

> 原始项目：https://github.com/multica-ai/andrej-karpathy-skills

## 项目简介

**这个项目不是程序，而是一份"AI 编程助手的行为守则"。**

Andrej Karpathy 是 AI 界大名鼎鼎的科学家（OpenAI 联合创始人、前 Tesla AI 总监）。他在使用 Claude Code、Cursor 这类 AI 编程工具时，发现了三个常见问题：

1. AI 会默默做一些错误假设，然后一条路走到黑
2. AI 喜欢过度设计，把简单问题写得很复杂
3. AI 在修改一个地方时，会"顺手"改掉其他不需要改的代码

于是他总结了四条原则，写进了这个项目。把这份"守则"加入到你的项目中后，AI 编程助手的行为会明显改善——写出来的代码更简洁、更精准、更少 bug。

### 四条核心原则

| 原则 | 一句话解释 |
|------|-----------|
| **先想后写** | 假设必须说出来，不确定就追问，别自己瞎猜 |
| **简洁优先** | 能 50 行解决的别写 200 行；不要为"一次性代码"建抽象层 |
| **精准修改** | 只改和当前任务相关的部分；改完后清理自己产生的"孤儿代码" |
| **目标驱动** | 每步有验收条件，完成了就"闭环"，别没完没了 |

---

## 核心概念

### 什么是 System Prompt？

System Prompt（系统提示词）是 AI 助手在收到你的每一句话之前，先"读"到的一段隐藏指令。它就像 AI 的"底层人格设定"。改变 System Prompt，就能从根本上改变 AI 的行为方式。

这个项目做的事情，本质上就是**给 AI 写了一份高质量的 System Prompt**。

### 什么是 CLAUDE.md？

`CLAUDE.md` 是 Claude Code 官方支持的项目级配置文件。放在项目根目录，Claude Code 启动时会自动读取其中的指令。你已经在自己的项目（miao_v2、HREvalAgent）中大量使用了 CLAUDE.md，这个项目提供了一个"通用行为层"可以叠加在上面。

### 什么是 Claude Code Plugin？

Claude Code 支持插件系统。插件是可以在不同项目间复用的"功能包"。这个项目同时提供了 CLAUDE.md 文件和 Plugin 两种形式——你可以按需选择。

---

## 项目结构

```
andrej-karpathy-skills/
├── CLAUDE.md                # 核心文件！四条原则的完整表述
├── EXAMPLES.md              # 8 个"错误 vs 正确"的代码对比案例
├── README.md                # 英文项目说明
├── README.zh.md             # 中文项目说明
├── CURSOR.md                # 在 Cursor 编辑器中的使用方法
├── skills/
│   └── karpathy-guidelines/
│       └── SKILL.md         # Claude Code 插件格式的技能定义
├── .claude-plugin/
│   ├── plugin.json          # 插件元数据
│   └── marketplace.json     # 插件市场信息
└── .cursor/
    └── rules/
        └── karpathy-guidelines.mdc  # Cursor 规则格式
```

关键文件就两个：**CLAUDE.md**（四条原则）和 **EXAMPLES.md**（代码案例）。

---

## 值得借鉴的地方

### 1. 用具体反例教 AI（不是抽象规则）

最常见的错误是写"请写好的代码"这种模糊指令。这个项目用 8 个**具体的错误 vs 正确案例**来教 AI。每个案例都是 diff 格式（+ 表示正确，- 表示错误），和 Pull Request 的 review 体验完全一致。

**对你的启示**：你在 CLAUDE.md 里写的规则，最好配 2-3 个具体例子。AI 对例子的学习效果远好于对抽象规则。

### 2. "自检循环"设计

第二条原则中有一个精妙的设计：
```
If you write 200 lines and it could be 50, rewrite it.
```

这让 AI 在自己的输出中**反复自我检查**。不是"你告诉我哪里错了"，而是"你自己看看有没有写多"。

### 3. "孤儿清理"的边界划分

```
When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.
```

这个区分极其精妙——AI 应该清理自己搞出来的垃圾，但不要碰别人的烂摊子。这种"边界感"是很多 AI 指令缺失的。

### 4. 验收条件前置

每条步骤后面跟 `→ verify: [具体检查项]`。这让 AI 在执行每一步时都有明确的"做完标准"，不会陷入"差不多就行了"或"继续优化优化再优化"的循环。

### 5. 零依赖、单文件交付

整个项目的核心就是一份 Markdown 文件。安装方式是一条 `curl` 命令。这种极简交付方式对"配置类"项目来说非常合适。

---

## 对我方项目的参考价值

### 对 miao_v2（漆小喵角色扮演桌面应用）

- **核心应用场景**：miao_v2 是一个 52 个用户故事的复杂项目，CLAUDE.md 已经很长。可以把这四条原则简化后追加到 CLAUDE.md 末尾，让 AI 在后续迭代中更精准。
- **具体建议**：在 miao_v2 的记忆系统（SQLite + FTS5）中，为 Agent 的每次代码修改动作增加一个"自检步骤"——`verify: 修改只影响了目标函数，没有改动无关代码`。

### 对 HREvalAgent（干部评估报告生成系统）

- **核心应用场景**：HREvalAgent 有复杂的多 Agent 管道。每个 Agent（Strategy、Political、Behavior 等）在生成内容时，都可能"过度发挥"。
- **具体建议**：在每个 Agent 的 System Prompt 中加入"简洁优先"原则——评估报告有字数限制，Agent 应该精准命中评估要点，不做无意义的辞藻堆砌。

### 对 HRwriter（旧版干部评估工具）

- **核心应用场景**：HRwriter 是单体应用，代码修改范围大。参考"精准修改"原则，避免 agent 在修一个小功能时顺手改了一大片。

### 对 project_miao（v1 旧版）

- **核心应用场景**：作为存档项目，如果有需要维护的地方，四条原则可以直接复用。

### 整合建议优先级

1. **高优先**：将 EXAMPLES.md 的学习方法应用到你的 CLAUDE.md 写作中——为 miao_v2 和 HREvalAgent 的关键规则各补 2 个正反例
2. **中优先**：在 miao_v2 的 agent 循环中加入"自检"步骤
3. **低优先**：直接复制 CLAUDE.md 内容到项目（可能与现有 CLAUDE.md 风格冲突）
