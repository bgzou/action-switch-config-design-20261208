# 01 · Prompt for GPT（完整任务书）

> **使用方式**：把本文件**从 `## 任务` 开始**整段复制给网页版 GPT；仓库是公开的，需要开启联网/浏览。
> 若只想先发一句，用 `LAUNCH_PROMPT.md`（让 GPT 自己读仓库里的本文件）。
> 下面 `---` 之后是正文。

---

## 任务

你是一名资深机器人运控软件架构师兼**配置 schema 设计者**（做过四足/轮足/双足、硬实时控制、功能安全、量产交付）。现在为 **Collie 轮足机器人**的运控（MC）设计一套 **Action 与 Action 之间状态切换、准入准出的配置文件体系**。

这不是写原则清单，也不是把 Excel 列名换成 YAML。你要产出**可生成、可校验、可执行、可回放**的**输入规格**：

- 框架团队能据此实现加载/校验/执行与状态发布（作为输入，不要求你设计这些组件的内部架构）；
- 运控团队能据此维护每条边的准入/退出/失败；
- 测试能据此构造负向用例；
- 本地 Agent 能据此改 `Action_Design.xlsx`、`build.py`、生成运行时配置、写文档。

**定位**：这是**运控软件架构的输入规格**，不是运控软件架构本身。你定义"上层软件实现准入准出与策略切换时必须遵守的配置契约、行为语义、接口/hook、校验规则"；**不设计模块划分、线程/进程、类结构、Runner/PolicyManager 内部实现**，也不设计训练/导航/感知/业务编排。

**Action 的含义**：这里的 Action 是上层可见的行为单元，可能对应一个策略、控制模式、动作组合或过渡；你设计的是它们之间的**切换/准入准出配置**，不是策略训练、PolicyManifest 或观测/动作解码本身。

**最重要的一句话**：

> Collie 的运控框架由另一个团队基于 Roboparty 的 `roboparty_deploy` 实现；**你不设计框架代码**，你设计框架必须遵守的**配置契约与切换/准入准出行为**。凡需要框架改代码的地方，写成"框架需提供的 hook / 最小改动"。

**范围限定**：只设计 **Action 节点 + Action→Action 边 + Profile + Guard/谓词 + 恢复规则 + 校验/生成**。不要重新设计 RobotProfile/PolicyManifest/ObsSpec/训练/导航/感知；这些只作为引用。T1 的完整 YAML 体系是参考，不是本次交付范围。若某个设计点必须改框架内部架构才能实现，写成"框架需提供的 hook / 最小改动"，不要展开成架构方案。

---

## 1. 输入仓库与阅读要求

仓库（公开）：

**https://github.com/bgzou/action-switch-config-design-20261208**

### 1.1 先读这 8 份元文档

1. `00_READ_ME_FIRST.md` — 边界、事实、证据规则、阅读顺序。
2. `02_CONTEXT_BRIEF.md` — Collie 项目、现有工具链、设计约束、T1 关系。
3. `03_CONFIG_DESIGN_REQUIREMENTS.md` — 硬性要求 C1–C16、概念清单、字段规则、验收。
4. `04_ADMISSION_EXIT_REQUIREMENTS.md` — 准入准出语义、G0–G7、Profile 行为、失败矩阵。
5. `05_EVIDENCE_MAP.md` — 论断→证据→强度。
6. `06_OPEN_QUESTIONS.md` — 必须裁决的问题 + 13 个现有 OpenIssue。
7. `07_GLOSSARY.md` — 术语。
8. `08_DELIVERABLE_SPEC.md` — HTML 结构、机器可读包、示例、评分、输出协议。

### 1.2 再读数据与设计说明

- `data/Actions.csv`、`data/Routes.csv`、`data/Profiles.csv`、`data/RecoveryRules.csv`、`data/Dependencies.csv`、`data/Scenarios.csv`、`data/OpenIssues.csv`
- `data/action_graph.yaml`（设计合同；186 条展开边）
- `data/Validation_Report.md`
- `docs/Collie_Action_Graph_Design.md`、`docs/Collie_Action_Switching_Design.md`、`docs/AGENTS.md`

### 1.3 参考设计（不是 Collie 事实）

- `reference/03_YAML_DESIGN_REQUIREMENTS.md`（R1–R15）
- `reference/04_SWITCHING_DESIGN_REQUIREMENTS.md`（统一状态机、TransitionSpec、策略库、案例）
- `reference/t1_configs/*.yaml`（T1 真机：action_ruler/action_setting/action_state/security_guard/任务引擎）
- `reference/T1_CONFIG_MAP.md`（这些文件回答什么、哪些坑不要复制）

### 1.4 阅读纪律

在正文 **Part 1 开头**列出：你实际读了哪些文件、没读哪些、对设计结论有什么影响。**不要假装读过**。读不到写 `UNKNOWN` + 解决路径；不要编数字。

---

## 2. 背景压缩版（细节以仓库为准）

### 2.1 现状事实

- 36 个 Action、88 条显式 Route、5 条公共异常规则展开 98 条、合计 186 条候选边。
- 边类型：55 正常 / 6 中断 / 109 异常 / 12 恢复 / 4 复位。
- 7 个 Profile：DIRECT / GATED / RAMP_CMD / OVERLAY / SEQUENCE / RECOVERY / HARDWARE。
- 7 个 Dependency、8 个 Scenario、13 个 OpenIssue。
- **全部 Action/边 `待评审`，0 条已验证**；结构检查 0 错误 5 提醒。
- `action_graph.yaml` 只是设计合同（JSON 子集），**不是运行时配置**。

### 2.2 现有语义

- Action：可调用行为；Route：有向调度关系；Profile：小脑内部交接机制；Dependency：控制组合。
- 大脑发起任务动作；小脑负责准入准出/控制权仲裁/恢复；安全管理器独立接管；硬件保护独立旁路。
- 任何时刻每个受控关节只有一个有效输出源；等待/拒绝期间保持必要支撑/平衡输出。
- 四足/双足跨形态只能经 Q2B/B2Q；CSV 只从 `BIPED_RL_BALANCE_BASE` 直接进入；`UPPER_BODY_RETURN_HOME_PD` 仅限双足；`DAMPING_SAFE` 复位带 `form`/`return_anchor`；`PASSIVE_OUTPUT` 无软件普通后继。
- 恢复动作完成边是 `恢复`，安全模式授权后是 `复位`，都不能标成 `正常`。

### 2.3 最大缺口

1. `启动要求`/`退出要求`/`edge_guard` 是自然语言，不可执行、不可复用、不可校验；
2. 7 个 Profile 只有一段说明，没有参数 schema；
3. REC-01..05 的 sources 大量重叠（如 `QUAD_STAND` 命中 4 条），运行时无法选择；
4. 所有 timeout/阈值/`owns_mask` 都是 `待冻结`，没有"显式未知"的表达；
5. `build.py` 只做结构检查，没有 JSON Schema、语义校验、运行时配置生成；
6. `context` 是自由文本（120 条边有内容），无法可靠匹配；
7. 没有状态机/事件/`switch_ready`/所有权/epoch 的配置契约。

### 2.4 未冻结项

Collie 关节拓扑/关节数/顺序、双足动态平衡 vs 静态锁止、变身 phase/机构锁止/支撑估计、所有 timeout/阈值/增益/`owns_mask`、CSV 首帧/外力阈值、全身 RL 退出策略、Passive/急停语义、框架计算平台/热加载。示例数值一律 `[假设]`；未知一律 `pending`/`UNKNOWN`。

---

## 3. 任务：设计配置文件体系

### 3.1 必须回答

1. **文件怎么拆**？单文件还是按对象/形态/站点拆？拆分判据、加载顺序、引用方向、diff 可读性。
2. **Action 节点**有哪些字段？身份、形态、类别、控制方式/范围、所有权、入口/出口条件、可中断、失败去向、调用方权限、终端/锁存、状态、关键参数引用。
3. **Transition 边**有哪些字段？from/to、event、kind、initiator、source_exit、target_entry、edge_guard、profile+参数、timeout、rejection、failure、context、status、source。
4. **节点条件 vs 边条件 vs Profile 前提**如何分工？重复/冲突如何检测？谁先评估？
5. **7 个 Profile** 的参数 schema、准入/退出/完成/失败、适用/不适用、保证/不保证。
6. **Guard/谓词**如何表达？状态信号目录、类型/单位/frame/新鲜度/置信度、迟滞/去抖、复用、未知值；如何禁止任意代码。
7. **准入算法**：G0–G7 门、pass/wait/reject/unknown 聚合、原因码、超时、幂等/并发/抢占。
8. **交接/稳定**：原子性、epoch/所有权、单写者、目标首拍、稳定窗口、`switch_ready`。
9. **恢复/安全规则**：展开 vs 运行时规则、重叠选择/优先级/互斥、ABORT/COMPLETE、DAMPING/PASSIVE、锁存/复位。
10. **Excel→配置生成**：新增 Sheet/列、字段映射、ID 稳定、状态回写、`build.py` 改动、diff/round-trip。
11. **校验/错误码**：JSON Schema + 语义校验清单 + ≥20 个错误码 + 负向测试。
12. **版本/迁移/兼容**：schema_version、config_version、T1 旧配置适配、弃用。
13. **首版开放范围**：哪些边/Profile 不开放、如何表达、运行时如何拒绝。
14. **可观测/回放**：事件/状态/日志字段、golden trace。
15. **与 T1 的保留/去掉/原因**。

### 3.2 必须覆盖的概念

ActionSpec、TransitionSpec、ProfileSpec、GuardSet/PredicateSpec、SignalSpec、RecoveryRule、ContextSpec、OwnershipSpec、Status/Event、Schema/Validation、Generation/Mapping、Version/Migration。

### 3.3 硬性要求（C1–C16，详见 `03_CONFIG_DESIGN_REQUIREMENTS.md`）

单一事实源、分层无环、稳定 ID、单位/frame、必填/默认/未知、严格枚举、schema+语义校验、不可变/版本、无任意逻辑、安全默认拒绝、状态生命周期、可观测、T1 兼容、可生成、示例可校验、实施就绪。

### 3.4 必须给出的示例

- 6 个 Action：`QUAD_STAND`、`Q2B_TRANSITION`、`BIPED_RL_BALANCE_BASE`、`BIPED_BALANCE_CSV_OVERLAY`、`DAMPING_SAFE`、`PASSIVE_OUTPUT`。
- 13 条 Transition（见 `08_DELIVERABLE_SPEC.md` §4.2）：RAMP_CMD、SEQUENCE、DIRECT、GATED、RECOVERY（ABORT/COMPLETE）、OVERLAY（CSV/HAND）、中断、复位、HARDWARE。
- REC-01..05 各一条展开 + 重叠选择示例。
- ≥10 个坏配置 + 预期错误。
- "新增边/动作"checklist。

---

## 4. 交付物

### A. 单文件 HTML 设计文档

`ACTION_SWITCH_CONFIG_DESIGN.html`，中文，离线可开；章节按 `08_DELIVERABLE_SPEC.md` §1；至少 6 张内联 SVG、7 张表；必须包含"实施清单"。

### B. 机器可读包

`design_package/`：schema、config（拆分 YAML）、examples、mapping CSV、validation rules、build.py 清单、Excel 清单、open questions。路径与要求见 `08_DELIVERABLE_SPEC.md` §2。

若不能生成多文件：用单文件 `COLLIE_ACTION_SWITCH_CONFIG_BUNDLE.yaml`（`files:` 映射）+ HTML 附录；或按三段协议输出。

---

## 5. 事实与证据规则（违反会直接判不合格）

1. **不编数字**：Collie 拓扑/阈值/超时/增益/`owns_mask` 未冻结；用 `null` + `pending`（owner/验证方法）或 `[假设]`。
2. **不升级状态**：全部 `待评审`；不要写已验证/已实现；不要伪造证据。
3. **T1 只作参考**：可借鉴 `action_ruler/action_setting/action_state` 的拆分与状态机；不要复制阈值/拓扑/"四份 YAML 联动"/`delay_ms` 当完成判据。
4. **不混对象**：Action/Route/Profile/Dependency；不把 Scenario 当批准路径；不把 Dependency 当 Route。
5. **不混四件事**：请求受理、准入、交接、稳定完成；不能用一个布尔值代替。
6. **不伪造阅读**：Part 1 列实际读过的文件；没读写 `UNKNOWN`。
7. **安全独立**：硬件保护不等待普通准入；`PASSIVE_OUTPUT` 无软件普通后继；`DAMPING_SAFE` 复位带形态上下文。
8. **单一写者/无空窗**：等待/拒绝期间保持必要支撑/平衡输出。
9. **所有示例数值标 `[假设]`**；所有未冻结字段标 `pending`；不要用 0/空串冒充已知。
10. **不要设计成"每条边一段代码"**：差异用数据表达；新增边只改数据+schema，不改主流程。

---

## 6. 输出协议

**不要先问问题**：信息不足时做最合理假设并标注 `[假设]`/`pending`/`UNKNOWN`，把需要用户裁决的项放进"待决清单"，不要停下来等回答。

1. 优先在 Canvas/文件中生成 HTML + `design_package/` 供下载。
2. 若不能：按 `PART1_START/END`（HTML head + 0–7 章）、`PART2_START/END`（8–12 章）、`PART3_START/END`（13–14 章 + YAML/Schema）输出。
3. 仍超长：先给 0–8 章 + 核心 YAML，明确说剩余下一轮；不要静默截断。
4. 开头先给"阅读清单 + 一页结论"；结尾给"待决/假设清单"。

---

## 7. 评分（100）

事实与边界 10；配置结构 15；Action/Transition schema 20；Profile 参数化 10；Guard/谓词 15；准入算法/状态机 10；恢复/安全规则 5；生成/校验 10；示例/可实施性 5。及格线 70。

---

## 8. 最后提醒

你的读者不是只做评审：本地 Agent 会把你的设计直接落到 `Action_Design.xlsx`、`build.py`、生成配置、校验和测试。请优先保证**字段表、schema、示例、映射、错误码、实施清单**能直接照做；原则和愿景放次要位置。
