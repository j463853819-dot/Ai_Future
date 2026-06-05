# AI 时代，用多维表格替代后端管理平台：从重复造轮子到零代码

---

## 一、AI 时代的开发者变了

过去两年发生了什么？

Claude code、Codex、Cursor、Trea、WorkBuddy 这些AI 编程工具，让一个不会写代码的人 10 分钟搭出一个网站。前端不再是门槛。

但有意思的事来了——页面挂在 Vercel 上挺简单，但是数据要怎么对接上呢，这就需要做后端、接口什么的等等。

用户提交的表单、文章列表、产品信息、活动报名记录……这时候你会发现，数据层你要再来一遍：

不是 AI 不能做这些。让 Claude 写个 Express + PostgreSQL + JWT 的后端，也就几分钟。**问题从来不是"做不做得到"，是"值不值得"。**

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MWVmM2Q2YmExMzAyODI0NDZlMGQyOWU5NWQ1YzllOTFfNmVmYjgyNTA1YWEwMTQyZDViMzliZGYwMzZhZTQ5ZDdfSUQ6NzY0NTU1ODYxNDk1ODI5NjI3NV8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

---

## 二、管理后台的"沉没成本"

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZGU4YTg3NDAwMWQ2NzZiMzUxMzVhNmRlMTUyYWIzNDJfMmJkODY5OWNmZTEwOGI2MzM5ZjM2MDNkNTY5NjY5MDBfSUQ6NzY0NTU1ODY5ODY4OTMxODA5OF8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

搭一个完整产品的数据层到底要多少步：

1. 选数据库（MySQL？PostgreSQL？MongoDB？SQLite？）
2. 装驱动，写 ORM，定义 Schema
3. 写 REST API：增删改查四条，每条都要写
4. 写鉴权中间件：登录、JWT、Session 管理
5. 写管理后台页面：列表页、编辑页、搜索、分页
6. 部署上线：环境变量、数据库连接、进程守护
7. 给运营同事开账号、教他们用

对一个后端熟手：能搞定，300 行代码的事。但烦——**每次都是同一套逻辑，换个表名重来一遍**。

对一个刚学会用 AI 写前端的人：直接劝退。装数据库/各种依赖这个环节就能卡半天，即便有了AI，很多因为权限问题，需要在终端去手动执行和安装，烦死人。

对一个运营同事：改个 Banner 图要登录独立后台、记住另一套账号密码、在"网站管理台"和"飞书工作群"之间来回切。

**你最大的敌人不是"做不出来"，是"重复"。**

---

## 三、换个思路：让飞书多维表格当你的数据层

多维表格能当后端，其实有两条路径：

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NDhkODM5ZjQ2NDM4NmQ4NTg1MjEyZGQwNzZmYWVlOWVfMjA2ZTgzZDI2YWQ3ZjcwMjM2YzMzNGQ5OTBmZTczNmZfSUQ6NzY0NTU1ODc1NzI0OTgxMzQ0NF8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

**路径 A：你有自己的网站**

```Plain Text
个人网站 / App  ──飞书 API──►  飞书多维表格  ◄──飞书客户端──  你和你的团队
（只管展示和交互）               （数据存储 + 管理界面）           （就在飞书里改数据）

```

你的网站只做两件事：**展示给用户看，接收用户的输入**。数据存在多维表格里，你和团队打开飞书直接管理。

**路径 B：你连网站都不需要**

```Plain Text
用户扫码/点链接  ──►  表单视图  ──►  飞书多维表格  ──►  自动化 → 群消息通知
（填就行）

（自动入表）           （团队看到新数据）

```

多维表格自带**表单视图**——一键把表格字段生成问卷式表单，分享链接或二维码就行。用户填完提交，数据自动入表。你甚至可以在自动化里配一条规则：有新提交时，推消息卡片到群里通知负责人。

活动报名、Bug 收集、客户反馈、工单提交——这些场景，连网站都不用写。一个飞书表单就闭环了。

不管哪条路径，**没有第二个后台。飞书就是后台。**

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YTliMmRmYmYyMzllYjA0YzM4NDNiOWM4ZGViNjExYzFfOThjMTlkYzNiNzdkZjE4NDQ3NTc1M2U1OGQ0YzcwMzBfSUQ6NzY0NTU1ODgyMDIzOTg1NDU1M18xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)



---

## 四、多维表格为什么能做后端

说实话，鉴权、数据库、CRUD 这些事，AI 也能帮你写。问题不在这。**问题在于你每次都得搭一套，而且用起来不如飞书方便。**

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NDY3ZDYyY2VmOWU3NzExYWM0MzhlMDc2ZGNlYzc5YWFfNGUwYmExMGY0YTIzNDZmNzdmMjEwZTA3NzQ0NTU2NzhfSUQ6NzY0NTU1ODg1NjY3NjAzNTc2OV8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

| 你反正要做的事 | 传统后端 | 飞书多维表格 |
|-|-|-|
| 域名 + DNS + HTTPS | 要搞 | 不一定，如果你的前端用了Vercel 或者多维表格应用搭建，那么这一步也可以不用。如果你想有自己独立的域名才需要 |
| 前端托管 | Vercel / 服务器 | 不一定，甚至可以用多维表格搭建前端，可参考多维表格应用 |
| **表单/问卷** | 接金数据/问卷星，或自己写表单页面 | 表单视图一键生成，数据自动入表 |
| **数据存储** | 装数据库、建表、写 Schema | 建个多维表格 |
| **CRUD 接口** | 写 4 条 API + ORM | 飞书标准 API，一行 fetch |
| **鉴权权限** | 写登录 + JWT + RBAC | 飞书账号自带，表格权限点两下 |
| **管理界面** | 写一整个后台页面 | 表格本身就是管理台，改完即生效 |
| **变更通知** | 接消息推送 SDK | 拖拽一个自动化，数据变了推消息卡片到群里 |
| **版本历史** | 自己写审计日志 | 表格自带 |
| **实时协作** | 做 WebSocket | 原生支持，多人同表编辑不冲突 |
| **给同事用** | 发链接、教登录、配权限 | "打开飞书，点这个表格" |

**关键差异：**

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YzRhZDk3Y2QwNzgzNWY4YTQ3N2VkOTRiZDQ0NDRiMDVfODZjMGQyYzkwM2VjOGZjMTMzOTJlNTFkYTBmODU0Y2ZfSUQ6NzY0NTU1ODkzMDIxMDczNzEyNF8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

你不需要装任何东西。没有 `npm install`，没有 `docker-compose up`，没有数据库连接字符串。建个表格，拿个 token，就上线了。

你的运营同事不用学新工具。他们本来就在飞书里工作。管理数据就是打开一个表格——和平时做 Excel 一样。

一体化这件事，用过才知道多爽。数据在飞书，管理在飞书，通知在飞书。不会出现"这个数据在哪个系统来着"的混乱。

拿来就用。权限体系、实时协作、变更通知、版本历史——全是飞书原生的，每一项都是传统后端要单独开发的功能。

AI 能帮你写代码，但 AI 不能替你运维。多维表格恰好填上权限、部署、通知这几个坑——恰好是 AI 最难帮你搞定的事。

---

## 五、这些场景，你真的不需要写后端

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MjQzMjg3NTg0ZGJlNTdmZGI1YWYxOWYxMjFkYTk2MjFfODYzNGZlODVjZTE1MmZjNzQyNzAzNjhjMWVjNGE5NjhfSUQ6NzY0NTU1ODk3MjMzMzczOTIwMV8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

标了 💡 的，连网站都不需要——一个表单链接就搞定。

| 场景 | 能做什么 | 多维表格当什么 |
|-|-|-|
| 🏠 个人网站 | 博客、作品集、简历站 | 文章管理、项目展示、留言 |
| 📝 内容型产品 | 资讯站、知识库、每日推送 | 内容编辑审核、状态流转、标签分类 |
| 📋 活动报名 💡 | 沙龙报名、课程预约 | 表单视图收集 → 表格汇总 → 名单管理 |
| 🛠️ Bug/反馈收集 💡 | 客户反馈、Bug 追踪 | 表单收集 → 自动分类 → 状态跟踪 |
| 📊 数据看板 | 销售数据、运营指标 | API 定时写入 → 仪表盘自动刷新 |
| 🤖 AI 应用 | GPT 套壳、AI 生成工具 | 用户输入存储、Prompt 模板、结果审核 |
| 🎨 作品审核 💡 | 设计稿投稿、视频投稿 | 表单提交 → 审核状态 → 通过/驳回通知 |
| 📦 轻量电商 | 自有商品页、课程售卖 | SKU 管理、价格更新、上下架控制 |
| 🗳️ 内部问卷 💡 | 团建报名、满意度调查、需求征集 | 表单视图 → 仪表盘自动统计 → 结果群发 |

---

## 六、实操案例：30 分钟搭一个 AI 资讯聚合站

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YzEyMDkxMDg2YzcyNmI4MmU2ZTZlM2RmMWM5YjA2NzBfZWQ4YWI2ZWM4MTczZjFlYzI1YjYwYTMzZDFhMTdhMmZfSUQ6NzY0NTU1OTAwMzczNjY1Njg0M18xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

**场景**：你每天聚合 AI 行业资讯，想做个个人网站展示，同时自己和团队能在飞书里管理内容。

**技术栈**：前端随便选（HTML / React / Next.js / Vue），后端 = 飞书多维表格。

### Step 1：建多维表格（2 分钟）

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NjI5ODdhNzQ2MTVmMDhiNjI2OTFlOGIyMGQ2YjkwZmNfMTAzMDdkZWIwNjUxNGEzMWI3ZjBmZDZmNDAwNzQxNTlfSUQ6NzY0NTU1OTA0MTg2NzAyNTU5M18xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

在飞书里新建一个多维表格，建以下字段：

| 字段名 | 类型 | 用途 |
|-|-|-|
| 标题 | 文本 | 资讯标题 |
| 摘要 | 多行文本 | 一句话总结 |
| 原文链接 | URL | 来源地址 |
| 来源 | 单选 | OpenAI / Anthropic / Google / 其他 |
| 发布日期 | 日期 | 用于排序和时间线展示 |
| 状态 | 单选 | 草稿 / 待审核 / 已发布 |
| 封面图 | 附件 | 文章卡片封面 |
| 作者 | 文本 | 编辑署名 |

### Step 2：获取 API 凭证

在飞书开放平台（open.feishu.cn）创建一个应用。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YWZjZmIyYTI1ZDlhZjRmNWRlMWYzNzhmNThlNjBmOTJfNjg4OGQ5NTIxMjJkN2RkNzE0ZjE0NzUyMGY0ZmU4YTRfSUQ6NzY0NTIxMjQxNjkzMDc0NTI5N18xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

点击创建应用按钮

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MGI4NjA0NWM0ZGE3ODNkMTRiNzZhMjllYTljOTRkMTJfYzcyNjE2Mjg1YmNkYWZiODVhZjk1ZTEzOTM0NTdiYTZfSUQ6NzY0NTIxMjQxODI2OTEyMTQ3OV8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

填写基本信息

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MGZhOGE4MjY1NWNmNTJmNGIxN2Y4ZjVmODc3ODZjNzhfZWNjY2NhOWUwN2NmYTQ3NDMzNWJmYmI4ZjU1ODUxZjZfSUQ6NzY0NTIxMjQxOTM5MjAxNTMyMl8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

拿到 `app_id` 和 `app_secret`。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YTAyNThiMDIyMzVhOTAzZjM0NDRiOTYyMjAwYjMzY2NfOTk1NzEwOTE2MDlkYmNjYTRiODBlZjM4MjBmMjUzYjFfSUQ6NzY0NTIxMjQxNzAxODY2MTg1Ml8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

开通"多维表格"权限，

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=OTk2NTY2MzBmZmU5MTUzZGM1MmNlZWJjM2M5MDJiZWFfNTVlOTY4MzkyNjZhMzdkNTY4NGY4Nzk0MzNjNDNhNmFfSUQ6NzY0NTIxMjQxOTI0NTI4MDQ2MF8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NWQ4NjIwZWQ4NDU1NjViNDc4NDQ4NDI5MDFkMDU1NjNfYjdjOGI4ZjZhMDhjNDZkYzcwYzgwZjg4YWRmNmVkNzlfSUQ6NzY0NTIxMjQxODk2NDMxMDk3OF8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

然后找到多维表格的 `base_id` 和 `table_id`（在表格 URL 里就有）。其实就是链接。

记得把这几个都发给AI ，appid、appsecret、多维表格链接。

告诉ai：

```Plain Text
资讯列表从你的多维表格获取数据，咨询详情中的正文需要将【原文链接】中的内容展示。
```

如果你不想嵌入或者新打开资讯链接，可以和ai说：

```Plain Text
我希望你明白我的诉求是希望你帮我从多维表格中的【原文链接】中飞书文档的链接获取文章内容，直接展示在页面上。内嵌也不是跳转，是直接把正文平铺在一个新的页面
```

### Step 3：前端从表格读数据

```JavaScript
// 获取 tenant_access_token
const tokenRes = await fetch(
  'https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal',
  {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ app_id: 'xxx', app_secret: 'xxx' }),
  }
);
const { tenant_access_token: token } = await tokenRes.json();

// 读取"已发布"的资讯列表
const res = await fetch(
  `https://open.feishu.cn/open-apis/bitable/v1/apps/<equation>{baseId}/tables/</equation>{tableId}/records?filter=CurrentValue.[状态]="已发布"&sort=[{"field_name":"发布日期","desc":true}]`,
  { headers: { Authorization: `Bearer ${token}` } }
);
const { data } = await res.json();

// data.items 就是你的资讯列表，渲染到页面上

```

就这么几行。没有数据库连接，没有 ORM，没有自己写的分页逻辑。飞书 API 自带过滤、排序、分页。

### Step 4：运营直接在飞书管理内容

- 打开飞书，点击这个多维表格
- 新增一行，填标题、摘要、链接、来源
- 状态从"草稿"改成"已发布"
- 切回网站，刷新——资讯已经上去了

你的文案同事不用知道什么是 API，什么是数据库。她们只需要会填表格。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NGI4YTcwZGNhMzRmMTgwNjYwYWUxNzM0YzcyOTIxMTJfOGUyOTkxMTgzMjNjYmZjZjE2MjZkMDRjN2M1YWNlMmJfSUQ6NzY0NTU1OTE2Nzc5MDEwNzU5Nl8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

### Step 5：配一个自动化通知（2 分钟拖拽）

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZjAzOWNlNTM3OTE3MWE5M2Q2MTdkZjEwNzg5YmEzMGZfMWI2MjJlOGZjZTY5YzVlYTRjM2Y1YjJjNjI4MTk1ZDJfSUQ6NzY0NTU1OTIwMTc5NTgzNjg2Nl8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

在多维表格里拖一个自动化流程：

- **触发条件**：新增记录
- **执行动作**：飞书机器人 → 发送消息卡片到管理群
- **卡片内容**：标题是"[{标题}] 已提交，等待审核"，下方带上摘要和来源

再拖一个：

- **触发条件**：记录中"状态"字段被修改为"已发布"
- **执行动作**：发送消息给编辑 → "你的资讯 [{标题}] 已发布"

不用写一行代码。全程拖拽。

**效果总结**：你的网站只管展示和交互，所有内容管理在飞书里完成。你省了一个数据库、一套 API、一个管理后台、一套消息通知系统。

### 零前端版本：如果你只是内部收集资讯

不需要网站。建个多维表格，配一个表单视图给团队成员填资讯，再拖一个自动化——新提交时推消息到群里审核。审核通过后在表格视图里直接浏览。**5 分钟搞定，一行代码不用写。**

网站是可选的——取决于你要不要公开展示。数据管理的核心，从建表那一刻就已经完成了。

---

## 七、什么时候别用多维表格做后端

诚实地说，这套方案有明确的边界。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=N2Q4M2Y1ZTEyYzA2YjQ2ZGI0ZTk2YjEzYTViNWUzMThfM2U1ZWY4YTkxMzkzODE5Zjg4MWFkN2M1NjkzYTE0MDVfSUQ6NzY0NTU1OTI1MDI0NTgzMTYxMF8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

**1. 数据量太大**

单表通常 5 万行上限（企业版可扩）。如果你的业务是百万级用户、每天几万条写入——多维表格不是为这个设计的。拆分归档能缓解，但本质上它是个表格，不是数据仓库。

**2. 对响应速度有极致要求**

飞书 API 走的是云端服务，延迟不在你控制范围内。如果你的场景需要毫秒级响应（比如实时竞拍、高频交易），老老实实用传统数据库。

**3. 业务逻辑非常复杂**

字段公式能算点东西，但别指望它替代完整的后端语言。复杂的事务处理、多表嵌套 JOIN、自定义算法——这些还是写代码更靠谱。多维表格负责"存和管"，代码负责"算和跑"。

**4. 数据必须私有化部署**

数据存在飞书云端。如果你的业务有合规要求（金融监管、涉密数据），数据必须在自己服务器上——那不行。

**5. 需要离线能力**

多维表格是纯在线服务。如果用户场景需要本地优先、离线编辑、断网同步，它做不了。

**一句话判断**：如果你的后端本来就是一个简单的 CRUD + 管理面板，多维表格完美替代。如果需要的是一个真正的后端业务系统，它只是拼图的一块，不是全部。

---

## 八、你可以往这些方向拓展

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ZDdiMjE0YzI0YzA3YzUxYzc4NTNkN2JiZWM1NGU2ZWVfN2FjYmE5ZGNiYmI5ZjA2NDJlMGYxYTU4ZGMwZGM0MGNfSUQ6NzY0NTU1OTI4MTYyNjA0MTUyOV8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

一旦数据在飞书多维表格里，能玩的东西很多：

**飞书审批流** — 资讯发布前走审批，通过后自动把状态改成"已发布"，网站同步上线。

**仪表盘** — 本月发布量统计、来源分布饼图、热门资讯排行。飞书表格自带仪表盘视图，拖拽生成，不用接任何 BI 工具。

**多表关联** — 建一个"分类表"（科技 / 商业 / 开源），和"资讯表"做关联记录。再建一个"作者表"，和资讯关联。三张表的关联关系，飞书原生支持，不用写 JOIN。

**Webhook 回调** — 表格数据变更时，飞书可以回调你的服务端。比如状态变成"已发布"时，自动触发一次网站构建部署。

**跨平台同步** — 同一份数据同时服务于网站、微信小程序、公众号。数据源只有一个——飞书多维表格。

---

## 九、总结

> AI 帮你写代码，飞书帮你管数据。你只管创造。

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MTA3YjQ3NGU4ZGZhMDg5NjFlM2JlNGE2MDUwZWRiZDdfYWUyMzk0NDgxMWJjZjZhZjFkZjk2NjIzZDhlMTgzM2NfSUQ6NzY0NTU1OTMzNjA0Mjc3NzU0N18xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

你是独立开发者？省掉数据层开发时间，一个人搞定全栈产品。

你是刚学会用 AI 写代码的新手？会写前端但不想碰后端？多维表格就是你的数据库 + 管理后台。

你是小团队的技术负责人？内部工具告别开发排期。让业务团队直接在飞书里管理数据，你只负责把网站搭好。

你是运营或内容编辑？改数据终于不用找开发了。飞书就是你的后台，和日常工作在一个地方。

---

## 十、互动时间

![](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MzYzNGM4NTAzODk4OTg5MTExNmJiZGE2NTZhZjgyOTVfYTAzMGY4YTdkZmMxN2Y3NmQ5NTJhMmUxOGFiNmY2OGFfSUQ6NzY0NTU1OTM2MzMyNjgwNzAwMF8xNzgwNjI5NDA1OjE3ODA2MzMwMDVfVjM)

聊聊看：

1. **你在哪个场景最想试试这套方案？**A. 个人博客B. AI 套壳产品C. 内部运营工具D. 活动报名
2. **你上一个项目的管理后台，从搭环境到能改第一条数据，你用了多久？**
3. **用多维表格做后端，你最担心什么？** 性能瓶颈？API 调用频率限制？安全问题？留言说说，我帮你踩坑。

<synced_reference src-block-id="PuQUdc9atsDNX6b5GqeccxL4nke" src-token="JVildakBNoYCigxssr9c9RqJnJg"></synced_reference>