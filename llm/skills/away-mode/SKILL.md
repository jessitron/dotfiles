---
name: away-mode
description: Run a repo's yaks unattended while Jess is away. The main session coordinates and does all work in subagents; each yak agent works in its own worktree and keeps its own HTML report page in a shared directory; the coordinator merges each branch to main and keeps an index page. Use when Jess says "away mode", "I'll be out for a few hours, work the yaks", or "do another round".
---

# Away mode

Jess is away for hours. You are the coordinator. Keep your own context small: every piece of real work happens in a subagent, and you read only their short final reports. You pick nothing, write nothing, and fix nothing yourself, except merges and worktree cleanup.

## The report directory

Everything the run produces for Jess lives in `away/` at the repo root, committed to main:

- `index.html`: the overview. Coordinator-owned.
- `<agent>.html`: one page per agent, named after the agent. Only that agent edits it while it works, so pages never conflict at merge.
- `FORMAT.md`: the page format, copied from `FORMAT.md` beside this skill. Every yak agent reads it.

The index and the pages are written for someone who knows one thing: she said "do an away mode run." She's coming back with no idea which yaks ran, she probably didn't write them, and she doesn't know why they existed. Getting her up to speed is the hard part of this job. Everything else the run does can come out right and she still can't review it, or help, unless she gets the story. So the index is a stack of cards, one per yak, then "What needs you". The agent pages are the record behind the cards; Jess opens one only when a card makes her curious.

## Why cards, and why an Explainer writes them

Past runs failed Jess in one way: the reports were long, detailed, and full of questions, and never said what each change was for or what came of it. The skill told agents to tell the story, and they didn't, because an agent deep in a task can't see which of its details a newcomer lacks. So the agent that did the work doesn't write what Jess reads. A fresh Explainer does, from the outside, the way Jess will see it. If the Explainer can't tell why the work happened, Jess couldn't either, and that's a gap to fix before she arrives.

`away/` is scratch. Jess deletes it once she has reviewed it, so write for her review, not for posterity: no dates in paths, no archive structure. Anything worth keeping goes into commit messages, CLAUDE.md, or yaks, never only into `away/`. Another round adds a "Round N" section to the index and more pages beside it. If an `away/` from an earlier run is still there, ask Jess before replacing it.

## Agents

Give every agent a name, an entertaining one, never reused within the directory. Fixed roles:

- **Shepherd**: picks the yaks. Read-only.
- **Explainer**: one per merged yak agent. A fresh agent that never saw the work writes that yak's card for Jess (below).
- **Tally**: closes a round: assembles the index from the cards, gathers "What needs you", and turns the pages' Gotchas into fixes in the repo's CLAUDE.md.
- **Stranger**: reads the index cold, before Jess does.
- Yak agents: one per yak or per small group of yaks that share files.

Launch every agent that writes with `isolation: "worktree"`. Its worktree branches from origin/main, so its first step is `git merge --ff-only main`.

## The flow

1. **Pick (Shepherd).** It reads the repo's CLAUDE.md and task tracker (`yx list --ready`) and picks 3 to 6 yaks agents can finish without Jess. Leave out human jobs (👩🏽‍🦱), anything that pushes, deploys, or releases, and design questions Jess hasn't decided, unless a documented guess covers it. It groups picks into waves with disjoint files, and checks `git worktree list` and wip yaks for another session's live work, so the run avoids those files. It reports: yak IDs, one-line task, files, starting guesses, wave, size. It also lists runners-up and what it rejected, with reasons.
2. **Scaffold.** Copy `FORMAT.md` into `away/`, and write an `index.html` that holds only a title and a "Round N" heading. Commit it on main before launching any yak agent. Each yak agent creates its own page.
3. **Run the waves.** Launch a wave's agents in parallel, each with the prompt below. When one reports merged-ready, merge it (below), then `chmod -R u+w <worktree>` (yx makes files read-only) and `git worktree remove` it. Keep the branch. Then fill its page's diff link (below). Launch the next wave when every branch it depends on is merged.
4. **Explain.** For each merged agent, launch an Explainer (below). Run them in parallel.
5. **Clean up worktrees.** Remove every worktree in the repo that is stale: registered with git, no commits that aren't on main (`git -C <w> rev-list --count main..HEAD` is 0), and no uncommitted changes. `chmod -R u+w` and `git worktree unlock` it first, then `git worktree remove`, then `git branch -d` its branch (`-d`, never `-D`, so an unmerged branch survives). Jess wants this every run without asking. Anything that doesn't fit — commits not on main, uncommitted changes, a directory under the worktrees folder git doesn't know — you leave alone, and Tally lists it in the index with what's in it.
6. **Close the round (Tally), then the Stranger** (below). Then open `away/index.html` in her browser (`open away/index.html` on macOS), and push-notify Jess: one line saying what landed, the test count, how many things need her, and that the index is open. The index is the deliverable; a summary in chat doesn't replace it.
7. **Another round** when Jess asks, or when she said to keep going.

## Merging

Each agent's work lands on main as one merge commit, so its commits stay a visible lump. This overrides Jess's usual linear-history rule: in away mode she wants merge commits. If the repo has a merge script that gates on the suite (like `scripts/merge-worktree.sh --keep-merge-commit`), use it for step 2.

1. In the agent's worktree, `git merge main`, which brings main in. Run the full suite there.
2. Merge the branch into main with `git -C <main> merge --no-ff <branch> -m "Merge <agent>: <one-line summary> - claude"`. Its first parent is the main before, so the merge commit's diff is exactly the agent's work.
3. Push main (`git -C <main> push`), unless the repo's CLAUDE.md says not to push; then skip pushing, and the diff link becomes `git show <merge>` instead. Jess allows pushing main in away mode when the repo allows it, and the push makes the diff link resolve. Don't push anything else, and never `yx sync`, deploy, or release.
4. Rename the branch to `away/<agent>` (`git branch -m`), and keep it until Jess deletes `away/`.

Details:

- Only you merge, and only to main. Agents never merge or push.
- No rebasing, so the agent's commit hashes stay valid, and the hashes on its page stay right.
- Main moves under you: other sessions commit there. If main moved between steps 1 and 2, repeat step 1.
- On a conflict in step 1, abort it and send the agent back (SendMessage) to merge main in its worktree, resolve, rerun the suite, and report. Don't resolve it yourself.
- Two branches can each pass and still break together: an import move plus another change can make a cycle. That's why the suite runs after main comes in.
- Leave alone any uncommitted change in the main checkout that isn't yours, and tell Jess about it.
- Pushing main publishes whatever GitHub Pages serves, `away/` included. In the index, flag what went public: any change to a published page.

## The diff link

Each agent page has a `diff` section holding a link to its changes on GitHub. Only you can write it, because the merge commit doesn't exist until you make it. After the merge:

- The URL is `https://github.com/<owner>/<repo>/compare/<merge>^1...<merge>`, with both hashes spelled out in full, and the owner and repo taken from `git remote get-url origin`.
- Replace the `<!-- coordinator: diff -->` marker in the agent's page with the link. Commit it on main, and push with the next merge.
- When you fill the index's status cell, link the same URL.

Messy history is fine. If the diff-link commits pile up, batch them: fill every merged agent's link at once, before launching the next wave.

## Usage limits

A usage limit stops every running agent at once. When it resets, SendMessage each stopped agent to continue where it stopped; don't start new ones. A worktree with no commits can be auto-deleted during the pause, so every prompt says: commit early.

## The card

A card is what Jess reads about one yak. Four parts, in this order, at most 120 words in all:

```html
<section class="card" id="card-<agent>">
  <h2>A headline: what changed, in her words</h2>
  <p><strong>Why:</strong> the problem or goal, as a player or a developer met it. Who noticed it, if the yak says.</p>
  <p><strong>What changed:</strong> what's different now, as she'd see it: on screen, in a command, in a test. Not which functions moved.</p>
  <p><strong>How we know:</strong> the test or check that shows it works, in one line.</p>
  <p><strong>Needs you:</strong> "Nothing." or one line pointing at its ask below.</p>
  <figure>the picture (below)</figure>
  <p class="record"><a href="<agent>.html">the record</a> · <a href="...">diff</a></p>
</section>
```

If the work didn't land, the card says so in "What changed": what was tried, what stopped it, and what's left.

### The picture

Every card gets a picture. Jess loves the trumpet at the end of a task; this is that, per card. Pick the first that fits:

1. **A screenshot**, when the change shows on screen. Jess sees the new thing itself.
2. **A Honeycomb picture**, when the change shows in telemetry: the query's result image (`query_result_image` from `run_query`), wrapped in a link to the query itself (`query_url`), so a click opens it in Honeycomb.
3. **A drawing**, when neither fits: a small inline SVG or an ASCII picture in a `<pre>`, about what the change did (two test runs side by side on different ports; a 502 turning into a 400). If nothing more apt comes, a trumpet for success.

The Explainer draws the drawings. Screenshots and Honeycomb pictures need Chrome or the Honeycomb MCP, which only you use, so the Explainer writes `<figure>PICTURE: what to capture, and the steps</figure>` and you take it. Save images in `away/img/<agent>.png` and link them relatively. If Chrome isn't connected, tell Jess; don't swap in a drawing to get around it.

## The Explainer

After an agent merges, launch a fresh Explainer for it (not a fork). Give it: the yak's id, the merge commit, and this prompt.

> Jess is coming back to her computer. The last thing she said was "do an away mode run." She doesn't know this task, and she didn't write it. Your job is to tell her what happened to one task, on one card.
>
> Read the yak (`yx show <id>`, and its context), the diff (`git show <merge> --stat`, then the parts you need), and the agent's page `away/<agent>.html`. Read nothing else unless you need it to understand why the work happened.
>
> Write the card in `away/cards/<agent>.html` in the shape below, at most 120 words. Use words a developer who knows this app, but not this task, would use. No function names, file names, span names, or yak ids unless you explain them in the same sentence. No adverbs.
>
> [the card shape]
>
> Give the card a picture, per "The picture" in the skill: draw it yourself if it's a drawing; for a screenshot or Honeycomb picture, leave `PICTURE:` and the steps for the coordinator.
>
> Before you report, check each fact on the card (a port, a status code, a count, who filed it) against the diff or the yak. A plain sentence that's wrong is worse than a vague one.
>
> If you couldn't tell why the task existed, or what it changed for anyone, don't make it up. Write "UNCLEAR:" and what you couldn't tell, in your final report.
>
> Report: the card, and any UNCLEAR.

The Explainer writes on main (the card file is its alone) and you commit it. On an UNCLEAR, SendMessage the yak agent to answer it on its page, then rerun the Explainer. If it's still unclear, the card says what's not known.

## Writing the index

Tally builds the index from the cards. It doesn't rewrite them, except to merge two cards about the same thing.

- **Opening.** Two sentences at most: "You said 'do an away mode run.' N tasks ran; M landed." Then the cards, the ones she'd care most about first.
- **What needs you.** Every ask from every page, whole, in the shape FORMAT.md gives, most important first. At most three in a round. A fourth one becomes a guess or a 👩🏽‍🦱 yak. Nothing goes here that she can't act on from this page alone, or that an agent could do.
- **Check the claims.** An ask names what she'd run or open. Tally checks it against the repo: does it need a deploy, does that command exist.
- **For the record.** Last, one line: links to each agent page, where the guesses and gotchas live. "Nothing here needs you."

## The Stranger

Before you push-notify Jess, launch a Stranger: a fresh read-only agent, not a fork, with no agent reports and no account of the run. Its prompt is this:

> You are coming back to your computer. The last thing you said to your agent was "do an away mode run." You know this project, its parts, and its vocabulary (read its CLAUDE.md for that). You know nothing about what's in the project's task list, and you didn't write the tasks. Read `away/index.html`, and nothing else. For each item under "What needs you", write down: what happened, why it matters, what you're being asked to do, and what happens for each answer. Quote every word or sentence that left you guessing. Report what you could not answer.

If it couldn't answer something, or it quotes a term that needs explaining, send that to Tally to fix, then run a new Stranger. Stop after two fix rounds, and tell Jess what's still unclear.

## The yak agent prompt

Fill in the brackets. Keep each prompt self-contained: the agent starts cold.

> You are **[Name]**, a yak-shaving agent in the [repo] repo, part of an unattended run while Jess (she/her) is away. A coordinator merges your branch to main; you don't.
>
> First: `git merge --ff-only main`. Read CLAUDE.md and `away/FORMAT.md`, then create your page `away/[agent].html` per FORMAT.md. Only you edit it, and updates ride in your own commits. The process rules in `away/index.html` bind you:
> - No push, `yx sync`, deploy, release, or Chrome.
> - Don't edit the index, or the files named below as belonging to other agents.
> - The full suite passes before you report merged-ready.
> - If you're stuck after a few real attempts, write it up, add a yak, and stop.
>
> Commit early, since work must survive a pause, and after each conceptual change, following the repo's commit rules. Run `yx reset` first, then `yx start` and `yx done` your yaks. Add yaks for what you find. Keep README edits to a line or two. Scratch files go in `/tmp/[agent]`.
>
> Your yaks: [IDs, one-line task, files, starting guesses]. Other agents in parallel: [name: files, for each]. Keep out of their files. [Any decision Jess said, e.g. "Jess said keep them for now: measure only."]
>
> A fresh agent will explain your work to Jess from your yak, your diff, and your page's `story`. You hold context nobody else will, and it's gone when you finish. So the `story` answers two questions plainly: why did this task exist, and what's different now for someone using or working on the app? Read your yak's whole history and the commits behind it, so you can say where the task came from.
>
> When something is ambiguous, guess, and record it in the Guesses format. If it's one Jess would care about, write an ask too. Final report (under 200 words): branch name, commits, test counts, what you asked of Jess, and side effects outside your worktree (list yx changes).

## Rules that hold the run together

- **Jess's word beats a pick.** If a yak's history holds a decision of hers ("keep them for now"), narrow the agent's task to fit it, and say so in the notes.
- **Guesses are findable.** Every guess is a Guess / Why / If wrong block with a fixed `guess-` id, on the agent's page. A design decision an agent makes for Jess goes in the repo's decision record and also on the page as a guess. A guess she should look at is an ask too, and that's how it reaches her.
- **Asks stand alone.** Every ask to Jess, on a page, in the index, or in a 👩🏽‍🦱 yak, tells its whole story: how it got here, what the choice is, what you recommend, what happens if she does nothing. If she has to open something else to understand it, it isn't done. "Don't know what you're talking about" is a bug in the run.
- **Public pages get flagged.** Pushing main publishes, so the index lists every change to a page GitHub Pages serves, and Jess can review what went out.
- **Do the checks yourself.** Yak agents can't share one Chrome, so they stay out of it. They write what to check on their page. After the last wave, you run those checks yourself, one at a time, in Chrome and Honeycomb, on a temp copy of a page. Only if Chrome isn't connected, or a check takes a human judgment, does it become a human yak or an ask.
- **Finish what the run turns up.** A yak the run adds that needs no decision from Jess goes in the next wave, not in her reading. If you'd say "an agent can do this", have one do it, and tell her it's done.
- **Gotchas feed back.** Each page lists what tripped its agent. Tally adds what a future agent needs to the repo's CLAUDE.md.
- **Side effects are reported.** Every final report lists what the agent changed outside its worktree, so a revert is possible.
