Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#11f334ca-b8e4

# Review: DQ QuestionBank Core

DQ QuestionBank Core (GitHub `wzsisshadiao-crypto`; pyproject author "DQ QuestionBank Core contributors"; PyPI `dq-questionbank-core`) · as of 2026-11-30 (originally reviewed 2026-11-24; backfilled to v2 2026-11-30 from the 2026-11-24 review) · reviewer: Claude · depth: Light · tool type: 5. Item and assessment · basis: desk research and source code (raw GitHub HEAD, PyPI JSON); hands-on no; Amos's notes no · 33 sources opened (19 new; 14 carried over, 11 of them re-opened or re-run) · evidence tier: B (code and project docs only; no independent sources exist)

**Expected idea:** Local-first question bank for authoring, importing, reviewing and publishing; a comparison point for CoQui. · **Held?** Yes. Underneath, every review step is a fingerprint check, and the code uses three different hash scopes. · **Matches queue description?** Yes. "Reviewing" means accepting imported candidates and judging check findings, not SME review.

## 1. What's different here

1. **Check findings bound to the fields the rule read (New, P-103).** Since 0.10.0 (23 Aug 2026), each `QualityFinding` stores the question ID, field path, stable rule ID, ruleset version (`quality/1`) and a SHA-256 of every field the rule read. A finding stays current while those fingerprints match; a person's accept or reject binds the finding's fingerprint and raises `StaleFindingError` once it is stale. Project says "unrelated edits do not invalidate a finding" (from code). This is the idea that would be lost: it answers problem 9 one finding at a time. Limit: the public core returns judgments but doesn't store them ("revision-bound quality history" stays private).
2. **Three hash scopes in one codebase (Extends P-18, P-83).** Word blocks and import decisions hash the whole question, including id, `schema_version`, tags and metadata. Findings hash only what the rule read. Duplicate preflight hashes normalized content without `id`, `schema_version`, `source` or `metadata`, since "a re-import arrives under a new id". Claude's inference from code: a tag edit or the 1.0→1.1 migration makes every Word block and pending decision stale.
3. **Word blocks pin a revision; refresh never updates them (Extends P-40; corrects the Nov 24 review).** `refresh` re-renders only while the fingerprint matches, and the envelope accepts no policy but `stale` for a changed or missing question. A new revision arrives only by re-inserting the block: pin-and-flag, not sync.
4. **AI import as a chain of anchors (Extends P-25, P-18).** Agent work files may not carry pipeline-owned fields (`question_id`, evidence bindings). The inbox computes the manifest digest itself, anchors it at registration and re-checks it before transfer (1.1.1, 27 Aug 2026). The "independent checker thread" is guidance only.
5. **Instructive failure: meaning inside identity.** Production IDs encode subject, school, year and number (`KY_SX_SF_DLLG_2025_6`), and typists enter short forms expanded from remembered values (`word_macro_id.py`). Re-imports mint new IDs, so identity across imports rests on content fingerprints (compare R-83).

## 2. Snapshot

DQ is an Apache-2.0 Python library, CLI and loopback-only browser workspace for importing, checking and publishing maths-heavy exam questions to Word. It is the public extraction of a larger private Chinese school-maths application (project says), with no evidenced outside users.

## 3. Baseline check (type 5, Item and assessment)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| 10–20 question types | Partial | 7, including composite |
| Banks with rule-based selection | Missing | Paper assembly is manual ordering |
| Item status workflow | Partial | Import candidates and inbox batches only; stored items have a recycle bin |
| Metadata or taxonomy tags | Present | `{system, code, label}` |
| QTI import/export | Missing | QTI appears only in the call for test fixtures |
| *Usually missing:* typed item→objective links | Missing | Taxonomy codes only |
| *Usually missing:* review tied to a revision | Present | Also finding judgments (P-103) |
| *Usually missing:* accessibility catalog / PNP | Missing | `alt_text` on blocks only |
| *Usually missing:* AI provenance | Partial | Base digest, before value, reason; no model or prompt |

**Beyond the baseline:** pinned Word blocks, field-level import evidence, read-set finding fingerprints, duplicate preflight, schema migrations, a safe-repair gate. No review lens for type 5.

## 4. Facts

- **Maturity (re-verified 2026-11-30):** the newest CHANGELOG entry is still 1.2.7 (19 Oct 2026). The repo page still shows 109 commits, 5 stars, 6 forks and 6 open issues, the same as 24 Nov, so there were probably no commits in between (last-commit date unverified). PyPI still stops at 1.1.1 (27 Aug 2026).
- **Corrections:** not a one-person project (the README credits four outside contributors with merged PRs, including the Word envelope spec, #34); and schema 1.1 has shipped since 1.0.0 (23 Aug 2026), with 1.0 still the authoring default.
- **Output and source:** unchanged (JSON, Markdown, LaTeX, DOCX, managed Word blocks; no QTI or SCORM; Apache-2.0).

## 5. Data model

```
QuestionSet {schema_version "1.0"|"1.1", id, title, language, description?, metadata{}, questions[]}   [documented: JSON Schema 2020-12]
  Question {schema_version, id: free string (production form KY_SX_<SF|GD>_<school>_<year>_<n>),
            type single_choice|multiple_choice|true_false|fill_blank|short_answer|essay|composite,
            language (one per question), subject?, stem, choices[], answer?, solution?, hints[],
            analysis? (1.1; metadata.analysis string in 1.0), assets[], tags[], difficulty float?,
            source?, taxonomy[], subquestions[Question], metadata{namespaced}}     [documented; ID form from code]
    Content {blocks[{type text|math|image|table|code|line_break, text?, latex?, asset_id?, alt_text?,
             language?, rows[[str]]?, metadata}]}  -- no block IDs; addressed by path "stem.blocks[1]"  [documented; paths from code]
    Choice {id: author string, e.g. "A", content}; Answer {kind choice|choices|text|..., value, alternatives[]}   [documented]
    Asset {id, kind, uri (relative only), media_type?, sha256?, width?, height?}             [documented]
    Source {title, author, year, uri, license, attribution, locator}                         [documented]
    TaxonomyRef {system, code, label?}   -- the only hook toward objectives                   [documented]
Import                                                                                        [from code: intake.py]
  Evidence {question_id, field in stem|choices|answer|solution|subject|source|metadata,
            source_path, locator, excerpt, excerpt_sha256}; manifest.required_evidence_fields (default stem)
  AIProposal {base_sha256 (mapped set), changes[{question_id, field in allowlist, before (exact), after, reason}]}
  Session {parser.identity, source, status candidate_ready|in_review|reviewed, session_sha256,
           candidates[{question_id, revision 1.., question, question_sha256, evidence[], diagnostics[],
                       decision pending|accepted|rejected, review_note}]}
  Decision {question_id, candidate_sha256, decision, edited_question? (same id, safe-repair gate),
            progress_note?, note}  -- no reviewer, no timestamp
  InboxBatch ai-inbox-batch/v1 {batch_id, questions/qNN.json, receiver-computed manifest digest,
            confirmation_digest, status registered|blocked -> transferred|rejected|archived|purged,
            verdicts{file: passed|fixed|rejected}}                                           [from code: import_inbox.py]
  PreflightReport {duplicate|likely_duplicate|unique, fingerprint (normalized; excludes id, schema_version,
            source, metadata), matched_question_id, profile_diff (5% text-length tolerance)}  [from code]
Quality                                                                                       [documented; from code]
  QualityFinding {question_id, target_field, rule_id, ruleset_version "quality/1",
            input_fingerprints[{path, sha256}], severity error|warning|info, explanation, repair? (preview only)}
  QualityJudgment {finding, decision accepted|rejected, finding_fingerprint}  -- not persisted by the core
Word envelope 0.2 {document_id, mode compose|final, loopback origin, refresh{explicit, on_missing: stale,
            on_revision_mismatch: stale (only allowed values)}, blocks[{block_id, question_id,
            question_fingerprint sha256(whole question), roles[]}]}; w:sdt tag "dqwb:<block>|<question>|sha256:<digest>"  [documented; from code]
Storage: filesystem (atomic replace per set) | SQLite (row per set id, last write wins, no history)   [documented]
Search sidecar .dq-stem-search-v1.sqlite3 {stem text, question IDs}: derived, rebuilt after saves       [documented]
```

- **Identity:** meaningful string IDs; letter choice IDs kept stable by the editor; positional blocks, so an inserted block stales findings below it; re-imports link back only by duplicate fingerprint.
- **Versioning:** no item history; fingerprints act as revision IDs; candidate revisions exist only inside import sessions.
- **Variants:** one language per question, with per-block language and a bilingual splitter. There are no linked translation records.
- **Design context:** `taxonomy` codes and namespaced `metadata` only. Taxonomy is protected from reviewed edits by the safe-repair allowlist.
- **Enables and prevents:** every gate is a cheap hash comparison with derived stale state; but no partial approval, no named reviewers, and metadata edits look like content edits to sign-offs.

## 6. How it works

- **Review:** single-user; decisions arrive as files. **QA:** deterministic LaTeX rules with stable IDs, a regression lock (1.1.1), a read-only `dq audit`. **AI:** no provider ships.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Word blocks pin a revision and go stale; papers copy IDs |
| Updating a delivered course | Re-insert stale Word blocks by hand |
| Localization and variants | One language per question |
| Identity of items and records | Meaningful string IDs; positional blocks; content fingerprint across re-imports |
| How AI writes reach content | Digest-bound proposals; human decision required |
| How review or sign-off binds to content | Whole-item SHA-256 for decisions; read-set SHA-256 for finding judgments |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Change validity (added) | Hash scope per purpose | Findings survive unrelated edits | Whole-item scopes stale on tag edits and migrations | quality_findings.py, word_publishing.py |
| Delivery | Word blocks pinned and flagged | No silent changes in papers | Manual re-insertion | word_publishing.py |
| AI role | Proposes into gated candidates | Nothing persists unreviewed | The real AI work stays private | review-sessions.md |
| Design context | Codes only | Simple | "Objectives as tags" | models.py |

## 8. Reversals and removals

Checked: the full CHANGELOG (0.1.0–1.2.7), roadmap, OPEN_SOURCE_BOUNDARY, README. Commit history unchecked (GitHub API not enabled for this repository).

| What changed | When | Stated reason | Claude's read |
|---|---|---|---|
| **R-88:** analysis text promoted from `metadata.analysis` to a first-class `analysis` field in schema 1.1, with a non-mutating 1.0→1.1 migration. 1.0 stays the default, and intake still writes 1.0 | 1.0.0, 23 Aug 2026 | The workspace already treated analysis as first-class, and imports special-cased it into metadata | An escape-hatch field the UI relies on becomes schema debt. Because sign-off hashes include `schema_version`, migrating makes every pinned block stale |

Also dated: PyPI publishing stopped after 1.1.1 (1.1.5 and 1.2.0 say GitHub releases don't imply PyPI; no reason), while the README still says `pip install`. No features found removed from the public extraction.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Plain JSON suits git, but storage keeps no history | sqlite-storage.md |
| 6 | Review means reverse-engineering | Reviewers see source excerpts, not design intent | intake.py |
| 7 | Exported assets aren't editable | Word blocks stay editable and pinned; updates need re-insertion | word_publishing.py |
| 9 | QA restarts after every change | Finding judgments survive unrelated edits | quality-findings.md |

Nothing notable on: 1b–1g, 2, 3, 4, 5, 8, 10.

## 10. Distribution and standing

None (GitHub, a stale PyPI release; four outside contributors, no named users). The Nov 24 hypothesis stands: niche by scope.

## 11. What users say

Nothing found (web search 2026-11-30).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-103 (new, from DQ backfill). Extends P-18, P-25, P-40, P-83 and P-21. Reversal R-88.
- **Pitfalls:** hashing metadata and `schema_version` into sign-offs; meaningful IDs.
- **Feature scope (from DQ backfill):** check findings fingerprint the fields each rule read, so a dismissal holds until those inputs or the ruleset change · Later, designed for in v1.
- **Open questions (new evidence):** "Should every kind of dependent… share one validity mechanism"; "Should exported documents… stay linked" (pin-and-flag); the suppression-record ADR candidate.

## 13. Gaps

- No hands-on or Word/VBA run: whether text typed inside a block survives a refresh is unverified.
- GitHub API refused (repository not enabled for this session); ecosyste.ms and pypistats blocked. Last-commit date and downloads unverified.
- The README's "question-id allocation helpers" weren't located (guessed paths 404); suffix rules unverified.
- The private application (Review Center, persisted findings, users) can't be checked; the Chinese README wasn't read.

## 14. Sources

Opened 2026-11-30 (new):
- [docs/quality-findings.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/quality-findings.md)
- [docs/review-sessions.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/review-sessions.md)
- [docs/schema-migrations.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/schema-migrations.md)
- [docs/coding-agent-import.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/coding-agent-import.md)
- [docs/ocr-ai-coding-import.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/ocr-ai-coding-import.md)
- [docs/stem-search.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/stem-search.md)
- [docs/sqlite-storage.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/sqlite-storage.md)
- [docs/roadmap.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/roadmap.md)
- [OPEN_SOURCE_BOUNDARY.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/OPEN_SOURCE_BOUNDARY.md)
- [docs/public-api-manifest.json](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/public-api-manifest.json)
- [schema/question-set.schema.json (1.0)](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/schema/question-set.schema.json)
- [schema/question-set-1.1.schema.json](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/schema/question-set-1.1.schema.json)
- [src/dq_questionbank/quality_findings.py](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/src/dq_questionbank/quality_findings.py)
- [src/dq_questionbank/word_publishing.py](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/src/dq_questionbank/word_publishing.py)
- [src/dq_questionbank/import_preflight.py](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/src/dq_questionbank/import_preflight.py)
- [src/dq_questionbank/word_macro_id.py](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/src/dq_questionbank/word_macro_id.py)
- [src/dq_questionbank/import_inbox.py](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/src/dq_questionbank/import_inbox.py)
- [Wiki source: Architecture](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/wiki/Architecture.md)
- [Wiki source: Mechanisms](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/wiki/Mechanisms.md)

Re-opened 2026-11-30 (first opened 2026-11-24): [GitHub repository page](https://github.com/wzsisshadiao-crypto/dq-questionbank-core); [README.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/README.md); [CHANGELOG.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/CHANGELOG.md); [pyproject.toml](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/pyproject.toml); [PyPI JSON](https://pypi.org/pypi/dq-questionbank-core/json); [docs/word-publishing-envelope.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/word-publishing-envelope.md); [docs/question-schema.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/question-schema.md); [docs/product-workflow.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/product-workflow.md); [src/dq_questionbank/models.py](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/src/dq_questionbank/models.py); [src/dq_questionbank/intake.py](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/src/dq_questionbank/intake.py); web search for "dq-questionbank-core" OR "DQ QuestionBank Core" (re-run; no independent coverage).

Carried over, accessed 2026-11-24 only: [docs/database-case.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/database-case.md); [docs/import-cases.md](https://raw.githubusercontent.com/wzsisshadiao-crypto/dq-questionbank-core/HEAD/docs/import-cases.md); [Product site (English)](https://wzsisshadiao-crypto.github.io/dq-questionbank-core/en/).

Failed: api.github.com commits and repo (403: repository not enabled for this session); github.com commits page (robots); repos.ecosyste.ms and packages.ecosyste.ms, pypistats.org and img.shields.io (proxy 403); guessed ID-allocation module paths `id_allocation.py`, `question_ids.py`, `ids.py` (404).
