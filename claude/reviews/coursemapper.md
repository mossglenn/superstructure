Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#e270a0df-50e2

# Review: CourseMapper

CourseMapper (shipped as EduTool, edutool.dev), solo GitHub project lovejzzz/CourseMapper · as of 2026-11-28 (originally reviewed 2026-11-20; backfilled to v2 2026-11-28) · reviewer: Claude · Depth: Light · Type: 4. Design and mapping (borderline 16) · basis: desk research and source code; hands-on: no; Amos's notes: no · sources opened: 28 (22 new, 6 carried over) · evidence tier: B (code and project docs; no independent sources exist)

**Expected idea:** Bookmarked as map-first editing with linked editors, source-bound tasks and browser-local AI; the real value is the architecture underneath: materials as projections of one model, revision-bound review, overrides with conflict rules. · **Held?** partly: projection, merge and revision checks are in shipped code, in different forms from the spec; field audience classes and quote-vs-claim states remain spec only · **Matches queue description?** no: a teacher-material generator; the Course Map is one of ten documents.

## 1. What's different here

- **Regenerate-and-merge for derived materials (New, P-79; from code, shipped).** Items projected from a shared teaching task into lesson plans, quizzes, rubrics and assignments carry `taskId` plus a SHA-256 `taskRevision`. When the task changes, the new projection is three-way merged into the teacher's copy (base = previous projection). Arrays match by identity fields (`id`, `assessmentId`, `criterionId`, `taskId`), not index. Teacher insertions stay; teacher deletions stay deleted, but an upstream change to a deleted item is kept as a conflict for review. Conflicts persist on the material with path anchors that survive reordering, and mark it stale. This is the shipped counter-model to snapshot outputs (R-53).
- **Alignment closure as the acceptance contract for AI-authored lessons (New, P-80; from code, live only in 0.20.00).** Every example, assessment and rubric criterion in an agent's lesson bundle must name `objectiveIds`. The host rejects the bundle unless every objective has an assessment, every assessed objective has a criterion, every assessment has a criterion, and each criterion's objectives belong to the assessments it scores. Evidence refs must resolve to an exact source revision and excerpt. Authority fields (`teacherConfirmed`, `verified`, `admitted`) can't be supplied by the author.
  Applying a draft also needs a preview of its latest revision and the project's content hash (Confirms P-25).
- **Instructive failure: the clean model was rolled back with an unwanted UI (Extends R-03).** Course Studio's stable entities, versioned edits and stale-on-source-change review left production on 5 Sep 2026 with its interface; parts returned piecemeal behind the old UI.

*If it disappeared,* regenerate-and-merge with identity-keyed conflicts would be lost; no other reviewed tool keeps teacher edits through regeneration.

## 2. Snapshot

A free, local-first browser workspace that turns a course description and sources into ten editable teacher documents, in English or Chinese (project says). It sits between design mapping (type 4) and AI generators (type 16), with no learner runtime, SCORM or xAPI.

## 3. Baseline check (type 4)

| Baseline item | Status | Note |
|---|---|---|
| Objective hierarchy | Partial | Goals → lesson objectives; tasks cite objective IDs |
| Mapping to frameworks | Missing | |
| Coverage or orphan view | Partial | No view; closure is validation on AI bundles only |
| Export to documents | Present | Word, PDF, PPTX, CSV, Google, ZIP |

**Usually-missing items shipped:** a live design-to-content link (projection with stale flags and merge) and blocking checks (bundle validation; shared-task edits refused while a material holds an older source revision). Caveat: the project's own run formed a shared task in 0 of 36 development inputs, so the linked path is often not taken. Rationale stays missing.

## 4. Facts

- **Maturity:** last release v0.20.09 (22 Sep 2026). Commits still 1,899 on 28 Nov, unchanged since 20 Nov; release.json shows a 16 Nov rebuild under the same version. 0 stars.
- **License:** still none (LICENSE 404).
- **Rebuild:** deferred 8 Sep 2026 "by explicit user scope decision"; not started.
- **Source format:** `.coursemapper` JSON project file (format version 3 with authored content); exports are snapshots.

## 5. Data model

Three models coexist; only A is production.

```
# A. Production app (restored 0.18.7 + 0.19–0.20 additions) — from code
ProjectSnapshot (.coursemapper) {formatVersion 3, requiredCapabilities ['authored-content-v2'],
  courseMap {lesson fields, teachingTaskSources[] (canonical)},
  deliverables[featureId] {status, data, stale, staleConfidence, staleEdits{lessonIndices},
                           authoredContent{teacherOverride}}}
deliverable.data {items with {taskId, taskRevision: sha256}, teachingTaskSources[] (copies),
  teacherEdits, taskSyncConflicts[{path, anchors[{depth, field, value}], previous, current,
  proposed, missingTarget?, reason?}]}
FIELD_DEPENDENCIES: courseMap field → features;  DELIVERABLE_OUTBOUND_MAP: feature → features

# B. External authoring exchange (live 0.20.00; development-only since 0.20.01) — from code
Draft {revision, preview{revision}, reservation{applicationId, projectId, currentHash, expiresAt},
  application receipt (idempotency key)}
LessonBundle v1 {lessonId, objectiveIds, concepts{clientId, prerequisiteConceptIds},
  examples{objectiveIds}, assessments{objectiveIds, evaluation{kind, teacherText}},
  rubric{objectiveIds, assessmentClientIds, weightPercent, bands[4]}, lessonPlan{sessionMinutes, blocks},
  materials{assignmentBrief, teacherNotes}, uncertainties{kind}}
textBlock {text, evidenceRefs[{sourceId, sourceRevision, excerptId}]}

# C. Course Studio (retired; src/studio, kept out of production builds) — from code
Course 'edutool-course-v1' {revision, sources{id, version}, plan{goals, lessons{goalIndices, buildsOn}},
  planLessonIds (identity), lessonOrder (view), lessons{id, version, activities[Task{id, version}],
  sourceVersions, review pending|approved|stale}, runs[{promptVersion, seed, model, requestHash}],
  edits[{entityId, before, after, baseRevision}]}

# D. Spec only (ground-up design doc): MaterialEdit with stored base value, quoteResolved /
  claimSupported, audience classes public | teacher | role:<id>, one command boundary
```

- **Identity and versioning:** stable task, assessment and criterion IDs, but production lessons are keyed by `lessonNumber`; task digests and per-material stale state, not entity revisions (the Studio had both).
- **Design context:** objective IDs on tasks and bundle parts; no rationale field; typed `uncertainties` is the nearest hook.
- **Prevents:** two propagation mechanisms overlap in A (a hand-written cascade map and task projection), the "multiple mutable representations" the maintainer blames for the rebuild (Claude's reading).
- **Card check:** P-01 implemented differently (base = previous projection, not a stored base value). P-18 partial in production, full only in the retired Studio. P-22 and P-23 not found in code read; student copies use a renderer omit list for two material types and refuse activities with private role cards. P-25 shipped in the exchange, then withdrawn; "one write path" is spec only.

## 6. How it works (beyond baseline)

Describe, generate, then edit each material in its own editor; local Gemma 4 E2B plus a deterministic compiler.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Task projection, three-way merge into teacher edits, conflicts kept |
| Updating a delivered course | N/A: exports are snapshots |
| Localization and variants | One language per project; student copy as an export variant |
| Identity | Stable task, assessment and criterion IDs; lessons by number |
| How AI writes reach content | Local model via the compiler; external drafts previewed, applied against a content hash |
| How review binds to content | Source-revision checks block stale tasks |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Surface | Familiar per-document editors over a hidden model | Owner acceptance | Alignment never shown | Restoration doc |
| Change | Derived materials regenerate and merge | Edits survive upstream change | Conflict queues beside a heuristic cascade | teachingTaskContentSync.js |
| AI role | Agent proposes; host validates; teacher applies | AI can't claim review or skip alignment | Withdrawn before use | core.js; CHANGELOG |

## 8. Reversals and removals

- **Course Studio rolled back (5 Sep 2026; extends R-03).** Stated reason: the owner asked for the complete 0.18.7 interface after reviewing 0.19.0-rc.1. A build check now keeps `src/studio` out of production. *Claude's read:* the model was coupled to the redesign and lost with it; migrate the model behind the familiar UI first.
- **AI authoring and WebMCP writes withdrawn (20 Sep 2026; extends R-12).** 0.20.00 shipped 13 page tools and a private ChatGPT authoring route with stale-revision rejection. 0.20.01, the same day, kept three read-only tools; 0.20.02 removed the MCP button, leaving diagnostics at `?debug=output`. Stated reason: no separate AI authoring workflow; courses need "no MCP setup". *Claude's read:* corrects R-12; the guard existed, and the cut was product focus.
- **Hosted free model paused (R-57; by 22 Sep 2026).** The free Gemma 4 31B relay "cannot reliably serve visitors"; saved selections migrate to local. *Claude's read:* free inference allowances are not a foundation (pairs with R-17).

## 9. Against Amos's problem list (notable rows)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 2 | No single editable format | One project file; materials are projections | courseStore, authorLayer |
| 3 | SMEs can't see alignment | Enforced as IDs, never shown | Bundle schema |
| 8 | Objectives unused | Required on every assessment and criterion in AI bundles | core.js |
| 10 | Syllabus drifts | Regenerate-and-merge across ten materials | teachingTaskContentSync.js |

Nothing notable on: 1a–1g, 4, 5, 6, 7 (snapshots), 9.

## 10. Distribution and standing

None: 0 stars, no coverage, no license.

## 11. What users say

None found (rechecked 2026-11-28).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-79, P-80; extends P-01, P-18, P-23, P-25; P-22 stays spec only; R-03 and R-12 refined; R-57.
- **Pitfalls:** shipping a model migration inside a UI redesign; two propagation mechanisms side by side; no license.
- **Feature scope:** alignment-closure check on AI-submitted lessons or item sets, with review fields only the host sets · v1 · cheap, and it holds AI output to backward design (Claude's lean, from CourseMapper backfill).
- **ADR candidates:** new evidence for "Regenerating derived documents: merge, lock or overwrite hand edits": a working merge rule · Tool (Claude's lean, from CourseMapper backfill).
- **Open questions:** "What is the editing surface?": the whole UI was rolled back, with the model riding along, and the old UI later took the model back. "Should AI and MCP writes be proposals?": EduTool built the guarded path and still withdrew it.

## 13. Gaps

- No hands-on use; edutool.dev reachable only via release.json.
- GitHub trees are robots-blocked; code read by guessed raw paths; `plugins/coursemapper-authoring` not reached. P-22/P-23 absences mean "not found in files read".
- Whether the 16 Nov deploy holds later commits, and how often projects carry shared tasks, is unverified.

## 14. Sources

Accessed 2026-11-28 unless marked.

- [GitHub: lovejzzz/CourseMapper](https://github.com/lovejzzz/CourseMapper) (2026-11-20, 2026-11-28)
- [README.md](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/README.md) (2026-11-20, 2026-11-28)
- [CHANGELOG.md](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/CHANGELOG.md) (2026-11-20, 2026-11-28)
- [package.json](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/package.json) (2026-11-20, 2026-11-28)
- [EduTool ground-up design and implementation handoff](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/docs/edutool-ground-up-design.en.md) (2026-11-20, 2026-11-28)
- [edutool.dev](https://edutool.dev/) (metadata only, 2026-11-20)
- [edutool.dev release.json](https://edutool.dev/release.json)
- [docs/interface-restoration.zh-CN.md](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/docs/interface-restoration.zh-CN.md)
- [docs/v0.20.0-implementation.zh-CN.md](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/docs/v0.20.0-implementation.zh-CN.md) (searched only)
- [src/studio/domain.ts](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/studio/domain.ts)
- [src/studio/storage.ts](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/studio/storage.ts)
- [vite.studio.config.ts](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/vite.studio.config.ts)
- [lesson-bundle.schema.json](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/authoringCore/contracts/lesson-bundle.schema.json)
- [tools.proposed.json](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/authoringCore/contracts/tools.proposed.json)
- [authoringCore/core.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/authoringCore/core.js)
- [authoringCore/authorLayer.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/authoringCore/authorLayer.js)
- [scripts/authoring/buildValidators.mjs](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/scripts/authoring/buildValidators.mjs)
- [server/authoring/start.mjs](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/server/authoring/start.mjs)
- [server/authoring/app.mjs](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/server/authoring/app.mjs)
- [teachingTaskContentSync.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/teachingTaskContentSync.js)
- [compilerTeachingTaskProjection.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/compilerTeachingTaskProjection.js)
- [syncDependencies.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/syncDependencies.js)
- [model/courseStore.jsx](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/model/courseStore.jsx)
- [materialOverlay.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/materialOverlay.js)
- [courseBlueprintCompiler.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/courseBlueprintCompiler.js) (imports and exports only)
- [exporters/docxExporter.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/exporters/docxExporter.js)
- [exporters/bulkDocxExporter.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/exporters/bulkDocxExporter.js)
- [packageZipExporter.js](https://raw.githubusercontent.com/lovejzzz/CourseMapper/main/src/lib/packageZipExporter.js)

Failed: LICENSE and LICENSE.md (404); GitHub tree pages for `src` and `plugins/coursemapper-authoring` (robots-disallowed); edutool.dev from the shell (proxy 403); guessed paths under `src/model`, `docs/architecture.md`, `docs/export-parity.md` and `plugins/coursemapper-authoring` (404). Two web searches for practitioner coverage found nothing relevant.
