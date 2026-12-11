Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#46261596-91fb

# Review: Alignment repos (constructive_alignment_auditor + curriculum_knowledge_graph)

Alignment repos (devissaputra/constructive_alignment_auditor and curriculum_knowledge_graph; Devis Wawan Saputra, individual research prototypes, MIT) · as of 2026-12-01 (2026-11-19 review backfilled to v2 from code) · reviewer Claude · Light, paired · tool type: 4. Design and mapping (graph also type 9) · basis: desk research and code reading, hands-on no (code not run), Amos's notes no · 46 sources opened (44 new) · **evidence tier: B** (code and project docs; independent sources cover only the auditor's method)

**Expected idea:** audits alignment of outcomes, activities and assessments with Bloom-level and lexical signals (a Lint-plugin candidate), and a typed curriculum graph with prerequisite reasoning, alignment diagnostics, provenance and expert review: the nearest open overlap with Armature's hub. · **Held?** Partly: the ideas hold, but the code shows thinner provenance and a cruder lexicon than the READMEs suggest. · **Matches queue description?** Yes.

## 1. What's different here

1. **Relation rules as allowed type pairs, checked on every write.** `RELATION_RULES` allows 13 (source type, target type) pairs over 7 relations, more than the README's seven arrows (`PART_OF` also takes Module, Assessment and Resource → Course; `ASSESSES` also Assessment → Competency). All imports go through `add_relation`, which rejects bad directions, unknown IDs, self-links and duplicate triples (code, tests). **Confirms P-12.**
2. **Provenance that defaults to certainty.** Edges store `confidence`, `source_type`, `evidence` and `reviewed_on`, but blanks become confidence 1.0 and `source_type` "manual_entry", in the API and in CSV import. No reviewer is recorded, and the (source, relation, target) triple is unique, so a second expert's conflicting claim can't be stored, though its own evaluation plan asks which claims are disputed. All 115 bundled edges share one review date, 2026-09-24 (code, data). **Extends P-12 (Limits); instructive failure.**
3. **Cognitive level compared from a verb lexicon, with the evidence shown.** The auditor maps 85 verbs to six Bloom levels, one level each, takes the highest level matched anywhere in a text, and labels activity and assessment same, below or above the outcome, or unknown. Each flag returns the matched verbs and a plain-language prompt; there is no overall score (code). **New (P-118).**
4. **Cycles accepted, reported, then block sequencing.** A cycle-closing prerequisite is accepted; `detect_prerequisite_cycles()` returns it for review and `topological_order()` raises until it is resolved (tests). **Extends P-33:** the block sits on a derived output, not the write.

**Instructive failure (auditor):** one level per verb, matched on nouns too ("test", "plan", "question", "support", "use" all set a level), and US spelling only, so "analyse", "organise" and "summarise" return unknown (Claude's inference from code; the README itself writes "programme"). Independently, across 30 published Bloom verb lists, 45.5% of 433 verbs sit at two or more levels and "relate" at all six (Stanny 2016); the auditor files "relate" under analyze only.

*If these repos disappeared:* the only reviewed per-edge provenance on alignment links, and the clearest warning of how it degrades, would go.

## 2. Snapshot

A three-text Bloom-level auditor and a typed in-memory curriculum graph with diagnostics, in standard-library Python by one author. Synthetic data, no known users.

## 3. Baseline check

Type 4.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Objective or outcome list | Present | |
| Coverage or orphan view | Partial | Computed lists and ratios; no visual |
| Export to documents or LMS | Missing | JSON only |
| *Usually missing:* mapping to frameworks | Partial | `ALIGNS_WITH` to Competency; CASE-informed, not conformant |
| *Usually missing:* live design-to-build link | Missing | |
| *Usually missing:* rationale, typed evidence | Partial | Free-text evidence and free-string `source_type` per edge |
| *Usually missing:* checks that block | Partial | Only the topological order (item 4) |
| *Usually missing:* payoff for the data-entry person | Missing | No interface |

Type 9: prompt-framed findings with codes (baseline); no finding history or stable result IDs.

## 4. Facts

- **Maturity:** 24 and 27 commits, unchanged since 2026-11-19; version 0.1.0, no releases or tags, not on PyPI; 15 and 36 unit tests, CI on Python 3.10–3.12; 0 stars (the profile shows 1 on the graph). Last commit date unverified.
- **Output and source:** graph JSON round trip plus CSV import. The auditor has no reader: `sample.csv` holds `course_id` and `module_id` that `audit()` never receives.

## 5. Data model

```
CurriculumGraph (in memory; no persistence, no delete or update)                     [from code]
 Entity {id* free string (stripped; dotted by convention, not enforced), type* ∈ 8 types,
         label (defaults to id), description?, metadata{} (CSV: every extra column)}
 Relation {source* id, relation* ∈ 7 (upper-cased), target* id,
           confidence 0–1 (default 1.0), source_type free string (default "manual_entry"),
           evidence? text, reviewed_on? YYYY-MM-DD}
   key = (source, relation, target), unique; no relation ID; no self-links
   allowed pairs: PART_OF {Course→Program, Module→Course, Assessment→Course, Resource→Course}
     TEACHES {Course|Module→Concept}  HAS_OUTCOME {Course|Module→LearningOutcome}
     ASSESSES {Assessment→LearningOutcome|Competency}  ALIGNS_WITH {LearningOutcome→Competency}
     PREREQUISITE_OF {Concept→Concept}  SUPPORTS {Resource→Concept|LearningOutcome}
 Diagnostics (computed on read)                                                       [from code]
   alignment_gaps: unassessed outcomes (Assessment→LO only), untaught concepts,
     uncovered competencies (ALIGNS_WITH only), courses without outcomes (direct HAS_OUTCOME only)
   coverage = covered ÷ total per type (None when 0); orphans = no relation of any type
   bottlenecks: in+out degree ≥ 3 for one relation; overloaded assessment: > 3 ASSESSES targets
   all_paths ≤ 100; cycles over Concept PREREQUISITE_OF; topological_order raises on a cycle
 Export {entities[], relations[]} sorted; no schema or curriculum version                [from code]

audit(outcome, activity, assessment: str) → {                                            [from code]
  {outcome|activity|assessment}_level ∈ remember…create | unknown,
  *_evidence {level: [matched verbs]}, activity|assessment_level_gap (int | None),
  *_relation same_level | below_outcome | above_outcome | unknown,
  *_overlap Jaccard of content words (25 stopwords, plural stripping; no threshold, never flags),
  review_flags ⊂ 7 codes, review_summary text}
  lexicon: BLOOM dict in code, 12–17 verbs per level, 85 total, each verb at one level; no IDs, no lexicon version
```

- **Identity:** caller-set IDs separate from labels, but no rename or delete, so "stable" means "never changed".
- **Versioning:** none (entities, edges, graph or lexicon); a stated limit.
- **No roll-up:** a course whose outcomes sit on its modules is reported as having none, and a directly assessed competency counts as uncovered (Claude's inference from code).
- **Design context:** outcomes and competencies are records the checks read; edge provenance is the nearest home for rationale.

## 6. How it works

- **Authoring:** Python calls or CSV/JSON files; no editor, no AI.
- **QA:** import stops at the first error. `CALCULATIONS.md`'s worked examples (3/4, 2/4) are hard-coded fractions; `review_examples.py` never calls the library (from code).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Not applicable; entities referenced by ID |
| Updating a delivered course | Not applicable |
| Localization and variants | None; US-English lexicon in code |
| Identity of items and records | Caller-set string IDs; edges keyed by triple; audit results unkeyed |
| How AI writes reach content | None |
| How review or sign-off binds to content | A date and source type per edge; no reviewer or revision |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed, vocabulary in code | Every edge checkable | New relation kinds need code | `RELATION_RULES` |
| Design context | Linked and checked | Gaps computed from records | Direct links only, no roll-up | `alignment_gaps` |
| Provenance (added) | Optional, defaults to certain | Easy entry | "Not recorded" reads as "certain" | `add_relation`, `from_csv` |
| Claims per edge (added) | One | Simple keys | Disagreement can't be stored | duplicate-triple rule |
| AI role | Deterministic checks | Inspectable | Verb heuristics ignore context | `audit` |

## 8. Reversals and removals

Checked READMEs, model cards and protocols; no CHANGELOG, commit history unreadable. The graph README says the "original prototype stored only concept strings and prerequisite edges"; its helpers survive as shims. Undated, so no row.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 6 | Review means reverse-engineering design thinking | Evidence note per edge, but no reviewer and blanks read as certain | `add_relation` |
| 8, 3 | Objectives unused; SMEs can't see alignment | Outcomes are nodes the gap checks read; lists only, no view | `alignment_gaps` |
| 9 | Manual QA | Deterministic gap, load, cycle and level checks | code |

Nothing notable on: 1a–1g, 2, 4, 5, 7, 10.

## 10. Distribution and standing

**Channel:** none; GitHub only, no citations. Both share one template with the author's other repos (about 50; "Review scope" banner, `CALCULATIONS.md`; two checked).

## 11. What users say

Nothing found (2026-12-01).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-118; extends P-12, P-11, P-33; contrasts P-103 (no rule ID or fingerprint on findings) and P-113 (Jaccard over shared components, not words).
- **Pitfalls:** missing provenance stored as confidence 1.0; one claim per edge; gap checks blind to containment; a lexicon in code with no locale or version.
- **ADR candidates:** refines the existing "structured provenance on relations" candidate: blank stays null, each claim is its own record with an ID and reviewer, several claims per edge · Armature.
- **Feature scope:** level-mismatch hints as a Lint rule whose lexicon is data, per locale and versioned · Later.
- **Open questions:** "how alignment findings reach designers" (new evidence): prompts are inline-ready but carry no IDs to dismiss against.

## 13. Gaps

- Commit dates, last commit and contributors unverified (GitHub commit pages robots-disallowed, API 403, ecosyste.ms refused); `notebooks/` folders not inspected.
- Code read, not run: noun matches, spelling misses and the missing roll-up are inferred.
- No users, validation study or hands-on use.

## 14. Sources

Opened 2026-12-01 (raw.githubusercontent.com, `main`), curriculum_knowledge_graph:
- [README.md](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/README.md); [core.py](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/src/curriculum_knowledge_graph/core.py); [tests/test_core.py](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/tests/test_core.py); [CALCULATIONS.md](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/CALCULATIONS.md); [docs/figure_spec.json](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/docs/figure_spec.json); [data/README.md](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/data/README.md); [data/entities.csv](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/data/entities.csv); [data/relations.csv](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/data/relations.csv); [data/sample.csv](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/data/sample.csv); [reports/model_card.md](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/reports/model_card.md); [docs/research_protocol.md](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/docs/research_protocol.md); [docs/related_work.md](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/docs/related_work.md); [docs/ethics_and_risks.md](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/docs/ethics_and_risks.md); [scripts/run_demo.py](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/scripts/run_demo.py); [scripts/review_examples.py](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/scripts/review_examples.py); [results/review_examples.json](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/results/review_examples.json); [pyproject.toml](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/pyproject.toml); [CITATION.cff](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/CITATION.cff); [requirements.txt](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/requirements.txt); [ci.yml](https://raw.githubusercontent.com/devissaputra/curriculum_knowledge_graph/main/.github/workflows/ci.yml)

constructive_alignment_auditor:
- [README.md](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/README.md); [core.py](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/src/constructive_alignment_auditor/core.py); [tests/test_core.py](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/tests/test_core.py); [CALCULATIONS.md](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/CALCULATIONS.md); [data/README.md](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/data/README.md); [data/sample.csv](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/data/sample.csv); [reports/model_card.md](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/reports/model_card.md); [docs/research_protocol.md](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/docs/research_protocol.md); [docs/related_work.md](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/docs/related_work.md); [docs/ethics_and_risks.md](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/docs/ethics_and_risks.md); [scripts/run_demo.py](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/scripts/run_demo.py); [scripts/review_examples.py](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/scripts/review_examples.py); [results/review_examples.json](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/results/review_examples.json); [pyproject.toml](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/pyproject.toml); [CITATION.cff](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/CITATION.cff); [ci.yml](https://raw.githubusercontent.com/devissaputra/constructive_alignment_auditor/main/.github/workflows/ci.yml)

Other (2026-12-01):
- [curriculum_knowledge_graph repository page](https://github.com/devissaputra/curriculum_knowledge_graph) and [constructive_alignment_auditor repository page](https://github.com/devissaputra/constructive_alignment_auditor) (both re-opened; first opened 2026-11-19)
- [devissaputra GitHub profile](https://github.com/devissaputra)
- [self_regulated_learning_copilot README](https://raw.githubusercontent.com/devissaputra/self_regulated_learning_copilot/main/README.md); [classification_calibration README](https://raw.githubusercontent.com/devissaputra/classification_calibration/main/README.md) (template check)
- [mizcausevic-dev/curriculum-knowledge-graph on awesome.ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2Fmizcausevic-dev%2Fcurriculum-knowledge-graph) (unrelated same-name repo)
- [Stanny, "Reevaluating Bloom's Taxonomy: What Measurable Verbs Can and Cannot Say about Student Learning", Education Sciences 6(4):37, 2016](https://www.mdpi.com/2227-7102/6/4/37/html) (independent)
- [University of Queensland ITaLI, "Using verbs and taxonomies in assessment design" (undated PDF)](https://itali.uq.edu.au/files/24672/Using-verbs-and-taxonomies-in-assessment-design.pdf) (independent; lists the same verbs at several levels)
- PyPI JSON for `curriculum-knowledge-graph` and `constructive-alignment-auditor` (both 404: not published)

Failed: GitHub commits pages and commits atom feed (robots-disallowed); api.github.com (403); repos.ecosyste.ms API and HTML (proxy refused; client error); github.com HTML via curl (403); CHANGELOG.md (404). Searches (6, 2026-12-01) found no citations or practitioner mentions.
