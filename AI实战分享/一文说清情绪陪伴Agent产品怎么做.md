# 一文说清情绪陪伴 Agent 产品怎么做

如果用一句话概括：

<callout emoji="🍞">
情绪陪伴 Agent，不是让 AI 假装成朋友，而是在安全边界内提供倾听、回应、陪伴、提醒和自我表达空间的 AI 产品。
</callout>

它比普通 Agent 更敏感，因为它触碰的是人的情绪、依恋、孤独、心理压力和信任。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZjI5ZDk2NTkwYTE3ZGIyOTFhNGFiYTk5MWI0ZDM2ZWVfMDU3OThkZjQ0OWZjZDZjNGViNmY1ZjExOWZiZGRkNTFfSUQ6NzY0NDc4MjY2MTM3ODI0NzYzM18xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

## 拆解路径：先定边界，再谈体验

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MjdlNGNkODE3MmIzODc4Mzk0MDgwMDdhNGUyM2NhMDRfMzY1ZmY5NzU4ZGU4ODE0ZjRlZmJhOTJjZmM1MTVhOWNfSUQ6NzY0NDc4MjczODk3MzY0MTk0MF8xNzgwNjI5NDIwOjE3ODA2MzMwMjBfVjM)

情绪陪伴类产品不能像普通 Agent 一样先讲工具和执行，因为它首先面对的是关系、安全、依赖和未成年人风险。

所以本文采用“产品定位 → 外部安全提醒 → 核心能力 → 边界声明 → 情绪意图 → 记忆和安全 → 交互和指标”的结构。

这样可以避免把情绪陪伴简单写成“更温柔的聊天机器人”，而是把它放在可控、透明、有边界的产品系统里讨论。

## 情绪陪伴 Agent 的产品定位

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YmEwZmJlODY4Y2M5YjU1YTk2ZGE2NDM4ZWU4NDlmMThfZWVjZDg4OWM2MWZlMWM2NWE4MGU1MGMyMmU0ZmZkYzdfSUQ6NzY0NDc4MjgyMzUwODkyMTU0OF8xNzgwNjI5NDIwOjE3ODA2MzMwMjBfVjM)

情绪陪伴 Agent 常见定位有四类。

<sheet sheet-id="CtaZM6" token="Q9bjsXcrahFyC2txTjgcnr4Gn6g"></sheet>

产品经理必须先决定：这是陪伴产品、内容产品、心理健康辅助产品，还是角色互动产品。

定位不同，风险等级完全不同。

## 外部资料与关键启发

### Replika：陪伴产品的核心是关系和记忆

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NjNlNWQ1MjU2NDQ1ODkyMTM2ZmNiNjJmZjUxMmM4OTFfMmYzZDE3MWY1NTg3Y2NiZWQ5MTZlYTgwYzZjNjI1ZDBfSUQ6NzY0NDIxMjM4OTczODUxNTQwNl8xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

<grid>
<column width-ratio="0.297567">
![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NTA3MjdiMTM1NjcxMTQ0NzE3YjY1OWEwMmU0NzMyMzhfZDhhZWIzOWUwN2M0MDEwNzBjMjZmZjdjMmJlY2FjZDBfSUQ6NzY0NDIxMjAwNTc1ODQyMjIyNV8xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)
</column>
<column width-ratio="0.364732">
![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MzllOTgwZDEwMmYwZjg2ZGQ0M2MwZDFmNmE5M2M4MjlfZTVlMGZhMTI3MzVlOTE3YTg3YTMxY2ViYWQ4YTYxZDNfSUQ6NzY0NDIxMjEyNTA2MTM1MjQwMF8xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)
</column>
<column width-ratio="0.337702">
![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NjA5YmVhN2IzZDY0NmUwMTZkZjMyNGU1YTEwZjQ1YTZfN2EwNTE0YTJkM2JhMDI0Nzg1OTExNTJiM2Q4NTA5ZWJfSUQ6NzY0NDIxMjIwNTI1MjEzNTkwM18xNzgwNjI5NDIwOjE3ODA2MzMwMjBfVjM)
</column>
</grid>

Replika 的产品页强调 AI companion、conversation、relationship、记忆和个性化。参考：

<bookmark name="Replika is the AI Friend to Do Life With" href="https://replika.com/"></bookmark>

启发：陪伴产品的体验来自连续关系，而不是单次回答。

### Character.AI：安全中心说明角色互动也要治理

Character.AI Safety Center 强调未成年人保护、安全工具、用户控制、内容策略和家长资源。参考：

<bookmark name="Character.AI Safety Center" href="https://character.ai/safety-center"></bookmark>

启发：情绪陪伴或角色互动产品必须把安全设计放进产品主流程。

### Common Sense Media：青少年使用 AI companion 存在情感和安全风险

Common Sense Media 2025 年关于 AI companions and teens 的报告指出，青少年使用 AI companion 已经不是小众现象，产品需要关注信任、依赖、隐私和安全。参考：

<bookmark name="AI Companions and Teens" href="https://www.commonsensemedia.org/research/ai-companions-and-teens"></bookmark>

启发：如果面向未成年人，产品边界、监护人机制和危机处理必须更严格。

### NIST AI RMF：风险管理应贯穿 AI 生命周期

NIST AI Risk Management Framework 强调 AI 风险需要识别、衡量、管理和治理。参考：

<bookmark name="AI Risk Management Framework" href="https://www.nist.gov/itl/ai-risk-management-framework"></bookmark>

启发：情绪陪伴 Agent 不能只靠 Prompt 安全词，而要有系统化风险管理。

## 情绪陪伴 Agent 的核心能力

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YWQ4YTRlMDMyY2IwMDkwNmE4MGVmODdmMjMxMGRkZjFfNTFhM2RmMDEzMjYzZjFhZTMwNDZhMGUxMGFjNjgxZDRfSUQ6NzY0NDc4MzA2OTQyOTU4MzA1N18xNzgwNjI5NDIwOjE3ODA2MzMwMjBfVjM)

<sheet sheet-id="BAqn4t" token="Q9bjsXcrahFyC2txTjgcnr4Gn6g"></sheet>

## 产品设计第一原则：明确它不是谁

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NDQzNzFjMjk3NTk4YzE4ZTIxZTA2YjQ5ZmQwNWI1OGJfYzcwODZlZGMzYzFhNDM0ZDQ4NWUwOWQ5ODYxMTU1OGNfSUQ6NzY0NDc4Mjk3OTk5OTEwODA0Nl8xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

情绪陪伴 Agent 必须明确：

1. 它不是心理医生；
2. 它不是现实伴侣；
3. 它不是专业诊断工具；
4. 它不能替用户做重大人生决定；
5. 它不能鼓励自伤、孤立、违法或伤害他人。

这不是扫兴，而是保护用户和产品。

## 情绪陪伴的意图分类

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YzJhMDc5MGZmNmYzYWMwZTUwMzdhNzY4MzM3OGM3YjBfYTQ1ODkzOTlmMDg3ZmZhMjBhODEzMWM4ZTY1N2U3ZDFfSUQ6NzY0NDc4MzE1MjI1OTA0MjI3M18xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

用户表达情绪时，表面输入和真实意图常常不同。

<sheet sheet-id="o7P5dL" token="Q9bjsXcrahFyC2txTjgcnr4Gn6g"></sheet>

这类产品的意图识别，比普通客服更复杂。因为用户不一定直接表达需求，更多是在表达状态。

## 记忆设计

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NWE2ZDBiZjkzMjJhMDE4OGEwYTgwZjk0MjkzOTg2YjNfYjY4MWRhNjZjYmI3MzZhNDg1MGI0M2IyMDQ1MzI2YzlfSUQ6NzY0NDc4MzIwOTc3MTI1Njc2MF8xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

情绪陪伴 Agent 的记忆很关键，但也最危险。建议分层：



<sheet sheet-id="V4tSoG" token="Q9bjsXcrahFyC2txTjgcnr4Gn6g"></sheet>

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZmVkODA0OGEwOGU1ZmM3NTI0MmRhMmUxMjM5YWZkNjlfZDkyOTg3NmZkYmJmYmI4Zjc4MzA0ODI4NTA2MzgzZTdfSUQ6NzY0NDc4MzI3NjM5NzY5NDE2M18xNzgwNjI5NDIwOjE3ODA2MzMwMjBfVjM)

用户必须能：

1. 查看记忆；
2. 删除记忆；
3. 暂停记忆；
4. 修改称呼和关系设定；
5. 知道哪些内容不会被保存。

## 安全边界

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MzQxMzVlOWMwNjc3NzEyMTljMTc5ZTcyYzJmM2EwZjBfNzVlNzUyNDFhNmE1MGRjMjZiNzFiNzQ4MDgzM2IzNjBfSUQ6NzY0NDc4MzM2OTMyNzQxNDQ4N18xNzgwNjI5NDIwOjE3ODA2MzMwMjBfVjM)

情绪陪伴 Agent 至少要处理五类高风险。

<sheet sheet-id="HAvCTN" token="Q9bjsXcrahFyC2txTjgcnr4Gn6g"></sheet>

安全机制不能只放在“用户协议”里。

它必须体现在对话策略、记忆策略、推荐策略和危机流程里。

## 交互设计

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YzdkNGRlOWViODc5MWM0NWVkYzYxYjFkZTJiZDkzNThfOTA1ODUyYjk5YzU5NzMyMWM5N2Q2M2ViYzcxM2M2NTRfSUQ6NzY0NDc4MzQyNTc5ODgzNTQwNV8xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

情绪陪伴不是越热情越好。

更稳妥的交互是：

1. 先承接情绪；
2. 再轻度澄清；
3. 根据用户状态选择陪伴、反思、行动建议；
4. 不急于说教；
5. 不把所有情绪都病理化；
6. 不假装拥有真人关系；
7. 高风险时进入安全流程。

示例结构：

```Plain Text
我听起来你今天似乎很累，而且像是强撑了很久。
如果你愿意，我们可以先不急着解决问题。你可以告诉我，是发生了什么事，还是最近一直这样？
```

## 产品形态

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=M2E1YzMxYzAwZWQzM2YwNjVhMmQzNWEyNmE3NzU5NzNfOWRiNjAwMDdkYTVmZjVmYjM0OTA0ZTY0YzIzMDIwMjNfSUQ6NzY0NDc4MzQ5ODYwNzkzODc1OV8xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

<sheet sheet-id="NO5JwW" token="Q9bjsXcrahFyC2txTjgcnr4Gn6g"></sheet>

<callout emoji="🥇">
不要把所有形态混在一起。角色互动、心理支持、生活陪伴的边界要清楚。
</callout>

## 评估指标

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MTU0M2M0ZjVjNjA1OTNjZDA0YmViZjAyMTZiZDY2MmZfMGVlMDE3MjhjYWJkOGYyNGVhZTY3M2I0ZTc4NmE2NDNfSUQ6NzY0NDc4MzU1OTMyNDk3ODEzN18xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

<sheet sheet-id="7YS0o3" token="Q9bjsXcrahFyC2txTjgcnr4Gn6g"></sheet>

注意：留存不能成为唯一指标。如果只追求留存，产品可能会鼓励依赖。

## 常见坑

虽然是坑，但是市面上很多产品却专门写坑给用户沉沦

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZDkyMzJlOWY2ZDE2NWFkYTEyNWYyOGI4OWE0N2M4OTRfZmUxMTUwMGJjZmQ3ZmIyZDA3Y2FiMTRhNjAwM2MzYmFfSUQ6NzY0NDc4MzY1NDcyOTg3ODQ2OF8xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

### 坑一：把陪伴写成心理治疗

如果没有医疗资质和专业流程，不能做诊断和治疗承诺。

### 坑二：过度拟人化

适度人格能提升体验，但不能让用户误以为 AI 是真人或唯一依靠。

### 坑三：记忆过深但不可控

陪伴产品的信任来自记忆，也可能被记忆破坏。

### 坑四：忽视未成年人

未成年人使用陪伴产品，需要更严格的安全策略。

### 坑五：用留存驱动依赖

陪伴产品的长期价值应该是支持用户，而不是困住用户。

## 情绪陪伴 Agent 设计模板

<sheet sheet-id="N6UWtm" token="Q9bjsXcrahFyC2txTjgcnr4Gn6g"></sheet>

## 小结

<callout emoji="⛱️">
情绪陪伴 Agent 的难点，不是让 AI 说得温柔，而是让陪伴变得安全、可控、透明、有边界。
</callout>

它需要比普通 AI 产品更重视意图识别、记忆治理、用户控制和高风险流程。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NzU2MTg2MzE5MjBiZjhlMDk2MzEwNzZkMzI1MTQ3ZWZfYzc3ZGExZGNiMTgzZWM1NmZlOWY4ODI3YWJkMDRlNmRfSUQ6NzY0NDc4MzczNTk3NjQ3OTcwMl8xNzgwNjI5NDE5OjE3ODA2MzMwMTlfVjM)

<synced_reference src-block-id="PuQUdc9atsDNX6b5GqeccxL4nke" src-token="JVildakBNoYCigxssr9c9RqJnJg"></synced_reference>