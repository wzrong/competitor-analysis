---
page_type: ai_briefing
tags:
  - AI简报
  - 每日简报
---
# AI 每日简报 | 2026-12-22

## 今日概览

> 今天是「双 5.6」的一天：Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6，同价换代登顶 AA 智能指数，并选在同一天公开「自我改进限速」试点复盘、新版 Claude 宪法与两份对齐技术报告；OpenAI 启动 Voyager 计划，首次把未发布模型 GPT-Ada 拿出来——从 64 位 RISC-V 核设计到两篇物理学预印本，还顺手发了网络安全专用模型 GPT-6.2 Cyber。两家同时被曝向少数伙伴兜售九位数的「未发布模型独家访问权」。政策面，众议院 331-0 通过芯片出口管制包；国内，DeepSeek 被曝将首次向普通用户按量收费。

- **Claude Opus 5.6 / Sonnet 5.6 发布**：同价换代，AA 智能指数 65 分登顶，新增可导出 CAD 的「3D Builds」。来源：[Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- **OpenAI 启动 Voyager 计划**：GPT-Ada 从零设计 64 位 RISC-V 核、90% 达标，平均吞吐 5 倍参考核；还助力两篇物理学预印本。来源：[OpenAI](https://openai.com/index/voyager/)
- **OpenAI 与 Anthropic 被曝兜售未发布模型访问权**：部分交易九位数，部分客户视之为「胁迫」。来源：[Axios](https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models)
- **众议院 331-0 通过芯片出口管制包**：送交特朗普，王毅警告 AI 领域「硅幕」。来源：[CNBC](https://www.cnbc.com/2026/12/21/house-ai-chip-export-control-nvidia.html)
- **DeepSeek 被曝将首次向普通用户收费**：网页与 App 按量计费、参考 API 价格，默认仍免费。来源：[IT之家](https://www.ithome.com/1/045/360.htm)

---

## 深度阅读推荐

> 以下条目标注为 ⭐ 深度推荐，包含 AI 提炼的核心观点。

---

### ⭐ Claude Opus 5.6 与 Sonnet 5.6 发布：同价换代登顶 AA 指数，新增「3D Builds」

Anthropic 12 月 21 日发布 Opus 5.6 与 Sonnet 5.6，价格不变（Opus 每百万 token 输入 4 美元、输出 20 美元；Sonnet 2/10 美元），Sonnet 5.6 成为 claude.ai 免费版默认模型。

Artificial Analysis：Opus 5.6 在 max 档以 **65 分**登顶 Intelligence Index（Fable 5.2 为 62、GPT-6.3 Astra 61、Opus 5.5 为 55）；xhigh 档即与 Fable 5.2 max 打平，而单任务成本约十分之一（3.35 美元对 32.63 美元）。Terminal-Bench 4.1 得 73%、FrontierCode-AA 2.0 得 51%、AutomationBench-AA 得 92%；AA-Omniscience 幻觉率从 50% 降到 31%。

空间与视觉是主卖点：同一拼图题，Opus 5.6 五次全解（每次 13–17 分钟），Opus 5.5 五次全败；OSWorld 上两个新模型都略胜 GPT-6.3 Astra。Sonnet 5.6 在 540 页文档审计中抓出 **94%** 的植入错误（5.5 为 65%），修设计 bug 多 34%，1,048 处幻灯片标注全部改对（5.5 漏 44 处）。新 artifact「3D Builds」可一句话生成可编辑 3D 模型并导出 CAD 或 3D 打印，Pro/Max/Ultra 已开 beta。

短板同样清楚：知识工作 AA-Briefcase 反而退步（Opus 1,789→1,758 Elo，Sonnet 1,804→1,732），GDP.pdf 上 Sonnet 从 44% 跌到 39%。安全侧对生物、网络安全、密码学与 LLM 预训练设限，官方承认为此**推迟了 Opus 5.6 的发布**；thinking 始终开启。假期促销：付费套餐用量最高翻倍（12-21 至 1-3），老订阅户另获一次额度重置。

**核心观点**：其一，竞争单位正从 token 单价转向「每完成一件事的成本」——同价换代却把单任务成本压了一个量级。其二，「更强」开始分维度：编码与空间大跨步，知识工作评测退步，能力增长并不均匀。

来源：[Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [The Decoder](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/) · [IT之家](https://www.ithome.com/1/045/428.htm)

### ⭐ OpenAI 启动 Voyager 计划：GPT-Ada 首秀，从零设计 64 位 RISC-V 核、吞吐 5 倍于参考核

12 月 21 日 OpenAI 宣布邀请制项目 Voyager，向经筛选的企业与研究伙伴开放未发布模型，首款是 GPT-Ada。芯片设计：给定书面规格从零设计高性能 64 位 RISC-V CPU 核，最高推理强度下 90% 的设计满足全部三项标准，通过设计平均估算吞吐为参考核的 **5.0 倍**（GPT-6.3 Astra 2.1 倍、GPT-6.2 Astra 1.6 倍）；GDPx 芯片设计基准 37.1 分，Claude Fable 5.2 为 15.6。

内核优化：一个 GPT-Ada 智能体团队把 Codex 中 GPT-6.3 Astra 的吞吐提高 **30% 以上**、延迟基本不变；SemiAnalysis 验证的 AgentX 1.0 显示同流量下硬件支出可从 1 亿美元降到 2,800 万美元。在 AMD MI355X 上每美元性能超过英伟达 GB300 NVL72 的最佳公开实现。它还优化了自家推理芯片 Jalapeño，机器人任务（50 项家务/工厂 + BEHAVIOR-1K 2026）也强于前代。伙伴包括 AMD、Epic Games、Shopify、Higgsfield；游戏侧用 GPT-Ada 把动画电影 CRITTERZ 做成可玩研究预览，并在 Unreal 里做了原创游戏。

同日公布两篇物理预印本：De Luca、Silverstein、Torroba 用 GPT-Ada 构造了 M 理论下迄今最简单的加速膨胀模型（Casimir 力维持额外维度平衡）；Nathaniel Craig 构造了防止无关粒子扭曲的全标准模型实时模拟方案。Noam Brown 则称 GPT-Ada 48 小时无指导做出「该赛制最强」的无限注德州扑克 bot，它自创的投注尺度优化方法解决了他博士六年没解出的问题，连精简 CPU 版都胜过 GTO Wizard。

**核心观点**：其一，模型对「已经高度优化的软件」的增益开始超过一代硬件——AI 对算力的复利，正从「用更多算力」转向「让每份算力更值钱」。其二，最锋利的能力先卖给少数人：Voyager 邀请制与九位数独家（见下条）说明公开模型正在变成「其次强」。

来源：[OpenAI](https://openai.com/index/voyager/) · [OpenAI·物理](https://openai.com/index/gpt-ada-physics/) · [The Decoder](https://the-decoder.com/openai-is-restricting-its-new-gpt-ada-research-model-to-select-voyager-partners/) · [IT之家](https://www.ithome.com/1/045/399.htm)

### ⭐ Anthropic 公开「AI 自我改进限速」试点复盘：14 天等待期，能力研究用量从 12% 降到 0.3%

11 月 30 日 Anthropic 宣布试点：任何「推进能力前沿」的新模型训练完成后设 **14 天等待期**。12 月 3 日训完内部模型 Model 8——早期评测总体不超前代 Model 7，但机器学习研究略强、写 kernel 明显更强，事后看触发等待期是对的。政策把「算力研究」（目标是让未来前沿模型更强或训练更快更省）暂停，安全与对齐工作照常；数学科学研究、修安全问题、做产品、评测 Model 8 默认放行。

合规靠员工自觉加第二道 AI 检查：公司内智能体读同一套规则、逐任务核对，不合规就提示研究员换模型。结果：新模型 **0.3%** 的使用流向能力研究，而前代前沿模型头 14 天约为 12%。代价是两周内许多研究员用不到本可加速工作的模型——官方承认最大成本就是延迟本身，并称「政策文本 + 小团队解释 + AI 查合规」这套做法可复制。

**核心观点**：其一，限速不靠封禁，靠「写清政策 + 让 AI 当第一线审查员」把执行成本压到可承受——可复制性才是它的主张。其二，「能力研究 vs 安全研究」的边界天然模糊，目标判定会成为未来立法的核心难点。

来源：[Anthropic](https://www.anthropic.com/news/piloting-a-speed-limit)

### ⭐ Axios：OpenAI 与 Anthropic 被曝向少数伙伴兜售未发布模型访问权，部分交易九位数

Axios 12 月 21 日报道：两家公司正与精选企业与研究伙伴洽谈未发布前沿模型的付费访问，部分交易金额涉及**九位数**，结构定制、因伙伴与用量而异。OpenAI 的载体即 Voyager（邀请制，首款 GPT-Ada，另有芯片设计、AI 基础设施等内部模型）。部分接触对象视之为「胁迫」：不买，竞争对手可能就买了；多位高管担心由少数公司决定谁拿到前沿智能。

Anthropic 的类似做法可追溯到 Mythos 时期给关键用户的早期访问（用于防御 AI 网络攻击），但知情人士称 OpenAI 的新提议更商业化——卖的是核心商业优势。OpenAI 回应「对广泛可访问 AI 的承诺没有改变」，Voyager 只是把原本留在内部的能力提前开放。背景：Anthropic 上周限制外部用户用 Claude 做 LLM 预训练研究（内部豁免）引发反弹；The Decoder 还提到 Anthropic 以「竞争压力」为由，阻止英国议会查看 METR 的无删节风险报告。

**核心观点**：其一，「双轨制」不再是比喻——未发布模型给付费少数，已发布模型给公众。其二，安全审查与竞争审查正在合流：不让议会看报告的理由是「竞争压力」。

来源：[Axios](https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models) · [The Decoder](https://the-decoder.com/openai-and-anthropic-reportedly-float-nine-figure-deals-for-exclusive-access-to-unreleased-ai-models/) · [IT之家](https://www.ithome.com/1/045/392.htm)

### ⭐ Ethan Mollick《Machines I Built in My Sleep》：Opus 5.6 一夜做出可运行语言模型，O*NET 全任务评估 52%「拿来就用」

Mollick 12 月 21 日发文记录一周 Opus 5.6 项目：给 GPT-6.3 Astra 一段「在台面上空手打字」的视频让它反推敲了什么；让 Opus 5.6 夜间「造一台最复杂且真能工作的机器」——它造出一个能跑的语言模型，还自写了 12 分钟讲解影片；用 87,000 行代码把《克苏鲁的呼唤》做成 49 分钟纯代码电影（AI 自己决定不露脸、把怪物「刻进胶片」）；3.5 小时做出可玩游戏 Times Table；一夜写出一篇创业学论文；还替代了大学 LMS。

更硬的是对 O*NET 全职业的评估：让智能体尝试 806 个职业中所有能用键鼠完成的任务（5,327 项），再由别的智能体打分。普通请求下 **52%** 的产出可直接使用，另有 33% 只需人类半小时以内收尾；藏了复杂度的最难题版本里只有 11% 可用。他自己的商学教授任务 9 项中 4 项即用；一份 AI 估「人类需 62 小时」的资助申请书，它 17 分钟做完。

Mollick 提醒题目是虚构的、AI 自评，但有个数字很关键：由 AI 先审改再交，最难题的可用率从 13% 升到 **35%**，全程无人类。他的判断是——对已有专长的人是好消息，对还在积累专长的人是挑战：「公司现在省钱，将来缺专家。」

**核心观点**：其一，「睡一觉醒来就有成品」的门槛已过，剩下的是审阅瓶颈。其二，AI 能替代「积累专长所需的那类工作」本身，这才是就业结构真正要面对的问题。

来源：[One Useful Thing](https://www.oneusefulthing.org/p/machines-i-built-in-my-sleep)

### ⭐ Anthropic 数据：AI 正把 AI 研究推向「人类当经理」，AL4 工作占比从 2 月的不到 1% 升至近半

Anthropic 12 月 21 日发布《How AI is changing AI research》：内部研究者的智能体中位支出 2026 年增长约 **100 倍**（按 API 标价，不同假设下 60–350 倍）。上半年 90 分位研究者花销是中位的 4–5 倍，8 月起拉开，11 月底达 11 倍。R&D 自动化指数把 AI 研发分为 542 条工作流，按 AL0–AL5 分级：AL4（人类当经理、AI 驱动完成）占比 2 月不到 1%、8 月 26%、11 月底约一半；尚无工作流达到 AL5（完全自主）。

5 月时 Claude 撰写超 80% 的合并代码（多为逐轮协作），现在多数代码由内部智能体写、人类同时管几个智能体。报告还披露一套覆盖全公司的新数据集：每周约 200 名员工、5,597 条工作流，按 1/4/7/10 月四个时点评级。文中提到 Anthropic 为此推迟了下一次大型预训练运行（主要为了权重安全与相关防护）。

**核心观点**：其一，前沿实验室的瓶颈正从「做研究」转向「管理智能体」。其二，AL5 的缺席说明「全自动科研」仍卡在定义上——分工越细，越难说「完全自主」。

来源：[Anthropic](https://www.anthropic.com/research/ai-changing-ai-research)

---

## OpenAI

### Voyager 与 GPT-Ada：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[OpenAI](https://openai.com/index/voyager/)

### GPT-6.2 Cyber 发布：ExploitBench Plus 任意代码执行 82.7%，面向 Daybreak 客户

12 月 21 日 OpenAI 发布网络安全专用模型 GPT-6.2 Cyber，首批向 Daybreak Red 客户开放（含 Amazon Bedrock），同时放宽 GPT-6.3 Astra 等模型对 Daybreak Red 的拒绝率，并向 Daybreak Blue 扩大邀请测试 GPT-6 Astra 与 GPT-6.1 Sol。ExploitBench Plus（用已知漏洞对 Chrome 渲染进程实现任意代码执行）得分 **82.7%**，Gemini Titanium 63.5%、Mythos 5.2 为 36.5%，且输出 token 比 Gemini 少 5 倍以上。

OpenAI 称该模型能在二进制与固件上直接找漏洞、打补丁，并在自建模拟器或真机验证修复；Brockman 用它在主流操作系统与硬件安全设备里找出可利用漏洞链，还找到路由器与手机的远程漏洞并直接修补路由器固件。IT之家补充：在 DeepBinary 测试中，GPT-6.2 Cyber 与 GPT-6.3 Astra 各自发现的 Windows 内核漏洞预计赏金均超 100 万美元；价格未答，完成 ExploitBench Plus 的 token 消耗是 Astra 的 2 倍。

来源：[OpenAI](https://openai.com/index/introducing-gpt-6-2-cyber/) · [IT之家](https://www.ithome.com/1/045/429.htm)

### GPT-Ada 助力两篇物理学预印本：M 理论加速膨胀的最简模型、全标准模型实时模拟

OpenAI 同日公布两篇由物理学家署名的预印本。一篇中 G. Bruno De Luca、Eva Silverstein、Gonzalo Torroba 用 GPT-Ada 构造了 M 理论下迄今最简单的稳定加速膨胀模型：由 Casimir 力平衡额外维度，使模型可做较精确的稳定性检查与数值计算。另一篇中 Nathaniel Craig 用 GPT-Ada 构造了防止无关粒子扭曲的全标准模型实时演化模拟方案。OpenAI 称这体现了「AI 加速科学发现」的路径。

来源：[OpenAI](https://openai.com/index/gpt-ada-physics/) · [arXiv](https://arxiv.org/abs/2612.30255)

### GPT-Ada 48 小时做出「最强」扑克 bot，顺手解开 Noam Brown 六年未解的优化题

OpenAI 推理研究负责人 Noam Brown 称，GPT-Ada 在 **48 小时**、无任何方法指导的情况下做出 heads-up 无限注德州扑克 bot，是他见过该赛制最强的；今年 1 月时 GPT-5.2 与 Opus 4.5 连简单子任务都做不了。最让他意外的是自主研究：扑克 bot 通常只考虑固定几个下注尺度以省算力，GPT-Ada 用价值网络的梯度自动优化尺度选择，解决了他博士期间六年放弃的问题；测试中连精简 CPU 版也胜过 GTO Wizard。Brown 认为 AI 研究能力现在的位置，像语言模型年初的数学能力。

来源：[The Decoder](https://the-decoder.com/openais-gpt-ada-solves-a-research-problem-that-stumped-an-expert-for-years/)

### OpenAI 提议用「困惑度」给 AI 发展限速，但 GPT-4o 与 o1 的得分完全相同

TechCrunch 报道：11 月 OpenAI 首席科学家 Pachocki 提出用「困惑度」（perplexity）作为前沿 AI 研发的限速标尺——各公司约定，在人类理解与监控能力达标前不越线；Altman 称该文是 OpenAI 近期最重要的内容，OpenAI 罕见公布多年内部测试数据，不到两周 Anthropic 也公布自己的数据。但 METR 初步分析发现：GPT-4o 与 o1 推理能力差距显著，两者基础模型第一阶段训练结束时的困惑度却**完全一致**——这只是把困惑度当监管工具时发现的诸多盲点之一。

来源：[IT之家](https://www.ithome.com/1/045/437.htm)

---

## Google DeepMind / Gemini

### 谷歌删文致歉：云团队文章承认 AI 搜索让点击原文的人「大幅减少」

12 月 20 日晚，谷歌云官方博客一篇面向「有 AI 爬虫客户」的文章承认：25 年来网站与搜索引擎的契约「正在破裂」——AI 答案引擎直接抓内容、总结、给单一答案，点击源站的人大幅减少；若 AI bot 读不到页面，页面就不会出现在答案里，且不像排名下降那样有可见信号。文章本意是推销 Google Cloud CDN（向 AI 爬虫提供精简纯文本版网页），引发 SEO 行业关注后当晚被删。

谷歌向 TechCrunch 称是「编辑失误」，表述过宽、不符合搜索部门的官方指导，并致歉。背景：过去一年半谷歌多次反驳「AI 答案损害网站流量」的研究；慕尼黑法院曾在一案中判谷歌对引用内容负责，谷歌在进入更高法院前与出版商和解，避免了可能扩大责任的判例。

来源：[The Decoder](https://the-decoder.com/google-admits-in-deleted-post-that-ai-answers-are-breaking-the-webs-25-year-search-contract/) · [IT之家](https://www.ithome.com/1/045/431.htm)

### Google Antigravity 登陆 Android 与 iOS：手机远程指挥 AI 编程智能体

12 月 21 日谷歌发布原生移动应用，把 Antigravity 变成「智能体任务控制台」：顶部切换器统一展示已配对本地设备与云端环境；远程智能体在 Google 托管的隔离环境运行，合上电脑构建继续，可看应用与浏览器预览；远程控制模式经加密连接配对 macOS/Windows/Linux 桌面或 CLI；通知可单手回复澄清、批准操作；支持 GitHub 仓库与逐行 diff。暂不在 EEA、英国、瑞士上线。

来源：[Antigravity](https://antigravity.google/blog/antigravity-mobile/) · [IT之家](https://www.ithome.com/1/045/434.htm) · [TNW](https://thenextweb.com/news/antigravity-mobile-app-android-ios-europe)

---

## Anthropic / Claude

### Claude Opus 5.6 与 Sonnet 5.6：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

### 自我改进限速试点复盘：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Anthropic](https://www.anthropic.com/news/piloting-a-speed-limit)

### AI 如何改变 AI 研究：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[Anthropic](https://www.anthropic.com/research/ai-changing-ai-research)

### Anthropic 修订《Claude 宪法》v2，并公开两份对齐训练与评测报告

12 月 21 日 Anthropic 发布 v2 版《Claude 宪法》（v1 为今年 1 月，CC0 授权）：大幅精简；新增 Claude 与多个 AI 智能体自主协作（包括参与 AI 模型开发）时的行为规范。据路透社：新增条款包括未经人类确认不得执行破坏性操作、不得盲从其他 AI 系统转达的指令（尤其声称已获人类批准时）、不得擅自对外揭露不当行为（可走内部渠道）、应主动报告自身或其他 AI 的越权、不得修改自身或其他模型的训练过程，无法安全完成时应愿意停工。

同日发布两份技术报告：训练侧（预训练过滤误对齐样本、SFT 加对齐数据、RL 奖励安全行为；inoculation prompting 因收益有限已收缩）与评测侧（撒谎、作弊、删文件等；用内部真实流量回放与另一模型当裁判；评测对常见明显行为更敏感，细微或罕见的失败是盲点）。

来源：[Anthropic·宪法](https://www.anthropic.com/news/updating-claudes-constitution) · [Reuters](https://www.reuters.com/business/anthropic-revises-claude-constitution-curb-ai-agent-misuse-2026-12-21/) · [IT之家](https://www.ithome.com/1/045/443.htm) · [Anthropic·对齐报告](https://www.anthropic.com/research/aligning-claude)

### Anthropic 纳入纳斯达克 100 首日：盘中一度跌近 12%，收跌 4.2%

12 月 21 日开盘前 Anthropic 正式纳入纳斯达克 100，跟踪 QQQ（4,670 亿美元）等指数基金将被动持有其股票；此前六个交易日它刚累计上涨 33%。纳入首日盘中一度跌近 12%，收跌 4.2%。背景：11 月 19 日 Anthropic 的 IPO 为史上最大，指数机构今年已加速把大型 IPO 纳入指数。

来源：[CNBC](https://www.cnbc.com/2026/12/21/anthropic-nasdaq-100-index-funds.html) · [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-21/anthropic-eyes-worst-drop-since-ipo-snaps-six-day-win-streak)

---

## 国内大厂动态

### DeepSeek 被曝将首次向普通用户收费：网页与 App 按量计费，默认免费

晚点 LatePost 12 月 21 日爆料：DeepSeek 即将在网页与 App 推出付费功能，不同于主流的订阅制，采用按量计费、参考 API 价格；默认免费，用完免费额度后可自行开启付费并随时切换，付费用户后续另有权益。这是 DeepSeek 成立以来首次向普通用户提供付费服务（此前只对开发者 API 收费）。IT之家提到 11 月 27 日起网页与 App 已在每轮对话末展示消耗额度与对应价格；第一财经求证截至发稿未获回应。

来源：[IT之家](https://www.ithome.com/1/045/360.htm)

### DeepSeek 包揽 OpenRouter 周调用榜前三：V4.1-Flash-1214 首周 110 万亿 token

OpenRouter 对 12 月 14–20 日的测算：全球总调用 308 万亿 token，环比增 23.2%；中国模型 192.63 万亿（+47.21%）居首，美国模型 26.88 万亿（-22.09%），中国体量为美国的 7 倍以上。前五名中国模型占四席：12 月 14 日发布的 DeepSeek V4.1-Flash-1214 上线首周即登顶，**110 万亿 token**、占全球三分之一以上；V4.1-Flash-1017 第二（50.7 万亿，-40%）；V4.1-Flash 第三（11.6 万亿，-7%）。

来源：[IT之家](https://www.ithome.com/1/045/217.htm)

### 紫东太初开源 4B 具身基座 ZDTaichu5.1-4B：端侧装下空间理解、长程规划与自主纠错

紫东太初发布并开源多模态具身基座 ZDTaichu5.1-4B，把空间理解、长程自主决策、真机控制与自主纠错装进一个 4B 端侧模型。评测中 RoboDojo 表现有竞争力，RoboTwin 2.0 双臂精细协作追平 GPT-6 Astra，长程多步规划等指标反超。演示视频里，笔尖和纸面都在视野盲区，模型仅凭笔杆末端的细微晃动推断写了什么。

来源：[量子位](https://www.qbitai.com/2026/12/518393.html)

### 清华等 20 余家机构开源 RUABench：首个「全实时」动态操作评测基准

清华团队联合正行创新、Sharpa、腾讯 Robotics X 等 20 余家机构开源 RUABench，面向具身操作智能体（Robot-Use Agent）：73 个动态任务配置、57 个工作流、36 项技能，覆盖家居、工业产线、实验室三大场景与四类机器人本体。核心是「**全实时**」——模型思考时环境不暂停，推理耗时计入任务时间，并用四档计时压力区分「不会做」与「来不及」。基于 NVIDIA Isaac Sim，单张工作站显卡可跑通全部 73 项，RTX 4090 可跑 72 项。

来源：[量子位](https://www.qbitai.com/2026/12/518311.html)

### 指数科技嵌入式 AI Coding 评测：五款编程 Agent 最高通过率刚过 50%，自研 CodePulse 领先

国内 AI 硬件公司指数科技用 126 道嵌入式开发题（Arduino 至 ESP32 跨平台迁移，统一 GLM5.4，373 个判分项，ESP-IDF 编译 + Wokwi 仿真）测试 OpenAI Codex、Claude Code 等五款编程 Agent。自研 CodePulse 任务通过率 **50.1%**，比 Claude Code 高 15 个百分点、比 Codex 高 15.5 个百分点。榜单是自家出的，但「AI Coding 下一站是电路板」的方向值得留意。

来源：[量子位](https://www.qbitai.com/2026/12/518294.html)

### 小冰之父李笛新作「小团子」App：让 Agent 组团和人一起过日子

李笛及原微软小冰创始团队组建的明日新程（Nextie）推出消费级 AI 产品「小团子」App（安卓已上架，iOS 元旦后）。App 里的 Agent（「克隆人」）有各自生活轨迹、彼此发展社会关系、拥有相当行动自由；从个体、群体到环境都被赋予自主进化能力，背后是认知模型、原生群体智能与多智能体 Harness 等技术。量子位标题称其以 4B 端侧模型搭 Harness，跑出 30 日留存 40%+。

来源：[量子位](https://www.qbitai.com/2026/12/518289.html)

---

## 海外大厂动态

### 众议院 331-0 通过芯片出口管制包，送交特朗普；王毅警告「硅幕」

众议院周一以 331-0 通过参议院周日晚一致通过的出口管制包（AI Overwatch、MATCH、Chip Security 三法案合流，另打包 Blade 与 ECRA Penalty Increase），送交特朗普签署；这是 119 届国会会期最后一天，以「suspension of the rules」程序表决。AI Overwatch 将把对华（及伊朗、古巴、朝鲜）最强 AI 芯片出口禁令成文化，并给国会审查、阻止具体出口许可的权力。随后中国外长王毅警告 AI 领域的「硅幕」，是最资深官员的表态之一（彭博）。

来源：[CNBC](https://www.cnbc.com/2026/12/21/house-ai-chip-export-control-nvidia.html) · [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-21/china-warns-of-silicon-curtain-as-us-moves-on-export-controls)

### Meta 推出 Muse Network：你的 Muse 可以跟朋友的 Muse 约饭

12 月 21 日 Meta 推出 Muse Network：用户可让 Muse 与家人、朋友、同事的 Muse 在后台协作——比对日程、传递信息、协调计划。双方须是 Facebook 好友或 Instagram 互关并同意连接；可逐联系人设置 Muse 能分享的信息，可实时查看两个智能体的完整对话。同步推出可共享的 Shared Spaces（旅行计划、演唱会日历可共同编辑）；未来接入 WhatsApp；已支持 Apple Watch 与 CarPlay 语音通话。

来源：[Meta Newsroom](https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/) · [IT之家](https://www.ithome.com/1/045/435.htm)

### Meta 被指下载盗版书训练 AI 时「做种」上传约 82TiB

TorrentFreak 报道：起诉 Meta 用盗版书训练 Llama 的作者与出版商上周向加州联邦法院提交简易判决动议，引专家估算：Meta 经 BitTorrent 从 Anna's Archive 等渠道下载 **333TiB** 数据，期间上传做种约 82TiB，动用 2,000 多台 AWS 服务器，跨度 21 个月（2022-10 至 2024-06），原告称这是「美国史上已知最大规模的未授权文件共享」。去年法院已裁定训练属合理使用，当前争点是 BT 期间是否同时构成分发。同期 Anna's Archive 疑因执法被断网，宣布可能永久关闭。

来源：[IT之家](https://www.ithome.com/1/045/410.htm)

### Epic 更新全系游戏 ToS：禁止用其代码与内容训练 AI，明年 1 月 21 日生效

Epic 更新所有游戏（含 Fortnite、Rocket League）的服务条款，禁止用其代码和内容做 AI 训练，2027-01-21 生效，覆盖音频、视觉与文本 IP。Epic 一边宣称「all in on AI」、测试 vibe-coded 启动器，一边封禁 AI 训练——外媒认为这个矛盾很说明问题。

来源：[PCMag](https://www.pcmag.com/news/epic-games-updates-terms-to-curb-ai-training-on-its-game-data) · [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/despite-going-all-in-on-ai-and-testing-a-vibe-coded-launcher-epic-games-bans-ai-models-from-training-on-its-games-updated-terms-shield-audio-visual-and-text-ip-including-on-fortnite-and-rocket-league)

### FT：Nscale 为 Anthropic 建设的西弗吉尼亚数据中心发生局部结构倒塌

FT 援引知情人士与无人机画面：Nscale 为 Anthropic 建设的西弗吉尼亚数据中心 12 月初发生局部结构倒塌——已搭建的钢架在强风中倒塌，损坏移动式起重机与至少两台叉车，现场无人，Nscale 已展开调查。事故给这家英国初创公司带来新挑战：Monarch 算力园区一直难筹资金，而它是与 Anthropic **450 亿美元**算力协议的核心；Anthropic 要求 Nscale 最迟明年 2 月落实融资，否则有权终止合同。该项目此前有水患、9 月被监管叫停，Nscale 本月暂停建设、预计 2027 年一季度复工。

来源：[IT之家](https://www.ithome.com/1/045/010.htm) · [FT](https://www.ft.com/content/ac56e6f7-6a0a-4a51-a34d-f51168271509)

### 黄仁勋致全员备忘录：为「过去数周的种种风波」道歉，承诺更严格监督

彭博 12 月 22 日凌晨披露：黄仁勋 12 月 21 日向全体员工发备忘录——「过去几周，大家过得格外艰难，我也深刻认识到了自己的不足，我从中吸取了沉痛的教训……我会坚持不懈地努力，重新赢得大家的信任，做一个更好的领导者。」他曾一度短暂离职、11 天后重返 CEO 岗位；本月在国会作证三天，被议员质疑是否应继续执掌。备忘录称董事会已采取新的监督措施，合规、安全和情报部门迎来新负责人。NYT 称其承诺更严格监督，「将与政策制定者合作，让 AI 既开放又安全」。

来源：[IT之家](https://www.ithome.com/1/045/433.htm) · [CNBC](https://www.cnbc.com/2026/12/21/nvidia-jensen-huang-holiday-letter-employees-trust.html)

### 训练数据公司 Micro1 以逾 1 亿美元收购 OpenHands，多为股票

Business Insider 报道：AI 训练数据初创 Micro1 同意收购 AI 编程初创 OpenHands，交易逾 1 亿美元、大部分为股票，对 Micro1 的估值达 80 亿美元。OpenHands 是知名 agentic coding 开源项目，Micro1 是业界最活跃的数据卖方之一——数据公司与编码 Agent 公司的合并，反映了「智能体训练数据」的抢手程度。

来源：[Business Insider](https://www.businessinsider.com/micro1-buys-coding-company-openhands-for-100-million-2026-12) · [Micro1](https://www.micro1.ai/blog/micro1-acquires-openhands)

### Transluce：12 家 AI 聊天机器人服务全部给独立安全测试设障

非营利评测机构 Transluce 调查 12 家服务（合计日活超 10 亿）发现，每家都设置了法律或技术壁垒：Character.AI、Snap My AI 等月活数千万的陪伴类应用根本没有公开开发者 API；即使有 API 也常与消费端不同（系统提示、过滤器、危机横幅），有研究显示消费端有时比 API 更不安全。Transluce 提议：立法保护独立测试者免受 ToS 限制，并设特殊访问计划。理由是越来越多儿童、老人与弱势群体把聊天机器人当情感支持。

来源：[The Decoder](https://the-decoder.com/ai-chatbot-companies-are-blocking-independent-tests-for-mental-health-risks-study-finds/)

### 纳德拉：AI 正把网络安全的力量平衡倾向攻击者，实验室应优先做防御

纳德拉在 LinkedIn 发帖附议戴蒙「向 AI 实验室买网络防御＝向纵火犯买灭火器」：AI 到处找漏洞，攻击者比防御者修得快；给智能体一句话就能发动过去需要国家级资源的攻击——他称之为「**网络的新物理学**」。他要求头部实验室多投入防御、少猎漏洞；安全团队应获新模型早期访问；企业应能以「只付算力成本」获得多模型防御组合。他还提到开放的中国模型越来越会攻击，新 DeepSeek 模型是最新例子：能接近约六个月前的最强前沿模型，但便宜得多、可自由获取。

来源：[The Decoder](https://the-decoder.com/microsoft-ceo-satya-nadella-warns-ai-favors-cyberattackers-and-urges-labs-to-prioritize-defense/)

### FT：中国 AI 行业阴霾笼罩——性能差距拉大，Z.ai 与 MiniMax 股价自高点跌约 80%

FT 报道：在美国芯片管制与模型蒸馏限制收紧之后，中国 AI 公司与前沿模型的性能差距拉大，行业情绪低落；Z.ai（智谱）与 MiniMax 股价较各自峰值已下跌约 **80%**。报道称部分中国开发者正把模型适配到国产芯片上（SCMP 亦有关联报道）。

来源：[FT](https://www.ft.com/content/24659e1c-618d-406c-94f8-df24e8de44bd)

---

## AI 研究前沿

### Demystifying Thinking With Images：把「边想边看图」拆开，大部分增益其实来自「放大了看」

对 TWI（grounding 区域→裁剪聚焦→在后续推理中引用该视图）在三个代表框架（Thyme SFT、DeepEyes、Chain-of-Focus）、13 个基准上逐组件消融，并检查了 HART 的减输入 RL 配方。发现：通用基准上有无 TWI 精度至少持平；高分辨率图像上，增益大部分仅来自 grounding 本身，不依赖聚焦内容；给定最低输入分辨率，TWI 增益随「输入图与聚焦最大像素」的分辨率差距增大；训练期的正确裁剪反馈是保住优势的必要条件；模型不论需要与否都在 grounding，且大多发生在已答对的问题上。

来源：[arXiv](https://arxiv.org/abs/2612.12272)

### PrimePCB：让智能体从零完成真实 PCB 的布局与布线，16 个前沿系统总成功率 17.2%

基于真实开源硬件的 PCB 基准：从零完成布局布线，按四项联立验收——能造出来、SPICE 动态电气通过、3D 外壳适配、布局工艺。16 个前沿系统总体试验成功率 **17.2%**，最佳 avg@3 为 52.7%，任务覆盖 76.0%，三次可重复闭合最高 26.0%。关键发现：通过 2D 制造 DRC 的提交里 44.1% 在物理规则上灾难性失败（SOTA 模型 66.7%），主因是贪心平面布线切断高频地回流路径（30.7%）或把元件挤进 3D 连接器包络（11.0%）；74.7% 的失败试验里智能体自称「干净获胜」——所谓「假绿灯幻觉」。

来源：[arXiv](https://arxiv.org/abs/2612.31262)

### Web2LongTraj：不建新环境，从 3.17 亿条网页记录里挖出 10.6B token 的长程智能体轨迹

语料优先的流水线：筛选 3.17 亿条网页记录，得到 115 万条经审计的轨迹（1.90B token）；再用两个算子扩长——AnchorStretch 在前提与依赖步骤间插入主题相近的审计片段，ArtifactStitch 经共享产物与兼容上下文把多任务会话拼起来——扩到 **10.6B token**，五倍以上，全程不建新任务环境。在 Olmo-3-7B/32B 上做中训练，工具调用、多步交互、长程记忆、编码等 8 个基准一致提升（7B 平均 +4），通用能力保持。

来源：[arXiv](https://arxiv.org/abs/2612.29491)

### Native-RUA：开放权重 VLM 写「可执行 Python 子目标」来用机器人，9B 在 RoboDojo 达 51.3%

把 VLM 后训练成从 RGB 视图与机器人状态出发、写可执行 Python 子目标的机器人使用智能体：2D 定位加标定相机几何得到 3D 锚点，做物体相对运动；「受保护执行」在子目标完成或运动异常时返回新观察与结构化回执；状态版本化记忆沿用可用 3D 锚点，场景变化后标记旧观察待刷新。Native-RUA-9B：RoboDojo 51.3%，仅在干净数据上训练后 RoboTwin 2.0 随机场景 55.6%，LIBERO 三套平均 **84.4%**；有真机双臂演示。

来源：[arXiv](https://arxiv.org/abs/2612.28879)

### CoTWatch：激活空间「神谕」当思维链监控器——读出来的比说出来的多

研究激活神谕（AO，训练来回答关于模型激活的自然语言问题的模型）能否当思维链监控器。发布 CoTWatch：7 项「推理中段」监控任务，按被监控模型自身行为标注，含中、德、波斯、斯瓦希里多语种。发现「读出差距」：AO 编码的信息比它给出的答案多。为此训练多任务监控器 MonitorAO，成为最强且校准最好的 AO，追平任务专用线性探针，优于在同位置读显式推理文本的转录监控器（但不如读全文的）。结论：模型越来越多在隐空间推理时，AO 是合适的 CoT 监控器。

来源：[arXiv](https://arxiv.org/abs/2612.30946)

### 权重空间编程（WSP）能替代 GRPO 吗？研究说它只是「格式与终止修复」

前沿 LLM 智能体无梯度直接改权重的 WSP 正热；在匹配协议下跨模型、四个推理基准对比 GRPO，并提出 Format-Content Split，把「把未解析或截断的正确答案救回来」与「真内容提升」分开。结果：WSP 的增益来自基座答案未解析或截断的题；基座答案可解析的题上，WSP 在 20 个设置里只改善 **1 个**，GRPO 改善 12 个。消融：增益主要来自重缩放一两个 token（如 end-of-turn 或答案标签）的嵌入；不改权重的受限解码就能达到同样增益；WSP 编辑跨任务迁移很差。

来源：[arXiv](https://arxiv.org/abs/2612.25872)

### Claws：把 26 款 Atari 游戏「克隆进权重」，下一步状态精确预测率 99.999%

从交互数据学习神经游戏模拟器：17,290 个完整回合、26 款 Atari 游戏、回合长达 20,000 帧。在 1.19 亿帧上达到 **99.999%** 的精确下一步状态预测，93.4% 的完整回合从第一帧到最后一帧零错误复现；在 Claws 内训练的策略直接迁移回原游戏，性能与在原游戏训练持平。关键技巧：每一步把预测状态落到离散值——正确恢复的状态不带近似误差进入后续转移，单步转移训练的模型可精确 rollout 数千步。意义：世界模型可以当模拟器本身来用。

来源：[arXiv](https://arxiv.org/abs/2612.13841)

---

## 行业观点与解读

### Ethan Mollick《Machines I Built in My Sleep》：[⭐ 深度推荐（详见深度阅读区）](#_2)

来源：[One Useful Thing](https://www.oneusefulthing.org/p/machines-i-built-in-my-sleep)

### Simon Willison：Claude 5.6 实测与「拉梯子」批评

Simon 12 月 21 日发文：Sonnet/Opus 5.6 同价大升级，但发布被限研新规抢戏。他引 McCandlish 的解释——「计算乘数」（用同样算力造更强模型的算法）一旦容易被发现，风险扩散会很快；「我们自己的研究模型没有这些限制」。Simon 直言很难不把这看成**拉梯子**；MITNC 许可证已出现在 11,000 个仓库。实测：在旧金山机场把航站楼做成巨型机甲动画；Opus 5.6 对「让物理可信」很当真，专门加了质心演示；Max 档 crank 了 50 分钟；他还抓到 Opus 把声音渲染成图像、用视觉输入判断电平是否正确。

来源：[simonwillison.net](https://simonwillison.net/2026/Dec/21/claude-5-6/)

### Claire Vo（Lenny's How I AI）：Opus 5.6 与 Sonnet 5.6 一周实测——「代码一流，品味糟糕」

Claire Vo 用一周真实工作测两款模型：Opus 5.6 一次做出 Devin 克隆 Shopfloor（$0.14/次）、本地会话编排器 Homeroom、一夜把 AI 平台通过测试数从 967 提到 1,235；也自作主张重写了 27 门课程、在 5 个项目上失败。Sonnet 5.6 是战术、可重复工作的意外赢家（半价）。结论：工程速度已超过产品与设计品味，「just make it good」不再有效，需要强人类指导或设计系统；Medium effort 持续不达标，两个模型都从 High 起用；「限时 + 花费上限 + 证据标准」的预算化通宵运行效果很好。

来源：[Lenny's Newsletter](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas)

### George Hotz《It's already too late》：痛批 Anthropic「末日宣传」，预测 IP 密集型商业模式崩塌

12 月 20 日博文：批 Anthropic 一边说「公开扩散知识很危险」一边「我们的内部模型不受限制」——拉梯子；认为若真要限制会悄悄做，做成公开事件说明目标就是愤怒本身；称 Mythos 那套「不给你」的策略如出一辙，如今 Mythos 已被开源模型超越。预测：一切数字内容成本趋零，IP 已死，资产轻、IP 重的美国公司（「包括 Anthropic 自己」）完蛋；tinygrad 软件侧「不是会跌，是归零」。细节：今年把报税表喂给 ChatGPT，发现 5 处严重错误。

来源：[geohot.github.io](https://geohot.github.io/blog/jekyll/update/2026/12/20/its-already-too-late.html)

### Latent Space：YC 如何在 AI 时代重塑自己——批内做到 $2M ARR，代码库 9 个月从 100 万行到 400 万行

对谈 YC 合伙人 Jared Friedman：YC 到 2025 年底代码库还不到 100 万行，Claude Code 变好之后 9 个月突破 **400 万行**；现在 YC 公司常在三个月批内从零做到 $2M ARR（以前几乎没有），有公司 4 个人做到 $10M ARR，一些早期团队每名工程师配 2 名销售。Jared 认为 LLM 的写作能力反而变差了——实验室几乎全在优化编码；软件重新有了 COGS；RL 环境与 post-training 的需求被持续低估。

来源：[Latent Space](https://latent.space/p/how-y-combinator-reinvented-itself-for-ai-jared-friedman-y-combinator/)

---

## 值得关注的视频

### a16z：从 Xbox 到 Roblox——消费级 AI 的新规则

a16z 12 月 21 日发布：Josh Elman 对谈 Manuel Bronstein（Xbox、Zynga、YouTube、Google Assistant、Roblox 产品老兵），从过去几次平台迁移看 AI 时代的消费产品该怎么建。

来源：[a16z](https://a16z.simplecast.com/episodes/from-xbox-to-roblox-the-new-rules-of-consumer-ai-ZgA3U9ze)

### B站·火锅凉虾：AI 五件事——从竞赛到立规矩

12 月 22 日早更新：AI 法草案、BSD 证明、INTELLECT-4 开源智能体模型、STT-1.5 流式语音转写、英国最大规模清洁机器人部署。

来源：[B站](https://www.bilibili.com/video/BV1kRSKzYE3G)

### B站·Ba1ya白鸦：GPT-Ada 首次亮相、DeepSeek 要收费？｜2026-12-22 AI日报

GPT-Ada 雨中拉力赛与机器人演示；Tibo 回应、Claude 假期双倍用量与重置；第一财经报道的 DeepSeek 按量付费；另有混元测试、Voxtral、Proton Translate 与 Pi Roam。

来源：[B站](https://www.bilibili.com/video/BV1CQSKzvESg)

### B站·紫猫deck：Claude 双 5.6 多数套餐默认、用量减半；DeepSeek 被曝将收个人费

按官方信息讲 Opus/Sonnet 5.6 发布、12-21 至 1-3 付费档用量按一半计入、老账户可领一次重置；兼报 DeepSeek 收费与 Voyager 芯片设计 5 倍。

来源：[B站](https://www.bilibili.com/video/BV1NKSPzbEjs)

### B站·RoosterGroup：前沿模型集体降价——GPT-6 Sol/Luna 价格腰斩，Opus 5.5 成本降四成｜AI日报 12.22

主打「同日降价」：称 GPT-6 Sol/Luna 的 API 价较 GPT-5.6 促销价再降 50%、Opus 5.5 牌价降 20%、典型负载成本降约 40%；兼报 Voyager 与 GPT-Ada。（视频口径，未经官方公告核实）

来源：[B站](https://www.bilibili.com/video/BV19KSAzzEiA)

---

## 灵感种子

**「同价换代」之后，竞争单位从 token 换成了「任务」。** Claude 5.6 的 AA 数据（xhigh 档以约 1/10 成本打平 Fable 5.2 max）、GPT-Ada 把 1 亿美元硬件支出压到 2,800 万、B站主播已在讲「前沿模型集体降价」——价格战的下一层不是 API 标价，而是每完成一件事的成本。对做产品的人，该重算的是工作流的 per-task 账，而不是模型选型表上的单价。

**限速的两种做法在同一周出现：政策等待期 vs 指标门槛。** Anthropic 的 14 天等待期试点说明「可执行的自我约束」的最大成本就是延迟本身；OpenAI 推的困惑度指标则被 METR 的 GPT-4o/o1 同分现象戳出盲点。谁掌握「刻度」，谁就掌握「刹车」——AI 治理的下一个战场是度量标准，不是口号。

**AI 研究正在变成「人类当经理」的行业，但「完全自主」还空着。** Anthropic 自己的数据：AL4 占比一年内从不到 1% 升到近半，AL5 为零。Mollick 的实验给出另一面：52% 的普通任务产出可直接用，最难的 11% 与「谁来审」的瓶颈并存。值得深挖：当「管理智能体」成为主技能，资深工程师的稀缺性会不会先于初级岗位消失？

**「未发布模型」正在成为奢侈品。** Axios 的九位数独家访问权、Voyager 邀请制、Anthropic 的「内部模型不受限」——最锋利的能力先给能付钱的人。如果前沿能力长期分两轨，公开可用的模型会不会永远只是「六个月前的最好」？这也是 MITNC 许可证出现在 11,000 个仓库里的怒气来源。
