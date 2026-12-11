Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#ea2b7687-d1af

# Review: nextcourse

nextcourse (GitHub `skill-node`, author Kurtlee; npm `nextcourse`) · as of 2026-11-28 (originally reviewed 2026-11-20; backfilled to v2 2026-11-28) · reviewer: Claude · depth: Light · tool type: 4. Design and mapping · basis: desk research and source code (npm tarballs 4.0.0-beta.1 to 4.1.0, GitHub `main`, commit history); hands-on no; Amos's notes no · 25 sources opened (15 new; 10 carried over, 7 of them re-opened) · evidence tier: B (code and project docs only; no independent sources exist)

**Expected idea:** An agent that starts from needs and outcomes, then derives the deck and full delivery pack: backward design in an AI pipeline. · **Held?** yes · **Matches queue description?** yes (one correction: the check fails, but nothing in the tool refuses to build or package because of it)

## 1. What's different here

- **Version-locked composition of course units (New, P-84).** An unreleased layer on `main` (17 Sep 2026) reuses units across courses the way a package manager does. Courses publish explicit exports with typed IDs (`<owner>:<kind>:<local>`) and exact SemVer. A consuming course pins each occurrence in a lock file (version, content hash, export chain). Updates arrive as a no-write plan that applies only when its input-hash ID is quoted. Unbumped content changes are conflicts; `frozen` items stay pinned; a page variant stores its upstream baseline hash, so upstream changes force three-way review; hand-edited generated views are refused (from code). This is the idea that would be lost.
- **Backward design applied to reuse (Extends P-28, P-14).** The skills require this course's outcomes first, then a map of outcomes → candidate public units → local additions. An `outcomeMap` (source → local outcomes) is validated, but no code reads it (from code).
- **The check fails, but only the agent enforces it (Extends P-33; counter-evidence).** `check` exits 1 on errors, with severity set by declared scale (missing evidence is an error at M/L, a note at S). But `package`, `render` and `export` never run or read it; "errors must be zero" lives only in skill prompts (from code).
- **Instructive failure: positional links underneath (Extends P-14).** Omitted outcome IDs default to `LO<position>`, modules are row numbers, and slides map to modules by page count.

## 2. Snapshot

Four agent skills plus a zero-dependency Node CLI turn a conversation into outcomes, a blueprint, a Reveal.js deck and an eight-document pack for corporate trainers (project says). One author, no visible users.

## 3. Baseline check (type 4, Design and mapping)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Outcome hierarchy | Partial | Flat 3–5 outcomes; Kirkpatrick L1/L2 at M/L |
| Mapping to frameworks | Missing | Bloom level only |
| Coverage or orphan view | Present | Generated matrix lists orphan modules |
| Export to documents | Present | Eight documents, PDF deck |

"Usually missing" items found: **payoff for the person entering the data** (outcome fields fill rubric, L2 assessment and workbook rows, and the deck derives from the design; from code). **Checks that block:** partial, corrected (agent-enforced only). **Live design-to-build link:** partial (same folder, positional slides; composed pages carry IDs, unreleased).

## 4. Facts

- **Maturity:** created 26 Mar 2026; 57 commits, one author, none since 17 Sep 2026 (GitHub, 2026-11-28). npm 4.0.0 (26 Aug 2026) and 4.1.0 (15 Sep 2026) only. 591 downloads 26 Aug–27 Nov, 29 in each of Oct and Nov. 0 stars, forks, issues. The README still says "changed weekly".
- **Output and source:** Reveal.js HTML, PDF (4.1.0), Markdown plus HTML pack; no SCORM, xAPI or cmi5. MIT; open Markdown, JSON and HTML.

## 5. Data model

```
# Independent course: released, npm 4.1.0 (from code: course-model.js, check.js, package.js)
courses/<name>/
  course.meta.md   frontmatter {scale S|M|L, duration, class_size, theme,
                   outcomes[{id? (default "LO"+position), do, bloom, success, module "3" | "1、2", evidence: text}]}
                   body "### 模块 N：name（K 张）" -> module number + declared page count
  course.blueprint.md (M/L)  module table found by header keywords {#, 模块, 时长, 教学活动, 产出物, 覆盖成果 -> /LO\d+/}
  slides/slide-NN.html       -> modules by slicing in order against declared page counts
  package/1..8_*.md (+html/) written once; --force overwrites; 7_alignment.md rewritten by every check

# Composition layer: main only, 17 Sep 2026, unreleased (from code: composition/*.js)
course.exports.json {schemaVersion 1, courseId, aliases[],
   exports[{id "<owner>:<unit|sequence|page|case|asset>:<local>", kind, title, version (SemVer),
            source path | target {ref, version} (re-export)}]}
unit  {id, version, durationMinutes, outcomes[{id, do, bloom, evidence}] (no success),
       prerequisites[{capability, required}], pages[{id, path, estimatedMinutes,
       role activation|concept|demo|practice|assessment|takeaway|transition}], cases[], assets[]}
case  {id, version, input, task, expectedOutput, answerMaterial, rubricMaterial,
       materials[{id, path, role input|worksheet|reference|answer|rubric, audience student|facilitator|both}],
       generator? {script, parameters, seed, outputs[{path, hash}]}}
course.compose.json {defaultRecipe, recipes{<id>: {selection "explicit", durationMinutes,
   deliveryProfile slides|slides+lab|full, groups[{id, moduleNumber, items[{id (occurrence),
   contentMode reference|variant|local, updatePolicy manual|frozen, ref | local{id, path},
   variant{path, baselineHash}, pages{include[], omit[]},
   operations[{insert_before|insert_after|replace, target page, with}], outcomeMap{src: [local]}}]}]}}}
course.lock.json {recipeId, engineVersion, composeHash, sourceManifestHash,
   references[{occurrenceId, ref, version, contentHash, snapshotPath, exportPath[], dependencyPath[]}]}
.build/<recipe>/ generated view + hash manifest; package-src/<recipe>/{student,facilitator}/ hand sources, never overwritten
```

- **Identity:** released links are an integer column, a regex and page position; renumbering breaks them (caught as dangling errors). Composition's namespaced IDs and hashes let `trace` walk a page back through its export chain and `impact` list consumers (from code).
- **Versioning and variants:** git, plus per-unit SemVer in composition; recipes and whole-page variants; no locale variants.
- **Design context:** outcomes in frontmatter or unit JSON; evidence is free text, and units drop `success`. Prerequisites match earlier outcome IDs as plain strings, so owners' IDs can collide (Claude's inference). No rationale.
- **Audience:** answer materials must be facilitator-only (`DELIVERY_AUDIENCE_LEAK` error; Confirms P-23).

## 6. How it works

- **Authoring and AI:** gated phases unchanged; the AI drafts, code checks and resolves, and a person applies update plans.
- **QA:** composition diagnostics carry stable codes ("Codes are API") and warn when a unit's selected pages hold no practice or assessment.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Released: copy. Composition: exact pins, update plan applied by ID, frozen items, three-way review for variants |
| Updating a delivered course | Re-export the folder; no learner records |
| Localization and variants | None; recipes and page variants |
| Identity of items and records | Positional defaults (released); `<owner>:<kind>:<local>` + SemVer + hash (composition) |
| How AI writes reach content | Directly into files after phase confirmation; generated views refuse edits |
| How review or sign-off binds to content | Chat approval, not stored; update plans bind acceptance to an input hash |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed (phases, Merrill page types, S/M/L) | Backward-design order hard to skip | Rigid outside workshops | Design SKILL.md |
| Reuse | Link with pinned version and page variant | No silent upstream change | Plan, apply, compose per update; unreleased | composition code |
| Change | Rules for style only (palette, font layers) | One-line re-skin | Content edits stay one-off | README |
| Design context | Linked and checked at course level; prose below | Check and pack read outcomes | Untyped evidence; positional slides | check.js |
| Check gate | Tool reports, agent enforces | Simple CLI | Anyone can package with errors | package.js |

## 8. Reversals and removals

- **R-62 Hosted web app replaced by files plus the user's own agent.** "CourseFlow V1" (26–31 Mar 2026) was an Express server and SPA with an API-key setting, deployed on Zeabur. "Phase D" (23 Jun 2026, commit 6b1c5170) deleted `server/` and `express` for one CLI over files; renamed NextCourse 10 Aug 2026. No reason stated beyond "delete the V1 pipeline". Claude's read: the product stopped owning the AI call.
- **Other changes:** V3 (23–26 Aug 2026) added the outcome model, check and pack; V4 (26 Aug) moved to npm, which never carried V1–V3. Colour schemes cut from 11 to 8 (6 Jul 2026). The CLI manual says `package` refuses composed courses, then documents composed packaging.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 7 | Exported assets aren't editable | Independent pack: `--force` overwrites edits. Composed: hand sources never overwritten, output hash-checked | package.js, delivery.js |
| 8 | Objectives unused | Outcomes drive check, matrix and three pack documents | package.js |
| 10 | Syllabus drifts | Module-count mismatch errors; names warn; slides page-counted only | check.js |

Nothing new on: 1a–1g (git; composition adds SemVer), 2, 3, 4, 5, 6, 9.

## 10. Distribution and standing

None (GitHub, npm, Agent Skills); about one npm download a day since October. Claude's hypothesis is unchanged: no distribution, Chinese-only core docs and a coding-agent prerequisite.

## 11. What users say

None found (searches 2026-11-28).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-84; extends P-14, P-28, P-33, P-01; confirms P-23; reversal R-62.
- **Pitfalls:** gates that live only in prompts; IDs defaulting to position; a mapping field nothing reads; dropping `success` when outcomes move into shared units.
- **Feature scope:** reuse by lockfile (exact pins, no-write update plan accepted by ID, frozen occurrences, unbumped changes refused) · Later, designed for in v1 · gives linked reuse a safe update path (from nextcourse backfill).
- **ADR candidate:** public-export interface for shared design units: typed namespaced IDs plus SemVer, only exported units reusable · Armature (from nextcourse backfill).
- **Open questions:** new evidence for "Should reuse work by reference, by rule, or both?"; correction for "How should alignment findings reach designers?" (agent-enforced block).

## 13. Gaps

- No hands-on run; composition is unreleased with no example course, so its behaviour rests on code alone.
- 3 of 57 commit bodies read; no reason given for dropping V1; `DEVPLAN.md`, said to record decisions, left the public repo on 10 Aug 2026.
- `AGENT.md` and `DESIGN-SYSTEM.md` (Chinese, about 1,300 lines) not read in full; three-way conflict resolution not traced.
- No user evidence.

## 14. Sources

Accessed 2026-11-28 unless marked.
- [npm registry: nextcourse](https://registry.npmjs.org/nextcourse) (version history; tarballs 4.0.0-beta.1, 4.0.0, 4.1.0)
- [npm downloads API, 26 Aug–27 Nov 2026](https://api.npmjs.org/downloads/range/2026-08-26:2026-11-27/nextcourse)
- [GitHub repo page](https://github.com/skill-node/nextcourse) (also 2026-11-20)
- [GitHub API: commits](https://api.github.com/repos/skill-node/nextcourse/commits?per_page=100) (all 57; 5 seen 2026-11-20)
- [Commit 6b1c5170, Phase D](https://api.github.com/repos/skill-node/nextcourse/commits/6b1c5170)
- [Commit af969f87, v3 pack headers](https://api.github.com/repos/skill-node/nextcourse/commits/af969f87)
- [Latest commit, composition (17 Sep 2026)](https://api.github.com/repos/skill-node/nextcourse/commits?per_page=1&sha=main)
- [README (main)](https://raw.githubusercontent.com/skill-node/nextcourse/main/README.md)
- [CLI_MANUAL.en.md](https://raw.githubusercontent.com/skill-node/nextcourse/main/CLI_MANUAL.en.md)
- [nextcourse.js (main)](https://raw.githubusercontent.com/skill-node/nextcourse/main/nextcourse.js)
- [composition/ modules: contracts, diagnostics, catalog, resolver, lock, materialize, maintenance, delivery](https://raw.githubusercontent.com/skill-node/nextcourse/main/composition/index.js)
- [nextcourse router SKILL.md](https://raw.githubusercontent.com/skill-node/nextcourse/main/.claude/skills/nextcourse/SKILL.md)
- [nextcourse-slides SKILL.md](https://raw.githubusercontent.com/skill-node/nextcourse/main/.claude/skills/nextcourse-slides/SKILL.md)
- [nextcourse-delivery SKILL.md](https://raw.githubusercontent.com/skill-node/nextcourse/main/.claude/skills/nextcourse-delivery/SKILL.md)
- [.claude/skills/README.md](https://raw.githubusercontent.com/skill-node/nextcourse/main/.claude/skills/README.md)
- [docs/domains.md](https://raw.githubusercontent.com/skill-node/nextcourse/main/docs/domains.md)
- [course.skillnode.ai](https://course.skillnode.ai)
- [AGENTS.md](https://raw.githubusercontent.com/skill-node/nextcourse/main/AGENTS.md) (also 2026-11-20)
- [nextcourse-design SKILL.md](https://raw.githubusercontent.com/skill-node/nextcourse/main/.claude/skills/nextcourse-design/SKILL.md) (also 2026-11-20)
- [course-model.js](https://raw.githubusercontent.com/skill-node/nextcourse/main/course-model.js) (also 2026-11-20)
- [check.js](https://raw.githubusercontent.com/skill-node/nextcourse/main/check.js) (also 2026-11-20)
- [package.js](https://raw.githubusercontent.com/skill-node/nextcourse/main/package.js) (also 2026-11-20)
- Carried over, accessed 2026-11-20 only: [GitHub API: repo](https://api.github.com/repos/skill-node/nextcourse), [GitHub API: contributors](https://api.github.com/repos/skill-node/nextcourse/contributors), [Demo delivery package](https://course.skillnode.ai/package/)

Failed or empty: GitHub commits page (robots.txt); CHANGELOG.md (404; none exists); six web searches for independent coverage (no relevant results).
