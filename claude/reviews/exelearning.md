Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#297a7e21-d821

# Review: eXeLearning

eXeLearning (eXeLearning.net, led by Spain's Ministry of Education through Cedec-INTEF) · as of 2026-11-28 (originally reviewed 2026-11-22; backfilled to v2 2026-11-28) · reviewer: Claude · depth: Full · tool type: 1. Block/rapid authoring · basis: desk research, repository docs and code; hands-on: no; Amos's notes: no · sources opened: 59 (25 carried over, 34 new) · evidence tier: A (independent sources predate the v3/v4 rewrite).

**Expected idea:** A publicly funded open-source model to set against Adapt's volunteer model; long-running AGPL OER tool of iDevices under a hierarchical index, now with real-time collaborative editing (Yjs), a REST API and Electron offline installers. · **Held?** yes, with two corrections: xAPI was withdrawn on main, and the stale-save merge was a fix after data loss, not the original design · **Matches queue description?** yes

## 1. What's different here

- **Gradebook columns keyed by content-item ID, with hash-detected staleness.** New P-83. Moodle's `mod_exelearning` makes one column per gradable iDevice, keyed by `<odeIdeviceId>`, not position. On re-upload, a vanished iDevice is soft-deleted (grade history kept) and a returning one gets its old column back. Each row stores a SHA-1 of the iDevice's content. An edit that keeps the ID but changes the content marks the item `changed`, so the teacher can be warned that its grades are stale; grades aren't recomputed, since scoring runs in the browser. Shipped; from plugin docs (DEC-5-01, DEC-12-01). Tension (Claude's inference): the editor regenerates all page, block and iDevice IDs on every `.elpx` import, so the keys survive in-place edits but not an import round trip.
- **Official curriculum datasets stored as coded selections.** Extends P-70. The LOMLOE iDevice loads per-region JSON datasets (seven live, Galicia and Extremadura held back) and stores each chosen criterion under a composite key of dataset-minted codes (for example `ES-ESO1-BIG-CE01-CR01`), plus copied description text, a `partial` coverage flag and chosen key-competence descriptors (from code). Settled: dataset IDs plus copied text. Nothing outside the block reads them; datasets carry no version.
- **Most instructive failure: xAPI shipped, was measured end to end, and was withdrawn within two months.** R-60. Added in 4.0.2 (7 Jul 2026); Moodle's experimental second grading channel was removed on 21 Aug 2026 (DEC-122-01); upstream emission was retired on main (ADR-2302-02, proposed 3 Sep 2026). Measured, the channel only duplicated SCORM per item, and its overall was wrong: an unweighted 50 where SCORM's weighted mean of a 25/75 pair gave 25. A 23 Sep news post still announced xAPI.
- **Co-editing saves moved from overwrite to merge after data loss.** R-61; new evidence for the digest's co-editing ADR candidate. Before 4.0.6 (29 Oct 2026), an offline or outdated tab's save could overwrite others' saved changes (release notes). Now each save carries `X-Base-Version`: a current save replaces the stored Yjs snapshot, a stale one is merged into it (ADR-2615-01; the record itself was not found).

If eXeLearning disappeared, the first idea would be lost.

## 2. Snapshot

A free AGPL-3.0 OER authoring tool: a page tree of iDevice blocks, published as a website, SCORM, IMS CP, EPUB3 or `.elpx`. Users are mainly Spanish school teachers, reached through regional Moodles and, since 2026, plugins for Nextcloud, WordPress, Omeka S, Google Drive and OneDrive; current release 4.0.6 (29 Oct 2026).

## 3. Baseline check

Type 1, block/rapid authoring.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Prebuilt blocks incl. knowledge checks | Present | About 50 iDevices, 18 graded types |
| Theme plus org brand kit | Partial | Themes and project CSS; no org kit |
| SCORM 1.2/2004; xAPI; hosted link/embed | Partial | xAPI added Jul 2026, retired on main; six platform plugins embed |
| No-account review link with comments | Partial | Unlisted read-only link (4.0.6, off by default); no comments |
| Version list with restore | Missing | One snapshot; undo/redo only |
| AI draft, questions, translation | Missing | Adaptive Quiz question generation only |
| Languages as variants in one course | Missing | One `pp_lang` per project |
| Update without re-upload | Partial | Via plugins ("Save to Moodle") |
| Accessibility claim or VPAT | Partial | Universal style, toolbar; no VPAT |

Beyond the baseline: per-iDevice grade routing with staleness flags (section 1); `teacherOnly` flags on blocks and components; a project-wide pass mark inherited by every iDevice without its own (`pp_passScore`, 4.0.6).

"Usually missing" items it ships: open, editable source export (`.elpx` with DTD/XSD, plus a "download source" iDevice); partial author-time checks (a link validator per the 4.0.6 notes; a structural validator whose errors block export).

## 4. Facts

- **Maturity:** started 2007; Spanish-led since 2010. 2026 releases: 4.0.0 (30 Apr), 4.0.1 (9 Jun), 4.0.2 (7 Jul), 4.0.3 (6 Aug), 4.0.5 (16 Sep; 4.0.4 never published), 4.0.6 (29 Oct). GitHub page: 155 stars, 33 forks, 1,480 commits, 59 open PRs; identical to 22 Nov, so possibly cached.
- **Funding:** unchanged from 22 Nov; no 2026 instrument found.
- **Deployment:** Bun/Elysia/Kysely server, Electron offline build, platform plugins. 4.0.6 fixed GHSA-5p92-q7pw-7247: published default JWT secrets could forge admin tokens.
- **Output standards:** HTML5 (multi- and single-page), SCORM 1.2/2004, IMS CP, EPUB3, ELP/ELPX (REST format list). No Common Cartridge, content XLIFF or cmi5; xAPI retired on main.
- **Source format:** open ODE 2.0 `content.xml`, bundled DTD, stricter XSD in the repo; docs written for people and LLMs.

## 5. Data model

```text
Project (Yjs Y.Doc, client-authoritative; server stores one binary snapshot)   [documented]
  odeId (stable per project) · odeVersionId (docs disagree: "regenerated every export" vs "preserved on round trip")
  odeProperties: pp_* key/values — title, lang, license, keywords, customStyles, passScore,
                 passScoreEveryActivity, exportSource …  (XSD enumerates keys)          [documented]
  Page (odeNavStructure) {odePageId, odeParentPageId → Page, pageName, order,
                          properties{titlePage, visibility, description …}}         [documented; flat list]
    Block (odePagStructure) {odePageId (echo), odeBlockId, blockName, order,
                             properties{visibility, teacherOnly, cssClass …}}
      Component/iDevice (odeComponent) {odeIdeviceId, odeIdeviceTypeName,
                             htmlView (CDATA, rendered), jsonProperties (CDATA, editable state),
                             properties{visibility, teacherOnly, cssClass}}
  IDs: YYYYMMDDHHmmss + 6 random [A-Z0-9], generated by the app; all page/block/iDevice
       IDs regenerated on every import, internal exe-node: links remapped                 [documented, cites code]
  Asset: asset://<uuid>, content-addressed, IndexedDB first, peer-to-peer fill             [documented]

LOMLOE iDevice jsonProperties {lomloeDataset, lomloeSelections[ {id = type␟etapa␟nivel␟codArea␟comp␟criterio,
   codigoComp, codigoCriterio, descripcionCriterio (copied), competenciasClave[], partial} ],
   lomloeDescriptors, lomloeSummaryHtml}                                                  [from code]
DigCompEdu iDevice {digcompeduSelected[ids], dataLang, granularity, summary HTML}          [from code]
SCORM 1.2 suspend_data "exe12/1|<iDevice node id>;flags;answered;total;score;weight…"      [documented, ADR-2209-02]
SCORM export imslrm.xml: LOM-ES subset generated from pp_* fields                          [from code]
mod_exelearning grade_item {exelearningid, objectid = odeIdeviceId UNIQUE, itemnumber,
   contenthash (sha1), deleted}; attempts per item                                         [documented, plugin]
```

- **Enables:** one open, offline-validated file of source plus output; node IDs keying learner state and grade columns.
- **Prevents:** identity across import. Every import mints new IDs (pages always, blocks and iDevices "similarly"), so remixes have no lineage and re-imported projects lose the keys learner records and grade columns use (Claude's inference).
- **Relations:** parent page is the only typed reference.
- **Versioning:** none per entity; one server snapshot with `X-Document-Version`; SCORM data carries no revision. Only the Moodle plugin's per-item hash notices change.
- **Variants:** no language variants; `teacherOnly` is the only audience variant.
- **Where design context could attach:** the open key/value property lists on pages, blocks and components, or `jsonProperties`. Since IDs regenerate on import, an Armature link would have to live in a property value, not the ID (Claude's inference).

## 6. How it works

- **Authoring and design context:** direct editing in iDevice forms; reuse by copy. Framework blocks (LOMLOE, DigCompEdu, UDL) are read only by people.
- **Collaboration:** Yjs relay, presence, explicit saves; no comments, roles beyond user/admin, or history.
- **QA:** structural validator, DTD/XSD, round-trip import for generated files, link validator (vendor says, 4.0.6).
- **Output:** `mod_exelearning` grades via a SCORM 1.2 shim, per item or overall; `mod_exescorm` and `mod_exeweb` remain, with a migration page (correcting the earlier "replaces").
- **AI features:** unchanged. Decision records carry CI-enforced `ai_assistance` tool and model fields; Claude Code and ChatGPT are credited on several.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copy on import; new IDs; no link back |
| Updating a delivered course (and learner progress) | Re-upload SCORM, or save in place via plugins: grade columns sync by iDevice ID, vanished items soft-deleted, edited items flagged stale, grades not recomputed |
| Localization and variants | Interface only; one content language; datasets carry their own descriptor text |
| Identity of items and records | App-generated time+random IDs, stable in a project, regenerated on import; SCORM 1.2 state keyed by node ID since Aug 2026 |
| How AI writes reach content | External files gated by DTD/XSD and round-trip import; REST writes merge into the live document with no revision check |
| How review or sign-off binds to content | None |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Author-chosen page/block/iDevice tree | Easy start for teachers | No objective or evidence structure | content.xml docs |
| Reuse | Copy, IDs regenerated | No override rules | Remixes lose identity and lineage | ids.md |
| Source | Live Yjs document plus open file | Co-editing and an open format | IDs don't survive the file boundary | real-time.md, ids.md |
| Delivery | Package, or live through LMS plugins | Offline and in-LMS | Stale-grade handling only in Moodle | GRADEBOOK.md |
| Design context | Displayed in framework blocks, not linked | Shows curriculum compliance | Nothing checks criteria are assessed | lomloe.js |
| Co-editing | Client-authoritative CRDT, explicit save, stale saves merged | No server state; offline works | Data loss until 4.0.6; silent structural merges possible (Claude's inference) | 4.0.6 notes |
| Tracking | SCORM only, with a named consumer | Correct weighting, less surface | No LRS analytics | DEC-122-01, ADR-2302-02 |

## 8. Reversals and removals

- **xAPI added, then retired** (R-60): dates in section 1; main's tracking doc says "xAPI was retired", but whether a release has shipped without it is unverified. Stated reasons: duplicate channel, no product requirement, wrong unweighted overall, attack and maintenance surface; a future channel needs "a concrete consumer" and a statement contract. Claude's read: test a tracking format end to end against a consumer contract before shipping it; weights belong in the contract.
- **Stale saves overwrote, then merged** (R-61): 4.0.6 (29 Oct 2026). Claude's read: client-authoritative saves need a base-version check from day one.
- **Positional SCORM state replaced by node-ID state** (ADR-2209-02, 4 Aug 2026; the 4.0.5 SCORM 1.2 rewrite): old records used a "positional index on the page" that "changes when the page is edited". Extends R-18.
- **R-06 corrected:** LOM was not dropped outright. SCORM exports still write a LOM-ES `imslrm.xml` generated from title, language, description, author, license and dates (from code). Authored metadata went: no educational or classification fields remain. The 2.x Objectives, Preknowledge and Reflection iDevices import as plain `text` (import docs). Common Cartridge and content XLIFF are not in the v4 export list.
- **Smaller:** Moodle's "both" grade mode removed to avoid double counting (DEC-0-08, revised 29 May 2026). Undated, from code: a LOMLOE migration strips `coverage`, `notes` and `linkedSaberes` from saved selections; whether they ever shipped is unverified, so no card.

Checked: releases 4.0.0–4.0.6, news, UPGRADE.md, eXe and mod_exelearning decision records.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | One snapshot, no history; unzipped mode suits git | real-time.md |
| 2 | No single editable format | `.elpx` holds the whole project plus its rendered site | ELPX docs |
| 5 | Collaboration duplicates files | Live co-editing; stale saves merged since 4.0.6 | 4.0.6 notes |
| 8 | Objectives unused | Curriculum criteria stored as coded data in blocks, read by nothing | lomloe.js |
| 9 | QA manual, restarts | Grade staleness flagged per item on republish (Moodle only) | GRADEBOOK.md |

Nothing new since 22 Nov on: 1b–1g, 3, 4, 6, 7 (still strong: exports carry source), 10.

## 10. Distribution and standing

- **Channel:** public mandate or funders, plus embedding in other products (six platform plugins, each bundling the editor).
- **Why niche outside Spain:** unchanged (mandate, not market); the plugins widen hosts, not jurisdictions (Claude's inference).

## 11. What users say

No new practitioner sources since 22 Nov; independent evidence predates v3 (Opensource.com 2018, Top Tools, UNLP 2017).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** new P-83; extends P-70, P-39, P-38, P-23, P-07, R-18, R-06; confirms P-29, P-30; reversals R-60, R-61.
- **Pitfalls to avoid:** regenerating item IDs on import while learner records key on them; a tracking channel without a consumer and statement contract; client-authoritative saves without a base-version check; framework selections stored without a dataset version.
- **Feature scope candidate:** per-item evidence keyed by stable item ID, with a per-item content hash and a "results may be stale" flag on republish · Later, designed for in v1 · cheap once IDs are stable (Claude's lean, from eXeLearning backfill).
- **ADR candidates:** evidence for "Co-editing persistence model" (merge arrived in 4.0.6, after overwrites) and "Saved-state format keyed by stable IDs" (ADR-2209-02; import regeneration undermines it) (from eXeLearning backfill).
- **Open questions:**
  - New: on import or remix, preserve item IDs (keeping learner and grade keys) or regenerate them (avoiding collisions), and how is lineage recorded? Options: (a) always regenerate, as eXe does; (b) preserve when the project ID matches; (c) mint new IDs and record `derivedFrom` per item. Claude's lean: (b) plus (c) (from eXeLearning backfill).
  - Evidence for "What does it output?": a mature OER tool retired xAPI for lack of a consumer and kept SCORM 1.2 as its only channel.

## 13. Gaps

- No hands-on use: co-editing, structural merges, a 4.0.6 "autosave indicator" and the link validator are unverified.
- ADR-2615-01 not found (directory listings blocked, slug unknown); its content comes from real-time.md and the 4.0.6 notes.
- Whether Moodle's "Edit with eXeLearning" re-imports the package (regenerating IDs and orphaning grade columns) is unverified; a two-save test in Moodle Playground would settle it.
- Unverified: xAPI removal in a release; 2026 funding; contributor counts and last commit (GitHub API blocked; page counts possibly cached); whether LOMLOE `coverage`/`linkedSaberes` shipped. The docs contradict themselves on `odeVersionId`.

## 14. Sources

New, accessed 2026-11-28:
- [README.md](https://raw.githubusercontent.com/exelearning/exelearning/main/README.md), [package.json](https://raw.githubusercontent.com/exelearning/exelearning/main/package.json), [mkdocs.yml](https://raw.githubusercontent.com/exelearning/exelearning/main/mkdocs.yml), [UPGRADE.md](https://raw.githubusercontent.com/exelearning/exelearning/main/UPGRADE.md)
- ELPX docs (raw): [ids.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/ids.md), [content-xml.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/content-xml.md), [metadata.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/metadata.md), [validation.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/validation.md), [tracking-emission.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/tracking-emission.md), [import-pipeline.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/import-pipeline.md), [export-pipeline.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/export-pipeline.md), [idevices/catalog.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/idevices/catalog.md), [idevices/config-xml.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/idevices/config-xml.md), [ai-generation.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/elpx-format/ai-generation.md)
- Development docs (raw): [real-time.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/development/real-time.md), [rest-api.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/development/rest-api.md), [architecture.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/architecture.md), [plugins/index.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/plugins/index.md), [plugins/moodle.md](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/plugins/moodle.md)
- Decision records (raw): [ADR README](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/architecture/adr/README.md), [migration map](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/architecture/migration-map.md), [ADR-2302-02 xAPI retirement](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/architecture/adr/ADR-2302-02-xapi-retirement.md), [ADR-2209-02 SCORM 1.2 activity registry](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/architecture/adr/ADR-2209-02-scorm12-activity-completion-registry.md), [ADR-2184-01 no generic open-response iDevice](https://raw.githubusercontent.com/exelearning/exelearning/main/doc/architecture/adr/ADR-2184-01-no-generic-open-response-assessment-idevice.md)
- Code (raw): [lomloe config.xml](https://raw.githubusercontent.com/exelearning/exelearning/main/public/files/perm/idevices/base/lomloe/config.xml), [lomloe edition JS](https://raw.githubusercontent.com/exelearning/exelearning/main/public/files/perm/idevices/base/lomloe/edition/lomloe.js), [lomloe export JS](https://raw.githubusercontent.com/exelearning/exelearning/main/public/files/perm/idevices/base/lomloe/export/lomloe.js), [lomloe-ES.json dataset](https://raw.githubusercontent.com/exelearning/exelearning/main/public/files/perm/idevices/base/lomloe/data/lomloe-ES.json), [digcompedu edition JS](https://raw.githubusercontent.com/exelearning/exelearning/main/public/files/perm/idevices/base/digcompedu/edition/digcompedu.js), [Scorm12Exporter.ts](https://raw.githubusercontent.com/exelearning/exelearning/main/src/shared/export/exporters/Scorm12Exporter.ts), [LomMetadata.ts](https://raw.githubusercontent.com/exelearning/exelearning/main/src/shared/export/generators/LomMetadata.ts)
- Moodle plugin (raw): [mod_exelearning README](https://raw.githubusercontent.com/exelearning/moodle-mod_exelearning/main/README.md), [version.php](https://raw.githubusercontent.com/exelearning/moodle-mod_exelearning/main/version.php), [GRADEBOOK.md](https://raw.githubusercontent.com/exelearning/moodle-mod_exelearning/main/docs/GRADEBOOK.md), [DEC-122-01 xAPI channel removal](https://raw.githubusercontent.com/exelearning/moodle-mod_exelearning/main/research/decisiones/adr/DEC-122-01-retirada-canal-ingesta-xapi.md)
- [GitHub releases](https://github.com/exelearning/exelearning/releases); [v4.0.6 release](https://github.com/exelearning/exelearning/releases/tag/v4.0.6)
- [exelearning.net home (news list)](https://exelearning.net); [News (EN)](https://exelearning.net/en/category/news/)

Carried over from 2026-11-22 (eight re-opened 2026-11-28: GitHub repo page, 4.0.0 Beta 1 post, "avanza con paso firme" post, real-time, REST API, architecture, ELPX metadata and catalog docs):
- [exelearning/exelearning (GitHub)](https://github.com/exelearning/exelearning) · [eXeLearning home](https://exelearning.net) · [El proyecto eXeLearning](https://exelearning.net/el-proyecto-exelearning/) · [3.0 Beta 1](https://exelearning.net/en/1-2/) · [4.0.0 Beta 1](https://exelearning.net/exelearning-4-0-0-beta-1-un-salto-hacia-el-futuro-con-rendimiento-y-nuevas-funcionalidades/) · [4.0.0 stable](https://exelearning.net/exelearning-publica-la-version-estable-4-0-0-y-culmina-la-estabilizacion-de-la-serie-4-x/) · [4.0.1](https://exelearning.net/exelearning-publica-la-version-4-0-1-con-nuevos-idevices-mejoras-en-la-edicion-de-contenidos-y-avances-en-accesibilidad/) · [avanza con paso firme (4.0.2–4.0.5)](https://exelearning.net/exelearning-avanza-con-paso-firme-catalogo-de-iconos-editor-de-formulas-renovado-y-numerosas-correcciones/) · [Real-time collaboration](https://exelearning.github.io/exelearning/development/real-time) · [Architecture](https://exelearning.github.io/exelearning/architecture/) · [REST API](https://exelearning.github.io/exelearning/development/rest-api/) · [ELPX overview](https://exelearning.github.io/exelearning/elpx-format/) · [Export pipeline](https://exelearning.github.io/exelearning/elpx-format/export-pipeline/) · [Metadata](https://exelearning.github.io/exelearning/elpx-format/metadata/) · [iDevice catalog](https://exelearning.github.io/exelearning/elpx-format/idevices/catalog/) · [AI generation rules](https://exelearning.github.io/exelearning/elpx-format/ai-generation/) · [llms.txt](https://exelearning.github.io/exelearning/llms.txt) · [mod_exelearning fork](https://github.com/3iPunt/mod_exelearning) · [BOE-A-2021-5840](https://www.boe.es/boe/dias/2021/04/13/pdfs/BOE-A-2021-5840.pdf) · [Protocolo general (CEP Tenerife Sur, 2025)](https://www3.gobiernodecanarias.org/medusa/edublog/cprofestenerifesur/2025/05/22/protocolo-general-de-actuacion-para-la-difusion-fomento-y-desarrollo-evolutivo-de-la-aplicacion-exelearning-en-el-ambito-educativo/) · [Wikipedia](https://en.wikipedia.org/wiki/EXeLearning) · [Opensource.com 2018](https://opensource.com/article/18/5/exelearning) · [Top Tools for Learning](https://toptools4learning.com/exe/) · [INTEF Observatorio article](https://intef.es/wp-content/uploads/2018/08/Art%C3%ADculo-Observatorio-eXe_interactivo2.pdf) · [UNLP paper](https://sedici.unlp.edu.ar/bitstream/handle/10915/81178/Documento_completo.pdf-PDFA.pdf?sequence=1)

Failed or irrelevant: GitHub tree listing of `doc/architecture/adr` (robots), data.jsdelivr.com listing (proxy 403), BOE PDFs by curl (blocked); two BOE PDFs opened by WebFetch were unrelated (BOE-A-2026-24261, ABIES+; BOE-A-2025-19309, AInara); ADR-2615-01 file not located; web search for it found nothing.
