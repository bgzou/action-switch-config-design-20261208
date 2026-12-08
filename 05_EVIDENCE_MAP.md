# 05 · Evidence Map（论断 → 证据 → 强度）

> 用途：设计时引用事实要能追溯。强度定义：
> **A** = 唯一数据源/构建产物，可直接核对；**B** = 已确认的设计记录/项目规则；**C** = 评审说明/分析文档；**D** = 未决/推断，必须标 `UNKNOWN` 或 `[假设]`。

---

## 1. 数量与结构

| 论断 | 证据 | 强度 |
|---|---|---|
| 36 个 Action | `data/sheet_summary.json`（Actions=36）、`data/action_graph.json` stats | A |
| 88 条显式边 | `data/sheet_summary.json`（Routes=88）、`data/Routes.csv` | A |
| 98 条公共规则展开边 | `data/action_graph.json` stats（expanded=98）；展开逻辑见 `build.py` 第 47–52 行 | A |
| 候选边合计 186 | `data/action_graph.json`（edges=186） | A |
| 边类型分布 55/6/109/12/4 | `data/action_graph.json` edges[].kind 统计 | A |
| 7 个 Profile | `data/Profiles.csv` | A |
| 5 条 RecoveryRules | `data/RecoveryRules.csv` | A |
| 7 条 Dependency | `data/Dependencies.csv` | A |
| 8 个 Scenario | `data/Scenarios.csv` | A |
| 13 个 OpenIssue | `data/OpenIssues.csv` | A |
| 全部 186 条边 `待评审`；0 已验证 | `data/Validation_Report.md`、`data/action_graph.json` edges[].status | A |
| 结构检查 0 错误/5 提醒 | `data/Validation_Report.md` | A |
| 超时全部 `待冻结` | `data/Routes.csv` timeout 列；`data/RecoveryRules.csv` 展开逻辑 | A |
| 120 条边有 context | `data/action_graph.json` | A |

---

## 2. 设计与语义

| 论断 | 证据 | 强度 |
|---|---|---|
| Action/Route/Profile/Dependency 四类对象不能混用 | `docs/Collie_Action_Switching_Design.md` §1；`docs/Collie_Action_Graph_Design.md` | B |
| 大脑负责任务组合，小脑负责交接/准入/仲裁，安全链独立 | 同上 §1；`docs/AGENTS.md` §1/§3 | B |
| 任一时刻每关节单一输出源，不得控制空窗 | `docs/AGENTS.md` §1/§4；`docs/Collie_Action_Switching_Design.md` §1 | B |
| 5 种 kind 语义（正常/中断/异常/恢复/复位） | `docs/Collie_Action_Switching_Design.md` §3.1；`data/Routes.csv` | B |
| 恢复完成边不能标正常 | 同上 §3.1/§6 | B |
| 7 个 Profile 语义 | `data/Profiles.csv`；`docs/Collie_Action_Switching_Design.md` §2 | B |
| Q2B/B2Q 是唯一正常跨形态桥 | `docs/AGENTS.md` §4；`docs/Collie_Action_Switching_Design.md` §4.3/§5 | B |
| 变身失败按 phase 选 ABORT/COMPLETE，不倒放 | 同上 §4.3/§7 | B |
| CSV 仅从 BASE 直接进入（E056）；HAND 先 E052 退出 | `docs/AGENTS.md` §4；`data/Routes.csv` E052/E056 | B |
| CSV 外力阻挡→COMPLIANT_HOLD，不强拉 | `docs/AGENTS.md` §4；`docs/Collie_Action_Switching_Design.md` §8.1 | B |
| UPPER_BODY_RETURN_HOME_PD 仅限双足 | `docs/AGENTS.md` §4；`data/Routes.csv` E061/E063 | B |
| QUAD_POSE_ABORT_TO_SUPPORT_PD 是兜底、按源锚点回退 | `docs/AGENTS.md` §4；`docs/Collie_Action_Switching_Design.md` §6.1；E095–E097 | B |
| DAMPING_SAFE 复位带 form/return_anchor | `data/Routes.csv` E099–E102；`docs/AGENTS.md` §4 | B |
| PASSIVE_OUTPUT 无软件普通后继 | `build.py` 第 63 行；`data/action_graph.json` | A/B |
| 四足/双足形态边界清理 | `docs/AGENTS.md` §2/§4；`docs/Collie_Action_Switching_Design.md` §5 | B |
| 示教仅限双足非承载上肢 | `docs/AGENTS.md` §4 | B |

---

## 3. 现有工具链

| 论断 | 证据 | 强度 |
|---|---|---|
| Excel 是唯一设计数据源 | `docs/AGENTS.md` §2；`docs/PROJECT_README.md` §2 | B |
| `build.py` 用标准库读取 xlsx，生成 JSON/YAML/HTML/MD/CSV | `build.py` | A |
| `action_graph.yaml` 是 JSON 子集，不是运行时配置 | `build.py` 第 98–99 行；`data/action_graph.yaml` 首行注释 | A |
| 当前检查只覆盖结构，不做语义/物理可行性 | `build.py` 第 36–84 行；`data/Validation_Report.md` 5 条提醒 | A |
| 新增 Action 需手工加入 RecoveryRules sources | `docs/AGENTS.md` §3.4；`build.py` 无自动继承逻辑 | B |

---

## 4. 参考设计（T1，不是 Collie 事实）

| 论断 | 证据 | 强度 |
|---|---|---|
| T1 YAML 硬性要求 R1–R15 | `reference/03_YAML_DESIGN_REQUIREMENTS.md` | C（参考要求） |
| T1 切换/过渡要求（统一状态机、TransitionSpec、9 策略） | `reference/04_SWITCHING_DESIGN_REQUIREMENTS.md` | C |
| T1 `action_ruler` 是"谁能到谁"的图 | `reference/t1_configs/action_ruler.yaml` | C（实际配置） |
| T1 `action_setting` 是动作挂执行组/周期/优先级/runner | `reference/t1_configs/action_setting.yaml` | C |
| T1 `action_state` 是状态分组/安全动作/恢复 | `reference/t1_configs/action_state.yaml` | C |
| T1 `security_guard` 是安全守卫 | `reference/t1_configs/security_guard.yaml` | C |
| T1 的任务引擎规则（move/posture 等） | `reference/t1_configs/rule_*.yaml`、`actions_transfer.yaml`、`t1_cfg.yaml`、`action_manager.yaml` | C |
| T1 的具体阈值/时长/拓扑/权重 | **不提供**，不得引用为 Collie 事实 | D（禁止） |

---

## 5. 未决/必须显式标注

| 项 | 证据 | 处理 |
|---|---|---|
| 变身真实 phase/机构锁止/支撑估计 | `data/OpenIssues.csv` I01；`docs/Collie_Action_Switching_Design.md` §7/§10 | `UNKNOWN`/`pending` |
| 双足上肢回位边界/home pose | I02；§10 | `pending` |
| 双足平衡输出完整性/接管域 | I03 | `pending` |
| CSV 准备路径/首帧/外力阈值 | I04；§8.1 | `pending` |
| 控制权与准入准出接口 | I05 | 本设计要解决 |
| 异常与安全硬件语义（Passive/急停分级） | I06；I10 | `pending` |
| 原表遗留不一致 | I09 | 评审时列出，不静默改 |
| 四足姿态 abort 锚点选择 | I11 | `pending` |
| 全身 RL 正常退出策略 | I12 | P2，不开放 |
| 需求参数回填与冻结 | I13 | `pending` |
| Collie 关节拓扑/数值 | `docs/AGENTS.md` §2/§4；`02_CONTEXT_BRIEF.md` §6 | `[假设]`/`pending` |

---

## 6. 使用规则

1. 设计中的每个"事实性数字"都要能指到本表 A/B 级证据；否则标 `[假设]`。
2. 引用 T1 结构时，写"参考 T1 的 X 结构"，不要写"T1 的阈值是 Y，所以 Collie 用 Y"。
3. 发现本表与 `data/` 冲突时，以 `data/` 和 `docs/AGENTS.md` 为准，并在交付中列出冲突。
4. 不要把 `Scenario` 当批准路径、把 `Dependency` 当 Route、把 `待评审` 当已验证。
