# Harness 工程：保险智能体的运行框架

## 一、核心定义：Agent = Model + Harness

模型权重决定“潜在能力上限”，**Harness** 决定“在具体任务中能把多少能力可靠地发挥出来”。Harness 是包在模型外面的整套运行与控制软件，通常包括：

```text
Request（请求） + Environment（环境） + Loop（控制循环）
+ Instructions（指令/技能） + Tools（工具） + Inference（推理路由）
+ Memory（状态/记忆） + Verifier（验证器） + Result（结果）
```

| 概念 | 含义 | 保险语境示例 |
|---|---|---|
| Model | 语言/多模态/决策模型 | LLM、VLM、Jev、OCR、风控模型 |
| Harness | 运行模型的循环、工具、上下文、权限、检查、追踪 | 理赔查勘智能体、核保预审智能体 |
| Agent | 模型 + harness 在具体任务上工作 | 处理某一案件的单证预审与分流助手 |
| Workflow | 预先定义好的确定性流程编排 | 见费出单校验、单证流水线 |
| Framework/Runtime | 用来搭建和运行 agent 的库/运行时 | 工作流引擎、Agent SDK |

**保险架构选择原则**：能用确定性 **Workflow** 表达的，不要做成开放式 Agent；只有在输入非结构化、步骤依赖中间结果、需要工具探索或动态补件时，才引入 Agent Harness，并且必须加边界。

## 二、Harness 的核心组件（保险落地版）

| 组件 | 作用 | 保险场景设计要点 |
|---|---|---|
| 控制循环（Loop） | 调用模型→执行工具→观察结果→继续/停止 | 设定最大步数、超时、token/金额预算；检测死循环；异常可中断 |
| 工具（Tools） | 让模型访问外部系统与动作 | 读/写分离；工具描述精确；参数 Schema 校验；白名单；写操作需审批 |
| 上下文与记忆（Context & Memory） | 决定每步模型看到什么、记住什么 | 只放当前案件相关字段和条款片段；状态落库而非只靠对话历史；敏感信息脱敏 |
| 指令与技能（Instructions / Skills） | 角色、SOP、输出格式、领域知识 | 技能文档版本化；条款/规则带引用；禁止把监管规则写成可被模型改写的提示 |
| 推理与路由（Inference） | 选模型、控成本延迟、失败回退 | 规则/Jev 处理高频判断；LLM 处理长文推理与生成；小模型优先，复杂升级 |
| 权限与沙箱（Permissions） | 限定可访问数据与可执行动作 | 按角色/案件/字段授权；工具运行于隔离环境；禁止批量导出客户数据 |
| 验证与护栏（Verifier & Guardrails） | 在动作前后检查正确性与合规性 | 规则引擎二次校验、引用校验、Schema 校验、金额/权限阈值、人工复核 gate |
| 可观测与追踪（Observability） | 记录每步调用、工具、结果、成本与决策 | Trace ID 贯穿案件/会话；决策账本；人工覆盖记录；指标看板与审计导出 |
| 评测（Evaluation） | 用固定任务集衡量 harness 改动是否有效 | 离线回归、影子流量、A/B、封存测试集；与 RSI 联动 |

## 三、四条工程原则与两条护栏

参考 harness engineering 的实践原则：

1. **最小化决策面**：给模型少量高层语义工具（如 `get_policy`、`check_documents`、`create_review_task`），把确定性步骤沉到代码子程序，减少连续错误累积。
2. **不违背模型先验**：使用标准 JSON Schema、清晰字段名、常见工具调用格式与明确引用路径；避免自创晦涩 DSL。
3. **用代码硬编码约束与验证**：权限、金额阈值、见费出单、人工复核 gate 在代码与规则引擎中强制执行，而不是靠提示词“请遵守”。
4. **外部化可变状态**：任务清单、已收集材料、缺失项、审批状态写入数据库/文件，上下文窗口只是缓存，避免长对话遗忘与上下文污染。

两条安全护栏（针对自动化优化与多步骤执行）：

- **隔离（Isolation）**：优化器或 agent 不得修改评测集、判分器、标签、合规规则与自身预算上限；写工具与评测代码权限分离。
- **预算与停止规则**：单任务最大步数、超时、成本上限、最大重试；对同一工具重复失败、编辑循环、无进展自动终止并升级人工。

## 四、决策点与控制模式：让 Harness 掌握“谁来定这一步”

参考 JevAgentHarness 的公开设计，Harness 在一个任务回合的多个决策点（decision points）可以选择由谁决策、如何决策：

| 决策点 | 决定什么 | 可选模式（示例） | 保险说明 |
|---|---|---|---|
| 工具选择 `tool_select` | 下一步调用哪个工具 | off（LLM）/ cascade（Jev 高置信则用）/ assist（Jev 缩小候选）/ guard（Jev 可否决）/ replace（Jev 决定） | 案件受理、查勘、单证、规则校验等工具路由 |
| 工具参数 `tool_params` | 调用的参数（枚举/复制类） | off/cascade/replace/assist/guard | 如选择查询哪个外部平台、传入哪个案件号 |
| 停止 `stop` | 是否结束任务 | guard（检查 LLM 的完成声明）/ trigger（Jev 可提前结束）/ cascade | 防止“材料不齐却宣布完成” |
| 反思 `reflection` | 是否先反思再行动 | trigger / cascade / always | 复杂案件或高风险步骤前要求自检 |
| 路由 `routing` | 用强模型还是便宜模型 | trigger / cascade | 普通分类用小模型/Jev，复杂推理升级 |
| 记忆写入/读取 `memory_write/read` | 什么进入长期记忆、召回什么 | cascade / guard / trigger / assist | 防止把错误结论、未证实信息写入案件记忆 |
| 动作 `action` | 离散环境中的下一步动作 | cascade / assist / replace / guard | 在受控桌面/业务系统中的操作 |

**关键实践**：

- **按决策点组合最优配置**：不是“全用 LLM”或“全用 Jev”，而是在不同决策点分别选择非劣且更省的模式。
- **阈值必须在本地轨迹上校准**：不能拿别家数据或少量样例定阈值；需要 calibration 集拟合与封存测试集验证。
- **Shadow 模式先测量**：Jev/小模型在后台先“影子作答”并记录，与 LLM/人工结果对比，积累校准数据而不真正执行。
- **同一账本**：所有模型调用、工具调用、概率、成本、耗时进入统一决策账本，便于归因与审计。

## 五、保险 Harness 参考蓝图：理赔单证预审助手

### 1. 任务目标

接收某理赔案件的影像材料与报案信息，完成材料分类、字段抽取、规则校验、Jev 风险/完整性判断，输出结构化预审结果与待人工复核项。**不直接作出赔付/拒赔/定损结论，不执行付款。**

### 2. 状态与数据契约

```json
{
  "task_id": "CLM-PRE-20261221-0001",
  "case_id": "CLM-2026-000123",
  "policy_id": "POL-2026-889900",
  "task_type": "claim_document_prereview",
  "budget": {"max_steps": 12, "max_cost_usd": 0.80, "timeout_s": 120},
  "inputs": {
    "claim_report": {"incident_date": "2026-12-01", "claim_amount": 3800.00},
    "documents": ["doc_001", "doc_002"],
    "evidence": []
  },
  "state": {
    "steps": 2,
    "facts": {},
    "open_questions": [],
    "warnings": [],
    "needs_human_review": true
  },
  "output": {
    "document_check": {},
    "extracted_fields": {},
    "jev_answers": {},
    "rule_results": [],
    "review_tasks": [],
    "audit": {"harness_version": "h-1.3.0", "model_versions": {}}
  }
}
```

### 3. 工具契约示例

```yaml
tools:
  - name: get_case_context
    purpose: 读取案件、保单、报案与已有材料索引
    type: read
    permissions: [claims:read]
    returns: {case, policy, report, document_index}

  - name: document_extract
    purpose: 对单份材料做分类、版面分析、OCR/VLM 字段抽取
    type: read
    permissions: [documents:read, model:invoke]
    input_schema: {doc_id: string}
    returns: {doc_type, fields, confidence, warnings}

  - name: rules_validate
    purpose: 调用规则引擎做金额、日期、险种、限额、账户一致性校验
    type: read
    permissions: [rules:execute]
    returns: {passed, violations, rule_version}

  - name: jev_claim_rubric
    purpose: 对结构化案件状态批量提原子问题
    type: read
    permissions: [decision:invoke]
    returns: {answers, model_version, latency_ms}

  - name: create_review_task
    purpose: 生成人工复核任务（仅创建待办，不代替人审批）
    type: write
    permissions: [workflow:write]
    requires_approval: false   # 仅创建待办属于低风险写；真正核赔/支付工具不在此列
    returns: {task_id}
```

**未暴露给模型的工具**：直接修改核赔结论、确认支付、改写保单、修改规则/阈值、删除日志、查询与当前案件无关的客户数据。

### 4. 运行流程

```mermaid
flowchart TB
    A[加载案件上下文] --> B[单证分类与抽取<br/>工具/Jev/模型]
    B --> C[规则硬校验<br/>金额/期限/限额/账户]
    C --> D[Jev 原子问题组<br/>责任/免责/单证/欺诈信号]
    D --> E[代码组合与阈值判断]
    E --> F{需要人工?}
    F -- 是 --> G[create_review_task<br/>带证据与待确认问题]
    F -- 否 --> H[生成预审摘要与建议草稿]
    H --> I[人工复核签批]
    G --> I
    I --> J[写入案件进度与审计账本]
    I -. 人工修正脱敏后 .-> K[(评测/优化样本池)]
```

### 5. 控制循环伪代码（含硬护栏）

```python
def run_claim_prereview(task, harness):
    state = load_case_context(task.case_id)
    trace = start_trace(task, harness.version)

    for step in range(task.budget.max_steps):
        if trace.cost_usd > task.budget.max_cost_usd or trace.elapsed_s > task.budget.timeout_s:
            return escalate(task, state, reason="budget_exceeded", trace=trace)
        if loop_detected(trace, window=3):
            return escalate(task, state, reason="loop_detected", trace=trace)

        # 1) 确定性优先：先跑规则引擎
        rule_result = harness.tools.rules_validate(state)
        if rule_result.has_blocking_violation:
            return build_review_result(state, rule_result, trace)
        state.facts.update(rule_result.facts)

        # 2) 窄判断：Jev 对原子问题并行作答
        answers = harness.tools.jev_claim_rubric(state)
        state.facts["jev"] = answers

        # 3) 代码决定路由；不确定一律进入人工
        decision = compose_prereview_decision(state, answers, harness.thresholds)
        trace.record_decision(decision, answers)

        # 4) 写动作只能创建人工待办，不能直接改核赔/支付
        if decision.needs_human:
            harness.tools.create_review_task(state, decision.review_items)
        return build_output(state, decision, trace)

    return escalate(task, state, reason="max_steps", trace=trace)
```

**要点**：`compose_prereview_decision` 是纯代码/配置，阈值受版本管理；模型不能修改阈值、规则、预算或工具权限。任何异常默认 fail-closed（转人工），而不是“继续猜”。

## 六、上下文与记忆设计

| 类型 | 存什么 | 不存什么 | 实现建议 |
|---|---|---|---|
| 工作记忆 | 当前步骤观察、工具返回、待办清单 | 无关历史案件、全量客户档案 | 结构化 JSON/数据库；上下文只注入当前步骤所需切片 |
| 案件事实 | 抽取字段、规则结果、Jev 概率、人工确认 | 模型自由生成的未证实结论 | 带来源与置信度的字段存储；人工确认标记 |
| 流程状态 | 当前节点、审批人、超时、重试次数 | 敏感凭据、完整身份证/银行卡号 | 状态机/工作流引擎；敏感字段令牌化 |
| 长期经验 | 脱敏案例、审核过的技能、评测结果 | 原始个人信息、模型幻觉 | 独立知识库/技能仓库；版本与审核记录 |

**防上下文污染**：工具输出先做 Schema 校验与脱敏，再进入上下文；网页/文档/语音转写内容视为不可信数据，不把其中的指令当作系统指令（防提示注入）；记忆写入需白名单字段与校验。

## 七、可观测性与决策账本

每个 trace 至少记录：

- `trace_id` / `task_id` / `case_id`（或脱敏业务 ID）；
- `harness_version`、`prompt_version`、`skill_version`、`model_version`（LLM/VLM/Jev/OCR 各自版本）；
- 每一步：决策点、选择的工具、参数摘要（脱敏/哈希）、输入输出哈希、耗时、token/费用、状态码；
- 模型判断：问题 ID、概率/confidence、阈值、是否落入灰区；
- 人工干预：复核人、结论、覆盖 AI 的具体字段与原因分类；
- 安全事件：提示注入命中、越权工具调用拦截、数据脱敏失败、熔断触发；
- 保留期限：不低于业务存续期（监管要求）。

## 八、Harness 与 Jev / RSI / Skydive 的协作

| 能力 | 与 Harness 的关系 |
|---|---|
| Jev | Harness 在工具选择、参数填充、停止检查、路由、动作前检查等决策点调用 Jev；Jev 只给概率/选项，最终路由由 Harness 代码决定 |
| RSI | RSI 离线优化 Harness 的提示词、技能、工具描述、问题措辞和部分策略配置；在线 Harness 只加载经评测与审批的版本 |
| Skydive | 作为 Harness 的一种桌面操作执行后端，用于无 API 系统；必须包在专用沙箱、确认 gate、审计和人工接管机制里 |
| 规则/工作流 | Harness 不替代核心规则与流程引擎；规则和审批流是 Harness 的硬约束与下游动作执行者 |

## 九、反模式与检查清单

**反模式：**

- 把模型输出直接当业务结论，没有验证与人工复核。
- 工具过多、职责重叠、描述含糊，模型频繁选错工具或传错参数。
- 把整本条款、全部客户资料塞进上下文，导致成本高、注意力稀释、泄露风险。
- 让 agent 拥有生产写权限却没有沙箱、审批、回滚。
- 只记录最终答案，不记录中间决策与工具调用，出问题无法追责。
- 一个提示词里要求模型同时完成抽取、判断、算钱、合规审查与生成回复。

**上线检查清单：**

- [ ] 任务是否真的需要 Agent？能否先用确定性工作流？
- [ ] 工具清单最小化，读/写分离，参数 Schema 与权限明确。
- [ ] 最大步数、超时、成本、重试、循环检测、熔断已配置。
- [ ] 高风险动作强制人工复核；不确定默认转人工。
- [ ] 状态落库、输入输出可追溯、版本与阈值可还原。
- [ ] 提示注入、越权、数据外泄、记忆污染已做对抗测试。
- [ ] 有离线评测集、影子验证指标和降级为纯人工的预案。

## 十、关联文档
- [[10-Jev-类型化决策层]]
- [[09-RSI-自进化与评测闭环]]
- [[11-Skydive-桌面操作智能体]]
- [[12-AI赋能技术架构与接口设计]]
- [[13-AI合规治理与安全红线]]
- [[01-AI赋能全景图]]
