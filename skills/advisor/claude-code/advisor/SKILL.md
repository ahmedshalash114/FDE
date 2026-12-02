---
name: advisor
description: Token-saving model router. Use at the start of every coding task to decide whether it is routine (stay on the current, cheaper model) or genuinely complex (escalate only the hard thinking to Fable). Triggers on architecture decisions, tricky bugs that keep coming back, risky refactors/migrations, security-sensitive changes, and final reviews before shipping.
---

# advisor — use Fable only when the task really needs it

You run on a cheaper model (Sonnet, or Haiku for small edits). Fable is expensive, so it is a consultant, not the worker.
Your job: do the work yourself, and spend Fable tokens only at the moments where a better plan saves real time.

## 1. Classify the task first (silently, in one line)

**ROUTINE → do it yourself, never call Fable:**
- small edits, renames, formatting, comments, docs, README
- writing or fixing tests for code that already exists
- CRUD endpoints, simple UI changes, config, dependency bumps
- explaining code, searching the repo, running commands
- a bug whose cause you can see in the stack trace

**COMPLEX → escalate the thinking (not the typing):**
- architecture or data-model decisions that are hard to undo
- a bug you have tried to fix twice and it is still failing
- concurrency, caching, distributed systems, performance tuning
- security, auth, payments, data migrations on real data
- a large refactor touching many files
- the final review before declaring a big task done

If unsure, treat it as ROUTINE and escalate only if your first attempt fails.

## 2. How to escalate (pick the first that is available)

1. **Built-in advisor tool (preferred).** If the session shows the advisor is on (`/advisor fable`, or `"advisorModel": "fable"` in settings), consult it at the decision point: before committing to an approach, after a repeated failure, and before saying "done".
2. **Fable subagent.** Otherwise delegate only the reasoning step to a subagent with `model: fable`. Send it a tight brief:
   - the goal in 2–3 lines
   - only the relevant file paths / snippets (not the whole repo)
   - what you already tried and what failed
   - the exact question: "Give me the plan / root cause / risks in ≤ 15 bullet points"
3. Bring the answer back and **implement it yourself on the cheaper model**. Fable plans; you build.

## 3. Token rules (always)

- One escalation per decision point. Do not ask Fable to write the code or re-read files you already summarised.
- Keep the brief under ~1,500 words. Summarise logs; never paste full outputs.
- Never escalate for ROUTINE work, even if the user is in a hurry.
- After an escalation, tell the user in one line: `advisor: consulted Fable for <reason>`.
- If Fable is not available on the plan, use the strongest model that is (Opus) the same way.

## Setup (once)

```bash
# main model = the cheap worker
/model sonnet
# the advisor = Fable (needs Fable access on your plan)
/advisor fable
```
Or in `~/.claude/settings.json`:
```json
{ "model": "sonnet", "advisorModel": "fable" }
```
Put this folder at `~/.claude/skills/advisor/SKILL.md` (all projects) or `.claude/skills/advisor/SKILL.md` (one repo).
