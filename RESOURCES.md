# 精选 Agent 学习资源

本页不是“越多越好”的收藏夹，而是按学习阶段筛选后的主干资料。筛选优先级为：官方/原作者、仍在维护、能动手、能形成可评测产物、概念可迁移。最后核验日期为 **2026-08-20**。

标记说明：

- **必修**：主路线需要完成。
- **选修**：只在对应技术栈或薄弱项需要时学习。
- **参考**：遇到问题按需查阅，不要线性通读。
- **存档**：概念仍有价值，但工具状态不适合新项目。

课程的收费、证书和开放状态会变化，以课程官网为准。

## 最短主干：只学这些也能走完全程

| 顺序 | 资源 | 级别 | 为什么选它 | 完成证据 |
|---:|---|---|---|---|
| 1 | [AI Python for Beginners](https://www.deeplearning.ai/courses/ai-python-for-beginners) | 必修（零基础） | 吴恩达从编程、文件到 API，适合没有代码基础的人 | 独立写一个带测试的 API 客户端 |
| 2 | [ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/courses/chatgpt-prompt-eng) | 必修 | 快速建立 LLM API 与迭代提示的基本方法 | 结构化抽取器 + 固定测试集 |
| 3 | [Agentic AI](https://www.deeplearning.ai/courses/agentic-ai) | 必修 | 吴恩达用原生 Python 讲反思、工具、规划、多 Agent 和评测，弱化框架依赖 | 从零实现 ReAct 循环 |
| 4 | [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/en/unit0/introduction) | 必修 | 免费、项目化，覆盖原理、框架、Agentic RAG、评测与发布 | 完成最终项目或同等项目 |
| 5A | [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents/quickstart) | 二选一 | 轻量、代码优先，工具、handoff、guardrails、state、tracing 路径清晰 | 状态化单 Agent |
| 5B | [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview) | 二选一 | 适合长时、有状态、可暂停恢复和图编排的系统 | 状态化单 Agent |
| 6 | [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction) | 必修 | 与 Anthropic 合作的免费课程，从协议到端到端项目 | 自建 MCP Server/Client |
| 7 | [Evaluating AI Agents](https://www.deeplearning.ai/courses/evaluating-ai-agents) | 必修 | 从 trace、组件评测到轨迹和线上监控 | 100+ 样本回归套件 |
| 8 | [OpenAI Safety Best Practices](https://developers.openai.com/api/docs/guides/safety-best-practices) + [NIST GAI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) | 必修 | 把红队、人审、权限和治理纳入交付 | 威胁模型 + 红队报告 |

## 编程与模型基础

### 编程

- **必修（二选一）** [DeepLearning.AI — AI Python for Beginners](https://www.deeplearning.ai/courses/ai-python-for-beginners)：完全零基础、偏 AI 应用。
- **必修替代** [Harvard CS50P](https://cs50.harvard.edu/python/)：函数、异常、库、测试、文件、正则、面向对象更系统。
- **参考** [Python Tutorial](https://docs.python.org/3/tutorial/)：查漏补缺。
- **参考** [Pro Git](https://git-scm.com/book/en/v2)：分支、提交、远程协作。
- **参考** [HTTP Semantics — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP)：状态码、方法、缓存和安全。
- **参考** [pytest Documentation](https://docs.pytest.org/) 与 [Pydantic Documentation](https://docs.pydantic.dev/)。

### ML/LLM 原理

- **选修** [吴恩达 Machine Learning Specialization](https://www.deeplearning.ai/specializations/machine-learning)：想补完整 ML 基础时学习；不是构建第一个 Agent 的前置条件。
- **选修** [Generative AI with Large Language Models](https://www.deeplearning.ai/courses/generative-ai-with-llms)：模型生命周期、Transformer、微调与部署的系统概览。
- **选修** [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)：开源模型、tokenizer、Transformer 和微调实践。
- **论文** [Attention Is All You Need](https://arxiv.org/abs/1706.03762)：先理解注意力、位置和自回归生成，不必一开始推完所有公式。
- **论文** [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401)：理解外部知识与生成模型的组合。

## OpenAI 官方主线

建议顺序：

1. [Developer Quickstart](https://developers.openai.com/api/docs/quickstart)
2. [Responses API Guide](https://developers.openai.com/api/docs/guides/migrate-to-responses)
3. [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
4. [Function Calling](https://developers.openai.com/api/docs/guides/function-calling)
5. [Agents SDK Quickstart](https://developers.openai.com/api/docs/guides/agents/quickstart)
6. [Orchestration](https://developers.openai.com/api/docs/guides/agents/orchestration)
7. [Guardrails and Human Review](https://developers.openai.com/api/docs/guides/agents/guardrails-approvals)
8. [Integrations and Observability](https://developers.openai.com/api/docs/guides/agents/integrations-observability)
9. [Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals)
10. [MCP and Connectors](https://developers.openai.com/api/docs/guides/tools-connectors-mcp)
11. [Production Best Practices](https://developers.openai.com/api/docs/guides/production-best-practices)
12. [Safety Best Practices](https://developers.openai.com/api/docs/guides/safety-best-practices)

学习时不要照抄文档中的具体模型名或参数到长期项目；通过配置固定你测试过的版本，并在升级前运行完整评测。

## Agent 原理与设计模式

- **必修** [吴恩达 — Agentic AI](https://www.deeplearning.ai/courses/agentic-ai)：本路线的概念主课。
- **必修** [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)：区分 workflow 与 agent，覆盖 routing、parallelization、orchestrator-worker、evaluator-optimizer 等模式。
- **必修** [LangGraph — Workflows and Agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)：把常见模式映射为可执行图。
- **必修** [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/en/unit1/introduction)：Thought–Action–Observation、工具和多框架实践。
- **选修** [OpenAI — A Practical Guide to Building Agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)：用例选择、工具、指令、编排和 guardrails 的产品视角。

## RAG、上下文与记忆

- **必修** [Building Agentic RAG with LlamaIndex](https://www.deeplearning.ai/courses/building-agentic-rag-with-llamaindex)：路由、工具调用、多文档研究 Agent。
- **选修** [Long-Term Agentic Memory with LangGraph](https://www.deeplearning.ai/courses/long-term-agentic-memory-with-langgraph)：语义、情节、程序性记忆的实战。
- **选修** [LLMs as Operating Systems: Agent Memory](https://www.deeplearning.ai/courses/llms-as-operating-systems-agent-memory)：MemGPT/Letta 的分层上下文和自编辑记忆。
- **进阶** [Agent Memory: Building Memory-Aware Agents](https://www.deeplearning.ai/courses/agent-memory-building-memory-aware-agents)：记忆提取、整合、写回和大工具集检索。
- **参考** [LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/)。

学习记忆时必须同步回答：谁能写、写什么、依据是什么、何时过期、冲突怎么处理、用户如何删除。

## MCP 与 A2A

- **必修** [MCP 官方介绍](https://modelcontextprotocol.io/docs/getting-started/intro)。
- **必修** [MCP Architecture](https://modelcontextprotocol.io/specification/latest/architecture)：主机、客户端、服务器、能力协商和安全边界。
- **必修** [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction)。
- **选修** [DeepLearning.AI — MCP: Build Rich-Context AI Apps with Anthropic](https://www.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic)。
- **参考** [OpenAI MCP and Connectors](https://developers.openai.com/api/docs/guides/tools-connectors-mcp)。
- **进阶** [A2A Protocol Specification](https://a2a-protocol.org/latest/specification/)：独立 Agent 的发现、任务、消息和互操作；不要把 A2A 与 MCP 混为一谈。

## 框架选择与当前状态

| 框架 | 适合什么 | 学习建议 | 官方入口 |
|---|---|---|---|
| OpenAI Agents SDK | 轻量工具调用、handoff、guardrails、trace | OpenAI 技术栈主路线 | [Docs](https://developers.openai.com/api/docs/guides/agents/quickstart) |
| LangGraph | 长时、有状态、图编排、HITL、恢复 | 本仓库主实验；适合深学 | [Docs](https://docs.langchain.com/oss/python/langgraph/overview) |
| Google ADK | Google 生态、多 Agent、部署与评测 | 对应生态时选 | [Docs](https://google.github.io/adk-docs/) |
| Microsoft Agent Framework | Azure/Microsoft、Python/C#/Go、企业工作流 | 新 Microsoft 项目首选 | [Docs](https://learn.microsoft.com/en-us/agent-framework/) |
| LlamaIndex | 数据/RAG/知识 Agent | RAG 专项选修 | [Docs](https://docs.llamaindex.ai/en/stable/) |
| CrewAI | 角色化团队与业务流程 | 用于比较多 Agent 模式，不要先于原理 | [Docs](https://docs.crewai.com/) |
| smolagents | 轻量、开源模型、Code Agent | 教学与快速实验 | [Docs](https://huggingface.co/docs/smolagents/) |
| AutoGen | 历史上重要的多 Agent 抽象 | **存档**；官方仓库已说明进入维护模式，新项目转 Microsoft Agent Framework | [Repository](https://github.com/microsoft/autogen) |

框架选择不是信仰。用同一任务集比较可靠性、成本、延迟、状态恢复、可观测性、供应商锁定和团队维护成本。

## 多 Agent 课程

- **选修** [Multi AI Agent Systems with crewAI](https://www.deeplearning.ai/courses/ai-agent-workflows-with-crewai/)：快速理解角色、任务、工具、记忆与协作。
- **进阶** [Design, Develop, and Deploy Multi-Agent Systems with CrewAI](https://www.deeplearning.ai/courses/design-develop-and-deploy-multi-agent-systems-with-crewai)：从原型到评测、观测和部署。
- **选修** [Google ADK Agents](https://google.github.io/adk-docs/agents/)：Agent 组合与工作流。
- **选修** [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/)：agents、workflows、harness、MCP/A2A 和 hosting。

吴恩达早期的 AutoGen 设计模式课程仍可用于理解概念，但代码框架不再列入 2026 年新项目主线。

## 评测、可观测性与安全

### 评测

- **必修** [DeepLearning.AI — Evaluating AI Agents](https://www.deeplearning.ai/courses/evaluating-ai-agents)：组件、路由、轨迹、实验和监控。
- **必修** [OpenAI — Evaluate Agent Workflows](https://developers.openai.com/api/docs/guides/agent-evals)：trace graders、datasets 和 eval runs。
- **参考** [LangSmith Evaluation](https://docs.langchain.com/langsmith/evaluation) 与 [Agent Evaluation Approaches](https://docs.langchain.com/langsmith/evaluation-approaches)。
- **选修** [Building and Evaluating Data Agents](https://www.deeplearning.ai/courses/building-and-evaluating-data-agents)：规划、执行、数据子 Agent 和在线自评。
- **进阶** [NVIDIA NeMo Agent Toolkit: Making Agents Reliable](https://www.deeplearning.ai/short-courses/nvidia-nat-making-agents-reliable/)：跨框架 trace、系统评测和服务化。

### 安全与治理

- **必修** [OpenAI Safety Best Practices](https://developers.openai.com/api/docs/guides/safety-best-practices)。
- **必修** [MCP Authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization)。
- **必修** [NIST AI RMF: Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)。
- **选修** [DeepLearning.AI — Governing AI Agents](https://www.deeplearning.ai/courses/governing-ai-agents)。
- **参考** [OWASP GenAI Security Project](https://genai.owasp.org/)。

## 论文阅读顺序

读论文的目标是提炼可检验假设。每篇都记录：问题、方法、环境/数据、指标、基线、关键假设、局限、你能复现的最小实验。

### 第一组：模型、检索与工具

1. [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — Transformer 基础。
2. [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401) — 参数知识与外部知识。
3. [ReAct](https://arxiv.org/abs/2210.03629) — 推理与动作交替。
4. [Toolformer](https://arxiv.org/abs/2302.04761) — 何时、如何调用 API。

### 第二组：反思、记忆与长期行为

5. [Reflexion](https://arxiv.org/abs/2303.11366) — 语言反馈和情节记忆。
6. [Generative Agents](https://arxiv.org/abs/2304.03442) — 观察、记忆、反思、计划。
7. [Voyager](https://arxiv.org/abs/2305.16291) — 自动课程、技能库和持续改进。
8. [MemGPT](https://arxiv.org/abs/2310.08560) — 把上下文管理类比为操作系统内存。

### 第三组：多 Agent 与软件 Agent

9. [AutoGen](https://arxiv.org/abs/2308.08155) — 多 Agent 对话抽象；读概念，不把旧 API 当主线。
10. [SWE-agent](https://arxiv.org/abs/2405.15793) — Agent–Computer Interface 与软件任务。
11. [WebArena](https://arxiv.org/abs/2307.13854) — 可复现的真实 Web 环境评测。

### 第四组：评测与综述

12. [AgentBench](https://arxiv.org/abs/2308.03688) — 多环境 Agent 评测。
13. [GAIA](https://arxiv.org/abs/2311.12983) — 推理、多模态、浏览和工具综合任务。
14. [A Survey on LLM-based Autonomous Agents](https://arxiv.org/abs/2308.11432) — 架构、应用、评测和开放问题。

论文数字会受模型、提示、数据污染和复现条件影响。关注实验设计和失效模式，不把旧榜单数字当作当前结论。

## 如何识别低质量或过时资源

出现以下任一情况时降级为“参考/存档”：

- 只展示一次成功 Demo，没有固定数据集、失败样本或成本。
- 一上来就堆多 Agent，没有单 Agent/工作流基线。
- 工具没有 Schema、权限、超时、审批和停止条件。
- 宣称“自主学习/自我改进”，却没有独立评测和回滚。
- 代码依赖已弃用 API，且官方已有迁移路线。
- 用 LLM Judge 给同一模型自评，却没有规则或人工校准。
- 把长上下文、向量库、记忆、RAG、MCP 混成同一个概念。

## 资源维护记录

每季度检查：

- 官方文档是否迁移、API 是否弃用。
- 课程代码是否仍可运行，是否已有更新课程。
- 框架是否进入维护模式或被继任项目替代。
- 安全标准和协议版本是否更新。
- README 的“最后核验”日期是否真实反映复核。

提交更新时按 [CONTRIBUTING.md](./CONTRIBUTING.md) 提供来源和替换理由。
