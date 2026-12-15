---
name: delta-notion
description: Work on a Notion page as a local Markdown file in a git repo, review it with delta, add d2 diagrams to it, and push it back to Notion. Use when the person pulls a Notion doc into a repo to edit or review it, asks for diagrams in such a file, or asks to push it to Notion.
---

# Notion pages as local Markdown

The page is a Markdown file committed in a git repo, so edits and diagrams are reviewable with
delta and recoverable from git. The tools are in `~/bin`; run `<tool> -h` for their options.

## Pull and push

- `notion-pull <url> <dir>/<name>.md` writes the page to the file, with its URL as `notion-url`
  in the frontmatter, and the page's images to `<dir>/<name>/`. Later, `notion-pull <file>`
  refreshes it. It overwrites the file, so commit local edits first and diff afterwards.
- `notion-push <file>` replaces the whole content of the page with the file. Pull first, or
  check with `notion-fetch` that nobody has edited the page since your pull; otherwise their
  edits are lost.
- Push only files written by `notion-pull`. Plain `notion-fetch` appends the page's comments as a
  `## Comments` section, which `notion-push` would turn into page content.
- `<details><summary><h2>T</h2></summary> … </details>` becomes a toggle heading, and a plain
  `<summary>T</summary>` a toggle.

## Comments and review

- `notion-pull <file> --comments` imports the page's Notion comments into delta tui's threads on
  the file, anchored by the text they quote. `notion-review <url>` opens a page in delta tui
  with its comments.
- Read and answer threads as the delta skill describes.

## Diagrams

Write diagrams in d2, following the d2 skill. Render each one with
`~/src/devenv/tools/python/d2-render --png < x.d2 > x.png`, look at the image, and save it as
`<dir>/<name>/diagram-N.png`. In the file, put the image, and under it the d2 source in a folded
toggle:

~~~markdown
![](notif/diagram-1.png)

<details><summary>d2 source</summary>

```d2
…
```

</details>
~~~

Push without `--render-d2`. `notion-push` uploads the local image, and the toggle keeps the
source as a code block. With `--render-d2` it would replace every ```` ```d2 ```` block with
a rendered image, including the source inside the toggles.

## Known problems

- `notion-pull` does not download images that `notion-push` uploaded (seen 2026-12-15). Their
  links still point into the export's directory (`Page%20Title/diagram-1.png`), and
  `<dir>/<name>/` stays empty. Keep the PNGs in git and restore the links after a pull.
- According to `notion-fetch`'s docs, it exports a plain toggle as a list item, so a pulled file
  loses the `<details>` around each d2 source. Restore them from git after a pull.
