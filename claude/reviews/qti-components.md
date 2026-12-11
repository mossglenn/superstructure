Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#aae67072-0218

# Review: qti-components (CitoLab)

qti-components (CitoLab, Stichting Cito) · as of 2026-12-01 (reviewed 2026-11-25; v2 backfill) · reviewer Claude · Light · tool type: 5. Item and assessment · basis: desk research plus published code; hands-on no; Amos's notes no · 43 sources opened (24 new) · **evidence tier: B** (docs, plans and code; independent evidence only the 1EdTech listing and registry data)

**Expected idea:** QTI item rendering as web components; QTI as an interchange format for items. · **Held?** Partly; the reusable ideas surround the rendering. · **Matches queue description?** Yes.

## 1. What's different here

1. **Session state keyed by the placement, carrying learner output only.** `qtiTest.state` (9.4.0, 12 Oct 2026) holds values per item-ref identifier, per-interaction state, outcomes and position, and deliberately excludes the answer key, declarations, the shuffle seed and anything computed. Restore matches by identifier, ignores what the test no longer has, and refuses another `version` (from code). **Extends P-38** (resume by identity, no content revision), **P-54**; confirms P-23.
2. **Literals only in the brand tier.** The theme has 36 tier-1 `--qc-*` brand knobs, the only literals. Tier 2 is derived with `calc()` or `color-mix(in oklab)`, and light and dark are one token set via `light-dark()`. A promise table assigns each kind of styling change to major, minor or patch (CONTRACT.md §8–9; host-api.md). **Extends P-07.**
3. **Editor source = QTI plus a few authoring attributes.** QTI Editor's item-body subformat puts `correct-response`, `score`, `case-sensitive` and `area-mappings` on each interaction. Export composes the response declarations and template response processing from them, then strips them. On import, Schema Gaps returns, verbatim, each element ProseMirror would silently drop, and `scoringGaps` lists scoring the editor can't represent (docs; prose-qti code). **P-117**; extends P-21, P-104.
4. **Migration notes per downstream host, read from its source.** Changelog entries link notes for four named hosts, each with Status, Members, Do and Evidence ("read, not run"). **Extends P-03, P-42.**

**Instructive failure:** `qti-test-variables`, which sums item scores into test totals, "never aggregated anything" until 9.2.0 (29 Sep 2026), fixed 17 months after certification (when it broke is unverified); weights were a no-op and `exclude-category` overwrote `include-category`. Found by comparison with Cito's .NET engine. **R-111.**

## 2. Snapshot

A GPL-3.0 Lit library that renders and scores QTI 3 items and tests in the browser, built by Cito for its own and Dutch education hosts' players.

## 3. Baseline check

Type 5.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| 10–20 interaction types | Present | 21; no drawing |
| Banks with selection | Partial | `qti-selection` honoured only from 10.0.0-next.27 (27 Nov 2026) |
| Item status workflow | Missing | |
| Metadata or tags | Partial | Item-ref `category` only |
| QTI import and export | Present | |
| *Usually missing:* typed item → objective links | Missing | |
| *Usually missing:* review bound to a revision | Missing | |
| *Usually missing:* catalog and PNP | Missing | Own roadmap: "mentioned, not registered" (30 Oct 2026) |
| *Usually missing:* AI provenance | Missing | |

**Beyond baseline:** section 1.

## 4. Facts

- **Maturity:** 459 npm versions since Nov 2022. Stable is 9.6.2 (15 Oct 2026). **10.0.0 has not gone stable**: `next` is at 10.0.0-next.36 (30 Nov). Four credited changelog contributors, one external. GitHub: 18 stars, 10 forks (possibly cached).
- **Certification:** "Cito QTI-Player" v1, QTI 3.0 Basic, active (25 Apr 2025); the listing names qti-components, no version.

## 5. Data model

From type declarations in the 10.0.0-next.36, 9.6.2 and delivery tarballs, plus changelogs.

```
Package: imsmanifest.xml → ManifestInfo {testIdentifier, testURI, items[{identifier, href, category}]}   [from code]
Test (QTI XML, rendered as custom elements)
 ComputedContext {view, identifier, title, plugins, testParts[]}  derived anew on every update, read-only   [from code]
  ComputedTestPart {identifier, navigationMode, submissionMode, sections[]}
   ComputedSection {identifier, title, visible, completed, content[section | item]}  nested as in the XML
    ComputedItem {instance ('item-3' | 'item-3#2'), identifier (item-ref), href, categories[] (space-split),
      index, sessionControl{7 attrs, inherited per attribute}, lifecycle (7 QTI states), rules{maySubmit…},
      score, maxScore, completionStatus, externalScored, comment, data{host fields, never override}}
Item variables: {identifier, type response|outcome|template|context, cardinality, baseType,
   correctResponse?, mapping?, areaMapping?, interpolationTable?, externalScored?}                         [from code]
QtiTestState v1 (persisted by the host)                                                                   [from code; documented]
  {version: 1, test{items[{identifier (instance), variables[{identifier, value, type?}],
     state{responseId: opaque}, comment?}], outcomes[]}, session{navPartId, navSectionId, navItemRefId, plugins}}
  excluded: declarations, answer key, seed (host re-supplies), view, anything computed
QTI_CONTEXT {testIdentifier, candidateIdentifier, environmentIdentifier, seed?}  host input per load     [from code]
DeliveryState v1 (@qti-components/delivery 0.x, experimental)                                             [from code]
  {seed, startedAt, current, order[instance ids], plugins, items{instance: {itemRefIdentifier, occurrence,
   lifecycle, numAttempts, completionStatus}}}  ← Command (navigate, beginAttempt, endAttempt, timeUp…)
   → Transition {state, effects[loadItem, runResponseProcessing, runOutcomeProcessing, testEnded]}
Editor item (QTI Editor, ProseMirror): qti-item-body + authoring attrs on interactions
  {response-identifier 'RESPONSE_<uuid>', correct-response, score, case-sensitive, area-mappings}
  → export composes qti-response-declaration + template response processing; attrs stripped         [documented; from code]
```

- **Identity and re-import:** answers key on the author-set item-ref identifier (not `href`), so an item edited under the same identifier gets the old answer back silently; nothing records a content revision (Claude's inference from code).
- **Versioning:** state shape versioned, with a 9.x converter (`stateFromContexts`); content isn't.
- **Categories → totals:** `qti-test-variables` filters item-refs by category and section and applies `<qti-weight>`; it works only since 9.2.0.
- **Editor copies** re-mint every identifier, keeping no lineage.

## 6. How it works

- **Authoring:** none in the library. QTI Editor (`@citolab/prose-qti`, since Jun 2026) covers nine interactions and three standard scoring templates; any other scoring "imports and exports, but is worth zero marks in the editor".
- **Delivery (new):** `@qti-components/delivery` (20 Nov 2026, 0.x) runs under Node too. Lifecycle transition table with JSON test vectors; command/effect boundary.
- **QA:** an axe gate is decided (28 Oct 2026), not built; axe fails nothing in CI.

| Mechanism | This tool's answer |
|---|---|
| Updating a delivered course (and learner progress) | State restores by identifier into whatever content is served |
| Localization and variants | `xml:lang` per stimulus and PCI; no variants |
| Identity of items and records | Author QTI identifiers; `#n` for clones |
| AI writes; review binding | None |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Persisted state (added) | Learner output only, by placement ID | Small; no answer-key leak | Silent restore into changed content | state d.ts |
| Conformance (added) | "A change towards QTI behaviour is a fix" | Converges on the spec | Behaviour shifts in minors | ROADMAP, 18 Nov 2026 |
| Design context | Untyped categories | Any QTI runner reads them | No identity or revision | loader d.ts |

## 8. Reversals and removals

Checked: both CHANGELOGs, deprecations, ROADMAP, host-api, npm licence history.

| What changed | When | Stated reason | Claude's read |
|---|---|---|---|
| **R-109:** licence MIT → GPLv3; qti-convert Apache-2.0 → GPL-3.0-only | 6.0.3, 6 Jun 2023; qti-convert 0.7.1, 23 Sep 2026 | None found | Licences tighten after adoption |
| **R-110:** names leave the `qti-` prefix: non-spec classes removed or renamed (8.0.0, 1 Sep); events renamed `cito-` (9.5.0, 14 Oct), then `qc-` (next.16, 28 Oct) | Sep–Oct 2026 | `qti-` "is reserved by 1EdTech… risks a silent collision" | Reserve an extension namespace up front; the middle step cost hosts a second rename |
| **R-111 (failure):** test totals, weights and category filters silently wrong; NULL compared as 0; `false` treated as truthy | Fixed 9.2.0 (29 Sep), 9.6.0 (14 Oct), next.14 (23 Oct) | Found against Cito's .NET engine | Certification doesn't make a runtime a scoring oracle |
| **R-112:** persistence moved from `testContext` (answer key included, could be stale) to `qtiTest.state`; old route goes in 11 | 9.4.0, 12 Oct 2026 | "never stale… no longer carries… the answer key" | Persist learner output only, versioned, with a converter |

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1c | No CSS-like styling | Tiered tokens with release promises | CONTRACT §8 |
| 7 | Exported assets not editable | Editor round-trips QTI and reports what it drops | Schema Gaps |
| 9 | Manual QA | Silent scoring bugs found only by cross-engine comparison | 9.2.0 |

Nothing notable on: 1a, 1b, 1d–1g, 2–6, 8, 10 (Nov 25 rows hold).

## 10. Distribution and standing

- **Channel:** research network (Cito) plus Dutch education hosts: CitoTestUit, Kennisnet (own npm republish, May 2026), Examenkompas, PeilingLezen. Nov 25 hypotheses stand.

## 11. What users say

Nothing found (1 Dec 2026).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pitfalls:** one runtime as scoring oracle; names in a standard's namespace.
- **Feature scope:** a QTI export check comparing per-item scores across two runtimes or the conformance suite · Later, designed for in v1 · revises the Nov 25 smoke-test lean.
- **ADR candidate:** a persisted learner-state contract: versioned, learner output only, keyed by placement ID, plus the content revision qti-components lacks · Armature and Tool.
- **Open questions:** *Objective IDs in QTI categories?* New evidence: aggregation has worked only since 29 Sep 2026, and categories have no identity. *Render QTI or delegate?* Cito is building a headless engine (0.x), and spec fixes ship in minor releases.

## 13. Gaps

- No hands-on use; silent restore into changed content is inferred from code. 10.0 is unreleased; the docs document 9.x.
- The GitHub API, ecosyste.ms package pages and npm downloads were blocked, so downloads are unknown.
- QTI Editor's repo and licence weren't read.
- Which library version the certified player runs, and why the 2023 licence changed, are unknown.

## 14. Sources

Opened 2026-12-01 (new):
- [@citolab/qti-components 10.0.0-next.36 tarball](https://registry.npmjs.org/@citolab/qti-components/-/qti-components-10.0.0-next.36.tgz): `variables`, `qti-test-state`, `session.context`, `qti.context`, `computed.types`, `qti-test`, `loader` declarations
- [qti-components CHANGELOG, main](https://raw.githubusercontent.com/Citolab/qti-components/main/packages/qti-components/CHANGELOG.md) (8.0.0–9.6.2)
- [qti-components CHANGELOG, next](https://raw.githubusercontent.com/Citolab/qti-components/next/packages/qti-components/CHANGELOG.md) (to 10.0.0-next.36)
- [QTI Theme Styling Contract (CONTRACT.md, next)](https://raw.githubusercontent.com/Citolab/qti-components/next/packages/qti-theme/CONTRACT.md)
- [Host API (plans/host-api.md, next)](https://raw.githubusercontent.com/Citolab/qti-components/next/plans/host-api.md)
- [The main roadmap (plans/ROADMAP.md, next)](https://raw.githubusercontent.com/Citolab/qti-components/next/plans/ROADMAP.md)
- [Kennisnet migration (plans/host-migration/kennisnet.md)](https://raw.githubusercontent.com/Citolab/qti-components/next/plans/host-migration/kennisnet.md)
- [Examenkompas migration (plans/host-migration/examenkompas.md)](https://raw.githubusercontent.com/Citolab/qti-components/next/plans/host-migration/examenkompas.md)
- [Repository AGENTS.md](https://raw.githubusercontent.com/Citolab/qti-components/main/AGENTS.md)
- [@qti-components/delivery 0.1.0-next.9 tarball](https://registry.npmjs.org/@qti-components/delivery/-/delivery-0.1.0-next.9.tgz) (`delivery-state`, `commands`, `item-facts`)
- npm registry metadata for `@qti-components/` [delivery](https://registry.npmjs.org/@qti-components%2Fdelivery), test, base, elements, interactions-core, theme, corrections, processing, loader, transformers
- [@citolab/qti-convert registry metadata](https://registry.npmjs.org/@citolab/qti-convert) (licence history); [@citolab/qti-convert-local-ai](https://registry.npmjs.org/@citolab/qti-convert-local-ai)
- [@citolab/prose-qti registry](https://registry.npmjs.org/@citolab/prose-qti) and [1.24.1 tarball](https://registry.npmjs.org/@citolab/prose-qti/-/prose-qti-1.24.1.tgz) (`item-roundtrip`, `item-export`, `response-processing.js`, `node-decorations`); [@citolab/prose-extensions registry](https://registry.npmjs.org/@citolab/prose-extensions)
- [QTI Item Roundtrip (QTI Editor docs)](https://qti-editor.citolab.nl/docs/packages/qti-item-roundtrip)
- [Schema Gaps (QTI Editor docs)](https://qti-editor.citolab.nl/docs/prosemirror-plugins/schema-gaps)
- [Itembody-only QTI Subformat (QTI Editor docs)](https://qti-editor.citolab.nl/docs/packages/itembody-subformat)
- [@kennisnet/qti-components registry](https://registry.npmjs.org/@kennisnet%2Fqti-components); [@abuenameh/qti-components registry](https://registry.npmjs.org/@abuenameh%2Fqti-components)
- [qti-components on awesome.ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2Fcitolab%2Fqti-components) (stale, Feb 2026)
- [@qti-components/interactions dependents (ecosyste.ms)](https://packages.ecosyste.ms/registries/npmjs.org/packages/@qti-components%2Finteractions/dependent_packages)
- [QTI 3 implementation matrix (Longsight)](https://www.longsight.com/research/qti-3-implementation-matrix/)
- [Cito Pakket van Eisen (TenderNed)](https://www.tenderned.nl/papi/tenderned-rs-tns/v2/publicaties/281544/documenten/8541116/content) (no mention of the library)

Re-opened and re-verified 2026-12-01 (first opened 2026-11-25): [npm registry metadata](https://registry.npmjs.org/@citolab/qti-components); [9.6.2 tarball](https://registry.npmjs.org/@citolab/qti-components/-/qti-components-9.6.2.tgz); [root package.json](https://raw.githubusercontent.com/Citolab/qti-components/main/package.json); [Deprecations](https://qti-components.citolab.nl/deprecations); [Test scoring and state](https://qti-components.citolab.nl/qti-test/scoring-and-state); [QTI Editor docs](https://qti-editor.citolab.nl/docs); [GitHub repository](https://github.com/Citolab/qti-components); [1EdTech certification: Cito QTI-Player](https://site.imsglobal.org/certifications/cito/cito-qti-player).

Opened 2026-11-25 (kept): [docs home](https://qti-components.citolab.nl/); [Introduction](https://qti-components.citolab.nl/getting-started/introduction/); [Interactions overview](https://qti-components.citolab.nl/interactions/overview/); [Response processing guide](https://qti-components.citolab.nl/guides/response-processing); [Package reference](https://qti-components.citolab.nl/packages); [CitoLab QTI landscape](https://qti-components.citolab.nl/qti-landscape/); [citolab/qti-convert](https://github.com/citolab/qti-convert); [CitoLab GitHub org](https://github.com/citolab); [e-assessment.com: Trifork and Cito](https://e-assessment.com/news/how-trifork-and-cito-delivered-a-new-standard-for-inclusive-digital-assessment); [Cito: Innovatieve prototypes](https://cito.nl/onderzoek-innovatie/portfolio/innovatieve-prototypes); [Longsight: how we built QTI 3 authoring](https://www.longsight.com/blog/qti3-ts/).

Failed: api.github.com (403); repos.ecosyste.ms and api.npmjs.org from the shell (proxy refused); the docs site from the shell (proxy refused; WebFetch worked); packages.ecosyste.ms page for `@citolab/qti-components` (client error); raw `next` paths for plans/item-lifecycle.md and plans/test-model.md (404). Seven web searches (1 Dec) found no practitioner discussion.
