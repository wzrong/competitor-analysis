---
page_type: ai_briefing
tags:
  - AI简报
  - 每日简报
---
# AI 每日简报 | 2026-12-02

## 今日概览

> 今天的主线是「开源权重」。亚马逊在 re:Invent 端出 1.1T 参数的 Ergo，DeepSeek 把生产推理栈开源到华为昇腾，英伟达预告 Nemotron 4 并给智能体发「安全带」。闭源一侧最响的消息来自账本：FT 报道 OpenAI 的 200 亿美元融资遇阻，单季经营亏损约 135 亿美元。

- **亚马逊发布 Ergo**：1.1T 参数开放权重模型，编码基准超过 Opus 5.5 与 GPT-6 Astra，许可证给「模型即服务」年营收超 2000 万美元的经销商设了门槛。来源：[WIRED](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/) · [The Decoder](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/)
- **DeepSeek 开源昇腾推理代码**：DeepInfer 公开 V4.1-Flash 在昇腾 950DT 上的生产级离线推理实现，据转引实测首字延迟中位数 277 毫秒。来源：[GitHub](https://github.com/deepseek-ai/DeepInfer) · [IT之家](https://www.ithome.com/1/035/397.htm)
- **OpenAI 融资遇阻**：FT 称 200 亿美元轮次在 1.25 万亿美元估值上难谈，目标已从 300 亿下调；上季经营亏损约 135 亿美元。来源：[The Decoder](https://the-decoder.com/openai-struggles-to-close-20-billion-funding-round-as-investors-balk-at-its-valuation-and-13-5-billion-loss/) · [IT之家](https://www.ithome.com/1/035/395.htm)
- **英伟达 GTC 三件套**：Nemotron 4 主攻 Coding 与 Agent、OpenShell 智能体安全运行时免费授权、Kyber Galaxy 太空数据中心 2027 年随 SpaceX 发射。来源：[CNBC](https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html) · [The Verge](https://www.theverge.com/tech/1047999/spacex-nvidia-gpus-ai-data-centers-space)
- **英国 AISI 最难关卡被攻破**：GPT-6 Astra 与 GPT-6.2 Astra 在没有预设攻击路径的 Zero Energy 靶场中每次完整运行都成功。来源：[AISI](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)

---

## 深度阅读推荐

> 以下条目标注为 ⭐ 深度推荐，包含 AI 提炼的核心观点。

### ⭐ 亚马逊 Ergo：美国开源权重第一次正面叫板 Kimi

12 月 1 日 re:Invent 第四天，亚马逊发布首个开放权重旗舰 Ergo：**1.1 万亿总参数、每 token 激活 550 亿、100 万 token 上下文**，专攻软件工程与 Agent 任务。权重可下载，BF16、MXFP8、MXFP4 齐全，SGLang、vLLM 都能跑，也能接进 Claude Code、Codex、OpenCode 与亚马逊自家 Kiro。

成绩单是这条新闻的核心。亚马逊自测 DeepSWE 74.2%、AutomationBench-AA 70.0，领先 Opus 5.5（71.3）与 GPT-6 Astra（71.2），仅次于 Kimi K3.1 Pro；内部 SWE 基准单任务平均 14.3 分钟、成本 1.41 美元，比 Kimi K3.1 Pro 快 50%、便宜约一成。Artificial Analysis 智能指数给 **38 分**，为美国开放权重最高，但完成任务平均消耗约 13.9 万输出 token，是 GPT-6.1 Terra 的十倍多。Bedrock 上 400+ tok/s、$1/$3；Turbo 预览用上 Trainium3SR，可达 2,200 tok/s。

许可证值得单独读：商业使用、微调、再分发都免费，但「模型即服务」类业务——把 Ergo 或其修改版做成 API 或托管服务出售——若运营方及关联方连续 12 个月合计营收超过 **2000 万美元**，需另签书面协议。这不是开源代码许可，是带着天花板的开源权重许可。

**核心观点**：两件事同时成立——美国第一次拿出与 Kimi 同一梯队的开放权重模型，且速度与价格按自家芯片打；但「2000 万美元需另签」说明大厂要的是生态位，不是把模型商品化权让出去。对做 Agent 产品的团队，这意味着可以低成本拿到接近闭源前沿的底座，但要算两笔账：一是 13.9 万 token 的推理消耗，二是如果自己做托管，哪天会撞上许可门槛。

来源：[Amazon](https://www.aboutamazon.com/amazon-ergo) · [WIRED](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/) · [The Decoder](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/) · [AINews](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/)

### ⭐ OpenAI 的融资困局：收入在涨，亏损涨得更快

FT 报道，OpenAI 在推进一轮 **200 亿美元融资**，估值 **1.25 万亿美元**，投资者对其估值与资本需求态度谨慎，截止日已延后。此前目标是 300 亿美元、估值不低于 1.4 万亿，因需求疲软下调。报道的对照项是 Anthropic——刚完成史上最大 AI IPO、募资超 1000 亿美元。

账本数字更能说明问题。**第三季度经营亏损约 135 亿美元**（含股权激励），Anthropic 同期为 5.67 亿美元。The Information 另称 OpenAI 今年现金消耗预计达 **450 亿美元**，比 2 月预测的 250 亿高 80%，2027 年还要再烧约 400 亿。同期公司告诉投资者 2026 年营收 350 亿美元、2027 年 1050 亿；第三季度营收约 100 亿，第四季度预计接近 130 亿。此前披露的算力协议到 2030 年总成本约 **7500 亿美元**。

**核心观点**：增长率仍在——年化收入环比增长超过 70%，周活 12 亿、付费用户近 1 亿——但亏损的量级让「估值靠叙事」变成「估值靠验证」。对行业的影响很直接：OpenAI 既是算力采购方（7500 亿美元承诺）又是下游定价锚，一旦融资节奏放缓，整个 AI 基建的现金流预期都要重估。另一层是两条曲线的分化：同样激进扩张，单季亏损差两个数量级，营业杠杆正在成为实验室之间新的分水岭。

来源：[The Decoder](https://the-decoder.com/openai-struggles-to-close-20-billion-funding-round-as-investors-balk-at-its-valuation-and-13-5-billion-loss/) · [IT之家](https://www.ithome.com/1/035/395.htm)

### ⭐ DeepSeek 把生产推理栈开源到昇腾：277 毫秒首字的含金量

12 月 1 日，DeepSeek 开源 **DeepInfer**——支撑其大规模生产服务的推理框架，本次开放的是离线推理核心。README 更新日志写明 11 月 28 日对昇腾 950DT 做了系统性优化：融合注意力、Mega Gate、Mega-MHC、原生 DeepSelect、EPLB 专家重排、KV cache 大页分配等；NVIDIA SM100 侧同步优化 prefill 与 decode。Apache 2.0，早期基于 vLLM 构建，借鉴了 SGLang 与 TensorRT-LLM。

据 AINews 转引知乎前沿的实测口径：平均输入 9.8 万 token，首字延迟中位数 **277 毫秒**，单流 138 tok/s，单卡每小时收入约 118 元人民币；SemiAnalysis 评价「很有竞争力」。昇腾 950 的基准配置是 8 卡 prefill 加 64 卡 decode，SM100 是 4+64，均在同一 scale-up 域内完成。这些数字来自转引而非官方 README，宜作参考口径。

**核心观点**：分量不在代码本身，而在「DeepSeek 的生产推理栈第一次以官方名义和华为芯片绑在一起开源」。国产芯片最强的叙事一直停留在「能跑」，这次给的是「按生产 KPI 跑」——首字、吞吐、单卡收入三个指标齐全，还有可复现的配置。对做国产化推理的团队，这是目前最完整的对照基线；对英伟达，这是昇腾在推理侧从「可替代」走向「可对标」的明确信号。

来源：[GitHub](https://github.com/deepseek-ai/DeepInfer) · [IT之家](https://www.ithome.com/1/035/397.htm) · [B站·劝合](https://www.bilibili.com/video/BV1mb1zzREyn)

### ⭐ 蒸馏误伤：一家客服创业公司被 Claude 无预警断供

weli.dev 创始人 12 月 1 日发长文：他们为电商做客服 Agent，黑五后的退换货高峰是一年中最忙的一周，主力模型 **claude-opus-5-5 突然对所有请求返回「is suspended for this organization」**，没有邮件，没有解释。一周前，其推理服务商的 Trust & Safety 团队曾发信称部分流量「疑似与 Anthropic 使用政策不符」——直白说，像蒸馏，给了 24 小时解释。

他们回复称并不训练任何模型，被标记的是回归测试套件：每次改动上线前，用固定脚本跑多轮客服对话、再用模型打分，这几乎是所有 LLM 应用团队的日常。他们提交了代码、日志与生产记录，提出专用 key、请求元数据等配合识别方案，之后再未收到任何回复，模型直接消失。

**核心观点**：问题的要害不在「谁对谁错」，而在自动化反蒸馏系统加上人工审核空窗的组合——正常的产品质量流程会被判成滥用，而申诉通道没有承诺时限。对所有在 Claude 上做生产应用的团队，这是必须提前设计的风险：评估流量要能和业务流量区分（独立 key、请求标签），供应商侧要问清误判恢复流程与升级路径。蒸馏防御是行业刚需，但缺少可预期的申诉机制，它就成了所有客户的尾部风险。

来源：[weli.dev](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) · [B站·劝合](https://www.bilibili.com/video/BV1mb1zzREyn)

### ⭐ 英伟达 GTC：Nemotron 4、OpenShell 与太空数据中心

华盛顿 GTC 上，**黄仁勋本人缺席**——他当天在国会作证，就与 Alice Huang 的关系表态「我在个人生活中犯了严重错误」，否认知情她是间谍；NYT 同日调查称 Megaspeed 被列入黑名单后仍流出 **8 亿美元以上**英伟达芯片。把舞台交给副总裁们的英伟达，放出的东西一点不少。

三件事最值得看。**Nemotron 4**：新一代开放权重旗舰，主攻 Coding 与 Agent，Super 版 2027 年初发布，随后 Ultra 与 Lightning，官方称 Super 吞吐可达同类模型 5 倍，同时发布首个「决策模型」。

**OpenShell**：向 CNCF 贡献的智能体安全运行时，可自定义智能体权限、控制其能访问哪些资源，被比作智能体的「三点式安全带」，免费授权行业使用，Anthropic 等数百家组织采用，与自托管 Claude Managed Agents 集成。

**Kyber Galaxy**：与 SpaceX 共同设计的太空 AI 服务器，72 块 Rubin GPU 加 36 块 Vera CPU，体积为地面同密度方案的三分之一，靠液冷回路与可展开辐射器在真空中散热，2027 年随 Starmind 星座首发。

市场注脚：Cerebras 宣布与英伟达达成多年合作后股价收涨 **17.29%**；AWS 自称拥有全球最大英伟达 GPU 舰队，计划 2028 年前再加 200 万块、平均每 14 秒装一块。而太空数据中心这条线，The Decoder 注意到贷款方不愿把轨道资产当抵押品。

**核心观点**：英伟达在把「卖卡」升级成「卖三件套」——开源模型守住生态位、智能体安全基础设施绑定企业部署、太空算力打开新叙事。OpenShell 免费送进 CNCF 是最值得注意的一手：当 Agent 权限管理变成行业标准，英伟达就是事实上的规则制定者之一。对企业 Agent 团队，OpenShell 值得现在就看，它可能成为「智能体可审计」的默认底座。

来源：[CNBC·Nemotron 4](https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html) · [IT之家·OpenShell](https://www.ithome.com/1/035/385.htm) · [The Verge·Kyber Galaxy](https://www.theverge.com/tech/1047999/spacex-nvidia-gpus-ai-data-centers-space) · [The Decoder](https://the-decoder.com/nvidia-unveils-kyber-galaxy-to-put-72-rubin-gpus-on-solar-powered-spacex-satellites-while-lenders-balk-at-orbital-collateral/)

### ⭐ 英国 AISI 的 Zero Energy：没有预设后门的靶场被攻破

英国 AI 安全研究院 12 月 1 日发布结果：GPT-6 Astra 与 GPT-6.2 Astra 攻破了 Zero Energy——它与国家网络安全中心共同设计的、迄今最难的网络靶场。与 4 月的 The Last Ones 不同，Zero Energy 有更强的安全控制，而且**没有人为植入的攻击路径**。结果很干脆：两个新模型的每一次完整运行都成功攻破，GPT-5.6 Sol 一次都没有。

两个限定条件必须一起读：测试时模型的网络安全防护是关闭的，因此不代表公开部署下的表现；AISI 也承认，所依据的行业数据中有相当部分未经独立验证。

**核心观点**：这是第一次有政府测试机构公开记录「前沿模型在没有预设后门的环境里自主找到攻击链」。它把网络攻防评测从「剧本杀」推进到开放式渗透，也解释了为什么 Anthropic 与 OpenAI 最近都在收紧密码学与网安研究——攻防能力同源，防的一端天然更敏感。对企业安全团队，含义很实际：以「攻击者需要人类专家」为前提的防御假设，需要重新评估。

来源：[AISI](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)

### ⭐ Raschka 反问 Amodei：什么才算「算法秘密」

Raschka 12 月 1 日发文回应 Amodei 在《We Must Pace the Frontier, Part 2》中提出的**「保护算法秘密」**。他的反问很直接：Anthropic 自己就是从 Transformer、scaling law 这些公开研究里长出来的，现在要划一条「哪些方法算秘密」的线，边界到底在哪？

文章回顾开放研究如何构成前沿实验室的公共底座——架构、训练配方、评测方法——并指出把算法与方法保密会同时伤害两条通道：独立研究者的复现，以及监管者的外部评估。他并不反对保护权重，分歧集中在「方法」这一层。

**核心观点**：这场争论的真正议题不是开源与否，而是「外部可验证性」值多少钱。如果算法秘密成为常态，第三方评测、复现研究和监管审计都会失去抓手，行业会退回「只有实验室自己知道模型怎么训出来」的状态。对从业者，这是一个可以下注的分岔口：公开方法论的研究者会越来越像公共基础设施，而他们的生存恰恰依赖各家实验室的开放程度。

来源：[Sebastian Raschka](https://sebastianraschka.com/blog/2026/algorithmic-secrets-in-llm-research.html)

### ⭐ 阶跃 Step 5：600B 闭源旗舰，卖点是「同样聪明、便宜很多」

阶跃 12 月 1 日发布 Step 5 正式版：**600B 总参数、27B 激活、1M 上下文，闭源**。官方口径是「1T 以下全球第一」，加权平均输出 token 从 Preview 版降到约 53K，单任务成本随之下降；Artificial Analysis 智能指数 **40**，比 Preview 高 11 分，定价 $1/$2.70 每百万 token，量子位还演示了 5 元生成宣传片。

独立测试给出了更有意思的细节：知乎测试者称单任务耗时从 1,311 秒降到 365 秒，但推理得分中位数基本持平，调试类任务还有退步。量子位提到它在 Qoder、OpenCode 社区以 HungerG 匿名投放时口碑不错——「干活利索、绝不瞎思考」。

**核心观点**：这一代提升主要来自效率与 Agent 化训练，而不是通用推理——AA 分数 +11 而推理分数持平，就是证据。它对标的是「单位任务成本」，和 Ergo 一起构成了性价比前沿的两个样本：一个用更多 token 换分数，一个用更少 token 保分数。对评测社区，「分数涨、能力平」的模型正是 harness 评测最该补位的地方。

来源：[量子位](https://www.qbitai.com/2026/12/514193.html) · [AINews](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/)

---

## OpenAI

### Codex Cloud 获得浏览器与桌面控制：Agent 在 VM 里自己跑通一个 Web 应用

OpenAI 宣布 **Codex 可在 Codex Cloud 内控制浏览器与桌面**，用来构建、测试新功能或复现 Bug；任务在云端 VM 上持续运行，合上笔记本也不中断。用户可以实时观看、通过私有预览链接试用成品，或直接 SSH 进 VM。演示视频里，Codex 从一句话需求开始，写出一个 2D 格斗游戏并在浏览器里以手机尺寸自测。Plus、Pro、Business 用户可从网页或桌面端启动不带仓库的标准环境，但并非所有云任务都开放浏览器与桌面权限。背景数据：Codex 云到本地的 token 比为 3.7 倍，连接时间中位数从 2.54 秒降到 1.52 秒。

来源：[The Decoder](https://the-decoder.com/codex-gains-browser-and-desktop-control-letting-it-build-and-test-web-apps-autonomously/)

### OpenAI 与 AWS 扩大合作：Cyber 模型上 Bedrock，配套 2500 万美元额度

OpenAI 把**网络安全能力打包进 AWS**：符合条件的客户可在 Bedrock 上用 GPT-6 Cyber（Daybreak Red）与 GPT-6 Sol / Luna（Daybreak Blue）做漏洞发现与防御测试，GPT-6.2 Cyber 即将上线；摩根大通已将其用于红队与渗透测试。双方还提供最高 2500 万美元的 OpenAI 出资 AWS 额度（每家 5 万、2027 年 3 月 31 日到期），Codex 与 Managed Agents 预览同步登陆 Bedrock，并与 AWS Continuum 的漏洞可利用性证据打通。OpenAI 称，上线 Bedrock 不到 6 个月，其模型增速已超过任何其他供应商。

来源：[OpenAI](https://openai.com/index/openai-aws-reinvent-2026)

### 融资与烧钱：FT 曝 200 亿美元轮次遇阻

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[The Decoder](https://the-decoder.com/openai-struggles-to-close-20-billion-funding-round-as-investors-balk-at-its-valuation-and-13-5-billion-loss/) · [IT之家](https://www.ithome.com/1/035/395.htm)

---

## Google DeepMind / Gemini

### CellGemma：开源细胞响应预测模型，单张工作站 GPU 可跑

DeepMind 与 Google Research 发布 **CellGemma**，基于 Gemma 4 E4B 架构，预测人类细胞对候选药物的响应，帮助研究者优先排序癌症治疗策略；Apache 2.0 开源。据 AINews 汇总，其训练覆盖 100 万次以上模拟、约 2 万个基因与 1.5 万个分子，实验室验证中，筛出的药物让耐药甲状腺癌细胞对 CAR-T 重新敏感。这是「开源小模型 + 单卡部署」在 AI for Science 上的又一落点。

来源：[DeepMind](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)

### Antigravity 三项更新：科研工具上线、配额重置、服务条款回撤

DeepMind 为 Antigravity 增加 Dataset Curator 与 Citation Checker，用于整理科研数据与核对引文；同时重置了 Gemini 配额，并将 Carbon、Argon 从产品线移除。更受关注的是条款修正：在开发者账号被封事件发酵后，Google 明确 Antigravity 的违规只影响 Antigravity 访问权限（附申诉路径），不会连带封禁整个 Google 账号。

来源：[DeepMind](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/) · [9to5Google](https://9to5google.com/2026/11/30/google-antigravity-terms-account-bans/)

### Google 计划把搜索变成「个人知识代理」：2027 路线图曝光

Business Insider 看到的内部路线图显示，搜索负责人 Liz Reid 提出要「从根本上改变人们对 Google 搜索的认知」，把搜索引擎与聊天机器人、Agent 能力结合，做「学习、建议、行动」三件事，并把用户收藏的站点、订阅、第三方应用与兴趣纳入个性化。文件原话是「不了解你，就建不出最个人化的知识代理」「搜索用得越多越好用」，Discover 也要由 AI 驱动，即使无人写过该话题也能生成摘要。

来源：[The Verge](https://www.theverge.com/tech/1048395/google-ai-search-roadmap-report)

### Search Console 开始显示 AI 搜索带来的点击

Google 为 Search Console 增加四项功能：站点可看到 AI 概览、AI 模式与 Discover 中的点击与平均点击率；Insights 报告新增卡片，把相似的 AI 查询分组，并展示站点在五档链接占比中的位置；YouTube、Instagram、TikTok、X 的认证频道获得各自的 AI 表现报告；新的资源组自动聚合品牌的网站、社交账号与视频频道。出于隐私考虑，不列出单条查询。

来源：[The Decoder](https://the-decoder.com/google-is-finally-showing-website-owners-how-much-traffic-ai-powered-search-actually-sends-them/)

### Google 允许单独关闭 AI 训练，不再要求关闭搜索历史

Google 推出新的数据设置：用户可以保留 Search Services History（含自动补全、历史记录），同时不让未来在搜索、地图、购物等服务中的活动用于训练生成式 AI 模型。这是对今年早些时候政策的一次回撤——此前想阻止 AI 训练，必须关闭整个搜索服务历史。新设置将在未来几个月上线。

来源：[The Verge](https://www.theverge.com/tech/1048416/google-ai-training-settings-search-history)

### 美国家长起诉 Google：要求禁止 Gemini 强制进入课堂

据 IT之家援引报道，美国家长把 Google 告上法庭，要求禁止 Gemini 被强制引入课堂。这是 AI 进校园争议在司法层面的延续。

来源：[IT之家](https://www.ithome.com/1/035/411.htm)

---

## Anthropic / Claude

### 蒸馏误伤：客服创业公司被无预警断供

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[weli.dev](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/)

### Claude 的 5 分钟缓存计时器，占掉编码账单的 23%

Requesty 统计 30 天（10 月 24 日至 11 月 22 日）的编码 Agent 流量：Claude 全家桶账单有 23.1% 花在重建已过期的 prompt 缓存上，GPT 模型同期为 9.3%。差异全在默认 TTL——停顿 5 到 30 分钟时，Claude 因此损失 15.2% 的账单，GPT 只损失 0.8%；超过 30 分钟两者都归零重算，差距消失。一次 8 分钟停顿，在 21 万 token 的 Opus 5.5 会话里，会把 0.04 美元的缓存读取变成 1.05 美元的缓存写入，这种情况出现在 81% 的 Opus 5.5 停顿里。

来源：[Requesty](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)

### 官方博客暂无新文，今日 Anthropic 的新闻都在开发者侧

anthropic.com/news 最新条目仍是 11 月 20 日 IPO 交割公告，claude.com/blog 最新仍是 11 月 30 日的 Projects 公测与企业版条目，昨日简报已收录。今天与 Anthropic 相关的讨论集中在社区：断供事件与缓存经济性。

来源：[Anthropic News](https://www.anthropic.com/news)

---

## 国内大厂动态

### DeepSeek 开源昇腾生产推理代码 DeepInfer

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[GitHub](https://github.com/deepseek-ai/DeepInfer) · [IT之家](https://www.ithome.com/1/035/397.htm)

### 阶跃发布 Step 5 正式版

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[量子位](https://www.qbitai.com/2026/12/514193.html)

### 百度开源 Unlimited SVG：把图片重绘成可编辑矢量稿

百度开源文心 Unlimited SVG，一个 0.5B 量级模型，将位图（照片、截图、工程图）重绘为可编辑的 SVG：论文插图、建筑图纸甚至梗图都能临摹出清晰的矢量线条。量子位打的标题是「把 GPT-6.2 级视觉能力塞进 0.5B 模型」，并对放大后的边缘质量做了对比演示。小模型做专门任务，是这一轮开源竞争的常见形态。

来源：[量子位](https://www.qbitai.com/2026/12/514133.html)

### 我国 AI 核心产业规模超 1.2 万亿元，企业超 6600 家

工信部在「人工智能 +」产业生态大会上披露：「人工智能 + 制造」专项行动实施以来，核心产业规模超 **1.2 万亿元**，企业数量超 6600 家；规上制造业企业 AI 技术应用普及率超 30%，人形机器人整机产品超 400 款，AI 手机、AI 电脑上半年出货量超一亿台。下一步将攻坚高端芯片、底层算法，前瞻布局类脑智能、世界模型。

来源：[IT之家](https://www.ithome.com/1/035/412.htm)

### 通义上线 Qwen-Audio-3.1-Live 全双工实时语音模型

据 B 站频道转述，阿里通义千问 11 月 30 日发布 Qwen-Audio-3.1-Live，主打全双工实时语音交互（可边听边说）。官方暂无独立公告可核实，暂按转述记录。

来源：[B站·白光star](https://www.bilibili.com/video/BV1JJ1izNEdp)

---

## 海外大厂动态

### 亚马逊 Ergo：1.1T 开放权重模型

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Amazon](https://www.aboutamazon.com/amazon-ergo) · [WIRED](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/)

### 英伟达 GTC：Nemotron 4、OpenShell 与 Kyber Galaxy

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[CNBC](https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html) · [IT之家](https://www.ithome.com/1/035/385.htm)

### Mistral 开源首个多模态嵌入模型 Clipstral

Mistral 发布 Clipstral（对外称 Multimodal Embed），把图像、视频与文本映射进同一向量空间，一次查询可跨三种模态检索，还能去重与自由分类。模型 **1.24 亿参数**（ViT + 视频编码器 + 文本模型），在 37 项基准上对比 14 个开源模型，检索任务只输给参数大 8 倍的 Qwen3-VL-Embedding；35 种以上语言与英文持平；Apache 2.0，单张 H100/H200 可部署。这是 Mistral 第一个开放嵌入模型，也是第一个多模态嵌入模型。

来源：[The Decoder](https://the-decoder.com/mistral-releases-its-first-open-multimodal-embedding-model-and-it-rivals-systems-six-times-its-size/) · [arXiv](https://arxiv.org/abs/2611.40240)

### Meta Muse Charm 开售：299 美元的 AI 挂件

扎克伯格宣布 Muse Charm 本周开售，售价 **299 美元**（消息称周四在门店上市），可通过对 Muse Agent 说话下单。设备带前后摄像头、24 小时续航、IP54 防护，附赠 12 个月 Verizon 5G 服务，兼容 iPhone 与 Android。Bloomberg 的评测是：Agent 任务与社交场景可用，但不能打电话、依赖强信号，相比 Muse 的手表应用增益有限。

来源：[The Verge](https://www.theverge.com/tech/1037317/meta-muse-charm-ai-agent-gadget-price-release-date) · [IT之家](https://www.ithome.com/1/035/410.htm)

### AWS Greenlight：用形式化逻辑拦截 Agent 的越界动作

AWS 预览 Greenlight，一个自动推理服务：把企业的业务规则转成形式化逻辑，当 AI Agent 的动作违反规则时直接拦截。它把「Agent 治理」从提示词与事后审计，往「编译期约束」方向推了一步。

来源：[Fast Company](https://www.fastcompany.com/91649738/amazon-thinks-math-can-solve-ai-agents-biggest-problem)

### 破产的 Character.AI 拟以 1000 万美元出售 2100 万美国用户数据

曾估值超 10 亿美元、现已破产的 Character.AI，拟以 1000 万美元向匿名竞标者出售约 **2100 万美国用户**的数据。这是 AI 聊天应用用户数据的第一次大规模资产化拍卖，隐私与破产法交界处的先例。

来源：[IT之家](https://www.ithome.com/1/035/401.htm)

---

## AI 研究前沿

### 英国 AISI：GPT-6 Astra 攻破最难的 Zero Energy 靶场

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[AISI](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)

### When Does Temporal Grounding Help Video Reasoning?：时序定位的可信度测量

HF 日榜 69 赞。论文指出，先定位证据片段再回答的视频推理模型（TGR），其表现在标准指标上很好，但答案是否真的依赖所定位的片段并不清楚。作者构造 ReliaNeedle——答案必须来自标注片段的针刺基准——并提出 ReGAP：比较删除预测片段与删除等长随机段后的置信度变化，以测量「定位依赖」。发现是反直觉的：多数 TGR 模型对预测片段的依赖度低于其预训练骨干，问题出在训练数据与配方。

来源：[Hugging Face](https://huggingface.co/papers/2611.37452)

### Semantic Forcing：让流式交互视频生成有「语义规划」

HF 日榜 53 赞。流式交互视频生成允许用户用连续指令引导视频走向，但现有因果视频扩散模型常见跨事件跳变与事件内重复。Semantic Forcing 引入自回归语言模型规划器，持续预测时空对齐的视觉语义 token，并用带上下文思维的推理衔接新指令与演进中的画面；因果扩散 Transformer 再据此渲染视频块，配合语义引导的记忆检索维持长程一致性。

来源：[Hugging Face](https://huggingface.co/papers/2611.41909)

### GuaVAE：用 DiT 的 CFG 特征反过来训练 VAE

HF 日榜 34 赞。此前的做法是用 DINO 等外部视觉编码器改善扩散模型的潜空间；GuaVAE 换了个方向——把可训练 DiT 的特征与冻结预训练 DiT 在低噪声下的 CFG 增强特征对齐，并把对齐损失穿过 DiT 反传到 VAE 编码器，端到端调优出「更适合生成」的潜空间，不再依赖外部表示模型。

来源：[Hugging Face](https://huggingface.co/papers/2611.41506)

### Vision in the Era of Agents：视觉 Agent 的 RSI 路线图

HF 日榜 25 赞。这篇综述把视觉 Agent 定义为「一个或多个模型在 Agent harness 中运行」的系统，并按经验驱动改变的深度分了三级：任务内适应、自我进化、递归自我改进（RSI），逐级梳理视觉理解、生成、计算机使用等方向的代表方法。对关心「视觉能力如何进 harness 循环」的团队，是一份不错的坐标系。

来源：[Hugging Face](https://huggingface.co/papers/2611.41879)

### Δ-OPD：按「进展」分配蒸馏监督的多模态 Agent

HF 日榜 24 赞。标准在线策略蒸馏（OPD）对所有学生访问到的状态施加统一目标，长程多模态任务里会出现「低进展延续」——Agent 反复搜索或调用工具，但没有实质更新答案。Δ-OPD 用「答案就绪度的逐步变化」量化进展：对推进中的交互保留反向 KL，对低进展交互改用前向 KL 加强教师对备选答案的监督，并在已验证成功的轨迹上屏蔽低进展延续。

来源：[Hugging Face](https://huggingface.co/papers/2611.40952)

### 论文速览

- **Granite Docling V2**（HF 日榜 10 赞）：IBM 文档理解模型的技术报告。这批模型此前只在国内频道靠转述流传，现在 HF 日榜直接挂出了报告，可作为一手材料。来源：[Hugging Face](https://huggingface.co/papers/2611.37727)
- **Memryoshka**（13 赞）：面向流式 VLM 的自适应保真度视频记忆，按信息价值动态分配记忆预算。来源：[Hugging Face](https://huggingface.co/papers/2611.35456)
- **Sampler Replay**（12 赞）：可验证奖励强化学习里「训采样器而不是训训练器」的重放方法。来源：[Hugging Face](https://huggingface.co/papers/2611.41862)

---

## 行业观点与解读

### Raschka：什么才算「算法秘密」

详见深度阅读区。[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Sebastian Raschka](https://sebastianraschka.com/blog/2026/algorithmic-secrets-in-llm-research.html)

### Simon Willison：ty 1.0，Python 类型检查进入「毫秒级」

Astral 发布 **ty 1.0**——用 Rust 写的 Python 类型检查器与语言服务器。据 AINews 转引，其速度约为 mypy 的 24 倍、内存占用低 73%。对写代码的 Agent 来说，类型检查从「分钟级等待」变成「即时反馈」，会直接改变 Agent 自我验证循环的成本结构。

来源：[Simon Willison](https://simonwillison.net/2026/Dec/1/ty/) · [AINews](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/)

### agent-eval-loop：57% 通过测试的 Agent 修复不具备合并条件

AINews 收录的一个新评测插件发现：在通过的 Agent 修复中，**57%** 并不满足合并标准——测试过了，但改动不可用。把评测配置调优后，Claude Code 在 Vue 任务上的可合并率从 23% 提升到 49%。它给「测试通过」与「真正修好」之间画出了一条可测量的鸿沟。

来源：[AINews](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/)

---

## 值得关注的视频

### ⭐ Lex Fridman #506：Daniel Kokotajlo 谈超智能威胁

AI Futures Project 执行董事、《AI 2027》主作者 Kokotajlo 的长访谈，主题是超智能 AI 威胁与人类文明的未来。推荐观看：他是「情景推演派」最有代表性的作者，这期把 AI 2027 的假设拿到桌前逐条讨论，适合对照当下进度看哪些预测在兑现、哪些失效。

来源：[Lex Fridman](https://lexfridman.com/daniel-kokotajlo/)

### ⭐ Latent Space：Gemini 4 如何把 DeepMind 拉回前沿

DeepMind 的 Melvin Johnson 与 Omar Sanseviero 在 AI Engineer CODE 的对谈：Gemini 4 如何学习做真实工程工作、为什么「正确的补丁」仍可能在可合并性测试中失败、Agent 接手多日工程任务后改变了什么，以及 10 万以上内部 Antigravity 用户如何塑造后训练与 TPU 协同设计。对做 Agent 工程的人，这是一手的产品与训练侧信息。

来源：[Latent Space](https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/)

### B站·劝合：12 月 2 日 AI 早报，附 7 条原始出处

今天链接密度最高的一期：DeepSeek 昇腾推理、Ergo 的「假开源」争议（指向 HN 讨论）、Anthropic 黑五断供、Codex 桌面控制与 AISI、Step 5 token 砍半、太空 GPU 抵押、Docker 沙箱密钥泄露与 ty 1.0，每条都附官方或一手链接。

来源：[B站](https://www.bilibili.com/video/BV1mb1zzREyn)

### B站·Ba1ya白鸦：12 月 2 日 AI 日报

覆盖 **Antigravity 配额重置与新条款**、DeepSeek 更新、百度 Unlimited SVG、Nemotron 4 路线、英伟达与 Cerebras 分离式推理、Ergo 独立评分；顶部快讯补充了 Gemini 4 Carbon/Argon 优惠结束、豆包 Seed TTS 3.0、OpenAI 与 AWS 的 Bedrock Managed Agents 预览。

来源：[B站](https://www.bilibili.com/video/BV1aw16zAE8E)

### B站·白光star 第 62 期：Step 5 正式发布，DeepSeek 力挺昇腾

信息增量在于两个「二次确认」：Step 5 的三个数字，以及 DeepSeek 官网把 V3.2 重新发布了一次（「大的没来，老的复活了」）。也转引了 Anthropic 推迟下一代模型的消息。频道标题写「开源 600B」，与 Artificial Analysis 记录的闭源权重不符，以闭源为准。

来源：[B站](https://www.bilibili.com/video/BV1JJ1izNEdp)

### B站·两个人在吃饭 第 60 期：Ergo 独立评测与成本账

对 Ergo 的解释比其他频道细：**MoE 激活结构、DeepSeek 昇腾 950DT 首字 277 毫秒**、OpenAI 与 Gemini 同日重置额度、谷歌开源 CellGemma、Ai2 DR Tulu 2、Nemotron 4 路线图，以及「开源落后 2–5 个月」的判断。

来源：[B站](https://www.bilibili.com/video/BV1GH1zzhEaz)

---

## 灵感种子

**「开源权重」正在变成一种地缘许可证设计。** Ergo 的 2000 万美元经销商条款、DeepSeek 与昇腾的绑定、Nemotron 4 的路线图，说明开放权重已经不只是「免费下载」，而是分层授权加深层硬件绑定的一整套产业策略。下一步值得观察：开源模型会不会像频谱一样，进入「许可谈判」时代——而这对做推理服务的公司是定价结构性的变化。

**Agent 的产品质量流程正在被当成滥用。** 回归测试、批量评估，在供应商的反蒸馏系统里与滥用流量难以区分，而且申诉没有时限承诺。这意味着「评估基础设施」可能成为下一个企业采购硬指标：独立 key、请求标签、可审计的测试协议。谁先把「评测流量」标准化，谁就拿到 B 端信任；反过来，任何依赖单一模型供应商的 Agent 产品，都应该在架构里预留一次「断供」的逃生舱。

**效率正在成为模型竞争的第二条曲线。** Step 5 分数涨、推理平、成本降；Ergo 用 13.9 万 token 换前沿分数；ty 1.0 把类型检查压到毫秒级。选型问题正在从「哪个最聪明」变成「单位任务成本与延迟的 Pareto 前沿在哪里」。对产品团队，这意味着评测集里必须加入 token 消耗与首字延迟，否则会系统性高估大模型、低估小而快的模型。

**太空算力的抵押品问题。** Kyber Galaxy 的叙事很宏大，但贷款方不愿接受轨道资产作抵押。AI 基建的金融化程度，可能比技术本身更早触顶：当算力承诺以万亿美元计，能抵押的只有地面上的物理资产。值得跟踪下一个信号：如果太空数据中心需要政府担保才融得到钱，这条叙事的天花板就写清楚了。
