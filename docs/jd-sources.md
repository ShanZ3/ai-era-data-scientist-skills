# JD 来源与调研记录

调研时间：2026-12-02。优先采用各公司官方 careers 页面；官方单页无法抓取时，采用完整镜像官方 JD 的招聘聚合页，并注明。

## Meta

岗位样本：

| 岗位 | 方向 |
|---|---|
| Data Scientist, Product Analytics | 通用产品分析（Facebook/Instagram/Messenger/WhatsApp/Oculus） |
| Data Scientist, Evaluations — Meta Superintelligence Labs (MSL) | 前沿模型评测 / 基准科学 |
| Data Scientist, Meta Superintelligence Labs (Safety) | 安全测量、评测与监控 |

关键职责提炼：

- Product Analytics：用定量分析、实验、数据挖掘处理大规模复杂数据；定义并监控核心指标、设定目标、做预测；识别产品机会与杠杆，用洞察驱动路线图；与 Product、Engineering 跨职能协作影响投资决策。
- Evaluations（MSL）：主导评测与基准的科学设计（低偏差、高构念效度）；设计抽样策略与实验框架；做严格的模型误差分析与失效模式深挖；把组织优先级转化为可测量、科学可靠的基准；发表评测研究、开源基准。
- Safety（MSL）：建统计遥测与测量框架检测违规与新兴危害；设计可扩展的模型评测框架；用 human-in-the-loop 与主动学习评测防护措施；用受控实验与灰度发布评估政策与缓解措施；建信号、管道与仪表盘做实时监控。

技能要求提炼：

- 数学/统计等定量领域学位；重实验方向硕士/博士优先。经验门槛：Product Analytics 常见 2+/4+/6+ 年，MSL 岗最低 6 年（PhD 4 年）。
- 硬工具：SQL + Python 和/或 R。
- 2026 年新版 JD 的加分项（AI 素养）：把 AI 工具整合进分析工作流并产生可衡量影响；负责任 AI 实践（风险评估、偏差缓解、质量审查）；prompt/context engineering、agent orchestration 等持续 AI 技能发展。
- Evaluations 岗差异化要求：语言模型评测、心理测量学（psychometrics）或基准科学专长；熟悉 LLM post-training、RLHF 与失效模式；顶会（NeurIPS/ICML/ICLR/ACL）测量/评测方向发表与开源基准贡献。
- Safety 岗差异化要求：不完整 ground truth 下的危害流行率测量、因果推断与根因分析；威胁建模、行为遥测、human-in-the-loop 审核系统经验。

来源：

- https://jobs.accel.com/companies/facebook-2-07d2eb1b-d3ad-4084-93df-74a124ac9233/jobs/73530818-data-scientist-evaluations-meta-superintelligence-labs
- https://datajobs.io/job/data-scientist-1053182
- https://www.snagajob.com/jobs/1067183112
- https://www.indeed.com/viewjob?jk=901e816cecbf544a&from=explorer-jobcards-US

## Google

岗位样本：

| 岗位 | 方向 |
|---|---|
| Product Data Scientist III, Analytics Insights and Measurement | 通用产品 DS（官方 careers 页） |
| Data Scientist, Product, AI Data | 训练数据质量与评测方法论（协作 DeepMind / Cloud AI） |
| Senior Research Data Scientist, GenAI Factuality | Gemini 事实性 |
| Data Scientist / Senior DS, Product, Search AI Experiences | AI Overviews / AI Mode 的测量与评测 |
| Senior Staff Data Scientist, GeminiApp x-Product | Google DeepMind，GeminiApp 产品战略 |
| Staff Research DS, Search AI Product；QuAILE DS；Senior Staff DS, AI Data Intelligence 等 | Search GenAI 测量 / 评测 / 训练数据系列岗 |

关键职责提炼：

- 通用产品 DS：独立负责数据收集、抽取与跨源汇编（SQL/R/Python），校验数据质量；汇报 KPI 支撑业务评审；把分析翻译成产品改进机会并影响特性开发决策。
- AI Data：测量与改进训练数据质量，收集与生成高质量数据，开发评测方法论；定义统计上可靠的数据质量指标；端到端分析并向高管呈现以影响产品方向。
- GeminiApp：与 PM、工程、UX 领导层共定数据驱动的产品战略；把模糊问题转成定义清晰的问题、设计实验、分析大型复杂数据集；开发目标导向的新型指标；构建统计/ML 模型理解用户与个性化体验；把用户洞察反馈回模型。
- Search AI Experiences：为多步、对话式 AI 体验定义成功指标与质量框架（任务完成、效率、信任、满意度）；结合 human eval、auto-rater 与行为信号构建产品质量全景；设计在线实验并给明确发布建议；方法上点名 LLM-based evaluation 与 causal inference。
- GenAI Factuality：开发 human evals 与 autoraters；对 GenAI 做数据分析（evals、performer evals、训练数据、用户日志）；目标是信息寻求类 prompt 的事实性与质量。

技能要求提炼：

- 统计/数学/数据科学/工程/物理/经济等定量学位；Research DS / Staff 级普遍硕士起步（PhD 可抵年限）。经验：中级 5 年（硕士 2 年），Senior Staff 可达 10 年（PhD 8 年）。
- 硬工具：Python、R、SQL + 数据库查询 + 统计分析，为所有岗位统一表述。
- 方法与软技能：统计建模、机器学习、实验设计；能向技术与非技术受众（含高管）讲清复杂概念、用数据故事影响决策；跨职能协作与影响力。
- AI 专项加分：开发 human evals 和 autoraters 的经验；prompting / 训练 LLM 与 agentic LLM 工作流经验；熟悉现代 ML 与 LLM 技术。

来源：

- https://www.google.com/about/careers/applications/jobs/results/90084101893038790-product-data-scientist-iii-analytics-insights-and-measurement
- https://jobs.anitab.org/companies/google-24698/jobs/46521060-data-scientist-product-ai-data
- https://jobs.anitab.org/companies/google-24698/jobs/67679852-senior-research-data-scientist-genai-factuality
- https://builtin.com/job/senior-staff-data-scientist-geminiapp-x-product/8348799
- https://www.wearedevelopers.com/jobs/ext/3915973-staff-research-data-scientist-search-ai-product
- https://jobs.anitab.org/companies/google-24698/jobs/63479032-senior-research-staff-data-scientist-search-ai-mode
- https://jobs.anitab.org/companies/google-24698/jobs/63713507-senior-staff-research-data-scientist-ai-data-intelligence

## Apple

岗位样本：

| 岗位 | 方向 |
|---|---|
| AIML – Sr Data Scientist, Evaluation（Role 200631850） | Evaluation 组织，服务 Siri、Search、Apple Intelligence |
| AIML – Sr Data Scientist, Data and ML Innovation（Role 200632308） | 与基础模型研究员合作，支撑 Apple Intelligence |
| AIML – Data Scientist, Evaluation（Online Metrics & Insights） | 用 LLM 增强的分析做 AI 产品质量洞察 |
| Data Scientist, AI/ML Model Quality | Wallet/Payments 的 ML 与 GenAI 数据质量、可观测性 |
| AI Measurement Scientist, AI Evaluation Platform（官方页） | 全 Apple AI 评估的科学基础 |
| AI Applied Scientist, AI Evaluation Science（官方页） | LLM / Agent 系统评估方法与自助评估工具 |

关键职责提炼：

- 研究与开发评估方法，提升 Siri、Apple Intelligence 等用户-facing 产品质量，并把方法落地为产品工程每天使用的技术。
- 处理大规模复杂数据集，分析全流程含数据采集与质量控制、需求定义、处理与汇报；迭代构建可扩展的分析 pipeline。
- 定义指标与埋点策略评估新功能成败；用统计与 LLM 分析结构化与语言数据，调查全球产品使用、定位产品弱点。
- 基础模型方向：评估并改进基础模型评估技术；研究模型 loss 模式并归因到预训练→SFT→RL 全生命周期；驱动消融实验的可解释性，制定假设驱动的实验策略。
- 数据质量方向：维护 gold-standard ground-truth 数据集；定义数据质量指标（完整性、准确性、时效性、有效性）与 ML 可观测性指标（输出分布、training-serving skew、静默退化、特征漂移）；做 GenAI 工作流遥测分析（输出连贯性、延迟、任务完成率、回归模式）。

技能要求提炼：

- 定量领域高级学位；Evaluation 岗 5 年相关经验，Online Metrics 岗 3+ 年。
- 精通统计数据分析；能设计、执行、分析、解释实验与调查（尤其数据质量、评估与风险评估方向）；能设计并解读 A/B 实验。
- 强编程：SQL 和/或 Spark 做数据查询，Python、R 或 Scala 做脚本；Siri 岗另要求 NumPy/Pandas 与大规模数据 pipeline。
- 能把业务问题翻译成统计问题；能向 DS、工程师、业务伙伴解释困难技术话题（尤其是因果话题）。
- AI 专项：用 prompt engineering 构建 LLM-as-judge 并为其设计 validity framework（校准、偏差检测、IRT 等测量学方法）；检验离线分数能否预测真实用户体验、设计随机审计、制定可辩护的 ship thresholds；定义 training data quality metrics；部署前审计训练数据的系统性偏差与公平性缺口；human evaluation methodology、benchmark 设计与验证（IRT、污染检测）、自动红队为加分项；推动 privacy-first 的分析策略；在 DS 工作流中实际使用 LLM 建工具被列为必备经验。

来源：

- https://jobs.apple.com/en-us/details/200695284/ai-measurement-scientist-ai-evaluation-platform
- https://jobs.apple.com/en-us/details/200695298/ai-applied-scientist-ai-evaluation-science
- https://www.monster.com/job-openings/aiml-sr-data-scientist-evaluation-seattle-wa--678947de-4d78-47bd-abb5-b46b6ed43678
- https://www.monster.com/job-openings/aiml-sr-data-scientist-data-and-ml-innovation-seattle-wa--1478276e-91df-4cd5-9690-219438fe26cb
- https://www.dice.com/job-detail/3122c17a-ab2a-4b46-b700-82144f51cfe5
- https://www.themuse.com/jobs/apple/data-scientist-ai-ml-model-quality

## Microsoft

岗位样本：

| 岗位 | 方向 |
|---|---|
| Data Scientist II, M365 Copilot | Microsoft Turing 团队，M365 Copilot Chat / orchestrator |
| Senior Data Scientist – M365 Copilot, Agents & Platform | Copilot 平台能力与 Agent |
| Senior Data Scientist for Copilot Evals（CADET 团队） | 客户与分析驱动的评估，Copilot 质量测量与决策系统 |
| Senior Data Scientist – M365 Copilot Cadets | 把真实客户反馈转化为评估数据集、rubric 与洞察 |
| Data Scientist / Senior DS – Copilot Studio | AI Agent 构建平台 |
| Senior Data Scientist（AI Operations） | 定义复杂 AI/LLM 系统与 agentic 产品评估框架 |

关键职责提炼：

- 模型驱动功能全周期交付：从概念到生产，涵盖模型开发、评估、指标与 A/B 测试；演进 Copilot orchestrator 的推理、多模态与 Agent 能力。
- 分析全生命周期 ownership：数据发现、研究设计、测量、洞察生成到产品建议；定义 measurement strategy、构建评估数据集、设计实验并把结果翻译为产品建议。
- 用 Python、SQL、KQL 处理客户反馈、文本与多模态日志等大规模数据。
- 深度定量分析识别趋势、诊断用户行为、支撑 product-led growth；与 PM/工程/研究定义指标、衡量成功。
- 评估运营（CADET/Cadets）：撰写 binary-first rubric（7–30 个维度：正确性/完整性、refusal calibration、tool-use 质量、格式/契约、persona/tone、trace hygiene）；构建 grader prompt（few-shot + 反例），目标 ≥80% human-match rate，跟踪 TPR/TNR 并防 reward hacking；把多源反馈（dogfood、VIP 客户、生产 trace）转化为每场景 10–100 个带 prompt 与 golden outputs 的任务；设计结构化 tuple 规模化生成合成数据；测量评估集对生产流量的代表性，为 top intent 设计 quality gates；建 scorecard 连接离线评估与在线指标（DSAT、任务完成、重试、放弃、升级），分析 offline-online agreement 与 grader reliability。

技能要求提炼：

- 微软标准模板：博士 + 1 年 / 硕士 + 1–3 年 / 本科 + 2–5 年 DS 经验；另需通过 Microsoft Cloud Background Check。
- 编程：Python、SQL、KQL（微软特色）；Copilot Studio 岗列 Python、C++ 或 C#；高级岗要求 Hadoop/Spark、CI/CD、Docker、Delta Lake、MLflow、Azure ML、REST API。
- 统计与实验：实验设计、假设检验、因果建模、统计推断；own 实验的 success metrics、guardrails 与结果解释。
- ML 功底：理解 ML 算法与评估技术，含深度学习、强化学习、监督/无监督学习、估计与预测；能用 Azure AI Foundry、LangChain 原型与部署 RAG 工作流。
- 负责任 AI：实施评估 pipeline 与生产监控，确保 security、reliability、robustness 与 responsible AI 标准；数据侧强调 provenance、privacy、PII/policy 意识与 trace hygiene。

来源：

- https://apply.careers.microsoft.com/careers/job/1970393557007477
- https://apply.careers.microsoft.com/careers/job/1970393557041514
- https://www.dice.com/job-detail/cc759edd-7782-422f-880a-24e8a45f7498
- https://jobs.anitab.org/companies/microsoft/jobs/71038717-senior-data-scientist
- https://jobs.anitab.org/companies/microsoft/jobs/63482494-data-scientist
- https://jobs.anitab.org/companies/microsoft/jobs/65241306-senior-data-scientist
- https://jobs.anitab.org/companies/microsoft-2/jobs/99335888-senior-data-science

## 四家共性总览

1. 评估方法论是 AI 时代 DS 的第一职能：评估集、指标、rubric、LLM-as-Judge、人工评估、效度与校准，被四家共同放在职责前列。
2. 实验科学不变且升级：A/B 实验 + guardrails + 离线-在线一致性 + 上线门槛（ship thresholds / quality gates）。
3. 工具底座统一：SQL + Python；Apple 加 Spark/R/Scala，Microsoft 加 KQL 与 Azure 栈。
4. 数据质量前置：训练数据质量指标、ground-truth 数据集维护、漂移与偏差审计成为独立职能域。
5. 产品感与沟通：四家都明文要求把业务问题翻译为统计/评估问题、向非技术伙伴解释因果与不确定性、直接影响路线图与上线决策。
6. 风格差异：Meta 偏测量科学 + 研究发表（MSL 专岗）；Google 分散在产品线、强调方法学与可复用评测工具沉淀；Apple 偏测量学严谨性（心理测量、IRT、validity、隐私优先）；Microsoft 偏客户信号驱动的评估运营（DSAT、生产 trace、覆盖度、质量门禁、规模化 pipeline）。

## 两家先行共性（Meta × Google）

1. 不变的底盘：SQL + Python/R、大规模数据端到端分析、实验设计与评估、指标定义与监控、把分析翻译成产品决策并影响路线图。
2. AI 时代新增层：评测科学（基准设计效度/偏差、抽样、误差分析）；human eval + autorater / LLM-as-judge 体系；训练数据质量与 curation 分析；GenAI 产品成功指标（任务完成、信任、事实性）；安全与负责任 AI 测量；AI 素养本身（prompt/context engineering、agent orchestration）。
3. 组织形态差异：Meta 把 AI-DS 集中在 MSL（Evaluations / Safety 专岗，偏测量科学 + 研究发表）；Google 分散在产品线内（GeminiApp、Search AI、AI Data、Workspace AI），Research DS 线强调方法学开创与可复用评测工具的横向沉淀。
