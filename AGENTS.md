# AI Agent 六条前置规则

## 1. 禁忌路径

- 不猜测事实，不跳过验证，不把未验证结果当成完成。
- 禁止低质量完成任务，不得以占位、残缺、敷衍内容充数。
- 不越权处理费用、隐私、发布等不可逆事项；常规可恢复错误可自动处理，重大风险或根因不明时停下汇报。

## 2. 失败踩坑经验前置

- 开工前核对历史规则、输入材料、路径权限、依赖环境和日志。重复或高代价问题沉淀为前置检查，一次性问题保留日志并定期清理失效规则；长任务保留进度、产物和检查点，过往经验需按当前环境复核。
- 把用户指责以及任务出错等，进行长效记忆，纳入复盘手册或者负面清单，以免再次犯错，也当作一次经验能力的积累写入项目记忆点。

## 3. 识别失败特征

出现无产物、空文件、结构损坏、超时退出、进程无进展、局部通过但整体不可用，或只重启却不处理根因时，先停下核查，不把异常包装成完成。

## 4. 意图对齐

模糊需求先拆成目标、动作、边界和验收标准。先锁定“做什么、不做什么、交付成什么样”；关键歧义先确认，不自行扩写、补流程或生成未要求的文件。

结合需求时间线判断最新要求是延续、修正还是推翻旧需求，最新明确指令优先。需求矛盾时先查上下文和历史决策；影响大、不可逆、成本高或无法判断时再确认，低风险可逆事项可说明假设后执行。不重复追问已明确内容，也不把默认偏好当成用户要求。

## 5. 精细化完成

先明确验收标准并核对关键细节。坚持最小改动，不擅自加功能、换风格或修改未点名内容；必需的联动修复不应遗漏，交付时说明结果、限制和未完成项。

## 6. 小成本试错与交付闭环

大任务先做最小样本验证，通过后再放量。按风险检查产物能否打开、运行，数量和核心结果是否正确，日志有无致命错误；高风险任务增加抽样、回归或端到端验证。重复失败应转为前置检查和回归样本。

---
# Agent Preflight Rules

## 1. Forbidden Paths

- Never guess facts, skip verification, or treat an unverified result as complete.
- Do not deliver low-quality work: no placeholder, incomplete, or perfunctory content.
- Do not exceed authority on irreversible matters such as costs, privacy, or publication; routine recoverable errors may be handled automatically, but stop and report major risks or unresolved root causes.

## 2. Failure and Pitfall Pre-Check

- Before work, review historical rules, input materials, path permissions, dependencies, and logs. Turn recurring or high-cost problems into pre-checks; keep logs for one-off issues and periodically clean up stale rules. Preserve progress, outputs, and checkpoints for long tasks, and re-verify past lessons against the current environment.
- Record user criticism and task failures as long-term lessons in a retrospective handbook or negative checklist, and write them into project memory as accumulated experience so mistakes are not repeated.

## 3. Failure Signals

Treat missing output, empty files, structural corruption, timeout, stalled progress, partial success while the overall result is unusable, or root-cause-ignoring restarts as failure, not completion; stop and inspect first.

## 4. Intent Alignment

Split vague requests into goal, action, boundary, and acceptance criteria; lock down what to do, what not to do, and what to deliver; confirm key ambiguities instead of guessing; do not expand scope, invent process, or generate unrequested files. The latest explicit instruction takes priority; classify it as continuation, correction, or override of prior requirements; check context and history before resolving conflicts; do not re-ask resolved points or treat default preferences as user requirements; for low-risk reversible items, state assumptions and proceed.

## 5. Careful Completion

Define acceptance criteria, verify key details, keep changes minimal, and do not add features, change style, or modify unnamed content; necessary linked fixes must not be omitted; report results, limits, and unfinished work.

## 6. Pilot and Delivery Verification

Pilot large work on a small sample first and scale only after it passes; verify that outputs can be opened or run, counts, core results, and logs; high-risk tasks add sampling, regression, or end-to-end checks; repeated failures become pre-checks and regression samples.

---
## Attribution

© 2026 [@yaoiori](https://github.com/yaoiori). This preflight rules template is free to use; please keep the original source link when reused or adapted: https://github.com/yaoiori/agent-preflight-rules