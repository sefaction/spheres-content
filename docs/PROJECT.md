# Project

## Identity and intent

- Title: Additional Spheres Content.
- Stable module ID / install folder: `additional-spheres-content`.
- Purpose: provide Pathfinder 1e items, feats, and classes from the Spheres of Power Wiki with suitable images, stat changes, and conditional notes.
- Repository: https://github.com/sefaction/spheres-content (public).
- Primary source: http://spheresofpower.wikidot.com/.
- Obsidian hub: vault `Foundry-AI`, `20 - Projects/Personal/Additional Spheres Content.md`.
- Module version policy: semantic versioning; `0.1.0` is the first installable preview. Use the latest release manifest for updates.

## Compatibility

Target on 2026-09-19: Foundry VTT v13 build 351, Pathfinder 1e
system `pf1` version 11.11. Both versions were confirmed in the remote UI.
The empty module passed foundation acceptance; see [testing](TESTING.md).
`config/compatibility.json` retains a null content-compatibility profile and
`module.json` has no verified claim. Add versioned evidence validation and manifest
compatibility with the first tested PF1 content batch; shell lifecycle testing
does not establish document or mechanics compatibility.

## Distribution and licensing

Personal use first, with possible sharing. Original tooling and documentation
use MIT. Imported rules and images retain source-specific licenses. The wiki
identifies OGL 1.0a and CC BY-SA 3.0; these are not replaced with a generic
license. The descriptive pilot includes selected Open Game Content and original
generated artwork; it does not copy third-party artwork.
See [provenance](CONTENT_PROVENANCE.md).

## Remote testing

The user has an existing remote Foundry instance and authorized creating a
dedicated PF1 test world. Logical profile: `spheres-test` (Windows SMB).
World title: Additional Spheres Content Test; ID:
`additional-spheres-content-test`. Created and confirmed in Setup on 2026-09-19.
The host runs a campaign and is treated as shared. The private address belongs
only in ignored local configuration. Host/container mapping and authenticated SMB
access are verified. The deployment helper stages and retains module-only rollback
copies. Container restart requires separate authorization.

## Current batch

Build the complete descriptive catalog of wiki PF1 items, feats and base classes across publishers, with generated images. Include missing Guile skill talents; exclude existing magic/combat spheres and talents. Production priority is physical items, feats, base classes and class features, then Guile talents last. Akashic items are temporarily deferred at the user’s request on 2026-10-17; preserve existing entries and reviews without selecting further Akashic work. Archetypes are deferred. The initial four-entry pilot established the content pipeline. The current intake contains 6,788 descriptive drafts across five packs; full extraction and review remain unfinished. See SYSTEMATIC_INTAKE.md for coverage, holds and per-entity audit queues. Mechanics may be implemented entity by entity after their source meaning and exact PF1/pf1spheres interface are reviewed and pinned; broad inferred automation remains deferred. The companion framework is pf1spheres; the installed/test target is 0.9.0. No world migration is included.

Before creating equipment or artwork, inspect existing compendia for suitable
entries, descriptions, images and native behavior. Reuse reviewed entries and
create or adapt missing variants. Kits must use native PF1 containers with
usable contents and reconciled quantities, price and weight. The hunter's kit now implements this structure; see [the reuse audit](KIT_REUSE_AUDIT.md).
The user chose packaged reviewed copies, preserving attribution and permitted
core/system artwork references. Optional source modules are not new dependencies.

Artwork policy: use compact WebP illustrations, normally 256 by 256 pixels with
a 32 KiB budget, preserving readable category folders and meaningful shared icons.
Retain small compatibility PNGs for old imported paths. New bulk drafts use
explicit core placeholders until existing artwork is reviewed or art is generated.

Physical production uses frozen 100-entry inventories with coherent twenty-entry
review groups. The first batch (#15) has reviewed images for all 100 entries;
mechanics and remote acceptance remain incomplete. The next batch (#26) freezes
100 existing Ultimate-edition entries, excluding Akashic/legacy work. Its final
twenty apparatus profiles finish image review for that hundred; specialized
mechanics and broader acceptance remain incomplete. Both batches preserve stable
source identities and snapshots. The third batch (#36) freezes the next hundred
Ultimate items: eleven apparatuses, forty-seven charms and forty-two compounds.
Its first group reviews twenty charms with related native bonus profiles.
See [the physical-item review](PHYSICAL_ITEM_REVIEW.md). The full catalog, artwork
and mechanics remain unfinished.

The second third-batch group adds twenty conditional charm profiles with fourteen
native usage helpers and reviewed artwork. Forty third-batch images are reviewed;
sixty remain. Conditional effects, crafted choices and cross-item resource limits
remain explicitly manual; no broad compatibility claim is added.

The first twenty compounds in the third batch use native single-dose consumption,
explicit source tiers and reviewed existing bottle art. Sixty third-batch images
are reviewed; forty remain. Conditional target effects and temporary forms remain
manual until their specific integration is reviewed.
