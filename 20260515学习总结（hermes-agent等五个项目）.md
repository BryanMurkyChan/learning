# 五大开源项目学习总结

> 分析时间：2026-05-15

## 一、项目速览

| 项目 | 一句话 | 和你的关系 |
|------|--------|-----------|
| **andrej-karpathy-skills** | AI 编程助手的行为守则 | 直接改善 miao_v2 / HREvalAgent 中 Claude Code 的代码质量 |
| **hermes-agent** | 自学习、全平台 AI Agent 系统 | 提供了大量 Agent 架构灵感，适合 miao_v2 借鉴 |
| **multica** | AI 编程团队管理平台 | 启发 HREvalAgent 的多 Agent 编排思路 |
| **voicebox** | 本地 AI 语音工具箱（TTS + STT） | 为 miao_v2 未来语音交互提供技术参考 |
| **claude-mem** | Claude Code 持久记忆插件 | 记忆系统设计的直接参考——和 miao_v2 的记忆系统高度相关 |

---

## 二、横向对比——按关注维度

### 记忆系统

| 项目 | 存储方案 | 搜索方案 | 亮点 |
|------|---------|---------|------|
| **claude-mem** | SQLite + ChromaDB | FTS5 + 向量语义搜索 | 三层渐进式加载，token 节省 10x |
| **hermes-agent** | SQLite WAL + FTS5 | 全文搜索 + 记忆插件 | 支持 8+ 种记忆后端插件可替换 |
| **miao_v2（你的）** | SQLite + FTS5 | 时间衰减 + 混合评分 | —— |

**结论**：claude-mem 的"渐进式记忆加载"策略是 miao_v2 最值得直接借鉴的优化点。

### Agent 架构

| 项目 | Agent 模式 | 工具系统 | 亮点 |
|------|-----------|---------|------|
| **hermes-agent** | 单 Agent + 60+ 工具 | AST 自注册 | 工具自动发现，零维护成本 |
| **multica** | 多 Agent + Squad 编排 | Skill 可复用 | "队长 Agent"分发任务 |
| **HREvalAgent（你的）** | 多 Agent 管道 | 硬编码调用链 | —— |
| **miao_v2（你的）** | MiaoCoder 函数调用 | 手动注册工具 | —— |

**结论**：hermes-agent 的自注册工具系统可以简化 miao_v2 的 MiaoCoder 工具管理；multica 的 Squad 概念可以优化 HREvalAgent 的 Agent 管道。

### LLM 供应商管理

| 项目 | 供应商数量 | 容错策略 |
|------|-----------|---------|
| **hermes-agent** | 200+（通过 OpenRouter） | 自动 fallback |
| **claude-mem** | 3（Claude / Gemini / OpenRouter） | 分类错误 + 退避重试 |
| **voicebox** | 本地推理（7 引擎） | MLX / PyTorch 双运行时 |
| **miao_v2（你的）** | DeepSeek 主 + 备用 | 手动切换 |

**结论**：hermes-agent 和 claude-mem 的多供应商 fallback 都很成熟，miao_v2 应该补上自动容错。

### 前后端架构

| 项目 | 后端 | 前端 | 亮点 |
|------|------|------|------|
| **multica** | Go + chi | Next.js + Electron | Internal Packages 三层分离 |
| **hermes-agent** | Python | Ink TUI + React | 7 种终端后端（本地/Docker/SSH/Serverless） |
| **voicebox** | Python FastAPI | React + Tauri (Rust) | Tauri 比 Electron 更轻量 |
| **HREvalAgent（你的）** | Python FastAPI | React + Vite | —— |
| **miao_v2（你的）** | Python FastAPI | Electron + React/Vite | —— |

**结论**：multica 的 Internal Packages 模式对 miao_v2 和 HREvalAgent 的前端重构有参考价值；voicebox 的 Tauri 方案可作为 Electron 替代选项的储备知识。

---

## 三、按你的项目——整合优先级推荐

### miao_v2（强烈建议借鉴的 Top 5）

| 排序 | 借鉴来源 | 借鉴内容 | 为什么优先 |
|------|---------|---------|-----------|
| **1** | claude-mem | 渐进式记忆加载（目录→时间线→全文） | 直接优化核心功能——记忆注入的 token 效率 |
| **2** | claude-mem | 内容哈希去重 | 防止记忆膨胀，实现简单，收益明显 |
| **3** | hermes-agent | 自注册工具系统 | 简化 MiaoCoder 的工具维护 |
| **4** | hermes-agent + claude-mem | LLM 多供应商自动 fallback | 提升系统稳定性 |
| **5** | andrej-karpathy-skills | 四条原则加到 CLAUDE.md | 提升后续 AI 开发代码质量 |

### HREvalAgent（强烈建议借鉴的 Top 3）

| 排序 | 借鉴来源 | 借鉴内容 | 为什么优先 |
|------|---------|---------|-----------|
| **1** | multica | Squad 概念 → 优化 Agent 管道编排 | 让 Master → Strategy → Political → Synthesis 更灵活 |
| **2** | claude-mem | <private> 边缘脱敏 | 干部材料隐私保护 |
| **3** | multica | 任务令牌传递 | Agent 间调用链的安全验证 |

### HRwriter（如果有后续维护计划）

| 排序 | 借鉴来源 | 借鉴内容 |
|------|---------|---------|
| **1** | multica / voicebox | 前后端分离架构（替代 Tkinter） |
| **2** | claude-mem | 报告自动存档 + 可搜索 |

### project_miao（作为历史参考）

- 把 claude-mem 和 hermes-agent 的学习心得归档到项目文档，帮助理解 miao_v2 的架构为什么会这样演进

---

## 四、五个项目各自的"一语道破"

- **andrej-karpathy-skills**：好的 AI 指令不是"请写好代码"，而是"先把你的假设说出来 → 能 50 行别写 200 → 只改相关的 → 每步有验收标准"
- **hermes-agent**：Agent 系统的天花板不在于你有多少工具，而在于工具系统的扩展成本有多低 + 自学习能力有多强
- **multica**：把 AI Agent 当作"员工"来管理——不是技术问题，是组织管理问题
- **voicebox**：语音交互的"全链路"（输入 + 输出 + 克隆 + 效果）才是真正好用的产品形态
- **claude-mem**：记忆系统的关键不是"存了多少"，而是"用什么代价找到相关的那条"——渐进式加载是答案

---

## 五、学习资料清单

各项目独立导学指南文件：

- [andrej-karpathy-skills/导学指南.md](andrej-karpathy-skills/导学指南.md)
- [hermes-agent/导学指南.md](hermes-agent/导学指南.md)
- [multica/导学指南.md](multica/导学指南.md)
- [voicebox/导学指南.md](voicebox/导学指南.md)
- [claude-mem/导学指南.md](claude-mem/导学指南.md)
