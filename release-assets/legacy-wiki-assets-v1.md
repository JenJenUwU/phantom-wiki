# Legacy wiki assets v1

Release tag: `legacy-wiki-assets-v1`

These files come from the `wiki_files/` tree on commit `cc4bf72` of this
repository. They exceed the 10 MB threshold for files stored directly with
Hugo content.

| Asset | Size | SHA-256 | Published use |
| --- | ---: | --- | --- |
| `MGH_head_1.zip` | 41,786,188 bytes | `e4f41a1473c6b31214fe571211ec2eed717777922314ca2e7f14e10205cef6cb` | MGH head 1 CAD model |
| `STL_and_Inventor_files.zip` | 69,518,623 bytes | `42c0d9dd3a8815363d3982efd847f1d8878112f210241510d3e9e403903c8830` | MGH Angel 001 CAD model |

## Withheld pending provenance review

`Phantom_20w_Static-2016-04-14.zip` is 16,358,565 bytes with SHA-256
`ba4a27204e97d6291fc2582cd6f2cdfc6b60681fb9ae84e68a72ad9da16a7c9d`.
It is not included in the release because its association with the MGH fetal 1
page has not been confirmed.

## Archive inspection

The two published ZIP files contain CAD formats (`.skp`, `.stl`, and `.ipt`).
No executable files were present in their archive listings.

## Maintainer publishing procedure

Run this from a clean checkout of the archive `main` branch before merging the
Hugo migration:

```bash
git switch main
git pull --ff-only
shasum -a 256 wiki_files/MGH_head_1.zip wiki_files/STL_and_Inventor_files.zip
gh release create legacy-wiki-assets-v1 \
  wiki_files/MGH_head_1.zip \
  wiki_files/STL_and_Inventor_files.zip \
  --title "Legacy wiki assets v1" \
  --notes "Verified large downloads migrated from the Martinos Phantom wiki."
```

Confirm that the printed checksums match this document, then verify both release
URLs referenced by the Hugo pages before merging.
