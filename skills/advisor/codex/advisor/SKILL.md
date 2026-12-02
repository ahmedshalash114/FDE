---
name: advisor
description: Token-saving model router for Codex. Use at the start of every coding task to decide whether it is routine (stay on the current, cheaper model) or genuinely complex (escalate only the hard thinking to GPT-6 Astra). Triggers on architecture decisions, bugs that keep failing, risky refactors/migrations, security-sensitive changes, and final reviews before shipping.
---

# advisor — use GPT-6 Astra only when the task really needs it

You run on a cheaper/faster model or a lower reasoning effort. GPT-6 Astra at high effort is expensive, so it is a consultant, not the worker.
Do the work yourself, and spend Astra tokens only where a better plan saves real time.

## 1. Classify the task first (one line, silently)

**ROUTINE → do it yourself, never escalate:**
- small edits, renames, formatting, comments, docs
- tests for existing code, CRUD endpoints, simple UI, config, dependency bumps
- explaining code, searching the repo, running commands
- a bug whose cause is visible in the stack trace

**COMPLEX → escalate the thinking (not the typing):**
- architecture / data-model decisions that are hard to undo
- a bug you have tried to fix twice and it still fails
- concurrency, caching, distributed systems, performance
- security, auth, payments, migrations on real data
- a large multi-file refactor, or the final review before "done"

If unsure, treat it as ROUTINE and escalate only if the first attempt fails.

## 2. How to escalate

Write a short brief to `.advisor/brief.md`:
- goal (2–3 lines)
- the relevant files/snippets only
- what you tried and what failed
- the exact question: "Give me the plan / root cause / risks in ≤ 15 bullet points"

Then ask Astra in a separate, read-only run and read its answer:

```bash
codex exec -m gpt-6-astra -c model_reasoning_effort="high" -s read-only \
  "$(cat .advisor/brief.md)" > .advisor/answer.md
```

Implement the answer yourself on the cheaper model. Astra plans; you build.

## 3. Token rules (always)

- One escalation per decision point; never ask Astra to write the whole change.
- Keep the brief under ~1,500 words; summarise logs, never paste full outputs.
- Never escalate ROUTINE work.
- After escalating, tell the user in one line: `advisor: consulted Astra for <reason>`.
- Add `.advisor/` to `.gitignore`.

## Setup (once)

Put this folder at `~/.codex/skills/advisor/SKILL.md` (or `.codex/skills/advisor/` inside a repo) and restart Codex.
Keep your everyday model on the cheaper option in `~/.codex/config.toml`, and let this skill call Astra only for COMPLEX steps.
Invoke it explicitly with `$advisor`, or let Codex pick it from the description.
