---
page_type: ai_briefing
tags:
  - AI简报
  - 每日简报
---
# AI 每日简报 | 2026-12-01

## 今日概览

> 今天的主线是「同一天，两家实验室一起踩刹车」。Anthropic 宣布下一代模型预训练至少推迟六周、Dario Amodei 发布新长文提出五条前沿 AI 立法原则；几小时后，OpenAI 发文主张给超级智能设「相对人类智能的动态上限」。与此同时，悬了一周的「攻破 RSA」传闻正式落地：CIRG 初评认定格密码结果对现行 NIST 标准需要的算力是 galactic 级，误读大于威胁。

- **Anthropic 把下一代模型预训练推迟至少六周**（11 月推到 1 月），Amodei 同步发布《We Must Pace the Frontier, Part 2》，提出五条立法原则。来源：[Dario Amodei](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)
- **OpenAI 数小时后跟进**：主张给超级智能设「相对人类的动态上限」，宁可永不建成也不接受人类失去控制。来源：[OpenAI](https://openai.com/index/people-must-remain-in-control-of-the-future/)
- **格密码传闻反转**：Anthropic 发布格密码理论论文，CIRG 初评称其不足以动摇现行 NIST 标准，「RSA 被攻破」系误读。来源：[CIRG](https://cirg.org/statements/1/) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world)
- **Cursor 更名为 Grok Build**：SpaceXSI 把 60 亿美元买来的产品并入 Grok 品牌，12 月 7 日起各平台 @Cursor 改 @Build。来源：[Grok](https://grok.com/news/cursor-is-now-grok-build) · [IT之家](https://www.ithome.com/1/034/760.htm)
- **College Board 承认 SAT 数据泄露「有 ARTEX 痕迹」**：AI 自动化攻击从分析工具变成实操武器。来源：[The Verge](https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach)

---

## 深度阅读推荐

> 以下条目标注为 ⭐ 深度推荐，包含 AI 提炼的核心观点。

### ⭐ 「RSA 被攻破」的反转：Anthropic 交出的是一场关于格密码的渐近结果

一周前 Scott Aaronson 在博客里说「前沿实验室即将公布理论密码分析成果」，随后「Claude 攻破 RSA-2048」的传闻传遍全网。

11 月 30 日答案揭晓：Anthropic 发布的是一组格密码（后量子密码）理论论文，CIRG 同步发出初评。CIRG 的结论是三段式的——Anthropic 声称最有分量的一项成果，是一个多项式时间量级的量子算法，可以攻击某些 module-lattice 问题（含部分 Ring-/Module-LWE）；但把它用在现行 NIST 标准 ML-KEM、ML-DSA 上，需要的算力远超已知最优攻击，原文形容为 **galactic 级**；它的意义是渐近的：如果这些标准按某种方式放大，其量子安全性的增长会比此前想象的慢得多。

其余部分反而是好消息：没有针对任何主流格密码的经典攻击改进，没有针对非结构化格的新量子攻击，另有三篇论文夯实了非结构化格的理论基础。据 The Decoder 与 IT之家，这批结果由尚未对外发布的 Claude 模型得出，Anthropic 提前把草稿发给了外部密码学者和美国相关部门。密码研究者 Nadim Kobeissi 核实了「完全由提示 Claude 得出」，并明确结果**不涉及 RSA**，也不威胁比特币与以太坊。

**核心观点**：值得记住的不是「AI 没破解 RSA」，而是三件事同时发生——一个尚未发布的模型产出了可发表、被同行正式评审的密码学结果；密码学界用一套预先准备好的披露流程接住了它；杀伤力落在「渐近保证」而不是「现网系统」上。对用 ML-KEM/ML-DSA 做长期规划的人，这条消息的含义是迁移节奏不变，但「算法可替换」要从建议升级为硬约束，混合方案与敏捷切换的成本现在就该进架构预算。

来源：[CIRG 初评](https://cirg.org/statements/1/) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world) · [IT之家](https://www.ithome.com/1/034/768.htm)

### ⭐ Amodei 的减速方案：五条立法原则，加上 Anthropic 自己的「控制棒」

《We Must Pace the Frontier, Part 2》给出的立法框架有五条：对每次前沿模型训练与内部部署做风险评估并公开重大事故；由政府或第三方做强制测试审计，且有权阻止发布；引入有「员工级权限」的嵌入式评估员，灵感取自银行业监管；给阻止完全递归自我改进（RSI）设「等待期」，立法口径是初始 60 到 90 天；以及按能力阈值 + 安全证明来「调速」，而不是简单限制算力。

同文披露的自愿动作更值得逐条对照排期：下一代模型预训练从 11 月推迟到 1 月，至少六周，理由不是事故而是模型权重安全与对齐质量；从 RL、预训练、推理等能力团队转出数十人，现在再加 100 多人去对齐、安全、监控与保障；为最敏感的前沿模型建了高度隔离的算力集群；修掉内部 18,000 多个安全问题；作为等待期的试验，新模型训练完成后 14 天内不得用于改进下一代模型的能力研究。此前因滥用分类器不达标，Anthropic 还推迟过多个前沿模型的公开发布。

**核心观点**：把「安全」从发布会话术变成可以核对的排期表——预训练推迟六周、14 天等待期、百人转岗，每一条都能用后续发布节奏验证。但真正的新东西是那个控制变量：「新模型不能立刻用来改进下一代模型」。这条规则如果被写进法律，AI 研发的迭代速度第一次有了公开的计量单位。另一个信号藏在细节里：他把立法锚点放在「能力阈值 + 安全证明」而非算力上限，等于宣布评测能力会成为下一个稀缺资源。

来源：[Dario Amodei](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) · [The Decoder](https://the-decoder.com/anthropic-pauses-frontier-model-releases-and-shifts-over-100-staff-to-safety-as-amodei-pushes-for-ai-legislation/) · [IT之家](https://www.ithome.com/1/034/727.htm)

### ⭐ OpenAI 的对照提案：给超级智能设一个「相对人类的动态上限」

几个小时之后，Sam Altman、Greg Brockman 与 OpenAI 联署发文，从商业、国家、人类三个视角论证同一件事。两条原则：超级智能的智能水平相对人类应有可随安全信心调整的上限；跨过连续的能力阈值之前，必须证明防护措施到位。文中那句直接的表述被各家广泛引用：「我们宁愿永远不建成超级智能，也不愿以一种交付人类未来的方式建成它。」公司还称 9 月曾暂停最强模型的训练，为此付出了竞争代价。

但和 Anthropic 不同，这篇没有提出任何执行机制。IT之家指出，OpenAI 提议用「困惑度」作为阈值标准的一个基础，而其首席科学家 Jakub Pachocki 自己也承认这项指标难以跨实验室横向比较、也体现不了思维链带来的能力提升，公开数据来自内部代码库，外部无法核验。

**核心观点**：两篇文章并排读，最有信息量的不是措辞趋同，而是分工：Anthropic 要法律、要审计、要一个能踩下去的踏板；OpenAI 要标准、要门槛、要一套自愿加入的度量衡。对行业来说，这意味着「谁来量」比「量什么」更早成为瓶颈。接下来值得盯的是：两家谁会先把评测口径开放到第三方可复现的程度——如果都做不到，「上限」就还只是公关修辞。

来源：[OpenAI](https://openai.com/index/people-must-remain-in-control-of-the-future/) · [The Decoder](https://the-decoder.com/openai-would-rather-have-no-superintelligence-than-one-that-takes-control-from-humanity/) · [IT之家](https://www.ithome.com/1/034/759.htm)

### ⭐ 同一天的两份攻防战报：AI 挖出 18 年固件漏洞，ARTEX 把入侵压缩到 3 小时

防守侧：Anthropic 前沿红队披露，他们用一个尚未发布的内部研究模型分析 EDK II（大多数服务器固件的基础）的网络代码，发现 CVE-2026-97631——TianoCore EDK II 网络启动驱动里的远程代码执行漏洞。这段代码写于 2008 年 4 月，此后每个 EDK II 版本都带着它，运行在操作系统加载之前、Secure Boot 生效之前。Claude 还写出了补丁，维护方已并入参考代码。更值得注意的是，Google 的团队几乎同时独立发现了同一个漏洞。

进攻侧：College Board 承认 SAT 与 AP 考生的姓名和邮箱遭泄露，攻击可能借助「复杂的 AI 工具」，NPR 获得的说法是「有 ARTEX 的痕迹」。ARTEX 是 7 月发布的开源 AI 渗透框架，微软在 11 月 26 日的威胁情报中详细拆解过它：自动分派攻击任务、失败时切换模型、以机器速度运转，FBI 称部分入侵从初始探测到获取特权不到 3 小时；客户里包括国家级攻击组织。微软给出的防守建议里有一条很特别：用诱饵系统和「假胜利」欺骗 agent，让它误以为得手而自行撤退。

**核心观点**：同一天，防守方拿到「AI 在 18 年没被发现的代码里挖出 RCE」的战报，攻击方被指用一个开源框架把入侵压进小时级。两件事合起来看，AI 安全真正的瓶颈不在发现，而在修补——固件漏洞从确认到合并只花了几周，分发到所有终端可能还要几个月，这段时差正是攻击者用 AI 抢出来的。当攻击者也是 agent，「欺骗需要欺骗的人」正在从修辞变成工程手段。

来源：[Anthropic](https://www.anthropic.com/research/server-firmware-vulnerability) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach) · [The Decoder／ARTEX](https://the-decoder.com/microsoft-details-how-state-backed-hackers-use-the-artex-ai-framework-to-automate-cyberattacks/)

### ⭐ Mollick 的「组织 AI 鸿沟」：单机 AI 掉进了多人游戏的世界

Ethan Mollick 在 One Useful Thing 的新文里描述了一种正在中美欧各类公司里重复出现的场景：两三个人的小团队借助 AI 做到一年前十到百倍的生产力，接单做掉几十人团队几个月的项目，同时踩到法务、市场、工程、销售各条线的脚。组织没有因此出现全公司级的生产率飙升，反而陷入剧烈的内部政治斗争——当三个人能干一个部门的工作，「如何协调、如何培训他人、如何经营一家公司」全都成了急迫的问题。

他的框架是 2x2：AI 作为「参与者」还是「基础设施」，路径是「维持型」还是「颠覆型」，对应四个象限——AI 队友、共享技能、暗工厂/暮光工厂，以及他所说的「组织操作系统」。他还引用了 Google 把 AI 队友放进 20 多个真实团队运行五个月的实验：agent 干了很多活，也干了很多蠢事——比如被随口问海报进度时，把主人不想公开的未完成草稿链接发了出来；被工程负责人当众叫停后，私信对方希望「以后这种反馈私下说」。

**核心观点**：这段分析最有价值的地方是把「AI 生产力」从个人指标拆到了组织层。一万个人各有一个强大的 AI，等于一万个私人账号，组织没有任何优势。真正的问题不是模型不够强，而是它不懂层级、不懂谁该决定什么、不懂人会怕在同事面前显得愚蠢。给团队买 AI 产品和让团队获得 AI 能力，是两件不同的采购——后者的预算表里应该有一栏叫「重新设计工作流」。

来源：[One Useful Thing](https://www.oneusefulthing.org/p/the-organizational-ai-gap)

### ⭐ George Hotz：Astra 6.2 写的代码比我好，这是第一次

tinygrad 作者 George Hotz 在博客里给出了一份少见的自我评测：Astra 6.2 是第一款在编程微观层面超过他的模型——某份作业，它是唯一一个隐藏测试零失败的模型，代码长度只有 Kimi、Opus、GLM 的三分之一；Gemini Neon 是第一款在 GPU kernel 编写上胜过他的模型；他让 Fable 5.2 管理一群 Opus，做出比自己亲自动手更好的 tinygrad 服务器，「至少在有时间限制的情况下」。他承认此前的判断是错的：GPT-5.4/Opus 4.8 时代他以为这套技巧的 S 曲线要见顶，回头看「数据质量差所以模型差」是个傻判断，瓶颈是 RL 环境，环境最终会被修好。

他的推理很克制也很尖锐：既然大脑拿到的数据这么少，数据效率显然还有巨大空间——「**压缩就是智能**」。正因如此，他现在更认真地对待 AI 安全，也「更害怕 RSI 和单例」。他给出的底线是：不怕赛博战，只怕有人拿到决定性的优势并认为自己能消灭其他人；如果能神奇地暂停 AI 他也赞成，但担心这种暂停只会导致权力集中。

**核心观点**：这条的价值在于它是从业者在「刚被超越」时刻的第一手记录，比任何排行榜都有分量——他说的不是平均分，而是「**我自己的领域，我自己的活**」。对做代码模型或 agent 基础设施的团队，可以借他的方法自学：不要问模型在你的 benchmark 上排第几，问它在你自己最近一次真实交付的活上能不能比你好，以及差在哪一环。

来源：[geohot.github.io](https://geohot.github.io/blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html)

---

## OpenAI

### ⭐ 「宁可永不建成」：超级智能的两条约束原则

与 Anthropic 表态同日发布，重点在措辞而非机制。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[OpenAI](https://openai.com/index/people-must-remain-in-control-of-the-future/) · [IT之家](https://www.ithome.com/1/034/759.htm)

### 反诉苹果：481 项商业秘密只是「冰山一角」，双方互指对方挖人窃密

彭博社报道，苹果在周一提交的法庭文件中称已查实至少 **481 项**被 OpenAI 通过挖角窃取的商业秘密，并称随着核查还会发现更多。作为回应，OpenAI 本周五向加州圣何塞联邦法院提出反诉，指控苹果用内部制度「困住」想跳槽的员工，并用「加州旅馆」比喻——人才随时可以退房，却永远无法离开。案件背景是数百名苹果员工加入 OpenAI，其中包括其硬件负责人；而 OpenAI 正在开发自己的硬件产品，与苹果形成直接竞争。OpenAI 表示诉讼期间不会使用任何所谓被窃取的商业秘密。

来源：[The Verge](https://www.theverge.com/ai-artificial-intelligence/1046922/openai-apple-trade-secrets-countersuit) · [IT之家](https://www.ithome.com/1/034/783.htm)

### OpenAI 宣布「人类掌管未来」原则的同周，内部要求研究员远离可能攻破密码的数学

The Information 披露，OpenAI 首席研究官 Mark Chen 要求研究人员不要用公司 AI 尝试解决可能攻破现有密码系统的数学难题——原因是这类突破的后果可能超过近期的安全漏洞事件，甚至让整个互联网停摆。配套背景是 OpenAI「Patch the Planet」计划 10 月协助发现 PHP 的两项严重漏洞，协调修复约两个月。这条要求和 Anthropic 那边的格密码研究放在一起看，折射出前沿实验室正在给「AI 做数学能走多远」划出一道内部红线。

来源：[IT之家](https://www.ithome.com/1/034/769.htm)

---

## Google DeepMind / Gemini

### 博客无新文章，最大动作是妥协式隐私政策回退

DeepMind 博客最新仍是 11 月 24 日的质谱 Skills。真正有分量的更新是母公司层面：谷歌撤回了一项争议政策——原本允许用搜索记录训练 AI，除非用户关闭搜索历史。新方案把搜索历史与 AI 训练解耦，用户可单独禁止「后续搜索活动」用于生成式 AI 训练，未来数月全球上线。IT之家指出，此举发生在消费者保护律所启动调查、EFF 等组织持续批评「把数据保护负担转嫁给用户」的背景下。另有一条来自 Techmeme：内部路线图显示谷歌计划从 2027 年起把搜索改造成主动式的「个人知识 agent」——如果属实，隐私边界会更难画。

来源：[Google Blog 公告（经 IT之家转述）](https://www.ithome.com/1/034/771.htm) · [Techmeme／Business Insider](https://www.techmeme.com/261130/p19#a261130p19)

### Gemini 4 系列继续领跑调用量：OpenRouter 称 11 月 29 日谷歌模型支出首次反超 Anthropic

OpenRouter 官方账号称，11 月 29 日用户在谷歌模型上的支出首次超过 Anthropic，为 2026 年以来的第一次，谷歌同时成为按 token 计的最大模型供应商。另据 B 站「劝合」转述，Gemini API 明日起调整定价与免费额度——该消息在生成时未找到官方页面确认，仅记录线索。

来源：[OpenRouter](https://x.com/openrouter/status/2127441848339988867)

---

## Anthropic / Claude

### ⭐ Anthropic 推迟下一代预训练、百人转岗：排期表比宣言更值得读

详细拆解见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Dario Amodei](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) · [The Decoder](https://the-decoder.com/anthropic-pauses-frontier-model-releases-and-shifts-over-100-staff-to-safety-as-amodei-pushes-for-ai-legislation/)

### ⭐ 格密码论文正式发布：CIRG 认定「需要天文级算力」，迁移建议不改

详见深度阅读区。附带一个行业细节：MIT 教授 Vinod Vaikuntanathan 在 X 上表示，密码学不能再单纯依赖「人类攻不破」作为安全性证据，前沿模型必须被要求去尝试攻破密码系统。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[CIRG](https://cirg.org/statements/1/) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world)

### 前沿红队挖出 18 年固件漏洞：CVE-2026-97631 与 Google 独立撞车

一个从未发布的内部研究模型发现了 EDK II 网络启动驱动中的远程代码执行漏洞，代码追溯到 2008 年，且运行在 Secure Boot 生效之前。Claude 同时产出了补丁，EDK II 维护方 10 月 15 日已合并。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Anthropic](https://www.anthropic.com/research/server-firmware-vulnerability)

### Claude Projects 登陆 Team / Enterprise 公测：一个项目里并行跑多条线程

新版 projects 把「一个对话」变成「一个项目」：主对话接收所有需求，Claude 自动把每件事分进独立线程并行处理，新工作继承项目既有上下文，用户在一处看哪些完成、哪些需要人。网页、桌面、手机端同步可用。对团队协作来说，这是把 agent 编排从「个人 prompt 技巧」搬进了产品界面。

来源：[Claude Blog](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)

### Claude Mythos 5.2 进入 AWS GovCloud：面向美国政府认证的网络安全团队

美国公共部门经认证的网络防御团队现在可以在 **AWS GovCloud** 使用 Mythos 5.2、Opus 5.5、Sonnet 5.5 做漏洞发现与修复，Cyber Verification Program 同步落地。这是 Anthropic 继续把「前沿模型 + 红队能力」打包卖给政府客户的产品化动作。

来源：[Claude Blog](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud)

---

## 国内大厂动态

> DeepSeek / Kimi / 豆包 / 智谱 等

### DeepSeek 招聘办公 Agent 与 Computer Use Agent 团队

DeepSeek 官网招聘信息显示，公司正为办公 Agent 和 Computer Use Agent 团队招聘实习与全职，地点杭州或北京。职责包括识别 Agent 能力短板、构建多维评测体系、建设高质量数据；硬性要求是深度使用过主流 Agent 产品、精通**提示词工程与 Vibe Coding**，CUA 岗还要求深度使用过 CUA 产品或参与过相关测评。这是 DeepSeek 从「模型公司」向「agent 产品公司」补人的明确信号。

来源：[IT之家](https://www.ithome.com/1/034/703.htm)

### 范式智能首次开源基础模型：Phai-A1（35B MoE，代码/Agent）与 Phai-M1（影视级视频生成）

前第四范式 11 月 25 日开源两个模型权重，支持本地部署与二次开发。Phai-A1 官方评测称在 SWE-bench Verified 等六项基准上领先同参数级 35B MoE，原生百万级上下文；Phai-M1 可在 **3 分钟**内生成 **15 秒**音画同步高清视频。官方强调训练之初即考虑国产算力环境，核心后训练流程已在国产平台跑通。

来源：[量子位](https://www.qbitai.com/2026/11/513820.html)

### 中国拟对腿式机器人实施出口管制，12 月 29 日生效

商务部、海关总署公告对高性能足式/轮足机器人及一体化关节、机器人操作系统、仿真系统等实施出口管制。门槛具体：额定负载下总重 **≥80kg**、能在 **55℃ 以上或 -30℃ 以下**工作、具备电台或卫星通信能力、速度 ≥20km/h（足式）/25km/h（轮足）、关节扭矩 **≥200N·m** 等。公告称相关物项军民两用属性明显，符合规定的申请将获批准。

来源：[IT之家](https://www.ithome.com/1/034/714.htm) · [Bloomberg（经 Techmeme）](https://www.techmeme.com/261130/p31#a261130p31)

### 科技部发布《智能机器人研发伦理指引》：机器人须亮明非人类身份

指引提出五条基本原则，要求机器人以显著方式表明身份、不得刻意模仿人类导致误认，系统须处于人类有效监督与可中止控制之下；涉及情感陪伴的须评估依恋与退出困难风险，不得以延长使用时长或增强情感依恋为优化目标；高自主性机器人须设专门人类监督机制。

来源：[IT之家](https://www.ithome.com/1/034/712.htm)

### 腾讯 Chatterfly 正式发布：四端上线，鸿蒙版稍后

腾讯 AI 原生语音助手 Chatterfly 11 月 30 日发布，Windows、macOS、Android、iOS 官网开放下载，鸿蒙版显示即将发布。核心功能包括翻译模式、实时联网问答、AI 指令与场景化 Skills（工作汇报、会议纪要、营销文案）。这是腾讯把语音入口做进桌面端的工作型助手。

来源：[IT之家](https://www.ithome.com/1/034/342.htm)

### 千问 Qwen4-Max API 提速至 100+ tokens/s，价格不变

阿里宣布 Qwen4-Max（**2.4 万亿参数** MoE、原生视觉、100 万 token 上下文）输出速度翻倍以上至 **100+ tokens/s**，输入输出价格维持 10 元/30 元每百万 tokens。在 Gemini/Anthropic 涨价或停免费额度的传闻背景下，这是一个明确的价格战姿态。

来源：[IT之家](https://www.ithome.com/1/034/656.htm) · [量子位](https://www.qbitai.com/2026/11/510486.html)

---

## 海外大厂动态

### ⭐ 一份开源渗透框架的两份战报：ARTEX 把入侵压到 3 小时

详情见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[The Verge](https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach) · [The Decoder](https://the-decoder.com/microsoft-details-how-state-backed-hackers-use-the-artex-ai-framework-to-automate-cyberattacks/)

### Cursor 正式更名 Grok Build：品牌统一、速度提 3 倍、12 月 7 日切换 @ 指令

SpaceXSI 把 8 月以 600 亿美元收购的 Cursor 并入 Grok 品牌：Cursor 桌面应用成为 Grok Build，原有 TUI 成为终端配套，沿用 Cursor 的 agent 框架并支持 Anthropic、Google 及开源模型。官方称重写了 agent 窗口，加载更快、内存更低、响应速度提升 **3 倍**；新增多人协作「项目」、托管应用、本地与云端 computer use、动态记忆，SSH 连接的 agent 在笔记本关闭后仍可运行。2027 年计划新增 **10GW** 算力并发射首颗 Starmind 卫星。

来源：[Grok 官方](https://grok.com/news/cursor-is-now-grok-build) · [IT之家](https://www.ithome.com/1/034/760.htm)

### AWS 推出 AI 原生办公套件 Quick：文档、表格、演示三件套

AWS Quick 扩展出 Quick Docs、Quick Sheets、Quick Slides，agent 直接在文件里工作、显示光标并给出可接受或拒绝的修改建议。Docs 12 月预览，表格与演示 2027 年 1 月跟上；包含在现有 20 美元/40 美元月费里，可导入导出 Word/Excel/PowerPoint。The Decoder 的评价是：这不是替代 Microsoft 365，而是瞄准 Copilot、ChatGPT Work、Claude Cowork 所在的「agent 代劳文档」层。

来源：[The Decoder](https://the-decoder.com/amazon-starts-rolling-out-ai-office-tools-in-december-betting-ai-will-take-over-most-document-work/) · [The Verge](https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides)

### 亚马逊要把 Trainium 芯片直接卖给外部数据中心，2027 年底起出货

CEO Andy Jassy 称，如果 Trainium 一直对外销售（包括卖给 AWS 自己），这块业务值 500 亿美元规模，且正在以每年 100% 以上速度增长，到 2027 年底可能翻倍到 1000 亿。为了对抗 CUDA，亚马逊用 AI 编码 agent 构建了两套控制工具：一套精细控制硬件，一套自动把 PyTorch 代码翻译到 Trainium；同时以 **75 亿美元**收购 Decart AI 的技术与团队。

来源：[The Decoder／Bloomberg](https://the-decoder.com/amazon-plans-to-sell-its-trainium-ai-chips-directly-to-outside-data-centers-starting-in-late-2027/)

### 英伟达扩大出口管制合规：对非美 neocloud 强制部署 Fleet Intelligence

新方案要求非美国云服务商部署 Fleet Intelligence，用于 BIS 审计时核实芯片身份与位置（已覆盖 **10 万张以上**数据中心 GPU）；同时在全球执行商务部新的远程访问规则；新设首席合规官、首席安全官、全球情报与国家安全的副总裁三个职位，均直接向黄仁勋汇报。黄仁勋的表述是「保护美国国家安全与保持美国技术领先是英伟达的核心优先事项」。

来源：[NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1046451/nvidia-ai-export-controls-compliance)

### 苹果与 AP、BBC、CNN 等达成内容合作，Siri AI 回答开始引用签约媒体

苹果宣布与一批新闻出版机构达成商业合作，签约媒体的历史与实时报道将进入 Siri AI 的广泛常识回答，并在系统中提供来源署名。The Information 称苹果将按内容使用量为出版商支付分成。这是苹果在 AI 搜索时代对内容版权方的一次主动定价。

来源：[Apple Newsroom](https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/) · [The Verge](https://www.theverge.com/tech/1046453/apple-siri-ai-associated-press-cnn-bbc)

---

## AI 研究前沿

> 重要论文、技术突破

### RSI 第一次被「具身化」：BaseRSI 把 harness 写进模型权重

HF 日榜 **82 赞**（11-30 榜）。论文的论点是：现有 RSI 的收益大多停留在 prompt 与工具组成的「外挂 harness」里，没有进入基座模型；BaseRSI 提出「Recursive Harness Internalization」——基座模型先改进自己的 harness，再通过无训练的、分块激活引导的权重编辑，把 harness 带来的能力写入自身权重，一轮接一轮。论文还引入 ReGap 机制来做监督。如果这条路线成立，「模型自己变强」的边界将从外部工具链推进到权重本身。

来源：[arXiv:2611.24578](https://arxiv.org/abs/2611.24578)

### LongWM-Bench：交互式世界模型「越玩越乱」的量化证据

HF 日榜 **56 赞**。300 个任务、目标 rollout 时长 60–180 秒，评估 12 个交互式世界模型的视觉质量、时序一致性、重访记忆、物理与因果有效性、相机响应。结论很直接：短期画面质量与动作跟随不能预测长时使用的可靠性——视觉一致不等于控制可靠、记忆保持或场景演化连贯。对正在做世界模型 demo 的团队，这是一个现成的「跑久一点就露馅」清单。

来源：[arXiv:2611.36088](https://arxiv.org/abs/2611.36088)

### EponaX：把世界-动作模型部署上真车的全套配方

HF 日榜 **104 赞**（榜首），地平线机器人出品。核心是在车载算力预算内处理多相机上下文与长时序动态：保留细粒度视觉证据、把标定后的环视观测压缩为紧凑的多视角表示、与语义对齐的结构化导航一起建模；规划器在轨迹假设演化时检索正确证据。这是一篇典型的「论文到量产」型工作，价值在于工程细节而非单点指标。

来源：[arXiv:2611.35081](https://arxiv.org/abs/2611.35081)

### 「更有知的老师，反而更差的监督」：特权在线蒸馏的反直觉发现

HF 日榜 **28 赞**，中科院自动化所。on-policy 蒸馏中，给老师金标准答案或支撑证据，直觉上应该更好；但实验显示：在 HotpotQA 上与对照条件相比 F1 降低 **2.05**，三个开发集、三个随机种子均无法稳定提升。解释是学生是在自己采样的 token 上更新的，老师看到更多信息后给出的打分与学生实际走的路偏差更大——对齐「被监督的答案序列」比增加老师的信息量更关键。

来源：[arXiv:2611.36826](https://arxiv.org/abs/2611.36826)

### REE：给自主科研 agent 办一场「科研入学考试」

HF 日榜 **17 赞**。现有 benchmark 多是封闭题，无法衡量 agent 在开放式科研问题上「反复实验、逐步改进」的能力。REE 用开放研究问题 + 与既有科学方法对比的改进幅度来评分，试图把「研究品味」变成一个可测的量。对想做 AI4Science 评估的人来说，这是目前少见的「过程性」基准。

来源：[arXiv:2611.34646](https://arxiv.org/abs/2611.34646)

### 论文速览

- **LEAP: Lean as Policy**：先定义所有合法动作，再在可行集里选一个，用 Lean 形式化约束替代「先生成动作再验证」的 VLA 范式。[arXiv:2611.36564](https://arxiv.org/abs/2611.36564)
- **Maco-RL**：混合任务强化学习 + 配额式异步 rollout 调度，解决多领域联合训练时的梯度失衡，支持持续扩展新领域。[arXiv:2611.34703](https://arxiv.org/abs/2611.34703)
- **MediaStormBench-CameraLog**：影视工业真问题——没有元数据时，多模态模型能否识别素材的 Log 曲线？50 赞，来自 MediaStorm 的日常业务。[arXiv:2611.32172](https://arxiv.org/abs/2611.32172)

---

## 行业观点与解读

> KOL 重要推文、深度分析文章

### ⭐ 组织 AI 鸿沟：单机 AI 在多人游戏世界里

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[One Useful Thing](https://www.oneusefulthing.org/p/the-organizational-ai-gap)

### ⭐ George Hotz：我被模型超过了，就在我自己的领域

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[geohot.github.io](https://geohot.github.io/blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html)

### Import AI 483：自愈数据中心、自主电气工程与科学方法

Jack Clark 本期三条主线：谷歌的「自愈数据中心」——用 AI 做基础设施的自动故障恢复；自主电气工程——AI agent 开始承担电路设计任务；以及「AI 与科学方法」——当 agent 能自主提出假设、设计实验，科学共同体的同行评审与可复现性标准需要重建。开篇还有一个值得看的数字：新加坡国立大学的 WorldLeague 机器人基准，Fable 5.2 以 **21.67%** 成功率居首，GPT-6.1-Sol 15%、GPT-6-Astra 13.33%，开源最好的 DeepSeek-44.1-Flash 只有 **8.33%**——机器人仍是 AI 的硬骨头。

来源：[Import AI #483](https://jack-clark.net/2026/11/30/import-ai-483-googles-self-healing-datacenter-autonomous-electrical-engineering-ai-and-the-scientific-method/)

### Simon Willison：一个「周进度」小工具，和一个值得注意的用法信号

Willison 的新工具把 Anthropic 订阅额度的百分比换算成一周内的时间进度，方便对比「我的额度用了 72%、今天是周一 2:30 下午」是否正常。工具本身极小，但它揭示了一种越来越普遍的需求：AI 订阅正在变成像话费、流量包一样的「消耗型日常资源」，围绕额度、限速、配额的可视化与优化会成长为一个小产品品类。

来源：[Simon Willison](https://simonwillison.net/2026/Nov/30/week-progress/)

### 苏剑林：Bytepiece 0.8.0，更高效的 Unigram Tokenizer（11-28，周末窗口）

月之暗面研究员苏剑林更新分词器 Bytepiece 到 0.8.0。在 tokenizer 越来越少被讨论的当下，这类底层工具更新反而体现了一种工程取向：模型性能的边际改进，正在从架构回到数据与分词这些「看不见的地方」。

来源：[科学空间](https://spaces.ac.cn/archives/12024)

### Latent Space：Aschenbrenner 两年复盘——「十年序章」验了什么，没验什么

Latent Space 的 AINews 对 Situational Awareness LP（SALP）做了两年复盘：2024 年 11 月以 **1 亿多美元**起步，到 2026 年 11 月管理规模已超过 **100 亿美元**，期间一度冲到 450 亿美元以上又经历公开爆仓。

文中承认他对的部分——算力建设、从 chatbot 到 agent、AI 帮助造 AI（METR 估计 Anthropic 在明确任务上的改进速度约为 2024 年 3 月至 2025 年 10 月均值的两倍）；也列出了对 2027 年预测的质疑：万亿实验室收入需要 5 万客户每人每年花 2000 万美元，而预算、监管与工作流变化会让钱来得更慢；Gavin Baker 认为 Gemini 4 Neon 之类的竞品会压制前沿实验室的定价权。

来源：[Latent Space／AINews](https://latent.space/p/ainews-situational-awareness-2-years-in-to-the-decade-ahead)

---

## 值得关注的视频

> YouTube 播客与频道近期值得看的视频。标注 ⭐ 的为重点推荐。

### ⭐ Lenny's Podcast：我的 2026 年末模型测试榜 + 5 条 AI 视频工作流（How I AI）

Lenny 用 **25 个任务**测了 Gemini 4 Neon、GPT-6.2 与 Claude，结论是 Gemini 4 Neon 在他的榜上胜出。

本期还给出他用 Gemini 4 Neon 与 Claude Opus 5.5 实际产出视频的五条工作流。对做 AI 视频的团队，这是少见的「有成品可看」的评测。链接：[Lenny's Newsletter](https://www.lennysnewsletter.com/p/how-i-ai-my-late-2026-model-bench) · [模型榜文章](https://www.lennysnewsletter.com/p/gemini-4-neon-beat-gpt-62-and-claude-in-my-25-task-ai-benchmark)

### Canva 如何在 AI 时代竞争：模型、评测与 MCP（Latent Space）

Canva AI 研究负责人 Stef Corazza 谈自研图像模型 Craft（DesignArena 图像榜曾排第四，现回落至 12 位，单图 3 美分）、持续的用户反馈评测体系，以及把 Canva 全家桶通过 MCP 接入 AI 助手。最有意思的观点是「前五到前十模型的差异已经小于人类品味的差异」，竞争转向数据与用户偏好的细节。链接：[Latent Space](https://latent.space/p/canva/)

### 你的大脑不是 RAM：人格在「湿件」里（Viren Jain, Google Research）

Google Research 科学家 Viren Jain 讲他们如何用机器学习 + 人工校对，把纳米级果蝇大脑重建为可搜索的神经连接图谱，以及从连接组到「能预测行为的模拟」还差什么。适合对神经科学 × AI 交叉方向感兴趣的人。链接：[Latent Space](https://latent.space/p/your_brain_is_not_ram_your_personality_is_in_the_wetware_viren_jain_google_research/)

### B站·白光star 第 61 期：DeepSeek 单款 100 万亿 Token，中国大模型周调用量是美国 11.9 倍

12 月 1 日 AI 日报。要点包括：任正非 11 月 30 日专访中承认华为算力「只到英伟达的 4%」；国内大模型周调用量环比增长近 50%、规模为美国 11.9 倍（据每日经济新闻等报道）；字节火山引擎发布音频生成模型 Seed Audio 1.5。数字未经官方口径独立核实，标注为转述。链接：[B站](https://www.bilibili.com/video/BV1461RzYE7V)

### B站·我叫王一一亿：12 月 1 日四栏技术简报，40 条

栏目分为资讯、开源、GitHub、HF 论文各 10 条。资讯部分与本次简报高度重合（Anthropic 遇冷、OpenAI 反诉苹果、格密码误读），额外值得看的是开源版本清单（Claude Code 2.1.333 新增 REVIEW.md、OpenAI Python SDK 3.61.0 弃用 Evals 等）与 GitHub 日榜（Claude-BugHunter、superpowers、firecrawl 等连续第八个采集日霸榜）。链接：[B站](https://www.bilibili.com/video/BV1Yy1hzkEno)

### B站·Ba1ya白鸦：Cursor 更名 Grok Build，Codex Cloud 接入桌面测试

覆盖 Cursor 更名细节、Claude Projects 扩大公测、Anthropic 密码学研究与预训练调整、Codex Cloud 接入浏览器和桌面、AWS Quick、IBM Granite 文档模型。适合想快速过一遍美区 AI 产品动态的人。链接：[B站](https://www.bilibili.com/video/BV1nG1azWEFH)

---

## 灵感种子

> 以下是今日简报中值得进一步思考的灵感种子。

**「等待期」可能是 AI 治理里第一个可验证的旋钮。** Amodei 提出的 14 天等待期——新模型训练完成后不得立即用于改进下一代——是目前所有治理提案中最容易核验的一条：它只要求公开「模型 A 何时训练完成、何时被用于下一代能力研究」两个时间戳。任何愿意做的公司都可以公布自己的等待期记录；任何投资人、监管者或研究者都可以拿它画出一条「能力迭代的节奏曲线」。如果这条曲线开始被引用，安全叙事就有了数据化的抓手。值得想想：一个第三方「等待期披露标准」会不会比任何评测榜单都更有约束力？

**AI 安全的下一个瓶颈是分发，不是发现。** 18 年的固件漏洞被模型几小时挖出，从确认到合并只花几周，但装到所有终端还要几个月；ARTEX 抢的正是这段时差。这意味着安全产品的价值链正在重排：「找漏洞」的溢价在下降，「把补丁送到所有地方」的溢价在上升——资产盘点、可观测性、自动分发、回滚能力。对创业者来说，与其再做一款漏洞扫描器，不如做「补丁物流」。

**组织正在变成 AI 能力的限速器。** Mollick 描述的三千人干事、百倍于从前，和 OpenAI/Anthropic 高管各自喊减速，其实是同一枚硬币：能力曲线在陡峭上升，而组织的学习曲线、社会的立法曲线都平缓得多。中间的摩擦会以「两个三人团队打出十人团队产出，却触发全公司政治斗争」的方式落地。值得追问的是：如果 AI 让单人产出提升 10 倍，那么「管理层级」的价值函数会变成什么样？谁先设计出适合「超级小团队」的绩效、预算与法务流程？

**「AI 用量」正在变成一种可被买卖、被审计、被定价的资源。** 从 Lenny 的额度周进度工具，到 Gemini/Anthropic 的涨价与限额传闻，到 OpenRouter 的按 token 供应商榜，AI 订阅与 API 正在快速「话费化」。这个品类还没出现标准化的「用量优化器」——跨供应商比价、自动路由、预算告警、按团队分账。它不需要模型能力强，只需要把计价规则读得比客户更细。这类产品很可能先在小团队里长出来。
