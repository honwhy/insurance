# Jev：类型化决策层

## 一、Jev 是什么

**Jev** 是 TypeSafe AI 推出的 System One 决策模型：不生成给人读的长文本，而是针对给定 **state（状态）** 和一组 **typed questions（类型化问题）**，直接返回结构化答案（选项、分数、概率、位置框）。其设计哲学是 **AI-powered software**：

- 代码掌控工作流、确定性规则和副作用；
- 模型只负责其中需要“常识判断”或理解非结构化数据的**窄决策**；
- 每个判断原子化、可并行、可阈值化、可审计，结果再由代码组合。

| 对比项 | 传统 LLM Agent | Jev（System One） |
|---|---|---|
| 输出 | 自然语言/JSON 文本，需要解析 | 约束在候选选项/等级内的类型化答案+概率 |
| 角色 | 可能规划、生成、调用工具 | 不做开放规划/长文生成，只做快速判断 |
| 延迟与成本 | 通常秒级、按生成 token 计费 | 官方称多数调用约 100ms 级，问题并行几乎不增加延迟 |
| 不确定性表达 | 常过度自信，需额外校准 | 概率/置信度用于路由到自动、复核或人工 |
| 适合 | 复杂推理、长文生成、对话 | 分类、核验、评分、是否判断、图像定位 |

> 注意：Jev 不是“更便宜的 LLM”，不能拿它替代 LLM 做复杂推理或生成条款解释；它更适合作为 Harness / 业务代码中的**决策原语**。

## 二、四类原语与保险示例

| 原语 | 回答什么 | 返回字段 | 保险示例 |
|---|---|---|---|
| **Choice** | 从固定选项里选哪一个？ | `choice`、`probabilities`、`confidence` | 单证类型分类、案件类型、投诉诉求分类、路由部门 |
| **Score** | 处于哪个等级/程度？ | `score`、`legend`、`probabilities`、`confidence` | 客户情绪、案件复杂度、风险严重度、资料质量等级 |
| **Noul** | 这个命题是否为真？ | `noul`（0–1 概率） | 是否盖章、是否齐全、责任是否清晰、是否存在免责、是否含敏感信息 |
| **Box** | 目标在图像中的位置？ | `box`（top/bottom/left/right，归一化 0–1）、`confidence` | 签章位置、关键字段位置、损伤区域定位 |

### 使用要点

1. **一个问题只问一件事**：不要问“客户是否生气并要求退款”，拆成“是否生气”的 Score/ Noul 和“是否要求退款”的 Noul，在代码里组合。
2. **Choice 配 Companion Noul**：固定选项可能覆盖不了实际输入。同一请求加一个 Noul“现有选项是否覆盖该材料/诉求”，只有 Noul 为“是”才采用 Choice；比加“其他”选项更可靠。
3. **Noul 问法保持高概率=是**：避免反向提问，方便代码和阈值统一。中间区间不要硬掰成是/否，应设计为人工复核或补充信息路径。
4. **Box 必须配存在性 Noul**：Box 总会给一个位置，先问“目标是否存在”，再使用位置。
5. **批量并行提问**：同一 state 的多个问题在一个请求里同时评估，互不影响；增加问题几乎不增加响应时间，成本仅增加少量 token。不要拆成十几次串行调用。
6. **高价值信息放 state 并明确引用路径**：用结构化 JSON，指令里用反引号路径（如 `` `claim.accident.description` ``）指向字段；需要比较的规则/记录也放进 state，不依赖模型记忆。

### 阈值怎么读

- **Noul**：本身就是“是的概率”。官方建议可从 **0.7 / 0.3** 起步：≥0.7 视为是，≤0.3 视为否，中间进入人工。阈值按风险调整：代价高的动作（支付、放行、对外发送）用更高阈值；漏掉代价高的（安全/欺诈信号）用更低阈值。
- **Choice**：通常阈值应设在**所选选项的概率 `probabilities[choice]`** 上，而不是泛泛使用 `confidence`；`confidence` 只是分布集中度的汇总。
- **Score**：当路由依赖某一等级时，看该等级概率；`confidence` 可用于先筛出“分布很散、不要自动处理”的样本。
- **不要拿少量样例过度拟合阈值**：使用独立校准集绘制概率-准确率/风险曲线，按业务代价选择阈值，并留封存集验证。

## 三、常用组合模式

| 模式 | 做法 | 保险示例 |
|---|---|---|
| Speculative fan-out（投机并行） | 一次请求把所有可能用到的问题都问了，代码按实际分支取用 | 车险理赔一次问 14 个责任/单证/限额/欺诈问题 |
| Companion Noul | Choice + “是否存在匹配选项”的 Noul | 医疗票据版式未见过时识别为“不在现有分类内”转人工 |
| Screen with a Noul | 先问一个便宜的 yes/no，通过后再进入昂贵阶段（OCR/LLM/人工） | 先问“材料是否含个人信息”，决定是否进入脱敏管线 |
| Probability / Confidence routing | 按概率/置信度分三路：自动、复核、拒绝/补充 | 小额快赔：高置信自动建议、中间人工、低置信补充材料 |
| Composite scoring | 多个独立 Score 加权组合 | 资料质量 = 清晰度×0.4 + 完整性×0.4 + 一致性×0.2 |
| Collapse duplicates | 对成对材料问“后者是否复制前者” | 理赔重复上传的发票/照片去重 |

## 四、与 Harness 结合：JevAgentHarness 的启示

公开的 JevAgentHarness 研究把 System-1（Jev）与 System-2（LLM）放在同一个 agent 循环里，**按决策点（decision point）决定谁来做决定**：

| 决策点 | 模式 | 含义 |
|---|---|---|
| 工具选择 / 参数 | off / cascade / assist / guard / replace | LLM 决定；Jev 高置信时接管；缩小候选；可否决；或完全替代 |
| 停止 / 反思 / 路由 | guard / trigger / cascade / always | LLM 想结束或反思时由 Jev 检查或触发；强弱模型路由 |
| 记忆读/写 | trigger / cascade / guard / assist | 是否写入/召回、召回哪些 |
| 动作 | cascade / assist / replace / guard | 离散动作选择 |

**重要经验：**

1. **按决策点做收益-风险评估**：Jev 在工具选择/参数填充上能降本提速，但若阈值不对，可能降低成功率；不是“所有点都换 Jev”。
2. **阈值在自身轨迹上校准**：不同模型/任务/状态分布下阈值不同；使用 shadow 模式收集 Jev 与 LLM 的对照数据后拟合。
3. **统一账本**：记录每次 System-1/System-2 调用成本、token、延迟、决策点和结果，便于计算“节省是否值得”。
4. **失败策略要明确**：Jev 服务失败/超时是按 fail-open（回退 LLM/人工）还是 fail-closed（暂停），需按风险设定；保险高风险场景默认更保守。

## 五、保险场景问题库示例

### 1. 理赔受理与快赔 gate

```python
from typesafe_sdk import Choice, Noul, Score, TypeSafeClient

questions = {
    # 责任与单证
    "covered": Noul(instructions="Is the loss covered under `policy.coverage`?"),
    "exclusion_applies": Noul(instructions="Does any exclusion in `policy.exclusions` apply to `claim.facts`?"),
    "docs_sufficient": Noul(instructions="Are `claim.documents` sufficient to adjudicate the claim as-is?"),
    "liability_clear": Noul(instructions="Is liability clear from `claim.accident` and `claim.documents`?"),
    "amount_within_limit": Noul(instructions="Is `claim.amount` within the applicable coverage limit?"),
    "line_items_consistent": Noul(instructions="Do the line item amounts in `claim.line_items` sum to `claim.amount`?"),
    # 风险信号
    "fraud_indicator": Noul(instructions="Do `claim.facts` contain indicators that warrant a fraud review?"),
    "needs_human": Noul(instructions="Should this claim be routed for human review before any payout?"),
    # 路由
    "claim_type": Choice(
        instructions="What is the primary type of `claim.accident`?",
        criteria={
            "single_vehicle_damage": "Only the insured vehicle is damaged, no injury.",
            "two_vehicle_collision": "Collision involving another vehicle, no injury.",
            "injury": "Any person is injured.",
            "property_damage": "Damage to third-party property other than vehicles.",
        },
    ),
    "claim_type_covered": Noul(instructions="Do the options in `claim_type` cover the actual situation?"),
    "severity": Score(
        instructions="How complex or severe is `claim.accident`?",
        criteria=[
            "Minor and clearly documented.",
            "Moderate: some missing details or conflicting facts.",
            "Complex: injury, dispute, large amount, or suspected fraud.",
        ],
    ),
}
```

代码侧组合（示意）：

```python
answers = response.answers
hard_ok = (
    policy_active and claim_amount <= FAST_TRACK_LIMIT
    and payee_matches_insured and not duplicate_report
)

aje = answers["claim_type_covered"].noul >= 0.85 and answers["claim_type"].probabilities.get("single_vehicle_damage", 0) >= 0.85

fast_track_candidate = (
    hard_ok and aje
    and answers["covered"].noul >= 0.90
    and answers["exclusion_applies"].noul <= 0.10
    and answers["docs_sufficient"].noul >= 0.85
    and answers["liability_clear"].noul >= 0.85
    and answers["amount_within_limit"].noul >= 0.95
    and answers["line_items_consistent"].noul >= 0.95
    and answers["fraud_indicator"].noul <= 0.15
    and answers["needs_human"].noul <= 0.20
)
# 只生成“待人工签批”的快赔建议；不自动拒赔、不跳过支付前人工复核
```

### 2. 单证分类与质检

```text
doc_type: Choice (身份证/行驶证/驾驶证/合格证/购车发票/医疗发票/诊断证明/费用清单/事故认定书/维修清单/其他)
doc_type_covered: Noul
readable: Noul
pages_complete: Noul
signature_present: Noul
stamp_present: Noul
stamp_box: Box
duplicate_of_existing: Noul
```

### 3. 核保资料与风险提示

```text
missing_material_type: Choice (身份证明/行驶证/合格证/购车发票/验车报告/财务报表/现场照片/无)
missing_material_covered: Noul
usage_conflict: Noul
high_risk_signal: Noul
risk_level: Score (标准/关注/高风险)
```

### 4. 客服与质检

```text
intent: Choice (咨询/查询/报案/续保/批改/退保/投诉/其他)
intent_covered: Noul
wants_human: Noul
complaint_or_regulator_risk: Noul
emotion: Score (平静/不满但理性/愤怒或威胁流失)
contains_prohibited_language: Noul
```

## 六、公开实验数据：低方差对理赔可审计性的意义

TypeSafe 公开的“车险理赔 14 个 Noul 自洽性”cookbook（2026-11 数据，使用 `jev-1.14.0`，40 个边界车险案件版本，每个条件下重复 15 次）报告：

- 每个案件的 14 个 Noul 问题中取“最不稳定问题”，Jev 的决策翻转率平均约 **3.8%**，最差案件 **8.4%**，40 个案件中没有一个超过 10%；
- 参与测试的多种通用 LLM 条件平均为 **6.2%–34.8%**，部分案件最不稳定问题超过 50%；GPT-6.1 Terra（reasoning）平均 6.2%，但仍有 6/40 案件超过 10%；
- 示例请求中 Jev 平均每次调用约 97ms、约 $0.000045，而 LLM 条件为 1.7–16.4 秒、成本高若干数量级。

**正确解读**：这是厂商公开 cookbook、使用美国车险示例与小样本任务集（40 个案件），不是独立审计或中国车险生产基准；但它说明两点：

1. 对“同一案件重复处理”要求高的理赔流程，除了准确率，还必须测**自洽性/稳定性**；
2. 低延迟、低成本的决策层可以让“每个案件问 14 个原子问题并留存概率”在工程与经济上可行。

## 七、局限与反模式

- **不适合开放式规划与长文生成**：不要用它写查勘报告或生成条款解释，交给 LLM + 引用校验。
- **问题写得不好，概率就没有意义**：宽泛、含糊、双重条件的问题会降低可靠性；必须原子化、明确边界，必要时写 `criteria` 的正反例。
- **模型本身不是合规免责**：Jev 输出仍可能受数据漂移、问题歧义、对抗输入影响，仍需人工复核高风险决定、监控与审计。
- **不能外包合规责任**：外部 Jev 服务涉及外包与数据安全要求；敏感字段需脱敏/令牌化或采用合规部署方式。
- **阈值不可照搬**：不同险种、地区、案件结构、风险偏好下阈值不同；必须本地校准并留档。
- **不要用“省掉人工”做唯一目标**：Jev 的价值是让人的时间集中在真正需要判断的案件上，同时让自动路径可解释、可复现。

## 八、落地步骤

1. **画出流程和人工复核点**：先明确哪些决定必须人做，哪些可自动建议/自动路由。
2. **列出原子问题清单**：每个问题选类型（Choice/Score/Noul/Box），定义正反例与代码动作。
3. **定义 state schema**：只给问题所需字段；规则、历史、条款片段作为 state 传入，不靠模型记忆。
4. **影子运行**：Jev 与 LLM/人工并行，收集概率、真实结果、人工覆盖。
5. **校准阈值与评估**：按风险分层设定阈值；测准确率、召回率、灰区比例、推翻率、自洽性、公平性、成本/延迟。
6. **上线与监控**：问题与阈值配置单一代码文件管理、版本化；监控漂移、异常概率分布、灰区比例和人工推翻率；定期重新校准。
7. **与 Harness 集成**：把 Jev 调用封装成工具，经统一网关、统一账本；失败按风险策略回退。

## 九、检查清单

- [ ] 每个问题只判断一件事，且高概率方向与代码语义一致。
- [ ] Choice 带 companion Noul；Box 带存在性 Noul。
- [ ] 阈值按动作风险分级，中间区间有人工/补充路径。
- [ ] 问题、criteria、阈值集中在可审查配置文件；有版本与变更审批。
- [ ] 自洽性、校准、公平性、漂移与人工推翻率纳入监控。
- [ ] 高风险决策不自动拒赔/定价/支付，保留人工最终决定与证据链。
- [ ] 输入已脱敏，未将姓名/身份证号/手机号/银行卡号等用于模型训练优化。

## 十、关联文档
- [[08-Harness工程-智能体运行框架]]
- [[03-理赔环节AI应用]]
- [[04-单证与影像AI应用]]
- [[02-承保环节AI应用]]
- [[09-RSI-自进化与评测闭环]]
- [[13-AI合规治理与安全红线]]
- [[14-术语表与参考来源]]
