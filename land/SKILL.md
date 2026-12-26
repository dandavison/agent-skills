---
name: land
description: |
  Coordinate concurrent feature/fix worktrees using a branch-name tree convention (`parent__child`) and land completed worktrees as single squashed commits onto their target branch.
  Use when:
  - Asked to do a task as a named child worktree (e.g. "use /land to do X as foo" or "do Y as foo__bar")
  - Asked to land completed work or look for work that can be landed for a target branch/worktree
  - Finishing work in a `parent__child` worktree (commit all work and run `wormhole project done`)
  Triggers: "land", "do X as", "land completed work", "work that can be landed", "land worktrees"
---

# land

Manage trees of concurrent wormhole worktrees and land each completed branch as a single squashed commit onto its parent branch. Working in a child worktree does not by itself mean the work should be landed: land only when the user asks.

## Naming convention

Encode the tree topology in branch names using `__` (double underscore) as the separator:

- `B` → `B__feat-a`, `B__feat-b`
- `B__feat-a` → `B__feat-a__feat-c`

Do not use `/` (git forbids both `B` and `B/child` as refs) or `--` (wormhole encodes `/` as `--` in worktree directory names). Branch names that already contain `/` work fine with `__` (e.g. `dan/refactor__feat-a`).

**Parent resolution:**
- A branch's **immediate prefix** is everything before the last `__`.
- A branch's **effective target** is the longest prefix (splitting on `__`) that exists as a local branch (`refs/heads/<prefix>`).
- Example: while `B__a` exists, `B__a__b` targets `B__a`. Once `B__a` lands into `B` and is deleted, `B__a__b` automatically targets `B` without renaming the branch or worktree.

## Doing work in a child worktree (worker workflow)

When the user asks to do task X "as `<name>`" (e.g. `use /land to do X as foo` or `use /land to do Y as foo__bar`):

1. **Resolve branch and parent** from the current branch `B=$(git branch --show-current)`:
   - If `<name>` already starts with `${B}__`, set `branch="$name"`; otherwise set `branch="${B}__${name}"`.
   - Set `parent="${branch%__*}"`.
   - Verify `parent` exists (`git show-ref --verify --quiet "refs/heads/$parent"`). If not, stop and report an error.
2. **Create the branch and worktree** using wormhole (never `git branch` / `git worktree add`):
   ```bash
   wt=$(wormhole project create --base "$parent" ":$branch")
   ```
3. **Do all work inside `$wt`:** Make all edits, run tests, and commit inside `$wt`. Do not modify files in the current worktree (`B`).
   - **Commit only the task's changes.** Before each commit, read `git -C "$wt" status --porcelain` and, after staging, `git -C "$wt" diff --cached --stat`. Stage by path (`git add <paths>`), not with `git add -A` or `git commit -a`, whenever anything else is in the worktree, such as generated files (`*.snap.new`, build output) or scratch files. Leave anything not part of the task unstaged, and report it.
4. **Finish and attempt to land:**
   - Ensure `git -C "$wt" status --porcelain` is empty (all work committed), then mark the worktree done:
     ```bash
     (cd "$wt" && wormhole project done)
     ```
   - Land only if the user asked for the work to be landed. If they did not, or said not to land it, stop here: leave `$branch` and `$wt` in place and report the branch and worktree path, so the user can decide whether to land it or open a PR from it.
   - Attempt to land `$branch` into `$B` using the landing procedure below, unless `$branch`'s longest existing prefix is not `$B` (waiting on an unlanded parent) or you are running inside `$wt`'s own tmux window.
   - If `$B`'s worktree is dirty, `cherry-pick` conflicts, the squashed commit fails the check that it contains exactly the branch's changes, or `merge --ff-only` fails, abort any in-progress cherry-pick, restore `$branch` in `$wt`, leave the worktree marked `done`, and report why it could not land.

## Landing completed work for target branch `B`

Run from `B`'s worktree (or the main repo), never from inside a child worktree that is about to be removed.

### 1. Discover ready branches

Query wormhole for tasks marked `done`:
```bash
wormhole project list --tasks --status done -o json
```

Filter `current` for tasks in `<repo>` whose branch starts with `${B}__`. Also check `git branch --list "${B}__*"` so you know which non-done branches exist (for parent resolution and reporting).

Sort ready branches by depth (fewest `__` segments first) so parents land before children.

If there are `done` descendants whose immediate prefix still exists and is NOT `done` (e.g. `B__a__b` is `done` while `B__a` is still in progress), skip them and report them at the end.

### 2. Land each ready branch `child` into `B`

Process one branch at a time. Before landing `child`, re-check its longest existing prefix: it must now equal `B`.

1. **Verify clean working trees:**
   - Check `git -C "$child_wt" status --porcelain` is empty.
   - Find `B`'s worktree via `git worktree list --porcelain`. If `B` is checked out in `$parent_wt`, check `git -C "$parent_wt" status --porcelain` is empty.
   - If either working tree is dirty, stop and report an error. Never auto-stash or discard changes.

2. **Determine fork point `base` and save `old_tip`:**
   ```bash
   old_tip=$(git -C "$child_wt" rev-parse "$child")
   imm="${child%__*}"
   if git -C "$child_wt" show-ref --verify --quiet "refs/landed/$imm"; then
     base=$(git -C "$child_wt" merge-base "refs/landed/$imm" "$child")
   else
     base=$(git -C "$child_wt" merge-base "$B" "$child")
   fi
   ```
   If `git -C "$child_wt" rev-list --count "$base..$child"` is `0`, there is nothing to land — report it and skip (or ask before removing).

3. **Draft the squashed commit message:**
   Inspect `git -C "$child_wt" log --format='%B---' "$base..$child"` and `git -C "$child_wt" diff --stat "$base..$child"`.
   Write a concise commit message (plain English; first line states what problem it solves or what changed). If there is only one commit and its message is already clear, reuse it.

4. **Build the squashed commit on top of `B`, from the child's own changes only:**
   Read `B`'s tip once, and use that commit, never the name `B`, from here to the fast-forward. If someone commits to `B` meanwhile, the fast-forward then fails, rather than the landing undoing their commit:
   ```bash
   B_tip=$(git rev-parse "$B")
   ```
   `${child}^{tree}` is the child's whole tree, not its changes: give it no parent but `$base`. On top of any other commit it undoes everything `B` gained since `base`.
   - If `$base` equals `$B_tip`:
     ```bash
     squashed=$(git -C "$child_wt" commit-tree "${child}^{tree}" -p "$B_tip" -m "$msg")
     ```
   - Otherwise (`B` has moved or an intermediate parent landed), replay the child's changes onto `$B_tip`:
     ```bash
     tmp_squash=$(git -C "$child_wt" commit-tree "${child}^{tree}" -p "$base" -m "tmp squash")
     git -C "$child_wt" checkout --detach "$B_tip"
     git -C "$child_wt" cherry-pick --no-commit "$tmp_squash"
     ```
     - If `cherry-pick` fails with **conflicts** (list with `git -C "$child_wt" diff --name-only --diff-filter=U`):
       - If straightforward, resolve in `$child_wt` keeping both sides' changes, verify with `git -C "$child_wt" diff --check` and relevant tests, then stage the resolved files by path.
       - If the conflict is non-trivial or risky, abort (`git -C "$child_wt" cherry-pick --abort && git -C "$child_wt" checkout "$child"`), skip this branch, and report the conflict to the user.
     - Commit the result in `$child_wt`:
       ```bash
       git -C "$child_wt" commit -m "$msg"
       squashed=$(git -C "$child_wt" rev-parse HEAD)
       ```

5. **Check that the squashed commit contains exactly the child's changes:**
   ```bash
   want=$(git -C "$child_wt" diff -U0 "$base" "$child" | git patch-id --stable | cut -d' ' -f1)
   got=$(git -C "$child_wt" diff -U0 "$B_tip" "$squashed" | git patch-id --stable | cut -d' ' -f1)
   ```
   - With no conflicts resolved, `want` must equal `got`. The diffs have no context lines, which `B`'s commits may have changed, and a patch id ignores line numbers, so the child's changes match wherever `B`'s commits moved them.
   - If they differ, or you resolved conflicts, compare `git diff --stat "$base" "$child"` with `git diff --stat "$B_tip" "$squashed"` and read every hunk of `git diff "$B_tip" "$squashed"` that the child's diff lacks. Each must be part of a conflict resolution you made; a hunk that reverts or changes something the child did not touch means the build went wrong.
   - If the check fails, do not fast-forward: restore `$child_wt` to `$child` (`git -C "$child_wt" checkout "$child"`), skip this branch, and report what differs.

6. **Fast-forward `B` to `$squashed`:**
   - If `B` is checked out in `$parent_wt`:
     ```bash
     git -C "$parent_wt" merge --ff-only "$squashed"
     ```
   - If `B` is not checked out in any worktree:
     ```bash
     git update-ref "refs/heads/$B" "$squashed" "$B_tip"
     ```
   Either fails if `B` has moved past `$B_tip`: then go back to step 4 with the new tip.

7. **Maintain `refs/landed/*` for descendants:**
   - If any local branches match `${child}__*`:
     ```bash
     git update-ref "refs/landed/$child" "$old_tip"
     ```

8. **Remove the landed worktree and branch:**
   ```bash
   wormhole project close --remove "<repo>:$child"
   git branch -D "$child"
   ```
   Then prune `refs/landed/$imm` if it exists and no local branches match `${imm}__*`:
   ```bash
   git update-ref -d "refs/landed/$imm"
   ```

### 3. Report summary

After processing all ready branches, report:
- Each branch landed (with the new commit SHA and subject on `B`).
- Any branches skipped (dirty working tree, conflicts, a squashed commit that failed the check, or waiting on an unlanded parent).
- Any remaining non-`done` branches under `B__*`.
