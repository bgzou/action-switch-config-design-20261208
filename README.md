# Collie Action 切换/准入准出配置设计 · 输入包

**用途**：给网页版 GPT 提供完整输入，产出 **Action ↔ Action 状态切换、准入准出的配置文件设计**（schema + 示例 + 校验 + 生成方案）。
**状态**：设计输入包，不是运行时配置，不是已批准安全设计。
**日期**：2026-12-08

---

## 1. 包里有什么

| 路径 | 内容 |
|---|---|
| `00_READ_ME_FIRST.md` | 边界、事实、证据规则、阅读顺序 |
| `01_PROMPT_FOR_GPT.md` | 完整任务书（可直接复制） |
| `PROMPT_TO_COPY.txt` | 纯任务书（从"任务"开始，复制用） |
| `LAUNCH_PROMPT.md` | 短版启动语（让 GPT 自己读仓库） |
| `02_CONTEXT_BRIEF.md` | Collie 项目、现有工具链、设计约束、T1 关系 |
| `03_CONFIG_DESIGN_REQUIREMENTS.md` | 硬性要求 C1–C16、概念清单、字段规则、验收 |
| `04_ADMISSION_EXIT_REQUIREMENTS.md` | 准入准出语义、G0–G7、Profile 行为、失败矩阵 |
| `05_EVIDENCE_MAP.md` | 论断→证据→强度 |
| `06_OPEN_QUESTIONS.md` | 必须裁决的问题 + 现有 13 个 OpenIssue |
| `07_GLOSSARY.md` | 术语 |
| `08_DELIVERABLE_SPEC.md` | HTML 结构、机器可读包、示例、评分、输出协议 |
| `data/` | 8 个 Sheet 的 CSV、action_graph.yaml/json、结构检查 |
| `docs/` | 现有设计说明、项目规则、README |
| `reference/` | T1 的 YAML/切换要求 + 实际配置样例 + 映射说明 |
| `source/Action_Design.xlsx` | 唯一设计源（快照） |
| `build.py` | 当前生成器（只做结构检查） |
| `MANIFEST.csv` / `SHA256SUMS.txt` | 文件清单/校验和 |

当前数据：**36 Action / 88 显式边 / 98 规则展开边 / 186 候选边 / 7 Profile / 5 Rules / 7 Dependencies / 8 Scenarios / 13 OpenIssues**；全部 `待评审`，0 已验证，结构检查 0 错误 5 提醒。

---

## 2. 怎么用

1. 打开 `PROMPT_TO_COPY.txt`，全选复制给网页版 GPT（开启联网/浏览）。
2. GPT 先读本仓库元文档，再按需读 `data/`、`docs/`、`reference/`。
3. 它产出 `ACTION_SWITCH_CONFIG_DESIGN.html` + `design_package/`（或降级为单文件 bundle）。
4. 把 HTML/压缩包带回给本地 Agent 实施。

懒人版：复制 `LAUNCH_PROMPT.md` 里的短句，让 GPT 自己读仓库里的 `01_PROMPT_FOR_GPT.md`。

---

## 3. 关键边界（给 GPT 和评审者）

- **这是运控软件架构的输入规格，不是架构设计**：只定义上层软件实现准入准出/策略切换所需的配置契约、行为语义、接口/hook、校验；不设计模块划分、线程/进程、类结构、Runner/PolicyManager 内部实现。
- **Excel 是唯一设计源**；运行时配置由 `build.py` 生成，不能成为第二份手工事实源。
- **不编数值**：Collie 拓扑/阈值/超时/增益/`owns_mask` 未冻结；未知用 `pending`/`UNKNOWN`，示例标 `[假设]`。
- **不升级状态**：全部 `待评审`；恢复/安全动作不等于大脑可直接调用。
- **单一写者/无空窗**：任何等待/拒绝期间保持必要支撑/平衡输出。
- **四足/双足边界**：跨形态只能经 Q2B/B2Q；CSV 只从 BASE 进入；回位仅双足。
- **T1 只作参考**：可借鉴状态机/TransitionSpec/配置分层，不复制阈值和"四份 YAML 联动"的坑。

---

## 4. 安全与公开范围

本仓库用于公开评审，内容为设计文档级数据：不含账号/密钥/ONNX/权重；`reference/t1_configs/` 是 T1 真机配置片段，仅作结构参考。若发现敏感信息，请指出，不要外传。

---

## 5. 仓库

`https://github.com/bgzou/action-switch-config-design-20261208`（公开；仓库名不含 Collie）
