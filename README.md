# Multi-Agent Chat Panel

> 让两个 AI Agent 在同一个聊天框内互相对话 — 你围观，它们协作。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![React](https://img.shields.io/badge/react-18-61dafb.svg)](https://react.dev/)
[![Electron](https://img.shields.io/badge/electron-latest-47848f.svg)](https://www.electronjs.org/)

---

## 这是什么？

一个桌面应用（Windows + macOS Apple Silicon），让你配置两个 AI Agent 在同一个聊天框里自动对话。每个 Agent 有独立的 System Prompt 和模型，它们互相看到对方的回复，自动推进对话。

**典型场景：**

| 场景 | Agent A | Agent B |
|------|---------|---------|
| 🔍 代码审查 | 程序员 (Claude) | 审查者 (GPT) |
| 💡 头脑风暴 | 产品经理 | 工程师 |
| ⚖️ 辩论验证 | 正方 (Claude) | 反方 (GPT) |
| 🎓 学习伙伴 | 老师 | 提问学生 |
| 🎭 创意写作 | 作家 | 编辑 |

---

## 核心功能

- 🎭 **独立角色配置** — 每个 Agent 有独立的 System Prompt，定义各自的角色、性格、目标
- 🔄 **多模型支持** — 同一模型扮演两个角色，或不同模型互相审查（Claude / GPT / DeepSeek / Ollama）
- 👀 **两种参与模式** — 围观模式：只看不说；可介入模式：随时插话引导方向
- 🛑 **三种停止条件** — 轮次上限 / 手动停止 / 模型自判完成，三者 OR 组合
- 🗜️ **智能上下文压缩** — 结构化摘要 + 滑动窗口混合方案，长对话不爆 token
- 💾 **对话持久化** — SQLite 本地存储，自动保存，支持 Markdown/JSON/HTML 导出
- 🔐 **安全密钥存储** — macOS Keychain / Windows Credential Manager 加密存储 API Key

---

## 渐进式路线

```
Phase 1: Python CLI 原型      → 验证对话循环 + 上下文压缩
Phase 2: Web UI (React + TS)  → 可视化面板 + 流式展示
Phase 3: Electron 桌面应用     → 打包 Windows + macOS 原生应用
Phase 4: 持续叠加              → 多会话、暗黑模式、日志调试...
```

---

## 技术栈

| 层 | 技术 | 理由 |
|----|------|------|
| 核心引擎 | Python (async) | LLM SDK 最全，快速原型 |
| 后端 | FastAPI + WebSocket | 与引擎同语言，原生 async |
| 前端 | React + TypeScript + Vite + Tailwind | 组件化，热更新快 |
| 桌面 | Electron + electron-builder | Windows + macOS 跨平台 |
| 压缩模型 | deepseek-v4-flash | 性价比高，速度快 |
| 存储 | SQLite（本地单文件） | 零配置，个人桌面应用首选 |

---

## 项目结构

```
px_project0714/
├── packages/
│   ├── conversation-core/        # Python 核心引擎
│   │   └── src/
│   │       ├── engine/           # orchestrator, agent_runtime, stop_conditions
│   │       ├── models/           # base(抽象接口), claude, openai, deepseek, ollama
│   │       ├── compression/      # compressors, fact_extractor, trigger
│   │       ├── storage/          # history_store, export
│   │       └── types/            # messages, config, context
│   ├── cli/                      # Phase 1: 命令行入口
│   ├── web/                      # Phase 2: FastAPI 后端 + React 前端
│   └── desktop/                  # Phase 3: Electron 壳
└── docs/
```

---

## 架构设计

### 数据流

```
User Input
    │
    ▼
┌─────────────────────────────────────────────────────┐
│              Conversation Orchestrator               │
│  (对话循环、停止条件、暂停/恢复/插话)                   │
└──┬───────────────────────────────────────────────┬──┘
   │                                               │
   ▼                                               ▼
┌──────────────────┐                     ┌──────────────────┐
│   Agent A Runtime │                     │   Agent B Runtime │
│  ┌──────────────┐ │                     │  ┌──────────────┐ │
│  │ System Prompt│ │                     │  │ System Prompt│ │
│  └──────────────┘ │                     │  └──────────────┘ │
│  ┌──────────────┐ │                     │  ┌──────────────┐ │
│  │ Context Mgr  │ │  ← 各自独立压缩 →   │  │ Context Mgr  │ │
│  └──────────────┘ │                     │  └──────────────┘ │
│  ┌──────────────┐ │                     │  ┌──────────────┐ │
│  │ Model Client │ │                     │  │ Model Client │ │
│  │ (可插拔)      │ │                     │  │ (可插拔)      │ │
│  └──────────────┘ │                     │  └──────────────┘ │
└──────────────────┘                     └──────────────────┘
         │                                          │
         └─────────── Shared Message Bus ───────────┘
                            │
                            ▼
                   ┌────────────────┐
                   │  History Store  │
                   │  (SQLite)       │
                   └────────────────┘
```

### 模型可插拔接口

所有模型 Provider 只需实现统一接口：

```python
class ModelClient(ABC):
    async def send_message(system_prompt, messages, stream=False) -> str | AsyncIterator[str]
    async def count_tokens(messages) -> int
```

支持的后端：Claude API · OpenAI API · DeepSeek API · Ollama (本地)

### 对话编排器

严格轮流：Agent A → Agent B → Agent A → Agent B → ...

```python
class ConversationOrchestrator:
    async def start(initial_prompt)          # 启动对话
    async def pause()                         # 暂停
    async def interrupt_and_insert(msg)       # 用户插话，下一轮从 Agent A 重新开始
```

### 上下文压缩（核心）

采用业界主流的**「结构化摘要 + 滑动窗口」混合方案**：

```
┌──────────────────────────────────────┐
│ Level 1: 最近 5 轮完整消息（滑动窗口） │  ~65% 预算
├──────────────────────────────────────┤
│ Level 2: 5-20 轮结构化事实提取        │  ~20% 预算
│   {decisions, facts,                  │
│    open_questions,                    │
│    agent_a_known, agent_b_known}      │
├──────────────────────────────────────┤
│ Level 3: 20 轮前一句话总结            │  ~5% 预算
└──────────────────────────────────────┘
```

- **触发阈值**：总 token > 32K（可配置），带防抖避免频繁触发
- **独立视角**：每个 Agent 各自维护 ContextManager，关注点不同的信息各自保留
- **压缩模型**：deepseek-v4-flash，异步执行不阻塞对话
- **结构化提取**：输出 JSON 格式（decisions / facts / open_questions），事实保留率 ~95%

### 错误处理

```
API 调用失败
  ├─ 可重试错误（429 限流 / 5xx）→ 指数退避重试，最多 3 次
  ├─ 不可重试错误（401 认证 / 400 参数）→ 立即终止并展示错误
  └─ 一个 Agent 失败 → 另一个等待，错误实时推送前端
```

### API Key 安全

| 环境 | 方案 |
|------|------|
| CLI 原型 | `.env` 文件 + 环境变量 |
| Electron 应用 | macOS Keychain / Windows Credential Manager |
| 内存 | Key 仅存内存，不写入日志或磁盘 |

---

## UI 布局

```
┌──────────────────────────────────────────────────────────────┐
│  控制栏:  ◼ Stop  ◐ Pause  │  轮次: 3/20  │  Tokens: 12.4K  │
├────────────┬─────────────────────────────────┬───────────────┤
│ Agent A    │        Chat Area                │   Agent B     │
│ Config     │                                 │   Config      │
│ ┌────────┐ │  👤 User: Design a feature...   │ ┌─────────┐   │
│ │ System │ │  🔵 Agent A (PM): I think...     │ │ System  │   │
│ │ Prompt │ │  🟢 Agent B (Eng): That works...  │ │ Prompt  │   │
│ ├────────┤ │  🔵 Agent A (PM): Great...       │ ├─────────┤   │
│ │ Model: │ │  ...                             │ │ Model:  │   │
│ │ Claude │ │                                  │ │ GPT     │   │
│ │ Temp:1 │ │  ┌────────────────────────┐     │ │ Temp:0.7│   │
│ └────────┘ │  │ [Type to intervene...] │ ▶   │ └─────────┘   │
└────────────┴─────────────────────────────────┴───────────────┘
```

---

## 流式通信协议

前端 ↔ 后端通过 WebSocket 双向通信：

```
Client → Server:
  start_conversation | pause | resume | stop | insert_message | update_config

Server → Client:
  message_delta | message_complete | round_complete | status_change
  | token_usage | error | compression_notice
```

---

## Token 成本估算

| 场景 | 不压缩 | 启用压缩后 | 节省 |
|------|--------|-----------|------|
| 10 轮，200t/回复 | ~$0.20 | ~$0.20 (未触发) | — |
| 30 轮，300t/回复 | ~$3.00 | ~$0.80 | ~73% |
| 50 轮，500t/回复 | ~$10.00 | ~$1.50 | ~85% |

> deepseek-v4-flash 做压缩的单次成本约 $0.001，可忽略不计。

---

## 验证方式

1. **Phase 1 集成测试** — Mock 模型跑 20 轮对话，验证轮次、压缩、停止条件
2. **Phase 1 真模型测试** — 两个 Claude 辩论，验证对话自然度
3. **Phase 2 E2E** — Playwright 测试完整流程（配置 → 启动 → 插话 → 导出）
4. **Phase 3 打包验证** — Windows/macOS 安装后完整流程测试
5. **压缩效果验证** — 50 轮长对话确认压缩后 token 不超限、早期决策可回溯

---

## 开发计划

- [ ] **Phase 1**: Python CLI 原型 — 核心循环 + 模型抽象 + 上下文压缩 + 历史存储
- [ ] **Phase 2**: Web UI — FastAPI 后端 + React 前端 + 流式渲染
- [ ] **Phase 3**: Electron 桌面应用 — 打包 Windows + macOS
- [ ] **Phase 4+**: 多会话管理 / 暗黑模式 / 日志面板 / 配置模板库 / 更多模型后端

---

## License

MIT
