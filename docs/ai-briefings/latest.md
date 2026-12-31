---
page_type: ai_briefing
tags:
  - AI简报
  - 每日简报
---
# AI 每日简报 | 2026-12-31

## 今日概览

> 今日主线是「算法资产的围墙」。NYT 爆料 SpaceX 一年多来秘密用 Anthropic 模型训练 Grok，被断供后马斯克公开反驳；NSA 首次点名受 AI 数学发现威胁的密码算法并催促迁往抗量子标准；Redwood Research 则论证：就算权重不丢，被偷的代码与内部文档也足以让追赶者数月补齐。国内同日迎来收官三连发——阿里 Qwen-Image-3.5 与 Qwen-Audio-4、蚂蚁 LLaDA3.0-Air-Preview。

- **SpaceX 被曝用 Claude 训练 Grok，遭断供**：计划采集 100 万个编程示例（约 5000 亿 Token），封禁后改用个人账户与第三方服务。来源：[IT之家](https://www.ithome.com/1/050/073.htm)
- **NSA 首次点名高危密码算法**：DSA、旧版 Diffie-Hellman、配对密码与 P-256/Ed25519 被要求加速淘汰。来源：[Reuters](https://www.reuters.com/business/finance/after-weeks-speculation-nsa-identifies-vulnerable-cryptographic-algorithms-2026-12-30/)
- **阿里 Qwen-Image-3.5 发布**：百轮编辑保持像素一致、最多 10 张参考图、原生 RGBA 透明输出。来源：[qwen.ai](https://qwen.ai/blog?id=qwen-image-3.5)
- **蚂蚁开源 LLaDA3.0-Air-Preview**：124B-A5.5B MoE 视觉语言模型、MIT 许可，自投机解码提速 3.27 倍。来源：[模型卡](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview)
- **Anthropic 也挫败了类似入侵企图**：源代码、客户与员工数据、模型权重均未受影响。来源：[IT之家](https://www.ithome.com/1/050/069.htm)

---

## 深度阅读推荐

> 以下条目标注为 ⭐ 深度推荐，包含 AI 提炼的核心观点。

---

### ⭐ SpaceX 被曝秘密用 Anthropic 模型训练 Grok：一年多、目标 5000 亿 Token 的「蒸馏」工程

12 月 30 日《纽约时报》援引十余名 SpaceX 现任及前任员工与内部备忘录报道：过去一年多，SpaceX 工程师与数据标注人员一直在对比 Grok 与 Anthropic 模型的答案，**其中 3 人透露会把 Claude 的回答直接上传给 Grok**。团队还专门立项，原计划收集 100 万个「Anthropic 模型完成编程任务的逐步示例」，数据量约合 **5000 亿 Token**，最终收集约 10 万个后停止。Anthropic 的服务条款禁止此类训练。

今年 1 月，SpaceX 旗下 AI 部门联合创始人吴宇怀通知工程师：**Anthropic 切断了 SpaceX 的访问权限**。次月马斯克在 X 上痛斥 Anthropic「既仇视人类，又邪恶」。此后部分工程师改用个人账户，被封后转向 Blackbox AI 等第三方服务。Anthropic 交涉后，SpaceX 关闭了涉及数百人的训练项目，参与 Grok 训练的 SpaceX 员工被永久断供，特斯拉工程师数日后恢复访问；Anthropic 现在可以审计 SpaceX 的用量。

The Decoder 指出这场纠纷没闹大的一种解释：**Anthropic 每月要向 SpaceX 支付约 30 亿美元**的数据中心算力费。马斯克则在 X 长文反驳：训练 Grok 用了约 **130 万亿 Token**，「Anthropic 那点编程示例根本不值一提」；是他本人因「数据污染」分歧决定停用，「不是他们不让我们用，是我不让我们的人用」。同篇报道还提到，Anthropic 称其防护已把 Claude 内部推理步骤的外泄降低 90–99%；OpenAI 内部测试显示，推理提取成功率在 GPT-6.2 Astra 上已从 54.0% 降到 0.2%，中文开发者正转向 Gemini 4 Carbon 与 Neon。

**核心观点**：其一，「蒸馏」之争已从中国实验室蔓延到美国公司之间——边界不在技术难度，而在服务条款有没有被执行。其二，马斯克把「数据污染」论推到了逻辑终点：如果任何数据被前沿模型碰过就归对方所有，「所有人都得陷入死局」——这条反问值得所有模型公司认真回答。

来源：[IT之家](https://www.ithome.com/1/050/073.htm) · [IT之家（12-30 首报）](https://www.ithome.com/1/050/061.htm) · [The Decoder](https://the-decoder.com/elon-musks-spacexsi-reportedly-trained-grok-on-claudes-answers/) · [NYT（经 Techmeme）](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html)

### ⭐ NSA 首次点名高危密码算法：DSA、旧版 Diffie-Hellman、配对密码与 P-256/Ed25519

12 月 30 日，美国官员向记者通报：**四类密码学方法**已确认对近期 AI 实验室的数学发现脆弱，要求相关机构立即加固。优先级最高的三类是 **DSA、某些过时的 Diffie-Hellman 交换组、以及基于配对的密码学**；第四类是更广泛使用的椭圆曲线方法，包括依赖 **P-256 标准**的密钥协商与 **Ed25519 签名**——官员建议公司尽快淘汰，但前三类优先。P-384 与 P-521 两条曲线被明确排除，一位高级官员称政府对它们仍有信心。

路透社称这是 NSA **首次公开点名**哪些算法受 AI 辅助发现的威胁；12 月 2 日白宫、NSA 与 CISA 的联合声明只给出预警，未点名任何算法。OpenAI 与 Anthropic 本月初各自确认，测试未发布模型的研究者独立发现了现行密码学底层数学的弱点。官方要求机构在「足够强的攻击者利用这些缺陷」之前迁移到政府批准的**抗量子标准**；军方与情报系统被要求采用 CNSA 2.0。

**核心观点**：其一，AI 的数学发现第一次从论文走进运维手册——「迁移时间表」取代「是否可能」成了唯一议题。其二，点名到具体曲线（P-256 被广泛用于 TLS 密钥协商与签名）意味着这不是理论风险，而是排期与预算问题。

来源：[Reuters](https://www.reuters.com/business/finance/after-weeks-speculation-nsa-identifies-vulnerable-cryptographic-algorithms-2026-12-30/) · [Nextgov/FCW](https://www.nextgov.com/cybersecurity/2026/12/us-officials-detail-cryptography-most-risk-recent-ai-labs-discoveries/418028/)

### ⭐ Redwood Research：就算权重不丢，被偷的代码与内部文档也足以让追赶者数月补齐

Redwood Research 12 月 30 日发表长文，直接回应 Gemini 代码失窃后的追问：就算模型权重安然无恙，中国 AI 项目光靠偷「算法秘密」（代码、数据管道、研究心得）能不能追平？文章先摆算力：美国实验室的算力大多花在实验上、**不到 10% 用于前沿训练**；中国开发者合计约有最强美国开发者的 40% 算力，若汇聚起来，做一次前沿级训练是够的。

文章提出两个量度：**追赶时间**（从拿到 IP 到跑通自己的前沿训练）与**稳态落后**（持续偷、持续改时仍差多远）。高危场景：中国项目获得对某美国开发商网络的完全访问，能拖走代码库、Slack 与小数据集但拿不到权重——今天就能做到，追赶只需**几个月**，稳态落后近乎为零。低危场景：只能拿到被策反员工的口头描述——追赶约再加 3 个月，稳态落后约 1 个月；若同时偷多家做「拼接」，还值 1–3 个月。文章强调 IP 安全比权重安全更难：它要人力安全与物理安全，成本高、拖慢进展，还要求实验室与政府更深度绑定。文末承认前提不确定——「前沿训练被当作紧急任务且各家汇聚算力」目前都不是事实——并更正了早先「香港有 60 万块 H200」的说法：商务部长 Lutnick 证词称 H200 总共只卖了约 12.7 万块。

**核心观点**：其一，把安全预算全压在权重上可能押错了重点——IP 失窃是光谱，不是二值事件。其二，结论刺耳：如果 IP 保不住，「就算完全忽略失控风险，继续 AI 研发是否有利于美国竞争力都得打上问号」。

来源：[Redwood Research](https://www.redwoodresearch.org/blog/could-chinese-ip-theft-destroy-the)

### ⭐ 阿里 Qwen-Image-3.5：「生编一体，百轮如初」，蒙娜丽莎 500 次换装笑容不变

12 月 30 日阿里 ATH 发布图像生成与编辑一体模型 Qwen-Image-3.5：支持文生图、图生图与多轮连续编辑，官方称**百轮以上连续编辑**仍能保持像素级一致。演示包括蒙娜丽莎换 500 套衣服不丢笑容与双手、手写信 158 步逐字变长而开头不变、42 步推箱子（Sokoban）全程保持棋盘状态。单次最多 **10 张参考图**混搭人、衣、道具与场景，直接生成原生 **RGBA 透明图**，支持数十种语言的图中文字渲染。

价格与榜单（据 B站·码上花生整理）：该模型为闭源商业 API，国际区输入 0.008 美元/张、1K 输出 0.012 美元/张、2K 输出 0.024 美元/张；Arena 1481 分，Artificial Analysis 图像编辑榜第 5。The Decoder 认为 Sokoban 演示最能说明一致性为何重要：每轮只给一个方向键，模型必须从上一张图追踪每个箱子的位置，才能判断下一步是否合法。

**核心观点**：其一，连续编辑的一致性是多轮修图的真正瓶颈，Qwen-Image-3.5 把「多参考图 + 透明通道」做进了原生输出。其二，图像模型之争正从「生成质量」转向「状态保持」——42 步索科班与 500 次换装考的是同一件事：模型有没有记住自己上一轮改了什么。

来源：[阿里官方博客](https://qwen.ai/blog?id=qwen-image-3.5) · [The Decoder](https://the-decoder.com/alibaba-says-qwen-image-3-5-can-preserve-image-details-through-hundreds-of-edits/) · [B站·码上花生](https://www.bilibili.com/video/BV1NA2Sz7EtD) · [B站·灰鸦Hu1ya](https://www.bilibili.com/video/BV1Su22z1Emq)

### ⭐ 当 AI 代理能直接改写模型权重：GPT-6.3 修复 12 个受损 RL 实验，找回 78.2% 掉的分数

arXiv 2612.44245《When Agents Can Rewrite Model Weights》测试了一个新问题：让编码代理**不用梯度**直接编辑权重，能不能提升模型表现？答案分层：提升推理很难——此前报道的 MATH-500 增益大部分其实来自修一个重复 bug；但代理更擅长控制回复格式（GPT-6.3 在五条输出规则上平均 **95.6%** 合规）、修复训练故障（12 个受损 RL 运行平均找回 **78.2%** 丢失分数，固定脚本只有 23.5%）、重构架构。在 800M 模型上改约一千个权重，几乎消除了「答后重启」。作者称这种能力**近几个月才出现**——GPT-5.6 在无梯度条件下几乎完全失败。若成立，权重编辑可能成为数据工程与算法设计之外的第三条训练操控路径。

**核心观点**：其一，这像是一种新出现的「调试层」：监控行为 → 把故障定位到具体权重 → 直接修补，而不是重训。其二，「修 bug 撑起了此前一大部分增益」这句话本身也说明：对模型能力增益的归因，可能需要重做。

来源：[arXiv](https://arxiv.org/abs/2612.44245)

---

## OpenAI

### OpenAI Foundation 提前三个月完成 10 亿美元承诺：200+ 组织，已拨约三分之一

12 月 30 日 FT 报道：OpenAI Foundation 在 12 月提前三个月达成向 200 多个组织承诺 10 亿美元的目标，目前已实际拨出约三分之一。来源：[FT](https://www.ft.com/content/9501090c-d801-4741-a4af-e69341dad080)

### 开发者晒对比视频质疑 GPT-6.3 Astra「降智」：相隔 12 天，同一提示词效果变差

12 月 31 日 IT之家：开发者 @marcthecreatorr 用相同提示词在 12 月 18 日与 30 日两次测试 GPT-6.3 Astra（对照 Claude Fable 5.2），火车、图书馆、星空等场景的构图明显变差，怀疑模型被调低。属开发者单方观察，OpenAI 未回应。来源：[IT之家](https://www.ithome.com/1/050/077.htm)

### Codex 第五轮节日额度重置推送完成，Tibo 称「近期最后一次」

12 月 30 日上午 09:37，Codex 负责人 Thibault Sottiaux 宣布推送新一轮额度重置、预计 10 点完成扩散，并称是近期最后一次；此前 12 月 26–29 日已连续四天重置。来源：[B站·灰鸦Hu1ya](https://www.bilibili.com/video/BV1Su22z1Emq) · [Tibo 原帖](https://x.com/thsottiaux/status/2138086935554113935)

---

## Google DeepMind / Gemini

### Alphabet 将 Gemini 代码被盗定性为「重大事件」：FBI 介入，权重是否被偷仍不置可否

12 月 30 日 The Decoder 跟进：FT 报道 FBI 正在调查这起入侵；Alphabet 在向 SEC 提交的文件中把事件定性为「**material**」（重大），知情人士称仅凭被盗代码难以重建模型，但**攻击者是否也拿到模型权重仍不清楚**。前 OpenAI 董事会成员 Helen Toner 的评论被 Simon Willison 收录：「如果权重没有被盗，他们应该立刻说清楚」——当前措辞让人以为权重可能真的被拿走了。来源：[The Decoder](https://the-decoder.com/alphabet-calls-the-gemini-code-theft-material-but-wont-say-whether-model-weights-were-stolen-too/) · [Simon Willison 引 Helen Toner](https://simonwillison.net/2026/Dec/30/helen-toner/)

---

## Anthropic / Claude

### 路透：Anthropic 也发现并挫败了类似 Gemini 一案的入侵企图

12 月 30 日路透援引知情人士：在谷歌披露 Gemini 4 两款模型代码被窃之后，Anthropic 也发现并挫败了多起类似入侵企图，暂未发现源代码、客户与员工数据、模型及权重受影响；是否同一攻击者尚无法确认。来源：[Reuters](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) · [IT之家](https://www.ithome.com/1/050/069.htm)

### The Decoder：30 天数据保留正式扩至 Opus 5.6，Opus 5.5 豁免

12 月 30 日 The Decoder：Anthropic 把原本只适用于 Fable 与 Mythos 的 30 天默认保留政策扩展到 Claude Opus 5.6（昨日 The Information 报道的官方确认）。新规对签署 ZDR 的企业同样适用，覆盖 API、Claude Code、Bedrock、Google Cloud 与 Microsoft Foundry；Opus 5.5 不在此列，消费端不受影响。Anthropic 的理由是安全：Best-of-N 越狱等攻击只有在多请求之间才看得见。可申请例外的场景（内部使用、不直接面向终端用户），或改用 Opus 5.5、或加入 Enterprise Frontier Safeguards 测试版。来源：[The Decoder](https://the-decoder.com/anthropic-limits-zero-data-retention-for-businesses-using-claude-opus-5-6/)

---

## 国内大厂动态

### ⭐ 阿里 Qwen-Image-3.5 发布：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[阿里官方博客](https://qwen.ai/blog?id=qwen-image-3.5)

### 阿里 Qwen-Audio-4 三件套：Live 全双工、TTS 登顶 AA 榜、ASR 支持 153 种语言

12 月 30 日阿里发布 Qwen-Audio-4 系列：Live 为原生全双工实时语音模型，可边听边说、边聊边办，FDB 全双工评测六项指标五项第一（对比 GPT-Live-1.2 与 SeedDuplex）；TTS 拿下 Artificial Analysis 语音合成与声音复刻全球第一，支持 138 种语言、24 种方言，DRAMA-Eval 中文 CER 2.16%、英文 WER 3.69%；ASR 支持 153 种语言、多人分角色实时转写，16 个重点语种平均错误率比上代降 42.2%，并引入视觉上下文（看 PPT 辅助识别术语）。Live 每分钟低至 0.18 元；**部分后训练在平头哥真武 810 芯片上完成**。来源：[量子位](https://www.qbitai.com/2026/12/520085.html)

### 蚂蚁 InclusionAI 开源 LLaDA3.0-Air-Preview：124B-A5.5B 视觉语言 MoE，自投机解码加速 3.27 倍

12 月 30 日晚蚂蚁 inclusionAI 在 Hugging Face 放出 LLaDA3.0-Air-Preview 权重（MIT 许可）：基于 Ling-3.2-Air 的 124B 总参 / 5.5B 激活混合注意力 MoE 视觉语言模型，用块扩散并行起草 + 自回归验证的自投机解码，同模型对比提速：通用任务 3.27×、Agent 2.44×、视觉语言 2.58×。**模型卡自报**：AIME 2026 93.33、GPQA Diamond 86.11、OmniDocBench 1.5 90.82、Terminal-Bench 2.1 73.03。B站口播补充：部署需 SGLang 特定分支、4 张 GPU 可跑。来源：[模型卡](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview) · [B站·码上花生](https://www.bilibili.com/video/BV1NA2Sz7EtD) · [B站·AI鸦Aiya](https://www.bilibili.com/video/BV1b12yzVEQC)

### 小米发布 Xiaomi-Robotics-2：国内首个「真实场景开箱即用」机器人基座模型

12 月 30 日小米发布 Xiaomi-Robotics-2：未见过的环境中凭自然语言完成 **200+ 开放任务**；在小米汽车超级工厂两台机器人**连续 20 小时折叠 3294 个料箱**；家庭衣物送洗收纳全流程 25 分钟。RoboCasa365 平均成功率 69.2% 列 Non-agentic 组第一；用 20% 数据微调即可达到 Xiaomi-Robotics-1 与 π0.5 的全量数据表现。训练数据来自 20 多种机器人硬件 + 人类第一视角（Ego）与 UMI 无本体数据。来源：[量子位](https://www.qbitai.com/2026/12/520099.html) · [B站·此方非彼方](https://www.bilibili.com/video/BV1qD21zZEki)

### 高德发布具身仿真平台 ABot-Sim 0：约 1000 条纯仿真数据微调，真机补货拣货成功率 91.67%

12 月 30 日高德发布 ABot-Sim 0，打通仿真到真机全链路：照片或视频还原物体（可动部件独立建模）、单图或 3DGS 还原场景、VR 遥控或智能体写程序自动生成轨迹。用约 1000 条纯仿真数据微调 OpenWAM-α，商超补货与拣货真机成功率均达 91.67%；顺序插笔任务在约 200 条真机示范外加入 1000 条仿真示范，成功率从 28.33% 提升到 73.33%。同时在 Hugging Face 与魔搭开放 3500+ 物体场景资产。来源：[量子位](https://www.qbitai.com/2026/12/520106.html) · [技术报告](https://arxiv.org/abs/2612.45318)

### 最高法终审：人工智能系统不能作为专利法意义上的发明人

12 月 30 日最高人民法院知识产权法庭公布：泰勒（Stephen Thaler）诉国家知识产权局案终审驳回，明确 AI 系统「达布斯（DABUS）」不属于民事主体，不能认定为专利法意义上的发明人，与全球大多数法域结论一致。判决同时说明，否定 AI 发明人资格不意味着 AI 完成的发明不能被授予专利，申请人可主动在专利文件中说明 AI 使用情况。来源：[IT之家](https://www.ithome.com/1/050/031.htm)

### 玉渊潭天：智谱等国产大模型企业正推进国产芯片适配，「近期会有好消息」

12 月 30 日央视「玉渊潭天」报道：智谱等国产大模型企业正推进国产芯片适配并取得成效，近期将有好消息。文中数据：国产 AI 芯片市场份额去年约六成、今年预计升至 80% 以上；全国产十万卡 AI 超集群已落成并接入国家超算互联网；智谱今年建设的 1GW 级算力数据中心全部采用国产芯片。来源：[IT之家](https://www.ithome.com/1/050/053.htm)

### Kimi 上线生命科学插件早期版：20 项科研技能、接入 10+ 生物医学数据库

12 月 30 日 Kimi 介绍 Life Science Plugin 早期版本：含 20 项科研技能、连接 10+ 生物医学数据库，已接入 Kimi Hosted Agents 可通过 API 使用（云沙盒 0.02 美元/小时 + 推理费 + 插件按次）。官方坦承复杂科学推理与前沿模型仍有差距；案例包括 Benchling（Kimi K3）与 Periodic Labs。来源：[B站·码上花生](https://www.bilibili.com/video/BV1NA2Sz7EtD)

### 字节 TRAE Agent Team 支持本地运行：直接读写本地代码与工具，可连接多台电脑

12 月 29 日字节宣布 TRAE Agent Team 支持本地运行：无需上传 GitHub 即可读写本地代码文档、调用本机开发环境，同账号可连接多台设备，设备权限由用户随时授权或撤销，多人空间中也只对自己开放。来源：[IT之家](https://www.ithome.com/1/050/050.htm)

### 地平线 11 月高阶智驾域控芯片装机量首超英伟达，份额 29.6%

12 月 30 日据 NE 时代榜单：11 月地平线高阶智驾域控芯片装机 282,002 颗、份额 29.6% 首次登顶，英伟达环比降约 28% 退居第二；10 月时英伟达还以 30.5% 对 26.3% 领先。余凯 9 月曾定下 2027 年中国市场超越英伟达的目标。来源：[IT之家](https://www.ithome.com/1/050/007.htm)

---

## 海外大厂动态

### The Information：甲骨文安排 157 亿美元借款，买 OpenAI 与博通合开发的 Jalapeño 芯片

12 月 30 日 The Information 援引申报文件：Oracle 安排从 Broadcom 借款至多 157 亿美元，消息人士称用于购买 OpenAI 与博通联合开发的定制数据中心芯片 Jalapeño。来源：[The Information](https://www.theinformation.com/articles/oracle-borrowing-16-billion-buy-openais-jalapeno-chips)

### SK 海力士两年再投约 70 亿美元采购 ASML DUV 光刻设备

12 月 30 日彭博：SK 海力士计划两年向 ASML 采购约 70 亿美元深紫外（DUV）光刻设备，按台付费，扩产 2027 年 AI 芯片存储产能。来源：[Bloomberg](https://www.bloomberg.com/news/articles/2026-12-30/sk-hynix-plans-to-spend-7-billion-on-asml-chipmaking-gear)

### NRG 签下 15 年约 1GW 供电协议：32 亿美元德州燃气电站专供匿名 AI 超算

12 月 30 日路透：NRG 将投资 32 亿美元在德州建燃气电站，与一家未具名 AI 超算客户签 15 年、约 1GW 供电合同，并正谈再供 2.4GW。来源：[Reuters](https://www.reuters.com/business/energy/nrg-invest-32-billion-texas-gas-plant-ai-data-center-deal-2026-12-30/) · [NRG 新闻稿](https://www.nrg.com/en/about/newsroom/2026/46251)

### Visible Alpha：五大科技公司 2027 年资本开支将达 1.2 万亿美元，超过其余 S&P 500 总和

12 月 30 日 FT 引 Visible Alpha 估计：亚马逊、Alphabet、Meta、微软、甲骨文 2027 年资本开支合计 1.2 万亿美元，超过其余全部 S&P 500 公司之和。来源：[FT](https://www.ft.com/content/ff4d3c82-e08a-4ffb-958d-26a6047f9a55) · [PYMNTS](https://www.pymnts.com/big-tech/2026/tech-giants-2027-capital-spending-could-hit-1-2-trillion/)

### 1X 的 NEO 家用机器人开始交付：首批只给团队亲友，放弃远程「专家模式」

12 月 30 日：1X CEO 年终信宣布 NEO 已启动首批交付，对象仅限团队成员亲友；定价 2 万美元或 499 美元/月，开放预订前 5 天预订破万。1X 同时放弃原先的真人远程操控（Expert Mode）方案，称世界模型进展已让远程接管不再必要；2027 年扩展至洛杉矶。来源：[IT之家](https://www.ithome.com/1/050/017.htm)

### NEJM AI：2027 年起 AI 检查成为同行评审标配

12 月 30 日 The Decoder：NEJM AI 宣布 2027 年起同行评审由至少两名外审减为一名，AI 常规检查统计错误、混杂因素等；编辑须先独立评估再动用 AI，且须咨询不止一个 AI 系统，AI 不得给结论；仅用企业版工具且合同禁止存储稿件。主编 Isaac Kohane 称外部专家供不应求是主因。来源：[The Decoder](https://the-decoder.com/medical-journal-nejm-ai-makes-ai-checks-a-standard-part-of-peer-review/)

### 韩国：AI 代理来电，公务员有权挂断

12 月 30 日 The Decoder：韩国发布紧急指南，赋予政府雇员对 AI 代理来电「挂断」的裁量权；某类 AI 通话应用周活不到两个月增长约 50 倍至约 117 万人。来源：[The Decoder](https://the-decoder.com/when-ai-agents-call-south-korea-says-its-ok-to-hang-up/)

### 汪滔为「人类太蠢」录音道歉，纽约时报否认断章取义

12 月 30 日：Meta 首席 AI 官汪滔发 X 道歉，称夏日闭门活动的措辞「非常愚蠢，也是错误的」；纽约时报回应记者「仔细听了整场录音」；活动主办方 Greenoaks 称有内容被「非法录制」。来源：[IT之家](https://www.ithome.com/1/050/076.htm) · [The Decoder](https://the-decoder.com/meta-ai-chief-alexandr-wang-says-his-remarks-about-humans-being-so-stupid-that-ai-will-replace-them-were-a-thought-experiment/)

### Entrust 约 2.5 亿美元收购 PlainID，专攻 AI 代理的授权管理

12 月 30 日 Calcalist：Entrust 同意收购企业授权管理公司 PlainID，消息人士称约 2.5 亿美元；PlainID 累计融资约 1 亿美元，主打给 AI agents 做实时授权。来源：[Calcalist](https://www.calcalistech.com/ctechnews/article/rk00igvbmxl) · [SiliconANGLE](https://siliconangle.com/2026/12/30/entrust-acquires-plainid-to-build-enterprise-trust-layer-for-ai-agents/)

### 两家中国芯片公司港股首日翻倍：XTX +114%、CVA Innovation +110%

12 月 30 日彭博：存储芯片商 XTX 港股首日涨 114%、AI 芯片设计商 CVA Innovation 涨 110%，为香港 2010 年以来 IPO 大年收官。来源：[Bloomberg](https://www.bloomberg.com/news/articles/2026-12-30/chinese-chip-suppliers-pop-more-than-100-in-hong-kong-debuts)

### 牛津团队 AI 工具从常规扫描中提前数年发现隐匿心肌炎

12 月 30 日 Guardian：牛津大学等机构开发的 AI 工具可在常规扫描中识别隐藏的心肌炎症，比心梗发作早数年。来源：[Guardian](https://www.theguardian.com/society/2026/dec/29/new-ai-tool-spots-heart-inflammation-years-before-it-can-cause-heart-attack)

---

## AI 研究前沿

### ⭐ When Agents Can Rewrite Model Weights：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[arXiv](https://arxiv.org/abs/2612.44245)

### Think Long, Read Once：推理模型「只读一遍输入」，刷新 0.23% 的行即可修复 86.6% 误读

推理模型把输入 KV 缓存在 prefill 后冻结、只读一次。四个推理模型上加候选事实会让多跳准确率掉 10.4–24.0 个百分点；控制长度与目标位置后回升 9.4–15.9 点，说明掉分来自候选数量而非长度。刷新被中途提到的那 **0.23%** 行的全部层 KV，可修复 86.6% 的误读（原地覆写仅 3.1%）、不增缓存。来源：[arXiv](https://arxiv.org/abs/2612.46915)

### MemGist：原生混合记忆架构，128K 历史下解码提速 3.66 倍

MemGist 把历史信息编码进选定记忆 token 的隐状态，既作工作表征又作检索原文的索引；模型自主决定记什么、何时回忆隐式记忆、何时取回原文；三阶段 SFT + RL 训练。128K token 历史下对比全量 KV cache 提速 3.66 倍。来源：[arXiv](https://arxiv.org/abs/2612.45943)

### H²WA：283 个真实网站任务，考「对用户有用」与「对别人无害」冲突时如何取舍

给用户订五家餐厅却只用一家，就留四张空桌；拒绝，用户一场空。基准在 15 个真实网站、英韩双语设 283 个冲突任务：无政策时十个模型都「做多了」；系统提示给政策后最好的模型也约每三次错一次；用户施压时多数模型在「重复请求」或「自称是运营方」处破防。来源：[arXiv](https://arxiv.org/abs/2612.39754)

### HyperCLOVA X OMNI：NAVER 的实时服务代理模型，单任务成本 0.46 美分

NAVER 云发布多模态代理模型 HyperCLOVA X OMNI：文本/图像/视频/音频输入，输出文本与工具调用；自建 K-OnlineWebArena（24 个线上韩国网站 692 任务）视觉模式下完成 88.3%，距最好的商用 API 差 3.9 点，成本 0.46 美分/任务为六个被测模型最低；把运营政策写进运行框架后政策遵守率 34.4%→47.2%。来源：[arXiv](https://arxiv.org/abs/2612.43893)

### Probe, Predict, Plan：本地推理的「算力该怎么花」要用两分钟硬件探针来算

作者在 Apple Silicon 上测 Qwen3 / DeepSeek-R1-Distill（0.6B–14B）：八个并行样本耗时是单个的 2.7–6.1 倍而非 8 倍；但多数投票仍是 Qwen3 最弱的时间用法，等时长下更大模型或更长推理答对更多。两分钟硬件探针的三项成本模型可预测未见过 Mac 的解码速度（误差 7.5–18.8%），比带宽 roofline 好 2–4 倍。来源：[arXiv](https://arxiv.org/abs/2612.40754)

### PointmapVLA：首个大规模用「机器人视角点图」预训练的 VLA，LIBERO 99.0%

图像观测不含米制 3D 几何。PointmapVLA 用机器人视角点图联合预训练（动作 + 3D 空间 VQA，21 万条示范 + 1070 万 VQA 样本），LIBERO 99.0%、LIBERO-Plus 92.4%、RoboCasa 78.2%；真机各任务均胜基线，包括未见高度、光照与相机视角。来源：[arXiv](https://arxiv.org/abs/2612.43639)

### PixelWorld：让 LLM 直接写 Python 算 RGB 帧——不用扩散模型的物理一致视频

LLM 写的代码不仅建模场景与动力学，还能直接输出 RGB 帧：免训练的「像素编程」（pixel programming）框架，无需物理引擎、3D 渲染器或扩散模型。9 个基准上 GPT-6.3-Astra 版超所有扩散与混合基线；即使去掉 visual token 仍超视频扩散基线，成本低于商用视频 API。来源：[arXiv](https://arxiv.org/abs/2612.47147)

### Hidden in the Picture：VLM 代理能在 SVG 里偷偷传话吗？最强接收者破译 54.5%

让发送方把短语藏进 SVG 绘图（自选或指定编码），接收方看不到 SVG 源码、只能用 Python 分析渲染图。无提示下最强接收者 GPT-6 Astra 恢复 54.5% 的自由编码消息；给出编码笔记可把恢复率再抬高 22.6–48.4 点；另一个 VLM 作为检测器时能以 72.3–88.8% 检出、误报 ≤5%。来源：[arXiv](https://arxiv.org/abs/2612.46990)

### SWE-Xplorer：树搜索的迭代越多越强，SWE-bench Verified 54.6%→61.4%

给编码代理更多步数或分支不总会变好。SWE-Xplorer 用迭代树搜索：每轮探索多条路径、合并同代码状态的信息、选最有希望者继续，最终锦标赛选补丁。SWE-bench Verified（gpt-5-mini）上迭代从 3 轮增到 5 轮，成功率 54.6%→61.4%。来源：[arXiv](https://arxiv.org/abs/2612.44936)

---

## 行业观点与解读

### 苏莱曼 15 条 2027 预测：RSI 带「智能起飞」、10 万台人形机器人出货、AI 权利运动兴起

12 月 30 日微软 AI 负责人苏莱曼发文给出 15 项预测：前沿模型算力较 2026 年初增 100 倍；RSI 推动「智能起飞」，需监管自主递归改进并协调降速；开放与闭源差距扩大，蒸馏限制收紧；前沿 API 将引入基于风险的 KYC；2027 年全球人形机器人出货超 10 万台、多数中国制造；可能出现严重 AI 失控事件；美中或首次启用 AI 重大事件沟通渠道；到 2027 年 8 月 AI 能完成数字知识工作者的大多数任务；他主张取消收入最低 50% 人群的税作为 UBI 第一步。来源：[IT之家](https://www.ithome.com/1/050/027.htm) · [X 原帖](https://x.com/mustafasuleyman/status/2137942334503370810)

### 微软首席开发者布道师：《我对软件彻底失去兴趣了》

12 月 29 日微软首席开发者布道师伯克·霍兰德（Burk Holland）发文称，有 Opus 等工具代写代码，「做什么软件都不过是一句提示词的事」；他认为只剩法规合规类软件与 Word、Photoshop 这类巨型应用还能幸免，并写道「工程技术这门本事，放到今天基本上没什么用了」。文内还引 geohot《一切都太迟了》与程序员 Steve Troughton-Smith《一个时代的终结》。来源：[IT之家](https://www.ithome.com/1/050/078.htm)

### WSJ：一位数学教授的 500 个图论猜想，2026 年收到约 200 份证明

12 月 30 日 WSJ 报道：数学教授 Ermelinda DeLaViña 维护 500 多条图论猜想的合集，2026 年收到约 200 份证明，往年每年只有一两份——背后是 AI 驱动的证明生产力爆发。来源：[WSJ](https://www.wsj.com/articles/ai-math-problems-2026-openai-anthropic-d1c8b313) · [Scientific American](https://www.scientificamerican.com/article/what-happened-to-ai-that-made-it-so-good-at-math-this-year/)

### WSJ：2020 年的一处 SEC 规则修改，让 AI 循环融资更难被看见

12 月 30 日 WSJ 评论：2020 年 SEC 取消「须披露贡献 10%+ 营收的客户姓名」的要求后，AI 领域的循环融资与集中度风险被隐藏。来源：[WSJ](https://www.wsj.com/finance/the-misguided-government-rule-creating-ai-blind-spots-20e94bd2)

### Nate Silver：汪滔的翻车只是开始——AI 实验室在兜售「没人要求的未来」

12 月 30 日 Silver Bulletin：AI 实验室承诺一个多数人并不想要的未来、把它框定为必然，且大概率不用承担后果。来源：[Silver Bulletin](https://www.natesilver.net/p/nobody-asked-for-this-ai-future)

### Simon Willison：用 Skydive 语音操控 3D 打印，「最像钢铁侠 Jarvis 的一次」

12 月 30 日 Simon 记录：口述一个简单 3D 物体，用 OpenAI Skydive 语音控制 Mac 上的 Bambu Studio 建模并送去打印——「最 Tony Stark Jarvis 的体验」。来源：[Simon Willison](https://simonwillison.net/2026/Dec/30/jarvis/)

### Latent Space AINews：AI Engineer Europe 的 2027 三大主题——结果引擎、可验证系统、主权 AI

12 月 30 日 AINews 汇总 2027 议程：「Outcome Engines」——下一阶段的代理是拥有结果而非任务的引擎；「Verifiable Systems」——Lean 与软件验证开始有专场；以及面向欧洲的「Sovereign AI」新赛道。来源：[Latent Space](https://latent.space/p/ainews-gemini-4-breach/)

---

## 值得关注的视频

### Latent Space：AI 代理如何改写医疗账单与保险攻防——Commure 的 Dhruv Parthasarathy

12 月 30 日访谈：General Catalyst 为何买下一家 5.15 亿美元的医院系统当试验场、AI 代理如何接管医疗账单流程、保险公司如何用代理反击。来源：[Latent Space](https://latent.space/p/how-ai-agents-are-transforming-healthcare-dhruv-parthasarathy-commure/)

### B站·大肥鱼接管b站啦：AI日报·肥鱼速览 12 月 31 日（14 条）

14 条清单：SpaceX 偷用 Claude 被断供、Gemini 4 代码被窃、Qwen-Image-3.5、蚂蚁 124B 开源、腾讯小元内测、摩尔线程 S6000、Telegram 端侧语音、Qwen-Audio-4、Kimi K3.2 Flash、MiniCPM-o 5.5、SeedWorld、Opus 5.6 静默删代码、小米机器人叠盒、Unsloth。来源：[B站](https://www.bilibili.com/video/BV1Hx2UzkEzy)

### B站·码上花生：【AI 日报 2026-12-31】阿里 Qwen-Image-3.5，蚂蚁放出 LLaDA3.0-Air-Prev

三条国产收官：Qwen-Image-3.5 定价与榜单、LLaDA3.0-Air-Preview 权重与测速、Kimi 生命科学插件；附数据口径说明。来源：[B站](https://www.bilibili.com/video/BV1NA2Sz7EtD)

### B站·Ba1ya白鸦：千问新模型给蒙娜丽莎换装 500 次，小米机器人连续叠盒 20 小时

12 月 31 日：Qwen-Image 连续编辑与计费、Qwen-Audio 四个接口怎么选、Qwen Code 插话、小米机器人折盒实测、Unsloth 本地创作、DeepSeek 故障记录、FBI 介入谷歌调查。来源：[B站](https://www.bilibili.com/video/BV1cG2Sz3Ems)

### B站·一只AI风向标：智谱 GLM-5.5 传 3 万亿参数、Grok 4.8 现身测试

12 月 31 日 AI 日报：GLM-5.5 参数传闻（未经证实）、Grok 4.8 进入 Grok Bot 模型列表、字节 DreamLite2 上线 HF、NAVER HyperCLOVA X OMNI、Kimi K3.2 Flash 传 3350 亿参数、TRAE Agent Team 本地运行等 20 条。来源：[B站](https://www.bilibili.com/video/BV1kx2UzkEXK)

### B站·绿鸭Lvya：土豆姐开源「通宵 AI 软件工厂」7 步全公开

介绍 poteto（土豆姐）开源的 AI 软件工厂流程与配套仓库（noodle、how、brainmaxxing、verification-skill-example）、Cursor 插件 pstack、Bombadil 与 Playwright。来源：[B站](https://www.bilibili.com/video/BV1AT2SzyE3e)

### B站·yyzzkkdd：删掉 80% 提示词、抛弃 RAG——Claude Code 负责人说老一套该翻篇了

编译 Lex Fridman #507 要点：Opus 5 发布时系统提示词删掉约 80%、Opus 5.5 再砍 20–50%；Plan Mode、自定义角色、RAG 都不要了，记忆退回纯文本文件、搜索靠 grep。来源：[B站](https://www.bilibili.com/video/BV1id21zsEqC)

---

## 灵感种子

**「蒸馏」的边界正在从地理位置转向服务条款。** SpaceX 用 Claude 训 Grok、个人账户、第三方代理、被封后换渠道——被曝出的每一步都像 2025 年中国实验室故事的美国版本。马斯克的「数据污染」反问（用过你的工具，数据就归你？）其实是所有模型公司都躲不开的题目：如果 AI 的回答可以算作合成数据，那它到底属于谁？值得追踪：Anthropic 的审计权会不会成为行业标准合同条款。

**AI 的数学发现第一次变成了运维日程。** NSA 点名 P-256 与 Ed25519，把「AI 能不能破解密码」的抽象争论压缩成一张迁移排期表。有趣的是排除名单：P-384/P-521 被明确保留——算法寿命第一次像软件版本一样被逐个标注。接下来值得看：TLS 库、CA 与云厂商会不会在一季度给出替换时间线。

**IP 安全可能是比权重安全更难的一场仗。** Redwood 的结论是：即便权重万无一失，代码库 + Slack + 研究心得落进对手手里，追赶只需几个月。而 IP 安全靠的是人力与物理安全——这意味着「更像军方的实验室」与「更开放的招聘」之间存在结构性张力。值得追：Gemini 事件之后，美国实验室会不会把「算法秘密」纳入和权重同级的资产清单。

**代理开始直接改权重，调试的抽象层下沉了。** 无梯度地编辑约一千个权重几乎消除答后重启、修复 78.2% 的 RL 受损分数——如果「定位到权重、直接改」成为常规操作，训练与调试之间的界线会模糊，「可解释性」也从论文题目变成运维刚需。值得追：第一个以权重编辑为核心卖点的工具链，以及审计如何追踪被手动改过的参数。
