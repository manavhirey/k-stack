---
name: board
description: The factory's task board. With no argument, show it; `run` claims Ready tasks and builds them; `plan <epic>` splits a feature epic into tasks. Uses Jira through the Atlassian MCP when CLAUDE.md names a Jira project, otherwise local brief folders.
argument-hint: "[run | plan <EPIC-KEY>]"
---

Arguments: $ARGUMENTS

Only the main session uses Jira. Subagents have the Atlassian tools disallowed, so pass them the brief, not issue keys to look up.

## 0. Which board

Read the `Board:` line in CLAUDE.md.

- **`Board: jira <KEY>`**: use Jira project `<KEY>` (sections 1–3).
- **`Board: local`**: there's no Jira. Show `factory/work/*/` grouped by state:
  - *draft*: the brief has blank sections
  - *ready*: the brief is complete
  - *in progress*: `handoff.md` has a plan
  - *blocked*: the report says `Status: blocked`
  - *in review*: a report exists
  - *done*: passed the gate in section 3

  `run` and `plan` aren't available here. Use `/build <slug>`.
- **No `Board:` line, or it is still the template placeholder**: ask once, "This repo has no Jira board. Set one up?"
  - **Yes:** walk the user through setup.
    1. `claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp`, then `/mcp` to sign in.
    2. Pick or create a Jira project (`listJiraProjects`).
    3. The project's workflow needs the statuses **To Do, Ready, In Progress, Blocked, In Review, Done**. Check them with `listJiraStatuses`. If any are missing, give the user the link from `getJiraWorkflowEditorLink`; the MCP can't change workflows itself.
    4. Write `Board: jira <KEY>` under "Project conventions" in CLAUDE.md.
  - **No:** write `Board: local` there, and don't ask again.

## 1. Mapping (Jira)

- **Feature = Epic.** Its description holds the feature's outcome and done-criteria.
- **Task = Task** under the epic, sized for one `worker` or `implementer`.
- **The issue key is the slug.** The brief, report and review live in `factory/work/<KEY-N>/`. The issue description holds the brief's outcome and criteria, plus the path to the brief. Branch: `<KEY-N>-<short-words>`.

| Status | Meaning | Who moves it there |
|---|---|---|
| To Do | Created; the brief may be incomplete | lead or user |
| Ready | Approved to run | **the user only. Never move an issue to Ready.** |
| In Progress | Claimed | lead, in `run` |
| Blocked | Waiting on an answer, posted as a comment | lead |
| In Review | Report written | lead |
| Done | Passed the gate in section 3 | lead, only after the check |

## 2. Commands (Jira)

**`/board`**: `searchJiraIssuesUsingJql` with `project = <KEY> AND statusCategory != Done ORDER BY status, rank`. Show the columns, with each epic's tasks under it.

**`/board plan <EPIC>`**: read the epic and the code, then split the epic into tasks. Each task gets an outcome, a scope, and 2–5 checkable criteria. Write each one's brief with `/brief`, then `createJiraIssue` it (type Task, parent `<EPIC>`, status To Do). Rename the brief folder to the new key, and put the brief's outcome and criteria in the issue description. Then tell the user which tasks to review and move to Ready.

**`/board run`**: you are the dispatcher, acting as the lead in `.claude/agents/lead.md`. Run only one dispatcher at a time.

1. Find the tasks to run: `project = <KEY> AND status = Ready AND issuetype = Task ORDER BY rank`.
2. For each task:
   1. **Claim it.** `transitionJiraIssue` to In Progress, then `getJiraIssue` to confirm the move took. If it didn't, skip the task. Add a comment with the branch and the start time.
   2. **Make sure the brief is complete.** If `factory/work/<KEY-N>/brief.md` is missing, write it from the issue. If a section can't be filled from the issue, move the task to Blocked with a comment asking for it.
   3. **Size it.** Too big for one subagent (it needs its own workers)? Move it back to Ready and tell the user to run `claude --agent lead "Execute factory/work/<KEY-N>/brief.md"`. Subagents can't start subagents.
   4. **Dispatch it** to a `worker` or `implementer` with `isolation: worktree`, on the task's branch. Give it the brief path, the files it owns and the verify command. Start independent tasks in parallel.
   5. **Handle the result.**
      - `Status: blocked`: post its question as a comment and move the task to Blocked.
      - Otherwise: run the brief's checks yourself on the branch, write `report.md`, post its summary as a comment, and move the task to In Review.
3. For each In Review task: run `/factory-review <KEY-N>` when review is required. When fixes are needed, have them made, then run `/factory-verify <KEY-N>`. Move the task to Done only through the gate below.
4. For each Blocked task whose question now has an answer in the comments: update the brief, then move the task back to Ready only if the user said so in that comment. Otherwise leave it blocked.
5. End with the board and the list of what needs the user.

## 3. Done gate

Move a task to Done only when all of these hold. Otherwise leave it In Review and say which condition failed.

- `factory/work/<KEY-N>/report.md` says `Status: done` or `done with limitations`.
- If the brief says review is required, or consequence is high:
  - `review.md` exists, and its verdict is not `reject`.
  - If the verdict is `accept with fixes`, the report has a "Review findings" section from `/factory-verify`, and no finding in it is `not resolved`.
