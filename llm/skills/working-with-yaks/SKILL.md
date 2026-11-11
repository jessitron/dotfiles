---
name: working-with-yaks
description: Commands and traps for yx, the git-backed TODO CLI whose tasks are called yaks. Use in any repo that tracks work with yx (a `.yaks` directory, or CLAUDE.md says "use yx"), before adding, blocking, renaming, finishing, or writing context on yaks, or removing a worktree that ran yx.
---

# Working with yaks (yx)

`yx` is a git-backed TODO CLI (`yx help` for the full command list). The yak history lives in git notes (`refs/notes/yaks`); `.yaks` is a local cache and has to be gitignored (yx errors until it is). Use yx, not TaskCreate/TaskUpdate, for durable work: it persists across sessions and machines.

## Commands

- `yx list`: the tree. `--ready` for actionable, unblocked yaks; `--format json` for scripting.
- `yx show <id>`: details and context for one yak.
- `yx add "name" [--under <parent-id>] [--context "..."]`: add a yak, optionally nested.
- `yx start <id>`, `yx done <id>`, `yx state <id> wip`: move it along, or reopen it.
- `yx context <id>`: read the notes. `yx context <id> <<< "..."`: write them.
- `yx tag add <id> <tag>`, `yx move`, `yx remove`, `yx rename`, `yx blocker add|rm`.
- `yx reset`: rebuild `.yaks` from the git notes. Run it in a worktree to pick up updates made on main, and back on main to see updates made in a worktree.

## Traps

- **`yx sync` pushes** `refs/notes/yaks` to origin. Run it only when Jess asks.
- **Context writes replace.** `yx context <id> <<< "..."` replaces the whole context, and other sessions write the same yaks. Read it right before writing, and write it back whole.
- **Done says nothing about main.** A done yak whose work sits on an unmerged branch reads as landed, so merge a worktree before you mark its yak. When a done yak's work doesn't show, `git branch --no-merged main` lists where it may be.
- **Don't block a yak on one that's already done.** It stays blocked for good: `yx start` refuses, `--ready` leaves it out. (Seen in 0.5.1 and still in 0.6.0. Reported in ~/code/mattwynne/yaks as yak mu0k.) Finishing a blocker after it's added does unblock. To clear a stuck one: `yx blocker rm <yak> --by <blocker>`, both full IDs; the four-character suffix gets "not found".
- **A blocker on a parent doesn't block its children.** Children are work toward the parent, so `--ready` lists a blocked parent's children. When a whole stage waits, put the blocker on each child that waits.
- **Children list alphabetically,** not in the order you added them. To make one child go first, block its siblings on it.
- **Rename keeps the old ID,** and the ID holds the old name's words. Commands then need the full ID (`<slug>-cqsh`), not the four-character suffix. For a clean ID, add a new yak, `yx move` the children under it, then `yx remove` the old one; blockers move with the children.
- **Read-only cache.** yx makes each yak directory in `.yaks` read-only, so `git worktree remove` and `rm -rf` fail with "Permission denied" on a worktree that ran yx. Run `chmod -R u+w <worktree>` first. The cache is safe to delete; `yx reset` rebuilds it.
