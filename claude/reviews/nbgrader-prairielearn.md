Snapshot as of 2026-12-02. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#068fb443-d5c6

# Review: nbgrader and PrairieLearn

nbgrader (Project Jupyter, open source; 0.1.0 Jul 2015, 0.9.6 on 30 Sep 2026) and PrairieLearn (PrairieLearn Inc., open source, from UIUC; hosted and self-hosted) · as of 2026-12-02 · reviewer: Claude · depth: Light, adjacent lens, two tools in one review · tool type: Adjacent fields map, "Notebooks and CS courseware" (first review of the row); PrairieLearn also checked against type 5 · basis: desk research (source code, database table dumps, docs, changelog, vendor blog, one project-authored paper); hands-on: no; Amos's notes: no · 47 sources opened · evidence tier: B (primary code and docs; no independent evidence beyond project-authored research)

**Expected idea:** Student versions generated from instructor source; question variants generated from code · **Held?** yes, and further: PrairieLearn placements override typed question parameters, frozen with the seed on each variant; nbgrader re-imposes instructor regions by checksum on return · **Matches queue description?** yes

## 1. What's different here

1. **Linked generator, typed per-placement overrides, inputs frozen per instance (New, P-121).** A PrairieLearn question's `server.py` `generate()` writes `params` and `correct_answers`, with all random libraries seeded from `variant_seed` (project says). `info.json` may declare `preferences`: typed fields (`string | number | boolean`, default, optional `enum`). Each assessment entry, or each alternative in a pool, overrides them in `infoAssessment.json`, validated at sync. The merged values are saved on the variant when it is created; later edits reach new variants only, and regrades read the saved values (preferences docs). The `variants` table holds `variant_seed`, `params`, `true_answer`, `preferences`; submissions copy `params` and `true_answer` (from code). This is the digest's lean (linked with overrides) shipped, plus a rule the lean lacks: instances record inputs by value (Claude's read).
2. **Derived student copy, instructor regions re-imposed on return (New, P-122; Extends P-23).** nbgrader's `generate_assignment` runs a fixed preprocessor chain (from code): lock cells, replace `### BEGIN SOLUTION`…`### END SOLUTION` with a per-language stub, checksum, save master cells to the gradebook, strip `### BEGIN HIDDEN TESTS` blocks and mark schemes, checksum again. Unbalanced markers are errors. At autograde, `OverwriteCells` finds each cell by `grade_id`, restores type, locked flag and points from the database, and replaces a locked cell whose MD5 (source, type, grade/solution/locked flags, `grade_id`, points) differs. Since 0.9.0 (Sep 2023) deleted grade cells are re-inserted (code; changelog). Every correction is only a log warning. Nearest cards: Canvas Blueprint's locked field groups in P-01 (overwrite on push, not on return) and P-40.
3. **Audience panels that include graders and the AI grader (Extends P-23).** One `question.html` renders into question, submission and answer panels; `pl-*` panel and grading elements route content by audience, including to AI grading (element docs). Rendering is server-side, so hidden content isn't sent (Claude's inference).
4. **Live cross-course reference with renames and deletes frozen (Extends P-01, P-05, P-50).** `@sharing-name/qid` uses the source course's current question. Once shared, it can't be renamed or deleted and the sharing name can't change. Copies are detached and record `copiedFrom` (sharing docs). No version pin, so source edits reach consumers' new variants unannounced (Claude's inference from the schema).

**Most instructive failure:** PrairieLearn pins inputs but not the generator. `questions` has no revision column and `courses.commit_hash` holds only the latest sync (from code). The regrading page says scores can't be recomputed after changes to `grade()`, `parse()`, answer computation or points; the only automatic remedy is `forceMaxPoints`.

*If these tools disappeared, the lost idea would be:* a question family defined once with typed knobs, set per placement, with each learner instance recording the values it got.

## 2. Snapshot

nbgrader is Jupyter's notebook assignment tool (generate, release, collect, autograde, feedback), volunteer-maintained. PrairieLearn is a git-backed problem and exam platform with randomized questions for large STEM courses and testing centers (vendor says).

## 3. Baseline check (PrairieLearn, type 5)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| 10–20 question types | Present | About 40 `pl-*` elements, 3 deprecated |
| Banks with selection | Present | Zones, `numberChoose`, `bestQuestions`, alternative pools |
| Item status workflow | Partial | `draft` only for AI drafts; review happens in git PRs (sync docs) |
| Tags | Present | `topic` required, free `tags` |
| QTI | Partial | Canvas QTI 1.2 import (17 Jun 2026); no export found |

Usually missing: objective links missing; revision-bound review partial (git PRs, outside the tool); AI provenance partial (draft then finalize; no model recorded found); accessibility catalog not checked. Beyond baseline: seeded generators with frozen per-variant inputs.

## 4. Facts

- **Maturity:** nbgrader 0.1.0 (16 Jul 2015) to 0.9.6 (30 Sep 2026), PyPI. PrairieLearn release history not checked.
- **Source:** nbgrader `.ipynb` with cell metadata plus a SQL gradebook; PrairieLearn git repo of JSON, HTML and Python, synced into Postgres.

## 5. Data model

```
-- nbgrader gradebook (from code: nbgrader/api.py)
Assignment {id, name UNIQUE, duedate, course_id}
Notebook {id, name, assignment_id}                UNIQUE(name, assignment_id)
BaseCell {id, name=grade_id, notebook_id, type}  -> GradeCell{max_score} | SolutionCell | TaskCell
SourceCell {name=grade_id, cell_type, locked, source, checksum}      -- master copy
SubmittedAssignment {assignment_id, student_id, timestamp, extension}
SubmittedNotebook {notebook_id, flagged, late_submission_penalty}
Grade {cell_id, notebook_id, auto_score, manual_score, extra_credit, needs_manual_grade}
-- cell metadata (documented; code): nbgrader{grade, solution, locked, task,
--   grade_id, points, checksum, schema_version=3}

-- PrairieLearn (files documented; tables from code: database/tables/*.pg)
questions/<qid>/{info.json{uuid,title,topic,tags,preferences,copiedFrom},
                 question.html, server.py}
infoAssessment.json{uuid, zones[{numberChoose, questions[{id|@share/qid,
                    points, preferences, alternatives[]}]}]}
courses {branch, commit_hash (latest sync only), sharing_name UNIQUE}
questions {uuid, qid, topic_id, draft, preferences_schema, copied_from,
           copied_from_question_id, template_directory, share_publicly,
           deleted_at}                                  -- no revision
zones -> alternative_groups{number_choose} -> assessment_questions{question_id, preferences}
variants {question_id, instance_question_id, user_id|team_id, variant_seed,
          params, true_answer, preferences, options, broken}
submissions {variant_id, submitted_answer, params, true_answer,
             partial_scores, score, is_ai_graded, override_score}
```

- **Identity:** nbgrader keys by editable `grade_id`; once submissions exist, cells can't be added or removed, but content changes in place, unversioned (code: SaveCells). PrairieLearn keys by UUID; rename or move keeps it (uuid docs).
- **Versioning:** neither pins a source revision on learner records; PrairieLearn pins inputs by value. A PL variant = question × seed × frozen preferences.
- **Design context:** `topic`, `tags` and an instructor-only `README.md` for "intent, variants" (overview docs). No objective field.

## 6. How it works

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | PL: live reference, unpinned; copies detached with `copiedFrom` |
| Updating delivered items | PL: new variants only; no score recompute. nbgrader: free until submissions exist |
| How AI writes reach content | PL: AI draft question, chat plus editors, "Finalize" (alpha) |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Reuse | Link with typed override (PL) | One fix reaches new variants | No pin; shared preferences checked only at sync | preferences docs |
| Learner record | Inputs by value (PL) | Stable rendering | No replay after code changes | regrading docs |
| Returned copy | Re-imposed from source (nbgrader) | Tamper-proof tests | Warnings only | OverwriteCells |

## 8. Reversals and removals

- **R-116 (PrairieLearn, 10 Jun 2026):** legacy `allowAccess` rules (with per-student `uids` arrays) replaced by a single timeline (`accessControl` in `infoAssessment.json`); override rule bodies stay in the JSON, but which students an individual override targets is stored in PrairieLearn, not the repo. Legacy rules still run; `uids` rules don't migrate. Stated: no more "hand-crafting complex data structures in JSON", and "student identities ... are not written into the course repository" (vendor blog). Lesson (Claude's read): learner-specific exceptions don't belong in authored source.
- **Lineage note (demoted from reversal by verifier):** nbgrader 0.6.0 (25 Aug 2019) renamed `assign` to `generate_assignment` "for consistency with the new feedback commands", with a database upgrade and `nbgrader update` metadata migration (changelog). A rename, not a reversed design decision.
- Also: nbgrader's JupyterLab ports (0.8, Aug 2022; 0.9, Sep 2023); PrairieLearn's v1/v2 format "Deprecated" but "supported indefinitely" (undated); three elements deprecated with successors (P-50).

## 9. Against Amos's problem list

1a: PL content lives in git with PR review. 8: no objectives in either tool. Nothing notable on the rest.

## 10. Distribution and standing

nbgrader: the Project Jupyter grading tool (adoption figures not retrieved). PrairieLearn: institution-hosted plus commercial hosting and PrairieTest (vendor says).

## 11. What users say

Not researched (Light; no user sources opened).

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-121, P-122; extends P-23, P-48, P-01, P-38, P-05.
- **Adjacent question.** *Student version from source*: one record with learner, facilitator, grader and AI-grader fields, handouts and guides derived; returned copies re-checked by ID and fingerprint. Cost: an audience on every field and a return path. *Variants from code*: an item family with typed knobs set from a form, overrides per placement, instances recording seed, knob values and template revision. The objective attaches to the family; separate templates, not seeds, give independent evidence (Chen et al. 2018, project-authored). Cost: SMEs need a form-only tier; template revisions must be pinned.
- **Feature scope:** item families with typed knobs and per-placement overrides · Later, designed for in v1.
- **ADR:** "Derived-from" records the generator revision plus seed and parameter values per instance · Armature.
- **Open questions:** evidence on "linked to template or detached" and "edits made in exported files on read-back".

## 13. Gaps

No hands-on use. GitHub API blocked (raw files used); migrations unlisted, so `preferences`, `copiedFrom` and `draft` are undated. Unverified: whether nbgrader's warnings reach the formgrader; adoption; AI provenance; QTI export.

## 14. Sources

All accessed 2026-12-02. Code and docs read raw from github.com/jupyter/nbgrader (main) and github.com/PrairieLearn/PrairieLearn (master).
- nbgrader code: [api.py](https://raw.githubusercontent.com/jupyter/nbgrader/main/nbgrader/api.py), [clearsolutions.py](https://raw.githubusercontent.com/jupyter/nbgrader/main/nbgrader/preprocessors/clearsolutions.py), [clearhiddentests.py](https://raw.githubusercontent.com/jupyter/nbgrader/main/nbgrader/preprocessors/clearhiddentests.py), [overwritecells.py](https://raw.githubusercontent.com/jupyter/nbgrader/main/nbgrader/preprocessors/overwritecells.py), [savecells.py](https://raw.githubusercontent.com/jupyter/nbgrader/main/nbgrader/preprocessors/savecells.py), [instantiatetests.py](https://raw.githubusercontent.com/jupyter/nbgrader/main/nbgrader/preprocessors/instantiatetests.py), [utils.py](https://raw.githubusercontent.com/jupyter/nbgrader/main/nbgrader/utils.py), [generate_assignment.py](https://raw.githubusercontent.com/jupyter/nbgrader/main/nbgrader/converters/generate_assignment.py)
- [nbgrader CHANGELOG.md](https://raw.githubusercontent.com/jupyter/nbgrader/main/CHANGELOG.md); [PyPI JSON](https://pypi.org/pypi/nbgrader/json)
- [nbgrader: Creating and grading assignments](https://nbgrader.readthedocs.io/en/stable/user_guide/creating_and_grading_assignments.html); [nbgrader FAQ](https://nbgrader.readthedocs.io/en/stable/user_guide/faq.html)
- PrairieLearn docs (raw `docs/`): mkdocs.yml, uuid.md, oldQuestion.md, sync.md, faq.md, contentSharing.md, course/index.md, question/overview.md, question/server.md, [question/preferences.md](https://docs.prairielearn.com/question/preferences/), question/ai-generation.md, assessment/configuration.md, assessment/regrading.md, elements/index.md, elements/pl-manual-grading-only.md, pl-hide-in-manual-grading.md, pl-answer-panel.md, pl-hide-in-panel.md
- PrairieLearn schema (raw `database/tables/`): variants, submissions, questions, courses, zones, alternative_groups, assessment_questions, instance_questions, sharing_sets, sharing_set_questions, topics, tags, question_tags; `apps/prairielearn/src/sync/fromDisk/questions.ts`
- PrairieLearn blog: [index](https://www.prairielearn.com/about/blog); [New ways to configure assessment access (10 Jun 2026)](https://www.prairielearn.com/about/blog/assessment-access-control); [New Python autograder (24 Nov 2026)](https://www.prairielearn.com/about/blog/python-autograder-v2); [Canvas (QTI) content importing (17 Jun 2026)](https://www.prairielearn.com/about/blog/qti-content-importing); [news item 36 (23 Jul 2024, TU Dortmund instance)](https://iltis-lectures.cs.tu-dortmund.de/pl/news_item/36)
- [Chen, West, Zilles, "How much randomization is needed to deter collaborative cheating on asynchronous exams?", L@S 2018](https://lagrange.mechse.illinois.edu/pubs/ChWeZi2018a/) (project-authored)

Failed: GitHub API for both repos (not enabled for this session); github.com tree listing of PrairieLearn migrations (403); nbgrader docs changelog paths (404; root CHANGELOG.md used).
