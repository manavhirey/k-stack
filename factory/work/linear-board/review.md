# Review: Linear board for factory work

- **Brief:** `factory/work/linear-board/brief.md`
- **Reviewed:** branch `claude/project-thread-3s61vh` at `6c87a46`, range `380169c..HEAD` (12 files, +212/−3)
- **Reviewer:** reviewer agent, fresh context
- **Verdict:** accept with fixes

## Criteria check

| # | Criterion | Verified | Evidence |
|---|---|---|---|
| 1 | Installer ships the board skill | yes | `./tests/run.sh` printed `PASS: all install smoke tests` |
| 2 | No-Linear fallback | yes | 3 headless runs. The first asked about setup. After "No", `- Board: local` was written. The second `/brief` did not ask |
| 3 | Settings rules | no | Intentionally absent, pending the owner's decision |
| 4 | Only the lead uses Linear tools | partly | Holds with a server named `linear`. Fails in F1 and F2 |
| 5 | Live loop | could not | No Linear workspace |
| 6 | Done refused without a passing gate | yes (scripted dry run) | Fake server, verdict `reject`. The lead commented "Done gate failed" and made no `update_issue` call. ENG-2 stayed In Review |

## Findings

- **F1. DEMONSTRATED, medium.**
  - Finding: subagents hold the Linear tools when the server is named `linear-server`, which is Linear's documented name. `disallowedTools: mcp__linear` doesn't match it.
  - Fix: check the tool prefix at setup, and also disallow `mcp__linear-server`.
- **F2. DEMONSTRATED, medium.**
  - Finding: the built-in `general-purpose` subagent inherits the Linear tools, and `/brief`'s builder check dispatches one.
  - Fix: use a kit agent for the builder check, and document the limit.
- **F3. LIKELY, medium.**
  - Finding: `board/SKILL.md` tells the lead to move issues back to Ready (steps 2.3 and 4). That contradicts "Never move an issue to Ready."
  - Fix: size the task before claiming it. Leave Blocked issues for the user to move.
- **F4. LIKELY, low.**
  - Finding: the Done gate requires `/factory-verify` only on `accept with fixes`. The brief says verify must pass.
  - Fix: require it in every gated case, or change the brief.
- **F5. LIKELY, low.**
  - Finding: briefs left uncommitted aren't visible in a worktree subagent's checkout.
  - Fix: commit the brief before dispatch.
- **F6. SPECULATIVE, medium (for the settings decision).**
  - Finding: Linear's tool names are unconfirmed, because the docs list none.
  - Fix: before writing rules, confirm the names from `/mcp`. Consider the `/mcp/readonly` endpoint.
- **F7. SPECULATIVE, low.**
  - Finding: Linear's GitHub PR automations could move an issue to Done outside the gate.
  - Fix: have setup tell the user to check them.

## Not reviewed

- The live loop.
- `/board plan`, the Blocked path, and parallel dispatch: read only, not run.
- `disallowedTools` behaviour on CLI versions other than 2.1.330.
- The claude.ai connector's tool prefix.
