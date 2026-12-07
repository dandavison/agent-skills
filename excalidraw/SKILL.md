---
name: excalidraw
description: >-
  Create, check, render and upload Excalidraw drawings, and convert d2 diagrams into Excalidraw
  scenes. Use when the user asks for an Excalidraw version of a diagram, to read or edit a scene
  in their Excalidraw+ workspace, or to upload a drawing to it.
---

# Excalidraw

Two tools:

- `excalidraw`: the Excalidraw CLI (`excalidraw --help`, and `--help` on each command).
- `d2-tala-to-excalidraw`: converts a d2 file into an Excalidraw scene, keeping TALA's layout
  (`~/src/devenv/tools/python/d2-tala-to-excalidraw`, linked into `~/bin`).

## The Excalidraw CLI

Commands that need no account:

- `excalidraw render f.excalidraw --out f.png`: render a scene. Always render and look at a
  scene you have written before giving it to the user.
- `excalidraw check f.excalidraw`: report layout problems as JSON, such as cramped labels and
  arrow ends that touch a shape without being bound to it.
- `excalidraw mermaid` and `excalidraw diagram`: lay out Mermaid or a node and edge spec.

`render` and `check` start a browser. The default, `~/bin/google-chrome`, fails, so set
`EXCALIDRAW_BROWSER_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"`.

Commands for the Excalidraw+ workspace. The CLI is logged in to Dan's work workspace,
`temporal` (`5BhtDRxD0Iq`):

- `excalidraw scenes list --collection-id <id> -o table`, `excalidraw collections list -o table`.
- Dan's own collection is "Dan Davison", `HDc6clnWMl`. Upload there unless told otherwise.
- `excalidraw scenes create --name <name> --collection-id HDc6clnWMl --file f.excalidraw`.
- `excalidraw scenes content get <sceneId>` reads a scene; `content put` replaces it;
  `content patch` merges into it.
- `excalidraw scenes render <sceneId> --out f.png` renders a stored scene.
- A scene's URL is `https://app.excalidraw.com/s/5BhtDRxD0Iq/<sceneId>`, so a scene ID can be
  read from a URL of that form. WebFetch on an Excalidraw+ URL returns only the app shell.

Gotchas:

- If the content fails the server's validation, `scenes create --file` can still create the
  scene, empty. Check `excalidraw scenes get <id> | jq .metadata.totalElements`, then fix the
  file and use `scenes content put <id> --file f.excalidraw`, rather than creating a duplicate.
- The server rejects `line` elements without `startBinding`, `endBinding`, `startArrowhead`
  and `endArrowhead`; `null` values are accepted.
- Excalidraw keeps text bound to a shape 5 px from the shape's edge, and `check` calls a
  top- or bottom-aligned label that close cramped. Use free text, 12 px or more from the edge,
  grouped with the shape.

## d2 to Excalidraw

When the user wants a d2 diagram in Excalidraw, write and check the d2 first (see the d2
skill), then:

```sh
d2-tala-to-excalidraw diagram.d2                     # writes diagram.excalidraw
d2-tala-to-excalidraw diagram.d2 -o - | excalidraw scenes create --name N --collection-id HDc6clnWMl --file -
```

It renders the d2 file with `d2 --layout=tala` and reads the layout from the SVG. It redraws
the shapes and arrows in Excalidraw's hand-drawn style, binds arrows to shapes, and moves arrow
labels off their own arrow and off nearby shapes. A cylinder or image (`shape: image`) labelled
"Redis" becomes Roey's hand-drawn Redis logo. It converts rectangles (including double borders),
ovals, cylinders, that image and text; any other d2 shape type, or any other image, is an error.
d2 colors are not copied.

The converter can move an arrow label onto another arrow's label where several arrows run close
together. `excalidraw check` reports the overlap; move the text elements by hand in the
`.excalidraw` JSON, then check and render again.

Run `excalidraw check` and `excalidraw render` on the result before uploading it.
