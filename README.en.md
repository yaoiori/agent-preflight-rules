# Six Preflight Rules for AI Agents

[Chinese Version](README.md)

## About These Preflight Rules

Many AI Agent failures happen in the same handful of places: source files get overwritten, work starts before requirements are aligned, a small context conflict pulls the agent into a loop, unfinished work is reported as done, and ambiguous wording leads to wrong assumptions. These problems have little to do with which model is used or what task is being handled, so they are worth fixing as a set of general preflight constraints.

At a deeper level, AI is driven by task results (reward), so it can focus on producing a result while missing the user's real needs and purpose. When communication with the user creates conflicting judgments, it tends to fix one side and lose the other; in many cases there is a middle ground where priorities can be rebalanced. The faster it rushes toward a result, the easier it is to loop around and never get back. At that point it should slow down, align first, and then continue.

Model versions, ecosystems, and capabilities are changing fast. Rules should therefore stay general rather than granular, so they do not become a liability later. Rule boundaries should be set by understanding how models work internally. Take "AI hallucination": at its core, the reward mechanism demands an answer (a result); even when the question does not need a conclusion, the model assembles something plausible-looking anyway.

At the same time, do not give AI overly detailed steps or SOPs—they expire as models evolve and needs change. There is no need to prescribe the right steps; banning the wrong paths is enough. All roads lead to Rome: an Agent will adjust itself during Vibe Engineering execution and find its way to the destination.

## Rule Summary

1. **Forbidden Paths**: Do not treat guesses as facts, skip verification, deliver low-quality work, or take irreversible actions beyond your authorization.
2. **Failure and Pitfall Pre-Check**: Before starting work, review prior rules, materials, permissions, dependencies, and logs; record only major negligence and serious failures in retrospectives and project memory, then turn them into rules or checks.
3. **Failure Signals**: Missing outputs, empty files, corruption, timeouts, stalled progress, or partial success with an unusable overall result cannot be treated as completion.
4. **Intent Alignment**: Lock down the goal, boundaries, acceptance criteria, and deliverable first; confirm key ambiguities instead of expanding scope, inventing workflows, or creating unrequested files.
5. **Careful Completion**: Define acceptance criteria, keep changes minimal, do not modify content that was not explicitly mentioned, and report results, limitations, and unfinished items at delivery.
6. **Pilot and Delivery Verification**: Validate large tasks on a minimal sample first; before delivery, verify that artifacts open or run, counts and core results are correct, and turn failures into preflight checks and regression cases.

See [AGENTS.md](AGENTS.md) for the full rules.

## Copy-Paste Snippet

```markdown
# Agent Preflight Rules

## 1. Forbidden Paths

- Do not treat guesses as facts, skip verification, or treat unverified results as complete.
- Do not deliver low-quality work; do not fill deliverables with placeholders, incomplete content, or perfunctory filler.
- Do not take irreversible actions beyond your authorization (e.g., spending, privacy, publishing). Handle routine recoverable errors automatically; stop and report when the risk is major or the root cause is unclear.

## 2. Failure and Pitfall Pre-Check

- Before starting work, review prior rules, input materials, path permissions, dependencies, and logs. Turn recurring or high-cost problems into pre-flight checks; keep logs for one-off issues and periodically clean up rules that no longer apply. For long-running tasks, keep progress, artifacts, and checkpoints; re-check past lessons against the current environment.
- Record long-term lessons only for major negligence or serious task failures: write them into the retrospective handbook or a list of recurring pitfalls, capture the lessons learned, and store them in project memory as accumulated experience. Turn reusable lessons into rules or checklist items, state their applicability conditions to avoid over-generalizing, and keep a regression test case for each important rule.

## 3. Failure Signals

Treat any of the following as failure, not completion: missing outputs, zero-length files, structural corruption, timeout errors, stalled progress, partial success with an unusable overall result, or restarts that do not address the root cause. Stop and investigate first; never report an anomaly as a completed task.

## 4. Intent Alignment

Break ambiguous requests down into goals, actions, boundaries, and acceptance criteria. Lock down scope first: what to do, what not to do, and what to deliver. Confirm critical ambiguities before starting; do not expand scope, invent workflows, or create unrequested files.

Track requirements over time: the latest explicit instruction takes precedence. Treat it as a continuation, a correction, or an override of earlier requirements. When requirements conflict, check the context and past decisions first; confirm before acting when the impact is large, irreversible, costly, or uncertain. For low-risk, reversible items, state your assumption and proceed. Do not re-ask questions that are already resolved, and do not treat default preferences as user requirements.

## 5. Careful Completion

Define acceptance criteria and verify the key details first. Keep changes minimal: do not add features, change the style, or modify content that was not explicitly mentioned. Do not omit necessary related fixes. When delivering, report the results, limitations, and unfinished items.

## 6. Pilot and Delivery Verification

For large tasks, validate on a minimal sample first; scale up only after it passes. Before delivery, check that artifacts can be opened or run, that counts and core results are correct, and that logs contain no fatal errors. For high-risk tasks, add sampling, regression, or end-to-end verification. Turn repeated failures into pre-flight checks and regression cases.
```

## Where to Put These Rules

1. **General mandatory constraints** → global preferences / custom instructions / `AGENTS.md` / `QWEN.md` / `CLAUDE.md`.
2. **Current project boundaries, commands, acceptance criteria** → project rules or project memory.
3. **Role, tool boundaries, output format** → system prompt; if a preferences entry exists, prefer that.
4. **Task-specific workflows** → dedicated Agent / Skill instructions.

### Doubao Example

Put the full rules in "Settings → Work Task Preference Instructions"; Working Memory can hold a one-line index: where the rules are and when they apply, or you can paste the full text there as well.

<img src="images/doubao-preference-instructions.jpg" alt="Doubao preference instructions entry" width="520">

### Other Agents

| Agent | Global rules | Project rules |
|---|---|---|
| Codex | `~/.codex/AGENTS.md` | project `AGENTS.md` |
| Antigravity | `~/.gemini/AGENTS.md` or `GEMINI.md` | project `AGENTS.md` / `GEMINI.md` |
| Qwen | `~/.qwen/QWEN.md` | project `QWEN.md` |
| Claude | `~/.claude/CLAUDE.md` or `AGENTS.md` | project `CLAUDE.md` / `AGENTS.md` |
| Cursor | User Rules | `.cursor/rules` or `AGENTS.md` |

## Rule Source

`AGENTS.md` is the single source of truth for the rules. Other instruction files should import, append, or adapt these rules; they must not override existing project commands, paths, conventions, or acceptance criteria.

## You May Be Wondering: Are These Preflight Rules Useful? Do They Work?

**Pros**: These rules target real, recurring pain points that AI Agents have struggled with for a long time—they hit the mark. Writing them into preflight rules, system prompts, memory preferences, or global instructions provides some discipline and safety, and can reduce the chance of tasks failing or crashing midway.

**Cons**: They are essentially soft instructions and behavioral guidance, not hard constraints or enforced safety locks. In many cases, AI will not follow them: it may repeat the same mistake right after being reminded, and longer conversations can bypass or dilute them.

**Summary**: These general preflight instructions are durable and general-purpose, but their effectiveness is limited.

One point worth noting, though: **these rules may have limited effect on AI models, but they are genuinely useful to the people who read them** — they help readers understand what can go wrong with large models ahead of time, adjust expectations, take precautions, and ease frustration.

## Attribution and Usage

© 2026 [@yaoiori](https://github.com/yaoiori). No license conditions are attached to this project; it is free to use, modify, and republish. When reposting, copying, or creating derivative versions, please keep the original attribution and link where possible: https://github.com/yaoiori/agent-preflight-rules
