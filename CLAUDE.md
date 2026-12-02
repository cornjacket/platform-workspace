# CLAUDE.md — platform-workspace

<!-- Anything you write OUTSIDE the managed block below is yours and is preserved
     across updates. create-git-workspace regenerates ONLY the block between the
     two git-workspace markers. Put your own directives above or below it. -->

<!-- git-workspace:begin — managed by create-git-workspace; do not edit inside this block -->

## Workspace machinery (managed)

<!-- KERNEL: only rules that would be too late if loaded on demand. See DESIGN.md §9. -->

This repo (`platform-workspace`) is a **git-workspace**: a wrapper that manages a
*set* of repos and worktrees checked out beside it. Its machinery is in `.workspace/`.

**Full procedure:** the `workspace-status` skill, or
[`.workspace/status-guide.md`](.workspace/status-guide.md). Read it before you add or
remove a repo, set up or debug the scheduled routine, or run the status pipeline.

- **`cd` into the target child first.** Run every git/build command from inside it,
  never from the wrapper root, or you can stage a child into the wrapper (`guard.sh`).
  Do code work in the owning child, from a session rooted there.
- **Name the repo before you touch it.** Announce any command or file change outside
  the session's root first, tagged `[<workspace>/<repo>]`, in the message, not only
  the command. Use the same tag on the result (`✅ [platform-workspace/foo] abc1234 — title`)
  and on any question you stop to ask. The status line shows the session root, not
  where you `cd`'d; the guide's cross-repo section says why.
- **Reply format.** Name things so the reader can follow them across replies and repos.
  1. Give each open topic a short bracketed name, e.g. `[dispatch]`. Keep it while the topic is open.
     Head each topic with its repo in every reply: `## [<repo>] [<topic>]`. A topic that
     spans repos names each repo, or uses `[workspace]`.
  2. Number items with the topic name: `dispatch-1`, `dispatch-2`. Never restart; a new item
     takes the next number. Keep labels short: do not prefix the repo to the label.
  3. Name a task by a few-word title, with its ID in parentheses only when the reader needs
     it to find the task. Never use a bare ID as the name of a thing.
  4. The end-of-turn table has the label first, then the repo and a short title per row;
     commit SHAs go only in its last column, never in prose. Each "Needs your attention"
     item starts with its label, then the repo: `**push-21 (platform-workspace):** …`.
  5. An approval item names every action it asks for: `merge-and-push-N` (merge the branch
     run, end it, push `main`), `merge-N` (merge and end only), `push-N` (push only).
     An approval of "merge" does not cover the push.
- **Never hand-edit `.workspace/repos.yml`.** It is a lockfile the repo verbs write
  and `bootstrap.sh` replays. `make` (no target) lists every verb.
- **Never hand-write `summary.md`, `daily-plan-summary.md`, or `.workspace/state/`.**
  The daily status run owns them and overwrites the day.
- **`update.sh` overwrites the machinery:** `.workspace/scripts/`, `prompts/`,
  `templates/`, `status-guide.md`, `.github/workflows/`, `.gitignore`, `Makefile`,
  this block, and the README roster block. Everything else is yours (guide §6).
- **`.workspace/project/tasks/` is the triage area** for work with no repo home.
  Work that belongs to an existing child goes in that child's task-system.
- **A worktree's `.git` is a FILE, not a directory.** Test `[ -e <path>/.git ]`,
  never `[ -d <path>/.git ]` — the `-d` form silently misses every worktree.

_Managed by create-git-workspace v0.1.0. Refresh with `update.sh`._

<!-- git-workspace:end -->

<!-- task-system:begin -->
## Task tracking

This repo tracks work in a Markdown task system under `.workspace/project/tasks/`.

- **Before starting any non-trivial work, check for an existing task** — and if
  there isn't one, create it. Work that isn't tracked is work nobody can find.
- **Only the scripts in `.workspace/project/tasks/scripts/` may modify task state.** Never
  hand-edit a task `README.md` to add/remove subtasks, and never move task
  directories between status folders manually.
- **Never close a task without explicit confirmation** from its owner.
- **Full procedure:** the `task-system` skill, or
  [`.workspace/project/tasks/docs/USING.md`](.workspace/project/tasks/docs/USING.md) — consult it
  before creating, ordering, or closing tasks. Do not restate that procedure here.
<!-- task-system:end -->
