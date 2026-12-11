Snapshot as of 2026-12-11. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#af4cdcd6-760b

# Review: OpenTutor

OpenTutor, USC Institute for Creative Technologies, Learning Sciences group (github.com/opentutor) · as of 2026-12-11 · reviewer Claude · Light · type 11, Intelligent tutoring and adaptive tutor authoring · basis: desk research plus source code (5 repos cloned, read only); hands-on no; Amos's notes no · sources opened: 12 (7 web pages, 5 repositories) · evidence tier B (code and project-authored papers; no independent evaluation found)

**Expected idea:** Dialogue tutoring authored by grading learner answers, with the classifier retraining as the teacher grades and expectations taken in the author's fixed order: the fix for the revision problem that AutoTutor's form wizard failed on · **Held?** partly. Grading per expectation as training data and the fixed order are shipped. Retraining is a manual Train button, not automatic. The revision problem is solved only for cheap edits (hints, wording) and not in the data: an edited expectation keeps its ID, its old grades and its trained model, with no stale flag · **Matches queue description?** yes (five repos as listed; the classifier now also runs an LLM path)

## 1. What's different here

- **Grading real learner answers, one expectation at a time, is the authoring step that trains the scorer (New, P-165).** The teacher writes a question and "about 1 to 6" expectations (each an ideal answer, called "Concept N" in the editor) with hints, runs test sessions, then grades every learner response Good, Bad or Neutral against each expectation, next to the classifier's own label (paper, 2021; `Session.userResponses[].expectationScores[] {expectationId, classifierGrade, graderGrade, invalidated}`, from code). Those same labels then do four jobs. They are the session's official grade (mean per expectation, Neutral = 0.5; `calculate-score.ts`). They are the training set for a per-expectation logistic-regression model (`lr2`), whose leave-one-out accuracy colours the Train button (green ≥ 0.6, amber ≥ 0.4). They are clustered (DBSCAN over word2vec) into good and bad "archetype" and pattern features. And since Oct 2023 they are few-shot "ground truth" for the LLM classifier: up to 100 answers that were graded on every expectation (`openai/train.py`). Cards checked (Claude): P-160 and P-34 tune a scorer by thresholds and probe sets, not by labels from real learners. P-47's AI2T extension is the closest: authors' ✓/✗ verdicts on an agent's proposals become its training data, but they judge the agent's behaviour, not real learner answers, and are not also the learner's grade. P-97 stores a computed level beside an entered one, but nothing learns from the difference. *If OpenTutor disappeared,* we would lose the clearest worked case of grading as authoring: the instructor's ordinary marking is the scorer's training data, item part by item part.
- **The revision loop is cheap for text, and silent for meaning (most instructive failure; Extends P-38 as a counter-model, Extends P-52).** Expectations get a UUID at first save and keep it through any rewording (`Lesson.findAndUpdateLessonById`). Nothing marks stored grades or the trained model as stale when the text changes. The only remedy is manual: on the per-expectation "Expectation Data" page the teacher selects old graded answers and marks them invalid (`invalidateResponses`). In online mode the classifier reads the *current* ideal text but keeps the *old* weights, archetypes and LLM ground-truth labels (`dao.find_prediction_config` pulls config live from GraphQL because "the config in the s3 bucket may be stale"; from code). A new expectation with no trained model silently borrows the first model of the cross-lesson default (#152, 22 Aug 2023). Several joins are positional while the editor lets authors drag expectations into a new order. Per-lesson grading stats are counted by array index. The cross-lesson default training pairs each stored label with `lesson.expectations[index].expectation`, the *current* text at that position. Training writes generated features back to `expectations.<index>.features`. Deleting an expectation drops the grades at the last index, whichever expectation they were made against (from code; the effect after a reorder is Claude's inference). The 2021 paper names revision as AutoTutor's failure. OpenTutor made a revision cheap to perform but not traceable: no grade names the expectation revision or model it was judged against.
- **Fixed author order, no misconception records (Extends P-160; contrast with P-66).** The dialog takes the first uncovered expectation in author order (`expectationsCompleted.indexOf(false)`), because "instructors preferred a predictable order" (paper). Misconceptions, a record type in AutoTutor (P-160), are gone. Wrong ideas live only as Bad labels and as machine-clustered "archetype_bad" features stored in the author's expectation record. So AutoTutor's proposed clustering of learner answers (P-66, 2026-12-10) is shipped here, but it feeds the scorer and never becomes a record an author can name, reuse or attach feedback to.
- **The LLM was added beside the trained classifier rather than replacing it (lineage note; Extends R-157; demoted at verification from a proposed reversal, since nothing was removed and LR2 stays the default).** In Aug–Oct 2023 the team added an OpenAI architecture and a composite. The composite runs both and takes the LLM answer whenever it returns valid JSON within 10 s, with LR2 as the offline fallback. Authors pick the architecture and (since Oct 2025) the model per lesson, including three lab fine-tuned gpt-4o-mini models. The default architecture for new lessons is still LR2; the default LLM model name for new lessons became gpt-6-luna on 15 Oct 2026 (admin #207). The LLM's per-concept justification is requested and then discarded. Only is_known and confidence are kept.

## 2. Snapshot

OpenTutor is an open-response dialogue tutor (2020–) that ordinary teachers author as a question plus expectations and hints, then improve by grading sessions. It runs as five services (classifier, dialog, GraphQL, admin, web client) on AWS. Its known uses are ICT's own projects: PAL3, and the COPE suicide-prevention tutor built on it with a "Sensitive" dialog category (ICT chapter, 2023).

## 3. Baseline check (type 11)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Problems broken into steps | partial | One question, 1–6 expectations covered in author order; no steps (P-160 form) |
| Hints and feedback on steps | present | Hints per expectation (text only, no IDs); fixed positive, negative and pump phrase banks; the dialog engine handles prompts, but the lesson schema stores none (from code) |
| Skills tagged, driving mastery or selection | missing | No KC or objective field; a session score per expectation only |
| Responses matched to feedback, incl. misconceptions | partial | Matched to expectations only; no misconception branch |
| Research-grade logs | partial | Sessions with per-response, per-expectation classifier and grader labels, CSV export; not DataShop format; classifier confidence not stored |
| LMS delivery | partial | Hosted web client, iframe embed in PAL3; no LTI or SCORM found |

Usually missing: designer-friendly authoring **partial** (teacher-facing forms, but regex and features sit in a JSON editor under "Advanced Features"); stable skill identity n/a (no skills; expectations have UUIDs); misconception records missing; calibrated model parameters partial (per-expectation LOOCV accuracy shown at training; LLM confidence uncalibrated, see section 6); regeneration-safe authored fields **missing** (training overwrites the expectation's `features` JSON, which authors can also edit). Lens applied: depth went to what the author writes, the grading-to-training loop and what an edit does to stored labels and models. Thresholds and scorer configuration are covered under the proposed open-response lens line.

## 4. Facts

- **Maturity:** repos from 2020 (GraphQL history from Jul 2021 in the clone); last commits 15 Oct 2026 (admin), 13 Oct 2026 (classifier), 13 Jan 2026 (GraphQL), 12 Jan 2026 (dialog), 14 Oct 2025 (web client). Small lab team: 27 of 50 recent classifier commits by one developer, 18 by dependabot. Adoption signal: labelled responses from 42 training lessons plus 3 held-out lessons in a 2025 lab paper (Walsh et al.); no outside deployments found.
- **Licence:** USC research licence, free for "educational, research and non-profit purposes", with commercial use by separate permission. Source is public, but this is not an OSI licence.
- **Output standards / source format:** none; lessons are MongoDB documents behind GraphQL, with a lesson-plus-model download for offline PAL3 use (Jun 2023).

## 5. Data model

```
Lesson {lessonId (slug, [a-z0-9-], renamable; stored sessions re-pointed on rename), name, intro,
        question, conclusion[], media, learningFormat ("survey_says"?),
        dialogCategory: default|sensitive, usePump, arch: lr2|openai|composite,
        llmModelName, lastTrainedAt, features{}, createdBy}            from code (graphql models/Lesson.ts)
  expectations[] ordered, drag-reorderable in admin                    from code (admin expectations-list.tsx)
    {expectationId (UUID at first save, kept on edit), expectation (ideal text),
     hints[] {text}  (no IDs),
     features {good[], bad[] (author regex), archetype_good/bad[], patterns_good/bad[]
               (written by training, by index), feature flags}}        from code (classifier lr2, api.py)
Session {sessionId, lessonId, lessonName (copied), username, sessionStatus,
         question {text, expectations[] {expectationId, text}}  ← snapshot at session time
         userResponses[] {text,
            expectationScores[] {expectationId, classifierGrade: Good|Bad|Neutral,
                                 graderGrade?, invalidated}}         ← label only; no score,
                                                                        arch, model or trainedAt
         classifierGrade, graderGrade (session means), lastGradedBy/At (session-level, not per label)}
                                                                      from code (models/Session.ts)
TrainedModel per (arch, lessonId): lr2 pickle {expectationId → LR weights} + config.yaml;
         openai groundtruth.json {answer_text → {expectationId → Good|Bad}} (≤100);
         overwritten on each train; no version                         from code (classifier dao, train.py)
DefaultModel ("default" lesson): trained across all lessons' graded data   from code
Thresholds: GOOD 0.6, BAD 0.6, BAD 0.89 when dialogCategory = sensitive — deployment env vars  from code (dialog config.ts)
```

- **Enables:** grades and classifier labels side by side per response × expectation, so agreement can be computed and disagreements found (the grading UI shows the classifier's label).
- **Enables:** the grading view shows the expectation text the learner was judged against (session snapshot), even after the lesson changes.
- **Prevents:** knowing what a label meant. Labels carry an expectation ID but no expectation revision; training pairs them with the current text.
- **Prevents:** knowing what produced a stored classifier label: no arch, model name, model training time, confidence or threshold is recorded on the session.
- **Design context:** none. The nearest hooks are the lesson-level `features` object and the expectation record, which could carry an objective link.

## 6. How it works (beyond baseline)

- **Authoring model:** forms for question, expectations and hints; the loop is author → test sessions → grade → Train (paper's four steps). In the 2021 study, five educators from outside computer science spent 50–80 minutes on first-dialog testing (the whole session, not authoring alone), graded sessions in under two minutes, and rated ease of use 4.6 of 6; training is "fairly fast (e.g., < 10s)" (project says, paper). The Train gate has loosened. The paper says Train "is disabled until each expectation has 5 answers graded Good and 5 graded Bad." The code requires 10 graded answers with at least 2 Good and 2 Bad, for *any one* expectation (GraphQL #97, 23 Aug 2023), and trains only the expectations that qualify (#153). The others fall back to the default model. For the OpenAI arch, training reports accuracy 1.0 for every expectation, so the Train button always shows green there (`openai/train.py`, `lessonsHelpers.ts`; from code).
- **Cold start:** the cross-lesson default LR model, word2vec features against the ideal answer and question, plus optional author regex. The project says the classifier "typically starts at 65% to 80% accuracy without any labeled student answers" and that "about 20-25 students must complete tutoring sessions" to reach 85% (Nye, Mee & Core 2023).
- **AI features:** the LLM classifier masks expectation IDs as `concept_N` and asks for is_known, confidence and a justification per concept, with graded answers as examples. Retries on malformed JSON raise the temperature by 0.1 each time. The lab's own early study found confidences "over-confident and imprecise" (tending to values like 0.6 and 0.8; 1 for every label at temperature 0), and found that including the main question made grading "much harsher" (2023). The code still sends no main question, and it uses LLM confidence as the score compared with the 0.6 thresholds. In a later lab study on held-out OpenTutor lessons, F1 was 0.681 for base gpt-4o-mini and 0.735 for the fine-tuned model (project says; Walsh et al. 2025). A "Cogeneration" testbed page (Aug 2024) generates questions, answers and distractors from context; it isn't linked into lesson authoring.
- **Thresholds:** set by the deployment, not the author. The author's only lever is the dialog category: "sensitive" raises the Bad threshold to 0.89, gives a pump on the main question, softens feedback and adds a farewell.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | None; a lesson stands alone. The default model is the only cross-lesson asset |
| Updating a delivered course (and learner progress) | Edits are live for new sessions; old sessions keep a text snapshot; models are retrained by hand |
| Localization and variants | None found (English word2vec; English phrase banks) |
| Identity of items and records | Lesson slug (renamable), expectation UUID (survives rewording and reorder); hints and responses have no stable IDs; several joins by array index |
| How AI writes reach content | Training writes clustered features into the expectation record directly; LLM labels go into sessions as classifierGrade |
| How review or sign-off binds to content | Grading binds to a session snapshot, not to a lesson or model revision; grader identity is session-level only |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Author | Teacher alone, through familiar tasks | No linguist or programmer (cf. AutoTutor's team) | Regex and features stay in a JSON editor; quality rests on grading volume | Paper; admin code |
| Expectation order | Author's fixed order | Predictable lessons | No adaptation to what the learner already said, beyond skipping covered expectations | Paper; dialog code |
| Scorer configuration | Labels by author; thresholds by deployment | Teachers never touch numbers | Authors can't set strictness per expectation; scores aren't tied to a config | Dialog config.ts |
| Change | Live edits, manual retrain, manual invalidation | Fast iteration | Stale labels and models are invisible | Session.ts; dao.py |
| AI role | Proposes a grade (classifier), checked by the teacher's grading | Human labels correct the model | Stored LLM label without its justification or model | Composite and OpenAI code |

## 8. Reversals and removals

- **Lineage note, Extends R-157 (demoted at verification from R-NEW-opentutor-1: dated and with a stated reason, but nothing was removed or rolled back; LR2 stays the default and fallback):** the per-expectation trained classifier (SVM in the 2021 paper; logistic regression `lr2` in code) gained an LLM path: OpenAI arch (Jul–Aug 2023), composite with the LLM preferred (14 Aug 2023), graded answers as few-shot ground truth (17 Oct 2023), per-lesson model choice (Oct 2025), default LLM model name gpt-6-luna (classifier #226, 13 Oct; admin #207, 15 Oct 2026). Stated reason: cold start. The trained model needs 20–25 students of grades to reach 85%, while prompting is "often yielding an accuracy of above 80%" on first examples (Nye, Mee & Core, 2023). Claude's read: the human-label loop survived the change of matcher, and the labels became prompt examples (same lesson as R-157, from a sibling lineage).
- **Lineage notes (no stated reason):** SVM (paper) → logistic regression (code), undated. Train gate loosened from 5 Good + 5 Bad per expectation to 10 graded / 2 + 2 on any expectation (Aug 2023). Training was blocked for the OpenAI arch (3 Aug 2023) and then re-enabled as ground-truth building (Oct 2023). Invalidation switched from expectation index to ID (GraphQL #96, 16 Aug 2023), one positional join fixed, others not. The profanity check was disabled in dialog (12 Jan 2026).
- Change history checked: git logs of all five repos (last 50 commits each), the two lab papers, the GitHub org page (served a stale cached copy dated 2024).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 6 | Review means reverse-engineering design thinking | Grading is the review: the teacher sees each answer, each expectation and the machine's label in one table | Admin session page |
| 9 | QA is manual and restarts after every change | LOOCV accuracy per expectation at each train is an automatic check; nothing reruns or flags after an edit | lr2 train.py; lessonsHelpers.ts |
| 1a | No version control | No lesson or model versions; sessions keep a text snapshot | Models |

Nothing notable on: 1b–1g, 2, 3, 4, 5, 7, 8, 10.

## 10. Distribution and standing

Channel: research network and funders (NSF award 1852583; Army-funded PAL3/COPE). It stayed in-house; no adoption data explains why.

## 12. Implications for SuperStructure (Claude's leans)

- **Pattern cards:** P-165 (grading real answers per expectation as the scorer's training set); extends P-160, P-38 (counter-model), P-52, P-66, P-97, P-47; R-157 (lineage).
- **Pitfalls:** labels keyed to a part's ID but not its revision; machine-derived fields written into the authored record; joins by array index under a drag-to-reorder editor; LLM justification thrown away.
- **Feature scope:** human grades on AI-graded open responses stored per expectation, with the expectation revision and the grader configuration (model, prompt version, threshold, confidence, justification) · Later, designed for in v1 · this is what lets grades become a probe set (P-34) and training data without going stale. An expectation edit asks "meaning changed?" and, if yes, marks prior labels as from an earlier revision · Later, designed for in v1 · applies the dependent-validity mechanism to labels.
- **ADR candidates:** grader configuration recorded with each scored response · Armature · new evidence (here nothing is recorded); human labels on AI judgments as records keyed to (response, expectation revision, grader config) · Armature · new candidate, or a section of the evaluation-tier ADR.
- **Open questions:** new evidence for "Should open-response items declare expectation records that AI graders score one by one?" (shipped per expectation, with teacher grades per expectation; IDs survive edits, meaning doesn't). New evidence for "One validity mechanism for every kind of dependent" (labels and trained models are dependents of an expectation with no validity relation). New evidence for "Should AI report its own certainty?" (LLM confidence used as a threshold score despite the lab's own finding that it is over-confident and imprecise). New evidence for "Misconception records global or owned" (a fourth position: none, only clustered features).

## 13. Gaps

No running instance; the admin UI is known from component code only. Whether production deployments run the composite or LR2 by default is unverified (admin default is LR2; the env default `CLASSIFIER_ARCH` is unknown). Whether a reorder in practice corrupts stats or default training is Claude's inference from code, not observed. The FLAIRS PDF didn't say what happens on revision; no user study of revision exists. No independent evaluation, practitioner talk or outside deployment found. The GitHub org page served a 2024 cached copy, so star counts and activity come from the clones. The web client and the PAL3 integration weren't read.

## 14. Sources

Accessed 2026-12-11.
- [Nye et al. (2021), OpenTutor: Designing a Rapid-Authored Tutor that Learns as you Grade (NSF PAR PDF)](https://par.nsf.gov/servlets/purl/10313588)
- [NSF PAR record, award 1852583](https://par.nsf.gov/biblio/10313588)
- [FLAIRS-34 proceedings page](https://journals.flvc.org/FLAIRS/article/view/128576)
- [Nye, Mee & Core (2023), Generative Large Language Models for Dialog-Based Tutoring, CEUR-WS Vol-3487](https://ceur-ws.org/Vol-3487/paper4.pdf)
- [Walsh, Mamidanna, Nye, Core & Auerbach (2025), Fine-tuning for Better Few Shot Prompting: short answer grading, EvalLAC'25 (arXiv 2508.04063)](https://arxiv.org/pdf/2508.04063)
- [Swartout, Nye & Rizzo (2023), Adapting the PAL3 Framework for Suicide Prevention Training (ICT)](https://ict.usc.edu/pubs/PAL3%20Publications/William%20Swartout,%20Benjamin%20Nye,%20Alber...%20-%20Intelligent%20Tutoring%20System%20f%20...%20%20Topics%20-%20Adapting%20the%20PAL3%20Framework%20for%20Suicide%20Prevention%20Training.pdf)
- [GitHub, opentutor organization](https://github.com/opentutor) (cached copy, dates to Nov 2024)
- Repositories cloned (depth 50): opentutor-classifier, opentutor-dialog, opentutor-admin, opentutor-graphql, opentutor-web-client (github.com/opentutor/…), read at HEAD of 2026-10-15 / 2026-10-13 / 2026-01-13 / 2026-01-12 / 2025-10-14.

Failed or partial: GitHub org page returned a stale cache; FLAIRS page gave no DOI.
