# Report: Linear board for factory work

- **Brief:** `factory/work/linear-board/brief.md`
- **Status:** done with limitations. Two things are pending:
  - the settings rules (criterion 3), which wait on Max's policy decision
  - the live Linear checks (criterion 5), which need a workspace
- **Author:** Claude Code session (lead)   **Date:** 2026-11-23

## What changed

In a repo with `Board: linear <TEAM> / <Project>` in CLAUDE.md, Linear is the factory's board:

- A feature is a parent issue, a task is a sub-issue, and the issue ID is the slug.
- `/board` shows the board. `/board plan <FEATURE>` creates sub-issues in Todo. `/board run` claims Ready issues, builds each one in a worktree, posts the report, and moves the issue to In Review.
- An issue reaches Done only through the review and verify gate.
- Only the user moves issues to Ready.
- Without a `Board:` line, `/brief` and `/board` offer Linear setup once. If the user declines, they write `Board: local` and use local brief folders.

Files:
- **New:** `.claude/skills/board/SKILL.md`
- **Edited:**
  - `brief` and `build` skills, `lead.md`
  - `disallowedTools` on `worker`, `implementer` and `reviewer`
  - `FACTORY.md`, the CLAUDE.md template, the README, `tests/run.sh`

## Why

Max wanted a Jira-like board that subagents pull from. It was designed first as a file board, then built on Jira, then switched to Linear at Max's request.

Linear access is limited to the main session for two reasons:
- The gate stays in one place.
- Subagents can't start subagents, so the dispatcher must be the main session anyway.

## Evidence

| # | Criterion | Result | Evidence |
|---|---|---|---|
| 1 | Installer ships the board skill and the guidance | pass | `./tests/run.sh` printed `PASS: all install smoke tests`, with new checks for the board skill, the `Board:` placeholder, the `disallowedTools` lines and the lead's Ready rule |
| 2 | Offer once, then fall back to local | pass | Headless run in a temp install. `/brief` asked "Do you want me to set up Linear for it?" After "No Linear, use local", CLAUDE.md had `- Board: local`. The next `/brief` said "The repo's board is local (`Board: local`) … didn't create a Linear issue." The reviewer reproduced this |
| 3 | Settings for reads, writes and destructive tools | not checked | Waiting on Max's decision. Tool names to be confirmed from `/mcp` |
| 4 | Only the lead uses Linear tools | pass, for the kit's agents | Fake MCP server named `linear`: the main session reported "YES", and the worker, implementer and reviewer reported "NO". Control: with the line removed, the worker reported "YES". With the server named `linear-server` (after the F1 fix), the worker and implementer had no Linear tools. Built-in agents inherit MCP tools, so the kit doesn't dispatch them (F2) |
| 5 | Live loop | not checked | No Linear workspace |
| 6 | Done refused without a passing gate | pass (scripted) | Reviewer's dry run with a fake stateful server: verdict `reject`, so the lead commented "Done gate failed" and made no `update_issue` call |

## Review findings

- **F1: resolved.**
  - `disallowedTools` now also lists `mcp__linear-server`, and the test checks for it.
  - Setup checks that the tools appear as `mcp__linear__*` and stops otherwise.
  - Re-run with `linear-server`: the worker and implementer had no Linear tools.
- **F2: resolved.**
  - The builder check now uses `scout` (with `model: sonnet`) instead of a built-in agent.
  - The board skill and README say never to dispatch built-in agents on a Linear board.
- **F3: resolved.** The task is sized before it is claimed, so it never leaves Ready. Blocked issues stay Blocked until the user moves them.
- **F4: resolved.** The gate now requires `/factory-verify` in every gated case, matching the brief.
- **F5: resolved.** The brief is committed before dispatch.
- **F6: open.** Tool names must be confirmed before the settings rules are written.
- **F7: resolved.** Setup now tells the user to check that no PR automation moves issues to Done.

## Remaining uncertainty

- Linear's real tool names and schemas: no docs list exists, and the checks used a fake server.
- Whether `update_issue` followed by `get_issue` is a reliable enough claim.
- `disallowedTools` server matching was tested only on CLI 2.1.330.
- The claude.ai Linear connector's tool prefix, since setup stops unless the tools appear as `mcp__linear__*`.
- The vendored `builder-check-prompt.md` still says "general-purpose". The `brief` skill overrides it rather than editing the vendored file.

## Brief gaps

- The brief was written for Jira and edited to Linear mid-build. The phrase "deny destructive operations" assumed delete tools that Linear's MCP may not expose.

## Needed from you

- The decision on the card: whether the lead may update issues and comment without asking.
- Optionally, a sandbox Linear workspace for criterion 5.
