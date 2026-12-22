---
name: optimize-for-opus-5-6
description: >
  Scans a prompt, skill directory or context file (CLAUDE.md, AGENTS.md) for the documented
  behaviour changes in Claude Opus 5.6 and proposes specific, cited edits. Separates stylistic
  rules (convert to judgment) from rules an API or validator enforces (keep literal). Use only
  when adapting, migrating or checking instructions for Opus 5.6, for example "optimize for
  opus 5.6", "migrate this prompt from Opus 5.5", "is this skill Opus 5.6 compatible". Do not use
  for general prompt or skill review (use context-and-skills-standards), for other models, or
  for skill-trigger tuning (use skill-creator).
---

# Optimize for Opus 5.6

Produce a report, not a rewrite. Every finding traces to one delta below and carries its source URL.

Prompts that work on Opus 5.5 carry over: "Keep the prompts you run on Claude Opus 5.5, and change
them only where you see a behavior that this guide describes." [P] So a line that matches no delta
is not a finding, and an **Add** delta needs evidence that the behaviour occurs (a transcript, an
issue, a complaint), not the mere absence of the line.

Sources:
- [P] https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
- [W] https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6
- [M] https://platform.claude.com/docs/en/models/opus-5-6/migration-guide
- [E] https://platform.claude.com/docs/en/build-with-claude/effort

## Workflow

1. Read the whole input. For a skill directory, read `SKILL.md` and every file it links to.
2. Decide the surface: a Claude Code file (skill, agent, CLAUDE.md) or an application that calls the
   API. The deltas marked **API** apply only to the second.
3. Scan against each delta. Report each instance separately, with its location and exact text.
4. Classify each matched rule:
   - **Stylistic**: a preference or habit. Propose a judgment-based rewrite.
   - **Enforced**: an API rejects it, a validator or CI check fails on it, or it guards security,
     safety or an irreversible action. Keep it literal. When you cannot tell which, say so and
     ask the user to confirm before they apply the change.
5. Flag a rule the input itself breaks; it cannot be followed literally.
6. Write the report. Fetch the source page before you quote or paste its sample text.

## Deltas: remove or rewrite

1. **Style rules that trade grammar for brevity** ("sacrifice grammar for concision", "drop
   articles"). The guide says to remove them. [P]
2. **Asks to write reasoning in the reply** ("show your reasoning", a `<thinking>` section). They can
   be refused. Keep reasoning in thinking blocks. [P] [M]
3. **Brevity lines and length targets** ("be concise"). Opus 5.6 already writes more concisely than
   Opus 5.5. Remove them where the work must be complete; elsewhere recommend a test without
   them. [P]
4. **Pushes to read more** ("read everything", "search exhaustively") on research work. It can already
   read more than the task needs. Keep the push where the task needs full coverage. [P] [W]

## Deltas: add, only where the behaviour is shown

5. **It starts tool calls before it states a plan.** Ask for a sentence or two on the plan first. [P]
6. **It stops or checks in more than needed**, for example over another agent's warning. Say that
   warnings and notes are things to check, not rules. Never remove an approval gate to fix this. [P]
7. **Strict word limits.** It can go over. Add the guide's text only when the limit is strict. [P]
8. **Number-only answers** can skip steps and miscalculate. Ask for the calculation in thinking or
   with a tool. [P]
9. **Estimates of people's work.** It assumes that it does the work itself. Say that people will. [P]
10. **Slow commands.** It can spend a long time on tests, builds and scripts. Ask for independent
    parts to run at the same time, without dropping any check. [P]

## Deltas: API

11. **Effort.** The default is `medium`, and a level does not give the same amount of thinking as on
    Opus 5.5. Set it explicitly, then test other levels on the user's own tasks. [P] [E]
12. **Thinking switched off.** `thinking: {"type": "disabled"}` returns a 400 at every effort level
    (enforced). [E]
13. **Edits to earlier turns, or to the system prompt mid-conversation.** They return a 400 by default
    (enforced). Keep the conversation append-only. [M] [P]
14. **Schemas.** Keywords outside JSON Schema, such as `nullable`, return a 400 (enforced). Handle the
    `schema_enforcement_failed` stop reason: discard the output and retry a limited number of
    times. [M] [W]
15. **Data retention.** The model requires 30-day retention unless the organization is eligible for
    zero data retention. Tell the user before they switch. [M]

## Coming from Opus 5 or earlier

The migration guide filters its sections by starting model, and more changes apply (forced tool use,
for example). Read [M] for that starting model instead of relying on this list.

## Report

```
## Opus 5.6 Optimization Report
N findings: X to remove or rewrite, Y enforced to keep, Z additions with evidence.

### 1. <delta name> (High | Medium | Low)
- Found in: <location>
- Original text: "<exact quote>"
- Classification: Stylistic | Enforced
- Change: <exact rewrite>  OR  Keep: <what enforces it>
- Source: <URL>

### Deltas checked, not found
### Effort recommendation   (API surfaces only)
### Apply in this order   (state where one fix resolves several findings)
```

High: deltas 2 and 12 to 15 (requests fail or get refused) and 1. Medium: 3, 4, 6 and 11. Low: the rest.
