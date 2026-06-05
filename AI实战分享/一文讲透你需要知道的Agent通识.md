# 一文讲透你需要知道的Agent通识

如果用一句话解释：

<callout emoji="🎁">
Agent，是一种能够**围绕目标理解任务、使用工具、规划步骤、执行动作，并根据结果继续调整**的 AI 系统。
</callout>

普通大模型更像“会回答问题的大脑”。

Agent 更像“**有大脑、有工具、有任务目标、能持续行动的工作者**”。

但要先说清楚：Agent 不是一个固定标准词。不同公司、框架和产品会用不同方式定义 Agent。

Anthropic 在 Building effective agents 中也提醒，Agent 既可能指完全自主、长时间运行的系统，也可能指按预设流程使用工具的实现。最重要的不是名词，而是**任务是否真的需要动态决策和工具执行**。参考：

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NWVkYWVhMDRlZWEyMDMxNWExZjg2OWVkMGU3NWI5NDRfN2QxYzJhZjcwMWFkMDVhZDc0YzkxYmZiZDgzZTUyOTlfSUQ6NzY0Mjk0MDAxMDkzMzQwNjY3Ml8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

## 为什么需要 Agent

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YmU5ZWYxZjE5Mzg3MWEzNDllMDUxNjVmNmFhNTNlYTVfNzU4MzNjYjk0YjJmNGZkZDAyYzhlNjIxNjE3ZTE1NjRfSUQ6NzY0MzM2NDc2ODMxNjcyMjM3NV8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

大模型擅长理解和生成，但有几个限制：

1. 不会天然访问外部系统；
2. 不会天然执行真实动作；
3. 不会长期记住任务状态；
4. 不会自动拆解复杂任务；
5. 不会自己验证执行结果；
6. 不会在失败后稳定重试。

Agent 想解决的是“从回答到完成”的问题。

比如用户说：

“帮我准备明天下午和 A 客户的会议材料。”

普通大模型可能只能生成一份通用会议大纲。而且它不知道明天究竟是哪天，A客户究竟是谁，客户的背景和历史会话信息等。

Agent 则可能会去：

1. 查日历确认会议时间；
2. 查 CRM 了解客户背景；
3. 查邮件获取最近沟通；
4. 查历史方案；
5. 汇总客户痛点；
6. 生成会议材料；
7. 标记缺失信息；
8. 提醒用户确认。

这已经不是一次问答，而是一个多步骤任务。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZDM2Mjk5OGU3NjZjZWFkZjI2MmIwZTM1YzFlMTQyODRfYmJkODk5ZTk1NTk2YTMwYjRlNWQ3YzdjNmZkOWMzNzRfSUQ6NzY0Mjk0MDA3MTc3NTMwODc1N18xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

## Agent 的基本组成

一个 Agent 通常包含七个核心部分。

<sheet sheet-id="webu8r" token="RcjFsSnAwhTL1WtTbUAcy4qJn5f"></sheet>

可以简单理解为：

<callout emoji="🍞">
Agent = 意图识别 + 大模型 + 工具 + 记忆 + 规划 + 执行 + 反馈。
</callout>

其中，工具和反馈是 Agent 从 Demo 走向生产的关键。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZGM3NzhiNGIxY2NlZjBhNjU2Yzc5MTNmMTBkZDk4N2VfMzdjODdkN2JkZDhjMTgyZTgyNTc1NGFlY2VjM2Q2NGRfSUQ6NzY0Mjk0MDEyNDc0OTI2OTk3NF8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

## 意图识别：Agent 的第一步

Agent 的第一步不是调用工具，而是**理解用户真正想完成什么**。

用户说“我上周买的耳机怎么还没到”，表面上是在提问，真实意图可能是查询物流；如果用户继续说“那我不要了”，意图就从查询变成退款或取消订单。

这一步叫**意图识别**。

在 Agent 产品里，意图识别至少要判断：

1. 用户是在咨询、查询、生成、执行，还是投诉；
2. 用户是否已经给够关键信息；
3. 当前任务是否需要调用工具；
4. 是否需要进入某个 Workflow；

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZGE1NjdkZGZjMzRjYTM2N2RhMGEwMGQ0Y2YwNzkxOGJfYmM4ZTJlYTQ0ZmU3Y2EwM2ViYTc1MzhlZGViNmQzMDhfSUQ6NzY0MzM2NDgwNTQ5MTAxODk0Ml8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

1. 是否需要 handoff 给专门 Agent；
2. 是否属于高风险或敏感意图；
3. 是否需要先追问再执行。

**意图识别错了，后面的规划、工具调用和回答都会错**。

比如用户问“你们公司退款多久到账”，这只是通用咨询，适合查知识库；用户说“帮我把上午的订单退款”，这就是执行意图，必须查询订单、校验规则，并让用户确认后再提交。

所以，Agent 的产品设计不能只看“能不能执行”，还要先设计“如何判断用户到底要什么”。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MGJjZjE2Zjk1MjU3NjI3OGM1NWE4N2QxMTZkMTVjZThfMzAyYjRlMGFkZTQwMTFiNjczNWRkOTgxZDRmZjEwNGFfSUQ6NzY0Mjk0MDE2MjI0MjIzNTMyM18xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

## Agent 和 Workflow 的区别

Workflow 和 Agent 经常被混用。

但产品经理必须能区分。

<sheet sheet-id="TBZFXZ" token="RcjFsSnAwhTL1WtTbUAcy4qJn5f"></sheet>

Anthropic 的建议很务实：**优先使用简单、可组合的模式；只有当任务需要模型动态决定路径时，再使用更自主的 Agent**。这个原则适合写进 AI 产品方法论：不要为了“Agent 化”而牺牲可控性。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=M2M5NzRiODU2NTRhYWU4YTc4YTQyNTEyZDU2NWVkYzhfMGU5ZWM4M2NhNmRhNTlmMDBmZDc4Njg4OGM0Zjc1YThfSUQ6NzY0Mjk0MDIwMzI0NTU3MTAyMV8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

## 单 Agent

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZGJiZjcxNjY2YzY4MGE5NTEwOGJmYzA1ODkwNGE1OTdfNmEwNzNkOTBmYjExYWQzYTBkODc0YWNmNTA5MThjZGFfSUQ6NzY0MzM2NDg4MzY2NDczNTQxOF8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

单 Agent 是最基础形态。

<callout emoji="🏕️">
它由一个 Agent 负责理解目标、调用工具、执行任务。
</callout>

适合场景：

1. 个人助理；
2. 文档处理助手；
3. 简单客服助手；
4. 单一领域的数据分析助手；
5. 代码辅助工具；
6. 销售跟进助手。

### 实用例子：差旅酒店订房Agent

用户说：

“我下周三去上海浦东机场附近出差，帮我订下周五晚上上海浦东附近的酒店，预算 1000 元以内，能开发票，最好安静一点。”

一个单 Agent 可能这样工作：

1. 识别意图：订酒店；
2. 抽取条件：时间、地点、预算、发票、偏好；
3. 调用记忆：查看用户以前偏好的酒店；
4. 调用搜索工具：查询可选酒店；
5. 调用筛选规则：按价格、位置、评分排序；
6. 输出候选方案；
7. 用户确认；
8. 调用预订工具；
9. 返回订单和发票说明。

这个例子说明，Agent 的价值不只是“回答酒店推荐”，而是把理解、搜索、筛选、确认和执行串起来。

## 多 Agent

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YmIxYzFkZmY0NTgxZjBmNDAyMjFlMDk5NDVlMTRkZDdfZThmYTU3NTUyYTI2NDE3Yzk5YjU2MDVlOTk4NjMyNzBfSUQ6NzY0MzM2NDkyMDEzODE1NzI3M18xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

当任务复杂到一个 Agent 很难同时承担所有角色时，就会出现多 Agent。

多 Agent 的基本思路是：让不同 Agent 扮演不同专业角色，通过协作完成任务。

比如一个客服系统可以有：

1. 分诊 Agent；
2. FAQ Agent；
3. 退款 Agent；
4. 投诉升级 Agent；
5. 质检 Agent。

OpenAI Agents SDK 的 Handoffs 文档说明，Handoffs 允许一个 Agent 把对话或任务转交给另一个专门 Agent，比如客服应用里的订单、退款、FAQ 专家。参考：

<bookmark name="Handoffs" href="https://openai.github.io/openai-agents-js/guides/handoffs/"></bookmark>

这说明多 Agent 不是简单“多几个机器人聊天”，而是要设计清楚：

1. 谁负责分诊；
2. 谁负责具体任务；
3. 什么时候移交；
4. 移交哪些上下文；
5. 最终结果由谁负责；
6. 如何记录过程。

## 多 Agent 的两种常见模式

### 主管-专家模式

一个主 Agent 负责分解任务、选择专家、汇总结果。

专家 Agent 负责具体子任务。

例如：

1. 主 Agent 接到“生成行业研究报告”；
2. 检索 Agent 找资料；
3. 数据 Agent 做表格分析；
4. 写作 Agent 生成正文；
5. 审核 Agent 检查引用和风险；
6. 主 Agent 汇总成最终报告。

这种模式控制性较强，适合企业场景。

### Handoff 模式

一个 Agent 判断当前任务应该由谁接管，然后把控制权交给另一个 Agent。

例如客服分诊：

1. 用户说“我要退款”；
2. 分诊 Agent 判断属于退款；
3. 转给退款 Agent；
4. 退款 Agent 继续对话并处理订单。

这种模式适合用户对话场景，尤其是不同任务需要不同专业流程时。

OpenAI Handoffs 文档也提醒，默认 handoff 会让接收 Agent 看到完整历史；如果不希望传递全部历史，需要设计 input filter。这个细节对产品经理很重要，因为多 Agent 协作也会带来上下文泄露、上下文膨胀和角色混乱。参考：

<bookmark name="Handoffs - OpenAI Agents SDK" href="https://openai.github.io/openai-agents-python/handoffs/"></bookmark>

## Agent Team

Agent Team 可以理解为“围绕一个目标组织起来的一组 Agent”。

它比简单多 Agent 更强调角色分工、协作流程和任务管理。

CrewAI 的文档把 Crews 描述为一组拥有角色、目标、工具的 Agent 团队，Flows 则负责状态管理和执行控制。参考：

<bookmark name="Introduction - CrewAI" href="https://docs.crewai.com/en/introduction"></bookmark>

Microsoft Agent Framework 也把 AutoGen 和 Semantic Kernel 的能力合并，强调单 Agent、多 Agent、Workflow、状态管理、人在回路和企业级遥测。参考：

<bookmark name="Microsoft Agent Framework Overview" href="https://learn.microsoft.com/en-us/agent-framework/overview/"></bookmark>

这说明 Agent Team 的方向正在变得更清楚：

1. 单个 Agent 负责单一能力；
2. 多个 Agent 通过流程协作；
3. Workflow 负责状态和控制；
4. Guardrails 负责安全边界；
5. Tracing 负责过程可观察；
6. 人类负责目标、授权、判断和最终责任。

## 去中心化 Agent Team

去中心化 Agent Team 是更前沿的趋势。可以了解一下minimax的mavis。

它不是由一个主 Agent 完全控制所有流程，而是多个 Agent 根据任务、状态和能力互相协作、转交、竞争或协商。

可以类比为：

1. 主管-专家模式像传统公司；
2. 去中心化 Agent Team 更像临时协作网络；
3. 每个 Agent 都有自己的能力和局部判断；
4. 系统通过协议、状态、消息和规则协调它们。

LangGraph 的 multi-agent handoffs 文档提到，多 Agent 可以作为图中的不同节点存在，并通过 handoff 在节点之间导航；同时它特别提醒，多 Agent handoff 需要 careful context engineering，否则容易传递错误历史或膨胀上下文。参考：

<bookmark name="Handoffs - Docs by LangChain" href="https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs"></bookmark>

这类系统很有想象力，但在企业生产环境里仍然需要谨慎。

当前更稳的判断是：

1. 单 Agent 已经适合很多垂直任务；
2. 主管-专家式多 Agent 更容易生产化；

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=M2ExMjRlZjVlYzBjZTVlMGQ0MGVlNGU1YmZjYTExOTBfMmFhMjZiZjUzMzZjNjNmYTAzN2Q4M2Q1YmVlODUwYjNfSUQ6NzY0MzM2NDk1MjQwOTQxMDc0MV8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

1. 完全去中心化 Agent Team 仍偏实验和前沿探索；
2. 越去中心化，越需要协议、权限、状态管理、日志和评估。

所以在知识库里，我们应该把去中心化 Agent Team 标为趋势观察，而不是成熟通用方案。

## Agent 的生产化能力

一个 Agent Demo 很容易做。

生产可用很难。

生产级 Agent 至少需要以下能力。

### Guardrails

Guardrails 是护栏，用于检查用户输入、模型输出和工具调用。

OpenAI Agents SDK 文档说明，Guardrails 可以在输入、输出和工具调用前后运行，用来阻止恶意输入、不合规输出或危险工具调用。参考：

<bookmark name="Guardrails - OpenAI Agents SDK" href="https://openai.github.io/openai-agents-python/guardrails/"></bookmark>

产品经理要定义：

1. 哪些输入要拒绝；
2. 哪些输出要拦截；
3. 哪些工具调用要审批；
4. 哪些场景必须转人工；
5. 哪些动作必须回滚。

### Tracing

Tracing 是过程追踪。

OpenAI Agents SDK 的 Tracing 文档说明，默认会记录 Agent run、模型生成、工具调用、handoff、guardrails 等事件，用于调试、可视化和生产监控。参考：

<bookmark name="Tracing - OpenAI Agents SDK" href="https://openai.github.io/openai-agents-python/tracing/"></bookmark>

对我们来说，Tracing 的意义是：

1. 知道 Agent 为什么这样做；
2. 定位 Bad Case 出在哪一步；
3. 评估工具调用是否正确；
4. 追踪成本和延迟；
5. 支持审计和复盘。

没有 tracing 的 Agent，很难真正上线。

### Sandboxed execution

2026 年 OpenAI 发布了 Agents SDK 的新能力，强调 agent harness、受控 workspace 和 sandbox execution，让 Agent 能在安全环境中检查文件、运行命令、编辑代码、执行长任务。参考：

<bookmark name="The next evolution of the Agents SDK" href="https://openai.com/index/the-next-evolution-of-the-agents-sdk/"></bookmark>

这代表一个重要方向：Agent 不只是“调用 API”，而是进入更像工作环境的执行空间。

但这也意味着：

1. 权限必须明确；
2. 文件访问要隔离；
3. 命令执行要受控；
4. 过程要可审计；
5. 失败要能恢复。

### Memory

Agent 需要记住任务状态、用户偏好和历史结果。

但记忆不是越多越好。

产品经理要定义：

1. 什么能记；
2. 记多久；
3. 用户能否查看和删除；
4. 敏感信息是否禁止记忆；
5. 记忆如何影响后续决策。

### Human-in-the-loop

人类不应该从 Agent 系统里消失。

越高风险的 Agent，越需要人在回路。

比如：

1. 发送正式邮件前确认；
2. 支付前确认；
3. 删除数据前确认；
4. 法律结论人工复核；
5. 高金额报价人工审批；
6. 异常任务转人工。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZWI2OWEyZGY5MzkzM2ZlODA5MzhhNDRhZmI0NmE4ZDBfY2NiM2FjMWZlOTkzYjk1OTM1ODY4YzkwZGIzZDA0NTJfSUQ6NzY0Mjk0MDMwODY3MzY3ODU1MF8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

## Agent 适合哪些产品场景

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NThmMzAxOWFjNjE4MjQyNjFjOTIwZTRkOWMzNTk4ZDZfODg4NTRlY2JlNmE2YWRkODhlYmU1ZWIyZDIyNWNhNDBfSUQ6NzY0MzM2NDk4NTAzMjQ2MTUyMl8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

简单举例：

<sheet sheet-id="7hDXpj" token="RcjFsSnAwhTL1WtTbUAcy4qJn5f"></sheet>

不适合 Agent 的场景：

1. 简单 FAQ；
2. 固定表单流程；
3. 高风险且无法确认的动作；
4. 规则非常明确的判断；
5. 不允许模型自主探索的合规场景。

这些场景更适合 RAG、Workflow 或传统规则系统。

## Agent 产品设计画布

设计一个 Agent 前，可以先填这张表。

<sheet sheet-id="p4aViw" token="RcjFsSnAwhTL1WtTbUAcy4qJn5f"></sheet>

## 常见误区

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ODUxNjAzNzk4NDJlNzcxN2Q1ZmE2OTBkODVlYzk2OGRfNjM3YzRkNmFiYWY2NzlhNDk4MTBiZTVkODUyYTBiZmZfSUQ6NzY0MzM2NTA0MTM1MzMyOTg4MV8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

### 误区一：Agent 越自主越好

自主性越强，风险越高。

企业场景里，可靠性、权限、安全和可追踪往往比“自由发挥”更重要。

### 误区二：多 Agent 一定比单 Agent 好

不一定。

多 Agent 会带来协调成本、上下文传递问题、责任边界不清和评估复杂度。

能用单 Agent 或 Workflow 解决，就不要为了概念上多 Agent。

### 误区三：Agent 可以替代产品流程设计

Agent 不是逃避产品设计的理由。

越是 Agent，越需要目标定义、工具边界、状态管理、护栏、日志和评估。

### 误区四：Agent Demo 等于生产可用

Agent Demo 可以很惊艳。

但生产可用需要：

1. 权限；
2. 监控；
3. 日志；
4. 评估；
5. 成本控制；
6. 安全隔离；
7. 回滚；
8. 人工接管。

## 检查清单

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YmM0N2RhM2FjNGY5ZGZkYWZhM2JkMTU3OTU5YTUxMmVfODBiNWExZGUxMzk2YmUzZjYyNmUzOWJmY2MwOTg5N2VfSUQ6NzY0MzM2NTEzMTIyMDYzNDgyMF8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

启动 Agent 项目前，先问：

1. 这个任务真的需要 Agent 吗；
2. 是否可以用 Workflow 解决；
3. Agent 的目标是否可评估；
4. 需要哪些工具；
5. 哪些工具调用有风险；
6. 是否需要记忆；
7. 是否需要单 Agent、多 Agent 或 Agent Team；
8. 多 Agent 之间如何 handoff；
9. 传递哪些上下文；
10. 是否有 guardrails；
11. 是否有 tracing；
12. 是否需要 sandbox；
13. 哪些节点必须人在回路；
14. Bad Case 如何复盘；
15. 成本和延迟如何控制。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZTkzNDIyOGMzM2MzMjEzNmRjNDg5ZmNjMjliZjE2MjFfODQ4NjlhZjlkYjU3ZGQ2ZTE0NjRmY2NmOTMyMWRkYjFfSUQ6NzY0Mjk0MDQ3MjUyODQyNDEzMF8xNzgwNjI5Mzc4OjE3ODA2MzI5NzhfVjM)

## 小结

Agent 是 AI 产品从“回答问题”走向“完成任务”的关键形态。

但 Agent 不是越复杂越好。

当前更稳的路线是：

1. 简单任务优先用 Prompt、RAG、Function Calling 和 Workflow；
2. 目标复杂、路径不确定时再引入单 Agent；
3. 多角色协作时考虑多 Agent 或 Agent Team；
4. 去中心化 Agent Team 属于前沿趋势，需要谨慎表达；
5. 生产化必须补齐 guardrails、tracing、sandbox、权限、记忆、评估和人在回路。

AI 产品经理的关键能力，不是会说“我要做 Agent”，而是能判断什么时候需要 Agent，以及如何让 Agent 可控、可信、可交付。



<synced_reference src-block-id="PuQUdc9atsDNX6b5GqeccxL4nke" src-token="JVildakBNoYCigxssr9c9RqJnJg"></synced_reference>

关联内容

<cite doc-id="MdcfwDxPGiZhRrkBmPwciHZnnyb" file-type="wiki" title="借助飞书CLI用自然语言操作飞书创建云文档" type="doc"></cite>

<cite doc-id="AwZHwEWFXiFlnZkq4GGcaY1Yn1e" file-type="wiki" title="每日AI热点更新" type="doc"></cite>

<cite doc-id="Mq6uwiZhTifXJkkjSL3cPX02n2d" file-type="wiki" title="一文说清情绪陪伴 Agent 产品怎么做" type="doc"></cite>

<cite doc-id="Njr8wjDGwidb8PkzueqcAwAWnVb" file-type="wiki" title="AI产品经理是什么？" type="doc"></cite>

<cite doc-id="GuESwX4XSipKVYke6QJcOtXInbh" file-type="wiki" title="AI火这么久，这54个AI 产品术语你能看懂吗？" type="doc"></cite>

<cite doc-id="RdbKwoBNlir4n6kqFXUcuoKAnVs" file-type="wiki" title="探索Prompt的本质，带你解析AI时代的魔法咒语" type="doc"></cite>

<cite doc-id="X4QXwWMQHi8DJikMV9ccOXVHnHf" file-type="wiki" title="一文讲透你需要知道的Agent通识" type="doc"></cite>

<cite doc-id="FGZuwMNZDilzo9kuSlscFshqnod" file-type="wiki" title="Vibe Coding 与 Agentic Engineering" type="doc"></cite>

<cite doc-id="DAlawS29Kiib6YkfRWKcge82nog" file-type="wiki" title="PM 不死，只是换代：AI 时代产品经理到底还值不值钱？" type="doc"></cite>

<cite doc-id="Fzc5wjBrviqYfvksp1pc3Y5InOb" file-type="wiki" title="微信读书 Skill 来了：Codex / Claude Code 直接调用读书笔记【含教程】" type="doc"></cite>

<cite doc-id="AcKbwVS2ni6DAckgj0Mcxzz6nze" file-type="wiki" title="3 天，带你用AI做出专属个人网站" type="doc"></cite>

<cite doc-id="QfWHwnCH7ico4Zk1pyncNl9Pn0d" file-type="wiki" title="超级个体起点训练营" type="doc"></cite>-免费