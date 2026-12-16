---
name: delta-notion
description: Work on a Notion page as a local Markdown file in a git repo, review it with delta, add d2 diagrams to it, and push it back to Notion. Use when the person pulls a Notion doc into a repo to edit or review it, asks for diagrams in such a file, or asks to push it to Notion.
---

# Notion pages as local Markdown

The page is a Markdown file committed in a git repo, so edits and diagrams are reviewable with
delta and recoverable from git. The tools are in `~/bin`; run `<tool> -h` for their options.

## Pull and push

- `notion-pull <url> <dir>/<name>.md` writes the page to the file, with `notion-url`,
  `notion-updated` (the page's last edit) and `notion-pulled` (a hash of what it wrote) in the
  frontmatter, and the page's images to `<dir>/<name>/`. Later, `notion-pull <file>` refreshes
  it. It refuses to overwrite edits made since the last pull unless git has them committed, so
  commit local edits first and diff afterwards.
- `notion-push <file>` replaces the whole content of the page with the file. It refuses if the
  page has been edited or commented on in Notion since `notion-updated`: then commit, pull, merge
  and push again. After pushing it updates `notion-updated` and `notion-pulled`.
- `notion-fetch <url>` prints a page with its comments to read it; it writes no file to push.
- `<details><summary><h2>T</h2></summary> … </details>` becomes a toggle heading, and a plain
  `<summary>T</summary>` a toggle.

## Comments and review

- `notion-pull <file> --comments` imports the page's Notion comments into delta tui's threads on
  the file, anchored by the text they quote.
- `notion-review <url>` pulls a page with its comments to `.notion-review/<page-id>.md` in the
  current repository (git-ignored), and opens it in delta tui. The file can be pushed.
- Read and answer threads as the delta skill describes.

## Diagrams

Write diagrams in d2, following the d2 skill, as bare ```` ```d2 ```` blocks in the file. Render
each one with `~/src/devenv/tools/python/d2-render --png < x.d2 > x.png` and look at the image
to check it, but do not put the image in the file.

`notion-push <file>` uploads each d2 block as a rendered image followed by a "d2 source" toggle
holding the block, and `notion-pull` turns the two back into the d2 block. `notion-push` refuses
a d2 block inside a toggle.

