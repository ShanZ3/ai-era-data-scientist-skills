# AI 时代 Data Scientist 能力对标与 Skill 体系

对标 Meta、Google、Apple、Microsoft 四家科技大厂在 AI / 大模型方向的 Data Scientist 岗位 JD（2026-12 调研），把岗位职责按**功能域**划分，蒸馏为 **13 个可自评、可练习、可面试对标的 skill**，每个 skill 一个目录。

## 一句话结论

传统 DS 的底盘（SQL、Python、统计、实验、指标、沟通）四家全部保留且无一打折；AI 时代真正新增的是**评估科学**这一层——LLM 评测与基准、人工评估与 LLM-as-Judge、GenAI 产品测量、训练数据质量、安全测量——这也是四家近两年新设专岗（Meta MSL Evaluations/Safety、Google AI Data 与 Research DS、Apple AI Measurement、Microsoft Copilot Evals/CADET）集中的地方。

## 功能域与 Skill 目录

| 功能域 | Skill |
|---|---|
| A 数据基础 | [01 SQL 与大规模数据处理](skills/01-sql-and-large-scale-data/SKILL.md) ｜ [02 Python 分析与数据管道工程](skills/02-python-analytics-engineering/SKILL.md) |
| B 统计与实验科学 | [03 统计分析与建模](skills/03-statistics-and-modeling/SKILL.md) ｜ [04 实验设计与因果推断](skills/04-experimentation-and-causal-inference/SKILL.md) |
| C 产品与指标 | [05 指标体系与产品分析](skills/05-metrics-and-product-analytics/SKILL.md) ｜ [06 GenAI 产品测量](skills/06-genai-product-measurement/SKILL.md) |
| D 评估科学 | [07 LLM 评测与基准科学](skills/07-llm-evaluation-and-benchmark-science/SKILL.md) ｜ [08 人工评估与 LLM-as-Judge](skills/08-human-eval-and-llm-as-judge/SKILL.md) |
| E 训练数据 | [09 训练数据质量与 Curation](skills/09-training-data-quality-and-curation/SKILL.md) |
| F 安全与责任 | [10 安全与负责任 AI 测量](skills/10-safety-and-responsible-ai-measurement/SKILL.md) |
| G 模型理解 | [11 ML 与 LLM 基础理解](skills/11-ml-and-llm-foundations/SKILL.md) |
| H 影响力 | [12 沟通、数据叙事与跨职能影响](skills/12-communication-and-influence/SKILL.md) ｜ [13 AI 增强的分析工作流](skills/13-ai-augmented-analytics-workflow/SKILL.md) |

每个 SKILL.md 包含：一句话定义、四家 JD 对标依据、核心能力点、L1–L3 能力分级、产出物与证据、自评清单、面试高频考察。

## 文档

- [对标矩阵](docs/benchmark-matrix.md)：四家 × 13 skill 的要求强度一览，附学历与经验门槛速览。
- [JD 来源与调研记录](docs/jd-sources.md)：样本岗位、职责与技能提炼、来源链接。

## 使用方式

1. **自评**：逐个打开 SKILL.md，对照 L1–L3 分级与自评清单给自己定位，找出与目标岗位的差距。
2. **补强**：优先补"底盘层有缺口"的，其次补 AI 新增层（07、08 是当前性价比最高的两项）。
3. **面试**：每个 skill 末尾的面试高频题来自 JD 职责的反向提炼，可直接当题库自测。
4. **作品证据**：按每个 skill 的"产出物与证据"准备可展示的案例，面试与晋升都用得上。

## 调研说明

样本为四家在 2026 年 12 月前后公开的 Data Scientist 岗位 JD，优先官方 careers 页面，官方单页不可抓取时采用完整镜像官方原文的聚合页并交叉核对。岗位会上下线，本仓库记录的是调研时点的快照与提炼结论，链接见 docs/jd-sources.md。
