# Brief: Jira board for factory work

- **Slug:** jira-board  (work folder: `factory/work/jira-board/`)
- **Requested by:** Max   **Date:** 2026-11-23
- **Consequence:** high  <!-- changes settings.json and how every installed project runs work -->

## 1. Outcome — what do you want?

In a project with Jira configured, Jira is the factory's board. Each feature is an epic, and its tasks sit under it. Agents create tasks in To Do, Max moves them to Ready, and a lead running `/board run` claims Ready tasks and runs them through brief → build → review → verify. The Jira status follows each task until it is Done. In a project without Jira, the kit offers to set it up once. If the user declines, it remembers that and uses local brief folders as it does today.

## Approaches considered

- **File-based board (brief folders as cards, state read from their files).** Portable, with no new permissions. Max chose Jira instead because he wants real projects, features and tasks in a real tool. It survives as the no-Jira fallback.
- **GitHub Issues and Projects.** Not chosen.
- **Jira via the Atlassian MCP (chosen).** Mapping:
  - Jira project = repo (key recorded in CLAUDE.md).
  - Epic = feature.
  - Task = task.
  - Issue key = slug, so the files live in `factory/work/KS-42/`.
  - Branches are named `KS-42-<words>`.
- **Who touches Jira.** Only the main-session lead (the dispatcher) reads and writes Jira. Workers, implementers, scouts and the reviewer never do. That keeps the gate in one place and the MCP tools out of subagents.

## 2. Scope — what is in and out?

- **In scope (may change):**
  - new skill `.claude/skills/board/`
  - `.claude/skills/brief/SKILL.md`, `.claude/skills/build/SKILL.md`, `.claude/agents/lead.md`
  - `factory/FACTORY.md`, `factory/templates/CLAUDE.md`, `factory/templates/brief.md` (issue-key field only)
  - `.claude/settings.json` (Atlassian tool rules only, as approved below)
  - `install.sh`, `tests/run.sh`, `README.md`, `factory/work/jira-board/`
- **Out of scope (must not change):**
  - existing deny rules
  - reviewer, worker, implementer and scout prompts, apart from one line saying they don't touch Jira, if needed
  - the vendored skills
- **Context to read first:**
  - `factory/FACTORY.md`, `.claude/agents/lead.md`, `.claude/skills/brief/SKILL.md`, `.claude/skills/build/SKILL.md`, `.claude/settings.json`
  - this thread's design
  - Atlassian's Remote MCP docs, for the exact server URL and tool names

### Board model

| Jira status | Meaning | Who moves it there |
|---|---|---|
| To Do | Task exists, brief may be incomplete | lead (creating tasks under an epic) or Max |
| Ready | Approved to run | **Max only** |
| In Progress | Claimed. A comment records the branch and the start time | lead (`/board run`) |
| Blocked | A worker's `Status: blocked` question, posted as a comment | lead |
| In Review | `report.md` written. Its summary is posted as a comment | lead |
| Done | `review.md` says accept (if review is required) and `/factory-verify` passed | lead, only after that check |

- **Claiming:** one dispatcher at a time. Query Ready, unassigned tasks by rank. Transition each to In Progress, then re-read it to confirm the claim. Run each task as a subagent (worker or implementer) in its own git worktree.
- **Large tasks:** a task too big for one subagent is reported as needing its own `claude --agent lead` session. Subagents can't spawn subagents, so it can't run under the dispatcher.
- **No-Jira fallback:** `/brief` and `/board` ask once whether to set up Jira. A yes walks the user through adding the MCP and a project key. A no writes `Board: local` to CLAUDE.md so the question isn't asked again.

## 3. Success evidence — how will "done" be demonstrated?

| # | Criterion | Evidence that proves it |
|---|-----------|-------------------------|
| 1 | The installer ships the board skill and the Jira guidance, and existing installs still work | `./tests/run.sh` exits 0, with new checks for `.claude/skills/board/SKILL.md` and the `Board:` line in the CLAUDE.md template |
| 2 | Without Jira, `/brief` offers setup once, then falls back to a local folder and records `Board: local` | Headless run in a temp install: transcript shows the offer. After answering no, `factory/work/<slug>/brief.md` exists and CLAUDE.md contains `Board: local`. A second `/brief` doesn't ask again |
| 3 | Settings allow Jira reads, ask before Jira writes, and deny Atlassian destructive operations | `settings.json` diff uses the real tool names confirmed from the Atlassian docs or `/mcp` output (quoted in the report) |
| 4 | Only the lead uses Jira tools | `grep` shows Atlassian tools mentioned only in `lead.md` and the `board`, `brief` and `build` skills. The no-Jira line is present in the subagent prompts if it was added |
| 5 | Live loop on a sandbox Jira project: the lead creates 2 tasks under an epic in To Do, and doesn't run them until Max moves one to Ready. `/board run` takes it through In Progress → In Review → Done, with branch, report and verify comments | Issue history and comments quoted in the report. **Needs a sandbox Jira site from Max. If none is available, mark it not checked** |
| 6 | Done is refused without a passing gate | In the live run, or a scripted dry run, a task whose `review.md` says reject stays in In Review, and the lead says why |

**Not required:**
- creating Jira projects or workflows through the MCP (a one-time manual setup, documented in the README)
- Bitbucket or Confluence integration
- two-way sync of brief edits made in Jira
- several dispatchers running at once

## 4. Autonomy — what may the agent do without asking?

- **May do freely:** edit files in scope, run `./tests/run.sh`, commit on branch `claude/project-thread-3s61vh`, read the Atlassian docs.
- **Must ask first:**
  - the exact settings rules, before committing them (policy change)
  - opening a PR
  - any write to a real Jira site
- **Never:**
  - change or remove existing deny rules
  - let a subagent hold Atlassian tools
  - move a task to Ready
- **If access is missing:** if no Jira site or connector is available, build and test everything else, and mark criteria 5–6 not checked.

## 5. Stop / ask rules — when should the agent stop?

- **Keep going through:** test failures and installer issues you caused.
- **Change approach when:** the same approach fails twice for the same reason.
- **Stop and ask when:**
  - the Atlassian MCP can't express a needed step (for example, transitions)
  - its tools can't be split into read, write and destructive for settings
  - the design needs a subagent to touch Jira
- **Budget:** none.

## Resources

- **Lead:** fable / high
- **Workers planned:** none. The changes are small and interdependent.
- **Review:** required
