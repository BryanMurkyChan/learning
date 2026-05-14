# Voicebox — 导学指南

> 原始项目：https://github.com/jamiepine/voicebox

## 项目简介

**Voicebox 是一个完全免费、开源、运行在你本地的 AI 语音工具箱。**

它做三件事：

1. **语音克隆和生成（TTS）**：录几秒你的声音，然后让这个"数字声音"说任何你想说的话，支持 23 种语言、7 种不同的 AI 语音引擎
2. **语音听写（STT）**：你对麦克风说话，Voicebox 能直接在你正在打字的任何地方"敲出"你说的话（全局语音输入）
3. **Agent 语音输出**：任何 AI Agent 都可以通过 Voicebox 用特定的声音对你说话——"请用张三的声音朗读这段代码审查结果"

全部在本地运行，你的语音数据不会离开你的电脑。

如果你用过 ElevenLabs（AI 语音克隆）或 WisprFlow（语音输入），Voicebox 就是它们的开源替代品——而且把两者合二为一。

---

## 核心概念

### 什么是 TTS（Text-to-Speech）？

TTS 是"文本转语音"的缩写。你输入文字，AI 生成对应的语音。Voicebox 支持 7 种不同的 TTS 引擎，各有优缺点：

| 引擎 | 特点 |
|------|------|
| Qwen3-TTS | 主力引擎，支持 10 种语言的语音克隆 |
| Kokoro | 超小模型（82M 参数），CPU 就能跑，50+ 预设声音 |
| Chatterbox | 23 种语言，支持情感标签（如 `[laugh]`） |
| Chatterbox Turbo | 350M 英文优化版，速度更快 |
| LuxTTS | 轻量级，48kHz 高清输出 |
| TADA (HumeAI) | 语音语言模型，能生成 700+ 秒连贯语音 |
| Qwen CustomVoice | 9 种预设声音，支持自然语言指导 |

### 什么是 STT（Speech-to-Text）？

STT 是"语音转文本"——和 TTS 相反。Voicebox 使用 OpenAI 的 Whisper 模型做语音识别。有 5 种模型尺寸可选（tiny 到 large），在准确度和速度之间做取舍。

### 什么是 Voice Cloning（语音克隆）？

语音克隆就是：你提供一小段（2-30 秒）某人的录音，AI 学习这个人的声音特征（音色、语调、节奏），然后就能用这个声音说任何新内容。

Voicebox 的克隆流程：上传音频 → 预处理（去噪、归一化） → 创建"声音指纹"（voice prompt） → 缓存指纹 → 用指纹 + 新文字生成语音

### 什么是 MCP Native？

Voicebox 内置了 MCP（Model Context Protocol）服务器。这意味着任何支持 MCP 的 AI Agent（如 Claude Code）可以直接"说话"——Agent 调用 `speak` 工具，Voicebox 就朗读出来。

### 什么是 Chunked TTS？

生成的语音如果很长（比如 50000 字），不能一次性全部生成。Voicebox 会把长文本按句子边界智能切块，逐块生成语音，然后用**交叉淡入淡出**（crossfade）无缝拼接。你听不出来是拼接的。

---

## 项目结构

```
voicebox/
├── app/                       # React + TypeScript 前端
│   ├── src/
│   │   ├── components/        # UI 组件（按功能标签页组织）
│   │   │   ├── Generation/    # 语音生成表单
│   │   │   ├── CapturesTab/   # 听写记录
│   │   │   ├── DictateWindow/ # 全局语音输入悬浮窗
│   │   │   ├── VoiceProfiles/ # 声音管理
│   │   │   ├── StoriesTab/    # 多音轨故事编辑器
│   │   │   ├── Effects/       # 音频效果器链
│   │   │   └── ModelsTab/     # 模型管理
│   │   └── stores/            # Zustand 状态管理
├── backend/                   # Python FastAPI 后端
│   ├── backends/              # 7 种 TTS 引擎 + 1 种 LLM 实现
│   │   ├── pytorch_backend.py # PyTorch 推理（CUDA/CPU）
│   │   ├── mlx_backend.py     # Apple Silicon 推理
│   │   ├── chatterbox_backend.py
│   │   ├── kokoro_backend.py
│   │   └── ...
│   ├── services/              # 业务逻辑层
│   │   ├── generation.py      # 统一生成编排
│   │   ├── tts.py             # TTS 模型访问
│   │   ├── personality.py     # 角色性格 LLM 改写
│   │   └── refinement.py      # 听写结果 LLM 优化
│   ├── mcp_server/            # FastMCP 服务器
│   ├── routes/                # REST API 路由
│   └── utils/
│       ├── chunked_tts.py     # 长文本切分 + 平滑拼接
│       └── effects.py         # 音频效果器（混响、变调等）
└── tauri/                     # Tauri 桌面壳（Rust）
    └── src-tauri/src/
        ├── hotkey_monitor.rs  # 全局快捷键监听
        ├── audio_capture/     # 系统音频采集
        └── clipboard.rs       # 剪贴板注入（听写结果打字到目标位置）
```

---

## 值得借鉴的地方

### 1. 协议化后端抽象（Protocol-based Backend）

Voicebox 最精彩的设计：所有 TTS 引擎通过 Python Protocol（结构化类型）统一接口，不需要继承同一个基类。

```python
class TTSBackend(Protocol):
    async def load_model(self, model_size: str) -> None: ...
    async def create_voice_prompt(self, audio, text) -> dict: ...
    async def generate(self, text, prompt, lang, seed) -> np.ndarray: ...
    def unload_model(self) -> None: ...
```

加新引擎只需实现这 5 个方法，不需要改任何现有代码。

**对你的启示**：miao_v2 中支持 DeepSeek 为主 LLM、备用其他模型，HREvalAgent 中有 DeepSeek 和 Ollama 两个适配器。参考这种 Protocol 模式，可以让新增 LLM 供应商变得极其简单。

### 2. 音频预处理 + 重复内容清理

录音中可能出现 Whisper 的"循环幻觉"——把同一个词重复几百遍（`URL URL URL...`）。Voicebox 在把转录结果送入 LLM 优化之前，先用 `collapse_repetitive_artifacts()` 做一次确定性清理。

**对你的启示**：这是"先做廉价预判，再做昂贵 AI 调用"的经典模式。miao_v2 中如果遇到 LLM 输出有规律性问题（比如角色扮演中 AI 经常回环重复），可以先加一层基于规则的预处理，减少 LLM 的浪费调用。

### 3. Few-shot 示例以对话角色注入

Voicebox 发现：把 Few-shot 示例放在 system prompt 中，小模型会倾向于直接照搬示例文本（模式匹配）。但如果把示例包装成"对话历史"的格式放在 user message 中，模型就会把它们当作数据来泛化。

**对你的启示**：miao_v2 的角色扮演中，如果给 AI 参考对话示例，应该放在 user message 中伪装成"之前聊过的内容"，而不是在 system prompt 里写"你说话风格应该像这样"。

### 4. 跨平台音频采集的 Rust 实现

Voicebox 的桌面壳用 Tauri（Rust），而不是 Electron。Tauri 更轻量（内存和启动速度都更好），Rust 代码处理系统级的全局热键、音频采集、剪贴板注入等操作。

**对你的启示**：miao_v2 目前用的是 Electron。如果未来想追求更轻量的桌面体验，Tauri + Rust 是一个值得考虑的升级方向。特别是 miao_v2 未来如果要做语音交互（语音输入角色名 → 切换角色），Voicebox 的 Tauri 集成代码可以直接参考。

### 5. 异步任务队列 + SSE 实时推送

语音生成是异步的——发请求后立刻拿到 generation ID，然后通过 SSE（Server-Sent Events）监听进度。队列保证 GPU 不会被多个请求同时争抢。

**对你的启示**：HREvalAgent 的报告生成（多 Agent 流水线）也可以用类似的异步队列模式——用户提交评估请求后立刻返回 task ID，通过 SSE 实时显示"正在分析政治素质... → 正在分析业务能力... → 正在生成综合报告..."

---

## 对我方项目的参考价值

### 对 miao_v2（漆小喵角色扮演桌面应用）

| 借鉴点 | 应用场景 | 优先级 |
|--------|---------|--------|
| Protocol 后端抽象 | LLM 供应商切换（DeepSeek → 备用）——统一接口 | 高 |
| Few-shot 以对话角色注入 | 角色扮演示例对话的放置策略 | 高 |
| 异步队列 + SSE | 长语音/长对话生成的实时进度反馈 | 中 |
| Tauri + Rust | 桌面壳升级（替代 Electron） | 低 |
| 预处理 + LLM 两阶段 | 记忆检索的"规则初筛 + LLM 精排" | 中 |

### 对 HREvalAgent（干部评估报告生成系统）

| 借鉴点 | 应用场景 | 优先级 |
|--------|---------|--------|
| 异步任务队列 + SSE | 多 Agent 评估报告生成的实时进度推送 | 高 |
| Protocol 后端抽象 | LLM 路由器（Ollama / DeepSeek 适配）统一化 | 中 |
| 音频效果器链模式 | 文档生成的"后处理链"——格式化、脱敏、排版 | 中 |

### 对 HRwriter（旧版干部评估工具）

- Voicebox 的 MCP Native 模式——让 Agent 通过标准协议输出，可以借鉴到 HRwriter 的 Agent 输出标准化

### 对 project_miao（v1 旧版）

- TTS 集成可以直接参考 Voicebox 的后端实现，让 v1 也有基础的语音交互能力
