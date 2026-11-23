---
name: board
description: The factory's task board. With no argument, show it; `run` claims Ready tasks and builds them; `plan <ISSUE>` splits a feature into tasks. Uses Linear through the Linear MCP when CLAUDE.md names a Linear project, otherwise local brief folders.
argument-hint: "[run | plan <FEATURE-ID>]"
---

Arguments: $ARGUMENTS

Only the main session uses Linear. Dispatch only the kit's own agents. `worker`, `implementer` and `reviewer` disallow the Linear tools, and the others have tool allowlists without them. Built-in agents such as `general-purpose`, `Plan` and `Explore` inherit every MCP tool, so on a Linear board never dispatch them. Give agents the brief, not issue IDs to look up.

## 0. Which board

Read the `Board:` line in CLAUDE.md.

- **`Board: linear <TEAM> / <Project>`**: use that Linear team and project (sections 1–3).
- **`Board: local`**: there's no Linear. Show `factory/work/*/` grouped by state:
  - *draft*: the brief has blank sections.
  - *ready*: the brief is complete.
  - *in progress*: `handoff.md` has a plan.
  - *blocked*: the report says `Status: blocked`.
  - *in review*: a report exists.
  - *done*: passed the gate in section 3.

  `run` and `plan` aren't available here. Use `/build <slug>`.
- **No `Board:` line, or it is still the template placeholder**: ask once, "This repo has no Linear board. Set one up?"
  - **Yes:**
    1. Run `claude mcp add --transport http linear https://mcp.linear.app/mcp`, then sign in with `/mcp`. Name the server `linear`. Then check that its tools appear as `mcp__linear__*`. If Linear was added under another name, such as Linear's own `linear-server` or the claude.ai connector, stop and have the user re-add it as `linear`. The subagent blocks and permission rules match only that name.
    2. Pick the team, then pick or create the project for this repo (`list_teams`, `list_projects`).
    3. The team's workflow needs these statuses: **Todo, Ready, In Progress, Blocked, In Review, Done**. Check them with `list_issue_statuses`. If any are missing, have the user add them in Linear under Settings → Teams → Workflow. The MCP can't add them.
    4. In the team's GitHub integration settings, check that no PR automation moves issues to Done. Opening or merging a PR may move an issue to In Progress or In Review, but Done goes through the gate in section 3.
   5. Write `Board: linear <TEAM> / <Project>` under "Project conventions" in CLAUDE.md.
  - **No:** write `Board: local` there, and don't ask again.

## 1. Mapping (Linear)

- **Repo = Linear project**, in one team.
- **Feature = parent issue** in that project. Its description holds the feature's outcome and done-criteria.
- **Task = sub-issue** of the feature, sized for one `worker` or `implementer`.
- **The issue ID is the slug** (for example `ENG-42`).
  - The brief, report and review live in `factory/work/ENG-42/`.
  - The issue description holds the brief's outcome and criteria, and the brief's path.
  - The branch uses Linear's branch name for the issue (it contains `eng-42`), so Linear links commits and PRs to it.

| Status | Meaning | Who moves it there |
|---|---|---|
| Todo | Created. The brief may be incomplete | lead or user |
| Ready | Approved to run | **the user only. Never move an issue to Ready.** |
| In Progress | Claimed | lead, in `run` |
| Blocked | Waiting on an answer, posted as a comment | lead |
| In Review | Report written | lead |
| Done | Passed the gate in section 3 | lead, only after the check |

## 2. Commands (Linear)

**`/board`**: run `list_issues` for the project, excluding Done and Canceled. Show the columns, with each feature's tasks under it.

**`/board plan <FEATURE>`**:
1. Read the feature and the code, then split the feature into tasks. Each task gets an outcome, a scope, and 2–5 checkable criteria.
2. For each task, write its brief with `/brief`, then `create_issue` it as a sub-issue of `<FEATURE>`, in Todo, in the same project.
3. Rename each brief folder to the new issue ID, and put the brief's outcome and criteria in the issue description.
4. Tell the user which tasks to review and move to Ready.

**`/board run`**: you are the dispatcher, acting as the lead in `.claude/agents/lead.md`. Run only one dispatcher at a time: Linear has no atomic claim.

1. List the project's issues in Ready that are sub-issues, highest priority first.
2. For each one:
   1. **Size it, before claiming.** If the task is too big for one subagent, leave it in Ready. Tell the user to run `claude --agent lead "Execute factory/work/<ID>/brief.md"`, because subagents can't start subagents.
   2. **Claim it.** `update_issue` its status to In Progress, then `get_issue` to confirm it took. If it didn't, skip it. Add a comment (`create_comment`) with the branch name and the start time.
   3. **Brief.** If `factory/work/<ID>/brief.md` is missing, write it from the issue. If a section can't be filled from the issue, move the issue to Blocked with a comment asking for what's missing. Commit the brief before dispatching: a worktree only sees committed files.
   4. **Dispatch** it to a `worker` or `implementer` with `isolation: worktree`, on the issue's branch. Give it the brief path, the files it owns and the verify command. Run independent tasks in parallel.
   5. **Result.**
      - `Status: blocked`: post the worker's question as a comment and move the issue to Blocked.
      - Otherwise: run the brief's checks yourself on the branch, write `report.md`, post its summary as a comment, and move the issue to In Review.
3. **In Review issues.** Run `/factory-review <ID>` when review is required. If there are fixes, have them made, then run `/factory-verify <ID>`. Move the issue to Done only through the gate below.
4. **Blocked issues.** If a comment now answers the question, update the brief and say so in a comment. Leave the issue in Blocked; the user moves it to Ready.
5. End with the board and a list of what needs the user.

## 3. Done gate

Move an issue to Done only when all of the following hold. Otherwise leave it in In Review and say which check failed.

- `factory/work/<ID>/report.md` says `Status: done` or `done with limitations`.
- If the brief marks review as required, or its consequence as high:
  - `review.md` exists, and its verdict is not `reject`.
  - `/factory-verify` has run: the report has a "Review findings" section, and no finding in it is `not resolved`.
