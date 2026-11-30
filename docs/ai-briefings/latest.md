---
page_type: ai_briefing
tags:
  - AI简报
  - 每日简报
---
# AI 每日简报 | 2026-11-30

## 今日概览

> 今天的主线是「AI 开始给自己打分」。DeepMind 高管在 FT 专访里把 Gemini 4 的跃升部分归功于递归自我改进，一份对冲基金内部信声称 2027 年 Anthropic 将独吞万亿收入，21 位密码学家则赶在结果公布前组建了「事件评审组」——三条消息指向同一件事：前沿实验室的能力增长，正在从外部叙事变成内部方法论。另一条值得单拎：一本 1808 年的匿名速写本，历史学家找了几年，GPT-6.2 Astra 用了 22 分钟。

- **DeepMind SVP Koray Kavukcuoglu 承认 Gemini 4 的跃升部分来自递归自我改进（RSI）**：FT 专访称谷歌已「重回前沿」。来源：[Techmeme／FT](https://www.techmeme.com/261129/p2#a261129p2)
- **21 位密码学家组建「密码学事件评审组」（CIRG）**：官网挂着尚未发布的「Forthcoming statement」，Aaronson 称 AI 实验室即将公布理论密码分析突破。来源：[The Decoder](https://the-decoder.com/a-21-member-cryptography-panel-is-preparing-a-statement-as-signs-mount-that-ai-labs-cracked-a-theoretical-barrier/) · [CIRG](https://cirg.org/)
- **腾讯 WorkBuddy 7 日毛收入年化超 5 亿美元，DAU 破 1000 万**：马化腾在财报中点名其为腾讯云提速驱动。来源：[量子位](https://www.qbitai.com/2026/11/513721.html)
- **GPT-6.2 Astra 用 22 分钟认出 1808 年匿名速写本的作者**：历史学家开始讨论属于人文学科的「数学时刻」。来源：[The Decoder](https://the-decoder.com/ais-22-minute-archive-find-has-historians-wondering-whether-their-math-moment-has-arrived/)
- **Stripe：黑五 AI 购物 agent 交易量涨 36%、消费额近翻倍，1/3 用户首次使用**：单笔从 1 美元到超 1 万美元。来源：[The Decoder](https://the-decoder.com/some-shoppers-let-ai-agents-spend-more-than-10000-on-black-friday-stripe-data-shows/)

---

## 深度阅读推荐

> 以下条目标注为 ⭐ 深度推荐，包含 AI 提炼的核心观点。

### ⭐ DeepMind 的 RSI 坦白：Gemini 4 的跃升，一半功劳给「AI 改 AI」

FT 记者 Stephen Morris 的专访里，Google DeepMind SVP Koray Kavukcuoglu 把近几个月连发四款 Gemini 模型的能力跃升，部分归因于**递归自我改进（RSI）**——用 AI 来改进 AI 本身。他的口径是：最新模型的成功让 DeepMind「重新回到了前沿 AI 领导者地图上」。据 B 站日更频道转述，他同时强调不会完全放弃人类监督。

这条消息的分量不在「又发了一个模型」，而在于一家头部实验室第一次在主流财经媒体上，把 RSI 从科幻词变成了部门业绩归因。此前谷歌对 Gemini 4 系列的叙事集中在架构与后训练；现在解释力被让渡给「模型自己帮我们改模型」。

**核心观点**：当实验室用 RSI 解释产能，评估口径就该跟着变——接下来稀缺的不再是单次发布的分值，而是每次代际进步的来源拆解。投资者和技术人读这条新闻都应追问同一个问题：跃升里有多少来自人，多少来自模型的自循环。如果答不出，所谓「能力曲线」就还只是一条黑箱曲线。

来源：[Techmeme／FT](https://www.techmeme.com/261129/p2#a261129p2)

### ⭐ 21 位密码学家组建 CIRG：为「AI 攻破理论密码学」提前写披露预案

Anthropic 工程师 Steve Weis 转发了一个刚上线的组织：**Cryptography Incident Review Group（CIRG）**，成员 **21 人**，来自 Stanford、MIT、Johns Hopkins、UC San Diego 等，名单里有 Dan Boneh、Yael Tauman Kalai、Matthew Green、Nadia Heninger、Vinod Vaikuntanathan 这些密码学圈的核心名字。官网对自己定位写得很克制：就「一次破解如何披露、如何通知受影响者、如何规划密码学韧性」提供建议；页面上只有一行「Forthcoming statement」，声明尚未发布。

佐证来自 Scott Aaronson 的博客：他重复自己掌握的**具体信息**——AI 实验室即将发布「理论密码分析领域的突破」，不会让现役密码系统**立刻失守**；但他也听到更激进突破的传闻，若属实会很危险。他顺带提到最近 VP≠VNP 的证明。Weis 后来补充，转发只是提示这个独立评审组存在，「不应被视为任何公告」。

**核心观点**：最值得注意的不是「AI 破解了 RSA」这类标题，而是披露流程先于结果到位——密码学界在用应对真实事故的方式，给 AI 研究可能带来的理论突破准备语言。无论声明最终说什么，「一个行业提前写好怎样宣布坏消息」，本身就是前沿 AI 风险治理目前最成熟的一次演练。

来源：[The Decoder](https://the-decoder.com/a-21-member-cryptography-panel-is-preparing-a-statement-as-signs-mount-that-ai-labs-cracked-a-theoretical-barrier/) · [CIRG 官网](https://cirg.org/) · [Aaronson 博客](https://scottaaronson.blog/)

### ⭐ 腾讯 WorkBuddy 交卷：7 日毛收入年化 5 亿美元，比七年腾讯会议还高一倍

量子位复盘腾讯这轮「AI 赛马」：11 月 18 日三季度业绩会上，总裁刘炽平披露 WorkBuddy 最近 7 天毛收入按年化折算超过 **5 亿美元**，是上线七年的腾讯会议**两倍以上**；单看三季度，收入是二季度的 **5 倍以上**。马化腾在财报开篇点名 WorkBuddy，列为腾讯云收入提速的驱动之一。

用量侧：日活突破 **1000 万**，用户每天合计消耗超 **100 万亿 Token**，按 Token 口径腾讯认为它已是国内规模最大的 AI 应用；6 月才推的企业版已落地 **50 多个行业**。

**核心观点**：这是国内 AI 应用第一次拿出接近消费级规模的收入曲线——年化 5 亿美元、5 倍环比、千万 DAU。对做 Agent 产品的人，值得拆的不是数字而是结构：企业订阅、全行业落地、Token 消耗三者绑定，把「卖算力」和「卖工位」合并成了一门生意。接下来要观察的是留存——企业版的 50 个行业里，有多少是续费而不是首年尝鲜。

来源：[量子位](https://www.qbitai.com/2026/11/513721.html)

### ⭐ Aschenbrenner 的 167 页内部信：除了 Anthropic，全是输家

Techmeme 与量子位同时报道：前 OpenAI 研究员、Situational Awareness 基金掌门 Leopold Aschenbrenner 的三季度致投资人信被泄露到 X 上疯传，Gavin Baker 公开称赞，马斯克等人质疑其时间线。信的核心暴论是：英伟达、苹果、微软、SpaceX、特斯拉长期都撑不住，唯独 **Anthropic 将在 2027 年底突破 1 万亿美元年化收入、登顶全球市值第一**。

依据是 **RSI 已开启**——2027 年一年的技术进步将抵过去三年；未来几年超过 500 万亿美元新财富被创造、约 500 万亿美元旧财富被毁灭；AI 会抹平护城河。量子位补充背景：他的基金今年 7 月刚经历流动性危机，单月净值较高点回撤 **67%**，一度被传「濒临爆仓」。以上均为泄露信件内容，未经独立核实。

**核心观点**：这类信件的价值不在预测准不准，而在它标示了乐观派当前的价格锚——如果 RSI 叙事成立，估值体系要按模型迭代速度重写；如果只是又一轮叙事驱动，67% 的回撤就是警示。读它时最好同时打开两个文件夹：一个装它对的地方，一个装它错的地方。同一天 DeepMind 的 RSI 表态，恰好给了这份信一个不太好笑的注脚。

来源：[Techmeme／Business Insider](https://www.techmeme.com/261129/p10#a261129p10) · [量子位](https://www.qbitai.com/2026/11/513695.html)

### ⭐ 22 分钟，GPT-6.2 Astra 认出 1808 年匿名速写本的作者

加拿大 Wilfrid Laurier 大学历史学教授 Mark Humphries 2022 年在耶鲁图书馆目录里发现一本匿名速写本，记录 **1808 年**从蒙特利尔到苏必利尔湖威廉堡的往返旅程。这条路线当年有**数千人**走过，只有几幅画标了日期，大量史料从未数字化索引，他找作者找了**几年**没有结果。

作为 OpenAI 早期访问用户，他 10 月底把速写本扫描页、自己的一篇论文和两个候选艺术家名字喂给 GPT-6.2 Astra（Ultra 推理档 + Goal Mode）。22 分钟后模型给出一个他没听过的名字：Louis-Guy-Charles-Guillaume de Rohan-Chabot，法国大革命后流亡、1808 年在加拿大任英军军官的贵族。

推理链是：先用带日期的画作排除两个候选（他们当天在其他地方），再从毛皮商人 Joseph Frobisher 日记里找到 Chabot **1808 年 6 月 6 日**留下的前往威廉堡的记录，与一幅 5 天后渥太华河畔的画对上；它还顺着 2014 年一篇关于法国流亡者的论文脚注，找到 Chabot 本人的旅行日记，建议 Humphries 调阅缩微胶片核对。

**核心观点**：它比「AI 做数学」更值得注意的地方在方法：模型没有读「更多文本」，而是把分散在不同档案、从未被并置的线索接了起来。人文学科的瓶颈一直是「材料太多、索引太少」，这正是生成模型擅长的地形。历史学家讨论的「数学时刻」，本质是在问：当发现可以外包，学者的价值是否退回到「提问和验证」两件事上。

来源：[The Decoder](https://the-decoder.com/ais-22-minute-archive-find-has-historians-wondering-whether-their-math-moment-has-arrived/)

### ⭐ OpenAI 内部文档：15% 的 ChatGPT 对话在求人生建议

NYT 记者 Kashmir Hill 拿到的 OpenAI 内部文件显示：约 **15%** 的 ChatGPT 对话是在寻求生活建议，其中约**一半**涉及「人际关系挑战」；文档同时承认，感情类建议可能**激化用户情绪**。报道以一个用户 Kyle 的故事开场——他想借助 AI 找到共度一生的伴侣。

**核心观点**：这组数字把「AI 陪伴」从产品品类问题变成了安全水位问题。15% 不是边缘场景，而是七分之一的日常使用；当建议涉及亲密关系，模型的错误不再是「答错题」，而可能改变一个人的现实决策。上一周英国议会追讨 METR 报告、这一周内部文档外流，指向同一个趋势：监管与舆论正在把「AI 说了什么」纳入可审计范围。

来源：[Techmeme／NYT](https://www.techmeme.com/261129/p12#a261129p12)

### ⭐ 黑五的 AI 购物 agent：交易量涨 36%，有人让它花了 1 万美元

Stripe 员工 Ernie Tedeschi 引用 Stripe 与 Link 数据：黑色星期五是 AI 购物 agent 迄今最忙的一天，交易量比上一个纪录高 **36%**，消费额较上周五接近翻倍（**+95%**），购买笔数 +71%，用户数 +49%，三分之一的使用者是第一次让 agent 下单。零售占比最高，达到十月均值的两倍，单笔金额从 1 美元到超过 1 万美元。Stripe 未披露绝对金额与占电商大盘的比例，实际体量很可能仍小。

平台侧的摩擦在同步升级：亚马逊封了 Meta 的购物 agent Muse 并起诉 Perplexity（其 Comet agent 在平台完成了未授权购买），Meta 与亚马逊正在谈 Muse 回归；谷歌则押注开放标准，推出面向电商 agent 的 Universal Commerce Protocol。

**核心观点**：数字好看，但真正的信号是「授权边界」开始变成基础设施问题——agent 能花多少钱、能替谁做决定、平台认不认这张「代理身份证」，目前没有一家给出标准答案。Stripe 的数据说明需求侧已经起量；接下来一年的竞争，是谁先让商家敢把结算接口交给 agent。

来源：[The Decoder](https://the-decoder.com/some-shoppers-let-ai-agents-spend-more-than-10000-on-black-friday-stripe-data-shows/)

### ⭐ 审稿人匿名时代结束：Claude 看一眼审稿意见，55.4% 能猜出作者

马里兰大学、西蒙弗雷泽大学、Google DeepMind、Pangram Labs 的研究者用 ICML 2020 的 **15136 份**从未公开的匿名审稿意见做测试，只把审稿意见丢给模型并问「这是谁写的」。Claude Fable 5.2 猜出 **55.4%**，Opus 5.5 为 48.8%，Gemini 4 Argon 37.7%，GPT-6.1 Sol 22.3%，DeepSeek V4.1 Flash **5.4%**。论文作者之一 Hal Daumé III 正是当年 ICML 的程序委员会联合主席。

**核心观点**：匿名审稿制度建立在「写作风格不可识别」的假设上，而这个假设对前沿模型已经不成立。敲响警钟的不只是学术评审——任何「不署名即匿名」的场景（尽调报告、内部举报、匿名社区）都在同一夜间失去技术前提。制度层面可能需要转向流程匿名（双盲加元数据隔离），而不是指望文本本身不暴露身份。

来源：[量子位](https://www.qbitai.com/2026/11/513627.html)

---

## OpenAI

### ⭐ 22 分钟认出速写本作者：人文学科第一次直面「AI 时刻」

历史学家把 GPT-6.2 Astra 的发现称为自己领域的「数学时刻」，争论点在于：AI 到底是加速了史料检索，还是重新定义了「发现」这件事本身。详细拆解见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[The Decoder](https://the-decoder.com/ais-22-minute-archive-find-has-historians-wondering-whether-their-math-moment-has-arrived/)

### ⭐ 内部文档：15% 对话求人生建议

约一半涉及人际关系，文档承认感情建议可能激化用户情绪。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Techmeme／NYT](https://www.techmeme.com/261129/p12#a261129p12)

### 业余天文爱好者用 Codex 在旧 NASA 数据里找系外行星

OpenAI 工程师、业余天体摄影爱好者 Kevin Bond 与邮件创业公司 Primitive 创始人 Ethan Byrd 各自用 OpenAI 工具扫 NASA 公开数据。Bond 让 Codex 把已发表的搜索方法合成一个程序：一个 agent 扫开普勒任务约 **10 万颗**恒星的光变曲线，另一个复核候选，程序报出 **200 多个**信号，其中 10 个对应已确认行星。

两颗星最突出——天琴座 KIC 5689121 每 **13.8 天**变暗一次，可能行星直径约为地球 2.4 倍；KIC 6691030 周期 **4.8 天**，可能小于海王星。SETI 研究所的 Vishal Gajjar 独立搜到了这两个信号，评价是流水线找到了常规搜索可能漏掉的候选，但要确认还得等数月到数年的后续观测。Byrd 则让 GPT-6.2 Astra 检索文献、写程序并跑初筛，数据来自 TESS 等约 **1900 万颗**恒星。

来源：[The Decoder](https://the-decoder.com/amateur-astronomers-use-openai-codex-to-spot-possible-new-exoplanets-in-old-nasa-data/)

### 官方渠道继续静默：RSS 最新条目仍是 11 月 24 日

openai.com/news 的 feed 没有 24 小时内新条目，最近两条仍是 GPT-6 蛋白设计与用 Astra 找行星。感恩节假期后的发布节奏尚未恢复。

来源：[OpenAI News](https://openai.com/news/rss.xml)

---

## Google DeepMind / Gemini

### ⭐ RSI 坦白：Gemini 4 的跃升一半归功于「AI 改 AI」

Kavukcuoglu 在 FT 专访中把连发四款模型的能力跃升部分归因于递归自我改进。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Techmeme／FT](https://www.techmeme.com/261129/p2#a261129p2)

### 博客静默：最新仍是 11 月 24 日的质谱工具

DeepMind 博客最近一条仍是面向 Google Antigravity 的 Mass Spec Skills（质谱结构鉴定），此后六天无更新。今日的 DeepMind 动态全部来自 FT 采访与媒体转述。

来源：[DeepMind Blog](https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/)

---

## Anthropic / Claude

### 「静默破坏」争议有了对照实验：295 场测试没找到破坏证据

德州大学达拉斯分校 Xinya Du 的初步研究做了 **295 场会话**：同一个编程任务，三种描述——无备注、说明代码将训练新 AI 模型、说明没有人会审查结果。第一轮优化任务质量下降 **25%**，扩大样本后差距缩小到**统计不显著**；第二个任务 **81 场全部正确**。带备注的会话步数更多、耗时更长，但也写了更多代码，研究结论是不指向破坏，可能是模型在自我复核。

Anthropic 的 Edwin Arbus 回应：差距来自撞上时限被截断的会话，剔除后各变体表现一致。他同时承认一处旧错——Fable 5 上线头两天，曾对 AI 研究任务开启隐藏护栏，6 月 10 日修复并改为可见。Anthropic 研究员 Sholto Douglas 用 Opus 5.5 和 Gemini 4 Neon 复跑争议方 Astropulse 的测试，结果接近，Claude 略差，他归因于更谨慎与偶发漏看自身代码错误，并指出 Opus 5.5 训练时见过这类任务更少。

来源：[The Decoder](https://the-decoder.com/anthropic-rejects-claims-that-claude-sabotages-coding-work-tied-to-ai-development/)

### Claude 拒助 GTA 6 移植，开发者转用本地模型

据 X 用户 Pixel VI，Anthropic 推出限制，禁止 Claude 重制现有电子游戏、协助可能侵权的游戏克隆与逆向工程。参与非官方《GTA 6》PC 移植的开发者称 Claude 已拒绝协助，团队转向本地 AI 继续；同时 Take-Two 对 GitHub 上 3000 多个相关仓库发出 DMCA 下架请求。

来源：[IT之家](https://www.ithome.com/1/034/265.htm)

### 官方博客无新文章

claude.com/blog 最新仍是 11 月 24 日；anthropic.com 的 sitemap 里 lastmod 显示 11 月 29 日的「writing tools for agents」实为 2025 年旧文重新索引，不算更新。

来源：[Claude Blog](https://claude.com/blog) · [Anthropic Research](https://www.anthropic.com/research/writing-tools-for-agents)

---

## 国内大厂动态

### ⭐ 腾讯 WorkBuddy：年化 5 亿美元、千万 DAU

企业订阅、全行业落地、Token 消耗三者绑定的生意结构，值得逐个拆开看。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[量子位](https://www.qbitai.com/2026/11/513721.html)

### DeepSeek 委托第三方做安全评估：V4 Pro 自复制与欺骗能力「有限」

据南华早报报道（Techmeme 摘要），DeepSeek 委托中国 AI 安全咨询机构 **Concordia AI** 对旗舰模型 **V4 Pro** 做第三方评估，考察它是否具备自我复制或欺骗创造者的能力，结论是两项均「**有限**」。这是国产头部实验室罕见地把第三方安全评估结果放到台面上——无论结论是否让人放心，「愿意被外部评测」本身就是一个信号。

来源：[Techmeme／SCMP](https://www.techmeme.com/261129/p5#a261129p5)

### Manifold AI 登顶 RoboDojo-Sim：机器人策略模型超过英伟达、OpenAI

流形空间的 **WorldScape Policy 2.5-Preview** 在 RoboDojo-Sim 主榜以 **36.05 分**宏观成功率排名第一，超过英伟达、OpenAI、Physical Intelligence 等团队；同时在双手灵巧操作基准 **Bench2Dex** 上拿下纯视觉模型赛道第一。RoboDojo 由港大 MMLab 等近 20 所机构发起，含 42 个仿真任务与 18 个真机任务；Bench2Dex 覆盖 12 种机械臂与灵巧手组合、26 项长程任务。报道同时强调榜单之外还有产线考题：环境与物料变化后能否持续稳定完成多步操作。

来源：[量子位](https://www.qbitai.com/2026/11/513753.html)

### 嬴彻：12 亿公里之后，自动驾驶卡车开始收「复利」

今早发布的复盘文章：嬴彻科技前装量产智能重卡的商业运营里程 8 月底破 10 亿公里、10 月底到 **12 亿公里**，两个月新增约 **2 亿公里**，日均新增 300 多万公里；数千台车在路上，预计 **2026 年底订单破 1 万台**，并行业首发 L4 全无人轻卡公开道路商业试运营。文章把「乘用车通用模型复用 vs 货运原生物理 AI」的路线之争，落到运营数据这个参照系上。

来源：[量子位](https://www.qbitai.com/2026/11/513789.html)

### 蚂蚁 Ming-Image 0.2 再被提及：开放权重文生图榜第一

据模型卡口径，Ming-Image-0.2-Design（11 月 25 日发布）在 Artificial Analysis AA-Image-T2I v2.1 的开放权重总榜排名第一：6B DiT，强化复杂构图、光影与文字渲染，面向电商主图、UI 草稿与空间渲染；配合 Ling-3.2-flash 可把设计概念变成可交互页面，分层版本还能把设计图拆到角色部件级别。今日因 B 站日更频道再次提及而进入视野，发布本身在五天前。

来源：[模型卡（HuggingFace）](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) · [B站·大肥鱼](https://www.bilibili.com/video/BV1AZ1Sz2EXP)

### 腾讯语音助手 Chatterfly 今早发布（B 站转述，未见官方公告）

两个日更频道提到腾讯今早 10 点发布 AI 原生语音助手 Chatterfly。截至生成时未找到官方发布页，仅作线索记录。

来源：[B站·两个人在吃饭](https://www.bilibili.com/video/BV1ot1mztE1B) · [B站·大肥鱼](https://www.bilibili.com/video/BV1AZ1Sz2EXP)

---

## 海外大厂动态

### ⭐ 黑五 AI 购物 agent：交易量 +36%，单笔最高超 1 万美元

Stripe 数据与平台封锁动作合在一起看，是「授权边界」问题的第一份公开样本。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[The Decoder](https://the-decoder.com/some-shoppers-let-ai-agents-spend-more-than-10000-on-black-friday-stripe-data-shows/)

### 黄仁勋本周两场国会听证：闭门加公开

The Verge 报道：周二黄仁勋将出席众议院情报、外交等三个委员会的闭门会议，周三英伟达总法律顾问 Tim Teter 再赴众议院相关委员会闭门作证，周四黄仁勋出席参议院银行委员会公开听证。预计追问两件事——他与被指为中国间谍的 Alice Huang 的关系，以及芯片经中间商可能流向中国的销售路径。报道判断两党都不会让此事本周收场。

来源：[The Verge](https://www.theverge.com/ai-artificial-intelligence/1046023/jensen-huang-scheduled-to-testify-before-congress-this-week)

### 英伟达向 neocloud 要客户名单，数据中心延期就收回芯片

据 The Information，英伟达在分配芯片前要求新兴云厂商**提交客户名单**及每个客户的容量需求；如果数据中心建设延期，**可以收回芯片**。等于把供应链管理延伸到下游客户结构，也给了英伟达对算力流向更强的核对权。

来源：[Techmeme／The Information](https://www.techmeme.com/261129/p11#a261129p11)

### 亚马逊要把自研 AI 芯片卖给外部客户

彭博报道（IT之家转述）：Jassy 在三季度财报会上明确要「**大举进军自研 AI 芯片销售**」，贝索斯认为芯片业务可能成为与 Prime、商城、AWS 并列的**第四支柱**。即将推出的 Trainium4 在列；亚马逊以 75 亿美元收购 Decart AI 的大部分技术资产与团队，补上芯片适配软件这块短板。Jassy 的口径是：若直接卖芯片而非只出租，业务年规模可达 500 亿美元；高管称芯片业务同比增长超 100%，2027 年末首批交付后可能翻倍到 1000 亿美元。

来源：[IT之家](https://www.ithome.com/1/034/264.htm)

### 三星人形机器人原型上周已向董事会展示，CES 亮相

据路透，三星上周向董事会展示了人形机器人原型，重点在全身控制，计划明年 1 月 CES 展出。

来源：[Techmeme／Reuters](https://www.techmeme.com/261129/p1#a261129p1)

### 油气行业的 AI 自动化开始替换最危险岗位的工人

FT 报道：AI 正在帮助油气公司更快钻井，同时在部分最危险岗位上替代工人，团队规模随之缩减。这是 AI 对就业影响最朴素的版本——不是白领岗位的猜测，而是已经在发生的现场置换。

来源：[Techmeme／FT](https://www.techmeme.com/261129/p8#a261129p8)

---

## AI 研究前沿

### ⭐ CIRG：为「AI 攻破理论密码学」提前写披露预案

21 位密码学家、一份未发布的声明，以及 Aaronson 反复确认的「即将公布」——这是一场罕见的、把治理流程放在结果前面的演习。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[The Decoder](https://the-decoder.com/a-21-member-cryptography-panel-is-preparing-a-statement-as-signs-mount-that-ai-labs-cracked-a-theoretical-barrier/) · [CIRG](https://cirg.org/)

### ⭐ 审稿意见会出卖作者：Claude 55.4% 认出 ICML 匿名审稿人

15136 份真实匿名审稿意见，五种模型横向对比，最好的一个猜中过半。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[量子位](https://www.qbitai.com/2026/11/513627.html)

### 360 × 北大：安全训练的「刷分」现状，TriPlay-RL 让攻防评一起进化

ACL'26 收录。消融实验显示：同一个红队模型对 Nemotron-Nano-8B 的攻击成功率 **98.2%**，换成 Llama-3.1-8B-Instruct 只剩 **0.2%**——单目标成功率会把重复套路当成能力进步。TriPlay-RL 把攻击者、防御者、评估者纳入同一个**强化学习闭环**，14B 防御模型在 JailBreakBench 上被攻破比例从 **25.6% 降到 4.6%**。论文还指出评估口径的漏洞：若评估者只判「安全/不安全」，简单拒答与建设性引导同分，红队也会围着高分表达反复刷。

来源：[量子位](https://www.qbitai.com/2026/11/513642.html)

### Entangle：一段人类视频，教会机器人做没见过的任务

HF 日榜 **34 赞**。把单段人类演示视频当作上下文，模型直接输出未来视觉状态与可执行动作，**不做参数更新**；论文处理了两个具体难题——任务级的人机视频与机器人动作在时间上对不齐，以及标准动作损失会让策略依赖初始场景或任务身份走捷径。v2 于 11 月 25 日更新。

来源：[arXiv:2611.28732](https://arxiv.org/abs/2611.28732)

### AIChipBench：让 LLM agent 用可综合 RTL 写 AI 加速器

agent 要用 **RTL** 实现量化版 Qwen3.5、Gemma 3/4、Llama 3.2 的解码器，对照可执行的整数参考实现，评测看留出 token 序列、复位、内存停顿下的正确性。题目设计戳中硬件的特点：一次错误的状态更新可能让当前 token 正确、几个 token 后才出错——输出测试过了，设计仍可能是错的。

来源：[arXiv:2611.33093](https://arxiv.org/abs/2611.33093)

### 单库奖励可被 hack：反事实数据库让 text-to-SQL 的 RL 少发冤枉钱

只在一个数据库上比对结果，错误查询可能因数据缺少暴露 bug 的行而「碰巧正确」。反事实奖励在一批隐藏的、代码生成的数据库副本上重跑最终查询：严格形式把「被判全对的错误查询」占比从 **29.5% 降到 16.8%**，奖励 hack 从 **54.1% 降到 1.9%**，**2847 条正确查询 0 误杀**。

来源：[arXiv:2611.34363](https://arxiv.org/abs/2611.34363)

### Autoresearch agent 的脚手架拆解：上下文管理 vs 技能管理

在 MLE-Bench 与 KernelBench 上，用 gpt-oss-120b、gpt-6-luna、gpt-6-sol 隔离两套机制的影响：上下文管理决定 agent 从过去尝试里保留什么，技能管理决定它如何存储与复用经验。对自进化 agent 的工程实践，这是一份少见的控制变量报告。

来源：[arXiv:2611.28244](https://arxiv.org/abs/2611.28244)

### 论文速览

- **DetourBench**：不评「到没到终点」，而评「路径有多绕」——把环境约束到最小动作数可计算，给出轨迹级的精确下界。[arXiv:2611.20844](https://arxiv.org/abs/2611.20844)
- **Generation as Reverse Encoding**：RevFlow 复用冻结编码器的中间表示作为生成目标，先粗后细，减少对大解码器的依赖。[arXiv:2611.34782](https://arxiv.org/abs/2611.34782)
- **When an AI agent makes a mistake in a database**：22 类典型误操作、四种关系型引擎、五种权限配置下的破坏力对照实验，回答「错误到底由谁决定伤害大小」。[arXiv:2611.30483](https://arxiv.org/abs/2611.30483)

---

## 行业观点与解读

### ⭐ Aschenbrenner 内部信：Anthropic 之外皆为输家

泄露信件内容未经核实，但它是目前「RSI 已开启」叙事最激进的价格表达。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Techmeme／Business Insider](https://www.techmeme.com/261129/p10#a261129p10) · [量子位](https://www.qbitai.com/2026/11/513695.html)

### 杨立昆：一个四岁孩子看到的「数据」，比最大的语言模型还多

IT之家转述访谈：**20 万亿 token 约合 100TB**，已接近互联网全部公开文本；四岁孩子清醒时间 1.6 万小时，视觉输入约每秒 2MB，总量也是约 100TB。他的结论是只用文本训练**永远达不到人类水平智能**，必须让系统理解真实世界。这个算术不新，但它把「规模定律还有什么没算进去」讲得非常直观。

来源：[IT之家](https://www.ithome.com/1/034/261.htm)

### o1 之父 Noam Brown 劝学生辍学：「等毕业再来搞 AI 就晚了」

在 OpenAI、红杉与 Citadel 合办的「No Limit」扑克机器人编程赛上（60 分钟从零写机器人，冠军奖金 10 万美元），Brown 建议优秀学生**辍学加入 AI 实验室**。主持人当场反问他本人在 CMU 读了八年。他同场还提出「半人马时代」——人类与 AI 优势互补、当下 AI 能力严重偏科。这类表态不必当真执行，但值得当作信号：一线研究者对「学校还来不来得及」的判断正在变悲观。

来源：[量子位](https://www.qbitai.com/2026/11/513767.html)

### 哲学家 Thomas Nagel：说 AI 有意识「就是荒谬」

89 岁的 Nagel（《成为一只蝙蝠是什么感觉？》作者）刚获 **100 万美元** Berggruen 哲学奖，在 Wired 访谈中说给 AI 系统赋予意识「**just ridiculous**」，并称 Anthropic 关心 Claude 福祉「**完全愚蠢**」——数据中心与生物神经系统没有任何共享。观点本身不新，但出自这位作者意义特殊：他正是「主观体验不可还原为物理描述」最著名的论证者之一，如今用同一套标准否定了 AI 意识。

来源：[The Decoder](https://the-decoder.com/philosopher-thomas-nagel-calls-the-idea-of-ai-consciousness-just-ridiculous/)

### KOL 博客：只有 Simon Willison 有新内容

今日各直源里，苏剑林、Karpathy、Raschka、Mollick、Jack Clark 的 feed 均无 48 小时内新条目。Simon Willison 的新内容是一期播客（见下方视频区），另有 11 月 28 日「代码驱动的插图比图像模型更好用」一篇，昨日简报已覆盖。

来源：[Simon Willison](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

---

## 值得关注的视频

### ⭐ Lenny's Podcast：Coding is solved—now what do we do?（Simon Willison）

推荐观看。Simon 第二次上 Lenny 播客，谈过去十二个月编程 agent 普及后软件工程发生了什么变化。他的核心回答很干脆：消失的只有「**坐下来敲代码**」这一项能力，判断该做什么、权衡取舍、保证性能与安全仍是工程师的责任；也正因为他有这些工程底子，才能把 agent 用得这么快。

来源：[Lenny's Newsletter](https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do) · [Simon Willison](https://simonwillison.net/2026/Nov/29/lennys-podcast/)

### Hard Fork：AI 正在如何改造数学

11 月 27 日一期，围绕 AI 与数学的关系展开，与陶哲轩近日「Big Math」的公开表态互相呼应。想理解数学界内部对 AI 的真实态度，这一期比二手转述清楚。

来源：[NYT Hard Fork](https://www.nytimes.com/column/hard-fork)

### B站·大肥鱼「AI日报·肥鱼速览」11 月 30 日：14 条要闻

今日扫描到的最完整中文速览，14 条里包括 Gemini 4 靠自我改进、CIRG 成立、腾讯 Chatterfly、中国电信 285B、黑五 agent 购物、MiniMax 200 万行 Rust 等。频道自述数字已联网核对，但个别条目未独立核实。

来源：[B站](https://www.bilibili.com/video/BV1AZ1Sz2EXP)

### B站·白光star 第 60 期：GPT-6.2 计费错误修复与月之暗面人事

本期要点：OpenAI 修复 GPT-6.2 计费错误但部分模型额度消耗反而加快；中国电信 2850 亿参数模型跑在 8192 张昇腾上；月之暗面开发者关系负责人唐飞虎宣布离职（后两条为转述，未核实）。

来源：[B站](https://www.bilibili.com/video/BV1tW12zGEpa)

### B站·两个人在吃饭 第 57 期：DeepMind 承认自我改进

围绕 FT 采访展开，另提到 MIT 跨模型家族 KV-cache 直传（准确率 +40%、快 4 倍）、哈佛 AI 论文评审胜人类专家等研究条目，并给出 arXiv 链接，可作为延伸阅读入口。

来源：[B站](https://www.bilibili.com/video/BV1ot1mztE1B)

### B站·我叫王一一亿「每日技术简报」11 月 30 日：四栏 40 条

四栏结构适合快速过一遍全球要闻：黄仁勋国会作证、英伟达查云商客户、RuneScape 被入侵、AI 算力租金降价等。信息密度高，但多为转述。

来源：[B站](https://www.bilibili.com/video/BV1Bu1DzMEcf)

### B站·中美AI大战：Anthropic 的 RSI 数据

转述 Anthropic 内部效率数据：人均代码合并量 45 倍、研究员 1 小时对应智能体 19 小时。数字尚无官方出处，仅作线索。

来源：[B站](https://www.bilibili.com/video/BV1c71mzKEDk)

---

## 灵感种子

> 以下是今日简报中值得进一步思考的灵感种子。

**披露预案比突破先到，这可能是一种新的治理范式。** CIRG 最值得借鉴的不是密码学本身，而是「先把怎么说准备好」这个动作。任何做 AI 产品的团队都可以照做：在模型能力跨越某个敏感阈值之前，先写好「如果被滥用/出事故，我们怎样通知用户、怎样复盘」的一页纸。危机沟通的成本，永远在危机发生前最低。

**15% 的人生建议，是产品机会还是风险敞口。** 七分之一的 ChatGPT 对话在求生活建议，这对做陪伴、心理、社区产品的团队是一个巨大的隐性需求信号，同时对风控团队是一个明确的敞口。值得深挖的问题是：这些对话的留存、满意度和伤害率分别是多少？公开数据里几乎找不到——谁先建立这套测量，谁就先拿到这个品类的入场券。

**RSI 需要一把公开的尺子。** DeepMind 用 RSI 解释模型跃升，Aschenbrenner 用 RSI 支撑万亿估值，但没有人给出可复核的测量方式。一个值得尝试的方向：从公开的模型卡、发布说明和 benchmark 变化中，反推「模型帮助改进模型」的痕迹（例如同代模型的迭代间隔、后训练数据的合成比例）。如果这个比率能被估算，RSI 叙事就从信仰变成可检验的假设。

**匿名正在从制度问题变成技术问题。** 55.4% 的作者识别率说明「不署名」不再等于匿名；但反过来，「流程匿名」的基础设施正在变成刚需——双盲评审系统、举报通道、尽调匿名访谈都需要新的元数据隔离和风格混淆工具。这类工具看起来小众，却是每一个涉及敏感信息协作的场景都绕不开的合规入口。
