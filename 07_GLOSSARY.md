# 07 · Glossary（术语表）

> 术语以 `docs/AGENTS.md`、`docs/Collie_Action_Switching_Design.md` 为准；本表用于统一设计与实现语言。

---

## 1. 对象

| 术语 | 定义 | 备注 |
|---|---|---|
| **Action** | 可调用的动作、控制模式、动作组合、姿态/形态过渡、异常恢复或安全接管 | 不是 Profile；不是一条边 |
| **Route / Edge / Transition** | 两个 Action 之间的一条有向调度关系 | 一行一个 from→to；允许平行边（不同 event/context） |
| **Profile** | 小脑内部交接机制：源如何退出、目标如何接管 | DIRECT/GATED/RAMP_CMD/OVERLAY/SEQUENCE/RECOVERY/HARDWARE |
| **Dependency** | 控制组合/基座依赖 | 不是 Route；不能作为跳转边 |
| **RecoveryRule** | 公共异常规则，展开为多条异常边 | 展开边 ID 形式 `<rule_id>::<source>` |
| **Scenario** | 评审用边序列 | 不是批准任务路径；不保证物理可行 |
| **ActionBundle** | 一个 Action 的执行组合（primary + overlay + owns_mask） | 本仓库未展开；设计可引用 |
| **Form** | 形态（四轮足/双轮足/过渡态） | 不是 Action |
| **Context** | 边匹配所需的上下文（form/source_mode/return_anchor/phase/resource 等） | 必须是结构化键值 |
| **Ownership / Scope** | 哪个 Action/Runner 拥有哪些关节/资源的写权限 | 单写者；OVERLAY 的 `owns_mask` |
| **Writer / Epoch** | 当前控制权持有者与版本令牌 | 交接必须原子；旧 epoch 写入被丢弃 |

---

## 2. 状态与过程

| 术语 | 定义 |
|---|---|
| **request** | 大脑/内部/安全链发起"想走某条边" |
| **accepted** | 路由器确认边存在、未禁用、调用方有权、上下文匹配 |
| **admitted** | 源退出、目标准入、边条件、资源/Profile 前提满足（或进入等待） |
| **source exit** | 源确认可以安全让出控制 |
| **handoff** | 控制权从源到目标的原子时刻；有唯一 writer/epoch |
| **enter** | 目标已接管并完成首拍/初始化 |
| **stabilize** | 目标通过稳定窗口/完成判据 |
| **running** | 目标稳定并持续执行 |
| **switch_ready** | 当前目标稳定且允许接受下一个普通请求；不等于动作完成/安全 |
| **reject** | 请求不成立，保持源输出 |
| **wait** | 条件暂不满足但可等待；源保持必要输出 |
| **unknown** | 数据缺失/过期/置信度不足，不能判定 |
| **abort** | 已开始的过渡被主动停止，按回退/安全路径处理 |
| **fault** | 检测到异常，进入异常/安全分流 |
| **degraded** | 非安全可选能力不可用，但主功能可运行；必须带原因 |

---

## 3. 条件与数据

| 术语 | 定义 |
|---|---|
| **Signal** | 准入可引用的状态快照字段（q/dq/tau/姿态/轮速/接触/phase 等） |
| **Predicate** | 有类型的条件数据（all/any/not/compare/between/dwell/...） |
| **GuardSet** | 命名、可复用的条件集 |
| **pending** | 值未冻结：`{value: null, unit, status: pending, owner, evidence}` |
| **assumed / `[假设]`** | 示例或推断值，不是 Collie 标定 |
| **UNKNOWN** | 证据不足，无法给出结论/数值 |
| **freshness** | 信号最大允许年龄；过期视为不可用 |
| **confidence** | 估计量（支撑/接触/滑移等）的置信度 |
| **hysteresis / dwell / debounce** | 迟滞/持续满足/去抖，防止边界抖动 |
| **fail-closed** | 未知/异常时默认拒绝或不开放 |
| **N/A safety bypass** | 独立安全抢占不等待普通退出；必须带原因/规则引用 |

---

## 4. Profile 语义（速查）

| Profile | 一句话 |
|---|---|
| DIRECT | 条件通过且输出兼容后原子交接 |
| GATED | 源持续控制，等待退出/接管条件 |
| RAMP_CMD | 对速度/参考命令做变化率限制（不是 Actor 输出混合） |
| OVERLAY | 保留基座，只移交声明的关节/输入资源 |
| SEQUENCE | 实际动作序列调度，内部完成源收尾与交接 |
| RECOVERY | 按状态分类进入已定义恢复动作，保持必要支撑 |
| HARDWARE | 独立硬件保护响应，不等待普通 Action |

---

## 5. 安全与异常

| 术语 | 定义 |
|---|---|
| **大脑** | 任务层，发起已批准动作组合 |
| **小脑 / 运控内部** | 实际控制交接、准入准出、仲裁、恢复执行 |
| **安全管理器** | 异常检测、安全接管、恢复/复位授权；独立旁路 |
| **硬件保护** | 断能/抱闸/急停等独立保护；终端状态 |
| **ABORT** | 变身中途源侧回退（回源锚点） |
| **COMPLETE** | 变身中途目标侧受控完成（从实测状态重新规划） |
| **DAMPING_SAFE** | 仍需可信执行条件的主动阻尼/局部接管；不保证站稳 |
| **PASSIVE_OUTPUT** | 驱动器定义的终端安全状态；无软件普通后继 |
| **锁存（latch）** | 故障/安全状态保持，需人工授权/复位 |
| **复位（reset）** | 故障清除、人工授权、形态匹配后重建控制；边 kind=复位 |

---

## 6. 实现与工具

| 术语 | 定义 |
|---|---|
| **设计合同** | `action_graph.json/yaml`，描述设计数据，不是运行时配置 |
| **运行时配置** | 框架可加载的 Action 切换配置（本设计目标） |
| **Schema** | JSON Schema，管结构；语义校验另做 |
| **错误码** | 含文件/字段/期望/实际/类别的可定位错误 |
| **round-trip** | Excel→配置→校验→diff 的可重复生成 |
| **golden trace** | 一段可回放的切换记录，用于逐拍对比 |
| **SIL/HIL** | 软件在环/硬件在环测试 |

---

## 7. 命名约定（建议）

- Action ID / Edge ID / Rule ID / Profile ID：大写字母、数字、下划线（现有 `E001`、`REC-01`、`QUAD_STAND` 保持不变）。
- 字段名：`lower_snake_case`。
- 单位：`ms`、`rad`、`rad/s`、`m/s`、`m/s^2`、`N*m`、`Hz`、`-`（无量纲）。
- 状态值：`待评审` / `已评审` / `已实现` / `已验证` / `禁用`（若配置用英文 token，必须给映射）。
- 条件 ID：`G_<语义>_<序号>` 或 `<action>.<entry|exit>`；不得用自然语言句子当 ID。
