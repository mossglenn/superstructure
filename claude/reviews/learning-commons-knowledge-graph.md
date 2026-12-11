Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#91882d8f-1ae5

# Review: Learning Commons Knowledge Graph (academic standards, learning components, crosswalks)

Learning Commons Knowledge Graph (Learning Commons, a nonprofit backed by the Chan Zuckerberg Initiative) · as of 2026-12-01 · reviewer: Claude · depth: Light · tool type: 9. QA, evidence, standards and analytics (standards and credentials lens) · basis: desk research; hands-on: no; Amos's notes: no · 24 pages opened (8 searches) · evidence tier: B (the data model comes only from vendor docs, the schema pages, the REST reference and the GitHub README and changelog; the independent sources, two EdSurge pieces, cover governance and adoption, not the mechanism)

**Expected idea:** Crosswalks are computed and scored (Jaccard overlap of shared learning components) rather than drawn by hand; superseded framework versions keep their IDs (contrast P-65's rule-based cascades). · **Held?** Partly. Both halves are documented. But the computed crosswalk is stored as a dataset and rebuilt each release, not computed when read. The release notes show it regressing three times in 2026, and once a framework was re-issued its crosswalks stopped working until someone re-decomposed it. No edge records how the components were made or who reviewed them. · **Matches queue description?** Yes. The Knowledge Graph also has curriculum, progression, misconception and mastery datasets, and it sits beside an "Evaluators" product and "Agent Skills".

## 1. What's different here

1. **A crosswalk computed from a shared decomposition layer, with the inputs stored on the edge (New → P-113).** Every standard is broken into `LearningComponent`s ("single, well-defined skill or concept") linked by `supports`. A `hasStandardAlignment` edge from a state standard to a CCSS standard exists only if the two share at least one component. The edge carries `jaccard` (shared ÷ union) plus `sharedLCCount`, `stateLCCount` and `ccssLCCount` (documented, standards schema and common relationship properties). The score's meaning is limited to shared content: the docs say it implies no sequence, dependency or progression. The tool does not choose a cutoff. The tutorial calls 0.6 "a good starting point" for strong matches that "you can adjust", it says to read the counts for "strength and balance", and the REST endpoint takes `minJaccardScore` (documented). Every reviewed crosswalk so far is a drawn record: CASE associations dragged between frameworks, and Coursetune anchors applied as cascades (P-65). Here the relation is derived from two hand-made layers (standard → component), so nobody draws it, and its strength is a number a consumer can filter on. The cost moves upstream, into who makes the components and keeps them current. *If this tool disappeared, this is the idea that would be lost.*
2. **Hub-and-spoke, one direction only (Extends P-113; Claude's inference on the effect).** Edges always run state → CCSS, never state → state (documented). CCSS is the only framework with progressions (the Student Achievement Partners Coherence Map's `buildsTowards`/`relatesTo`) and with curriculum links, so a state standard reaches lessons only "when they have an exact Common Core equivalent" (MCP server page). The crosswalk therefore works as a projection onto one reference framework. That keeps the number of edges linear in the number of states, but a standard with no CCSS counterpart reaches nothing.
3. **Superseded frameworks keep their IDs and edges. Currency is a flag that flips on the implementation date, and content can change under the same framework ID (Extends P-50; weak contrast with P-52).** A new framework version gets new UUIDs. The old one stays with `isCurrent=false`, and "relationships preserved". Only one framework per jurisdiction and subject is current, and it becomes current on its implementation date, not its publish date (documented). There is no successor edge like CASE's `replacedBy`. The schema page also warns that "Standards content may change, even under a stable framework identifier" and tells consumers to re-read cached text after each release (documented). The warning names the framework identifier; whether item text changes under an unchanged item `caseIdentifierUUID` is not stated, so this only partly contrasts with CASE's re-key-on-meaning-change guidance (Claude's reading). Standards data is refreshed monthly from Common Good Learning Tools, and items carry `caseIdentifierUUID` and `caseIdentifierURI` referencing the 1EdTech CASE Network, which are the join keys (documented).
4. **AI checks an item's alignment one component at a time (Extends P-91).** The Math Standards Alignment evaluator (early access, first released 30 Jun 2026) takes a question plus a standard code. It returns, for each of that standard's learning components, a binary aligned or not aligned with reasoning and feedback, plus an aligned/total count. It gives no overall score. The vendor says it is "not validated for grading", that its outputs are "directional signals" needing human review, and that it was built on Claude Haiku 4.5 at temperature 0 (documented). The decomposition layer thus serves twice: it computes standard-to-standard crosswalks and it structures item-to-standard checks.

**Most instructive failure (R-101; v1.12.0, 4 Aug 2026):** A Common Good Learning Tools refresh re-issued frameworks with **new UUIDs**, and the old ones were set `isCurrent=false`. The release note says the new frameworks "are not yet aligned with" learning components and that all component → standard alignments "still reference the old standards". So the current frameworks had no components, and without components no crosswalk could be computed for them. Later releases list some re-alignments (North Carolina, Texas and Wisconsin in v1.15.0; one Arizona standard in v1.16.0); whether every re-issued framework was re-aligned is not stated. The same release accidentally dropped the `jaccard` property (restored in v1.13.1, 9 Sep). Earlier, v1.9.0 had wrongly removed the Texas–CCSS crosswalks (restored in v1.10.1, which told users to re-download), and v1.10.0 removed duplicate components that "had caused inaccurate Jaccard scores" (release notes). Claude's read: a computed relation is only as current as the layer it is computed from. The graph stores the derived edges rather than the decomposition revision behind them, and nothing flags a stale edge. Consumers learn about problems from a changelog.

## 2. Snapshot
An open K-12 data layer (JSONL downloads, a REST API in early release, an MCP server in early access) that connects U.S. state standards from all 50 states, learning components (math K–12 from Achievement Network; ELA K–2), curricula (IM v.360, OpenSciEd, partly gated) and misconception and mastery data, built for edtech developers grounding AI output. Learning Commons says more than 70 partners use it and datasets have been downloaded about 20,000 times (EdSurge, 22 Sep 2026; Learning Commons funds EdSurge).

## 3. Baseline check

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Deterministic checks with reason codes; findings as prompts | Partial | Crosswalk scores are deterministic but advisory (no verdict, cutoff left to the consumer); the evaluator is an LLM, not deterministic in principle |

Usually missing items: **stable IDs to key results on: partial.** Every entity and relation has a UUID, and standards carry CASE UUIDs, but standards content may change under a stable framework ID. **Persistent finding history: missing** (scores are recomputed per release, with no history). **Semantic conformance:** n/a (no certification program). Beyond baseline: computed crosswalks with their overlap counts on the edge (P-113); empirical mastery thresholds per component (New Meridian `MasteryThreshold`: theta at 50% and 67% correct, each with a reliability figure; schema, Nov 2026; extends P-96). Lens applied: depth on identity, relation derivation and versioning; governance in a line (section 10).

## 4. Facts
- **Maturity:** first public release 23 Sep 2025 after "nearly a year" of private beta (CZI blog). Seventeen numbered releases since, roughly monthly. The release-notes page repeats the label v1.6.0 for two different releases.
- **Output and access:** JSONL `nodes.jsonl` and `relationships.jsonl` (CSV was dropped in v1.3.0, Jan 2026); REST API (v0, `x-api-key`); MCP server at kg.mcp.learningcommons.org with six retrieval tools (read-only is Claude's inference; the page does not say) and no crosswalk tool; per-call limits documented.
- **Licence:** components, IM scope and sequence, Eedi data and others are CC BY 4.0, and the Coherence Map is CC0 (licence page). Standards and crosswalks "vary by state" and are given per row. Gated datasets are not openly licensed.

## 5. Data model

```
StandardsFramework [documented]  identifier, caseIdentifierUUID, caseIdentifierURI, jurisdiction, academicSubject,
  adoptionStatus (CGLT values, e.g. Implemented), isCurrent (one per jurisdiction+subject; flips at implementation date),
  inLanguage, license, attributionStatement, author, provider, dateCreated?, dateModified?
StandardsFrameworkItem [documented]  caseIdentifierUUID (join key), statementCode, alternateStatementCode? (TEKS etc., v1.11),
  statementType (framework label) + normalizedStatementType, gradeLevel[], jurisdiction, license...
  isCurrent: added v1.11 (Jul 2026), removed v1.12 (Aug 2026) per release notes; schema item table no longer lists it [consistent]
LearningComponent [documented]  identifier, description, academicSubject, examples[]? (May 2026), author, provider,
  license (CC BY 4.0), attributionStatement, inLanguage, dateCreated?, dateModified?
  -- no version, status, method or review field
MasteryThreshold [documented]  masteryThreshold50/67 (theta), reliability50/67, alignedItemCount, gradeLevel[] (New Meridian)
Misconception -hinders-> Construct [documented]  Eedi; not linked to standards or components ("can't yet be reached")
Relations (all with identifier, author, provider, license, source/targetEntity, source/targetEntityKey, dateCreated?, dateModified?) [documented]
  hasChild           Framework|Item -> Item (hierarchy)
  supports           LearningComponent -> Item   (author "Achievement Network & Learning Commons" in the math example)
  hasStandardAlignment  state Item -> CCSS Item only; jaccard (0,1], sharedLCCount >= 1, stateLCCount, ccssLCCount
  buildsTowards / relatesTo  CCSS Item -> CCSS Item (Coherence Map)
  hasEducationalAlignment  Course|LessonGrouping|Lesson|Activity|Assessment|Material -> Item;
                     alignmentType (teaches|assesses...), curriculumAlignmentType (building_on|addressing...)
  hasMasteryThreshold  LearningComponent|Item -> MasteryThreshold
Dataset version: in download URLs (e.g. v1.13.1 in README); not on records [from README]
```

- **Enables:** any consumer can recompute or re-threshold a crosswalk from `supports` edges alone, because the counts are on the edge and the component sets are public (Claude's inference). Joining to CASE-based systems by `caseIdentifierUUID`. Querying across framework versions, because old frameworks and their edges stay.
- **Prevents:** knowing which decomposition revision produced a score, or whether an edge is stale. Edges have no confidence, review status, method or version fields, only optional `dateCreated`/`dateModified` (common relationship properties). Contrast P-12, P-61.
- **Prevents:** following a superseded standard to its successor. There is no `replacedBy`, and the crosswalk only reaches CCSS.
- **Prevents:** state-to-state comparison except by going through CCSS, or by recomputing from components yourself (Claude's inference).
- **Doc defect:** the REST examples show `jaccard` 0.95 for counts 7/7/7 and 0.92 for 8/7/7, which the stated formula gives as 1.0 and 0.875. Probably illustrative values; unverified against real data.

## 6. How it works
- **Authoring model:** none for end users. Learning Commons curates releases, standards come from Common Good Learning Tools monthly, math components come from Achievement Network (CC BY), and ELA components are credited to Learning Commons in the docs and to "Choice-filled Lives Network" in the GitHub changelog (the sources disagree). **How components are made, and who reviews them, is undocumented on every page opened.**
- **Design context:** `hasEducationalAlignment` carries an alignment role (teaches or assesses) and a curricular stance (building_on or addressing): two typed facets on one curriculum-to-standard edge, richer than any LMS alignment reviewed (Claude's comparison).
- **AI features:** an MCP server grounds models in standards; Evaluators check generated content; Agent Skills (e.g. K-12 Lesson Plan Creation, 14 Jul 2026, co-developed with Anthropic) generate plans and score them with per-subject CSV rubrics, by LLM-as-judge or a person.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Components are shared across standards, so editing or removing one changes every crosswalk score that uses it at the next release; no notice beyond the changelog |
| Identity of items and records | UUID per entity and relation; CASE UUID as the standards key; content may change under the same framework ID |
| How AI writes reach content | Read-only MCP; no AI writes to the graph documented |
| How review or sign-off binds to content | Not documented |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Crosswalk: drawn ↔ computed | Computed from shared components, stored per release | Coverage of 30+ states without anyone drawing pairs; a graded strength | Needs a complete, current decomposition; it regressed when frameworks were re-issued | Schema; release notes v1.9–v1.16 |
| Threshold: tool-set ↔ consumer-set | Consumer, with 0.6 suggested | No false authority | Every consumer picks a different cut; there is no reviewed "equivalent" label | Tutorial; REST |
| Topology: any-to-any ↔ hub | Hub on CCSS | Edges grow linearly with states | States that diverge from CCSS are poorly served; one framework is privileged | Schema; MCP page |
| Identity on text change: re-key ↔ keep | Keep the framework ID; re-read text | Stable joins | Silent meaning drift; item-level policy not stated | Standards schema |

## 8. Reversals and removals
- **R-101. Framework re-issue left components pointing at superseded standards** (v1.12.0, 4 Aug 2026; stated: new frameworks "not yet aligned"). Lesson: re-keying the target without remapping the derived layer empties every relation computed from it.
- **R-102. `isCurrent` added to standard items (v1.11.0, 9 Jul 2026), then removed (v1.12.0, 4 Aug 2026)**, with no reason given; the schema item table no longer lists it. Lesson (Claude's read): currency belongs to the framework, and an item's currency is derived from it.
- **R-103. Derived crosswalk data regressed three times:** Texas crosswalks removed by mistake (v1.9.0, 27 May), restored with a re-download notice (v1.10.1, 2 Jul); duplicate components skewed scores (fixed in v1.10.0, 18 Jun); `jaccard` "unintentionally removed" (v1.12.0), restored (v1.13.1, 9 Sep). Lesson: with stored derived edges, a consumer can't tell a regression from a real change.
- **Removals:** the WIDA ELD 2020 dataset was folded into Language Development standards (v1.17.0, 10 Nov 2026); Montana cultural-context components were removed from CCSS and other states (v1.15.0, no reason given); flat CSV was replaced by JSONL (v1.3.0).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 3 | SMEs can't see alignment | Per-component evaluator output lists which components a question hits and which it misses, a readable form of "partial alignment" | Evaluator docs |
| 8 | Objectives sit unused in spreadsheets | Standards and components are joinable records with open licences, read by AI through MCP | Schema; licence |
| 10 | Syllabus drifts from activities | `hasEducationalAlignment` with teaches/assesses and building_on/addressing on curriculum entities | Standards schema |

Nothing notable on: 1a–1g, 2, 4–7, 9.

## 10. Distribution and standing
- **Channel:** philanthropy-funded open infrastructure (free tier, CC BY datasets, gated publisher data), embedded in partners (Canva Education, MagicSchool, TalkingPoints and others; EdSurge, Sep 2026).
- **Governance (independent):** in EdSurge (22 Sep 2026), a Birmingham City Schools technology integration facilitator says whoever controls the graphs and evaluators "holds a massive amount of sway". A consultant argues for a coalition rather than "a single corporation". An Old Dominion University researcher warns that nonprofit status doesn't remove concerns about power. No published evaluation of component or crosswalk quality was found.

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** P-113 (computed crosswalk from a shared decomposition), P-91 extended (per-component AI alignment check); extends P-50, P-96, P-49, P-12 (as a gap), P-65 (contrast); weak contrast with P-52.
- **Pitfalls:** storing derived alignments without the revision they were derived from; re-keying objectives without remapping what was derived from them; leaving the cutoff to every consumer so "aligned" means different things in different places.
- **Feature scope:** objectives decomposed (optionally) into shared components, with alignment and crosswalk *suggestions* computed from overlap and shown with their counts · Later, designed for in v1 · overlap only works if components are shared records with IDs from the start. Per-component alignment check of an item, surfaced as covered/missed components · Open.
- **ADR candidates:** evidence for "Provenance for derived relations" (record the decomposition revision on each computed edge); evidence for the CASE-import candidate (the Knowledge Graph is a second source keyed by CASE UUID).
- **Key question, answered as a lean:** Armature objectives *could* be decomposed into shared components so alignments are computed, but the Knowledge Graph shows the bill. Someone must write and maintain the components (here, a funded partner, with an undocumented method). Every component edit silently moves every score built on it. Re-keying objectives empties the derived layer. A computed score still needs a human-chosen threshold. Claude's lean: in SuperStructure, a computed overlap should propose an alignment and a person should accept it (P-97-style computed-beside-entered), with the component-set revision stored on the accepted edge so P-60/P-61-style staleness can fire.

## 13. Gaps
- No hands-on use, no API key, and no JSONL opened. Real `jaccard` values, how far the components cover each standard, and the ID format of `LearningComponent` were not verified.
- How components are authored (expert, AI-assisted, reviewed) is undocumented; ELA authorship conflicts between docs and changelog.
- Whether the v1.12.0 re-alignment finished for every re-issued framework, and whether `isCurrent` is absent from item records in the data today (docs agree it was removed), were not verified.
- Inferred: the effect of the hub topology on non-CCSS states; that consumers could recompute crosswalks from `supports` alone.

## 14. Sources
All accessed 2026-12-01.
- [Graph reference: academic standards](https://docs.learningcommons.org/knowledge-graph/graph-reference/academic-standards.md)
- [Graph reference: learning components](https://docs.learningcommons.org/knowledge-graph/graph-reference/learning-components.md)
- [Docs index (llms.txt)](https://docs.learningcommons.org/llms.txt)
- [Schema: standards](https://docs.learningcommons.org/knowledge-graph/schemas/standards.md)
- [Schema: learning components](https://docs.learningcommons.org/knowledge-graph/schemas/learning-components.md)
- [Schema: common relationship properties](https://docs.learningcommons.org/knowledge-graph/schemas/common-relationship-properties.md)
- [Core concepts](https://docs.learningcommons.org/knowledge-graph/understanding-knowledge-graph/core-concepts.md)
- [Dataset: math learning components](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/math-learning-components.md)
- [Dataset: ELA learning components](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/ela-learning-components.md)
- [Dataset: U.S. academic standards crosswalks](https://docs.learningcommons.org/knowledge-graph/datasets/standards/us-academic-standards-crosswalks.md)
- [Dataset: Math Coherence Map](https://docs.learningcommons.org/knowledge-graph/datasets/learning-progressions/math-coherence-map.md)
- [Dataset: Eedi Misconceptions Graph](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/eedi-misconceptions-graph.md)
- [Tutorial: compare Common Core and state frameworks](https://docs.learningcommons.org/knowledge-graph/getting-started/tutorials/compare-common-core-and-state-frameworks.md)
- [REST: crosswalks for a standard](https://docs.learningcommons.org/knowledge-graph/using-knowledge-graph/rest-api/standards-crosswalks/crosswalks-for-a-standard.md)
- [MCP server](https://docs.learningcommons.org/knowledge-graph/using-knowledge-graph/mcp-server.md)
- [Release notes](https://docs.learningcommons.org/knowledge-graph/resources/release-notes.md)
- [Licence](https://docs.learningcommons.org/knowledge-graph/resources/license.md)
- [Evaluator: Math Standards Alignment](https://docs.learningcommons.org/evaluators/academic-standards-evaluators/math-standards-alignment.md)
- [Agent Skill: K-12 Lesson Plan Creation](https://docs.learningcommons.org/agent-skills/skills/k12-lesson-plan-creation.md)
- [GitHub README (raw)](https://raw.githubusercontent.com/learning-commons-org/knowledge-graph/main/README.md) and [CHANGELOG (raw)](https://raw.githubusercontent.com/learning-commons-org/knowledge-graph/main/CHANGELOG.md) (latest entry v1.14.0; lags the docs)
- [Scaling proven learning practices (Learning Commons/CZI, 23 Sep 2025)](https://learningcommons.org/news/scaling-proven-learning-practices/)
- [Knowledge Graph launches new features (12 Nov 2025)](https://learningcommons.org/news/knowledge-graph-launches-new-features/)
- [Use case: expand content to new states](https://learningcommons.org/resources/cross-state-comparison/)
- [EdSurge: Learning Commons launches open platform (22 Sep 2026)](https://edsurge.com/news/learning-commons-launches-open-ai-platform-for-k-12-edtech) (independent, with a funding disclosure)
- [EdSurge: Who is building the AI foundation for K-12 classrooms? (14 Oct 2026)](https://edsurge.com/news/who-is-building-the-ai-foundation-for-k-12-classrooms)
- [Edtech Insiders: Building better educational AI (15 Oct 2025)](https://edtechinsiders.substack.com/p/building-better-educational-ai-free) (promotional)

Failed fetches: none. Not attempted: GitHub API; Achievement Network's own site.
