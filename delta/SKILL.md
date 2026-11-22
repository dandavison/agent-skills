---
name: delta-review
description: Review code with a person using delta. Write a review of a branch that the person reads and answers in delta's TUI, and read and answer a review that the person has written or replied to. Use when asked to review a branch, or to address or answer review comments, in a repository where the person uses delta.
---

# Reviewing code with a person, using delta

`delta --tui` is a git interface in the terminal. It can show a branch as a local PR: the
branch's diff against its base branch, with review threads under the lines they are on. The person
opens the current branch's local PR with `O l`.

Reviews are stored in the repository's git directory, shared by all its worktrees, and never
committed. Use the commands below to read and write them; don't read or write the files they are
stored in.

Rules:

- Pass `--author` with your name, such as `--author claude`, to every command that writes. Without
  it, your comments are recorded as the person's.
- Your comments go into your draft review. Only people using this repository can see it.
- Don't post a review to GitHub (`delta --tui review post`) unless the person asks you to. Posting
  pushes the branch and can create a GitHub PR.
- Start each comment with 🤖. If the person posts your comments to GitHub, they appear there under
  the person's name, and the 🤖 shows who wrote them.

The commands act on the current branch's local PR. Its base is the base of the branch's GitHub
PR, or else the repository's default branch on GitHub, as gh gives them, which needs the network.
Use `--head` and `--base` for another branch, or to give the base without asking gh:

```sh
delta --tui review show --head <branch> --base <branch>
```

## 1. Write a review of a branch

1. See which branch and base the review is of, and any threads it already has:

   ```sh
   delta --tui review show
   ```

   The first line is `# Review of <branch> into <base>`.

2. Read the diff, `git diff <base>...<branch>`, and read each changed file in full.

3. Comment on a line of the diff. The comment is read from stdin:

   ```sh
   delta --tui review comment --author claude --path <path> --line <line> <<'EOF'
   🤖 This returns before the lock is released.
   EOF
   ```

   `--line` is the line's number in the branch's version of the file. To comment on a removed
   line, add `--side old` and use its number in the base branch's version:

   ```sh
   delta --tui review comment --author claude --path <path> --line <line> --side old <<'EOF'
   🤖 This check is still needed.
   EOF
   ```

   The line must be in the diff, which includes 3 lines of context around each change. Commenting
   on another line is an error.

4. Say what the review concludes overall in your reply to the person. [NOT YET BUILT: a review's
   overall comment.]

5. Run `delta --tui review show` to check what you wrote, then tell the person the review is
   ready, and that `O l` in `delta --tui` shows it.

## 2. Read and answer a review

1. Read the review:

   ```sh
   delta --tui review show
   ```

   This prints each thread under a heading with its file and line, such as `## src/main.rs:42`,
   or `(old side)` for a removed line. Then come its id (`Thread id: ...`), the lines it is on with
   its line marked `>`, and its comments in order. Each comment starts with its author, whether it
   is in a draft review, and when it was written: `**dan** (draft, 2026-11-22 10:15)`.

   Threads follow their lines as the code changes. A thread whose line has gone says so in its
   heading: `## src/main.rs (outdated: was line 42)`.

   The same, as JSON, with the ids of comments and reviews, and each review's author and state
   (draft, pending, submitted or dismissed):

   ```sh
   delta --tui review show --format json
   ```

2. For each thread, find the person's comments that no later comment of yours answers. Answer each
   one. If a comment asks for a change, make it and commit it, then reply saying what you changed:

   ```sh
   delta --tui review reply <thread-id> --author claude <<'EOF'
   🤖 Done in the latest commit: the lock is now released before returning.
   EOF
   ```

   If you disagree, reply saying why, and don't make the change.

3. To delete a comment of yours that is still a draft, find its id in
   `delta --tui review show --format json`, and:

   ```sh
   delta --tui review delete <comment-id>
   ```

   A thread's first comment can't be deleted while the thread has replies: delete the replies
   first. Delete only your own comments.

   To edit a comment of yours that is still a draft, with its new text on stdin:

   ```sh
   delta --tui review edit <comment-id> <<'EOF'
   🤖 This returns before the lock is released, on the error path.
   EOF
   ```

4. To resolve a thread: [NOT YET BUILT: resolving threads.] Leave resolving to the person.

5. When the branch has a GitHub PR, first copy its reviews into the local PR:

   ```sh
   delta --tui review fetch
   ```

   Then `delta --tui review show` prints them with the local ones, and your replies go into your
   draft review. The person adopts the ones they want into their own draft review, and posts it
   to GitHub. Fetch again to see changes made on GitHub. Don't edit or delete comments in the
   copies of reviews on GitHub: those that can be changed are the person's, and are changed on
   GitHub.
