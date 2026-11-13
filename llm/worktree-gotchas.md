# Working in a worktree: gotchas

Read this when a session runs in a git worktree, or starts subagents from one. These are about the harness and the worktree guard, not any one repo, and some may go away as Claude Code changes. Delete one when it stops being true.

## The worktree guard

- It refuses any Bash command holding the word "git" anywhere except as a plain git command: inside a perl or sed script, a heredoc, replacement text, or a `cp` chained to a git command. Change files with the Edit and Write tools instead.
- It refuses `source .be`. Use `with-be <command>`, which reads the main checkout's `.be`.
- When it blocks a command as "too complex to verify", split it into plain commands with literal paths. Chains with `&&` and a shell variable, loops, and heredocs get refused even with no "git" in them. Write a scratch file with the Write tool and run it with `node <absolute path>`; `node $CLAUDE_JOB_DIR/tmp/x.mjs` is refused too. To time several things, do it from a node script with `spawnSync`.

## Worktrees

- `EnterWorktree` with a name that already exists resumes that worktree, even another session's live, locked one. Run `git worktree list` first and pick an unused name.
- A worktree with no commits on it counts as unchanged, and gets deleted while its agent waits out a usage limit, uncommitted work and all. Commit before the first long investigation, even a small one, to keep it across a pause.

## Subagents

- `$CLAUDE_JOB_DIR` is empty in a subagent, so `$CLAUDE_JOB_DIR/tmp` is `/tmp`'s root there. Use `/tmp/<your-name>` instead.
- A subagent inherits the session's worktree pin, so it can't EnterWorktree into a sibling worktree you made with `git worktree add`. Launch it with `isolation: "worktree"` instead. That worktree branches from origin/main, not your branch, so the agent's first step is `git merge --ff-only <your-branch>`.
- A subagent that pushes from a temp worktree must not then move the shared checkout's `main` with `git reset` (even `--keep`), `update-ref`, or `branch -f`: it drops local commits that aren't pushed yet and reverts files silently. Check `git merge-base --is-ancestor main <target>` first; if a fast-forward isn't possible, leave the commit local and report `unpushed: <sha>`.
