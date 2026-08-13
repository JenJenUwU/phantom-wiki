# Martinos Center Anthropomorphic Phantoms

This branch contains the Hugo-ready Markdown source for the MR Physics and
Instrumentation Group's phantom wiki.

The public site mounts the `content/` directory at `/phantoms/`. The original
MediaWiki extraction and migration utilities remain preserved on the archive
branch.

Small images and lightweight attachments live in the relevant Hugo page
bundle. Large CAD, model, and dataset downloads remain in storage managed by
the responsible PI or project owner, such as Dropbox or OneDrive. The wiki
links to those authoritative external files rather than republishing copies.

## Editing a page

Each page is a Hugo page bundle:

```text
content/
├── _index.md
└── mgh-angel-001/
    └── index.md
```

Edit the appropriate `index.md` file and commit directly to this repository's
default branch. The only required front matter field is `title`.

See [`migration-report.md`](migration-report.md) for the migration scope and
the remaining provenance and content-review items.
