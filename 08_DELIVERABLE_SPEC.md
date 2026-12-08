# 08 · Deliverable Spec（交付物与输出协议）

> 你的交付会被本地 Agent **直接实施**（改 Excel、`build.py`、生成配置、写文档、测校验），也会被运控/框架团队评审。所以既要"人能评审"，也要"机器能落地"。

---

## 1. 交付物 A：单文件 HTML 设计文档

**文件名**：`ACTION_SWITCH_CONFIG_DESIGN.html`
**语言**：中文；字段名/ID 用英文；代码块用 YAML/JSON。
**形式**：单文件、离线可开；内联 CSS/JS/SVG；不依赖 CDN/外部图片；打印/投屏可读。

### 1.1 必须包含的章节

| # | 章节 | 必须内容 |
|---|---|---|
| 0 | 阅读清单与证据边界 | 实际读了哪些文件、没读哪些、对结论的影响；哪些是 `[假设]`/`UNKNOWN` |
| 1 | 结论摘要 | 一页纸：推荐的文件拆分、核心 schema、准入算法、7 Profile、必须裁定的决策；决策表（决策/理由/替代/代价） |
| 2 | 现状与问题 | 36/88/98/186 事实；文字条件不可执行；Profile 无参数；规则重叠；pending；现有 build.py 缺口 |
| 3 | 概念模型与文件地图 | Action/Transition/Profile/Guard/Signal/Recovery/Context/Ownership 的关系图；文件清单与加载顺序 |
| 4 | ActionSpec | 字段表（名/类型/必填/单位/枚举/默认/owner/consumer/失败语义）；示例 6 个 Action |
| 5 | TransitionSpec | 字段表；from/to/event/kind/initiator/source_exit/target_entry/edge_guard/profile/timeout/rejection/failure/context/status/source 的映射；示例 13 条边（见 §4） |
| 6 | ProfileSpec | 7 个 Profile 的参数 schema、准入/退出/完成/失败、适用/不适用、保证/不保证；一张"Profile × 场景"矩阵 |
| 7 | Guard/Signal | 信号目录；谓词 AST；单位/新鲜度/迟滞/去抖；pending 结构；至少 6 个条件集示例；自然语言→谓词的迁移规则 |
| 8 | 准入准出状态机 | 状态/事件/超时/取消/幂等；G0–G7 门与聚合；等待/拒绝/未知；**配置需要声明的周期/交接时刻约束**（50 Hz 策略 × 200 Hz RT 只作为约束示例，不设计调度器）；所有权/epoch/单写者；switch_ready |
| 9 | 恢复/安全规则 | 展开 vs 运行时规则；重叠选择/优先级/互斥；ABORT/COMPLETE；DAMPING/PASSIVE；构建期检测 |
| 10 | 配置生成与校验 | Excel→配置字段映射；新增 Sheet/列；`build.py` 改动；JSON Schema；错误码表；负向测试；diff/round-trip |
| 11 | 示例包 | 完整示例（至少覆盖 §4）；至少 10 个坏配置及预期错误；"新增边/动作"checklist |
| 12 | 测试/验收 | Schema/单元/回放/SIL/HIL/真机矩阵；指标；准入门槛 |
| 13 | 待决/假设 | 逐条列出 `[假设]`、`UNKNOWN`、需要谁提供什么证据 |
| 14 | 实施清单 | 给本地 Agent 的逐文件改动清单（Excel/ build.py / 新文件 / 文档 / 测试） |

### 1.2 必须有的图（内联 SVG，至少 6 张）

1. 对象关系图（Action/Route/Profile/Guard/Signal/Recovery/Context/Ownership）；
2. 文件地图 + 加载顺序；
3. 准入状态机（含 ABORT/FAULT/SAFE）；
4. 一次 GATED 切换的时序图（请求→准入→等待→交接→进入→稳定），标出 50/200 Hz、ZOH、超时；
5. 所有权/单写者图（source/target/transition 三方 + JointMux/OutputGuard）；
6. 恢复规则选择决策树（含重叠/优先级/安全默认）。

### 1.3 必须有的表

- 字段表（Action/Transition/Profile/Guard/Signal/Recovery）；
- Profile × 场景矩阵；
- 失败/拒绝/升级矩阵；
- 错误码表（≥20 条）；
- Excel→配置映射表；
- 验收矩阵；
- 假设/未决清单。

---

## 2. 交付物 B：机器可读包（首选）

**目录名建议**：`design_package/`，与 HTML 一起交付。若网页 GPT 不能生成多文件，用 §3 的单文件替代。

```text
design_package/
  README.md                     # 包内文件说明/版本/如何校验
  schema/
    action_switch.schema.json   # 或按文件拆多个 schema
  config/
    actions.yaml
    transitions.yaml
    profiles.yaml
    guards.yaml
    signals.yaml
    recovery_rules.yaml
    index.yaml                  # 文件清单/版本
  examples/
    full_example.yaml           # 一套可通过校验的完整示例
    bad_configs/                # ≥10 个坏配置 + expected_error.md
  mapping/
    excel_to_config.csv         # 每个 Excel 列/Sheet → 配置字段/转换规则
    enum_mapping.csv            # 中文枚举 ↔ 英文 token（若采用）
  validation/
    validation_rules.md         # 语义校验清单 + 错误码
    test_cases.md               # 正/负向测试
  implementation/
    build_py_change_list.md     # build.py 改动清单（函数/输出/失败行为）
    excel_change_list.md        # 新增 Sheet/列/数据迁移
  open_questions.md             # 与 06 对应的裁决结果
```

要求：

- 所有 YAML 必须能被 `yq`/PyYAML 解析（无自定义 tag）；JSON 合法。
- 示例必须自洽：ID 引用、上下文、owner、shape 一致；所有未冻结值用 `pending`。
- `full_example.yaml` 至少包含 36 个 Action 的**节点定义**（可用 `status: planned` 表示未开放）和 13 条代表性 Transition（见 §4）；其余边给生成规则/映射，不必逐条写全。
- `excel_to_config.csv` 必须覆盖 `Actions.csv`/`Routes.csv`/`Profiles.csv`/`RecoveryRules.csv` 的每个字段。

---

## 3. 若无法生成多文件：单文件降级方案

输出一个 `COLLIE_ACTION_SWITCH_CONFIG_BUNDLE.yaml`，顶层：

```yaml
schema_version: "0.1"
files:
  config/actions.yaml: |
    ...
  config/transitions.yaml: |
    ...
  schema/action_switch.schema.json: |
    ...
```

每个文件内容用 YAML 块字符串；同时在 HTML 附录给出同样的内容。**不要**只给一段伪代码。

---

## 4. 必须覆盖的示例（最低集）

### 4.1 Action 节点（6 个）

`QUAD_STAND`、`Q2B_TRANSITION`、`BIPED_RL_BALANCE_BASE`、`BIPED_BALANCE_CSV_OVERLAY`、`DAMPING_SAFE`、`PASSIVE_OUTPUT`。

### 4.2 Transition（13 条）

1. `QUAD_STAND → QUAD_ROLLING`：正常，RAMP_CMD；
2. `QUAD_ROLLING → Q_MOVING_TO_STAND_PD`：正常，SEQUENCE，源不要求已站定；
3. `Q_MOVING_TO_STAND_PD → QUAD_STAND`：正常，DIRECT，稳定窗口；
4. `QUAD_STAND → Q2B_TRANSITION`：正常，GATED；
5. `Q2B_TRANSITION → BIPED_RL_BALANCE_BASE`：正常，GATED；
6. `Q2B_TRANSITION → Q2B_ABORT_TO_QUAD_STAND`：异常，RECOVERY（源侧）；
7. `Q2B_TRANSITION → Q2B_COMPLETE_TO_BIPED_BALANCE`：异常，RECOVERY（目标侧）；
8. `BIPED_RL_BALANCE_BASE → BIPED_BALANCE_CSV_OVERLAY`：正常，OVERLAY，`form=BIPED; source_mode=BASE`；
9. `BIPED_BALANCE_CSV_OVERLAY → BIPED_UPPER_BODY_COMPLIANT_HOLD`：异常，RECOVERY，外力阻挡；
10. `BIPED_BALANCE_CSV_OVERLAY → UPPER_BODY_RETURN_HOME_PD`：中断，OVERLAY；
11. `BIPED_HAND_GUIDED → BIPED_RL_BALANCE_BASE`：正常，OVERLAY，退出交互；
12. `DAMPING_SAFE → QUAD_STAND`：复位，GATED，`form=QUAD; return_anchor=ST`；
13. `任意 → PASSIVE_OUTPUT`：异常，HARDWARE，无软件后继。

### 4.3 规则（5 条）

REC-01/02/03/04/05 各一条展开示例 + 重叠选择示例（`QUAD_STAND` 同时命中 4 条时怎么选）。

### 4.4 坏配置（≥10）

缺必填、非法枚举、悬空引用、跨形态普通边、PASSIVE 有普通后继、恢复边标正常、所有权冲突、缺单位、pending 被当默认、规则重叠无优先级、场景不连续、负超时。

---

## 5. 输出协议（重要）

1. **优先**：在 Canvas/文件中生成 `ACTION_SWITCH_CONFIG_DESIGN.html` + `design_package/`，给下载。
2. **若不能生成文件**：在对话中按三段输出，严格用标记：
   - `PART1_START` … `PART1_END`：HTML 的 `<head>` + 第 0–7 章；
   - `PART2_START` … `PART2_END`：第 8–12 章；
   - `PART3_START` … `PART3_END`：第 13–14 章 + 机器可读包（YAML/Schema 代码块）。
3. **若仍超长**：先给 HTML 的第 0–8 章 + 核心 YAML；明确说"剩余部分下一轮"，不要静默截断。
4. 开头先给"阅读清单 + 一页结论"；结尾给"待决/假设清单"。
5. 不确定时写 `UNKNOWN` + 解决路径；不要编造。

---

## 6. 评分（100 分）

| 维度 | 分值 | 看什么 |
|---|---:|---|
| 事实与边界 | 10 | 不编数字；区分 A/B/C/D 证据；T1 只作参考；状态不升级 |
| 配置结构 | 15 | 文件拆分合理；单一事实源；加载顺序；可 diff |
| Action/Transition schema | 20 | 字段完整；准入/退出/边条件分层；单位/枚举/必填/pending |
| Profile 参数化 | 10 | 7 种机制可配置；安全字段；完成/失败 |
| Guard/谓词 | 15 | 有类型、可复用、可校验；无任意代码；未知值 |
| 准入算法/状态机 | 10 | G0–G7；等待/拒绝/未知；单写者/无空窗；超时/失败 |
| 恢复/安全规则 | 5 | 重叠选择；ABORT/COMPLETE；PASSIVE/DAMPING |
| 生成/校验 | 10 | Excel 映射；build.py 清单；错误码；负向测试 |
| 示例/可实施性 | 5 | 13 条边 + 坏配置 + 实施清单能直接落地 |

**及格线**：≥70；低于 70 的重点是"不能实施"或"编造事实"。

---

## 7. 禁止事项

- 不要把 T1 的数值/拓扑/阈值写成 Collie 事实；
- 不要用 0/空字符串/默认值表示未冻结；
- 不要把"异常按安全规则"当条件；
- 不要设计成"每条边一段代码/一个专门分支"；
- 不要让运行时配置成为第二份手工维护的事实源；
- 不要声称读过没读的文件，不要声称已验证。
