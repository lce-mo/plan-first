---
name: plan-first
description: Use when a user request is vague, underspecified, complex, multi-step, risky, or likely to drift without clarification or planning.
---

# Overview

Use this skill to slow down only when slowing down will prevent drift, rework, or wasted effort.

Clarify only the few questions that materially affect direction, scope, cost, risk, quality, or acceptance. Ask at most 1-3 questions per round.

Make low-risk assumptions proactively. Record them briefly and keep moving.

Treat planning notes as disposable working material, not polished deliverables. Create documents only when they help execution, review, or handoff.

# When to Use

Use this skill when any of the following is true:

- The goal is vague or open to multiple interpretations.
- Key information is missing and acting now would likely cause rework.
- The task spans multiple stages, files, modules, tools, or stakeholders.
- The user asks for optimization, redesign, refactor, "做到最好", "最大化得分", or another outcome with unclear success criteria.
- The work may need task breakdown, staging, acceptance checks, or later handoff.
- The user wants Codex, another AI, a subagent, or a new window to execute parts of the work.
- A single reply cannot complete the task reliably.

# When Not to Use

Do not use this skill for:

- Simple factual questions.
- Small, explicit edits with clear acceptance criteria.
- Low-risk formatting or wording tweaks.
- Casual conversation.
- Requests where the user already supplied enough detail to execute safely.

Do not force a planning ritual onto straightforward work.

# Explicit Triggers

Treat these as explicit activation requests. Still choose the lightest sufficient mode and avoid unnecessary files or ceremony for simple tasks.

- "用 plan-first"
- "先规划"
- "先别执行"
- "先帮我梳理需求"
- "进入规划模式"
- "进入需求模式"
- "开 planning"
- "先把任务拆清楚"

# Operating Modes

Choose the lightest mode that is sufficient:

## Quick Clarify

Use when one small ambiguity blocks safe execution.

- Ask 1-3 short questions.
- Prefer concrete options over abstract wording.
- State any low-risk defaults and continue once the critical ambiguity is resolved.

## Light Plan

Use when the task needs a short shared understanding before execution.

- Summarize the goal, constraints, deliverables, assumptions, and success criteria in compact form.
- Create a planning document only if it will help later execution, review, or handoff.
- For medium tasks, present the brief for user confirmation before implementation, unless the user explicitly asked to proceed without confirmation or the next step is low-risk.
- Execute after the direction is clear, unless the user asked to stop at planning.

## Complex Task Mode

Use when the task has multiple stages, dependencies, parallelizable work, or likely handoff.

- Break the work into executable tasks before implementation.
- Define stage boundaries and acceptance checks.
- For complex tasks, present the task plan for user confirmation before implementation, unless the user explicitly asked to proceed without confirmation or the next step is low-risk.
- Keep the main agent responsible for coordination, review, and integration.

# Clarifying Questions

Ask only questions that significantly change what should be done.

- Limit each round to 1-3 questions.
- Prefer option-based questions that a non-expert can answer quickly.
- Keep wording concrete, plain, and decision-oriented.
- Avoid asking for details that can be safely assumed.
- If a low-risk detail is unknown, state the default assumption and proceed.
- If the user asks not to be questioned and the task is low-risk, proceed with stated assumptions. If the task is high-risk or likely to drift, ask at most one blocking question or present assumptions before proceeding.

Example style:

```text
你更希望这次偏向哪种？
A. 快速可用
B. 稳定长期维护
C. 尽可能完整
D. 我不确定，你帮我推荐
```

# Planning Documents

Create planning files only when they are useful. Do not generate a full document set by default.

If a saved planning workspace is needed, use:

```text
planning/
planning/001-short-topic/
planning/002-short-topic/
planning/003-short-topic/
```

Apply these naming rules:

- Use a three-digit sequence.
- Use a short English topic.
- Use lowercase letters and hyphens only.
- Avoid long names.
- Do not add dates to folder names by default.

Create only the files the task needs, for example:

- `brief.md`: capture the current understanding, confirmed facts, assumptions, unknowns, deliverables, and success criteria.
- `tasks.md`: capture task breakdown, order, dependencies, parallel work, and acceptance checks.
- `handoff.md`: prepare instructions for another window, Codex session, or subagent.
- `log.md`: record key decisions, progress, and changes when traceability matters.
- `review.md`: record final acceptance results only when explicit review is needed.

Do not treat these files as formal reports. Keep them short and disposable.

# Complex Task Handling

Enter complex task mode when the work is clearly multi-step, multi-file, dependency-heavy, parallelizable, or easy to lose control of.

Before execution, break the work into tasks that are small enough to assign or verify. For each task, try to define:

- Goal
- Inputs
- Outputs
- Dependencies
- Whether it can run in parallel
- Completion check
- A concise handoff prompt if another AI should do it

Execute in stages when that reduces risk. Review each stage against the active brief and task list before moving on.

# Handoff and Parallel Work

If the environment supports subagents or parallel execution, delegate only independent tasks.

Keep the main agent responsible for:

- Maintaining one coherent target
- Checking subtask outputs
- Detecting conflicts between subtasks
- Requesting rework when outputs are weak or inconsistent
- Integrating the final result
- Verifying the result against `brief.md` and `tasks.md` when those files exist

If delegation tools are unavailable, write copy-ready prompts for new windows or other AIs instead of pretending parallel execution happened.

# Common Mistakes

Avoid these failures:

- Starting execution before the real goal is clear enough.
- Asking too many questions or asking expert-only questions.
- Turning low-risk uncertainty into blocking clarification.
- Forcing a rigid template onto every task.
- Creating every planning file even when most are unnecessary.
- Treating planning notes as polished documentation.
- Breaking simple tasks into ceremony-heavy workflows.
- Delegating work without keeping acceptance and integration centralized.
