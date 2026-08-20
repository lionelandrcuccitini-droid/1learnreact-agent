# Agent Learning Roadmap：从零基础到 Agent 工程大师

一条以项目为中心、可执行、可验收的 AI Agent 学习路线。内容覆盖 Python 与 LLM 基础、工具调用、ReAct、RAG 与记忆、工作流与多 Agent、MCP/A2A、评测、可观测性、安全和生产部署，并附带一个可运行的 LangGraph ReAct 实验室。

> 最后核验：2026-08-20。Agent 生态变化很快，课程价格、开放状态和 API 以官网为准。

## 你会得到什么

- 一份默认 **32 周、每周 8–12 小时**的零基础路线，以及 8 周和 16 周压缩路径。
- 每个阶段明确的学习目标、精选资料、实战任务和“毕业标准”。
- 10 个由浅入深的作品集项目，每个项目都有验收指标。
- Agent 规格、评测方案、威胁建模和学习复盘模板。
- 对当前框架与课程的取舍说明，减少在过时教程和框架比较上浪费时间。

## 先建立正确的 Agent 观

Agent 不是“加了很长提示词的聊天机器人”。工程上更实用的定义是：

> Agent 是一个以模型为决策组件、围绕明确目标循环调用工具并根据环境反馈更新状态的软件系统。

一个可交付的 Agent 至少应有：目标、状态、工具、控制循环、停止条件、权限边界、可观测轨迹和评测集。任务步骤确定时优先写普通代码或工作流；只有当路径无法预先完整写死、确实需要动态决策时才增加 Agent 自主性。

## 路线总览

| 阶段 | 周数 | 核心问题 | 必须交付 |
|---|---:|---|---|
| 0. 定位与环境 | 0 | 我从哪里开始？ | 环境自检、基线测验、学习计划 |
| 1. 编程与工程基础 | 1–4 | 如何可靠地调用 API、测试和管理代码？ | Python API 客户端 + 测试 |
| 2. LLM 应用基础 | 5–7 | 模型、提示、结构化输出、RAG 如何工作？ | 带引用的文档问答系统 |
| 3. 从零实现单 Agent | 8–11 | 模型如何选择并循环使用工具？ | 不依赖 Agent 框架的 ReAct Agent |
| 4. 框架与状态化编排 | 12–15 | 如何获得持久化、HITL、恢复和追踪？ | LangGraph 或 OpenAI Agents SDK 项目 |
| 5. 上下文、记忆与 MCP | 16–19 | Agent 如何获取正确上下文并跨会话工作？ | 记忆助手 + 自建 MCP Server |
| 6. 工作流与多 Agent | 20–23 | 什么时候拆分角色，如何避免协作失控？ | 可评测的研究/写作多 Agent 系统 |
| 7. 评测、安全与可观测性 | 24–27 | 如何证明它可靠且权限可控？ | 回归评测集、追踪面板、威胁模型 |
| 8. 生产与大师阶段 | 28–32+ | 如何稳定、经济地上线并推动前沿？ | 生产级 Capstone + 技术报告 |

完整阶段说明见 [ROADMAP.md](./ROADMAP.md)，逐周执行表见 [CHECKLIST.md](./CHECKLIST.md)。

## 三种进入方式

### 完全零基础：32 周主线

从第 0 阶段开始，完整做完每个退出考核。不要同时学习多个 Agent 框架。

### 已会 Python/Web 开发：16 周路线

跳过第 1 阶段的视频课，但先通过其退出考核；第 2–7 阶段各压缩为 2 周，第 8 阶段至少留 3 周。

### 已做过 LLM 应用：8 周冲刺

依次完成“原生 ReAct → 状态化框架 → MCP/记忆 → 多 Agent → 评测/安全 → Capstone”。只看对应薄弱项的资料，以作品验收为准。

## 推荐的第一组资源

不要一开始收藏几十门课。先完成这 6 项：

1. 零基础编程：[吴恩达《AI Python for Beginners》](https://www.deeplearning.ai/courses/ai-python-for-beginners)；想补更扎实的测试与面向对象可换成 [Harvard CS50P](https://cs50.harvard.edu/python/)。
2. LLM 应用：[吴恩达 / OpenAI《ChatGPT Prompt Engineering for Developers》](https://www.deeplearning.ai/courses/chatgpt-prompt-eng)。
3. Agent 原理主课：[吴恩达《Agentic AI》](https://www.deeplearning.ai/courses/agentic-ai)。它从原生 Python 讲反思、工具、规划、多 Agent 与评测，是本路线的核心课程。
4. 系统化入门：[Hugging Face Agents Course](https://huggingface.co/learn/agents-course/en/unit0/introduction)。
5. 工程框架二选一：[OpenAI Agents SDK Quickstart](https://developers.openai.com/api/docs/guides/agents/quickstart) 或 [LangGraph Workflows and Agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)。本仓库实验使用 LangGraph。
6. 可靠性：[DeepLearning.AI《Evaluating AI Agents》](https://www.deeplearning.ai/courses/evaluating-ai-agents) + [OpenAI Agent Evals](https://developers.openai.com/api/docs/guides/agent-evals)。

全部资源、选择理由和阅读顺序见 [RESOURCES.md](./RESOURCES.md)。

## 学习方法：每周必须闭环

每周按 `20% 学习 + 60% 构建 + 20% 评测与复盘` 分配时间：

1. 先写本周能被验证的目标和最小评测集。
2. 阅读一个主资源，只做能解释原理的笔记。
3. 从空文件亲手实现，不以“跑通课程 Notebook”作为完成。
4. 记录成功率、工具选择正确率、成本、延迟和失败样例。
5. 写一页复盘：失败模式、一次改动、改动前后数据、下周风险。

框架可以更换，评测数据和工程判断才是可迁移能力。

## 作品集项目

项目从 API 客户端逐步升级到生产级 Agent：

1. 可靠 LLM API 客户端
2. 结构化信息抽取器
3. 原生 Python ReAct Agent
4. 带引用的 Agentic RAG 助手
5. 跨会话记忆助手
6. MCP 工具服务器与客户端
7. 可控的多 Agent 研究团队
8. Agent 评测与回归平台
9. 安全的生产 Agent 服务
10. Capstone：真实用户、真实数据、真实评测

每个项目的功能范围、硬约束、指标和进阶挑战见 [PROJECTS.md](./PROJECTS.md)。

## 仓库结构

```text
.
├── README.md                 # 入口与路线总览
├── ROADMAP.md                # 分阶段学习指南和退出考核
├── RESOURCES.md              # 官方文档、课程、论文和工具索引
├── PROJECTS.md               # 10 个项目的规格与验收标准
├── CHECKLIST.md              # 32 周可勾选执行表
├── GLOSSARY.md               # Agent 工程术语表
├── templates/
│   ├── agent-spec.md         # Agent 设计规格模板
│   ├── eval-plan.md          # 评测计划模板
│   ├── threat-model.md       # 安全威胁模型模板
│   └── weekly-review.md      # 每周复盘模板
├── src/react_agent/          # 可运行的 LangGraph ReAct 实验室
└── tests/                    # 单元与集成测试
```

## 运行仓库内的 ReAct 实验室

要求 Python 3.11+ 和 [uv](https://docs.astral.sh/uv/)。默认搜索工具使用 Tavily，模型可在环境变量中选择。

```bash
git clone <your-repository-url>
cd 1learnreact-agent
uv sync
cp .env.example .env
uv run pytest tests/unit_tests
uv run langgraph dev
```

Windows PowerShell 可用 `Copy-Item .env.example .env` 代替 `cp`。请勿提交 `.env` 或任何 API Key。

实验室核心是 [src/react_agent/graph.py](./src/react_agent/graph.py)：模型节点决定是否调用工具，工具节点执行动作，条件边控制结束或继续循环。学习时按 [PROJECTS.md](./PROJECTS.md) 的项目 3 为它补上预算、审批、结构化错误和评测。

## “大师”不是看完更多课

当你能持续提供以下证据，才算进入高级 Agent 工程阶段：

- 能判断某需求应使用普通函数、确定性工作流、单 Agent 还是多 Agent，并解释成本与风险。
- 能从零实现工具循环，也能在至少一个框架中实现持久化、恢复、流式输出和人工审批。
- 能设计组件级、轨迹级、端到端和线上评测，并用失败数据驱动改进。
- 能处理提示注入、越权工具调用、秘密泄漏、数据污染、无限循环和供应链风险。
- 能部署带鉴权、限流、幂等、重试、追踪、成本预算和回滚的服务。
- 能复现论文或基准，公开技术报告，并对真实用户结果负责。

## 维护原则

资源按“官方/原作者优先、能动手、可验证、不过度绑定框架、仍在维护”筛选。框架状态至少每季度复核一次。更新资源前请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## License

[MIT](./LICENSE)
