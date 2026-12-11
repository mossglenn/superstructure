Snapshot as of 2026-12-05. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#a4d6ef98-8586

# Review: Eedi Misconceptions Graph (in the Learning Commons Knowledge Graph)

Eedi Misconceptions Graph v1.0 (Eedi Ltd, London; redistributed by Learning Commons in its Knowledge Graph) · as of 2026-12-05 · reviewer: Claude · depth: Light · tool type: 11. Intelligent tutoring and adaptive tutor authoring (data side; also type 9, standards sub-area) · basis: desk research; hands-on: no; Amos's notes: no · 18 pages and files opened (11 searches) · evidence tier: B (Eedi's Hugging Face data card, data dictionary and loader code, the Learning Commons schema, dataset, MCP and release-notes pages, and four papers; one of the papers is independent (MIT) and none evaluates the graph itself)

**Expected idea:** Misconceptions derived from learner data (distractor tags across more than 120M answers) and linked by `hinders` to constructs, in contrast to authored misconception records (P-13, P-66). · **Held?** Partly. The misconceptions are authored: experienced educators write them as tags on distractors they also wrote (independent: Ross & Andreas, for the 2024 Kaggle set; vendor says ex-teacher authors review AI tag suggestions; the v1.0 card doesn't say who tagged). What gets derived is the link from each misconception to constructs. Its weight is the share of *taggings* per construct, not how often students choose the distractor. The "120 million answers" figure is Learning Commons' framing; the Hugging Face release gives no answer counts. · **Matches queue description?** Yes. One correction: Learning Commons' `hinders` edge leaves out the weight that Eedi's own release carries (documented absence).

## 1. What's different here

1. **A global misconception catalogue whose links to skills are computed from item tagging (New → P-139).** Each distractor is tagged with one misconception. Each question belongs to one construct (a micro-skill such as "Order fractions with the same denominators"). From these, Eedi computes misconception ↔ construct edges, weighted by `PercentageMisconceptionExistsInThisConstruct`, "the share of a misconception's taggings that fall in that construct", summing to 100 per misconception (README, data dictionary). A misconception confined to one topic gets a few heavy edges. One that spans topics gets many light ones, and the README says this "is what makes cross-topic misconceptions findable". v1.0 holds 8,117 misconceptions, 2,258 constructs and 19,294 edges. In Oppia (P-13), misconceptions are declared on one skill; in Eedi, no skill owns the record, and its place in the curriculum is an output. *If this disappeared, the idea lost is skill membership as a by-product of tagging.*
2. **AI tag suggestion that prefers the existing vocabulary (New, weak → P-140).** Eedi says (undated "approach to AI" post) that when a new question is written, AI finds semantically similar existing distractors and proposes their misconception tags. It "prioritises established misconceptions to maintain consistency". A new misconception has to pass human-defined validation rules, and authors review every suggestion. The 2024 Kaggle competition (12 Sep–12 Dec 2024) posed this retrieval task (distractor → ranked misconceptions, MAP@25); Eedi says the winners shaped its prototypes. The authoring workflow is vendor-described only (tier C).
3. **Identity is explicitly unstable, and three ID schemes coexist (Extends P-70, contrast P-52).** The v1.0 README says identifiers "and names can change between versions" and tells users to pin a release tag (`v1.0`; the loader defaults to it). The Kaggle files used misconception IDs from 0 to about 2,586, which looks like a competition-local index (Claude's inference from a third-party copy whose ~2.59k-row corpus starts at ID 0, plus the 2,587 count in Ross & Andreas). v1.0 uses platform IDs from 13,708 to 29,202. Learning Commons mints UUIDs (third group starts with 5, so probably name-based v5; Claude's inference) and keeps Eedi's ID in `publisherIdentifier`. None of the three schemes maps to another.
4. **The consumer adds a lossy bridge (Extends P-113; instructive failure).** Learning Commons documents no weight on `hinders`. Its dataset page says misconceptions are "currently reachable only through Eedi constructs", not from standards. Its MCP tool `find_misconceptions_for_standard` (28 Oct 2026) reaches them anyway, as a fallback behind Illustrative Mathematics v.360, by "approximate" text similarity, returning at most three constructs.

## 2. Snapshot
Two open CC BY 4.0 tables from Eedi's diagnostic-question platform, on Hugging Face (16 Sep 2026, updated 3 Nov) and in the Learning Commons Knowledge Graph (v1.14.0, 22 Sep 2026), for edtech and AI developers.

## 3. Baseline check (type 11)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Steps; hints and feedback | n/a / not released | Source items are 4-option MCQs |
| Skills tagged at question level | present (upstream) | Construct per question; tags themselves not released |
| Responses matched to misconception branches | present (upstream), partial in release | Distractor tags only as aggregated edges |
| Research-grade learner logs | missing here | NeurIPS 2020 release had answers but no misconception labels |
| LMS delivery | n/a | |

Split item: **stable skill identity: missing** (IDs may change between versions). Usually missing: **human-readable objectives above skills: missing** (Subject → Topic → SubTopic → Construct is a topic tree). **Learner data feeding design: partial.** The platform holds selection rates (about 4,000 responses per question on average in a 2024 paper) and misconception relationships found by an ML model and checked by teachers through surveys (Barton, 6 May 2025), but neither is in the release. Lens: depth on data model, derivation and identity; adaptivity skipped.

## 5. Data model

```
Eedi release v1.0 [from export: data card, data dictionary, csv_to_jsonl.py]
  Subject(SubjectSubjectId int, name) 1─* Topic 1─* SubTopic 1─* Construct   (strict tree; loader exits on a second parent)
  Construct(ConstructId int 1..3897, ConstructName)          -- separate ID sequence; overlaps Topic ids, so loader prefixes eedi:construct:N
  Misconception(MisconceptionId int 13708..29202, MisconceptionName 2–44 words)
  CONSTRUCT_HAS_MISCONCEPTION {percentage = share of the misconception's taggings}  Construct *─* Misconception; Σ = 100 [documented]
  NOT released [documented]: Question, Distractor, tag rows, response counts, student data
Upstream, inferred [from papers/blog]: Question(QuestionId, ConstructId, 1 correct + 3 distractors)
  Distractor -tagged→ Misconception (Kaggle set: 4,338 of 7,428 answer choices labelled, Ross & Andreas; ≈78% of the 5,571 distractors if correct answers carry none, Claude's arithmetic)
Learning Commons import [documented: schema, dataset page]
  Misconception | Construct {identifier (UUID), publisherIdentifier, description, author "Eedi", provider, license, attributionStatement, academicSubject}
  Misconception -hinders→ Construct {identifier, author, provider, license, attributionStatement}  -- no weight, no version
  Construct ≠ LearningComponent; no edge to standards; MCP bridges standard→construct by text similarity
Version: release tag v1.0 on HF [documented]; LC dataset "last updated Sep 22, 2026" while HF files changed 3 Nov [unverified diff]
```

- **Enables:** cross-topic search; a prior for which misconceptions a construct's distractors should target (Claude's inference).
- **Weight semantics:** the README calls the weight a share of taggings, and sample rows fit small integer denominators (misconception 13716: multiples of 0.699 = 100/143; 13711: multiples of 2.703 = 100/37; 13708: 16.667 and 83.333 = 1/6 and 5/6), so it counts tagged items, not answers (from export sample rows; whether the unit is distractors or questions is Claude's inference). A weight shows where *authors* placed a misconception.
- **Prevents:** following a misconception back to the distractors that evidence it, telling author coverage from learner prevalence, and keying anything durably across versions.
- **Design context hook:** the construct is the nearest objective-like record. Nothing records who tagged an edge, when, or by what method (contrast P-12).

## 6. How it works
- **Authoring model:** ex-teacher authors write questions and distractors, AI proposes tags, and authors approve (vendor says). The taxonomy grew from untagged (NeurIPS 2020: misconceptions "not labelled or linked between questions") to 2,587 labels (Kaggle 2024) and then 8,117 (v1.0).
- **Feeding back into design:** on Eedi data, AI distractors are valid but less plausible than human ones (2.68 vs 3.72; Feng et al. 2024). DiVERT writes the error first; its error descriptions rate near human ones (3.07 vs 3.23 on a 5-point overall rating). Eedi's own researchers call the labels "very general, lacking specific detail" (Mitton et al., Feb 2026).
- **Consumers:** Eedi's authoring and the Learning Commons MCP fallback; no third-party authoring tool found.
- **Mechanisms:** per-release integer IDs; AI tags proposed, then accepted; updates are a new release tag with no change log or ID map.

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Misconception scope: skill-local ↔ global | Global, links derived | Cross-topic reuse; no duplicate per skill | No must-address set per skill; membership shifts as questions are added | Data card |
| Edge basis: declared ↔ derived from tagging ↔ learner frequency | Derived from tagging | Free to compute; no author effort | Reads as prevalence but measures authoring coverage | Data dictionary (inference) |
| Vocabulary growth: open ↔ reuse-first | Reuse-first AI suggestion plus validation rules | Fewer near-duplicates | Labels become "very general"; new nuances get absorbed | Approach-to-AI post; Mitton 2026 |

## 8. Reversals and removals
None with dated evidence. Checked: Learning Commons release notes (v1.14.0–v1.17.0, MCP entries), the Hugging Face card (v1.0 only) and the Eedi blog. The untagged → free-text → taxonomy growth is a lineage note.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 6 | Review means reverse-engineering design thinking | Each distractor's tag records its design intent upstream; the tags themselves aren't released | Data dictionary |
| 8 | Objectives sit unused | Constructs act as micro-objectives that misconceptions point at; no link to standards | LC dataset page |

Nothing notable on: 1a–1g, 2–5, 7, 9, 10.

## 10. Distribution and standing
Open data (CC BY) on Hugging Face (2.1K downloads in total, 896 in the last month, as of 2026-12-05) and in philanthropy-funded infrastructure (Learning Commons/CZI). Too early to explain adoption.

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** P-139 and P-140. Extends P-13 (contrast), P-66 (contrast), P-70, P-113 and P-12 (as a gap).
- **Pitfalls:** presenting authoring coverage as learner prevalence; dropping edge weights on import; changing IDs without an ID map.
- **Feature scope:** global misconception records referenced by distractor tags, with each record's distribution across objectives computed and shown · Later, designed for in v1. AI tag suggestion that offers existing records first, with a "new misconception" path that needs a rationale · Open.
- **ADR candidates:** new evidence for "Misconception records attached to objectives or knowledge components" (scope; external-source namespace and release field) and "Provenance for derived relations" (weight method, source release).
- **Emit or consume:** per-distractor tags keyed by (source, release, ID); consuming Eedi needs a construct-to-objective mapping neither release provides.

## 13. Gaps
No hands-on use; only sample rows read. Inferred: the weight's counting unit (distractors vs questions; integer denominators confirmed in sample rows) and the Kaggle ID scheme (third-party copy). Vendor-described or unknown: Eedi's authoring tool, its validation rules, and who made the v1.0 tags. Learning Commons' JSONL wasn't opened (the missing weight is a documentation absence); whether the 3 Nov update changed IDs, or reached Learning Commons, is unknown.

## 14. Sources
All accessed 2026-12-05.
- [Learning Commons: Eedi Misconceptions Graph dataset](https://docs.learningcommons.org/knowledge-graph/datasets/learning-components/eedi-misconceptions-graph.md)
- [Learning Commons: learning components schema (Misconception, Construct, hinders)](https://docs.learningcommons.org/knowledge-graph/schemas/learning-components.md)
- [Learning Commons: MCP server](https://docs.learningcommons.org/knowledge-graph/using-knowledge-graph/mcp-server.md)
- [Learning Commons: release notes](https://docs.learningcommons.org/knowledge-graph/resources/release-notes.md)
- [Hugging Face: Eedi/Eedi-Misconceptions-Graph card and README](https://huggingface.co/datasets/Eedi/Eedi-Misconceptions-Graph)
- [Data dictionary](https://huggingface.co/datasets/Eedi/Eedi-Misconceptions-Graph/blob/main/docs/data-dictionary.md)
- [scripts/README.md](https://huggingface.co/datasets/Eedi/Eedi-Misconceptions-Graph/blob/main/scripts/README.md) and [csv_to_jsonl.py](https://huggingface.co/datasets/Eedi/Eedi-Misconceptions-Graph/blob/main/scripts/csv_to_jsonl.py)
- [Hugging Face: cdtmc/eedi-ir (Kaggle-derived retrieval set, sample rows)](https://huggingface.co/datasets/cdtmc/eedi-ir)
- [Eedi: From wrong answers to real insights (Kaggle)](https://www.eedi.com/news/from-wrong-answers-to-real-insights-how-we-used-a-kaggle-challenge-to-map-student-misconceptions)
- [Eedi: Eedi's approach to AI](https://eedi.com/research-blog/eedis-approach-to-ai)
- [Barton: What do 4 million students' responses tell us? (6 May 2025)](https://eedi.substack.com/p/what-do-4-million-students-responses)
- [Wang et al.: Diagnostic Questions, NeurIPS 2020 Education Challenge (arXiv 2007.12061)](https://arxiv.org/pdf/2007.12061v1)
- [Ross & Andreas: Learning to Make MISTAKEs (arXiv 2510.11502, Oct 2025)](https://arxiv.org/pdf/2510.11502) (independent)
- [Fernandez et al.: DiVERT (arXiv 2406.19356)](https://arxiv.org/html/2406.19356v2)
- [Feng et al.: Exploring Automated Distractor Generation (arXiv 2404.02124)](https://arxiv.org/html/2404.02124v3)
- [Mitton et al.: Misconception Diagnosis From Student-Tutor Dialogue (arXiv 2602.02414, Feb 2026)](https://arxiv.org/html/2602.02414v1)
- [GitHub: jimzijun/Eedi---Mining-Misconceptions-in-Mathematics (competition dates, metric)](https://github.com/jimzijun/Eedi---Mining-Misconceptions-in-Mathematics)
- [Rittle-Johnson et al.: Detecting Math Misconceptions (AIME-Con 2025 WIP)](https://aclanthology.org/2025.aimecon-wip.3.pdf) and [Crossley et al. (AIME-Con 2026)](https://aclanthology.org/2026.aimecon-main.33.pdf) (adjacent MAP competition; screened)

Failed fetches: git access to huggingface.co (proxy 403), so the Hugging Face commit history wasn't read.
