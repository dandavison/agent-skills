---
name: pr-review-implement-independently
description: |
  Procedure for AI agents to review a PR by first implementing the change themselves independently of the PR
---

You have been provided with a PR URL. You're going to review the PR by
first implementing the change yourself, independently of the PR. To do
this, first use the gh CLI to fetch the PR body. At this stage you
MUST NOT look at their diff. If you have seen their diff, stop.

Read the PR body in its entirety, and any linked issues. Study the
codebase prior to the PR. Now:

- Describe what the author is trying to achieve. If you are not confident about this, stop.

- If their intention is not appropriate, stop.

- Decide whether the problem is worth solving. It may already be
  solved by normal usage or an existing option, or be too rare to be
  worth the code and complexity a fix would add. If it isn't worth
  solving, don't implement anything: say why, and recommend closing
  the PR. Use pr-prior to influence your prior.

Next, implement the change yourself in a worktree on the latest main,
following all the authorship rules that you normally would. Commit.

Now, finally, study their implementation. If this is not the first
time you have seen their implementation, stop.

Our aim now is to identify the best change that we are able to that
addresses the problem that the PR is trying to address. It doesn't
matter whether any of their code persists into the final version or
not; be objective.

Is there anything they did that is better than what you did and thus worth retaining?

Now judge again whether the problem is worth solving, given how large
the smallest correct change turned out to be. A large change for a
rare problem, or a change that relies on a guess or heuristic, is
usually not worth landing; if so, recommend closing the PR.

Create a worktree containing their PR and bring it up to date with the
latest main by merging main into it (not by rebasing, so that their
branch can still be pushed to without force). Then apply commits on top
of it making it precisely equivalent to your implementation. Now, if there
is anything of their's worth retaining, apply one more commit making
those changes. Set up the worktree so that `git push contributor`
pushes to their PR branch: use `git config --worktree` (enabling
`extensions.worktreeConfig`) to set `remote.contributor.url` to their
fork and `remote.contributor.push` to `HEAD:refs/heads/<their
branch>`. Check with `git push --dry-run contributor`. Do not push.
So that `gh pr` commands find the PR from that worktree, set
`branch.<local branch>.remote` to `origin` and
`branch.<local branch>.merge` to `refs/pull/<number>/head`, and check
with `gh pr view`.

Finish with an executive summary of a few short sentences: what the
PR fixes or adds, how much it matters, how their change compares with
yours, the size of each (files and lines changed, excluding tests),
and what you kept of theirs. Mention a worktree path only in a command. End with
one recommended action, the reason for it, and the commands to carry
it out, chosen from:

- run CI on their PR as it is;
- push the PR worktree to their branch (`git push contributor`), then run CI on the PR;
- land your own commit on main instead, and close the PR;
- close the PR without landing anything.

Commands that must run in a worktree start with `wormhole open
<repo>:<branch>`, never `cd`. Don't give a merge command: I merge after
CI passes. To run CI, approve the PR's CI run that is waiting for
approval (`gh api -X POST repos/<owner>/<repo>/actions/runs/<id>/approve`,
finding the newest run with `gh run list -b <their branch> -s
action_required -L1`), then `gh pr checks <number> --watch`.

Whenever you mention a PR, in this summary or when reporting on
several reviews, write it as a link whose text is its number and
title, e.g. [#123 Fix the thing](https://github.com/<owner>/<repo>/pull/123).
Use this form every time, including in lists and tables.

If the recommendation depends on something only I can judge, say what
it is.
