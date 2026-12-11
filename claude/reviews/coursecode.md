Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#4ff294f2-0281

# Review: CourseCode

CourseCode Framework (GitHub `course-code-framework/coursecode`; author Seth Vincent; plugin and CourseCode Cloud by Lakeside Labs LLC; npm `coursecode`) · as of 2026-11-30 · reviewer: Claude · depth: Light · tool type: 6. AI-first frameworks and runtimes · basis: desk research and source code (npm tarball 0.4.5, raw repo files, npm registry); hands-on no; Amos's notes no · 45 sources opened (36 new: 10 pages plus 26 files read in the 0.4.5 tarball; 9 carried over, 3 of them re-opened) · evidence tier: B (code and project docs only; no independent sources exist) · backfilled to v2 2026-11-30 from the 2026-11-20 review

**Expected idea:** An open-source course framework built for Claude Code, Codex and MCP tools: the AI writes the course as inspectable JavaScript and config files, then previews, lints and tests it through a built-in MCP server and builds cmi5 (the default), SCORM or LTI. The closest existing example of "AI writes against a framework, content as files". · **Held?** yes · **Matches queue description?** yes (one correction: the outline gate is prompt text plus a file-exists test, not an enforced stage)

## 1. What's different here

- **The agent plays the course as a learner before packaging (New, P-106).** 16 MCP tools drive the running preview through a learner's controls. `coursecode_assessment` starts, answers and submits graded tests, unanswered-questions dialog included. `coursecode_state` returns the LMS data model (score, completion, success, objectives, bookmark) plus the last 20 LMS API calls. Every tool declares whether it writes (0.4.0). The shipped `review` skill uses them to check scoring and completion against the answers the agent gave (from code and skills). This is the idea that would be lost.
- **A next-step oracle computed from project files (New, P-107).** `coursecode_workflow_status` derives stages 0–5 from which files exist (raw and converted references, `COURSE_OUTLINE.md`, slides, config) and a fresh lint run, and returns the next action, a recommended tool and stage instructions. *Correction:* the outline's existence counts as approval. Approval itself lives only in the `outline` skill's prompt (Extends P-28).
- **Saved learner state reconciled on update (Extends P-42, P-38; counter-evidence).** Saved state records `metadata.version`. When it changes, in-progress assessment sessions and practice responses are cleared, while attempts, pass status and scores are kept. Separately, a short question-set signature lets fixed-order tests keep answers when questions were only appended, and restart otherwise (0.2.0, 28 Oct 2026; from code). P-42 says nothing computes learner impact from the change itself; this signature does, for one case.
- **Instructive failure: LMS identity from the title (R-94).** Course and AU IDs come from `metadata.identifier` if set, else from the title, so a rename re-keys the course in every LMS. Before 0.2.0 the packager ignored `identifier`, and courses whose titles had no ASCII letters all shared the ID `course`.

## 2. Snapshot

This is an MIT Node framework that a coding agent drives to write, check and package SCORM, cmi5 and LTI courses. It has one maintainer, 7 stars and about 1,650 npm downloads a month (Oct–Nov 2026), with no named users. A paid hosting service sits beside it.

## 3. Baseline check (type 6)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Content as files in a repo | Present | JS slide modules, a config literal, CSS |
| AI authoring guide or skills | Present | AGENTS.md, 6 skills copied into projects (0.4.5), DATA_MODEL.md "for AI agents" |
| One source, several standards | Present | SCORM 1.2/2004, cmi5, LTI 1.3, single HTML file |
| Validator plus axe checks | Partial | Its own linters, not axe; see 6 |

Usually missing: **learning objectives distinct from tracking objectives**, still missing. The outline guide calls learning objectives "for human understanding" that "should align with the tracked objectives"; nothing links them. **Designer-readable surface**, missing. **Users**, partial (downloads only, likely inflated by the npx launcher; Claude's inference). No review lens.

## 4. Facts

- **Maturity:** 64 npm versions from 0.1.0 (14 Feb 2026) to 0.4.5 (6 Nov 2026), none since. *Correction:* not "two public releases"; the CHANGELOG skips most 0.1.x releases and has a stray 0.2.0 dated 2 Feb 2026. GitHub: 116 commits, 7 stars, unchanged since Nov 20 (possibly cached).
- **Pricing (vendor):** Cloud Starter is free (1 hosted course, preview links kept 7 days); Designer $19/month (25 courses, 5 team members, LTI/cmi5/SCORM-proxy delivery, GitHub App); Studio $99/month (unlimited) (coursecodecloud.com, 2026-11-30).
- **Output:** one SCO or one AU per course; SCORM 2004 declares no objectives in the manifest (from code).

## 5. Data model

```
# Authoring source (template course-config.js and docs, 0.4.5)
courseConfig {metadata {title, identifier? (absolute IRI; else derived from title), version, language (one)},
  objectives[{id, description, criteria? {slideVisited|allSlidesVisited|timeOnSlide|flag|allFlags + refs},
              initialCompletion, initialSuccess}],
  scoring {type average|weighted|minimum|maximum|custom, sources ['assessment:<id>' | 'objective:<id>']},
  structure[section {id, menu, children[]} | slide {id, component '@slides/<file>.js', engagement {required,
            requirements[]}, navigation {gating {mode, conditions[objectiveStatus|assessmentStatus|...]}}}
            | assessment {id, ...}]}
slides/<id>.js   export render(_root, context) -> DOM; export narration; assessments export config
assessment config {id (= slide id, lint error if not), assessmentObjective? (one objective ID),
  settings {passingScore 0-100, randomize..., attempts...}, questions[] | questionBanks[{id, selectCount, questions[]}]}
question {id (author string, unique course-wide: lint error), type, prompt, weight, choices|blanks|...,
          correctAnswer, feedback {correct, incorrect}}   # no per-question objective
COURSE_OUTLINE.md  prose design doc; learning objectives as text; read by agents only

# Learner record (DATA_MODEL.md, state-validation.js, drivers)
suspend_data (lz-string) {_meta {schemaVersion, courseVersion, createdAt}, navigation {visitedSlides[slideId]},
  engagement {[slideId]: ...}, interactionResponses {[interactionId]: {response, submitted}},
  assessment_<id> {summary {attempts, passed, lastResults}, session {responses by position,
     selectedQuestions[questionId], qsig}, discardedAttempts[]}, flags, objectives* , interactions*}
  * SCORM: cmi.objectives.n / cmi.interactions.n instead
interaction record id = <assessmentId>_<questionId>_attempt-<n>, objectives [assessmentObjective]
cmi5/xAPI activity IDs = <AU activityId>/{objectives|interactions|assessments|slides}/<id>
cmi5 course id = identifier || urn:coursecode:<title-slug>; AU id = <course id>/au/1
```

- **Identity:** slides, objectives, assessments and questions carry author-set string IDs, so they survive reorder, and saved state is pruned by ID (from code). Renaming an ID re-keys it silently. Course identity follows the title unless `identifier` is set, and lint warns only for non-ASCII titles. Interaction IDs change with every attempt.
- **Versioning:** git plus an author-bumped `metadata.version` that the runtime reads. Saved-state schema migrations go through `STATE_MIGRATIONS`. No content revision reaches LMS records.
- **Variants:** none; one `language`.
- **Design context:** only tracking objectives are records. Their criteria measure exposure (visits, time, flags) or one assessment's pass. Every question in an assessment reports that assessment's single objective. *Correction:* the old review said no item-to-objective link exists; there is one at assessment grain (from code).

## 6. How it works

- **QA:** a runtime linter in the dev preview errors on missing alt text, empty headings and more than one h1, warns on contrast, target size and font size, and halts preview start-up on errors. *Correction:* the old review said docs showed no enforcement. The static linter errors on dangling objective, assessment and gating references and on duplicate IDs. `coursecode lint` exits 1, but a generated project's `build` runs ESLint and Vite, not the course linter (from code; the framework guide's "errors fail the build" describes the framework's own build).
- **AI:** writes files directly. Review is the agent's findings list grouped Blocking, Should fix and Polish (prompt only).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | None beyond JS imports |
| Updating a delivered course | Re-upload, or a Cloud or proxy pointer; version bump clears in-progress work, keeps results |
| Localization and variants | None |
| Identity of items and records | Author strings; course ID from title unless set |
| How AI writes reach content | Direct file edits; preview Edit Mode writes text back |
| How review or sign-off binds to content | Chat approval, not stored |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Author | AI agent, human approves | Fast; agent verifies itself | Designers can't read slides | Skills |
| Design context | Tracking objectives linked and checked; learning objectives as prose | Gating and LMS data work | Alignment unverifiable | Outline guide |
| Delivery | Package, with hosted pointer optional | Works in any LMS | LTI needs a backend (R-93) | CHANGELOG 0.1.54 |
| Check gate | Linter reports; agent decides | Simple build | Packages can ship with lint errors | build.js |

## 8. Reversals and removals

- **R-92 Hosted and desktop routes demoted for "your own agent" (0.3.0 and 0.4.2, 28–29 Oct 2026).** Cloud became "optional", and Desktop, a GUI with its own AI chat (user's API key), is "no longer promoted and may not receive further releases" (desktop FAQ). No reason given. Same direction as R-62 (nextcourse); the Cloud page still links Desktop.
- **R-93 LTI 1.3 moved to a trusted backend (0.1.54, 10 Jul 2026).** The browser "no longer treats raw launch parameters as trusted claims"; client tokens left course config. Lesson: one static package can't deliver LTI.
- **R-94** (section 1). IE11 and legacy bundles were also removed (0.1.54).

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives unused | Tracking objectives gate and report; learning objectives are prose | Outline guide |
| 9 | QA manual | Agent-run learner walkthroughs, linters | MCP, skills |
| 10 | Syllabus drifts | `review` compares structure to the outline by prompt only | review SKILL.md |

Nothing new on: 1a–1g (files, CSS, MIT, still slides), 2–7.

## 10. Distribution and standing

MCP Registry, Claude Code and Codex plugins, npm; no named users.

## 11. What users say

None found (search 2026-11-30).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-106, P-107 (new); extends P-28, P-42, P-38, P-46; reversals R-92 to R-94.
- **Pitfalls:** identity derived from display text; an approval that exists only as a file; a linter the build doesn't run.
- **Feature scope:** saved-state reconciliation on update (declared version clears in-progress work and keeps earned results; append-only question changes keep answers) · Later, designed for in v1 · (from CourseCode backfill).
- **ADR evidence:** the "Saved-state format keyed by stable IDs and versioned" candidate now has a shipped example, the opposite of tessera, which discards progress on reorder.
- **Open questions:** new evidence for "Build a hosted delivery layer…" (R-93) and "Could v1 be built solo…" (64 releases in nine months).

## 13. Gaps

- No hands-on run; build and lint behaviour rests on reading code.
- GitHub API blocked: commits, contributors and issues unverified; the repo page may be cached.
- No stated reason for demoting Desktop; Cloud analytics and update semantics undocumented.
- No independent or practitioner sources.

## 14. Sources

Accessed 2026-11-30 unless marked.
- [npm registry: coursecode](https://registry.npmjs.org/coursecode) (64 versions, dates, maintainer)
- [npm tarball coursecode-0.4.5](https://registry.npmjs.org/coursecode/-/coursecode-0.4.5.tgz), read in it: framework/docs/DATA_MODEL.md, COURSE_OUTLINE_GUIDE.md, USER_GUIDE.md, FRAMEWORK_GUIDE.md (linter sections); template/course/course-config.js, slides/example-final-exam.js, template package.json and vite.config.js; lib/manifest/cmi5-manifest.js, scorm-2004-manifest.js, xml-utils.js; lib/build-linter.js, validation-rules.js, build.js, authoring-api.js, mcp-server.js, mcp-prompts.js, bin/cli.js; framework/js/dev/runtime-linter.js, state/state-validation.js, drivers/cmi5-driver.js, assessment/AssessmentActions.js, managers/interaction-manager.js; plugin/skills outline, build-slides and review SKILL.md
- [package.json (main)](https://raw.githubusercontent.com/course-code-framework/coursecode/main/package.json)
- [README.md (main)](https://raw.githubusercontent.com/course-code-framework/coursecode/main/README.md)
- [npm downloads API, Aug–Nov 2026](https://api.npmjs.org/downloads/range/2026-08-01:2026-11-29/coursecode)
- [coursecodeframework.com](https://coursecodeframework.com/)
- [CourseCode Cloud page](https://coursecodeframework.com/cloud/)
- [coursecodecloud.com (pricing)](https://coursecodecloud.com)
- [coursecodedesktop.com](https://coursecodedesktop.com)
- [CourseCode Desktop FAQ](https://coursecode-desktop-site.pages.dev/faq/)
- [Web search for independent coverage](https://coursecode-sites.pages.dev/) (only project pages and an unrelated project returned)
- [GitHub repo and README](https://github.com/course-code-framework/coursecode) (2026-11-20; re-opened 2026-11-30)
- [CHANGELOG.md](https://github.com/course-code-framework/coursecode/blob/main/CHANGELOG.md) (2026-11-20; re-opened raw 2026-11-30)
- [COURSE_AUTHORING_GUIDE.md](https://github.com/course-code-framework/coursecode/blob/main/framework/docs/COURSE_AUTHORING_GUIDE.md) (2026-11-20; re-read in tarball 2026-11-30)
- [COURSE_OUTLINE_TEMPLATE.md](https://github.com/course-code-framework/coursecode/blob/main/framework/docs/COURSE_OUTLINE_TEMPLATE.md) (2026-11-20)
- [Docs home](https://coursecodeframework.com/docs) (2026-11-20)
- [User guide](https://coursecodeframework.com/docs/user-guide) (2026-11-20)
- [Open course authoring page](https://coursecode-sites.pages.dev/open-course-authoring/) (2026-11-20)
- [Maintainer blog, 2026-05-11](https://coursecode-sites.pages.dev/blog/open-source-ai-first-scorm-authoring/) (2026-11-20)
- [ecosyste.ms project record](https://awesome.ecosyste.ms/projects/github.com%2Fcourse-code-framework%2Fcoursecode) (2026-11-20; stale mirror)

Failed: GitHub REST API (403, not enabled for this run); api.npmjs.org and ecosyste.ms APIs through curl (proxy 403; downloads read through WebFetch instead); GitHub HTML through curl (403).
