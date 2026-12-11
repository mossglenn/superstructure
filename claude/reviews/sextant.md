Snapshot as of 2026-12-02. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#f647b8cb-312b

# Review: Sextant

Sextant (groundworklms/sextant, same commit history as jeranaias/sextant; Groundwork org, one developer, Apache-2.0) · as of 2026-12-02 (2026-11-25 review backfilled to v2 from code) · reviewer Claude · Light · tool type: 9. QA, evidence, standards and analytics · basis: desk research and code reading, hands-on no (code not run), Amos's notes no · 29 sources opened (16 new) · **evidence tier: B** (code and project docs only; no independent sources)

**Expected idea:** turns learning artifacts into learning-gain, class-gap and competency evidence; the evidence side of the design loop. · **Held?** Partly: gain, gaps and mastery hold, but "competency evidence" is Bloom keyword counting, the loop runs on name strings, and the host does most of the evidence discipline. · **Matches queue description?** Partly ("design loop" is the queue's framing).

## 1. What's different here

1. **Null over phantom zero, added as a correction.** The first commit's divide-by-zero guard returned 0, so an objective with no post-test showed a gain of minus its pre score. A day later, missing phases return `null` through raw and Hake's gain, null gains sort last, and tests cover both one-phase cases (commit diff). **Confirms P-43**; see section 8.
2. **Gain only from paired learners, with the phase read from the item (host-side).** SchoolCircle parses the phase from item IDs its projection mints (`<record>:s<n>:pre<k>` / `:post<k>`), so "a learner must not be the one asserting which half of a pre/post pair they answered" (code comment). Cohort gain uses only learners with both phases, needs 5 of them per objective, and reads one release (`arsenal-evidence.js`, `db.js`). This partly fixes the pooled-sample problem the 2026-11-25 review raised. **New (P-126)**, prototype only.
3. **The objective is a string end to end.** Coursewright keeps `obj.title || obj.objective` as the section title, dropping the objective text when a title exists; SchoolCircle stamps `objective: section.title` on each attempt although the record also holds `itemId`, `sectionId` and `releaseId` (code). **Confirms P-46** (results joined to objectives by name).
4. **Bloom tiers read from learner talk.** `competencyEvidence` counts turns containing whole-word verbs from a 36-word list ("why" is analyze, "plan" is create) and reports the highest tier hit; on the LLM path the model's named top tier overrides its own counts (code). **Extends P-118**: the lexicon failure applied to learner talk, with no objective or rubric passed in.

**Instructive failure:** the README calls the no-`learnerId` fallback "a conservative proxy": cohort becomes the attempt count, so one anonymous learner answering five items clears the floor of 5. Gain and mastery aren't suppressed at all. SchoolCircle drops unidentified attempts in cohort scope, which "prevents Sextant's documented attempt-count fallback from bypassing suppression", and floors gain and mastery itself (code). **Extends P-43 (Limits)**; the card's "any aggregate" mechanism describes the host, not the library.

*If Sextant disappeared:* the plainest null-not-zero gain example would go; the paired gate lives in SchoolCircle.

## 2. Snapshot

A 305-line Node library for gain, class miss rates, mastery rollups and a Bloom-tier read of transcripts. Its only consumer is the same developer's SchoolCircle LMS prototype for Marine Corps schoolhouses.

## 3. Baseline check

Type 9.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Deterministic checks with reason codes | Partial | Deterministic, no codes; the host adds `insufficient_evidence` with a reason |
| Findings framed as prompts | Missing | Ranked numbers, worst first; no suggested action (contrast P-86) |
| *Usually missing:* persistent finding history | Missing | Recomputed on every call |
| *Usually missing:* stable IDs to key results on | Missing | Names; host records hold IDs but key on section title |
| *Usually missing:* semantic conformance | Not applicable | No standard emitted |

Beyond baseline: small-cell floor and null propagation (P-43); the host's paired gate (P-126).

## 4. Facts

- **Maturity:** 3 commits, 2026-09-11 to 2026-09-12, all by `jeranaias`; no tags; 0.1.0, 45 tests; unchanged since the 2026-11-25 review. Both repos have HEAD `007a2c0f` (git ls-remote): one shared history (mirror, transfer or fork, unverified), not a re-committed copy. SchoolCircle pins that commit.
- **npm:** `sextant` is still Matt Pocock's unrelated package (0.4.0; modified 2022-06-26).
- **Output:** plain JSON; no xAPI, SCORM, cmi5, QTI or Caliper.

## 5. Data model

```
Attempt {                                                         [from code: analytics.js]
  objective | topic | section | competency : any   first present wins (??), else 'overall';
                                                    one shared namespace, value echoed as-is
  correct : counts only if === true (from 2026-09-12; truthy before)
  phase?  : 'pre' | 'post'   (anything else ignored by learningGain)
  learnerId? : stringified; used only to count distinct learners in classGaps }
learningGain(attempts) → { objectives[{objective, prePct|null, postPct|null, gain|null,
  normalizedGain|null (null if pre ≥ 1), preN, postN}] sorted by gain, nulls last,
  overall{...} weighted by attempts }   pooled; learnerId unused; no suppression   [from code]
classGaps(attempts, {phase?, minCohort=5}) → [{objective, attempts, cohort, missRate}]
  cohort = distinct learnerIds || attempt count; rows with cohort < minCohort dropped;
  no phase → pre and post pooled (summarize() calls it this way)                [from code]
Session {competency, verdict} | {criteria[{competency|elo, verdict}]}
masteryRollup → [{competency, developing, competent, mastered, n, masteredRate}]
  verdict scale fixed in code; unknown verdicts count in n only; no suppression [from code]
competencyEvidence(transcript) → {tiers{6}, highestTier, depthScore 0–6, indicators[],
  method: model|heuristic|empty}; 36 verbs in code; model default via OpenRouter [from code]

Host (SchoolCircle, pinned 007a2c0f)                              [from code, project doc]
  MASTERY_ATTEMPT payload {courseId, releaseId, itemId, sectionId, attemptId, optionId,
    correct, objective = section.title || 'overall', phase from itemId, gradedAgainst, confidence?}
  item id grammar <record>:s<n>:{lesson|pre<k>|post<k>}   positional (section index, question order)
  cohort gate: identified attempts only; ≥5 learners; gain per objective from paired learners only;
    mastery: one snapshot per learner × competency, ≥5 per competency; else insufficient_evidence
Coursewright section {title (objective text dropped if title given), cite, lesson, diagram?,
  pre[2], post[2], flashcards}; pre and post generated by separate calls       [from code]
```

- **Identity:** none. A section rename splits history; same-titled sections merge; an objective named "overall" merges with unkeyed attempts (Claude's inference).
- **Pairing:** `pre<k>` and `post<k>` share only an ordinal. The post prompt asks for "a PARALLEL FORM vs a pre-test" but never sees the pre items; nothing records pairs or checks equivalence (Coursewright code).
- **Versioning:** none in Sextant; the host reads one release (confirms P-38 host-side).
- **Design context:** the objective string is the only hook, though the host already holds item, section and release IDs.

## 6. How it works

- **QA:** strict input types, 45 tests. `summarize()` pools pre and post attempts into gaps, so pre-test misses inflate them (Claude's inference from code).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Not applicable |
| Updating a delivered course | Host computes per release |
| Localization and variants | None; English verb list in code |
| Identity of items and records | Name strings; four alias keys share one namespace |
| How AI writes reach content | None; tier reads are returned, not stored |
| How review or sign-off binds to content | None; host items are human-ratified before use |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Design context | Name as key | Any producer can feed it | Renames split history | `keyOf` |
| Privacy floor (added) | Library: gaps only; host: all | Tiny core | Anonymous attempts bypass it | `classGaps` |
| Missing evidence (added) | Null, not zero | No fabricated gain | Every consumer must handle null | `learningGain` |
| Evidence design (added) | Pairing by prompt and position | Cheap | Parallelism unverified | `coursewright.js` |
| AI role | Model classifies; keyword fallback | Always answers | Rewards vocabulary | `competency.js` |
| Scope | One-job library | Reusable | Evidence rules live in the host | adapter |

## 8. Reversals and removals

Checked the full commit history (git clone); no CHANGELOG. One reversal, on day one:

- **R-123, 2026-09-11 → 2026-09-12** ("Harden to production: small-cell privacy, null gains, robust Bloom + validation"). Version one called `classGaps` "AGGREGATE BY CONSTRUCTION… a privacy guarantee, not a policy toggle" and defaulted empty phases to 0. Version two suppresses rows under `minCohort` (default 5), returns null for missing phases, requires a literal `true` and matches verbs as whole words. Claude's read: one row per group is not privacy when a group can be one learner; the fix then reopened the leak through the attempt-count fallback.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives sit unused | Reporting key for gain, gaps and mastery, as strings (section titles in the host) | code |
| 3 | SMEs can't see alignment | After-the-fact view per objective; no item links | README, code |

Nothing notable on: 1a–1g, 2, 4, 5, 6, 7, 9, 10.

## 10. Distribution and standing

**Channel:** none; embedded only in the author's own LMS prototype, pinned by commit.

## 11. What users say

Not re-searched; none found on 2026-11-25.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-126; extends P-43 and P-118; confirms P-46 and P-38 (host).
- **Pitfalls:** attempt counts standing in for learners; "parallel form" as a prompt phrase; section titles standing in for objectives.
- **ADR candidates:** sharpens the outcome-record candidate: phase and pair ID declared on the item at design time; unidentified attempts excluded from cohort figures · Armature.
- **Open questions:** paired pre/post at design time (new evidence): needs an item-pair record and an equivalence check, not just generation.

## 13. Gaps

- Repo relation unverified: GitHub API not enabled for these repositories in this run; github.com HTML, atom feeds and codeload returned 403.
- Code read, not run; rename/merge effects and inflated gaps are inferred. The host's mastery snapshot order was not traced.
- No real schoolhouse use of SchoolCircle documented.

## 14. Sources

Opened 2026-12-02 (raw.githubusercontent.com, `main`), groundworklms/sextant (re-opened; first opened 2026-11-25): [README.md](https://raw.githubusercontent.com/groundworklms/sextant/main/README.md); [package.json](https://raw.githubusercontent.com/groundworklms/sextant/main/package.json); [src/analytics.js](https://raw.githubusercontent.com/groundworklms/sextant/main/src/analytics.js); [src/competency.js](https://raw.githubusercontent.com/groundworklms/sextant/main/src/competency.js); [src/index.js](https://raw.githubusercontent.com/groundworklms/sextant/main/src/index.js); [test/analytics.test.mjs](https://raw.githubusercontent.com/groundworklms/sextant/main/test/analytics.test.mjs); [example/demo.mjs](https://raw.githubusercontent.com/groundworklms/sextant/main/example/demo.mjs)

jeranaias/sextant: [README.md](https://raw.githubusercontent.com/jeranaias/sextant/main/README.md) and [package.json](https://raw.githubusercontent.com/jeranaias/sextant/main/package.json) (re-opened); new: [src/analytics.js](https://raw.githubusercontent.com/jeranaias/sextant/main/src/analytics.js), [src/competency.js](https://raw.githubusercontent.com/jeranaias/sextant/main/src/competency.js), [src/index.js](https://raw.githubusercontent.com/jeranaias/sextant/main/src/index.js), [test/analytics.test.mjs](https://raw.githubusercontent.com/jeranaias/sextant/main/test/analytics.test.mjs), [example/demo.mjs](https://raw.githubusercontent.com/jeranaias/sextant/main/example/demo.mjs) (all byte-identical to groundworklms)

Git (new, 2026-12-02): `git ls-remote` of [groundworklms/sextant](https://github.com/groundworklms/sextant) and [jeranaias/sextant](https://github.com/jeranaias/sextant) (both HEAD 007a2c0f); clone of groundworklms/sextant: commit log and diffs for 3e87e764, 86c2b942, 007a2c0f, including package-lock.json

SchoolCircleLMS (clone at ae3cfe76, 2026-11-22): [docs/learning-evidence-api.md](https://raw.githubusercontent.com/groundworklms/SchoolCircleLMS/main/docs/learning-evidence-api.md) and [package.json](https://raw.githubusercontent.com/groundworklms/SchoolCircleLMS/main/package.json) (re-opened); new: [lib/arsenal-evidence.js](https://github.com/groundworklms/SchoolCircleLMS/blob/main/lib/arsenal-evidence.js), [lib/learning/attempts.js](https://github.com/groundworklms/SchoolCircleLMS/blob/main/lib/learning/attempts.js), [lib/learning/project-course.js](https://github.com/groundworklms/SchoolCircleLMS/blob/main/lib/learning/project-course.js), [lib/db.js](https://github.com/groundworklms/SchoolCircleLMS/blob/main/lib/db.js), [prisma/schema.prisma](https://github.com/groundworklms/SchoolCircleLMS/blob/main/prisma/schema.prisma)

Coursewright (clone, 5 commits 2026-09-11 to 09-12): [README.md](https://raw.githubusercontent.com/groundworklms/coursewright/main/README.md) (re-opened); new: [src/coursewright.js](https://github.com/groundworklms/coursewright/blob/main/src/coursewright.js), [package.json](https://github.com/groundworklms/coursewright/blob/main/package.json), commit log

Other: [npm registry: sextant](https://registry.npmjs.org/sextant) (re-opened 2026-12-02)

Failed (2026-12-02): CHANGELOG.md in both repos (404); api.github.com and `gh api` (403; repository not enabled for this run); github.com HTML and commits atom feeds (403); codeload tarballs (403); repos.ecosyste.ms (proxy refused).
