# 03 · Action 切换/准入准出配置文件设计要求（硬约束）

**版本**：V1.0　**日期**：2026-12-08
**读者**：网页版 GPT（设计者）、框架团队、运控策略集成、安全/测试、本地实施 Agent。
**性质**：**要求**，不是答案。它规定"配置设计必须满足什么"；文件如何拆分、字段如何命名、谓词如何表达由你裁决，但不能降低这些要求。

---

## 0. 一句话

这不是"把 Excel 的列名换成 YAML"，而是设计一份**可生成、可校验、可执行、可回放**的 Action 切换契约：框架按它判断一条 Action→Action 边能否被受理、如何等待、何时交接、失败去哪；运控按它维护准入准出；测试按它构造负向用例；本地 Agent 按它改 `build.py` 和 Excel。

---

## 1. 范围

### 1.1 在范围内

- **Action 节点**：身份、形态、类别、控制方式/范围、所有权、入口/出口条件、可中断性、失败去向、调用方权限、终端/锁存、状态、关键参数引用。
- **Transition（边）**：from/to、event、kind、initiator、源退出、目标准入、边附加条件、Profile、超时、拒绝/等待、失败分流、上下文、状态、来源。
- **Profile**：7 种内部交接机制的数据化参数与准入/退出行为。
- **Guard/谓词**：状态信号目录、条件表达式（数据化）、阈值/单位/新鲜度/迟滞、复用、未知值。
- **RecoveryRules**：公共异常规则展开、重叠选择、优先级/互斥、锁存/复位、安全旁路。
- **状态机/事件/所有权**：请求→准入→退出等待→交接→进入→稳定→运行，以及 ABORT/FAULT/SAFE。
- **校验/生成**：JSON Schema + 语义校验 + 错误码；Excel→配置映射；`build.py` 实施清单。
- **版本/迁移/可观测**：schema 版本、配置版本、加载日志、错误定位、回放字段。

### 1.2 不在范围内（可引用，但不要重新设计）

- RobotProfile / HardwareIO / Calibration / PolicyManifest / ObsSpec / ActionSpec 的逐关节解码（T1 参考文档里有，但本任务只到"Action 切换需要的最小引用"）。
- 框架 C++ 类设计、线程/进程、ROS2 节点拆分；只给"框架必须提供的 hook / 最小改动"。
- 训练算法、Sim2Real、导航/感知/语音/业务编排。
- 具体标定数值、增益、阈值、超时（未冻结；示例标 `[假设]`）。
- 机器人实时控制实现；本仓库不是运行时。

---

## 2. 硬性要求（C1–C16）

| # | 要求 | 验收方式 |
|---|---|---|
| **C1 单一事实源** | 同一概念/阈值/列表只定义一次；其他位置用 ID 引用；运行时配置不得成为第二份手工维护的事实源 | 删除一个定义后校验器报错；搜索重复数组/阈值 |
| **C2 分层与依赖方向** | 节点 → Profile/Guard → Transition → Recovery → 校验；禁止反向依赖、循环引用 | 依赖图无环；加载顺序可打印 |
| **C3 稳定 ID** | Action ID、edge_id、profile_id、guard_id、signal_id、rule_id、context key 都是稳定字符串；不复用删除的 ID；重命名有映射 | 唯一性校验；删除后引用检测 |
| **C4 单位与坐标系** | 所有物理量带 SI 单位与 frame；时间统一 ms；角度 rad；角速度 rad/s；速度 m/s；力矩 N·m；频率 Hz | schema 必填；缺单位拒绝加载 |
| **C5 必填/默认/未知** | 安全相关字段必须显式；默认值只用于非安全字段且可审计；未冻结值必须显式 `pending`/`unknown`，不能用 0/空串冒充 | 缺必填拒绝；未知值有 owner/验证方法 |
| **C6 严格枚举** | kind/status/initiator/profile/上下文键用固定枚举；未知值拒绝，不静默 fallback；如改英文 token，必须给 Excel 中文值的一对一映射 | 非法枚举负向测试 |
| **C7 Schema + 语义校验** | JSON Schema 管结构；语义校验管引用、连通、所有权冲突、形态边界、规则重叠、PASSIVE 终端、场景连续性、单位/周期 | 一组"坏配置"全部被拒，错误码可定位 |
| **C8 加载顺序与不可变** | 固定顺序加载；运行期不可变；受控重载只允许白名单字段并带 epoch/version | 重载测试；安全字段热更拒绝 |
| **C9 无任意逻辑** | 配置里不写表达式字符串、脚本、模板、条件语言；条件是**有类型的数据**（谓词 AST/条件集），由框架解释；禁止 `if from==... and to==...` 专门分支 | 静态检查；新增边只改数据 |
| **C10 安全默认拒绝** | 未知 Action/边/Guard/Profile/信号/资源不开放；缺资源不启动；冲突不"后者覆盖" | 负向测试 |
| **C11 状态生命周期与证据边界** | `待评审/已评审/已实现/已验证/禁用` 的状态机明确；只有验收证据才能升级；运行时配置必须携带状态，未评审边默认不可执行 | 状态升级校验；`已验证` 需证据 ID |
| **C12 可观测/可定位** | 每个字段有 owner/consumer；加载日志含文件/版本/数量/哈希；错误含文件、字段路径、期望/实际、错误码 | 加载摘要可追；错误可定位 |
| **C13 与 T1/roboparty 兼容** | 能映射 T1 的 `action_ruler`/`action_setting`/`action_state`/`security_guard` 与任务引擎规则；给出适配/迁移说明；不要求框架团队扔掉现有配置 | 映射表；旧配置可加载/迁移 |
| **C14 可生成/可回写** | 运行时配置由 `build.py` 从 Excel 生成；生成规则、字段映射、ID 稳定性、diff/round-trip 明确；新增边主要是改数据+校验，不改生成器主流程 | 生成器可重复；diff 可审 |
| **C15 示例可校验** | 至少一套完整示例通过 schema+语义校验；覆盖 7 Profile、5 kind、正常/中断/异常/恢复/复位；所有数值标 `[假设]` | 示例校验通过；坏配置被拒 |
| **C16 实施就绪** | 给出字段表、schema、示例、Excel 映射、校验规则、错误码、`build.py` 改动清单；本地 Agent 不需要再猜 | 按清单能实现 |

---

## 3. 必须覆盖的概念（信息不能丢；文件如何拆分由你裁决）

| # | 概念 | 必须回答 | 典型消费者 |
|---|---|---|---|
| 1 | **ActionSpec** | id、显示名、类别、形态、控制方式、控制范围、所有权、入口条件集、退出条件集、可中断性、中断处理、失败去向、调用方权限、终端/锁存、优先级、状态、关键参数引用、来源 | Graph/Router、PolicyManager、SafetySupervisor |
| 2 | **TransitionSpec** | edge_id、from/to、event、kind、initiator、source_exit、target_entry、edge_guard、profile + 参数、timeout、rejection、failure、context、status、source | Router、TransitionController、JointMux |
| 3 | **ProfileSpec** | 7 种机制的参数 schema、准入/退出行为、所有权、完成判据、失败模式、适用/不适用 | TransitionController |
| 4 | **GuardSet / PredicateSpec** | 命名条件集；all/any/not；比较/区间/集合/时间窗/迟滞/去抖；信号引用；单位；阈值或 pending；新鲜度/置信度；复用 | AdmissionEvaluator |
| 5 | **SignalSpec** | 准入可用的状态快照字段：q/dq/tau/机身姿态/角速度/轮速/接触/支撑/phase/模式/资源/驱动状态等；类型、单位、frame、来源、新鲜度、缺失策略 | Obs/Snapshot Provider |
| 6 | **RecoveryRule** | rule_id、sources、to、event、guard、profile、context、优先级/互斥、展开规则、状态 | SafetySupervisor、Router |
| 7 | **ContextSpec** | form、source_mode、return_anchor、phase、resource_id、skill_id、recovery_anchor 等；哪些键必填、如何匹配、如何防止跨形态/跨锚点误跳 | Router、AdmissionEvaluator |
| 8 | **OwnershipSpec** | 关节/资源 scope、primary/overlay、owns_mask、base 依赖、单写者、epoch、过渡期三方所有权 | JointMux、OutputGuard |
| 9 | **Status/Event** | accepted/planned/phase/completed/failed/aborted/rejected/waiting；`switch_ready`；原因码；上层可见时长 | 上层编排、日志/回放 |
| 10 | **Schema/Validation** | JSON Schema 文件、语义校验清单、错误码、负向测试 | CI、启动自检 |
| 11 | **Generation/Mapping** | Excel 每列→配置字段；哪些列需要结构化改造；新增 Sheet/列；ID 稳定性；状态回写 | `build.py`、运控 |
| 12 | **Version/Migration** | schema_version、config_version、哈希、兼容矩阵、弃用/迁移、T1 适配 | 框架团队、发布 |

> 可以合并文件，但不能丢信息。若你认为某个概念不该进运行时配置（例如纯评审用的来源/备注），必须明确"留在 Excel/设计合同，不进运行时"，并说明运行时如何追溯。

---

## 4. 字段设计规则

1. **数组 vs 映射**：有稳定名字、需按名引用的用映射（key=ID）或列表+id；纯向量用数组，但必须给顺序来源（引用 `joint_order`/`scope`），不能多处重复。
2. **不重复**：关节顺序、默认位、增益、阈值、sources 列表、Profile 参数只定义一次；边只引用。
3. **命名**：ID 用大写字母/数字/下划线（Action、Edge 保持现有 E001 形式）；字段名用 lower_snake_case；枚举值固定；不要同一概念多个别名。
4. **单位**：字段名或伴生 `unit` 必填；时间统一 `ms`；不要混用 `timeout`/`ttl`/`deadline` 而不定义。
5. **空值**：用 `null`/缺省表示"没有"；不要用空字符串/0 表示未知；未知用 `pending`/`unknown` 结构。
6. **状态**：`status` 是数据的一部分，不是注释；禁用边保留但不可执行；已验证必须有 evidence 引用。
7. **上下文**：`context` 必须是键值结构，不是自由文本；至少定义 `form`、`return_anchor`、`source_mode`、`phase`、`resource_id` 的取值域与匹配规则。
8. **条件**：条件必须可枚举、可解释、可校验；每个条件有 `guard_id`，可复用；不允许把"保持健康源输出/异常按安全规则"这类策略句当条件。
9. **超时**：区分 `wait_timeout`（等待退出/准入）、`handoff_timeout`（交接）、`stabilize_timeout`（稳定）、`asset_timeout`（资源加载/首拍）；未冻结时给 `pending` 结构，不要给假数值。
10. **失败**：`failure` 必须是明确目标/升级路径（含安全分支），不能只写"重新分类"；禁止无条件跳回源动作。
11. **安全旁路**：`source_exit: N/A` 必须带原因码/规则引用；硬件路径不得依赖普通准入。
12. **注释**：允许，但不能是唯一文档；字段语义进 schema description 或字段表。

---

## 5. 加载、校验与失败语义

### 5.1 建议加载顺序（可裁决）

```text
schema/config 版本检查
  → signals（状态快照字段目录）
  → actions（节点、所有权、入口/退出条件引用）
  → profiles（机制参数）
  → guards（条件集、阈值、pending）
  → transitions（边、上下文、超时、失败）
  → recovery rules（展开、优先级/互斥）
  → 交叉校验（引用、连通、形态边界、单写者、PASSIVE 终端、场景）
  → 运行时预分配/预热
  → 开放请求
```

### 5.2 失败语义

- 任何必填/安全/引用/维度/图错误 → **拒绝加载**，不能"带病启动"。
- 非安全可选能力（例如某个 Overlay 资源未就绪）→ 可降级禁用，但必须发布 `DEGRADED` + 原因码。
- 运行期配置不可变；受控重载失败保持旧版本，记录 epoch，不半更新。
- 错误码必须包含：文件、字段路径、期望/实际、错误类别；不能只报"配置错误"。

### 5.3 未知/待冻结

- 阈值、超时、增益、`owns_mask`、恢复域、相位表等未冻结项，必须能表达为 `pending`（含 owner、验证方法、阻塞的边/动作），并在加载摘要中计数。
- 运行时遇到 `pending` 的安全关键条件：默认**不开放**该边（安全默认拒绝），而不是用 0 或"跳过检查"。
- 示例中的数值一律标 `[假设]`；不得让读者误以为已标定。

---

## 6. 版本、迁移与兼容

- `schema_version` 用 `major.minor`；major 不兼容，minor 向后兼容。
- `config_version`/`content_hash` 用于回放与发布；配置变更必须可 diff。
- 兼容矩阵：schema 版本 × 配置版本 × 框架版本 × 机器人形态/能力；不匹配拒绝。
- T1 兼容：给出 `action_ruler`/`action_setting`/`action_state`/`security_guard`/任务引擎规则到新结构的映射；旧配置可通过适配器生成新配置；不要求一次性重写。
- 弃用：旧字段保留一个发布周期的只读兼容；明确删除条件。

---

## 7. 必须给出的示例（至少）

1. **ActionSpec**：`QUAD_STAND`、`Q2B_TRANSITION`、`BIPED_RL_BALANCE_BASE`、`BIPED_BALANCE_CSV_OVERLAY`、`DAMPING_SAFE`、`PASSIVE_OUTPUT`。
2. **Transition**：
   - `QUAD_STAND → QUAD_ROLLING`（正常，RAMP_CMD）；
   - `QUAD_ROLLING → Q_MOVING_TO_STAND_PD`（正常，SEQUENCE，源不要求已站定）；
   - `Q_MOVING_TO_STAND_PD → QUAD_STAND`（正常，DIRECT，稳定窗口）；
   - `QUAD_STAND → Q2B_TRANSITION`（正常，GATED）；
   - `Q2B_TRANSITION → BIPED_RL_BALANCE_BASE`（正常，GATED）；
   - `Q2B_TRANSITION → Q2B_ABORT_TO_QUAD_STAND`（异常，RECOVERY）；
   - `Q2B_TRANSITION → Q2B_COMPLETE_TO_BIPED_BALANCE`（异常，RECOVERY）；
   - `BIPED_RL_BALANCE_BASE → BIPED_BALANCE_CSV_OVERLAY`（正常，OVERLAY，context form=BIPED/source_mode=BASE）；
   - `BIPED_BALANCE_CSV_OVERLAY → BIPED_UPPER_BODY_COMPLIANT_HOLD`（异常，RECOVERY，外力阻挡）；
   - `BIPED_BALANCE_CSV_OVERLAY → UPPER_BODY_RETURN_HOME_PD`（中断，OVERLAY）；
   - `BIPED_HAND_GUIDED → BIPED_RL_BALANCE_BASE`（正常，OVERLAY，退出交互）；
   - `DAMPING_SAFE → QUAD_STAND`（复位，GATED，context form=QUAD/return_anchor=ST）；
   - `任意 → PASSIVE_OUTPUT`（异常，HARDWARE，无软件后继）。
3. **RecoveryRules**：REC-01/02/03/04/05 各一条展开示例，并说明重叠时如何选择。
4. **坏配置至少 10 个**：缺必填、非法枚举、悬空引用、跨形态普通边、PASSIVE 有普通后继、恢复边标正常、所有权冲突、缺单位、未知值被当默认、规则循环/重叠无优先级、场景不连续、超时负数。
5. **新增边/动作 checklist**：改哪些 Excel 列/Sheet、跑哪些校验、谁签收。

---

## 8. 必须回答的设计问题

1. 文件怎么拆？为什么不是一个 YAML？拆分判据是什么？
2. Action 节点和 Transition 边分别有哪些字段？哪些必填、哪些可选、哪些 `pending`？
3. 节点级入口/退出条件与边级 `source_exit`/`target_entry`/`edge_guard` 的关系是什么？如何避免重复/冲突？
4. 7 个 Profile 如何参数化？每个 Profile 的准入/退出/完成/失败语义是什么？哪些字段是安全字段？
5. 条件如何表达？状态信号目录是什么？阈值、单位、新鲜度、迟滞、去抖、missing 策略怎么处理？
6. 等待/拒绝/未知怎么区分？谁来评估？评估顺序？超时后怎么办？
7. 所有权/单写者/epoch 如何声明与校验？Overlay 的 `owns_mask` 如何表达？
8. 公共异常规则如何展开、排序、互斥、优先级？重叠规则如何选择？
9. 状态机/事件/`switch_ready` 如何定义？与框架的接口是什么？
10. Excel 里新增什么（Sheet/列/结构化字段）？`build.py` 如何生成？如何保持 ID 稳定和状态回写？
11. 校验器要报哪些错？错误码/定位/负向测试清单？
12. 版本/兼容/迁移怎么做？T1 旧配置如何适配？
13. 哪些切换首版不开放？开放条件是什么？
14. 如何证明"无控制空窗、无双写、无越权、无隐式中转"？
15. 与 T1 相比，哪些必须保留、哪些必须去掉、为什么？

---

## 9. 验收标准（框架/实施方可执行）

- [ ] 一套完整示例通过 schema + 语义校验；加载时打印文件/版本/哈希/动作数/边数/Profile 数/pending 数。
- [ ] 至少 12 个坏配置全部被拒，错误能定位到文件/字段/边。
- [ ] 新增一条边：只改 Excel（或明确的结构化数据）+ 跑校验，不改 `build.py` 主流程。
- [ ] 新增一个 Profile 参数或 Guard：只改数据 + schema，不改 Router 主流程。
- [ ] 每条开放边都能回答：准入条件、等待/拒绝、超时、失败去向、所有权、完成判据。
- [ ] 恢复/安全规则重叠时有确定选择；`PASSIVE_OUTPUT` 无软件后继；`DAMPING_SAFE` 复位带形态上下文。
- [ ] 四足/双足之间无普通边；所有跨形态路径包含 Q2B/B2Q。
- [ ] 未知/待冻结值不会被当成 0/默认值执行；加载摘要能列出被阻塞的边。
- [ ] 文档能回答 §8 的 15 个问题，且每个字段有 owner/consumer/失败语义。
