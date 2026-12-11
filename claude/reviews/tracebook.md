Snapshot as of 2026-12-02. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#aa1e4724-364b

# Review: tracebook

tracebook (TraceBook; GitHub user iwyusdaz, solo author of slidewalk too) · as of 2026-12-02 (2026-11-23 review backfilled to v2 from code) · reviewer Claude · Light · tool type: 9. QA, evidence, standards and analytics · basis: desk research and code reading, hands-on no (code not run), Amos's notes no · 30 sources opened (15 new) · **evidence tier: B** (code and project docs)

**Expected idea:** extracts factual claims from course content, checks each against primary sources, and re-checks weekly for link rot; QA beyond item logic. · **Held?** Partly: the user's agent proposes claims, checks run against a source sentence a person pastes, and the weekly diff can't keep state in CI. · **Matches queue description?** Partly.

## 1. What's different here

1. **AI proposals accepted only if verbatim, with locations computed once.** Import rejects claims not found in the content (case- and whitespace-insensitive, three words minimum) and computes `file:line` itself. Nothing recomputes it: `verify` and `rot-check` never re-read the content, so an edited or deleted sentence keeps its row and a stale line number, and a correction's inserted comment shifts every later line. Claim IDs (`C001`…) follow accepted order and `--force` re-import renumbers them; merging is by hand (code). **Extends P-26 (Limits).**
2. **The stored source sentence is the drift anchor, plus a numeric step toward "claim supported".** VERIFIED means the human-pasted `stored_quote` is still on the live page; then every number in the claim must appear in that quote (NUMERIC-MISMATCH), a deterministic partial check of support. A comma is read as a decimal point, so "1,000" (`1.000`) never matches "1000" (code). **Extends P-22.**
3. **Scheduled source monitoring opened as issues.** A weekly job re-fetches sources, reports one finding per claim (ACCESS-RESTRICTED, LINK-ROT, CONTENT-DRIFT) and opens an issue per new finding. Keys are claim ID + URL, ignoring type, so a drifted source that later dies raises nothing new; `seen_at` is rewritten each run; resolutions are counted, not recorded (code). **Confirms P-36.**

**Instructive failure: state split across files the pipeline never reconciles.** (a) The workflow (`contents: read`) neither caches nor commits `rot-state.json`, and the reusable action writes it to a discarded workspace, so every CI run re-opens every finding. The fixture test passes only because both runs share one temp folder, and the repo's own scheduled run is always skipped by its fixture guard (code, README). (b) `report --correct` writes CORRECTED and `locked` into `claims-verified.json`, but the documented next step, `npm run verify`, rebuilds that file from the unedited `claims.json`, so the correction leaves the ledger while the content stays corrected (Claude's inference from code; the project's own 2026-10-31 agent review called CORRECTED handling "sound"). Both unchanged in v1.1.0. **Extends R-08.**

*If tracebook disappeared:* the only reviewed per-claim pinned source sentence, re-checked on a schedule, would go.

## 2. Snapshot

A zero-dependency Node CLI and GitHub Action keeping a JSON evidence ledger of claims in course files. A portfolio project with fictional fixtures and no known users.

## 3. Baseline check

Type 9.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Deterministic checks with reason codes | Present | 9 verify reasons, 3 rot types |
| Findings framed as prompts | Present | Verify exits 0 ("not a gate") |
| *Usually missing:* persistent finding history | Missing | Verdict history listed as a next step |
| *Usually missing:* stable IDs to key results on | Partial | Stable until re-import; no uniqueness check (agent review C3) |
| *Usually missing:* semantic conformance | Not applicable | Not a standards tool |

## 4. Facts

- **Maturity:** unchanged since 2026-11-23: 9 commits, 0 stars, no releases; CHANGELOG ends at 1.1.0 (2026-11-10), no v1.2; `package.json` still 1.0.0; not on npm (that name is an unrelated package). Commit dates unverified.
- **Output:** ledger JSON, `CLAIMS.md`, `rot-report.json`, GitHub issues; MIT code, CC BY 4.0 docs.

## 5. Data model

```
Ledger file (ledger/claims.json = human-edited input; claims-verified.json = verify output) [from code, example file]
 {ledger_version "1.0" (constant), generated, generator free text, note, verified_at?,
  extract_method? {type "agent-run", extractor free text (default "unnamed agent"),
                   claims_file, accepted, rejected_not_verbatim},
  _source_file? (leaks in via report --correct; agent review C4)}
 Claim {id "C"+3 digits by accepted order at import; uniqueness unchecked,
        claim (verbatim content text; the de facto content anchor, never re-found),
        location "relpath:line" (computed at import only),
        source_url, source_publisher, access_date (defaults to import day, before anyone reads the source),
        stored_quote (human; one exact source sentence), verdict ∈ {VERIFIED, VERIFIED-SNIPPET,
        UNVERIFIED, CORRECTED, NOT-APPLICABLE} | null, confidence high|medium|low ("checkable", not "true"),
        locked?, na_reason?, correction_note, apply_correction?, suggested_correction? {find, replace},
        verification {checked_at, reason, similarity, http_status, note, method}}   (replaced each run)
rot-state.json {checked_at, findings{"<claim id>|<url>": {type, seen_at (rewritten each run)}}}  [from code]
rot-report.json {counts (new, resolved as a number), findings[] {key, claim_id, url,
                 type ∈ ACCESS-RESTRICTED|LINK-ROT|CONTENT-DRIFT, detail, stored_quote?}}       [from code]
GitHub issue {title "[claims-rot] TYPE: id", label claims-rot}; no issue link kept in state   [from code]
Content file: correction = find/replace + "<!-- tracebook correction DATE: note (claim ID) -->"  [from code]
No source revision or hash; the redirect's final URL is fetched but not stored (agent review C5) [from code]
```

- **Identity:** a claim keeps its ID through content edits only because the ledger never looks at the content again; re-extraction renumbers.
- **Versioning:** git only; `stored_quote` is a hand-made fingerprint of the source span.
- **Provenance defaults:** `access_date` is set at import, before anyone reads the source (Claude's inference: P-12's blank-means-certain again).
- **Design context:** none; objectives are excluded. The claim record is the hook for an objective or block ID.

## 6. How it works

- **Authoring and AI:** the user's agent answers a `--prepare` request file; import enforces the verbatim rule and a 40-claim cap. One fixture run by the build agent (2026-11-10), "not a measure of extraction quality."
- **QA:** substring match → VERIFIED; windowed token overlap ≥ 0.8 → VERIFIED-SNIPPET (threshold chosen between two fixtures, 0.86 and 0.67). Still open from the 2026-10-31 agent review: numeric entities undecoded (C1), non-UTF-8 misdecoded (C2), shell interpolation in the action (C6). Correction to the old review: accents are stripped from both texts alike, so matching survives; the real risk is a non-Latin quote reduced to digits and punctuation matching almost any page (Claude's inference from code).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Not applicable |
| Updating a delivered course | Not applicable |
| Localization and variants | None; ASCII normalization |
| Identity of items and records | Import-order claim IDs; findings keyed by ID + URL |
| How AI writes reach content | Candidate claims only, verbatim-checked |
| How review or sign-off binds to content | `locked` flag; no reviewer or revision |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Author / AI role | AI proposes; person pastes evidence; checks deterministic | No invented claims; repeatable verdicts | Costly manual step; support judged only on numbers | extract.mjs, verify.mjs |
| Change | Persistent check (stored quote) | Source drift found without edits | Content-side drift unseen | rot-check.mjs |
| Source | Two JSON files in git | Reviewable | Files fall out of sync | report.mjs, verify.mjs |
| State location (added) | CI workspace | No write permission needed | No memory between runs | rot-check.yml |
| Anchor (added) | Text plus line, resolved once | Simple | Stale after any edit | extract.mjs |
| Scope | One job, add-on | Fits any repo | No authoring or LMS tie | README |

## 8. Reversals and removals

- **R-122: built-in LLM extraction replaced by agent-run extraction.** v1.0.0 (2026-10-31) called an OpenAI-compatible endpoint (`.env` `MODEL_A_*`); v1.1.0 (2026-11-10) removed that configuration for `--prepare`/`--claims` (CHANGELOG). Stated: only the effect ("No API key, no `.env`, and no network calls"). The 2026-10-31 agent review says the LLM step "has never been run — it needs an API key." Claude's read: the API path shipped unexercised; the agent path was the one the builder could run. Third case after R-62 and R-92 of dropping the AI call while keeping deterministic checks.
- **R-08:** unfixed in 1.1.0 and widened (section 1).
- Checked: CHANGELOG, `evaluation/`, README; commit history unreadable.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 6 | Review means reverse-engineering design thinking | Factual basis only: claim, source, quote, verdict | CLAIMS.md |
| 8 | Objectives unused | Excluded from extraction | extract.mjs |
| 9 | Manual QA restarts | Cheap re-runs; source-side change only | verify.mjs |
| 10 | Syllabus drifts | Parallel case: content drifting from sources | rot-check.mjs |

Nothing notable on: 1a–1g (ledger in git aside), 2, 3, 4, 5, 7.

## 10. Distribution and standing

**Channel:** none (GitHub only, no adopters).

## 11. What users say

Nothing found (2026-11-23; not re-searched).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** extends P-26, P-22, P-12, R-08; confirms P-36; contrasts P-103 (no input fingerprint), P-114 (corrections lock without a re-check), P-111 (a pinned sentence, re-checked).
- **Pitfalls:** anchors resolved once; input and output ledgers that drift; type-blind finding keys; access dates set before access.
- **ADR candidates:** refines "factual-claim records anchored to a content span": anchor to a stable block ID plus text, re-resolved on every check, orphans flagged · Armature.

## 13. Gaps

- Code read, not run; correction loss, type-blind keys and the non-Latin risk are inferred. No extraction-quality data, corpus, users or practitioner views (not re-searched). Commit dates unverified; `docs/demo.html` and fixtures not read.

## 14. Sources

Opened 2026-12-02 (raw.githubusercontent.com, `main`), new:

- [package.json](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/package.json); [src/report.mjs](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/src/report.mjs); [src/cli.mjs](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/src/cli.mjs); [ledger/claims.json](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/ledger/claims.json); [ledger/claims-verified.json](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/ledger/claims-verified.json); [evaluation/METHODS.md](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/evaluation/METHODS.md); [evaluation/build-notes.md](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/evaluation/build-notes.md); [evaluation/agent-review.md](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/evaluation/agent-review.md); [evaluation/human-protocol/README.md](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/evaluation/human-protocol/README.md); [evaluation/agent-extract-fixture-run/README.md](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/evaluation/agent-extract-fixture-run/README.md); [evaluation/agent-extract-fixture-run/agent-claims.json](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/evaluation/agent-extract-fixture-run/agent-claims.json); [tests/negative-test.mjs](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/tests/negative-test.mjs); [docs/index.html](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/docs/index.html); [.gitignore](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/.gitignore)
- [npm registry entry for "tracebook"](https://registry.npmjs.org/tracebook) (unrelated package)

Re-opened 2026-12-02 (first opened 2026-11-23):

- [iwyusdaz/tracebook repository](https://github.com/iwyusdaz/tracebook); [README.md](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/README.md); [CHANGELOG.md](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/CHANGELOG.md); [CLAIMS.md](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/CLAIMS.md); [ATTRIBUTION.md](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/ATTRIBUTION.md); [src/extract.mjs](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/src/extract.mjs); [src/verify.mjs](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/src/verify.mjs); [src/lib.mjs](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/src/lib.mjs); [src/rot-check.mjs](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/src/rot-check.mjs); [action/action.yml](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/action/action.yml); [.github/workflows/rot-check.yml](https://raw.githubusercontent.com/iwyusdaz/tracebook/main/.github/workflows/rot-check.yml)

Opened 2026-11-23 only:

- [TraceBook case-study site](https://iwyusdaz.github.io/tracebook/); [iwyusdaz/slidewalk repository](https://github.com/iwyusdaz/slidewalk); [lycheeverse/lychee-action](https://www.github.com/lycheeverse/lychee-action); [Pew Research Center, When Online Content Disappears (17 May 2024)](https://www.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/markdown) (independent, context)

Failed (2026-12-02): GitHub commits atom feed and api.github.com (403); `ledger/rot-state.json` and `ledger/rot-report.json` (404: not committed).
