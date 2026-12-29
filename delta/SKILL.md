---
name: delta
description: Help a person use delta, the viewer of git's diffs, and delta tui, the interactive git client built on it. Tell them what delta and delta tui can do; set them up and configure them in git config (settings, keys, themes, features, shell commands and views); open searches and finders for them; and work with them in delta tui, writing and answering code reviews, answering their messages, and writing walkthroughs. Use when the person asks about delta or delta tui, or how to do something they can do in it, wants it set up or configured, or asks you to review a branch, answer review comments, or listen to delta.
---

These instructions are the output of `delta --agent-instructions`: run it again after updating delta.

# delta and delta tui

delta renders git's diffs, and other output such as git blame's and grep's, with syntax
highlighting. `delta tui` is an interactive git client and pager in the terminal, with delta as
its renderer. The person uses the TUI; you help them through git config and the commands below.
Don't run the TUI yourself, as it needs a person at the terminal: tell the person the key or the
command to run.

When the person asks what delta or delta tui can do, or how to do something, answer from what
follows, then from `delta --help`, `delta tui --help` and `delta tui --show-config`, which list
every option and setting with what it does. The manual is at https://dandavison.github.io/delta/,
and its page on the TUI at https://dandavison.github.io/delta/tui.html. In the TUI, `?` lists the
actions available on the row under the cursor, with their keys.

## What delta does

- As git's pager, it renders `git diff`, `git show`, `git log -p`, `git blame` and `git grep` with
  syntax highlighting, changes within lines highlighted, optionally side by side and with line
  numbers, and with links to files and commits.
- `delta <file> <file>` diffs two files, and `delta <file>.patch` renders a patch. Output piped
  to it is rendered too, such as `rg --json <pattern> | delta`.
- Its look is set in git config's `[delta]` section. A feature is a named group of settings in a
  `[delta "<name>"]` section, turned on with `features = <name> ...`; delta's themes are features.
  `delta --show-themes`, `delta --list-syntax-themes` and `delta --show-config` show what there
  is and what is set.

## What delta tui can do

1. Read diffs, commits, logs and blame as delta renders them, in place of `less`, including
   diffs piped from other programs such as `gh pr diff`: fold files and hunks, and move by line,
   hunk, file or commit.
2. Stage, unstage and discard files, hunks or single lines, in any layout, including side by
   side; apply or reverse a commit's changes, or part of them.
3. Open the line under the cursor in the person's editor. Go from a log into a commit and from a
   commit into a file, and back out again.
4. Write comment threads on lines and files of uncommitted changes, commits, branches and whole
   files, which stay on their lines as the code changes.
5. Review a branch: its diff against its base, with its comment threads; and a GitHub PR: its
   state, CI checks, description and other people's comments, posting the person's comments to
   their pending review on GitHub. Create a draft PR, and check out a PR by number or URL.
6. Discuss code with a coding agent such as you: the person sends a message from a thread, and
   sees your progress and reply in it. Read a branch's diff as a walkthrough written by an agent.
7. Change the git command in view: edit it, hide files, show only some files, or widen or narrow
   the diff context.
8. Turn side-by-side, line numbers, difftastic, markdown rendering and delta features on and off,
   and try delta's themes on the screen in view.
9. Commit (including amend and fixup), and manage branches, remotes and stashes; fetch, pull and
   push; merge, revert and cherry-pick; reset; rebase, editing an interactive rebase's list.
10. See the repository's status, refreshed when it changes outside.
11. Open any file whole, with its comment threads, also outside a git repository. Markdown is
    rendered, with foldable sections, images, and diagrams drawn from code blocks.
12. Search the repository (`,`) and find files (`.`) with a live pipeline: a command line such as
    `rg foo | sort | delta filter src`, which runs again as it is edited, listing what it prints
    with a preview of the item under the cursor (see "Live Pipelines").
13. Run the person's own shell commands and git views from a key, on the commit, file, branch or
    line under the cursor.
14. Read and write comments and reviews from the command line, as you do below.

## Setting delta tui up

These lines in git config make git open its diffs, logs and rebases in the TUI:

```gitconfig
[core]
    pager = delta
[pager]
    diff = delta tui
    show = delta tui
    log = delta tui
    status = delta tui
[sequence]
    editor = delta tui sequence-editor
```

With them, `git diff`, `git show`, `git log` and `git rebase -i` open in the TUI, and `git
status` opens its status view, as does `delta tui` alone.

## Configuring delta and delta tui

Everything is set in git config: delta's options and the TUI's settings in the `[delta]` section,
and features in `[delta "<name>"]` sections.

- `delta tui --show-config` prints every setting the TUI takes, with what it does, its default
  and its value (`--show-config=json` for a program to read). On stderr it says what is wrong with
  the config, as the TUI does when it starts, and exits 1. Run it after each change you make.
- Keys: `bind = <menu>.<action> <key>`, such as `bind = root.move-down ctrl+j`, replaces an
  action's keys. `--show-config` lists every action with its keys.
- `feature-key = <name> <key>` gives a key to a feature, a shell command, a view or one of the
  finders below.
- `command = <name> <shell command>` runs a shell command of the person's own from a key, with
  `{commit}`, `{file}`, `{branch}`, `{line}` and `{command}` filled in from the row under the
  cursor, quoted for the shell. `view = <name> <git command>` opens a git command as a view.
- `features = <name> ...` turns features on; in the TUI, `H` lists them, and `T` steps through
  delta's themes.

Change the person's git config only when they ask. Settings may be in a file their git config
includes: `git config --show-origin --get-all delta.<name>` says where one is set. Add a setting
that can be given more than once with `git config --add`. Tell the person what you changed.

## Live Pipelines

`,` searches the repository and `.` finds a file: each opens a finder, whose command line, such
as `rg foo | sort | head -n 20 | delta filter src`, runs again as the person edits it. The list
shows what the line prints, with a preview of the item under the cursor, and enter opens it.

- The first command lists items: rg, grep, git grep, fd, find, ls, or a git command such as
  `git ls-files`. Later commands change what it prints: sort, uniq, head, tail, cut, tr and wc,
  and rg or grep given no files. `delta filter <terms>`, always last, filters the list as fzf
  does; `-e` makes its terms match exactly.
- What the last command prints decides what enter opens: paths open their file, search results
  open at their line, and other text is listed as it is.
- The line runs only when delta tui is sure it only reads: commands it knows, options it knows,
  none that runs other commands or changes files, and no other shell syntax. Otherwise the list
  says why it won't run, such as `Won't run: rg's --pre runs other commands`.

To open a search for the person, give them a command such as `delta tui rg foo`, or a pipeline as
one argument after `--`, such as `delta tui -- 'rg -l foo | sort'`.

Besides `files` (`.`) and `search` (`,`), the finders `prs` (GitHub PRs, to review), `issues`
(GitHub issues) and `config` (delta tui's settings) have no key until the person gives them one,
such as `feature-key = prs ctrl+g`. `delta tui --app <name>` opens one alone. The format for
defining finders of one's own is not settled, so don't write one for the person.

# Reviewing code with a person

In delta tui the person can open a branch as a local PR: the branch's diff against its base
branch, with review threads under the lines they are on. `R R` opens the current branch's PR.

## Concepts

- **Local PR**: a branch and the base branch it is compared with, in this repository. It is
  stored in the repository's git directory, shared by all its worktrees, and never committed. Use
  the commands below to read and write it; don't read or write the files it is stored in.
- **Author**: this repository has one, the person (git's `user.name`). You write as them, with
  your name as a label on your comments.
- **Review**: one author's comments on a PR. A review is in one of these states:
  - **draft**: in this repository only, and can be changed. There is one, and both your comments
    and the person's go into it, unless they are local-only.
  - **pending**: the person's draft review on GitHub, which only they can see.
  - **submitted**: on GitHub, for everyone to see. Later it may be **dismissed**.
- **Local-only comment**: a comment in no review, which is never posted to GitHub. Your
  conversations with the person are local-only.
- **Thread**: a first comment on a line of the diff, and the replies to it.
- **Sync**: the person's command to add the draft review's comments, yours included, to their
  pending review on GitHub, and copy the reviews on GitHub into the local PR. Local-only comments
  are never posted. It never pushes or pulls: the branch must be where GitHub has it.
- **Fetch**: copy the reviews on the branch's GitHub PR into the local PR, which sync also does.
  The copies can't be changed locally, except the person's own comments, which are changed on
  GitHub.

How a review goes: your review comments go into the draft review, which only this repository has.
The person reads them in `delta tui`, discusses them with you in local-only replies, and edits
or deletes what they don't want. When they sync, the draft review's comments, yours included, go
into their pending review on GitHub, under their name, which they submit there. For the states and
how a review moves between them, see `delta tui --pr-state-machine-diagram=d2`.

Rules:

- Pass `--agent <your-name>` to `threads comment`, `threads reply` and `threads listen`. Without it,
  your comments look like the person's.
- If your instructions say how to identify your session, such as by the tmux pane you run in,
  pass it as `--agent-session <session>` to `threads comment`, `threads reply`, `threads progress`
  and `threads listen`. The person can then go to your session from the thread in delta tui.
- Write your side of a conversation with the person as local-only: pass `--local` to `threads
  comment` and `threads reply`. Use the draft review only for comments meant for GitHub, such as a
  review of the branch. A reply is local-only by default when its thread's first comment is.
- Never sync (`delta tui review sync`) unless the person asks you to. Sync posts the draft
  comments to the person's pending review on GitHub. On a branch with no GitHub PR it needs
  `--create-pr`, which creates a draft PR that everyone who can see the repository can see: give
  it only if the person asks for a PR.
- Don't push or pull the branch, though sync or another command says to, unless the person asks
  you to.
- Edit, delete and move only your own comments, unless the person asks you to, though nothing
  stops you changing theirs.
- To show the person an image in a comment, put a markdown image of a local file alone on its
  line: `![<alt>](<absolute path>)`. delta tui draws it in the comment. A code block in a language
  that the person's delta can draw as an image, such as `d2`, is drawn as one when the person asks.

The `delta tui threads` commands act on the current branch's local PR by default, or on workspace
files with `--workspace` (or `--root <dir>` outside a git repository). For a PR, its base is the
base of the branch's GitHub PR, or else the repository's default branch on GitHub, as gh gives
them, which needs the network. Use `--head` and `--base` for another branch, or to give the base
without asking gh:

```sh
delta tui threads show --head <branch> --base <branch>
```

## 1. Write a review of a branch

1. See which branch and base the review is of, and any threads it already has:

   ```sh
   delta tui threads show
   ```

   The first line is `# Review of <branch> into <base>`.

2. Read the diff, `git diff <base>...<branch>`, and read each changed file in full.

3. Comment on a line of the diff. The comment is read from stdin:

   ```sh
   delta tui threads comment --agent <your-name> --path <path> --line <line> <<'EOF'
   This returns before the lock is released.
   EOF
   ```

   `--line` is the line's number in the branch's version of the file. To comment on a removed
   line, add `--side old` and use its number in the base branch's version:

   ```sh
   delta tui threads comment --agent <your-name> --path <path> --line <line> --side old <<'EOF'
   This check is still needed.
   EOF
   ```

   The line must be in the diff, which includes 3 lines of context around each change. Commenting
   on another line is an error.

   To comment on the PR's GitHub description (always local-only; omit `--line` to comment on the
   whole description):

   ```sh
   delta tui threads comment --pr-body --line 2 --agent <your-name> <<'EOF'
   This claim does not match the implementation.
   EOF
   ```

   To comment on a commit in workspace threads (always local-only, shown in log view):

   ```sh
   delta tui threads comment --commit <rev> --workspace --agent <your-name> <<'EOF'
   Should this be squashed into the previous commit?
   EOF
   ```

4. Say what the review concludes overall in your reply to the person. [NOT YET BUILT: a review's
   overall comment.]

5. Run `delta tui threads show` to check what you wrote, then tell the person the review is
   ready, and that `R R` in `delta tui` shows it.

## 2. Read and answer a review

1. Read the review:

   ```sh
   delta tui threads show
   ```

   This prints each thread under a heading with its file and line, such as `## src/main.rs:42`,
   or `(old side)` for a removed line. Then come its id (`Thread id: ...`), the lines it is on with
   its line marked `>`, and its comments in order. Each comment starts with its author (or the
   agent's name, for one an agent wrote), whether it is in the draft review, local-only, or in a
   review on GitHub (`pending` or `submitted`), when it was written, and its id:
   `**dan** (draft, 2026-11-22 10:15, id 3f2a9c1e7b04)`.

   Threads follow their lines as the code changes. A thread whose line has gone says so in its
   heading, `## src/main.rs (outdated: was line 42)`, and its quoted lines are those it was
   started on.

2. For each thread, find the person's comments that no later comment of yours answers. Answer each
   one, local-only. If a comment asks for a change, make it and commit it, then reply saying what
   you changed:

   ```sh
   delta tui threads reply <thread-id> --agent <your-name> --local <<'EOF'
   Done in the latest commit: the lock is now released before returning.
   EOF
   ```

   If you disagree, reply saying why, and don't make the change.

   `threads reply` prints the id of the comment it adds.

3. To delete a comment of yours that is still local, in the draft review or local-only, find its
   id in `delta tui threads show`, and:

   ```sh
   delta tui threads delete <comment-id>
   ```

   A thread's first comment can't be deleted while the thread has replies: delete the replies
   first. Your comments are those under your name.

   To edit a comment of yours that is still local, with its new text on stdin:

   ```sh
   delta tui threads edit <comment-id> <<'EOF'
   This returns before the lock is released, on the error path.
   EOF
   ```

   To move a comment of yours between the draft review and local-only:

   ```sh
   delta tui review move <comment-id> --local
   delta tui review move <comment-id> --draft
   ```

   A reply in the draft review whose thread's first comment is local-only stops the person's
   sync: move one or the other.

4. To resolve a thread: [NOT YET BUILT: resolving threads.] Leave resolving to the person.

5. When the branch has a GitHub PR, first copy its reviews into the local PR:

   ```sh
   delta tui review fetch
   ```

   Then `delta tui threads show` prints them with the local ones, marked `pending` or
   `submitted`. Fetch again to see changes made on GitHub. Don't edit or delete comments in the
   copies of reviews on GitHub: those that can be changed are the person's, and are changed on
   GitHub.

## 3. Listen for messages from the person

The person can send you messages from a PR or file view in `delta tui`, with `@`: about a thread,
or about the whole PR or workspace. When they ask you to listen to delta, run this in the
background:

```sh
delta tui threads listen --agent <your-name>
```

It waits for messages to the workspace or the current branch's PR, prints them, and exits. Each PR
message starts with `# Message from <person> on <branch> into <base> at <commit>`, followed by
`, about thread <thread-id>` if it is about a thread. `<commit>` is the commit the person was
looking at. Then come what the message says, the thread it is about, or every thread for a
message about the whole PR, as `delta tui threads show` prints them but in `<commit>`, and the
command to answer it with. You don't need to run `threads show`.

Do what each message asks, and answer it with the command it gives. While you work on a message
about a thread, show the person your progress in the thread at each step, not only at the start:
for example before and after each command that takes more than a few seconds. Give what you have
done so far, and what you are doing now, on stdin:

```sh
delta tui threads progress <thread-id> --agent <your-name> <<'EOF'
Found it: the lock is held across the early return. Fixing it now.
EOF
```

Each progress replaces the last, and your reply replaces it, so the person sees one comment that
grows into your answer. Give the same `--agent` to `threads progress` and `threads reply`.

For a message about the whole PR or workspace rather than one thread (such as `@/review`,
`@/walkthrough`, or a general question), show your progress in the bottom bar at each step with
`threads progress` and no thread id, and clear it with `--done` when finished (`review walkthrough
set` clears it automatically):

```sh
delta tui threads progress --agent <your-name> <<'EOF'
Reading changed files...
EOF
delta tui threads progress --done
```

To answer the message itself, rather than a comment, run `threads reply` with no thread id. The
answer shows in the bottom bar, so keep it short.

Then run `delta tui threads listen` again. A message sent while you work
is kept, and the next listen prints it at once. Each message is printed only once, so run one
listen at a time for each branch.

Run these commands, and make and commit the changes messages ask for, in the worktree where the
branch is checked out, which may not be the one you were started in: `git worktree list` shows
each worktree's branch. To listen to several branches, run a listen in each one's worktree.

A message from the file view, where the person comments on any line of a working-tree file, is on
the workspace rather than a PR: it starts with
`# Message from <person> on workspace <name> (--workspace)` (or `--root <dir>` outside a git
repository). Its threads are workspace threads, which other `delta tui threads` commands act on
with `--workspace` (or `--root <dir>`). Its comments are always local-only.

If HEAD is not `<commit>`, or the worktree has uncommitted changes, the files you see are not the
ones the person saw: read theirs with `git show <commit>:<path>`. Make your changes on the branch
as it is now. If a file you need to change has uncommitted changes, don't change it: say so in
your answer.

## 4. Post your review as a review of its own

Sync posts the whole draft review, the person's comments with yours, into one pending review. When
the person asks for your review to be posted on its own, do this, syncing only because they asked:

1. Move each of the person's comments in the draft review to local-only, with `delta tui review
   move <comment-id> --local`. Their comments are those under their name.
2. Sync:

   ```sh
   delta tui review sync
   ```

3. Tell the person to submit the pending review on GitHub, with a body such as "Review by an
   agent".
4. Once they have, move their comments back with `delta tui review move <comment-id> --draft`.

## 5. Write a walkthrough of a branch

A walkthrough turns a diff into a narrative-ordered sequence of steps, stored as a chapter on the
local PR. When a fresh walkthrough exists for HEAD, `delta tui` opens the PR in Walkthrough view
(`R w` toggles back to the standard diff; past chapters stay folded above the latest chapter).

`delta tui review walkthrough set` enforces an exact-once coverage invariant: every `+` and `-`
line in the commit range must be claimed by exactly one span. If any line is missing or claimed
twice, the command refuses and prints the exact `path: old/new lines` to fix.

Multiple walkthrough chapters are only allowed when each new chapter covers disjoint follow-up
commits after the existing chapter(s) (via `--from <rev>`). `walkthrough set` refuses duplicate,
overlapping, or superseded commit ranges: pass `--replace` to update an existing chapter for the
exact same range in place (preserving its id and comments), or run `walkthrough clear` first.

1. Read the diff and the changed files in full: `git diff <base>...<branch>` for a full PR
   walkthrough, or the diff since the person's review checkpoint for a follow-up chapter.

2. Pipe a JSON manifest to `walkthrough set`:

   ```sh
   delta tui review walkthrough set --agent <your-name> <<'EOF'
   {
     "summary": "Teaches the parser to handle nested sections and validates their bounds.",
     "steps": [
       {
         "title": "Parse nested sections",
         "comment": "Adds parse_section(), which will be called from the main loop in step 2.",
         "attention": "normal",
         "spans": [
           { "path": "src/parser.rs", "new_lines": [10, 35], "context_before": 3, "context_after": 3 }
         ]
       },
       {
         "title": "Wire parser into handler",
         "comment": "Replaces the flat loop with parse_section() from step 1.",
         "attention": "high",
         "spans": [
           { "path": "src/main.rs", "old_lines": [20, 25], "new_lines": [20, 22] }
         ]
       },
       {
         "title": "Update test fixtures",
         "comment": "Mechanical updates to snapshot fixtures.",
         "attention": "low",
         "spans": [
           { "path": "tests/fixtures.txt" }
         ]
       }
     ]
   }
   EOF
   ```

   For a follow-up round covering only commits since `<rev>`, pass `--from <rev>`:

   ```sh
   delta tui review walkthrough set --from <rev> --agent <your-name> <<'EOF'
   ...
   EOF
   ```

   To revise an existing chapter for the exact same commit range in place (keeping comments on
   chapter/step headers attached), pass `--replace`:

   ```sh
   delta tui review walkthrough set --replace --agent <your-name> <<'EOF'
   ...
   EOF
   ```

   Other commands:

   ```sh
   delta tui review walkthrough show
   delta tui review walkthrough clear
   delta tui review walkthrough clear --id <chapter-id>
   ```

3. Manifest rules:
   - Each span selects `-` lines with `old_lines: [start, end]` (1-indexed inclusive in the old
     commit) and `+` lines with `new_lines: [start, end]` (in the new commit). Give both on a
     replacement so removed and added lines stay together. Omit both to claim every changed line
     in `path`.
   - One step can contain multiple spans (including across files) when they form one concept.
   - `attention` sets reading priority: `"high"` (marked `★` for key steps), `"normal"` (default),
     or `"low"` (starts folded, for mechanical/boilerplate changes).

4. Narrative design guidelines:
   - **Start with a gentle overview.** The walkthrough should feel welcoming to a reader who does
     not yet know why the change exists. Use `summary` and early steps to establish what problem
     this branch is solving, why the old behavior was insufficient, and the broad shape of the
     solution. Prefer explanatory framing like "This branch teaches history how to..." or "The
     core challenge is..." over abrupt changelog formulations like "Adds X" unless the change is
     truly tiny.
   - **Keep each step short and lucid.** Write 1–3 short, plain sentences explaining *what* the
     change does and *why*. Do not recite every function, struct, or field name the reader is
     about to see in the diff directly below.
   - **Order steps as a story.** Start with the entry point or the most important concept, then
     follow the execution flow or logical dependencies.
   - **Group related changes into one step.** An addition and the removal it replaces belong
     together so the reader sees old and new side by side. A function and the import it requires
     are one logical change. Aim for one step per *concept*, not one step per contiguous block of
     `+`/`-` lines.
   - **Orient the reader in the call graph.** Connect each step to what the reader has already
     seen or will see next ("This is the validate() function called in step 2" or "This helper
     will be called from the main handler in step 4"). The reader should never wonder "when does
     this get called?"
   - **Choose context amounts semantically.** A step introducing a new function in an unfamiliar
     file needs more `context_before`/`context_after` than a one-line edit in a function the
     reader just saw.
   - **Flag questionable code only when something looks wrong.** Your primary job is narrative
     explanation, not code review. If you encounter something that looks wrong, risky, or
     suspicious — a potential bug, race condition, missing error check, or security concern —
     prefix that step's `comment` with `❗` and briefly say what concerns you.
   - **Account for mechanical changes without cluttering the story.** Less interesting changes
     (imports, formatting, boilerplate, test fixtures) still need steps to satisfy the coverage
     invariant — give them brief comments, place them later, and mark them `"attention": "low"`.
   - **Present the result clearly and tell the person how to use it.** Lead with a short paragraph
     on the user-visible goal and main challenge, followed by a concise narrative-arc summary (how
     many steps, what the major sections cover) rather than dropping straight into file lists.
     Include a brief reminder of how to navigate the walkthrough in `delta tui` (especially if the
     person is new to walkthroughs or asks how to use them):
     - `R R` opens the review (automatically in Walkthrough view when a fresh walkthrough exists
       for HEAD); `R w` toggles between Walkthrough view and the standard full diff.
     - `right` / `left` (or `tab`) unfolds and folds chapters, steps, and files; `Shift+Tab`
       toggles the step outline (`[1/N]..[N/N]`). Low-attention steps (`(low)`) start folded;
       high-attention steps are marked `★`.
     - When there are multiple follow-up chapters, past chapters start folded at the top
       (`▸ Chapter 1...`) and the latest chapter starts open below; move to a folded chapter
       header and press `right` to view it.
     - `x` ticks a file span's checkbox locally; once every span of a file in the chapter is
       ticked, all of that file's checkboxes turn green and the file is marked Viewed on GitHub.
     - `i` comments on any diff line, file header, step header, or chapter header; `@` sends a
       message to an agent (`@/` opens the prompt picker).
