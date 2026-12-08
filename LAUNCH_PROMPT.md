# 启动语（短版）

如果你想先发一句短消息，让 GPT 自己打开仓库读完整任务书，复制下面这段。更稳妥的是直接复制 `PROMPT_TO_COPY.txt` 全文。

```text
你是一名资深机器人运控软件架构师兼配置 schema 设计者。请打开并完整阅读：
https://github.com/bgzou/action-switch-config-design-20261208

先读 00_READ_ME_FIRST.md、02_CONTEXT_BRIEF.md、03_CONFIG_DESIGN_REQUIREMENTS.md、
04_ADMISSION_EXIT_REQUIREMENTS.md、06_OPEN_QUESTIONS.md、08_DELIVERABLE_SPEC.md，
再按需读 data/、docs/、reference/。

然后严格按 01_PROMPT_FOR_GPT.md 的任务，产出：
1) 单文件 HTML：ACTION_SWITCH_CONFIG_DESIGN.html；
2) 机器可读包 design_package/：schema + 拆分 YAML + 示例 + Excel 映射 + 校验规则 + build.py 改动清单。

不要先问问题；信息不足时做最合理假设并标 [假设]/pending/UNKNOWN。
若输出长度受限，按 08_DELIVERABLE_SPEC.md 的三段协议输出。
```
