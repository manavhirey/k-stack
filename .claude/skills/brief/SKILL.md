---
name: brief
description: Draft a five-question task brief (outcome, scope, success evidence, autonomy, stop/ask) for a substantial assignment, asking the user only for what is missing.
argument-hint: <what you want done>
---

Turn the user's request into a brief at `factory/work/<slug>/brief.md`, using `factory/templates/brief.md`.

Request: $ARGUMENTS

1. Check the board (section 0 of `.claude/skills/board/SKILL.md`), offering Linear setup if `Board:` is unset. On a Linear board, the slug is the issue ID: use it if the request names one; otherwise draft under a kebab-case slug and, once the brief is ready, `create_issue` in the board's project (in Todo; a sub-issue if it belongs to a feature) with the outcome and criteria in its description, and rename the folder to the ID. On a local board, pick a short kebab-case slug. Create `factory/work/<slug>/`.
2. Investigate before asking: read `factory/lessons.md` if it exists (gaps past briefs left open), the relevant code, existing tests, CI config and docs so you can propose concrete scope and checkable criteria yourself. Use the `scout` agent for broad lookups.
3. If the request leaves *what* is wanted, or *why*, unclear, run the conversation with the `brainstorming` skill first (one question at a time, approaches laid out, your calls stated). Its written design is this brief. If everything that matters is already in the request, skip it.
4. For a large task that adds or reshapes structure (new modules, class hierarchies, extension points), read `.claude/skills/py-code-review/references/design-patterns.md` and `.claude/skills/py-code-review/examples/solid-principles.md` and record any pattern you choose, and why, under "Approaches considered". Most briefs need none; never add a pattern the task doesn't call for.
5. Draft all five sections. For **success evidence**, write criteria a machine or a person can check, each with the exact command or observation that proves it. Prefer 3–7 criteria. Add a "Not required" line so there is a clear stopping point. For subjective work, ask for or point to a reference example or rubric.
6. Set **consequence**. Mark it high if the change touches shared systems, CI/CD used by others, data, production, security, or anything hard to undo. High consequence means review is required.
7. Check autonomy against `.claude/settings.json`. If the brief wants something denied that settings allow (or the reverse), point it out.
8. Builder check (for anything beyond a small change): dispatch the `scout` agent with `model: sonnet` (not a built-in agent, which would inherit MCP tools such as Linear) with `.claude/skills/brainstorming/builder-check-prompt.md`, the builder being the `lead`. Settle what it raises that you can; carry the rest to step 9.
9. Show the user the draft and ask only about what you could not determine or what is genuinely their call: usually the outcome's intent, autonomy limits, and stop rules. Batch the questions into one message.
10. Update the brief with their answers. The brief is ready when no section is blank. Then suggest: `claude --agent lead "Execute factory/work/<slug>/brief.md"` or `/build <slug>`.
