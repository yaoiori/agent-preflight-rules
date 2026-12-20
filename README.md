# AI Agent 前置规则

六条 Agent 前置规则：先验证、保护源文件、对齐意图、精细化完成，并完成交付闭环校验。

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

```text
agent-preflight-rules/
├── README.md
├── AGENTS.md
└── images/
    └── doubao-preference-instructions.jpg
```
