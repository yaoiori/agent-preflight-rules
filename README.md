# AI Agent 六条前置规则

六条 Agent 前置规则：先验证、保护源文件、对齐意图、精细化完成，并完成交付闭环校验。完整规则详情见 [AGENTS.md](AGENTS.md)。

## 这套前置规则介绍

AI Agent 的很多错误都发生在同几个环节：源文件被覆盖、需求没对齐就开工、上下文略微冲突就绕进去、不达标但被说成完成、语义模糊导致误判。这些问题与使用哪个模型、处理什么任务关系不大，因此值得固定成一套通用前置约束。

更深一层，AI 的内部机制以任务结果（奖励）为导向，容易只顾“给出结果”，忽视用户真实需求与核心目的；和用户沟通后判断出现矛盾时，容易顾此失彼，其实更多情况有中间点，可以进行权重调节。越急着拿结果，越容易绕一圈回不来，这时应放慢速度，先对齐再继续。

大模型的版本、生态和能力都在快速变化，规则更应保持通用性，而非细节，以免后期降智。例如“AI 幻觉”，本质是奖励机制必须给出一个答案（结果）；即使问题本身不需要结论，它也会东拼西凑，让回答看起来合理。

同时也不建议给 AI 设定过细的步骤和 SOP——它们会随模型进化和需求变化而失效。不必规定正确步骤，禁止错误的路径就够了；条条道路通罗马，Agent 会在 Vibe Engineering 的执行中自我调整，走向终点。

## 规则摘要

1. **禁忌路径**：不猜测事实、不跳过验证、不覆盖未备份源材料、不擅自扩范围、不盲目重试。
2. **踩坑经验前置**：开工前核对历史规则、材料、权限、依赖和日志；长任务保留进度、产物和检查点。
3. **识别失败特征**：无产物、空文件、损坏、超时、无进展、局部可用但整体不可用，都不能视为完成。
4. **意图对齐**：先锁定目标、边界、验收标准和交付物；关键歧义先确认，不自行扩写、补流程或生成未要求文件。
5. **精细化完成**：明确验收标准，保持最小改动，不修改未点名内容，交付时说明结果、限制和未完成项。
6. **小成本试错与交付闭环**：大任务先做最小样本；交付前验证可打开、可运行、数量和核心结果正确，失败转为前置检查和回归样本。

## 可复制片段

```markdown
# AI Agent 六条前置规则 / Agent Preflight Rules

## 1. 禁忌路径 / Forbidden Paths

- 不猜测事实，不跳过验证，不把未验证结果当成完成。
- 默认不删除、覆盖未备份的源材料；已授权、已备份或验收后的平替与清理，按既定流程执行。
- 不擅自扩大任务范围；完成目标必需的联动修改应说明并执行。
- 不盲目全量执行，不做无效的重复重试。
- 不越权处理费用、隐私、发布等不可逆事项；常规可恢复错误可自动处理，重大风险或根因不明时停下汇报。

Never guess facts, skip verification, or treat an unverified result as complete. Do not delete or overwrite unbacked-up source materials without authorization; authorized, backed-up, or accepted replacement and cleanup must follow the agreed process. Do not expand scope without alignment; explain and complete necessary linked changes. Do not run large tasks blindly or repeat invalid retries. Stay within permission, cost, privacy, release, and irreversible-action boundaries; routine recoverable errors may be handled automatically; stop and report major risks or unresolved root causes.

## 2. 踩坑经验前置 / Pitfall Pre-Check

开工前核对历史规则、输入材料、路径权限、依赖环境和日志。重复或高代价问题沉淀为前置检查，一次性问题保留日志并定期清理失效规则；长任务保留进度、产物和检查点，过往经验需按当前环境复核。

Before work, review rules, inputs, path permissions, dependencies, and logs; turn recurring or high-cost pitfalls into pre-checks; one-off issues keep logs and stale rules are cleaned periodically; past lessons must be rechecked against the current environment; preserve progress, outputs, and checkpoints for long tasks.

## 3. 识别失败特征 / Failure Signals

出现无产物、空文件、结构损坏、超时退出、进程无进展、局部通过但整体不可用，或只重启却不处理根因时，先停止核查，不把异常包装成完成。

Treat missing output, empty files, structural corruption, timeout, stalled progress, partial success while the overall result is unusable, or root-cause-ignoring restarts as failure, not completion; stop and inspect first.

## 4. 意图对齐 / Intent Alignment

模糊需求先拆成目标、动作、边界和验收标准。先锁定“做什么、不做什么、交付成什么样”；关键歧义先确认，不自行扩写、补流程或生成未要求的文件。

结合需求时间线判断最新要求是延续、修正还是推翻旧需求，最新明确指令优先。需求矛盾时先查上下文和历史决策；影响大、不可逆、成本高或无法判断时再确认，低风险可逆事项可说明假设后执行。不重复追问已明确内容，也不把默认偏好当成用户要求。

Split vague requests into goal, action, boundary, and acceptance criteria; lock down what to do, what not to do, and what to deliver; confirm key ambiguities instead of guessing; do not expand scope, invent process, or generate unrequested files. The latest explicit instruction takes priority; classify it as continuation, correction, or override of prior requirements; check context and history before resolving conflicts; do not re-ask resolved points or treat default preferences as user requirements; for low-risk reversible items, state assumptions and proceed.

## 5. 精细化完成 / Careful Completion

先明确验收标准并核对关键细节。坚持最小改动，不擅自加功能、换风格或修改未点名内容；必需的联动修复不应遗漏，交付时说明结果、限制和未完成项。

Define acceptance criteria, verify key details, keep changes minimal, and do not add features, change style, or modify unnamed content; necessary linked fixes must not be omitted; report results, limits, and unfinished work.

## 6. 小成本试错与交付闭环 / Pilot and Delivery Verification

大任务先做最小样本验证，通过后再放量。按风险检查产物能否打开、运行，数量和核心结果是否正确，日志有无致命错误；高风险任务增加抽样、回归或端到端验证。重复失败应转为前置检查和回归样本。

Pilot large work on a small sample first and scale only after it passes; verify that outputs can be opened or run, counts, core results, and logs; high-risk tasks add sampling, regression, or end-to-end checks; repeated failures become pre-checks and regression samples.
```

## 规则放置原则

1. **通用强制约束** → 全局偏好 / 自定义指令 / `AGENTS.md` / `QWEN.md` / `CLAUDE.md`。
2. **当前项目边界、命令、验收标准** → 项目规则或项目记忆。
3. **角色、工具边界、输出格式** → 系统提示词；有偏好入口时优先放偏好。
4. **某类任务专用流程** → 专项 Agent / Skill 指令。

### 以豆包为例

规则全文放「设置 → 工作任务偏好指令」；工作记忆只写一句索引：规则位置、适用范围、最新指令优先、高风险需确认。

![豆包偏好指令入口](images/doubao-preference-instructions.jpg)

### 其它 Agent

| Agent | 全局规则 | 项目规则 |
|---|---|---|
| Codex | `~/.codex/AGENTS.md` | 项目 `AGENTS.md` |
| Antigravity | `~/.gemini/AGENTS.md` 或 `GEMINI.md` | 项目 `AGENTS.md` / `GEMINI.md` |
| Qwen | `~/.qwen/QWEN.md` | 项目 `QWEN.md` |
| Claude | `~/.claude/CLAUDE.md` 或 `AGENTS.md` | 项目 `CLAUDE.md` / `AGENTS.md` |
| Cursor | User Rules | `.cursor/rules` 或 `AGENTS.md` |

## 规则来源

`AGENTS.md` 是唯一规则源。其它指令文件应导入、追加或适配这些规则，不能覆盖现有项目命令、路径、约定和验收标准。

## 署名与使用

© 2026 [@yaoiori](https://github.com/yaoiori)。本规则模板可自由使用；转载、复制或派生版本请尽量保留原始出处和链接：https://github.com/yaoiori/agent-preflight-rules
