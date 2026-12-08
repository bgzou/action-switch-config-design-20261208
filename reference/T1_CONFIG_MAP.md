# T1 配置样例阅读指南（参考设计，不是 Collie 事实）

> 这里的文件来自 T1 真机部署（`action_ruler` / `action_setting` / `action_state` / `security_guard` / 任务引擎），用来回答"真实机器人上 Action 图/切换配置长什么样、哪里不够"。
> **不要**把 T1 的数值、拓扑、动作名、阈值当成 Collie 的设计输入；只借鉴结构、拆分方式和踩坑。

---

## 1. 文件各自回答什么

| 文件 | 作用 | 关键结构 | 对本次设计的价值 |
|---|---|---|---|
| `action_ruler.yaml` | "谁能到谁"的 Action 图 | `common_rules.allow_all_switch_to`、`allow_switch_to_all`、`skip_actions`；`action_rules.<action>.next_actions` | 图的最小表达；但只有边，没有条件/交接/超时/失败 |
| `action_setting.yaml` | 动作挂哪些执行组/runner、周期、优先级 | `resident_actions`、`transition_actions.<action>[]`：`runners`、`period_ms`、`priority`、`cpu_affinity`、`cfg_path` | 一个 Action 可有多个 runner、不同周期；但无所有权/overlay/首拍 |
| `action_state.yaml` | 状态分组（STARTING/STABLE/MOVING…）与 `auto_transition` | `state_actions.<state>[]` | 状态是任务层概念，不是物理准入；`auto_transition` 太粗 |
| `security_guard.yaml` | 安全守卫：命令超时、跌倒判定、脚相对位置、数据超时 | `cmd_guard`、`body_posture_guard`（阈值/计数/监控动作列表）、`foot_relative_guard`、`data_timeout_guard` | 安全是独立层；但阈值硬编码、动作名列表重复 |
| `action_manager.yaml` | 任务类别仲裁（parallel/override/reject） | `policies.<group>.<incoming>`、`task_types` | "并发/覆盖/拒绝"是准入策略的一种，但在任务层 |
| `actions_transfer.yaml` | 直接转换图（from/to/form/delay_ms/note） | `transfers[]` | 显式"中间步骤"（如先到 WBC）；但 `delay_ms` 不是完成判据 |
| `t1_cfg.yaml` | 功能开关/低电/闲时等 | 大量 feature flag | 与 Action 切换无关，仅说明配置面很散 |
| `rule_move.yaml` / `rule_posture.yaml` | 任务前置条件/仲裁 | `precondition`（姿态/电量/状态）、`arbitration_policy` | 准入的"任务层"表达；不能替代物理准入 |

---

## 2. 可借鉴的结构

1. **按职责拆文件**：图（谁能到谁）、执行参数（runner/周期/优先级）、状态分组、安全守卫、任务仲裁分开；比一个大 YAML 可读。
2. **显式中间步骤**：`actions_transfer.yaml` 承认"不能直跳，要先到 WBC/中间 Action"，并用 `delay_ms` + 注释表达。Collie 应把它升级为**显式 Action/边 + 完成判据**，而不是隐式插站。
3. **安全独立**：`security_guard.yaml` 与图分开，说明安全阈值/超时/跌倒判据不应混进普通路由。
4. **任务层仲裁**：`parallel/override/reject` 对应"并发/抢占/拒绝"，可作为准入策略分类的参考。
5. **允许/禁止清单**：`allow_all_switch_to`、`skip_actions` 表达"全局出口/不参与寻路"，Collie 应保留但加类型/校验/原因。
6. **显式 period/priority**：动作执行周期/优先级是运行参数的一部分，不是 Profile 的替代。

---

## 3. 必须避免的坑（T1 真实问题）

1. **只有边，没有条件**：`next_actions` 只回答"允许"，不回答"现在能不能、怎么交接、失败去哪"；运行期退出判据散落在各控制器代码里。
2. **重复的动作名列表**：`security_guard.monitored_actions_*`、`action_ruler.skip_actions`、`action_state.state_actions` 各自维护一份动作名；新增动作要改多处，容易漏。
3. **无 schema/枚举**：动作名是字符串键，拼写错误只能运行期发现；没有必填/单位/范围校验。
4. **全局放行过粗**：`allow_all_switch_to` 对所有动作开放到 PASSIVE/DAMPING 等，缺少"谁可以、在什么上下文、需要什么授权"的约束。
5. **`delay_ms` 当完成判据**：固定延时不能证明目标已稳定/首拍已出；Collie 必须用稳定窗口/首拍检查。
6. **隐式中转**：`actions_transfer` 里"必须先到 WBC"是任务层补丁；图本身不表达，调用方容易不知道。Collie 要求显式 via/边。
7. **周期/优先级与所有权分离**：`action_setting` 只说 runner/周期，不说谁拥有哪些关节；多 runner 并发时靠人工保证不双写。
8. **安全阈值硬编码**：跌落角度/角速度/计数写在配置里，但没有单位/标定/版本；Collie 要 `pending` + owner + 证据。
9. **状态分组不等于物理准入**：`STABLE/MOVING` 是任务层分类，不能替代关节/接触/支撑条件。

---

## 4. 对本次设计的直接启示

- 文件拆分可以借鉴（graph / execution / safety / task arbitration），但必须补：**条件、Profile 参数、所有权、超时、失败、版本、schema**。
- "allow_all/skip" 这类全局规则要变成**有类型、有原因、可校验**的配置，不能是裸字符串列表。
- `actions_transfer` 的"中间步骤"应升级为**显式 Action + 显式边 + 完成判据**；不允许运行时隐式插站。
- 安全/任务仲裁与普通准入分层，但必须共享同一套状态快照/事件/所有权。
- 不要复制 T1 的"四份文件联动"；Collie 的单一事实源是 Excel，生成物必须可 diff、可校验。

---

## 5. 引用方式

- 写"参考 T1 的 `action_ruler` 的图结构"，不要写"T1 用 52 节点/197 边，所以 Collie 也这样"。
- 写"T1 用 `delay_ms` 表达等待"，不要写"Collie 过渡用 150 ms"。
- 任何从 T1 借用的数值，必须标 `[假设]` 并说明为什么对 Collie 不成立/待验证。
