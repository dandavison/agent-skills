---
name: delta
description: Review code with a person using delta. Write a review of a branch that the person reads and answers in delta's TUI, and read and answer a review that the person has written or replied to. Use when asked to review a branch, or to address or answer review comments, in a repository where the person uses delta.
---

These instructions are the output of `delta --agent-instructions`: run it again after updating delta.

# Reviewing code with a person, using delta

`delta tui` is a git interface in the terminal. It can show a branch as a local PR: the
branch's diff against its base branch, with review threads under the lines they are on. The person
opens the current branch's PR with `R R`.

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
