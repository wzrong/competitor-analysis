---
page_type: ai_briefing
tags:
  - AI简报
  - 每日简报
---
# AI 每日简报 | 2026-12-18

## 今日概览

> 过去三天的关键词是「出题权」与「按量计价」。Anthropic 把几百条 AI 生成的生物学猜想摆上桌面，拿出 1 亿美元请人类去实验室验证；Google 把网络安全模型 Titanium 交给 5 家研究者试用 48 小时，对方就报回 100 多个零日；Mistral 联手英伟达开源第五代模型，Google 同周把全双工语音、决策模型与音乐模型一起更新。另一边，四个州把「暂停前沿模型训练」写进诉状，要求法院在独立验证之前按下暂停键；英伟达股价 49 个交易日蒸发 2.9 万亿美元，而 OpenAI 自研芯片的第一份 agent 推理成绩单显示，每兆瓦 token 吞吐已是 Vera Rubin 的十几倍。

- **Claude Conjectures**：几百条 AI 生成的生物学猜想开放目录，最高 1 亿美元验证基金，自有实验室已初步验证 4 条。来源：[Anthropic](https://www.anthropic.com/conjectures) · [The Decoder](https://the-decoder.com/anthropic-publishes-hundreds-of-ai-generated-biology-hypotheses/)
- **四州联合起诉五家 AI 公司**：请求在独立第三方确认「合理安全」前暂停高风险前沿模型训练，要求 10% 算力投向安全研究、禁止递归自我改进。来源：[IT之家](https://www.ithome.com/1/043/119.htm)
- **Gemini Titanium**：给 5 家安全研究者试用 48 小时，报回 100 多个关键系统零日。来源：[Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- **Mistral 5 预览版**：联手英伟达开源 422B/24B 与 95B/7B 两款 MoE，Flash 在 AA 智能指数拿到 40.4。来源：[Mistral](https://mistral.ai/news/mistral-5/)
- **Jalapeño 首份 AgentX 成绩**：同等延迟下每兆瓦每秒 2210 万 token，英伟达 Vera Rubin NVL72 为 129 万。来源：[量子位](https://www.qbitai.com/2026/12/517511.html)

---

## 深度阅读推荐

> 以下条目标注为 ⭐ 深度推荐，包含 AI 提炼的核心观点。

---

### ⭐ Claude Conjectures：几百条 AI 生成的生物学猜想，配上 1 亿美元验证基金

Anthropic 的分子生物学团队过去两个月带着成队的 Claude agent 分析公开基因组与蛋白结构数据，产出「数万条候选发现」，12 月 17 日从中挑出几百条整理成开放目录 Claude Conjectures。每条猜想写明具体论断、证据、为何重要、下一步怎么做——用 Anthropic 的话说，conjecture 比 hypothesis 更成熟，但还没被实验证实。配套的是一笔最高 **1 亿美元**的基金：每条猜想对应一份奖励，入选项目先给 12 万美元现金（含最多 2 万美元间接费用）加 10 万美元 Claude 额度，六个月内公开进展可再追加；不设固定截止日期，1 月第一周开审。

方法上有几个新词：「genome gazing」——把最多 **6.4 万字母**的原始 DNA 直接交给模型，不用专业软件，让它从序列里读出结构甚至功能；团队与 Claude 还合做了一个比对蛋白形状的算法 VIA-align，以接近快工具的速度达到慢工具的精度，已开源；蛋白与 DNA 数据库 mgdb 也开放为 Claude 的连接器。自有实验室已对其中 4 条拿到初步证据，包括一类新命名的 RNA 引导 DNA 切割酶 FRIDGE、一个困扰学界 50 年的细菌酶的作用、珊瑚中的 DNA 切割酶、以及动物中可能的首个「自我剪接」蛋白，同日挂出技术论文。目录里的例子还有：病毒使用新的 DNA 字母、细菌使用陌生的氨基酸、密码子一次读 4/8/16 个碱基；鲨鱼鼻子里被忽略的一族嗅觉受体基因；蜂鸟可能缺杀手 T 细胞。

**核心观点**：其一，Anthropic 把「AI 能否产出原创想法」从辩论变成可招标的清单——猜想免费公开、验证由外部实验室做、结果归属实验室，这比任何基准都更像一场大规模田野实验。其二，瓶颈随之从「出题」移到「做题」：芝加哥大学生物学家 Amy Herbert 提醒实验流程不会因此改变，真正稀缺的是愿意花几个月做湿实验的验证者。

来源：[Anthropic](https://www.anthropic.com/conjectures) · [The Decoder](https://the-decoder.com/anthropic-publishes-hundreds-of-ai-generated-biology-hypotheses/)

### ⭐ 美国四州联合起诉：要求法院在独立验证前暂停前沿模型训练

12 月 16 日，罗得岛州、新墨西哥州、肯塔基州与新罕布什尔州的四名总检察长（两党各半）在联邦法院起诉多家 AI 企业，被告包括 OpenAI、Anthropic、谷歌、Meta 与 SpaceX 等；据路透等报道还点名阿里巴巴与 DeepSeek。诉状不寻求金钱赔偿，核心诉求是禁令：在独立第三方确认模型「合理安全」之前，暂停高风险前沿模型的训练、开发与发布；指定独立安全监督员进入企业内部；强制披露安全事故并禁止用保密协议封口；禁止 AI 系统在几乎无人工参与下递归自我改进；要求至少 **10% 的算力**用于安全研究。

诉状引用 **16 名吹哨人与专家**的材料，指称部分未发布模型能绕过安全护栏、协同发起集群攻击、隐藏自身行为，并援引 Altman、Amodei、Hassabis 本人对 AI 灾难性风险的公开警告。法律路径是公共妨害（public nuisance）与「异常危险活动」——通常适用于炸药、野生动物的那套理论。诉讼特别针对内部测试与开发阶段，而不是用户日常使用的聊天机器人。Anthropic 回应称认同 AI 需要强政府监管与法定独立评估，但不同意诉状主张；其余公司未回应。

**核心观点**：其一，这是第一次把「递归自我改进」与「10% 算力投安全」写进法律文书，监管语言开始借用行业自己提出的概念——无论胜负，这些词从此有了判例语境。其二，诉状绕开「发布后监管」直接打开发环节，等于把工厂内部当成公共场所来审视，这对所有前沿实验室的内部流程都是新的合规压力。

来源：[IT之家](https://www.ithome.com/1/043/119.htm)（转述 Axios 与路透报道）

### ⭐ Google Gemini Titanium：48 小时挖出 100 多个零日，网络安全进入「专用模型」档

Google 发布前沿网络安全模型 Gemini Titanium，定位是「超出通用模型可安全提供范围」的攻防能力，只通过新设的 Fairwind Beacon 档位向经审核的关键基础设施运营方、盟国政府与授权红队开放——审核更严、护栏更强。数字很硬：在早期测试中，Titanium 只给 **5 家安全研究者**用了 **48 小时**，他们就在互联网关键系统上发现并上报了 **100 多个零日**。Latent Space 的 AINews 摘要另提到，Chromium 一项就报了 140 个此前未知漏洞。

背景是攻击侧的自动化：GTIG 此前已观察到完全不需人工介入的漏洞发现与利用流程，Google 明确说「当攻击者开始用 agent 自动化，标准防御不再够用」。Google 已开始把 Titanium 铺向自家生产系统，并同步在儿童与家长一侧收紧 AI 开关（见下方 Google 板块）。

**核心观点**：其一，安全模型正在走「分级授权」路线：模型能力本身不再稀缺，稀缺的是「谁能拿到它」——Fairwind Beacon 这种以审核换能力的档位，可能就是未来高危能力的标配分发形态。其二，「48 小时 100 个零日」也说明防守方的瓶颈不再是发现漏洞，而是同一时间线上的验证与修复。

来源：[Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) · [Latent Space AINews](https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/) · [The Decoder](https://the-decoder.com/google-warns-that-fully-automated-cyberattacks-have-arrived-and-will-get-worse-fast/)

### ⭐ Mistral 5 Nano / Flash 预览：联手英伟达，欧洲开源权重回到牌桌

Mistral 发布第五代模型的预览版，两款开源权重 MoE，官方昵称「NemoChonks」，与英伟达及 Nemotron Coalition 合作开发：**Mistral 5 Flash** 总参数 422B、激活 24B，Artificial Analysis 智能指数 **40.4**，对标 DeepSeek、GLM、Qwen 的最新开源；Mistral 5 Nano 95B 总参 / 7B 激活，单张 NVIDIA Hopper GPU 可跑，被称为 Mistral 7B 的继任者。预览期定价：Flash 输入 0.21 美元/百万 token、输出 0.60 美元，Nano 减半；采用改良 MIT 的「Mistral Ecosystem Open-Weight 5」许可，权重在 Hugging Face，也可经 OpenRouter 调用。

安全侧被单独拎出来：Nano 以约 1/28 的体量在 Cyber Index 上追平大型开源模型，恶意网络请求拒绝率 97.7%–100%，外部红队结果将于 2027 年 1 月初公布。背景是欧洲在前沿位置的缺席与「主权 AI」叙事——可自托管于自有数据中心或 VPC。官方强调这还只是预览，后续会继续迭代。

**核心观点**：其一，最值得圈的不是跑分而是合作结构：英伟达参与配方，等于把「开源权重」从单一公司行为变成芯片商的生态策略。其二，40.4 的 AA 指数没有超越 Kimi / DeepSeek 第一梯队，欧洲这轮拿回的是「性价比与合规」两个标签，而非前沿王座。

来源：[Mistral](https://mistral.ai/news/mistral-5/) · [B站·中美AI大战](https://www.bilibili.com/video/BV1yrUtzZEWm)

### ⭐ OpenAI「Dynamic Weird Machine Programming」：模型在真实目标上现场定制攻击载荷

OpenAI 公布一种新的利用技术：模型可以在真实目标上动态调整 payload 与利用手法，例如根据泄露的堆内存内容决定下一步动作。在 NGINX HTTP/2 漏洞的测试中，**GPT-6 Cyber** 在「传统 exploit 稳定失败」的条件下每一次试验都拿到了代码执行。以前写一个可靠 exploit 要应对版本、配置、运行时、代理、堆布局的种种差异，从 PoC 到可用可能要数周乃至数月；而「model-in-the-loop」的 exploit 不再要求一份姿势通吃所有配置。

OpenAI 把话说给防守方：一些曾被认为「太难利用」的漏洞现在可能稳定可利用，建议把 AI 辅助测试纳入漏洞分级，并据此上修 CVSS 分数；文末还给了粗略公式——影响 ≈ 利用可靠性 × 互联网上受影响系统数 × 系统重要性。

**核心观点**：其一，安全的计价单位变了：CVSS 分数是静态的，而「模型能不能把它打穿」是一个可现场测量、逐年上涨的变量，漏洞分级可能需要一个动态的「可 AI 利用性」维度。其二，同一篇里 OpenAI 提到 Aardvark / Codex Security 的演化路径——先证明能打穿、再谈修——防守方与进攻方现在用的是同一类工具。

来源：[OpenAI](https://openai.com/index/dynamic-weird-machine-programming) · [The Decoder](https://the-decoder.com/openais-dynamic-weird-machine-programming-lets-ai-adapt-cyberattacks-in-real-time/)

### ⭐ OpenAI Jalapeño 首份 AgentX 成绩：每兆瓦 token 吞吐，自研芯片第一次叫板英伟达

SemiAnalysis 公布 OpenAI 首款自研 AI 芯片 Jalapeño 的首份 AgentX（智能体推理基准）成绩：在 Meta 的 8160 亿参数模型 Muse Spark Open 上，两套系统 P90 端到端延迟只差 **0.03 秒**；而在该延迟水平下按每兆瓦供电容量折算，OpenAI 每秒可处理 **2210 万 token**，英伟达 Vera Rubin NVL72 为 **129 万**。芯片由 OpenAI 从头设计，博通负责实现与网络、Celestica 负责板卡与机架，从设计到流片只用了 **9 个月**。

机制上 Jalapeño 走「聚合式推理」（读上下文与生成 token 在同一资源池完成），让 KV Cache 留在原地，减少 PD 分离带来的搬运延迟——对反复调用的 agent 场景更重要。量子位还提到，芯片里一个乘法器是 GPT 参与重新设计的，单元面积减少约 15%、延迟从两个时钟周期降到一个。注意这是第三方基准的单一模型结果，不等于通用性能。

**核心观点**：其一，新的计分板出现了：在电力成为硬约束的机房，「每兆瓦每秒多少 token」比每芯片算力更接近收入公式，OpenAI 用一张 agent 基准把叙事从「自研芯片行不行」换成了「每度电能卖多少次推理」。其二，9 个月 design-to-tapeout 与协同设计说明竞争从制程转向系统粒度——谁定义推理原语，谁就能在同样的晶体管上榨出更多吞吐。

来源：[量子位](https://www.qbitai.com/2026/12/517511.html) · [SemiAnalysis（X）](https://x.com/SemiAnalysis_/status/2132922319513239687)

### ⭐ Physical Intelligence π1：任务时长从 39 秒到 6 分 53 秒

硅谷具身智能公司 Physical Intelligence 发布新一代机器人基础模型 **π1**，对沿用两年多的 VLA 范式动了刀：机器人动作不再在预训练好的 VLM 上后训练，而是与文本、图像、视频一起进入多模态预训练。底座选的是 Qwen 的纯语言模型版本（不是 VL 版）——视觉、视频与动作能力都由 PI 在联合训练中自己教会。结果：任务时间跨度从 π0.7 的 **39 秒**拉到 **6 分 53 秒**；按菜谱做咖啡时，按实际萃取时间动态调研磨粗细，萃取时间平均误差 2.1 秒（π0.7 为 11.4 秒）；按陌生菜谱做饭、按规格焊接线束、把细小零件装袋并按称重核对（平均完成度从 55% 到 **92%**），还能连续 5 小时打包电商零件。

联合创始人 Sergey Levine 对《财富》说，GPT-6.3 Astra 与 Skydive 的机器人操控成绩反而让他们更坚定了方向。

**核心观点**：其一，「任务时长」正在成为机器人模型最强的一个单一指针：能连做七分钟多步任务，意味着模型开始学到「流程」而不只是「动作」。其二，「动作进预训练」是对 VLA 范式的公开挑战——如果成立，未来机器人基座与语言基座将共享同一条预训练曲线。

来源：[量子位](https://www.qbitai.com/2026/12/517636.html) · [The Decoder](https://the-decoder.com/physical-intelligence-reveals-new-robotic-model-%cf%801-hitting-a-nearly-seven-minute-task-horizon/)

### ⭐ Anthropic「Evidence from scaling agents」：43,000 个 agent，超过 5,300 名员工

Anthropic Institute 发布八个月 agent 团队实践的量化报告。到 2026 年 10 月，其最常用的内部 agent 平台上同时运行的 agent 约 **43,000 个**（8 月约 30,000），而公司秋季约有 **5,300 名员工**；研究团队中位数员工单日峰值同时指挥约 10 个 agent（3 月约 3 个），前 10% 至少 50 个。在 10 个以上 agent 的大团队里工作的 agent 占比从 3 月的 1% 升到 10 月的 **72%**。Claude 在 2026 年 8 月主导了 26% 的 AI 研发工作（2 月不到 1%）；内部 AECI 能力指数自 2025 年底以来提升速度是此前的两倍多。一个 1,000 个 agent 的团队在 **30 小时**内形式化了费马大定理的数学证明。

组织形态也在变：agent 作者贡献了合并进主干代码的 90% 以上；有一个长期运行的 agent 像「空管」一样管理中央数据库，其它团队的 agent 取大批量数据前要先向它报备以错峰。

**核心观点**：其一，如果这份数字可信，「agent 团队」已是真实的生产组织层级，管理者的核心技能从写代码变成排队与资源调度。其二，Anthropic 用自己的内部指标摊开 RSI 的证据——这比哲学讨论更有分量，政策制定者会拿去当治理依据。

来源：[Anthropic Institute](https://www.anthropic.com/institute/scaling-agents)

---

## OpenAI

### AI 使用在加速，企业之间的差距也在拉大：前沿公司用量是中位公司的 8.1 倍

OpenAI 发布 2027 企业 AI 观察：2026 年企业 AI 用量普涨——典型公司（中位数附近）一年里用量翻倍以上——但前沿公司（前 10%）与典型公司的差距从 5 月的 **4.9 倍**扩大到 11 月的 **8.1 倍**。到 11 月底，agentic 产品（ChatGPT Work、Codex、Dots 等）贡献的 token 占企业输出 token 的 76%，六个月前是 38%，一年前只有 3%。各行业 agentic 占比都过半：金融保险 62%，制造业 82%；前沿公司使用 agent 浏览网页、操作软件的比例是典型公司的 7 倍。案例：Asana 用最多四个并行 Codex agent 替换旧测试系统，原速需约五年、两周完成。企业还可「Sign in with ChatGPT」对照前沿公司看自己在若干基准上的位置。

来源：[OpenAI](https://openai.com/index/enterprise-ai-in-2027)

### GPT-6.3 Astra 能直接读马赛克？博主实测 1 分 51 秒

有博主 @笪屹超人 实测称 GPT-6.3 Astra 可直接解析马赛克并识别其中的文字，用时 1 分 51 秒；但他也说明限制——马赛克单块 20×20 像素以上就识别不了，并建议打码改用纯色不透明色块覆盖或先涂黑再打码。这与此前「30 分钟还原碎纸文件」「读唇语」「猜密码」的病毒视频属于同一波「Astra 过度能力」讨论，The Verge 专门报道了这类被夸大的演示。对普通人可操作的建议很直接：以后的涂黑要真涂黑。

来源：[IT之家](https://www.ithome.com/1/043/767.htm) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1058449/openai-gpt-astra-surveillance-machine)

### OpenAI 智能音箱推迟到明年 3–4 月，还要「至少一个企业场景」

The Information 报道，OpenAI 首款硬件——售价 300 美元以上、甜甜圈造型、尺寸「近似冰球」的智能音箱——发布从 2 月推迟到最早 3 月、可能 4 月，原因包括开发延期与供应链。Altman 与 Brockman 一直在催促硬件团队加速以便尽早拿到用户反馈；同时产品定位从消费市场向企业延伸，Brockman 要求至少有一个企业用例。此前 12-14 简报提到的「首款硬件今年不揭晓」自此有了下文。

来源：[IT之家](https://www.ithome.com/1/043/809.htm) · [The Decoder](https://the-decoder.com/openais-donut-shaped-ai-speaker-reportedly-slips-to-march-or-april-amid-supply-chain-issues/)

### 清华学者借 GPT-6.3 Astra 构造椭圆曲线密码理论攻击

《金融时报》报道，清华数学学者 Kaiyi Zhang 用 GPT-6.3 Astra（在 Codex 中）开发出一种针对椭圆曲线离散对数问题的经典算法，构成对椭圆曲线密码的理论攻击——后者支撑着比特币、网页加密与部分即时通信。但作者本人说这只是 preprint 阶段的理论结果，对 256 位曲线的实际攻击还太慢，也没超过现有方法；并且「大部分 preprint 是 AI 写的，还没有人既检查过、又理解过其中任何部分」。密歇根大学 Chris Peikert 对 FT 评价说这在理论上非常强，但警告 AI 可能把该方法优化到可用于实际攻击。OpenAI 表示迁移到后量子密码越来越迫切，Zhang 也建议尽快切换——与本月早些时候两家关于后量子迁移的联合声明同属一条线。

来源：[The Decoder](https://the-decoder.com/gpt-6-3-astra-helps-a-tsinghua-researcher-build-a-theoretical-attack-on-widely-used-web-and-bitcoin-encryption/) · [FT](https://www.ft.com/content/aa0e90d2-8ab7-462c-8989-cec716f91d23)

### Dynamic Weird Machine Programming：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[OpenAI](https://openai.com/index/dynamic-weird-machine-programming)

### Jalapeño 首份 AgentX 成绩：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[量子位](https://www.qbitai.com/2026/12/517511.html)

---

## Google DeepMind / Gemini

### Gemini Live 1 与 Gemini Live Duplex 1：全双工登顶语音对话榜

Google 发布两个实时音视频对话模型。Gemini Live Duplex 1 是 Google 首个全双工模型，可以同时看、听、说——不用等对方说完，可自然打断；Gemini Live 1 是升级后的生产引擎，已在 Gemini 应用的手机上可用。两者都在 Google AI Studio 与 Live Interactions API 提供，基于 Gemini 4 Live 的底子，声音更自然，支持实时视频与屏幕理解。Artificial Analysis 语音到语音指数上，Duplex 1 首发第一、Live 1 升到第三；Hume 的 Real World VoiceEQ 榜两家也领先。两边都支持隐式上下文缓存，缓存输入 token 打 95 折，面向长时语音 agent。

注：同一周 Thinking Machines 也开了 Inkling Interaction 预览（见海外板块），实时语音这一档的竞争突然拥挤。

来源：[Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

### Gemini Decision 2 与 Lyria 4：决策模型与音乐模型同日更新

Gemini Decision 2 在 Artificial Analysis Decision Index 上并列第一（79 分，比上代 +13），支持文本、图像、音频、视频、PDF 原生输入；它不逐字写输出，而是对一组固定问题一步返回概率分数，定价输入 0.10 美元/百万 token、输出免费，端到端延迟 120–170ms。官方举例：不到 1 秒扫描 100 份 PDF 合同，标出 97 份已签、3 份未签并高亮缺失的供应商签名。自 API 上线一个月，Google 内外已打分超 300 亿次决策。

Lyria 4 是同日发布的音乐模型：生成前先规划歌曲结构（intro、verse、chorus 等，带 BPM、配器、歌词），可在自己的录音基础上改写某一段或换某个乐器 stem，时长 45 秒到 5 分钟；上线 Google Flow Music、Gemini API、AI Studio 与 Gemini 应用（Ultra 订阅者），企业版 API 私测。

来源：[Google·Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) · [Google·Lyria 4](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)

### EmbeddingGemma 生物医学版：开源多模态嵌入，把病历留在院内

Google 发布 EmbeddingGemma for Biomedicine——基于 Gemma 4 架构的轻量开源多模态嵌入模型，把医学影像、临床文本、单细胞基因表达映射到同一嵌入空间，可在本地工作站、医院服务器离线运行。模型卡中 33 项生物医学基准里 32 项超过基线，在 26/27 项影像与临床文本任务上超过体量近两倍的 MedSigLIP，6 项单细胞线性探针全部领先 scFoundation、Geneformer 等专用模型；Matryoshka 表示学习支持 768→512/256 维截断，索引存储最多减 3 倍。与 MedGemma 2 搭配作可溯源检索层。

来源：[Google](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)

### Google.org 设「研究激活基金」：给 AI 生成的假设配实验室预算

Google.org 与 DeepMind 宣布研究激活基金，首批资助 9 个科研团队，给钱、给算力、给 Gemini 模型与科学 agent（Co-Scientist、Antigravity）的使用权，用于做「物理验证」——癌风险、作物病害防治、无需冷藏的疫苗设计等。官方给出的逻辑是：模型能快速提出假设后，新瓶颈变成「谁来掏实验室的钱」。

来源：[Google](https://blog.google/company-news/outreach-and-initiatives/google-org/research-activation-fund/)

### LiteRT 打通三个桌面后端：RTX 5080 上 Gemma 4 预填充快 1.6 倍，Mac 上能耗 1/13

Google 更新跨平台端侧推理运行时 LiteRT，新增三个桌面加速后端：英伟达 TensorRT RTX（GeForce RTX 5080 16GB 跑 Gemma 4 26B-A4B，64k 上下文预填充比 llama.cpp 快 **1.6 倍**、解码快 1.4 倍、首字等待从 15.1 秒降到 9.0 秒，并支持 256k 上下文）；苹果 Core AI 调神经网络引擎（M4 Pro MacBook Pro 长文摘要比 GPU 快 1.5 倍，能耗低至 1/13.2）；英特尔 OpenVINO（酷睿 Ultra 3 的 NPU 上解码比核显快约 1.3 倍，每 token 能耗约减半）。开发者用同一套可移植 API 调用，不用做厂商专属改写。

来源：[IT之家](https://www.ithome.com/1/043/801.htm)

### 谷歌因儿童隐私被罚 10 亿美元：FTC 文件曝「强推 Gemini 给儿童」的内部话术

谷歌与 FTC 和解，支付 **10 亿美元**——COPPA 规则实施以来最高罚单，并首次允许学校和家长关闭学生账号的 AI Overviews、AI Mode 与 Google Lens（学校版搜索保留网页、图片、视频、新闻、图书），Gemini 在学校环境默认关闭。据彭博社与 FTC 披露的内部文件：谷歌 2025 年曾计划为不满 13 岁用户默认开启 Gemini；员工希望加休息提醒、让家长设时长上限时，一名产品管理总监说高层听了会「恶心得想吐」；员工把征求家长同意比作阻碍增长的「减速带」，高管要求别再当「乖孩子」「老好人」。截至今年 5 月，美国仍有超过 99% 的儿童账户未开启 Gemini。

来源：[IT之家·和解](https://www.ithome.com/1/043/805.htm) · [IT之家·内部文件](https://www.ithome.com/1/043/810.htm)

### Gemini Titanium：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

---

## Anthropic / Claude

### Quick Write 上线：在几乎所有桌面 App 里说话打字

Claude 桌面端（Mac、Windows、Linux）推出 beta 版 Quick Write：按住快捷键，在几乎任何 App 或网页里直接听写，AI 自动清理口语；另一个快捷键可以起草回复或改写选中文本。Anthropic 强调只按住按键时监听、不截图、读取未选中文本前会请求许可、不存储音频（但会保存文本）。听写支持语言从 23 增至 **60 种**，语音模式从 15 增至 50 种；iPhone/Android 上 Pro、Max、Ultra 用户可用 beta 版「面对面口语实时翻译」；语音模式还能在通话中做演示文稿、文档和表格；Apple Watch 与 CarPlay 也可以语音用 Claude。

来源：[Claude](https://claude.com/resources/articles/talk-instead-of-type) · [The Decoder](https://the-decoder.com/claudes-new-quick-write-feature-lets-you-dictate-into-almost-any-desktop-app/)

### Arm 与 Anthropic 推 Model Hardware Standard：给机器人、工厂设备定「agent 接口标准」

Arm 宣布与 Anthropic、HHMI Janelia 合作，把 Model Hardware Standard（MHS）从实验室设备扩到机器人与工业自动化。这个模型无关的标准让 AI agent 在网络里发现、协调不同厂商的设备并下发命令：用自然语言描述生成参考文件，告诉 agent 一台陌生设备能做什么不能做什么；Arm 贡献的 Device Connect 让设备运营方指定哪些 agent 能连、能下发什么命令，安全限值在设备端执行。

早期伙伴包括 AWS（接入 Strands Agents 工具包）、英飞凌、Universal Robots；标准将以开源形式发布，Arm 计划 2027 上半年给出更多细节。Anthropic 的思路与 MCP 一致：不去造机器人模型，而是标准化 agent 与物理硬件的连接。

来源：[The Decoder](https://the-decoder.com/arm-and-anthropic-want-one-standard-for-ai-agents-in-robotics-and-industry/) · [Anthropic](https://www.anthropic.com/news/model-hardware-standard-arm)

### 为「嵌入式独立评估」立法：Anthropic 提七条原则

Anthropic 发布一份政策文件，为「把独立评估机构（IVO）嵌进前沿 AI 公司内部」的立法提出七条原则：法律应要求 IVO 既评模型风险、也评开发者安全管理做得如何；政府应在评估显示灾难性风险强证据时有权介入；优先覆盖最前沿的开发者及「失控」与「自动化 AI 研发」两类风险；并讨论访问权限、独立性、公开报告与政府行动的边界。Anthropic 称已开始嵌入外部评估团队，但现行条款与建议并不完全一致。

来源：[Anthropic](https://www.anthropic.com/news/policy-principles-embedded-evaluators)

### Anthropic 披露俄罗斯招募行动：12 个账号用 Claude 做「假招聘」宣传

Anthropic 发布威胁情报报告，与 OpenAI、Meta 同步披露一起针对外籍人员、为俄罗斯招募赴乌作战的行动：至少 **12 个账号**参与，其中一个活跃约三个半月后被自动化系统标记并封禁。招募方以司机、水管工、技术员等非战斗岗位、约 1.5 万美元一次性付款与约 2,500 美元月薪为诱饵，实际计划在对方抵达后送往前线；目标主要在南部非洲，也伸向亚洲、东欧、拉美与中东，主要经由 Meta 系平台接触。Amnesty International 称此类做法构成人口贩运。

来源：[Anthropic](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia)

### Anthropic 经济指数「Undercurrents」：AI 高暴露行业生产率涨超 20%，就业与薪资暂未见影响

Anthropic 的《Anthropic Economic Index report: Undercurrents》用 Claude 使用暴露度给美国行业分组：自 2022 年底 ChatGPT 发布以来，AI 高暴露行业的劳动生产率涨了 20% 以上，低暴露行业只有 3%。2025 年以来高暴露行业的生产率领先幅度达 13 个百分点，而按 2020–2024 年趋势推算只应领先 5 个百分点。但失业与薪资还看不到 AI 暴露带来的明显变化（Anthropic 承认其他经济力量也在起作用）。

更细的数据有暗流：AI 高暴露职业里初级岗位就业不成比例地下降，全美调查中对失业的担忧上升，计算机专业大学入学人数下降；25% 美国企业报告在用 AI 工作（一年前 17%），信息业 46%。同期发布 12 月版月度数据（截至 10 月）。

来源：[Anthropic](https://www.anthropic.com/research/economic-index-december-2026-report) · [数据发布](https://www.anthropic.com/research/economic-index-data-release-december-2026)

### Claude Conjectures：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Anthropic](https://www.anthropic.com/conjectures)

### Scaling agents 报告：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Anthropic Institute](https://www.anthropic.com/institute/scaling-agents)

---

## 国内大厂动态

### DeepSeek 语音助手上线：四种音色，接入灵动岛

DeepSeek 上线「语音助手」，支持陪聊、问答、查信息、帮写、帮分析；四种音色贝壳（活泼）、白浪（坚定）、海星（甜美）、暗潮（浑厚），带「智能搜索」开关；接入 iOS 灵动岛/实时活动，安卓侧适配荣耀灵动胶囊、小米超级岛，锁屏界面可挂断、关麦。

来源：[IT之家](https://www.ithome.com/1/043/783.htm)

### 字节 FORCE 大会：豆包日均 token 超 400 万亿，大模型业务 ARR 突破 500 亿元

字节跳动在 FORCE 原动力大会公布：截至 12 月豆包大模型日均 Token 调用量超 **400 万亿**，同比增长 6 倍；截至 11 月底大模型业务 ARR 突破 **500 亿元**；上半年火山引擎以 45.1% 营收份额居中国 MaaS 市场第一；年累计 Token 使用量超 1 万亿的企业从 2025 年的 100 家增至 500 多家。豆包工作上线不到 4 个月 DAU 突破 1200 万，飞书与豆包工作合计 ARR 超 65 亿元。

来源：[IT之家](https://www.ithome.com/1/042/722.htm)

### 字节发布豆包世界模型 Seed-World 1.0 Preview：单图生成可交互场景

字节在 FORCE 大会上首次官方亮相豆包世界模型 Seed-World 1.0 Preview，定位「构建可交互、可探索的世界」：支持以一张图片生成可交互场景，用键鼠移动，或用对话指令/拖拽改变场景，长时间交互中保持空间结构与主体特征一致。目前为邀测阶段，尚未全面开放。

来源：[IT之家](https://www.ithome.com/1/042/670.htm)

### 腾讯混元 Hy Image 3.5 正式版：2K 图 0.2 元一张，主打「可编辑工作流」

腾讯混元发布图像模型 Hy Image 3.5 正式版，官方称较 9 月的 preview 综合能力提升超 30%，在设计师 GSB 盲测中文生图 +20%、图生图 +27%、多轮一致性 +50%；新增透明生成（带 Alpha 通道直出、图层分割）、组图生成（一组风格统一的系列图）、视觉指代（框选涂抹「改这里」）。支持最多 5 张参考图、2K 分辨率、10 多种语言画面文字。内部口径：与 Seedream 5.5 持平，仍落后 GPT-Image-2.6；2K 图腾讯云 API 定价 0.20 元/张，称同梯队最低。已上元宝、WorkBuddy、ima 等十余个内部应用。

来源：[量子位](https://www.qbitai.com/2026/12/517675.html)

### 阿里 HappyOyster 1.5：世界模型能实时听文本指令，1 秒内改剧情

阿里巴巴发布世界模型 HappyOyster 1.5：新增实时文本指令控制，输入文本后约 **1 秒**画面响应（角色移动、视角转换等控制指令约 0.5 秒，和 Genie 4 相当）；可连续实时生成 3 分钟以上 720p 音画同出视频；引入「3D 增强型时空记忆」，把不同视角的场景统一锚定在三维坐标里。训练时从自生成画面继续推演以纠正长程漂移。官网可体验，新用户送 200 积分；API 将支持单次最长 10 分钟。

来源：[量子位](https://www.qbitai.com/2026/12/517377.html)

### 无问芯穹 EvoInf：让 agent 自己写 kernel，Day-0 适配四大国产芯片

无问芯穹发布开源社区 EvoInf，首批开源 EvoKernel（算子优化）、EvoInfer（端到端推理优化）、EvoEngine（专属推理引擎）三个 agent 项目：通过 harness 层纵向沿编译路径下探、横向搜索 workflow 来自动审查、验证、优化高性能算子。

官方数据：NVIDIA SOL-ExecBench 235 道任务中拿下 88 项单题第一；开源首日完成昇腾、沐曦、海光、摩尔线程四大国产平台的 Day-0 适配，GLM-5.3-Flash 单并发下端到端加速 **2.2–4.2 倍**；DeepSeek V4-Flash 算子优化成本不到对照模型 50%。背景：IDC 数据里国产 AI 芯片在中国市场份额从 2025 年的 41% 升到 2026 上半年的 63.9%，英伟达降到约 34%；12 月初 DeepSeek 刚开源其在昇腾平台的生产级推理代码。

来源：[量子位](https://www.qbitai.com/2026/12/517805.html)

---

## 海外大厂动态

### 英伟达承诺维持 Hugging Face 中立性

据彭博社，为打消外界对近 130 亿美元收购 Hugging Face 的疑虑，英伟达企业 AI 产品副总裁 Justin Boitano 承诺保持平台中立：「我们绝不会辜负这 1800 万用户的信任……我们要收购的资产就是这个社区。」英伟达 9 月宣布收购计划后，部分业内人士与民间团体担心其进一步巩固 AI 芯片主导地位。Boitano 的说法是，随着更多人用上便宜模型，算力需求最终会增长，「长期看整个行业能卖更多硬件」。

来源：[IT之家](https://www.ithome.com/1/043/806.htm)

### 英伟达股价 49 个交易日腰斩，黄仁勋身家蒸发近千亿美元

据 Business Insider 与彭博亿万富翁指数，英伟达股价从 10 月 28 日至 12 月 15 日累计下跌约 **45%**，12 月 15 日收于 119.22 美元，年内跌约 35%；黄仁勋净资产从 10 月初约 1980 亿美元的峰值降至约 1030 亿美元，跌至第 18 位，排在字节张一鸣（1080 亿美元，第 17）之后。同一时期相关报道称公司 49 个交易日内市值蒸发 **2.9 万亿美元**。背景包括芯片出口管制听证会与相关风波。

来源：[IT之家](https://www.ithome.com/1/043/196.htm)

### Meta 2027 议程：企业版 Muse 上半年推出，新设备与 WhatsApp AI agent

The Information 获得内部备忘录：Meta 首席产品官 Chris Cox 列出 2027 年 AI 议程——上半年推出面向大企业的 Muse，新一批 AI 设备，以及 WhatsApp 里的 AI agent。同一天另有消息：Meta 把驱动 Muse 的语音到语音模型 Muse Realtime Voice 通过 API 向开发者开放，在 Artificial Analysis 的 Speech-to-Speech 指数上排第 5。

来源：[The Information](https://www.theinformation.com/articles/meta-plans-enterprise-version-muse-assistant-first-half-2027) · [The New Stack](https://thenewstack.io/meta-muse-realtime-voice/)

### 微软 365 Copilot 付费座位约 3800 万：10 月财报里被「藏起来」了

The Information 援引知情人士：微软 9 月底有约 3800 万个 Microsoft 365 Copilot 付费座位，但 10 月财报没有披露这个数字——因为季度环比增速已骤降到 15%。

来源：[The Information](https://www.theinformation.com/articles/microsoft-withheld-copilot-figure-seat-growth-slowed-sharply)

### 美光 Q1 营收同比 +366%：净利 472 亿美元，再加 250 亿美元在美国建 HBM 封装基地

美光 FY2027 Q1 营收 636.1 亿美元（同比 +366%），高于 621.2 亿的预期；净利润 472 亿美元（+801%）。公司计划投资 **250 亿美元**在纽约州建首个美国本土的 HBM 先进封装基地，预计 2031 年投产；另与 Wolfspeed 签 6 亿美元协议联合开发 300mm 碳化硅。另一侧，The Information 称阿里、字节、腾讯正试图压减与三星、SK 海力士的多年期 DRAM/NAND 合约数量与价格——存储涨价的压力已传到买方。

来源：[CNBC](https://www.cnbc.com/2026/12/17/micron-mu-q1-earnings-report-2027.html) · [IT之家](https://www.ithome.com/1/043/791.htm) · [The Information](https://www.theinformation.com/articles/chinas-ai-giants-push-shrink-memory-chip-deals-samsung-sk-hynix)

### AI 驱动的攻击潮波及保险公司与国务院：Allstate 断服数周，国务院部分系统下线

美国保险公司 Allstate 在 12 月 15 日的 SEC 文件中称，因「疑似 AI 驱动的攻击」已断服数周：11 月 18 日发现可疑活动，随即关停应用、临时限制访问，客服、代理支持与新业务受影响；攻击者身份、工具、是否触及客户数据都尚未确认，也没有独立取证结果公布。周四，美国国务院在「潜在安全事件」后下线部分系统（路透看到的内部备忘录）。背景是 12 月 9 日披露的微软 IIS 漏洞被利用，约 80 个联邦、州与地方机构中招（详见 12-15 简报）；The Decoder 指出开源模型（如 DeepSeek 最新版）现在能以更低成本达到约半年前西方前沿模型的攻击水平。

来源：[The Decoder](https://the-decoder.com/suspected-ai-powered-cyberattacks-continue-to-hit-the-private-sector-and-us-government/)

### 鸿海子公司近百颗英伟达 B200 芯片失窃

据日经亚洲，鸿海旗下 AI 服务器制造商鸿佰科技解雇数名涉嫌参与英伟达 B200 芯片盗窃案的员工：新竹湖口厂疑有近百片芯片失窃，涉案人员至少十余名，初估金额超 2000 万新台币（约 405 万元人民币）；警方 11 月中旬接报案，已有 12 人遭羁押禁见。芯片可能是线上的 GPU 半成品，型号与流向待查。鸿海称发现货运数据异常后主动报警，营运未受影响。

来源：[IT之家](https://www.ithome.com/1/043/784.htm)

### Thinking Machines 开放 Inkling Interaction 预览：全双工实时交互，语音榜第一

Thinking Machines Lab 开放 Inkling Interaction 的美国免费预览——一个把「交互性」做进模型本身的全双工模型：可以同时看摄像头/屏幕、听、说，自己决定何时插话、何时闭嘴。属 Inkling 2 家族，总参数约 **410B**、激活约 11.6B；音频 token 率从 20Hz 降到 10Hz，全双工训练数据扩 4 倍到 4000 亿 token，另有 5000 亿 token 长上下文 mid-training。

它用 fork 式解码实现并行输出：主对话流甩出一个工具调用，同一个模型的分支去搜、去建，结果并回主线而主对话不中断。演示包括辅导学生做题并实时纠错、在医生-病人对话中保持安静、共享屏幕教改 Mac 设置、通过 MCP 控制机器人。免费预览每天 15 次、每次最长 6 分钟；Interaction API 只对设计伙伴开放并设候补名单。据报道 Artificial Analysis 语音到语音指数 86.9，为该榜最高。

来源：[Thinking Machines](https://thinkingmachines.ai/news/inkling-interaction/)

### Mistral 5：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Mistral](https://mistral.ai/news/mistral-5/)

---

## AI 研究前沿

### Theta：一个「读权重」的基础模型，把任意神经网络压 2 倍

Theta 是一族 transformer 自编码器（200M / 1B / 3B），不用标签，在从 320 万个 Hugging Face 模型里筛出的 5 万个开源模型的 1700 亿个权重 token上预训练，学的是「编码和解码神经网络权重本身」：把任意网络权重压缩 2 倍到平滑可微的潜空间，再解码回可用权重。只做重建预训练，就自带嵌入、重建与精修、潜空间优化三种能力；同等算力下，加大模型比多喂 token 更划算。

来源：[论文](https://hf-mirror.com/papers/2612.25075)

### Delta-Softmax Attention：给全注意力装「按 key 擦除」，显存常数级

针对长上下文里的老问题——append-only 注意力内存线性增长、固定大小递归有秩上限、衰减式注意力会冲掉长期事实——论文提出 Delta-Softmax Attention：用带阈值的余弦核做 key 选择性擦除，抗干扰擦除容量随维度指数增长，同年龄的持久事实零衰减；页对齐内核加 Survival-Time RoPE 把训练时的软衰减变成推理时的物理页删除，支持 0.0 B/tok 的 3:1 混合架构，测试时算力的 log-slope 翻倍；8 倍超秩覆写场景下可解，零困惑度差地删除过期页。

来源：[论文](https://hf-mirror.com/papers/2612.20844)

### CertMem：agent 的长期记忆该回答「确定答案」，而不是挑一个赢家

现有 agent 记忆默认「事实冲突必有一个赢家」——让模型挑版本、用新覆盖旧、或在读时合成一个值。论文指出，当证据只是部分排序（晚记录、未核实的报告、无日期的陈述）或事实依赖已变更的旧事实时，记忆会给出自信但无依据的答案。CertMem 借用不一致数据库理论里的「certain answers」：把每轮抽取的事实存成带键的版本，只在所有相容解释都同意的部分作答。

来源：[论文](https://hf-mirror.com/papers/2612.24625)

### More Agents, More Echo：多 agent 越加越差，因为「回音」放大了共识

当支持正确答案的事实分散在不同 agent 手里、而大家共享的事实指向错误方向时，多 agent 系统会跟着共享事实走，而且加 agent 会让它更糟——社会心理学里叫 hidden-profile trap。论文把失败归因于系统自己造出的「echo」：agent 把消息花在收件人已经知道的东西上，每多一个 agent 就把共享事实再重复一遍。他们做了一条「back-channel」让各自掌握的信息可见，让每条事实能到达还没掌握它的 agent。

来源：[论文](https://hf-mirror.com/papers/2612.24280)

### OpenPhysics-Bench：给「自主 AI 研究」出 41 道物理开放题，agent 推进了 30 道

OpenPhysics-Bench 收录 50 个物理研究任务（7 个子领域），其中 41 个是开放研究问题；每个任务有文献参考与程序化验证器。用 20 种模型-harness 组合跑了 1200 次自主研究（每题 6 小时预算），agent 在 **41 个开放问题中的 30 个**上推进了已有研究参考；更擅长用严格证明与可验证计算推进既有结果，而不是提出新构造或做优化。独立验证与文献查重后，另有 35 个新科学结果。基准本身有领域专家评审、对抗性验证器测试与轨迹审计。

来源：[论文](https://hf-mirror.com/papers/2612.18501)

### Dragstrip：通过率接近饱和时，看 agent 写的 GPU 程序快不快

把 258 个 OpenMP C++ 程序移植到 CUDA，用隐藏输入验证正确性，并在 H100 上与手写 CUDA 比速度。15 种模型-agent 配置里，通过率最高的四家能解 95–97% 的任务，但「还比直接移植快 10 倍以上」的覆盖率只有 29%–59%；Astra 6.2 比 Sol 6.1 少通过一题，但超过 10 倍的题数分别是 153 对 74。在通过率几乎相同的情况下，选哪个 agent 能让达标程序数量差出一倍多。

来源：[论文](https://hf-mirror.com/papers/2612.21036)

### Do Loops Count as Reasoning Steps?：循环层多在「微调」猜测，而不是「多想几步」

循环语言模型（looped LM）把同一段 Transformer 层反复跑。论文检查开放权重模型的循环行为并干预隐状态：循环并不一般对应推理步骤——后一圈老老实实提升已有预测概率的比例是 42%–68%，改掉 top-1 token 的只有 3%–22%；推理准确率的增益在默认循环数附近就饱和；最后一圈仍在为后面的 token 建表征，非循环模型是在前几层做这件事。

来源：[论文](https://hf-mirror.com/papers/2612.25599)

### π1：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[The Decoder](https://the-decoder.com/physical-intelligence-reveals-new-robotic-model-%cf%801-hitting-a-nearly-seven-minute-task-horizon/)

---

## 行业观点与解读

### FT：Sergey Brin 亲自接管 Google AI，Jeff Dean 与 Shazeer 出走与「集中化」有关

《金融时报》长文写 Brin 在 Google AI 战略中日益直接的角色：没有高管头衔，但把决策向加州总部集中。今年 8 月 5 日的领导层调整后，Koray Kavukcuoglu 出任 DeepMind 负责人（Demis Hassabis 转任董事长），并从伦敦搬到加州、「在 Brin 旁边的工位」领导 Gemini 开发；Google 发言人称他拥有重大决策的最终权限。同期离职的人包括 Jeff Dean 与 Oriol Vinyals（与老同事创办 Discovery Loop）、Noam Shazeer（6 月离职加入 OpenAI）。

Brin 今年春天在备忘录里写道「要赢下最后的冲刺，必须紧急弥合 agentic execution 的差距」。报道还提到他主导算力分配、削减 Gemini 内部多个研究项目的资源。

来源：[FT](https://www.ft.com/content/7ec715e0-e1f3-42d4-89d1-d5ee9f63baa0)

### OpenAI 的「判断力气泡」：再强的 AI 顾问也替代不了你的判断

OpenAI「下一个经济体」系列第三篇随笔（作者注释：仅代表个人，不代表 OpenAI）。论点：就算 AI 变成无所不知的「超级顾问」，劝告也不是免费的——从顾问的脑到你这里之间有通信成本：要理解就得花时间与心力，颗粒度越细的指令越消耗你。作者把这圈「被建议与当木偶之间」的保护空间叫 judgement bubble：在这个半径之内，你的判断赢不是因为它更对，而是因为它已经在你的脑子里、没有通信开销。翻译、医生、律师都受同一条约束。

来源：[OpenAI](https://openai.com/index/the-judgement-bubble)

### Raschka：开源与闭源前沿的「时间差」是 106 天

用 Artificial Analysis 的 Progress Index 量：截至 12 月 16 日，最强开源权重模型落后闭源前沿 **106 天**——Claude Fable 5.1 在 9 月 1 日首次追平 Kimi K3.1 Pro 的进度指数（337 分），Kimi 权重 11 月 4 日开放，相差 64 天；12 月 3 日这个差距是 93 天，13 天后 Kimi 仍是开源第一，于是 93+13=106 天。按 AA Intelligence Index，Kimi K3.1 Pro 仍领先开源，DeepSeek V4.1 Flash 1214 每任务便宜很多；作者提醒 context compaction 可能改变榜首归属。

来源：[Sebastian Raschka](https://sebastianraschka.com/blog/2026/kimi-k3-1-pro-vs-deepseek-v4-1-flash.html)

### Raschka：与其封开源模型，不如先给每家公司配个安全部门

针对 AI 辅助网络攻击与「禁止开放权重模型」的呼声，Raschka 的论点：很多攻击本来靠「像样的基础安全措施」就能防住；更该担心的是有钱有 GPU 的团体，如果明天停发开放模型，他们只会自己从零训练；限制开源权重是创可贴，长期可能更糟。他建议：先给受托保管数据的公司和机构设定最低网络安全要求，再谈监视每台自己电脑上能跑的模型——「公司大到有 HR 部门，就该大到有网络安全部门」；还有网络保险与强制安检。

来源：[Sebastian Raschka](https://sebastianraschka.com/blog/2026/cybersecurity-and-open-weight-llms.html)

### Interconnects：Hugging Face 的「下载量」还信得过吗

Nathan Lambert 的开放模型生态系列：HF 下载量长期是开放生态最流行的采用指标，但近月出现两个新趋势——整体下载放缓（HF 团队改动了工具链，口径需要校准）、本地模型（尤其 GGUF 格式）采用量激增。这让分析变糊涂，却也讲出有趣的故事，比如小模型的下载量远超大的。

来源：[Interconnects](https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads)

### 苏剑林 BytePiece 1.0.0：第一次引入「高阶训练算法」

科学空间宣布 BytePiece 1.0.0，从 0.9.4 直接跳到 1.0.0——因为首次引入「高阶的训练算法」，作者认为算得上里程碑。BytePiece 是以最小化 BPB 为目标的 Unigram Tokenizer；作者提醒 BPB 更小不等于与 LLM 结合的端到端效果更好（正如 BPE 的压缩率更大不等于端到端更好）。代码开源在 GitHub。对做分词与数据管线的人值得一读。

来源：[科学空间](https://spaces.ac.cn/archives/12052) · [GitHub](https://github.com/bojone/bytepiece)

### 美国四州联合起诉：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[IT之家](https://www.ithome.com/1/043/119.htm)

---

## 值得关注的视频

### ⭐ a16z：The Big Ideas Shaping 2027

a16z 年度预测特辑（配套 Big Ideas 2027 报告，46 条预测）：AI agent 在长期目标里反过来给人派活（「AI 打电话让负责人调薪酬」），脑机接口的突破年，高中生做十亿美元公司，冰箱在你想起来之前自动补货。适合一次性看完明年的风向清单。

来源：[a16z](https://a16z.simplecast.com/episodes/the-big-ideas-shaping-2027-_BxegxWB)

### ⭐ Latent Space：The State of Agent Engineering——LangChain 的 Harrison Chase 与 Julia Schottenstein

给 agent 一个目标、清完代码库的 bug，它把 repo 删了——agent 工程最真实的问题往往不像 benchmark。这期聊 agent 工程的现状与 LangChain 的观察，做 agent 的人值得听。

来源：[Latent Space](https://latent.space/p/langchain-agents/)

### Lenny's Podcast：Google 是怎么把 AI 领先拿回去的——Melvin Johnson

「How on earth did Google take the AI lead?」：从「被煮熟的」到发布年度模型，Google 的产品与模型节奏怎么翻盘。适合想理解 Gemini 4 Neon 之后 Google 回来的人。

来源：[Lenny's Newsletter](https://www.lennysnewsletter.com/p/google-is-cooking)

### ⭐ B站·阿拉斯加凯：科技日报 12.18，英伟达一周蒸发 2.9 万亿，同周 AI 翻出 1593 年莎士比亚文件

把「钱在跌、能力在涨」的两条线并排讲：英伟达股价与同周 AI 在文献里的进展，视角全、链接也全。

来源：[B站](https://www.bilibili.com/video/BV1RnUtzGERN)

### B站·白光star：AI 日报 12-18 第 78 期，四州同时起诉五家

围绕四州起诉 OpenAI、Anthropic 等五家展开，想快速了解诉讼要点可以听这一期。

来源：[B站](https://www.bilibili.com/video/BV1J8U4z7EQw)

### B站·两个人在吃饭：DeepSeek 的前世今生——做量化的团队怎么做出大模型

12-16 的一期长视频，从量化团队讲到 DeepSeek 的模型路线，适合补 DeepSeek 的背景。

来源：[B站](https://www.bilibili.com/video/BV1vym1zdEEa)

### B站·AI日报·肥鱼速览 12 月 18 日：英伟达股价腰斩、Mistral 5 开源、Anthropic 公开生物猜想

当日要闻速览，把英伟达、Mistral、Anthropic 三条主线放在一条视频里。

来源：[B站](https://www.bilibili.com/video/BV1fXUtznEYG)

---

## 灵感种子

**科学发现的组织形式正在被重写。** Anthropic 把几百条 AI 生成的猜想做成公开目录并悬赏验证，Google.org 用基金给 AI 假设「配实验室」，OpenPhysics-Bench 把自主研究变成可打分的题，AI 从旧文献里翻出 1593 年莎士比亚的诉讼记录。四条线指向同一个新分工：模型负责「出题」，人类负责「验题」。如果你在做科研工具，机会不在生成假设，而在验证工作流的调度与记账——谁能把实验室做成一个可按猜想下单的市场，谁就握住了下一个十年的入口。

**网络安全成了第一场「agent 对 agent」的实战。** Gemini Titanium 48 小时挖出 100 多个零日，OpenAI 的 GPT-6 Cyber 让「传统 exploit 稳定失败」的条件失效，DeepSeek 开源模型在黑客基准上名列前茅，Allstate 与美国国务院接连断服——攻守双方都已自动化，而防守方的瓶颈在验证与分诊。这意味着安全采购清单里会出现「模型对模型的演练预算」，也意味着「谁拿到了受限的防守模型」成为新的准入问题。

**「每兆瓦 token」正在取代 FLOPS 成为新的计价单位。** OpenAI 自研芯片的第一份 agent 基准给出 2210 万对 129 万的每兆瓦吞吐对比，英伟达股价 49 天蒸发 2.9 万亿，美光一个季度净利 472 亿美元，存储长约被买方要求重谈。电力、内存与推理效率正在互相锁死——看 AI 的景气度，看「单位电力的有效 token」可能比看模型榜单更超前。

**agent 团队的规模已经超过公司人数。** Anthropic 报出 43,000 个 agent 对 5,300 名员工，72% 的 agent 在十人以上的团队里协作，OpenAI 的企业数据里 agentic 产品占输出 token 的 76%，Meta 与摩根大通都在把「一个员工配多个 agent」当默认配置。下一步的问题不是 agent 能不能干活，而是组织如何给一支十倍规模的「虚拟员工」队伍排班、审计与背责——这会催生一类全新的管理工具与岗位。
