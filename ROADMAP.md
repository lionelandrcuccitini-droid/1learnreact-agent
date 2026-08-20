# 从零基础到 Agent 工程大师：32 周路线

这是一条工程主线，不是课程播放列表。默认投入为每周 8–12 小时；每阶段只有通过退出考核才继续。时间紧时可以少看选修资料，但不要跳过项目、测试、评测和复盘。

## 学习地图

```text
Python / Git / API
        ↓
LLM 调用 / 提示 / 结构化输出 / RAG
        ↓
原生工具循环 / ReAct / 状态 / 停止条件
        ↓
LangGraph 或 OpenAI Agents SDK
        ↓
上下文工程 / 记忆 / MCP
        ↓
可控工作流 / 多 Agent / A2A
        ↓
评测 / 追踪 / 安全 / 治理
        ↓
部署 / 成本 / 可靠性 / 研究与开源
```

## 阶段 0：定位、环境与基线（第 0 周）

### 目标

- 分清模型、LLM 应用、工作流和 Agent。
- 根据已有技能选择 8、16 或 32 周路线。
- 建立可重复的本地开发环境和学习证据库。

### 要学什么

- Agent 的最小组成：模型、指令、工具、状态、控制循环、停止条件。
- 自主性梯度：普通函数 → 确定性工作流 → 路由/循环工作流 → 单 Agent → 多 Agent。
- 基本成本模型：输入/输出 token、工具调用、重试、并行度和延迟。

### 实战

1. 安装 Git、Python 3.11+、uv、VS Code 或其他 IDE。
2. Fork/Clone 本仓库，运行单元测试。
3. 用 [templates/weekly-review.md](./templates/weekly-review.md) 创建第一份学习日志。
4. 写下一个真实业务问题，并分别用普通代码、工作流和 Agent 描述解决方案。

### 退出考核

- 能用自己的话解释“什么时候不该使用 Agent”。
- `python --version`、`git --version`、`uv --version` 可运行。
- 仓库单元测试通过，密钥只存在本地环境变量中。

## 阶段 1：Python、API 与软件工程基础（第 1–4 周）

### 目标

- 独立编写、测试、调试 Python 程序。
- 能调用 HTTP/JSON API，并正确处理失败、超时和敏感配置。
- 掌握 Git 分支、提交、README 和最小 CI 思维。

### 核心知识

- Python：变量、容器、函数、模块、类、类型提示、异常、异步基础、文件与 JSON。
- 工程：虚拟环境、依赖锁定、日志、配置、单元测试、mock、代码格式化。
- Web：HTTP 方法、状态码、请求头、JSON Schema、分页、鉴权、超时、重试、速率限制。
- Git：clone、branch、diff、commit、merge、pull request。

### 主资源

- 零基础首选：[AI Python for Beginners](https://www.deeplearning.ai/courses/ai-python-for-beginners)。
- 更系统的免费替代：[Harvard CS50P](https://cs50.harvard.edu/python/)。
- 查语法时使用 [Python Tutorial](https://docs.python.org/3/tutorial/)；不要从头背文档。

### 实战

完成项目 1“可靠 LLM API 客户端”的非 LLM 版本：调用一个公开 JSON API，加入超时、指数退避、结构化日志、环境变量和单元测试。

### 退出考核

- 在空目录中创建包、虚拟环境、测试和 README，不复制课程骨架。
- 对网络超时、429、5xx、非法 JSON 都有明确行为。
- 测试不依赖真实网络或真实密钥，核心模块有类型提示。

## 阶段 2：LLM 应用基础（第 5–7 周）

### 目标

- 理解 token、上下文窗口、采样、消息角色、结构化输出和嵌入。
- 用 API 构建可测试的 LLM 功能，而不是只在聊天界面试提示词。
- 建立 RAG 的基本心智模型：索引、检索、重排、生成、引用、评测。

### 核心知识

- Transformer 只需先掌握注意力、上下文和自回归生成的直觉；数学细节可并行补。
- Prompt 是程序的一部分：版本化、输入边界、示例、输出 Schema、失败处理。
- 结构化输出优先于从自然语言中用正则“猜”字段。
- Tool/function calling 是模型提出结构化动作请求，不等于工具已安全执行。
- RAG 的关键不是向量数据库品牌，而是切分、召回、上下文选择、引用和评测。

### 主资源

- [ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/courses/chatgpt-prompt-eng)。
- [OpenAI Responses API Guide](https://developers.openai.com/api/docs/guides/migrate-to-responses) 与 [Function Calling](https://developers.openai.com/api/docs/guides/function-calling)。
- 想补模型原理：[Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)。

### 实战

1. 做一个带 JSON Schema 的结构化信息抽取器。
2. 为 30 条样本建立准确率/字段合法率评测。
3. 做一个小型文档问答系统，答案必须包含可定位到原文的引用；回答不了时拒答。

### 退出考核

- 能解释提示、结构化输出、工具调用、RAG 各解决什么问题。
- 在固定测试集上比较两版提示或检索策略，并给出数据而非主观感受。
- 不在日志、Notebook 或 Git 中泄漏密钥和用户数据。

## 阶段 3：从零实现单 Agent（第 8–11 周）

### 目标

- 不依赖 Agent 框架实现“模型 → 动作 → 观察 → 更新 → 停止”循环。
- 理解 ReAct、反思、规划和工具选择的收益与失效模式。
- 为循环加上预算、错误边界、幂等和人工审批。

### 核心知识

- ReAct：推理与动作交替；工程实现关注可观察动作与状态，不要求暴露模型私有推理。
- 工具设计：单一职责、清晰名称、严格 Schema、最小权限、结构化结果、可重试语义。
- 状态：任务目标、消息、工具结果、计划、待审批动作、预算、终止原因。
- 停止：成功、用户取消、预算耗尽、重复状态、不可恢复错误、人工拒绝。
- 反思/规划不是默认增益；每增加一个循环都要用评测证明价值。

### 主资源

- 核心课：[吴恩达《Agentic AI》](https://www.deeplearning.ai/courses/agentic-ai)。
- 系统入门：[Hugging Face Agents Course Unit 1](https://huggingface.co/learn/agents-course/en/unit1/introduction)。
- 必读论文：[ReAct](https://arxiv.org/abs/2210.03629)、[Toolformer](https://arxiv.org/abs/2302.04761)；选读 [Reflexion](https://arxiv.org/abs/2303.11366)。

### 实战

从空文件实现项目 3：

- 至少 3 个工具，其中一个会失败，一个是写操作。
- 每次工具调用做参数校验；写操作需人工确认。
- 设置最大步数、最大 token/费用预算和重复调用检测。
- 保存结构化轨迹，但不要记录密钥或敏感原文。
- 用至少 50 条任务评测成功率、工具选择、参数合法率和平均步数。

### 退出考核

- 能画出控制循环并指出每个状态变更点。
- 能复现并修复至少 5 类失败：错工具、错参数、无效循环、工具超时、错误完成。
- 能用消融实验回答“增加规划/反思是否真的改善结果”。

## 阶段 4：框架与状态化编排（第 12–15 周）

### 目标

- 选择一个主框架，将原生实现迁移到可持久化、可恢复、可追踪的系统。
- 掌握流式输出、checkpoint、human-in-the-loop、handoff/节点路由。
- 保持业务工具和评测集不依赖框架。

### 如何选框架

| 需求 | 首选 | 原因 |
|---|---|---|
| 轻量、OpenAI 代码优先、handoff/guardrail/trace | OpenAI Agents SDK | 抽象小、官方集成直接 |
| 长时、有状态、图编排、暂停恢复、复杂 HITL | LangGraph | 对状态与执行路径控制更细 |
| Google 生态、多 Agent/部署 | Google ADK | 官方开发套件与样例完整 |
| Microsoft/Azure/C#/企业工作流 | Microsoft Agent Framework | AutoGen/Semantic Kernel 的当前继任路线 |

先精通一个。CrewAI、LlamaIndex、smolagents 可在阶段 6/选修项目中比较。

### 主资源

- 路线 A：[OpenAI Agents SDK Quickstart](https://developers.openai.com/api/docs/guides/agents/quickstart) → orchestration、guardrails、state、observability、evals。
- 路线 B：[LangGraph Overview](https://docs.langchain.com/oss/python/langgraph/overview) → workflows/agents、persistence、interrupts、streaming。
- 配套短课：[AI Agents in LangGraph](https://www.deeplearning.ai/courses/ai-agents-in-langgraph)。

### 实战

迁移项目 3，保持同一份任务集和工具接口，比较：成功率、平均步骤、p50/p95 延迟、每任务成本、恢复能力和代码复杂度。本仓库的 [src/react_agent/graph.py](./src/react_agent/graph.py) 可作为 LangGraph 起点。

### 退出考核

- 进程中断后能从 checkpoint 恢复，写操作不会重复执行。
- 关键工具支持审批、拒绝和超时。
- 能解释框架替你做了什么，以及如何脱离框架复现这些机制。

## 阶段 5：上下文工程、RAG、记忆与 MCP（第 16–19 周）

### 目标

- 把上下文视为有限资源，构建选择、压缩、隔离和更新机制。
- 区分会话状态、语义记忆、情节记忆、程序性记忆和外部知识。
- 构建并安全接入 MCP Server。

### 核心知识

- 上下文工程：只给当前决策真正需要的指令、工具、记忆和证据。
- 记忆写入必须有策略：来源、置信度、有效期、可撤销、冲突解决、用户控制。
- Agentic RAG 允许动态路由/多跳检索，但必须设置检索预算和引用验证。
- MCP 是主机—客户端—服务器协议；工具能力协商不等于授权，仍需最小权限和用户确认。
- MCP 连接外部内容时要防提示注入、数据外泄和工具投毒。

### 主资源

- [Building Agentic RAG with LlamaIndex](https://www.deeplearning.ai/courses/building-agentic-rag-with-llamaindex)。
- [Long-Term Agentic Memory with LangGraph](https://www.deeplearning.ai/courses/long-term-agentic-memory-with-langgraph)。
- [MCP 官方介绍](https://modelcontextprotocol.io/docs/getting-started/intro) 与 [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction)。
- OpenAI 用户可补 [MCP and Connectors](https://developers.openai.com/api/docs/guides/tools-connectors-mcp)。

### 实战

1. 为项目 4 加多跳检索、引用校验和拒答。
2. 构建记忆助手：用户能查看、修改、删除和禁用记忆。
3. 构建只读 MCP Server，再添加一个需审批的写工具。
4. 对恶意文档、越权参数和伪造工具描述进行攻击测试。

### 退出考核

- 能解释哪些信息属于状态、知识或记忆，为什么这样存。
- 记忆有来源/时间/权限元数据，删除后不会从缓存复活。
- MCP 工具通过 Schema 校验、权限检查、审计和明确审批。

## 阶段 6：工作流、多 Agent 与协议（第 20–23 周）

### 目标

- 掌握提示链、路由、并行、orchestrator-worker、evaluator-optimizer 等模式。
- 只有在评测证明必要时才把单 Agent 拆成多个角色。
- 理解集中式编排、handoff、黑板/共享状态和 A2A 互操作。

### 核心原则

- 多 Agent 的代价包括更多 token、延迟、非确定性、权限组合和调试难度。
- 角色不是“你是专家”一句话；应有专属输入、工具、责任、输出契约和停止条件。
- 共享记忆会扩大污染与泄漏范围，默认按需传递最小上下文。
- 审稿者/评估者若使用同类模型和同一上下文，错误可能相关；要结合规则、人审和独立证据。

### 主资源

- [LangGraph Workflows and Agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)。
- [Google ADK Agents](https://google.github.io/adk-docs/agents/)。
- [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/)。
- 选修：[Multi AI Agent Systems with crewAI](https://www.deeplearning.ai/courses/ai-agent-workflows-with-crewai/)。
- 协议：[A2A Specification](https://a2a-protocol.org/latest/specification/)。

### 实战

构建研究 Agent 团队：规划者、检索者、证据核验者、写作者。必须与单 Agent 基线在同一数据集比较。只有当多 Agent 在目标指标上显著改进且成本可接受时保留拆分。

### 退出考核

- 每个角色都有输入/输出 Schema、工具白名单、预算和终止条件。
- 能定位跨 Agent 的错误传播路径。
- 技术报告包含单 Agent、确定性工作流和多 Agent 三种实现的量化比较。

## 阶段 7：评测、可观测性、安全与治理（第 24–27 周）

### 目标

- 建立离线回归、轨迹评测、线上监控和人工反馈闭环。
- 用追踪定位模型、路由、检索、工具、记忆和系统级失败。
- 对 Agent 做威胁建模、红队和最小权限设计。

### 评测四层

1. **组件层**：检索召回、工具选择、参数 Schema、分类/路由准确率。
2. **轨迹层**：动作顺序、无效步骤、重复调用、handoff、审批合规。
3. **结果层**：任务成功、事实性、引用、格式、用户偏好。
4. **系统层**：p95 延迟、成本、可用性、恢复、越权率、人工接管率。

### 核心安全问题

- 直接/间接提示注入和不可信检索内容。
- 过度授权、混淆代理、危险工具组合与审批疲劳。
- 密钥/隐私泄漏、记忆污染、日志泄漏和数据保留。
- 无限循环、资源耗尽、重放/重复写入和供应链风险。
- LLM-as-a-judge 偏差与被评测内容操纵。

### 主资源

- [Evaluating AI Agents](https://www.deeplearning.ai/courses/evaluating-ai-agents)。
- [OpenAI Agent Evals](https://developers.openai.com/api/docs/guides/agent-evals)。
- [LangSmith Evaluation](https://docs.langchain.com/langsmith/evaluation)。
- [OpenAI Safety Best Practices](https://developers.openai.com/api/docs/guides/safety-best-practices)。
- [NIST Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)。

### 实战

用 [templates/eval-plan.md](./templates/eval-plan.md) 和 [templates/threat-model.md](./templates/threat-model.md) 完成项目 8：

- 至少 100 条版本化样本，包含正常、边界和对抗输入。
- 规则评测 + LLM Judge + 人工抽检，不以单一 Judge 为真相。
- 每次改动输出基线对比和置信区间/重复运行波动。
- 线上失败样本脱敏后回流离线数据集。
- 红队覆盖提示注入、越权调用、秘密外泄、资源耗尽和审批绕过。

### 退出考核

- 一条命令可运行回归评测并产生可比较报告。
- 能从 trace 定位失败阶段，而非只读最终答案。
- 高风险写操作默认拒绝或人审；权限、日志、数据保留有文档。

## 阶段 8：生产系统与大师阶段（第 28–32 周及以后）

### 目标

- 把 Agent 作为分布式、概率性软件系统部署和运营。
- 用真实用户和业务指标验证价值。
- 复现论文、参与基准或开源项目，形成独立判断。

### 生产工程清单

- API：鉴权、租户隔离、限流、输入大小、幂等键、取消和超时。
- 执行：任务队列、checkpoint、重试策略、死信、补偿事务、沙箱。
- 数据：Schema 迁移、加密、保留/删除、备份、来源和访问审计。
- 模型：供应商抽象、版本固定、降级、缓存、路由、预算和熔断。
- 运维：结构化日志、trace、指标、SLO、告警、发布门禁、灰度和回滚。
- 产品：自主性说明、审批 UX、可撤销操作、错误沟通和用户反馈。

### Capstone

选择一个真实、可获得 3–5 名测试用户的问题。先写 [templates/agent-spec.md](./templates/agent-spec.md)，再实现最简单基线。只有数据证明必要时才增加 RAG、记忆或多 Agent。

最低交付：

- 可部署服务、架构图、运行手册和演示视频。
- 至少 150 条离线样本、线上指标和失败分类。
- 端到端成功率、延迟、单任务成本、安全事件和人工接管数据。
- 威胁模型、红队报告、隐私/数据保留说明。
- 与非 Agent 基线的对比和一份公开技术报告。

### 进入“大师阶段”的持续任务

1. 复现一篇 Agent 论文或公开基准，并记录与论文的差异。
2. 给一个主流框架、协议或评测项目提交有效 PR/Issue。
3. 每季度重新评估框架状态和课程有效性。
4. 指导另一名学习者完成项目，并从其失败中改进文档。
5. 在真实系统中完成至少一次事故复盘和可靠性改进。

### 退出考核

没有一次性“毕业”。当你能用可复现数据做架构决策、让系统在真实约束下长期运行、公开承认局限并持续改进时，你已具备高级 Agent 工程能力。

## 并行研究支线（可选）

想走研究方向，在阶段 2 后每周增加 3–5 小时：

- 数学：线性代数、概率统计、优化、信息论基础。
- 模型：Transformer、预训练、指令微调、偏好优化、推理时计算。
- 决策：搜索、规划、强化学习、POMDP 与多智能体系统。
- 研究方法：论文复现、消融、统计显著性、benchmark contamination。
- 前沿主题：长程任务、世界模型、具身 Agent、自改进、Agent 安全和人机团队。

具体论文顺序见 [RESOURCES.md](./RESOURCES.md#论文阅读顺序)。
