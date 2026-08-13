# Phantom wiki migration report

## Scope

This migration converts all 13 extracted Markdown pages from the archived
MediaWiki structure into native Hugo page bundles. It migrates verified small
assets, rewrites internal links, and leaves large downloads under the control
of their responsible PI or project owner.

The original source remains available in the repository's archive history.
This branch's `content/` directory is the future editable source for the public
wiki.

## Completed work

- All archived images used by the pages are stored with their Hugo page bundles.
- Small verified downloads are stored with their page bundles.
- Internal links use the new Hugo routes.
- Extracted MediaWiki image markup is converted to Markdown images.
- Large CAD, model, and dataset downloads are not republished by the wiki.
  Their owners supply authoritative Dropbox, OneDrive, or equivalent
  institutional-storage links.

## Remaining review items

- External links, citations, spelling, scientific content, safety instructions,
  and visual formatting require review by the group before the site is treated
  as authoritative.
- The 16 MB `Phantom_20w_Static-2016-04-14.zip` archive is not linked by its
  extracted source page. Its contents strongly suggest an association with
  `MGH fetal 1`, but a PI must verify this before it is published as a release
  asset.
- The archived Angel 002 page linked to a download that is not present in the
  repository. The Angel 001 archive is not substituted for it.
- The MGH head 1 and Angel 001 pages are awaiting owner-managed links for their
  archived large CAD packages.

## Page status

| Source page | Published route | Known unresolved issues |
| --- | --- | --- |
| `Main_Page.md` | `/phantoms/` | Group content review pending |
| `DBS_virtual_population.md` | `/phantoms/dbs-virtual-population/` | External Dropbox downloads require validation |
| `DCA_voxels.md` | `/phantoms/dca-voxels/` | Group content review pending |
| `HS1_voxels.md` | `/phantoms/hs1-voxels/` | Group content review pending |
| `HS3_voxels.md` | `/phantoms/hs3-voxels/` | Group content review pending |
| `HS4a_voxels.md` | `/phantoms/hs4a-voxels/` | Group content review pending |
| `HS6_voxels.md` | `/phantoms/hs6-voxels/` | Group content review pending |
| `MGH_Angel_001.md` | `/phantoms/mgh-angel-001/` | PI-managed CAD link pending; group content review pending |
| `MGH_Angel_001_voxels.md` | `/phantoms/mgh-angel-001-voxels/` | Group content review pending |
| `MGH_Angel_002.md` | `/phantoms/mgh-angel-002/` | Source download absent |
| `MGH_BoMA_voxels.md` | `/phantoms/mgh-boma-voxels/` | Group content review pending |
| `MGH_fetal_1:MGH_fetal_1.md` | `/phantoms/mgh-fetal-1/` | Placeholder content; archive provenance requires verification |
| `MGH_head_1:MGH_head_1.md` | `/phantoms/mgh-head-1/` | PI-managed CAD link pending; group content review pending |

## Deferred work

1. Validate external links, scientific content, safety guidance, and permissions
   with the group.
2. Ask the responsible owners to provide current large-file links for MGH head
   1 and Angel 001.
3. Confirm whether `Phantom_20w_Static-2016-04-14.zip` belongs to MGH fetal 1
   and, if so, ask its owner to provide the authoritative external link.
4. Locate or formally retire the missing Angel 002 download.
