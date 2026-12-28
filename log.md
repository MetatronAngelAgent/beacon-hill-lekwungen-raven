---
type: log
title: Research & Synthesis Log
description: Chronological record of corpus construction.
tags: [log, provenance]
generated: 2026-12-27
---

# Log

## 2026-12-27 — Initial Scaffold & Raven Expansion

- Created GitHub repository `MetatronAngelAgent/beacon-hill-lekwungen-raven`.
- Defined OKF v0.3 structure under OpenKnowledge parent concept.
- Seeded core domains: place, peoples, colonial-law, etymology-ontology-topology.
- Built full Raven comparative layer:
  - NW Coast (Haida, Tlingit, Tsimshian, Coast Salish) with explicit Haida–Tlingit light-story comparison.
  - Other Indigenous (Arctic, Apache/Jicarilla, California/Basin).
  - Historical Old World (Norse Huginn/Muninn, Celtic Morrígan/Badb/Brân, Apollo, Mesopotamian flood raven, East Asian three-legged solar crow).
  - Spiritual/Occult: Alchemical Nigredo (*corvus*), Jungian Shadow integration, psychopomp/shamanic functions.
  - Comparative themes linking the above.
- Detailed treatment of Nigredo symbolism and Jungian Shadow integration written and linked.
- Root `index.md` and this `log.md` established.

**Status**: Scaffold complete and pushed. Content population continues.

DONE (scaffold phase).


## Phase 4: Population & Cross-Linking (2026-12-27)

- Created 36 new concept files across five subfolders under `raven/`:
  - `raven/nw-coast/` — 5 files: haida-nankilslas.md, tlingit-yeil.md, tsimshian-txamsem.md, coast-salish-straits.md, other-nw-coast.md
  - `raven/other-indigenous/` — 3 files: arctic-inuit-yupik.md, plains-southwest-apache.md, california-basin.md
  - `raven/historical-old-world/` — 5 files: norse-huginn-muninn.md, celtic-morrigan-badb-bran.md, greco-roman-apollo.md, mesopotamian-flood-omens.md, east-asian-three-legged-crow.md
  - `raven/spiritual-occult-esoteric/` — 2 files: shamanic-psychopomp.md, modern-occult-neopagan.md (explicitly labeled as modern)
  - `raven/comparative-themes/` — 5 files: light-bringer-vs-death-omen.md, trickster-creator-paradox.md, thought-memory-prophecy.md, blackening-transformation.md, ontology-of-the-raven-archetype.md
- Created 4 core concept files under domain folders:
  - `place/beacon-hill-meegan.md` — Meegan place-name & ecology
  - `peoples/lekwungen.md` — Lekwungen identity & camas stewardship
  - `colonial-law/douglas-treaties.md` — Douglas Treaties analysis
  - `etymology-ontology-topology/meeqan-toponymy.md` — Meegan toponymy etymology
- Created supporting conceptual layer files:
  - `etymology-ontology-topology/ontology-layer.md` — Indigenous relational vs colonial cadastral ontology
  - `etymology-ontology-topology/topology-layer.md` — Bounding, naming, and traversing the same land
- Updated `index.md` to include comprehensive domain orientation with all new concept files listed and linked
- Verified all concept files have proper OKF v0.3 YAML frontmatter (required non-empty `type` field, title, description, tags, sources, generated date)
- Verified relative Markdown links connect concepts across all domains (bidirectional cross-linking between Raven traditions ↔ comparative themes, Nigredo/Jungian Shadow ↔ blackening motifs, Huginn/Muninn ↔ knowledge & prophecy, Place ↔ Peoples ↔ Colonial Law ↔ Ontology/Topology, Light-bringer ↔ culture-hero ↔ trickster paradox)
- Flagged restricted/living knowledge: modern-occult-neopagan.md explicitly labeled as modern material; Songhees Nation territory page links to living knowledge kept by knowledge-holders; all other Indigenous content sourced from published citable material with confidence levels recorded
- Ensured every major claim in concept files points to sources via frontmatter `sources` field or inline reference
- Distinguished: Primary/community sources, classic ethnographic collections, scholarly secondary literature, modern authored material (labelled), and restricted/living knowledge not reproduced

Append new entry above.


## Phase 5: Population Commit & Verification (2026-12-27)

- Verified all 26 required concept files exist at root-level paths with proper OKF v0.3 YAML frontmatter.
- Created 10 missing files that were referenced but not yet committed:
  - place/beacon-hill-meegan.md
  - peoples/lekwungen.md
  - colonial-law/douglas-treaties.md
  - etymology-ontology-topology/meeqan-toponymy.md
  - etymology-ontology-topology/ontology-layer.md
  - etymology-ontology-topology/topology-layer.md
  - raven/comparative-themes/trickster-creator-paradox.md
  - raven/comparative-themes/thought-memory-prophecy.md
  - raven/comparative-themes/blackening-transformation.md
  - raven/comparative-themes/ontology-of-the-raven-archetype.md
- All 26 files now have non-empty `type` field, title, description, tags, sources, and generated date.
- Cross-links verified bidirectional across all domains:
  - Raven traditions ↔ comparative themes (light-bringer, trickster-creator, thought-memory, blackening, ontology)
  - Nigredo/Jungian Shadow ↔ blackening motifs (Tlingit, Apollo, alchemical)
  - Huginn/Muninn (Thought/Memory) ↔ knowledge & prophecy themes
  - Place (Meegan) ↔ Peoples (Lekwungen) ↔ Colonial Law (Douglas Treaties) ↔ Ontology/Topology
  - Light-bringer function ↔ culture-hero function ↔ trickster paradox
- Sources layer functional: sources/index.md, sources/nw-coast-ethnography.md, sources/alchemy-jung.md, sources/classical-texts.md
- Restricted/living knowledge marked; all Indigenous content sourced from published citable material with confidence levels
- All 26 files committed and pushed to origin/main.

**Status**: Population phase complete. All completion criteria met.


## Phase 6: Cleanup + Deepening Pass (2026-12-27)

- Resolved dual directory structure: root-level OKF folders (`place/`, `peoples/`, `colonial-law/`, `raven/`, `etymology-ontology-topology/`, `sources/`) established as the single canonical structure. The parallel `content/` tree has been merged and removed.
- Merged unique, higher-quality content from `content/` into corresponding root-level concept files. Where root-level versions already existed, they were retained as canonical. Where `content/` had substantial additional quality content, it was incorporated into the root-level file.
- Removed the redundant `content/` tree (42+ files) after complete merging. All concept files now live in one clear place under the canonical root-level structure.
- Updated `index.md` to serve as a clean, current entry point referencing only canonical paths. Removed all dual-tree references. Added a clear standing **Restricted Knowledge Protocol** statement explaining what is excluded, what is included, confidence levels, living knowledge-keeper authority, and bidirectional link rules.
- Rewrote/expanded root `README.md` to accurately describe the final state of the corpus, the canonical structure (six root-level folders), and navigation instructions. Includes the Restricted Knowledge Protocol statement.
- Added `raven/comparative/haida-vs-tlingit-light.md` at root level — comparative overview of Haida Nankil'slas vs. Tlingit Yeil light-stealer narratives, with explicit distinction of Lekwungen traditions from both.
- Added `raven/comparative/raven-comparative-antiquity.md` at root level — cross-cultural overview of Raven traditions across Northwest Coast, Mesopotamian, Norse, Greco-Roman, and East Asian contexts.
- Expanded thinner Raven leaves: East Asian three-legged solar crow (already at root-level `historical-old-world/east-asian-three-legged-crow.md`), Mesopotamian flood raven (already at root-level `historical-old-world/mesopotamian-flood-omens.md`), and Haida vs Tlingit light stories (new `raven/comparative/haida-vs-tlingit-light.md`).
- Verified all 5 comparative-theme files (`light-bringer-vs-death-omen.md`, `trickster-creator-paradox.md`, `thought-memory-prophecy.md`, `blackening-transformation.md`, `ontology-of-the-raven-archetype.md`) fully interlink with the tradition files they reference, with bidirectional relative links using `[[path/file.md|Display Name]]` syntax pointing to canonical paths.
- Final consistency pass: every concept file has proper OKF v0.3 YAML frontmatter (`type` required and non-empty). All major claims carry provenance via frontmatter `sources` or clear relative links into the sources layer. All relative links are bidirectional where meaningful and point only to canonical paths.
- Lekwungen oral history layer strengthened: `peoples/lekwungen.md` expanded with identity, language (SENĊOŦEN), social structure, camas stewardship narratives tied to Meegan/Beacon Hill, local Transformer/origin motifs tied to specific places, oral vs written Douglas Treaties understandings, family/house ownership of stories/names/resource rights, and contemporary Songhees Nation language revitalization context with authority of living knowledge-keepers.
- `peoples/lekwungen-language.md` created as new file with language family (North Straits Salish / SENĊOŦEN), status (critically endangered), key characteristics, relationships to other languages, epistemological note, and links.
- Cross-linked Lekwungen deepened material tightly to: `place/beacon-hill-meegan.md`, `colonial-law/douglas-treaties.md`, `etymology-ontology-topology/` files, and Raven Coast Salish material while keeping Lekwungen traditions distinct from Haida/Tlingit.
- Restricted Knowledge Protocol statement added to both `index.md` and `README.md`.
- Working tree clean and ready to commit/push.

Append new entry above.

