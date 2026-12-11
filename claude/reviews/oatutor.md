Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#d7caadb0-2c98

# Review: OATutor

OATutor from the UC Berkeley CAHL lab (Zachary Pardos) · as of 2026-11-28 (originally reviewed 2026-11-22; backfilled to v2 2026-11-28) · reviewer: Claude · Light · type 11, Intelligent tutoring and adaptive tutor authoring · basis: desk research plus source code and content files; hands-on: no; Amos's notes: no · 63 sources opened (47 new or re-opened, 16 carried over) · evidence tier B

**Expected idea:** Open-source adaptive tutor (BKT, A/B testing, LTI) whose problems, hints and scaffolds live as structured JSON in a separate content repo: content as data plus a research loop. · **Held?** partly (no loop back into the skill model shows in content) · **Matches queue description?** yes

## 1. What's different here

- **Experiment arms declared in content, not code** (since 15 Aug 2026). A meta-lesson in `coursePlans.json` wraps lesson variants that share a lesson `id`, so problems and mastery stay on one key, and differ in any field. A hash of the LMS user ID assigns each student to an arm that holds across devices. Meta-lessons nest into arm × sequence designs (docs and code). This is the closest shipped match yet to Amos's "variants composed into conditions". **Extends P-44** (overturns "configured in code").
- **A declared help-evidence policy, with an AI judge.** Lessons or courses set `hint_penalty_mode` and `chat_penalty_mode` to Never, OnOpen or AnswerReveal. OnOpen: the next graded answer after help earns no mastery credit. AnswerReveal: credit is lost only if the bottom-out hint opens or a small-model judge rules the AI tutor gave the answer away (code, Aug–Sep 2026). **New P-81.**
- **AI tutor configuration as lesson data.** Prompt file, model, display mode and grounding documents are lesson or course fields, so they are versioned and can vary by arm. The tutor sees problem text, hints viewed and skill mastery, but no objective text. **New P-82.**
- **Most instructive failure: the generator overwrites what people add.** Rebuilding lesson entries from the sheets dropped chat settings, which were restored on 4 Oct 2026. Every skill the generator processes gets placeholder BKT parameters (0.1 each), and all 1,247 shipped skills carry them, though the docs say "empirically determined". **R-58**
- The AI evaluation chain still stands out (**Confirms P-31**). No 2025–2026 OATutor study of generated content was found.

## 2. Snapshot

A React tutor (MIT) whose content is CC BY JSON generated from typed Google Sheets. It serves researchers and California courses, and has run as "2.0" with an LLM tutor since mid-2026.

## 3. Baseline check (type 11)

| Baseline item | Status | Note |
|---|---|---|
| Steps with expected answers | Present | |
| Graded hints on steps | Present | Pathways with dependencies |
| Skills at step level drive selection | Present | Placeholder parameters |
| Misconception feedback | Missing | Correctness only |
| Research-grade logs | Present | Treatment, skills, build commit |
| LTI | Present | LTI 1.1-style passback (inferred from code) |

Usually missing: objectives above skills are partial (skill names are often slugged OpenStax objectives); stable skill identity is missing. Lens: depth on the sheet and data models.

## 4. Facts

- **Maturity (2026-11-28):** 286 stars, 166 forks, 1,063 commits, no releases, last commit 13 Nov 2026. Content: 23 courses, 683 lesson entries, 18,113 tagged steps.

## 5. Data model

```
Google Sheet (one tab = one lesson; rows typed problem|step|hint|scaffold;
  columns Problem Name, Title, Body Text, Answer, answerType, HintID, Dependency,
  mcChoices, Images, Alt Text, Parent, OER src, openstax KC, KC, Taxonomy,
  Variabilization, Meta; hidden "Lesson ID")                    [documented: Tooling README; from code: lesson.py]
  └─ generator (content_script) ──► content repo (git submodule of the app)

Problem {id = "a" + sha1(tab name)[:6] + Problem Name,                       [from code: create_dir.py]
         title, body, variabilization, oer, license, lesson, lessonId, courseName}   [from content files]
  └─ Step {id = problem id + letter by position (a, b, c…),                   [from code: create_content.py]
           stepAnswer[], problemType TextBox|MultipleChoice,
           answerType numeric|string|algebra, choices[], variabilization, pacedSpeech?}
       └─ <stepId><Name>Pathway.json = ordered [ {id = stepId-h<n> (author-entered, unique per step),
            type hint|scaffold|solution, dependencies [positions], text, hintAnswer?, oer, license} ]
skillModel.json      {stepId: [kc name]}        18,113 steps; 96% one KC; 1,247 names   [from content files]
bkt-params/*.json    {kc name: {probMastery, probTransit, probSlip, probGuess}}
                     all 0.1; experimental file identical; rewritten per run           [content files; lesson.py]
coursePlans.json     [Course {courseName, language, chat_prompt, chat_model, office_hours,
                       *_penalty_mode, lessons[], metaLessons[]?}]                     [content files; docs]
  Lesson {id (shortuuid, stored in sheet), metaId?, name, displayName?,
          learningObjectives {kc: threshold} (generator default 0.85; all 0.95 since 13 Nov 2026),
          flags (giveStuHints, allowDynamicHint, …), chat_display_mode Off|Window|Full,
          chat_prompt (file name), chat_documents[], chat_model,
          hint_penalty_mode | chat_penalty_mode  Never|OnOpen|AnswerReveal}           [content files; code]
  MetaLesson {id, order random|sequence, choose "1"|"all", lessons [metaId | metaLesson id]}  [documented]
Log row (Firestore) {siteVersion "2.0", siteCommitHash, oats_user_id, treatment, study_id?,
          course_id, lms_user_id, lis_result_sourcedid, problemID, stepID, hintID,
          lesson, knowledgeComponents, …}; chatSessions / chatHistory {sessionId, problemId, stepId}  [from code: Firebase.js]
```

- **Identity:** lesson IDs are random and kept in a sheet cell, so they survive renames, but copying a tab copies them too. Two Data 8 lessons share one ID; Mission College reuses 57 OpenStax lesson IDs (content files; the copying explanation is inferred). Problem and step IDs derive from tab name, problem name and step position. A rename or an inserted step therefore re-keys the skill map and logs, with no record (inferred from code).
- **Versioning:** git only. Logs carry the app build commit, which pins the content submodule (Claude's inference).
- **Integrity:** objectives, step tags and parameters join on name strings, with no build check. Per the docs, a miss renders a blank page. Eight lessons name 10 skills that have no parameters (runtime effect unverified).
- **Design context:** the skill name is the objective, often a slugged OpenStax statement (`use_the_vertical_line_test`).
- **Variants:** arms share a lesson `id`. Language is set per course, and Matematik 4 is a separate copy.

## 6. How it works

- **Authoring:** sheets → generator → JSON. Incremental runs compare per-tab MD5 hashes (code). Format errors go back into the sheet; Selenium tests answers; learner reports sync beside source rows (carried over).
- **Data back to design:** logs support offline skill-model work, but no refined parameters have reached the content.
- **AI:** an LLM tutor (`gpt-4o` default), the answer-reveal judge (`gpt-4o-mini`) and a dynamic-hint template, with no review gate. Carried-over studies: 30–32% of ChatGPT hints failed screening until self-consistency cut failures to 0–13%, and gains matched human help (PLOS ONE 2024).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Same lesson ID in several courses |
| Updating a delivered course | Redeploy; progress keyed by lesson ID |
| Localization and variants | Copies per language |
| Identity of items and records | Lessons stored; problems and steps derived |
| How AI writes reach content | Not at runtime |
| How review or sign-off binds to content | None beyond git |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Surface | Typed sheet compiled to JSON | Familiar grid, diffable output | Non-sheet fields lost on rebuild | lesson.py |
| Design context | Skill name plus threshold | Read at runtime | No objective text or rationale | coursePlans.json |
| AI role | Generates live; a second model checks | Adaptive help | Unreviewed output; judge errors move mastery | agent-logic.mjs |
| Experiment | Arms as content data | Studies without code | Misconfiguration fails silently | META_LESSONS.md |

## 8. Reversals and removals

- **R-58 A rebuild drops hand-authored fields (instructive failure).** A content update removed chat prompts, models, documents and penalty modes, restored 4 Oct 2026 (commit 3e43f50e). META_LESSONS.md gives the same warning for `metaLessons`. The generator's 0.85 mastery default became 0.95 for all lessons on 13 Nov 2026. No reason stated. Claude's read: if a build rewrites a whole file, every authored field needs a home in the source or a merge rule.
- **R-59 Random per-browser assignment replaced by deterministic assignment.** `userID % 2` on a browser-stored random ID gave way to hashing the LMS user ID (meta-lessons, 15 Aug 2026). Stated reason: a new device or a cleared cache switched students' conditions.
- **LTI middleware** moved from Express/LevelDB to AWS code (23 Jul 2024, "for organization"). The README still describes Express, so this is drift, not a stated reversal.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 2 | No single editable format | Sheets are the source, yet some fields live only in JSON | R-58 |
| 8 | Objectives unused | Inverted: default thresholds drive selection | lesson.py |

Nothing notable on: 1a–1g, 3–7, 9, 10.

## 10. Distribution and standing

A research network plus pilots: Berkeley, SJSU, Mission College, Calbright and KTH, and an AI-FAST selection in May 2025. No adoption figures.

## 11. What users say

Nothing beyond project-authored studies.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-81, P-82; extends P-44, P-30; confirms P-20, P-31; R-58, R-59.
- **Pitfalls:** IDs derived from names and positions; regenerating files people also edit; string joins without checks; placeholder parameters presented as calibrated.
- **Feature scope:** experiment arms as variant records, assigned deterministically, with the arm logged · Later, designed for in v1. Help-evidence policy within the mastery rule · Later. (Claude's lean, from OATutor backfill.)
- **ADR candidates:** new evidence for "regenerating derived documents: merge, lock or overwrite hand edits" and for "mastery rule as a named, versioned policy" (Armature; Claude's lean, from OATutor backfill).
- **Open question (new, from OATutor backfill):** should AI tutor configuration (prompt, model, grounding sources) be a versioned design record linked to objectives? Claude's lean: yes.

## 13. Gaps

- No hands-on use, so the effects of the blank-page failures and missing parameters are inferred.
- Meta-lesson arm logging is documented, but `Firebase.js` doesn't show it.
- The LTI version is inferred; the Lambda handler and prompt files went unopened.
- The CHI '23 paper and an IJAIED 2025 article failed to load.

## 14. Sources

New, accessed 2026-11-28:
- [OATutor README (raw, main)](https://raw.githubusercontent.com/CAHLR/OATutor/main/README.md) (re-read)
- [META_LESSONS.md](https://raw.githubusercontent.com/CAHLR/OATutor/main/META_LESSONS.md)
- [src/config/config.js](https://raw.githubusercontent.com/CAHLR/OATutor/main/src/config/config.js)
- [src/App.js](https://raw.githubusercontent.com/CAHLR/OATutor/main/src/App.js)
- [package.json](https://raw.githubusercontent.com/CAHLR/OATutor/main/package.json)
- [.gitmodules](https://raw.githubusercontent.com/CAHLR/OATutor/main/.gitmodules)
- [src/components/Firebase.js](https://raw.githubusercontent.com/CAHLR/OATutor/main/src/components/Firebase.js)
- [src/util/deterministicBranchAssignment.js](https://raw.githubusercontent.com/CAHLR/OATutor/main/src/util/deterministicBranchAssignment.js)
- [src/util/helpPenaltyMode.js](https://raw.githubusercontent.com/CAHLR/OATutor/main/src/util/helpPenaltyMode.js)
- [src/util/officeHours.js](https://raw.githubusercontent.com/CAHLR/OATutor/main/src/util/officeHours.js)
- [src/components/problem-layout/Problem.js](https://raw.githubusercontent.com/CAHLR/OATutor/main/src/components/problem-layout/Problem.js)
- [src/tools/preprocessProblemPool.js](https://raw.githubusercontent.com/CAHLR/OATutor/main/src/tools/preprocessProblemPool.js)
- [plan.MD (AI agent and BKT notes)](https://raw.githubusercontent.com/CAHLR/OATutor/main/plan.MD)
- [aws/aiAgentGeneration/index.mjs](https://raw.githubusercontent.com/CAHLR/OATutor/main/aws/aiAgentGeneration/index.mjs)
- [aws/aiAgentGeneration/agent-logic.mjs](https://raw.githubusercontent.com/CAHLR/OATutor/main/aws/aiAgentGeneration/agent-logic.mjs)
- [old-lti-middleware/package.json](https://raw.githubusercontent.com/CAHLR/OATutor/main/old-lti-middleware/package.json)
- [OATutor-Content README](https://raw.githubusercontent.com/CAHLR/OATutor-Content/main/README.md)
- [coursePlans.json](https://raw.githubusercontent.com/CAHLR/OATutor-Content/main/coursePlans.json)
- [skillModel.json](https://raw.githubusercontent.com/CAHLR/OATutor-Content/main/skillModel.json)
- [defaultBKTParams.json](https://raw.githubusercontent.com/CAHLR/OATutor-Content/main/bkt-params/defaultBKTParams.json) and [experimentalBKTParams.json](https://raw.githubusercontent.com/CAHLR/OATutor-Content/main/bkt-params/experimentalBKTParams.json)
- Problem [ac76c6fbay1.json](https://raw.githubusercontent.com/CAHLR/OATutor-Content/main/content-pool/ac76c6fbay1/ac76c6fbay1.json), step [ac76c6fbay1a.json](https://raw.githubusercontent.com/CAHLR/OATutor-Content/main/content-pool/ac76c6fbay1/steps/ac76c6fbay1a/ac76c6fbay1a.json), pathway [ac76c6fbay1aDefaultPathway.json](https://raw.githubusercontent.com/CAHLR/OATutor-Content/main/content-pool/ac76c6fbay1/steps/ac76c6fbay1a/tutoring/ac76c6fbay1aDefaultPathway.json)
- [OATutor-Tooling README (canonical)](https://raw.githubusercontent.com/CAHLR/OATutor-Tooling/main/README.md)
- Tooling scripts: [lesson.py](https://raw.githubusercontent.com/CAHLR/OATutor-Tooling/main/content_script/lesson.py), [process_sheet.py](https://raw.githubusercontent.com/CAHLR/OATutor-Tooling/main/content_script/process_sheet.py), [create_dir.py](https://raw.githubusercontent.com/CAHLR/OATutor-Tooling/main/content_script/create_dir.py), [create_content.py](https://raw.githubusercontent.com/CAHLR/OATutor-Tooling/main/content_script/create_content.py), [validate_problem.py](https://raw.githubusercontent.com/CAHLR/OATutor-Tooling/main/content_script/validate_problem.py), [final.py](https://raw.githubusercontent.com/CAHLR/OATutor-Tooling/main/content_script/final.py)
- [CAHLR/OATutor on GitHub](https://github.com/CAHLR/OATutor) (re-read) and [CAHLR/OATutor-Tooling on GitHub](https://github.com/CAHLR/OATutor-Tooling)
- [Tooling content_script listing (GitHub API)](https://api.github.com/repos/CAHLR/OATutor-Tooling/contents/content_script)
- GitHub API commit lists: [OATutor recent](https://api.github.com/repos/CAHLR/OATutor/commits?per_page=40), [META_LESSONS.md](https://api.github.com/repos/CAHLR/OATutor/commits?path=META_LESSONS.md), [config.js](https://api.github.com/repos/CAHLR/OATutor/commits?path=src/config/config.js&per_page=15), [helpPenaltyMode.js](https://api.github.com/repos/CAHLR/OATutor/commits?path=src/util/helpPenaltyMode.js&per_page=10), [old-lti-middleware](https://api.github.com/repos/CAHLR/OATutor/commits?path=old-lti-middleware&per_page=10), [OATutor-Content recent](https://api.github.com/repos/CAHLR/OATutor-Content/commits?per_page=30)
- [OATutor.io](https://www.oatutor.io/)
- [Pardos and Bhandari, PLOS ONE 2024 (eScholarship PDF)](https://escholarship.org/content/qt42x5f0tm/qt42x5f0tm.pdf?t=ser7os)
- [Crossref: Pardos and Bhandari, "Temperature is All You Need" (EC-TEL 2025)](https://api.crossref.org/works/10.1007%2F978-3-032-03873-9_28)
- [Liu et al., LLM course assistants (arXiv 2509.08862; cites OATutor only)](https://arxiv.org/pdf/2509.08862v1)
- [Tonga et al., hint generation (arXiv 2411.03495; not OATutor, unused)](https://arxiv.org/html/2411.03495v1)
- [The 74 via Stacker, Eedi/LearnLM RCT (Jan 2026; not OATutor, unused)](https://stacker.com/stories/technology/ai-tutors-little-human-help-offer-reliable-instruction-study-finds)

Carried over, accessed 2026-11-22: [CAHLR/OATutor-Content on GitHub](https://github.com/CAHLR/OATutor-Content); [OATutor demo site](https://cahlr.github.io/OATutor/); [OATutor-Tooling mirror](https://gh.r-mj.com/CAHLR/OATutor-Tooling); [OATutor: For Teachers](https://cahlr.github.io/OATWeb/teachers.html); [L@S 2023 tutorial](https://cahlr.github.io/OATWeb/las.html); [Digital Futures KTH tutorial (Sept 2023)](https://www.digitalfutures.kth.se/event/tutorial-introducing-an-open-source-adaptive-tutoring-system-to-accelerate-learning-sciences-experimentation/); [Never Work in Theory (2023-05-07)](https://neverworkintheory.org/2023/05/07/open-source-adaptive-tutoring-system.html); [Berkeley BSE article](https://bse.berkeley.edu/leveraging-ai-improve-adaptive-tutoring-systems); [UC Open 2026 talk](http://ucospo.net/events/uc-open-2026/talks/open-source-adaptive-tutoring-for-uc-stem/); [arXiv 2302.06871](https://arxiv.org/abs/2302.06871); [Stanford SCALE: PLOS ONE 2024 summary](https://scale.stanford.edu/publications/chatgpt-generated-help-produces-learning-gains-equivalent-human-tutor-authored-help); [DOAJ: psychometrics of ChatGPT questions (Dec 2024)](https://doaj.org/article/eac7a747885b4416ac405d13b03face0); [PromptHive (arXiv 2410.16547)](https://arxiv.org/html/2410.16547v1); [Moore et al. (arXiv 2405.20526; context only)](https://arxiv.org/pdf/2405.20526v1.pdf); [Groher et al. (arXiv 2604.11836; unused)](https://arxiv.org/html/2604.11836v1); [LearnLM/Eedi (arXiv 2512.23633; unused)](https://arxiv.org/html/2512.23633v1).

Failed fetches (2026-11-28): github.com commits and tree pages (robots), ACM DL CHI '23 paper, Springer IJAIED s40593-025-00505-6, several guessed raw paths (404).
