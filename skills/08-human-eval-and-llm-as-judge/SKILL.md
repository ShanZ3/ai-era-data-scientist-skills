# 08 · 人工评估与 LLM-as-Judge

> 功能域：D 评估科学 ｜ 四家共识度：★★★★★（四家 JD 均出现具体方法与量化标准）

## 一句话定义

设计可信的人工评估协议（rubric、标注流程、质控）与自动评估器（LLM-as-Judge / autorater），并持续校准两者的一致性，让"人觉得好"可以被规模化测量。

## 对标 JD 依据

- **Google**（GenAI Factuality）：优先资质直接写明"开发 human evals 和 autoraters 的经验"；职责含 human eval 模板与 autorater 等评估开发。
- **Microsoft**（M365 Copilot Cadets，最具体）：撰写 binary-first rubric，覆盖 7–30 个维度（正确性/完整性、refusal calibration、tool-use 质量、格式/契约、persona/tone、trace hygiene）；构建 grader prompt（few-shot + 反例），目标 ≥80% human-match rate，在留出集上跟踪 TPR/TNR 并防 reward hacking；组织供应商标注冲刺与现场校准。
- **Apple**（AIML Evaluation）：明确要求用 prompt engineering "building LLMs as judges"；Evaluation Science 岗把 human evaluation methodology（协议设计、质控）、LLM-as-judge（校准、rubric 设计、去偏）列为加分项。
- **Meta**（MSL Safety）：用 human-in-the-loop 与主动学习扩展防护措施的离线 + 在线表现评测；熟悉 human-in-the-loop 审核系统。

## 核心能力点

- Rubric 设计：维度拆解（先二元判定再细分）、判定标准可操作化、正反例库；维度间独立性与覆盖度权衡。
- 人评协议：标注员招募与培训、双盲与随机化、一致性指标（Cohen's κ / Krippendorff's α）、分歧仲裁与金标题质控。
- Judge 构建：grader prompt 工程（few-shot、反例、思维链与结构化输出）、模型选型实验、用留出集跟踪 TPR/TNR 与 human-match rate。
- 校准与去偏：位置偏差、长度偏差、自我偏好等 judge 偏差的检测与缓解；judge 与人评的定期再校准与漂移监控。
- 防作弊：reward hacking 的形态识别（迎合 judge 的表面特征），用对抗样本与审计抽查守住评估完整性。

## 能力分级

| 级别 | 标准 |
|---|---|
| L1 基础 | 能按既有 rubric 做标注/质检，能运行既有 judge 并解读一致性指标 |
| L2 熟练 | 能独立设计 rubric 与人评协议，训出一个 human-match rate 达标的 grader 并维护其留出集 |
| L3 专家 | 能建立组织级的人评 + 自动评测体系与校准机制，主导 judge 偏差与 reward hacking 的治理 |

## 产出物与证据

- 一套 rubric 文档（含维度定义、正反例、边界案例裁定）。
- 一个 grader 的校准报告：human-match rate、TPR/TNR、主要分歧类型与改进动作。

## 自评清单

- [ ] 我写 rubric 时先想"判定是否二元可操作"，而不是堆形容词
- [ ] 我报 judge 成绩时用留出集，并同时报 TPR 与 TNR
- [ ] 我能列举至少三种 LLM-as-Judge 的已知偏差及缓解办法
- [ ] 我处理过标注分歧，并能区分"标注员错了"和"rubric 本身模糊"

## 面试高频考察

- "让你给客服回复质量建一套自动评估，你怎么做？"——rubric → 人评金标 → grader → 校准闭环。
- "Judge 和人评一致性只有 65%，你怎么排查？"
