---
name: ctx
description: Work with a person's ctx context repo, the git repo of fetched files from which ctx renders an agent session's context. Use when asked what a context contains, whether it is up to date, why something is in or out, what is too big, or to change, fetch, commit, render or update it, or to start or update a session from it.
---

These instructions are the output of `ctx --agent-instructions`: run it again after updating ctx.

# Working with a ctx context repo

ctx builds the context that an agent session starts from: meeting transcripts, Slack threads,
Notion pages, issue comments, files and code, fetched into a git repo. A context is a pure
function of one commit: `ctx -C DIR render` prints it. In the commands below, DIR is the repo's
directory; a command run inside the repo can leave out `-C DIR`.

## Concepts

- **The repo.** `context.toml` at the top, then one directory per collection: one Markdown
  file per item, an `INDEX.md`, and for items processed by steps, a `raw/` directory with each
  item's raw text and each step's output but the last. `prompts/` and `scripts/` hold the
  steps' prompts and commands.
- **A collection** is a directory, such as `meetings` or `slack/design`, with one or more
  providers.
- **A provider's point of truth** is where its items exist: Trace's recordings, a Slack channel,
  Notion pages, a GitHub issue's body and comments, a local file, or files at a git revision. Each
  provider's section of `INDEX.md` names its point of truth and the command that listed it.
- **`INDEX.md`** lists every item that each provider lists, whether or not it is in the repo, with
  its key, time, `updated` time, title, status and file. A status is `fetched`, `same as PROVIDER
  ID`, `used by DIRS`, `candidate` (in an explicit collection, an item that isn't added), or a
  category and a reason: `filtered`, `before cutoff`, `excluded`, `superseded ... (by ...)` or
  `left out for size`. ctx fetch writes it, and ctx add updates the rows of what it adds.
- **Front matter.** Each fetched file starts with YAML front matter: `title`, `key`,
  `collection`, `provider`, `truth`, `id`, `link`, `time` and `updated` (at the point of truth),
  `fetched` (when its content was fetched), `command`, and for a processed file, `raw` and
  `steps` (each with its model, prompt or command, and cost).
- **`context.toml`** is data: `purpose`, `description`, `budget`, `tz`, `left_out` notes and
  `[[superseded]]` notes; each `[[collection]]` with its `[[collection.provider]]`s, their
  `[[collection.provider.keep]]` rules and `[[collection.provider.step]]`s, the collection's
  `[[collection.rule]]`s that leave items out and `[[collection.include]]`s that take them
  despite other rules; and the `[[render]]` list, the parts of the context in order, or else
  named render lists (`[[profile.NAME.render]]`) with a `default_profile`; and
  `[compression.ledger]`, a design ledger that `ctx update --compression=ledger` generates.
- **Explicit collections.** A collection with `explicit = true` fetches only the items whose keys
  its `items` lists. The others that pass the rules are candidates, which `ctx -C DIR status`
  lists; the person adds one with `ctx -C DIR add meeting 'trace:TITLE@DATE'` (or `slack` or `notion`), and `ctx -C DIR process FILE` runs its
  steps.
- **Issues.** A GitHub issue is `OWNER/NAME#N` everywhere (`issue = "OWNER/NAME#N"` on a
  `github-comments` provider). Its default directory is `issues/OWNER/NAME/N`.
  `ctx -C DIR add issue OWNER/NAME#N` adds such a collection, with its body, and a render entry
  that makes each comment a part, in the issue's order, and fetches it; it fails if the directory is in use.
- **Rules.** An item must pass every keep rule of its provider; the first it fails gives its
  status. A collection rule that matches leaves the item out, and comes before keep rules; an
  include rule comes before both. A rule matches by `key` (regex on the ID), `keys`, `title`
  (regex), `titles`, `words`, `attr` with `equals`, `after` or `updated_after`; its `category`
  is `filtered`, `before_cutoff`, `excluded`, `superseded` (with `by`) or `size`, and its
  `reason` is what `INDEX.md` says.

## Rules

- Read only what you need. Answer from `ctx -C DIR status`, `ctx -C DIR size`, `INDEX.md` and
  front matter before you open content files, and open only the ones the question is about.
- Never push a context repo, and never add a remote to it. A context repo holds private
  content: meetings, private threads and documents. Don't copy its content anywhere else.
- Add to an explicit collection only what the person asks for. If ctx add says a title is
  ambiguous, show the person the candidates it lists and ask which; never pick one.
- Report costs before LLM-heavy fetches, ctx process and `ctx -C DIR update
  --compression=ledger`. A fetch runs a collection's LLM steps for every item whose raw text or
  step settings changed: before a fetch that will do that for many items (a new step, a changed
  prompt or model, a new collection with steps), say how many items it will run on, and wait for
  the person.
- If a source fails (a command that isn't signed in, a missing file, an ambiguous match),
  stop and report the error. Don't fall back to another source, and don't edit fetched files
  to stand in for it.
- Commit each change as soon as it is done, without asking, with a message that says what
  changed. Then tell the person what the commit changed (`git -C DIR show --stat`, and the
  `INDEX.md` changes).
- Change what goes in through `context.toml`, with a reason in each rule, never by editing or
  deleting fetched files: the next fetch would undo it.

## The cycle

1. See what is new at the points of truth, without fetching content or running a step:

   ```sh
   ctx -C DIR status
   ```

2. Fetch the collections that need it (all of them, or by dir or a prefix such as `slack`).
   It prints the files it wrote, changed and removed, and the LLM steps it ran and their cost:

   ```sh
   ctx -C DIR fetch meetings slack
   ```

3. Review what changed:

   ```sh
   git -C DIR status
   git -C DIR diff --stat
   git -C DIR diff -- meetings/INDEX.md
   ```

4. Commit everything, and tell the person what changed:

   ```sh
   git -C DIR add -A && git -C DIR commit -m "Fetch 2 meetings and 3 Slack threads"
   ```

5. Start a session from the commit, or bring a running session up to it. The rendered context's
   first lines name the repo and the commit, so ctx finds a session's commit from its ID:

   ```sh
   ctx -C DIR render | pbcopy
   ctx -C DIR delta --session SESSION_ID
   ctx -C DIR delta OLD NEW
   ```

`ctx -C DIR render` refuses uncommitted changes; `ctx -C DIR render --dirty` renders the
working tree, to check an edit. It fails if the context is over budget, a part has no files, or
an `INDEX.md` lists a missing file, and warns when an `INDEX.md` disagrees with
`context.toml` because a rule changed since the collection was fetched.

## Answering common questions

- "Are the latest meetings in?": `ctx -C DIR status meetings` lists what is new or changed; the
  newest rows of `meetings/INDEX.md` say what the repo has.
- "What's the biggest thing?": `ctx -C DIR size` gives a tree of the rendered files' tokens by
  directory, largest first, against the budget; `--files` adds the files.
- "Why is X left out?": find X's row in its collection's `INDEX.md`; its status has the reason,
  which is the `reason` of a rule in `context.toml`.
- "Why is X in?": its row is `fetched` or `same as ...`, and `ctx -C DIR render --json` says
  which part takes its file.
- "Which version of X is in?": its file's front matter has `updated` and `fetched`.
- "What changed?": `git -C DIR log --stat`, and `ctx -C DIR delta OLD NEW` for what a session
  would be told.

## Making changes in context.toml

Edit `context.toml` with a reason in every rule, then fetch only the collections that the change
affects, and review. A rule written for one item matches its ID exactly, with a comment that
gives its title:

```toml
# 2030-01-22 Cy: hiring
[[collection.rule]]
keys = ["104"]
category = "excluded"
reason = "Not about the design."
```

Table placement matters in TOML: a `[[collection.rule]]` or `[[collection.include]]` belongs to
the last `[[collection]]` above it, and a `[[collection.provider.keep]]` to the last
`[[collection.provider]]` above it. Put each after the other tables of the collection or provider
it is for. Cutoffs are keep rules on `after` or `updated_after`; the render order is the order of
the `[[render]]` entries. A glob takes its files in name order, which is by day for fetched
files; `order = "time"` takes them in the order of their front matter's `time`.


