# 02 · Context Brief（Collie 项目与现有设计基线）

> 本文件给设计者提供"做设计必须知道的事实"。细节以 `data/` 和 `docs/` 为准；本文件中的"未冻结"项不得被当成事实。

---

## 1. 产品与运控边界

Collie 是轮足机器人。当前设计同时覆盖两种形态：

- **四轮足（QUAD）**：四轮滑行/踏步、站立、坐、趴、变形、楼梯、牵绳跟随、四足动作库。
- **双轮足（BIPED）**：以 `BIPED_RL_BALANCE_BASE` 为下肢/躯干平衡底座，可在其上叠加交互（`BIPED_HAND_GUIDED`）、CSV 上肢 Overlay、全身 RL、上肢回位、示教等。

跨形态只有两条正常桥：`Q2B_TRANSITION`（四足→双足）和 `B2Q_TRANSITION`（双足→四足）；不允许普通边跨形态直跳。

**分工**：

- **大脑**：发起已批准的任务动作组合/模式请求（`initiator=大脑`）。
- **小脑/运控内部**：实际控制交接、准入准出、控制权仲裁、序列调度、恢复执行（`initiator=运控内部`）。
- **安全管理器/硬件保护**：异常接管、急停、硬件保护（`initiator=安全管理器` 或 `安全管理器/硬件保护`）；独立旁路，不等待普通准入。
- **框架团队**（另一团队）：基于 Roboparty `roboparty_deploy` 实现加载器、Registry、PolicyManager、TransitionController、JointMux、OutputGuard、状态发布。
- **本工具/本仓库**：设计、评审、生成合同；不是机器人运行时。

> "双足站立"是对外话术；工程上它是动态平衡控制形态。是否/何时允许静态锁止未冻结；设计不要假设"双足=腿足静态站立"。

---

## 2. 当前设计数据（唯一事实源）

`source/Action_Design.xlsx` 有 8 个 Sheet：

| Sheet | 行数 | 作用 |
|---|---:|---|
| Actions | 36 | 节点定义：身份、形态、控制方式/范围、启动/退出要求、可中断、失败去向、调用方、终端/锁存、关键参数 |
| Routes | 88 | 显式有向边：event/kind/initiator/source_exit/target_entry/edge_guard/profile/timeout/rejection/failure/context/status/source |
| Profiles | 7 | 内部交接机制：DIRECT/GATED/RAMP_CMD/OVERLAY/SEQUENCE/RECOVERY/HARDWARE |
| RecoveryRules | 5 | 公共异常规则：REC-01 四足直立恢复、REC-02 跌倒起身、REC-03 姿态过渡中止、REC-04 阻尼接管、REC-05 硬件保护 |
| Dependencies | 7 | 控制组合/基座依赖，不是 Route |
| Scenarios | 8 | 评审场景（边序列），不是批准任务路径 |
| OpenIssues | 13 | 未决项（变身 phase、双足输出完整性、CSV 路径、控制权、硬件语义等） |
| V1.3原路由 | 27 | 历史追溯，不参与构建 |

**展开后的候选边 186 条**：55 正常、6 中断、109 异常、12 恢复、4 复位。全部 `待评审`，0 条 `已验证`。

### 2.1 四类对象（不能混用）

| 对象 | 定义 | 不是什么 |
|---|---|---|
| Action | 可调用的动作、控制模式、动作组合、姿态/形态过渡、恢复或安全接管 | 不是 Profile；不是一条边 |
| Route | 两个 Action 之间的一条有向调度关系；一行一个源一个目标 | 不是依赖；不是自动图路径 |
| Profile | 小脑内部交接机制（怎么退出/等待/交接/覆盖/序列/恢复/硬件响应） | 不是可调用节点 |
| Dependency | 控制组合关系（如平衡基座持续运行） | 不是可调用边 |

### 2.2 边的 kind

| kind | 含义 | 约束 |
|---|---|---|
| 正常 | 正常任务完成/正常模式切换 | 任务路径搜索只用这类显式边 |
| 中断 | 用户取消/普通停止请求 | 安全接管不算中断 |
| 异常 | 异常分流、安全接管、恢复失败分流 | 公共规则展开的边都是异常 |
| 恢复 | 恢复动作完成并交回稳定状态 | 不能标成正常；不进入任务路径搜索 |
| 复位 | 安全模式经授权后重建控制 | 必须带 `form`/`return_anchor` 上下文，只能回当前形态 |

### 2.3 边的字段（现状）

`edge_id, from, to, event, kind, initiator, source_exit, target_entry, edge_guard, profile_id, timeout, rejection, failure, context, status, source`

- `source_exit` 普通边引用 `<from>.exit`；独立安全抢占可写 `N/A：...`。
- `target_entry` 引用 `<to>.entry`，但仍需确认目标动作自身的物理可执行条件。
- `timeout` 当前全部是 `待冻结`（显式边）或 `按安全配置；待冻结`（展开边）。
- `context` 是自由文本：`form=...; source_mode=...; return_anchor=...; skill_id ...; recovery_anchor=...` 等，120 条边有内容。
- `status`：待评审 / 已评审 / 已实现 / 已验证 / 禁用。

### 2.4 Profile（现状，只有文字说明）

| ID | 语义 | 当前 constraints |
|---|---|---|
| DIRECT | 条件通过后原子交接；目标初始化、首拍检查 | 已提交输出与目标首拍需兼容；禁止双写 |
| GATED | 源持续可控；等待源退出与目标入口 | 等待超时不撤销平衡输出 |
| RAMP_CMD | 目标初始化；对速度命令做变化率限制 | 不是 Actor 输出混合 |
| OVERLAY | 底座持续控制，原子交接指定关节/输入资源 | 平衡相关关节不得被覆盖 |
| SEQUENCE | 请求序列接管调度；源在安全交接前持续运行 | 调度进入不等于 PD 立即接管 |
| RECOVERY | 状态分类后选择验证范围内的恢复 Action；保持必要支撑 | 不能仅凭源 Action 名称回退 |
| HARDWARE | 独立保护链选择已验证硬件响应 | 不能等待普通 Action 完成 |

参数（ramp 上限、wait 超时、owns_mask、分阶段超时、恢复尝试次数等）全部 `待冻结`，当前不可执行。

### 2.5 公共异常规则（现状）

| rule | 目标 | 源数量 | 说明 |
|---|---|---:|---|
| REC-01 | QUAD_STAND_RECOVERY_PD | 6 | 仍直立、可靠支撑、恢复域内；楼梯/半变身/承载示教排除 |
| REC-02 | QUAD_FALL_RECOVERY | 17 | 已落地稳定、无严重机械故障、起身域匹配 |
| REC-03 | QUAD_POSE_ABORT_TO_SUPPORT_PD | 6 | 姿态过渡自身重规划不可行或异常升级 |
| REC-04 | DAMPING_SAFE | 34 | 主动阻尼确实降低风险且反馈可信；双足不得默认全身阻尼 |
| REC-05 | PASSIVE_OUTPUT | 35 | 独立硬件保护；不等待软件动作；终端状态 |

**重叠问题**：同一个源 Action 可能同时出现在 REC-01/02/04/05 的 sources 中（如 `QUAD_STAND` 命中 4 条）。当前 `build.py` 只展开，不判断规则优先级/互斥/物理可行性。配置设计必须解决"运行时如何在重叠规则中选择"，否则展开边无法执行。

---

## 3. 现有工具链与缺口

```text
Action_Design.xlsx（唯一数据源）
  → build.py（标准库读取 xlsx）
  → action_graph.json / action_graph.yaml（设计合同，JSON 子集）
  → Action_Graph.html（离线交互图）
  → Action_Graph.md（按组 Mermaid）
  → Route_Test_Matrix.csv（测试模板）
  → Validation_Report.md（结构检查）
```

`build.py` 当前做的检查（仅结构）：

- Action/edge/profile/rule/scenario ID 唯一；
- 边引用有效 Action/Profile；
- `source_exit`/`target_entry` 与 from/to 一致（安全旁路除外）；
- `PASSIVE_OUTPUT` 不能有普通后继；
- 场景相邻边端点连续；
- 入边/出边/异常边/中断边缺失提醒；
- 重复候选边提醒。

**没有做**：schema 校验、条件语义、Profile 参数、规则优先级、所有权/单写者、形态边界、阈值/单位、未知值处理、运行时配置生成。

---

## 4. 已确认的设计约束（来自 AGENTS.md）

这些是当前项目的设计原则，配置设计必须尊重；若你认为需要改变，必须显式说明理由和影响。

1. **Action 是可调用行为**；列入总表不等于允许大脑直接调用安全/恢复动作。
2. **任何时刻每个受控关节只有一个有效输出源**；必要的支撑/平衡控制不能因切换出现空窗。
3. **默认直接交接仅适用于已满足接管范围且输出连续性经过验证的情况**；不要为减少配置取消必要的过渡动作或检查。
4. **四足/双足形态边界**：四足动作只与四足状态交接；双足动作只与双足状态交接；跨形态必须经 Q2B/B2Q 及 ABORT/COMPLETE。
5. **Q2B/B2Q 不倒放原轨迹**：中途失败按 phase 选择源侧 ABORT 或目标侧 COMPLETE；一旦选择 ABORT，失败直接进安全分支，不再切 COMPLETE；目标侧 COMPLETE 从实测状态重新规划。
6. **CSV 只从 `BIPED_RL_BALANCE_BASE` 直接进入**（E056）；若当前在 `BIPED_HAND_GUIDED`，先经 E052 退回 BASE，不在 HAND 上叠加。
7. **外力阻挡**：暂停 CSV、停止上肢输出、交给 `BIPED_UPPER_BODY_COMPLIANT_HOLD`，下肢平衡继续；外力仍在时禁止强制回位；默认不自动恢复 CSV。
8. **`UPPER_BODY_RETURN_HOME_PD` 仅限双足上肢**；四足不得经过它回位，也不得由它进入双足；必须保留 `return_anchor`（HAND/BASE）与上肢资源上下文；Home ≠ 任意 CSV 首帧。
9. **`QUAD_POSE_ABORT_TO_SUPPORT_PD`** 是兜底回退：源 transition 自己先重规划；只有重规划不可行或异常升级才进入；按 `source_action + phase` 选源锚点回退 profile；不规划目标侧/第三锚点。
10. **`DAMPING_SAFE` 是仍需可信执行条件的主动控制模式；`PASSIVE_OUTPUT` 是硬件定义的终端安全状态**；后者不设置软件普通后继。
11. **`BIPED_FULLBODY_TO_BALANCE` 是全身平衡 RL 退出策略，不是 PD**；未验证前 P2、不开放。
12. **`TEACH_DRAG` 仅限双足上肢非承载关节**；进入前必须停用外力→速度映射。
13. **状态/优先级**：P0/P1/P2 是开发优先级，不是安全抢占优先级。

---

## 5. 与 T1 参考设计的关系

T1 项目（公开仓库）已经做过两件事，本仓库把它们作为**参考**：

1. **YAML 配置体系要求（R1–R15）**：单一事实源、分层、稳定 ID、单位/frame、严格枚举、schema+语义校验、不可变、版本/SHA、站点覆盖、可迁移、可观测、无逻辑、安全默认拒绝、示例可校验。
2. **切换/过渡要求**：统一状态机 `IDLE → REQUESTED → ADMITTED → PREPARE_EXIT → WAIT_EXIT → HANDOFF → ENTER → STABILIZE → RUNNING` + `ABORT/ROLLBACK/FAULT/SAFE`；`TransitionSpec` 用数据描述 kind/phases/anchor/guards/ownership/history/command/timeouts/fallback/events/logging；9 种过渡策略；12+ 案例；单写者/epoch；`switch_ready` 权威。

**可借鉴**：状态机、TransitionSpec 字段思想、"差异用数据表达而不是专门分支"、准入/等待/交接/稳定的分层、失败矩阵、验收矩阵。

**不要复制**：

- T1 的四份 YAML 联动、重复关节数组、字符串枚举、无 schema 校验；
- T1 的具体阈值、时长、增益、重力包络、关节数、拓扑；
- T1 的"暂停推理→换指针→重置"式无过渡切换（只适合调试，不适合本设计）；
- 每个控制器自己实现 `ExitCheck/PreRunOnce`；
- 图寻路自动插中转、调用方不知道；
- 两份模型输出直接线性插值做形态切换；
- 过渡期间两个 runner 都写关节；
- `switch_ready` 只看动作名/定时器。

---

## 6. 未冻结项（必须显式表达，不能编）

| 类别 | 未冻结内容 |
|---|---|
| 本体/拓扑 | 关节数、顺序、左右定义、轮径/传动、闭环关节、URDF、质量/质心 |
| 双足 | 动态平衡 vs 静态锁止；平衡基座接管域；上肢 home pose；`owns_mask` |
| 变身 | 真实 phase、机构锁止、支撑估计、源/目标回退域、重力包络、超时 |
| 数值 | 所有 timeout、ramp 上限、恢复尝试次数、稳定窗口、阈值、增益、限幅 |
| 资源 | CSV 首帧/末帧、动作库末态、全身 RL 权重/训练域 |
| 硬件 | Passive 语义、急停分级、驱动断能/抱闸、看门狗 |
| 框架 | 计算平台/推理后端、是否允许改 `inference_node`、配置是否热加载、状态/事件接口 |

配置设计必须能表达"这个值是未知的、谁负责、怎么验证"，而不是用 0/空字符串/默认值假装已知。

---

## 7. 设计者需要产出的"可实施性"

最终由本地 Agent 把设计落到：

- `Action_Design.xlsx`（可能新增 Sheet/列，或明确"哪些结构化数据放哪里"）；
- `build.py`（读取、校验、生成运行时配置）；
- 新的生成物（如 `action_switch_config.yaml` / 拆分文件 / JSON Schema）；
- `docs/`（设计说明、字段表、错误码、迁移）；
- `Route_Test_Matrix.csv` / 测试说明（准入/拒绝/失败三类）。

因此你的设计必须回答：**Excel 里新增什么、build.py 怎么生成、生成物长什么样、怎么校验、错误码是什么、哪些字段仍待冻结**。只给原则或只给一个示例文件不够。
