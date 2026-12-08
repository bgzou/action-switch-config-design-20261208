# Redactions / 公开范围说明

本仓库为公开评审输入包，内容为设计文档级数据，不是企业源码或运行时配置。

## 已做的脱敏

- `reference/t1_configs/action_manager.yaml`：内部 wiki 链接替换为 `<REDACTED_INTERNAL_WIKI_URL>`。
- 未包含：ONNX/权重/轨迹二进制、账号/密钥、私钥、CI token、生产数据库连接。

## 仍可能存在的内部信息

- `reference/t1_configs/*.yaml` 来自 T1 真机部署片段，包含 T1 的动作名、参数、阈值和注释；这些是 T1 的配置证据，不是 Collie 的冻结参数。
- `data/`、`docs/` 含 Collie 设计文本与需求编号；不含凭据。
- 若你发现不应公开的内容，请在评审中标注具体文件/行，不要外传。

## 使用限制

- 仅用于架构/配置设计评审，不得作为机器人控制命令、标定值或安全验证依据。
- T1 数值不得直接迁移到 Collie；Collie 未冻结项见 `02_CONTEXT_BRIEF.md` §6。
