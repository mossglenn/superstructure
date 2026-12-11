Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#085cfd24-bab0

# Review: Oppia

Oppia, by the Oppia Foundation (a volunteer open-source community; started at Google in 2014) · as of 2026-11-27 (originally reviewed 2026-11-24; backfilled to template v2 2026-11-27) · reviewer: Claude · depth: Light · tool type: 11, intelligent tutoring and adaptive tutor authoring · basis: desk research; hands-on: no; Amos's notes: no · sources opened: 67 (30 old, 37 new) · evidence tier: B (code and project docs; the independent evidence covers learners, not authoring)

**Expected idea:** open-source authoring of non-linear, tutoring-style "explorations", with an interaction model built around learner responses rather than pages · **Held?** yes, and the response model is also where its checks live · **Matches queue description?** yes

## 1. What's different here

- **Misconception coverage is a blocking check.** *Extends P-13.* A question can't be saved or submitted until every misconception on its linked skills is tagged on a wrong-answer group. Optional misconceptions can be marked "not applicable" instead; must-address ones can't. The editor warns "Remaining misconceptions that need to be addressed: …". Only the editor runs this check; the server checks types alone (from code). That closes the Nov 24 gap: a record on the objective (the skill) is read by a gate.
- **Learner answers can block publishing.** *New, P-66.* A text-input card gets an editor error ("There is an answer among the top 10 which has no explicit feedback") when a learner answer seen at least 5 times gets neither feedback nor a route to another card. The code comment says the lesson "will be blocked from being published until the answer is resolved" (from code).
- **The author states each edit's impact on translations.** *New, P-67.* Editing content in a published curated lesson that has translations prompts a choice. Remove the translations and voiceovers ("changes are big"). Mark them stale, or, behind a prod-stage flag, revise them now. Or leave them as is ("a small typo") (from code). This is the cosmetic-versus-meaningful judgment Jama's suspect links lack (P-60).
- **Instructive failure: ML answer classification was dropped** (R-38). Built from 2015 (a separate oppia-ml training service plus text and code classifiers), it was removed in PR #21356 because the team "were not able to make this work in practice". Hand-written answer groups plus the frequency gate outlived it.

## 2. Snapshot

Oppia is a free, Apache-2.0 web platform with an Android app. Each card asks a question, and the learner's answer decides the feedback and the next card. Its main use is the foundation's curated maths lessons for under-served learners, built by volunteers.

## 3. Baseline check (type 11)

| Baseline item | Status | Note |
|---|---|---|
| Steps with response groups | Present | Cards with OR-joined rules and a default outcome |
| Hints and feedback on steps | Present | Plus a solution and a "really stuck" route |
| Skills tagged at step or question level | Present | One linked skill per card; question–skill links carry difficulty |
| Misconception branches | Present | Tagged `<skill_id>-<n>` |
| Research-grade learner logs | Missing | Aggregate stats and problem playthroughs only |
| LTI or hosted delivery | Partial | Hosted player and Android app; no LTI |

Usually missing, found: **stable skill identity.** Skills have IDs, misconception IDs come from a counter, and merging skills leaves a `superseding_skill_id` pointer (from code). Lens: depth on the data model, upstream design and the learner-data loop.

## 4. Facts

- **Maturity:** about 7.0k stars, 5.9k forks and 17,019 commits; version 3.5.4 (`feconf.py`). Dated releases appear in the CHANGELOG through v3.2.9 (31 Dec 2022); later ones are logged only in commits, which weren't reachable. GSoC mentoring org for the 11th year in 2026.
- **Output:** hosted player and app; a per-version YAML zip; embeds pin a version. No SCORM, xAPI or QTI.
- **Effect:** an RCT with 364 Grade 5 pupils in Nairobi (2023) found numeracy gains of up to 1.0 SD; one school (EdTech Hub).

## 5. Data model

```
Classroom → Topic {skill_ids, subtopics/study guides} → Story
  StoryNode {id "node_N", exploration_id, prerequisite_skill_ids, acquired_skill_ids,
             destination_node_ids, outline, outline_is_finalized, status, planned_publication_date}
Skill (versioned) {id, description, explanation ("concept card"), rubrics[Easy|Medium|Hard],
  prerequisite_skill_ids, misconceptions[{id:int (next_misconception_id), name, notes,
  feedback, must_be_addressed}], superseding_skill_id, all_questions_merged}
QuestionSkillLink {id "<question_id>:<skill_id>", skill_difficulty}            -- unversioned
Question (versioned) {state, linked_skill_ids, inapplicable_skill_misconception_ids["<skill>-<n>"]}
Exploration (versioned: snapshot + commit_cmds per commit; state schema 57, oldest migratable 41)
  {init_state_name, next_content_id_index, states{<state name>: State}}
State {content(content_id), linked_skill_id, inapplicable_skill_misconception_ids,
  card_is_checkpoint, classifier_model_id (dormant),
  interaction{id, customization_args, hints[], solution, default_outcome,
    answer_groups[ (positional) {rule_specs[], tagged_skill_misconception_id,
      training_data (dormant), outcome}]}}
Outcome {dest (state name), dest_if_really_stuck, feedback(content_id), labelled_as_correct,
  refresher_exploration_id, missing_prerequisite_skill_id}
StateVersionHistory {previously_edited_in_version, state_name_in_previous_version, committer_id}
EntityTranslation {entity_id, entity_version, language_code,
  translations{content_id: {content_value, format, needs_update}}}
EntityVoiceovers {entity_id, entity_version, language_accent_code, {content_id: {manual, auto}}}
ExplorationStatsTaskEntry {id "<type>.<id>.<version>.<task_type>.state.<state name>",
  task_type ∈ high_bounce_rate | ineffective_feedback_loop | successive_incorrect_answers |
  needs_guiding_responses, status ∈ open | obsolete | resolved, resolver_id, resolved_on}
```
Source: all from code (`oppia/oppia` develop, 2026-11-27).

- **Identity:** content IDs (`feedback_3`) come from a counter per entity and are never reused, so translations survive renames and reorders. Cards are keyed by name. A rename survives because it is a logged command: stats move to the new name and per-card history keeps the old one. Answer groups are positional (from code). Claude's inference: a YAML re-import loses the rename trail.
- **Versioning:** each commit stores a snapshot plus its commands. Stats, translations, voiceovers and tasks are keyed to the lesson version. Concurrent edits merge at command level unless cards were added or deleted (from code).
- **Variants:** languages and accents are separate records per version. This corrects the Nov 24 review: translations sit inside records only for topics, subtopics and skills.
- **Design context:** skills, rubrics, misconceptions, chapter skill lists, `StoryNode.outline`; no rationale fields.
- **Enables / prevents:** coverage gates and prerequisite remediation; no stable external references to response branches.

## 6. How it works

- **Upstream design:** skill tree, story outline, skill table and script are written in Google Docs, reviewed in five stages, then moved "verbatim" into the card-graph editor (Lesson Creation Guide, 2023). Skills and misconceptions are entered in Oppia, and question writers must cover them (2019 guide).
- **QA:** curated (story) lessons must also pass mobile-app validation at save: supported interactions and languages, at least 4 multiple-choice options, no parameters, no classifier data (from code).
- **AI:** Azure text-to-speech voiceovers regenerated on edit; machine translation; AI translation suggestions for translators (test stage, Nov 2026).

## 7. Design tensions

| Tension | Position | Gains | Costs |
|---|---|---|---|
| Design context | Linked and checked (misconceptions) | Coverage can't be skipped by accident | Client-side only; no rationale |
| Change | The author declares each edit's effect on translations | Typo fixes don't flood translators | Relies on judgment; "leave" leaves no trace |
| Structure | Mobile constraints imposed on curated lessons | Lessons run on the app | Narrows what authors can use |

## 8. Reversals and removals

- **R-38, ML classification dropped.** PR #21356, "Drop ML classification and prediction functionality", gives three reasons: no "good enough user experience"; "given recent advances in AI" the infrastructure is "probably obsolete"; and build-tool pain, "the main impetus". The fields stay dormant to avoid a migration. Merge date unverified; oppia-ml was archived after its last push on 2 Dec 2024. Claude's read: an ML feature that never reached users still cost every contributor.
- **R-05 dated.** The Improvements tab was introduced 14 Jan 2019, launched 28 Oct 2019, turned off by default 29 Mar 2020 and emptied 29 Jun 2020. It was rebuilt as stored task records between Jun and Oct 2020 (CHANGELOG), and its flag is now in the prod stage list. Whether it is on at oppia.org is unverified.
- **Not a reversal:** full users still create and publish their own lessons (`role_services.py`; README). The narrowing is curation, not permissions.

## 9. Against Amos's problem list (notable rows)

| # | Problem | What Oppia does |
|---|---|---|
| 1a | No version control | Command log, snapshots, revert, command-level merge (code) |
| 8 | Objectives sit unused | Skills drive practice and the misconception gate (code) |
| 9 | QA is manual | Misconception and learner-answer gates; author-flagged stale translations (code) |

Nothing notable on: 1b–1g, 2, 4, 5, 7, 10. Problems 3 and 6: as in the Nov 24 review.

## 10. Distribution and standing

Channel: research or nonprofit network (GSoC volunteers, funders). Adoption comes from the mission and the curated curriculum, not from authors choosing the tool.

## 11. What users say

No authoring talk was found. Adjacent evidence from ASSISTments (LAK '23): teachers' predicted common wrong answers often didn't appear among real ones (about 32% did for Order of Operations). That supports gating on observed answers, not only authored misconceptions (Claude's inference).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-66 and P-67 (new); P-13, P-20, P-33, P-37, P-38 and P-52 extended.
- **Pitfalls:** checks that run only on the client; response branches without IDs; design kept in Docs.
- **Feature scope:** misconception coverage gate · Later, designed for in v1 · kept. Unhandled-answer queue · Later · kept. **NEW:** edit-impact prompt for source edits that have translations · Later, designed for in v1 · a cheap localization signal. **NEW:** re-publish blocked while frequent learner answers have no response · Later · needs runtime data. **NEW:** delivery-target validation at save · Later, designed for in v1 · Oppia's mobile constraints.
- **ADR candidates:** misconception records · Armature · kept. **NEW:** objective or KC merge with a superseding pointer · Armature · identity lineage. **NEW:** edits as logged commands (renames keep identity; command-level merge) · tool · content storage.
- **Open questions:** learner answer data (option (c) shipped as a gate); localization layers (per-version translation records).

## 13. Gaps

No hands-on use. Unverified: the PR merge date and releases after 2022; whether the Improvements and misconception-tagging flags are on at oppia.org; and whether answer stats exist before first publish (so the gate likely bites only on republish). Rename behavior on re-import is inferred. No independent authoring reviews were found.

## 14. Sources

Original sources (accessed 2026-11-24):
- [oppia/oppia GitHub repository](https://github.com/oppia/oppia) (re-opened 2026-11-27)
- [Glossary of terms (wiki)](https://github.com/oppia/oppia/wiki/Glossary-of-terms)
- [Oppia's Mission (wiki)](https://www.github.com/oppia/oppia/wiki/Oppia's-Mission)
- [Lesson Creation Guide (wiki)](https://www.github.com/oppia/oppia/wiki/Lesson-Creation-Guide)
- [Teaching with Oppia (wiki)](https://www.github.com/oppia/oppia/wiki/Teaching-with-Oppia)
- [LaCE onboarding guide (wiki)](https://www.github.com/oppia/oppia/wiki/LaCE-onboarding-guide)
- [Actions and issues (wiki)](https://www.github.com/oppia/oppia/wiki/Actions-and-issues)
- [Lesson creator documentation, index](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/)
- [Key terms](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/start/terms.html)
- [Create a Lesson Card](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/creators/create-a-lesson-card.html)
- [Edit a lesson](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/creators/edit-a-lesson.html)
- [Lesson design tools](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/creators/lesson-design-tools.html)
- [Improve a lesson](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/creators/improve-a-lesson.html) (re-opened 2026-11-27)
- [Add prerequisite and acquired skills](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/creators/add-skills-to-lesson.html)
- [Translate a Lesson](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/contributors/translate-a-lesson.html)
- [Write a Question for a Skill](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/contributors/write-a-question.html)
- [Create a New Skill](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/admins/create-new-skill.html)
- [Oppia User Guide: Improving a lesson](https://oppia-user-guide.readthedocs.io/en/latest/lesson/improvements.html)
- [Oppia User Guide: Editing and Publishing a lesson](https://oppia-user-guide.readthedocs.io/en/latest/lesson/edit.html)
- [core/domain/state_domain.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/state_domain.py) (re-opened 2026-11-27)
- [core/domain/skill_domain.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/skill_domain.py) (re-opened 2026-11-27)
- [core/domain/question_domain.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/question_domain.py) (re-opened 2026-11-27)
- [core/domain/translation_domain.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/translation_domain.py) (re-opened 2026-11-27)
- [core/feconf.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/feconf.py) (re-opened 2026-11-27)
- [core/feature_flag_list.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/feature_flag_list.py) (re-opened 2026-11-27)
- [package.json](https://raw.githubusercontent.com/oppia/oppia/develop/package.json)
- [Oppia: a tool for interactive learning (Google Open Source Blog, Feb 2014)](https://opensource.googleblog.com/2014/02/oppia-tool-for-interactive-learning.html)
- [Oppia selected for GSoC 2026 (announcement list)](https://groups.google.com/g/oppia-gsoc-announce/c/SU7U-upyviI)
- [EdTech Hub: Oppia teacher-supported DPL study, Kenya](https://edtechhub.org/?p=24013)
- [Oppia.org UX Heuristic Audit Report (May 2026)](https://jonathankhobson.github.io/ux-heuristic-compass/examples/oppia-ux-audit-report.html)

New sources (accessed 2026-11-27):
- [CHANGELOG (to v3.2.9, 31 Dec 2022)](https://raw.githubusercontent.com/oppia/oppia/develop/CHANGELOG)
- [core/domain/exp_domain.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/exp_domain.py)
- [core/domain/exp_services.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/exp_services.py)
- [core/domain/translation_services.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/translation_services.py)
- [core/storage/translation/gae_models.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/storage/translation/gae_models.py)
- [core/domain/voiceover_domain.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/voiceover_domain.py)
- [core/domain/stats_services.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/stats_services.py)
- [core/domain/improvements_domain.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/improvements_domain.py)
- [core/storage/improvements/gae_models.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/storage/improvements/gae_models.py)
- [core/storage/base_model/gae_models.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/storage/base_model/gae_models.py)
- [core/storage/question/gae_models.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/storage/question/gae_models.py)
- [core/domain/story_domain.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/story_domain.py)
- [core/domain/skill_services.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/skill_services.py)
- [core/domain/role_services.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/domain/role_services.py)
- [core/platform/models.py](https://raw.githubusercontent.com/oppia/oppia/develop/core/platform/models.py)
- [question-validation.service.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/services/question-validation.service.ts)
- [question.model.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/domain/question/question.model.ts)
- [questions-list.component.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/components/question-directives/questions-list/questions-list.component.ts)
- [question-suggestion-editor-modal.component.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/pages/contributor-dashboard-page/modal-templates/question-suggestion-editor-modal.component.ts)
- [exploration-warnings.service.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/pages/exploration-editor-page/services/exploration-warnings.service.ts)
- [improvements.service.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/services/improvements.service.ts)
- [exploration-editor-page.constants.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/pages/exploration-editor-page/exploration-editor-page.constants.ts)
- [app.constants.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/app.constants.ts)
- [state-top-answers-stats.service.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/services/state-top-answers-stats.service.ts)
- [mark-translations-as-needing-update-modal.component.ts](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/components/forms/forms-templates/mark-translations-as-needing-update-modal.component.ts) and [.html](https://raw.githubusercontent.com/oppia/oppia/develop/core/templates/components/forms/forms-templates/mark-translations-as-needing-update-modal.component.html)
- [oppia-ml README (deprecated)](https://raw.githubusercontent.com/oppia/oppia-ml/develop/README.md)
- [PR #21356: Drop ML classification and prediction functionality](https://github.com/oppia/oppia/pull/21356)
- [Oppia-ml Extension (wiki, last edited Jul 2017)](https://www.github.com/oppia/oppia/wiki/Oppia-ml-Extension)
- [oppia-ml on ecosyste.ms (archived)](https://awesome.ecosyste.ms/projects/github.com%2Foppia%2Foppia-ml)
- [Oppia v3.2.5 release announcement (May 2022)](https://groups.google.com/g/oppia/c/5gIihnjc7_0)
- [Improving a lesson (lesson creator docs source)](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/_sources/lesson/improvements.rst.txt)
- [Contributor dashboard (wiki, edited Aug 2024)](https://github.com/oppia/oppia/wiki/Contributor-dashboard)
- [Write a Question (docs source)](https://oppia-lesson-creator-documentation.readthedocs.io/en/latest/_sources/contributors/write-a-question.rst.txt)
- [Guide to planning a lesson (2019)](https://oppia-user-guide.readthedocs.io/en/latest/admins/guide.html)
- [Playtesting explorations (wiki)](https://github.com/oppia/oppia/wiki/Playtesting-explorations)
- [Gurung et al., Can Teachers Predict Common Wrong Answers? (LAK '23)](https://par.nsf.gov/servlets/purl/10443561)

Failed or empty: raw `classifier_domain.py`, `classifier_services.py`, storage `classifier/gae_models.py` (404, removed); GitHub releases and commit dates (not shown); a release-notes search found no post-2022 notes. Opened but irrelevant: arXiv 2606.02970 (no Oppia content).
