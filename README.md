# Agent Preflight Rules

Six preflight rules for reliable AI Agents: verify, preserve sources, align intent, finish carefully, and verify delivery.

## Rule Placement

1. **通用强制约束** → 全局偏好 / 自定义指令 / `AGENTS.md` / `QWEN.md` / `CLAUDE.md`。
2. **当前项目边界、命令、验收标准** → 项目规则或项目记忆。
3. **角色、工具边界、输出格式** → 系统提示词；有偏好入口时优先放偏好。
4. **某类任务专用流程** → 专项 Agent / Skill 指令。

### 豆包

规则全文放「设置 → 工作任务偏好指令」；工作记忆只写一句索引：规则位置、适用范围、最新指令优先、高风险需确认。

![Doubao preference instructions entry](images/doubao-preference-instructions.jpg)

### 其它 Agent

| Agent | 全局规则 | 项目规则 |
|---|---|---|
| Codex | `~/.codex/AGENTS.md` | 项目 `AGENTS.md` |
| Antigravity | `~/.gemini/AGENTS.md` 或 `GEMINI.md` | 项目 `AGENTS.md` / `GEMINI.md` |
| Qwen | `~/.qwen/QWEN.md` | 项目 `QWEN.md` |
| Claude | `~/.claude/CLAUDE.md` 或 `AGENTS.md` | 项目 `CLAUDE.md` / `AGENTS.md` |
| Cursor | User Rules | `.cursor/rules` 或 `AGENTS.md` |

## Rule Source

`AGENTS.md` is the single rule source. Other instruction files should import, append, or adapt these rules without overwriting existing project commands, paths, conventions, or acceptance criteria.

```text
agent-preflight-rules/
├── README.md
├── AGENTS.md
└── images/
    └── doubao-preference-instructions.jpg
```
