# Editing the phantom wiki

## Page structure

- Put each page in `content/<page-name>/index.md`.
- Use lowercase kebab-case for `<page-name>`.
- Use `content/_index.md` only for the `/phantoms/` landing page.
- Require only a `title` in YAML front matter.
- Do not use `draft: true`.
- Treat a published folder name as its URL; renaming it will break old links.

Example:

```markdown
---
title: MGH Angel 001
---

Page content goes here.
```

## Navigation and assets

- Navigation follows the content folder hierarchy and is alphabetical by title.
- Keep small displayed images and attachments with their page bundle.
- Do not commit large CAD, model, or dataset downloads to this branch.
- The responsible PI or project owner maintains large files in an authoritative
  Dropbox, OneDrive, or equivalent institutional location and adds that link to
  the relevant page.
- Clearly label a large download as unavailable when its owner has not supplied
  a current link. Do not copy an old archive into a new hosting location merely
  to make the link work.
- Do not publish an ambiguous archive under the nearest matching page; obtain
  confirmation from a project owner first.
- Use relative links within this wiki.
- Use root-relative routes for other group wikis, such as `/rf-lab/example/`.

Direct commits are allowed. A structurally invalid commit may fail validation;
in that case the previous successful public deployment remains live until the
content is fixed.
