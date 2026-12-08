# 00 · READ ME FIRST（给网页版 GPT 的入口）

> 本仓库是一份**设计输入包**，不是运行时配置，也不是已批准的安全设计。
> 你的任务：为 **Collie 轮足机器人**的运控（MC）设计一套 **Action 与 Action 之间状态切换、准入准出的配置文件体系**，并给出可实施的 schema、示例、校验规则和 `build.py` 生成方案。
> 设计由你裁决，但必须基于本仓库的事实，不能用 T1 的数字冒充 Collie，也不能把未冻结的阈值写成事实。

---

## 1. 这个仓库是什么

`Collie Action Graph Manager` 是运控团队用来**设计、评审、可视化 Action 路由**的离线工具。唯一设计数据源是 `source/Action_Design.xlsx`；`build.py` 读取它，生成 `action_graph.json` / `action_graph.yaml`、网页、Mermaid、测试矩阵和结构检查报告。

当前数据快照（`data/`，2026-12-08 构建）：

| 项 | 数量 | 说明 |
|---|---:|---|
| Action | 36 | 全部 `待评审` |
| 显式 Route（有向边） | 88 | 一行一条 from→to |
| 公共异常规则展开边 | 98 | 5 条 RecoveryRules 展开 |
| 候选边合计 | 186 | 55 正常 / 6 中断 / 109 异常 / 12 恢复 / 4 复位 |
| Profile | 7 | DIRECT / GATED / RAMP_CMD / OVERLAY / SEQUENCE / RECOVERY / HARDWARE |
| Dependency | 7 | 控制组合关系，不是 Route |
| Scenario | 8 | 仅评审样例，不是已批准任务路径 |
| OpenIssue | 13 | P0/P1/P2 未决项 |
| 已验证边 | 0 | 不允许把候选边写成已验证 |
| 结构检查 | 0 错误 / 5 提醒 | 只证明引用和结构，不证明物理可行 |

**当前 `action_graph.yaml` 只是设计合同的 YAML 表示（JSON 子集），不是 Runner 可加载配置。** 你的设计要补上"从设计合同到运行时切换配置"的这一层。

---

## 2. 你要解决的核心问题

现有 Excel 用自然语言描述每条边的 `event`、`source_exit`、`target_entry`、`edge_guard`、`timeout`、`rejection`、`failure`、`context`。这些文字能评审，但不能直接执行：

- 条件没有结构化，无法校验、无法复用、无法判断等待/拒绝；
- 7 个 Profile 只有一段说明，没有参数 schema，无法配置；
- 5 条公共异常规则对同一个源 Action 可能同时命中，没有优先级/互斥规则；
- 超时、增益、阈值全部 `待冻结`，需要一种"显式未知"的表达；
- 生成器 `build.py` 目前只做结构检查，没有生成运行时切换配置。

请你设计：

1. **Action 节点配置**：身份、形态、控制方式/范围、所有权、入口/出口条件、可中断性、失败去向、调用方、终端/锁存、状态；
2. **Action→Action 边（Transition）配置**：触发、类型、发起方、源退出、目标准入、边条件、Profile、超时、拒绝/等待、失败分流、上下文；
3. **Profile 参数体系**：7 种内部交接机制如何用数据表达，而不是每种切换写一段代码；
4. **Guard / 谓词体系**：如何把自然语言准入准出变成**有类型、有单位、可校验、可复用、无任意代码**的数据；
5. **异常/恢复规则与优先级**：公共规则展开、重叠规则选择、安全旁路、锁存/复位、终端状态；
6. **运行时状态机与接口**：请求受理、准入、退出等待、交接、进入、稳定、失败/中止；谁评估、何时评估、失败怎么办；
7. **校验与生成**：JSON Schema + 语义校验 + 错误码；从 Excel 生成配置的字段映射、ID 稳定性、状态生命周期；`build.py` 要加什么。

---

## 3. 阅读顺序

### 3.1 必读（按顺序）

1. `00_READ_ME_FIRST.md`（本文件）——边界、事实、证据规则。
2. `02_CONTEXT_BRIEF.md`——Collie 项目、现有工具链、设计约束、与 T1 的关系。
3. `03_CONFIG_DESIGN_REQUIREMENTS.md`——配置文件设计的硬性要求 C1–C15、必须覆盖的概念、验收。
4. `04_ADMISSION_EXIT_REQUIREMENTS.md`——准入准出的语义、评估顺序、等待/拒绝、Profile 行为、失败矩阵。
5. `06_OPEN_QUESTIONS.md`——必须裁决的问题；不能只写"建议进一步确认"。
6. `05_EVIDENCE_MAP.md`——每条论断对应哪个文件、证据强度。
7. `08_DELIVERABLE_SPEC.md`——交付物、HTML 结构、机器可读包、评分、输出协议。

### 3.2 数据（按需）

| 文件 | 用途 |
|---|---|
| `data/Actions.csv` | 36 个 Action 的完整字段（含自然语言启动/退出/失败/参数） |
| `data/Routes.csv` | 88 条显式边（16 列） |
| `data/Profiles.csv` | 7 个 Profile 的 operation/parameters/constraints |
| `data/RecoveryRules.csv` | 5 条公共异常规则及 sources |
| `data/Dependencies.csv` | 7 条控制依赖 |
| `data/Scenarios.csv` | 8 条评审场景 |
| `data/OpenIssues.csv` | 13 条未决项 |
| `data/action_graph.yaml` / `.json` | 同一份设计合同（JSON 子集；186 条展开边） |
| `data/Validation_Report.md` | 本次构建的结构检查 |
| `data/sheet_summary.json` | 各 Sheet 行数/列名 |

### 3.3 设计说明（必读，判断"为什么这样设计"）

- `docs/Collie_Action_Graph_Design.md`——四类对象、图设计、形态边界。
- `docs/Collie_Action_Switching_Design.md`——切换/准入准出/恢复的现有语义。
- `docs/AGENTS.md`——项目维护规则与设计约束（尤其第 4 节）。
- `docs/PROJECT_README.md`——工具链与输出说明。

### 3.4 参考设计（不是 Collie 事实）

- `reference/03_YAML_DESIGN_REQUIREMENTS.md`——T1 项目的 YAML 配置体系要求（R1–R15）。
- `reference/04_SWITCHING_DESIGN_REQUIREMENTS.md`——T1 项目的切换/过渡要求（TransitionSpec、统一状态机、策略库、案例）。
- `reference/t1_configs/*.yaml`——T1 真机实际配置：`action_ruler`（谁能到谁）、`action_setting`（动作挂执行组/周期/优先级）、`action_state`（状态/安全动作/恢复）、`security_guard`、任务引擎规则等。
- `reference/T1_CONFIG_MAP.md`——这些文件各自回答什么、哪些结构可借鉴、哪些坑不要复制。

**T1 只提供结构和踩坑证据，不提供 Collie 的数值、拓扑、阈值。** 任何从 T1 借用的数字都必须标 `[假设]` 或 `UNKNOWN`。

---

## 4. 证据与写作规则

1. **不编数字**：Collie 的关节拓扑、轮径、增益、阈值、超时、恢复域、`owns_mask` 均未冻结。需要数值时写 `null` + `pending`（含 owner/验证方法），或标 `[假设]` 并说明假设。
2. **不升级状态**：所有 Action/边/规则当前都是 `待评审`；不要写"已验证/已实现"。允许设计"状态生命周期"，但不能伪造验收证据。
3. **不把 Scenario 当批准路径**：Scenario 只是评审样例；图论连通不等于物理可执行。
4. **不把 Dependency 当 Route**：`BIPED_HAND_GUIDED → BIPED_RL_BALANCE_BASE` 是控制依赖，不是可调用边。
5. **不混淆四类对象**：Action（可调用行为）、Route（有向调度关系）、Profile（内部交接机制）、Dependency（控制组合）。
6. **不混淆四件事**：请求被接受、调度进入过渡 Action、控制权实际交接、目标稳定完成。
7. **不伪造阅读**：Part 1 开头列出实际读了哪些文件、没读哪些、对结论的影响；读不到写 `UNKNOWN` 并给解决路径。
8. **安全旁路独立**：硬件保护/急停不等待普通准入，不设置软件普通后继；`PASSIVE_OUTPUT` 是终端状态。
9. **单一写者**：任何时刻每个受控关节只有一个有效输出源；等待/拒绝期间必须保持必要的支撑/平衡输出，不能出现控制空窗。

---

## 5. 交付边界

- **定位**：本任务是**运控软件架构的输入规格**，不是运控软件架构本身。你输出的是"上层软件（框架/Runner/PolicyManager）实现准入准出与策略切换时必须遵守的配置契约、行为语义、接口/hook 要求、校验规则"，供框架团队实现；**不设计模块划分、线程/进程、类结构、Runner/PolicyManager 内部实现**，也不设计训练/导航/感知/业务编排。
- 你设计的是**配置契约 + 切换/准入准出行为**，不是框架 C++ 实现，不是训练算法，不是导航/感知/业务编排。
- 框架团队会基于 `roboparty_deploy` 实现加载器、Registry、Graph、PolicyManager、TransitionController、JointMux、OutputGuard。你只需说明"框架必须提供哪些 hook、配置字段如何被消费、失败如何上报"，不要展开这些组件的内部架构。
- Excel 是唯一设计数据源；运行时配置必须能由 `build.py` 从 Excel 生成（允许新增 Sheet/列，但要说明迁移和校验）。不要把运行时配置变成第二份手工维护的事实源。
- 最终由本地 Agent 实施：它需要你的 schema、字段表、示例、映射规则、校验规则、错误码和实施清单，而不是只有原则。

---

## 6. 本仓库不包含什么

- 不含 ONNX/权重/轨迹二进制；不含机器人实时控制代码。
- 不含 Collie 已冻结的标定/阈值；`data/` 中的"关键参数"列是需求回填，带"暂按/待冻结/待标定"标记，不是控制参数。
- 不含 T1 的全部 48 份 RL 配置（只放 action graph 相关的 9 份任务层/安全配置）；T1 全量见公开参考仓库（如需要）。
- 不含企业内部账号、密钥；仓库为公开评审用途，数据为设计文档级。

---

## 7. 一句话验收

> 框架工程师拿到你的包，能写出加载器和校验器；运控工程师能只改 Excel（或明确的结构化数据）就新增一条边/一个 Profile 参数而不改代码；测试能按错误码构造坏配置；非软件背景的决策者能看懂"为什么这条边现在不能开放"。
