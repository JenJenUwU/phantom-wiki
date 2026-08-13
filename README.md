# Martinos Center Anthropomorphic Phantoms

This branch contains the Hugo-ready Markdown source for the MR Physics and
Instrumentation Group's phantom wiki.

The public site mounts the `content/` directory at `/phantoms/`. The original
MediaWiki extraction and migration utilities remain preserved on the archive
branch.

Small images and downloads live in the relevant Hugo page bundle. Larger
downloads are published in the `legacy-wiki-assets-v1` GitHub Release; the
checksums and provenance notes are recorded in
[`release-assets/legacy-wiki-assets-v1.md`](release-assets/legacy-wiki-assets-v1.md).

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
