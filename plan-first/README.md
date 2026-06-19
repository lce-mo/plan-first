# plan-first

`plan-first` is a lightweight planning-first skill for Codex, Claude Code, and other skill-capable agents.

`plan-first` 是一个“先判断是否需要澄清和规划，再决定规划到什么程度”的轻量 Skill。它的目标不是把每个任务都流程化，而是在需求模糊、任务复杂、容易跑偏时，让 AI 先刹车、先对齐，再执行。

## What It Is / 它是什么

`plan-first` helps an agent choose the lightest sufficient mode before acting:

- `Quick Clarify`: ask only a few high-impact questions.
- `Light Plan`: produce a short shared understanding before implementation.
- `Complex Task Mode`: break work down before execution, handoff, or parallelization.

中文理解可以更直接一些：

- 它不是固定模板生成器。
- 它不会默认创建一堆文档。
- 它强调“少问关键问题，低风险细节直接假设并推进”。
- 它的核心是避免 AI 对复杂任务直接开工后跑偏。

## Who It Is For / 适合谁

This repo is for:

- Codex users who want the agent to stop rushing into vague work.
- Claude Code or similar users who also rely on local skill folders.
- GitHub visitors who want a reusable planning-first workflow instead of a prompt fragment.
- Teams who need better handoff, staged execution, and lightweight acceptance checks.

适合的典型场景：

- “先帮我梳理需求，再做”
- “任务有点复杂，别急着开写”
- “这事要交给子 Agent / 新窗口 / 其他 AI 分工”
- “先做个 brief 或拆任务，不要直接跑偏”

## When to Use / 什么时候用

Use `plan-first` when:

- the request is vague or underspecified
- there are multiple plausible interpretations
- missing information could cause rework
- the task is multi-step, multi-file, multi-tool, or multi-stage
- success criteria are unclear
- the work may require handoff, coordination, or parallel execution

中文总结：

- 需求不清
- 风险不低
- 任务不小
- 验收不明确
- 直接执行容易返工

## When Not to Use / 不该什么时候用

Do not use `plan-first` for:

- simple factual questions
- tiny, explicit edits
- low-risk formatting changes
- casual chat
- tasks where the user already gave enough detail to execute safely

一句话：简单任务不要过度流程化。

## How It Works / 它怎么工作

`plan-first` follows a small set of rules:

1. Do not rush into ambiguous or complex work.
2. Ask only questions that materially affect direction, scope, cost, risk, quality, or acceptance.
3. Ask at most 1-3 questions per round.
4. Prefer option-based, non-expert-friendly questions.
5. Make low-risk assumptions instead of over-questioning.
6. For medium or complex tasks, show the brief or task plan before implementation unless the user explicitly wants direct execution or the next step is low-risk.
7. Create documents only when they are useful.

常见输出形态：

- 一段简短 brief
- 一个轻量任务拆解
- 一个 handoff prompt
- 一个阶段性执行与验收框架

## Explicit Triggers / 显式触发语

Examples:

- `use plan-first`
- `先规划`
- `先别执行`
- `先帮我梳理需求`
- `进入规划模式`
- `进入需求模式`
- `开 planning`
- `先把任务拆清楚`

Important:

Explicit trigger means “enter plan-first judgment mode”, not “force documentation or ceremony”.

重点在这里：

- 显式触发 ≠ 强制建文档
- 显式触发 ≠ 强制拆任务
- 仍然要选择最轻量、最充分的模式

## Planning Docs / 规划文档策略

When documents are needed, `plan-first` uses lightweight, disposable planning files.

Suggested workspace layout:

```text
planning/
planning/001-short-topic/
planning/002-short-topic/
planning/003-short-topic/
```

Possible files:

- `brief.md`
- `tasks.md`
- `handoff.md`
- `log.md`
- `review.md`

But these are optional. The skill creates them only when they help.

## Compatibility / 兼容性

This skill is content-portable across agents, but discovery depends on the host:

- **Codex**: place the `plan-first` folder in the Codex skill directory, commonly `~/.codex/skills/`.
- **Claude Code**: copy the same folder into the local skill directory used by your Claude Code setup.
- **Other skill-based agents**: reuse the same `SKILL.md`, but adapt the install path to the host loader.

通俗说：

- 内容本身是通用的
- 自动发现路径不是通用的
- 能不能“直接被调用”，取决于你的宿主工具怎么加载 Skill

## Install / 安装方式

If you want to use this repository directly:

1. Copy the `plan-first/` folder.
2. Put it into your agent's skill directory.
3. Make sure the host can discover `SKILL.md`.

For Codex, the practical shape is usually:

```text
~/.codex/skills/plan-first/
  SKILL.md
```

If you also want this README nearby, keep:

```text
~/.codex/skills/plan-first/
  README.md
  SKILL.md
```

## Example Use / 最小示例

User:

```text
先别执行。帮我先把这个需求拆清楚，再决定怎么做。
```

Agent with `plan-first`:

- asks 1-3 critical questions
- states low-risk assumptions
- chooses `Light Plan` or `Complex Task Mode`
- presents a brief or task plan
- waits for confirmation if the task is medium or complex

## Repo Layout / 仓库结构

```text
plan-first/
  README.md
  SKILL.md
```

This repo intentionally stays small. The goal is to ship one reusable skill cleanly, not to turn it into a large framework.
