Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#ae899b50-a348

# Review: OLI Torus

OLI Torus, Open Learning Initiative, Carnegie Mellon University (Simon Initiative; contributors include ASU ETX, KTH, Unicon, WyeWorks) · as of 2026-11-27 · reviewer: Claude · depth: Full · tool type: 3. Courseware platforms + 11. Intelligent tutoring and adaptive tutor authoring · basis: desk research and source code (raw files); hands-on: no; Amos's notes: no · 73 sources opened (about 50 raw code and design files, 23 web pages) · evidence tier: A (source code, design docs, project docs and papers, plus two independent sources; independent evidence is thin)

**Expected idea:** Objectives linked to skills and pages, with per-objective dashboards feeding course improvement. · **Held?** partly. Objectives are first-class revisioned records linked per activity part and per page, and four things read the links (proficiency, bank selection, author-time warnings, AI prompts). But the many-to-many objective ↔ skill model belongs to legacy OLI: Torus folded skills into sub-objectives · **Matches queue description?** yes

## 1. What's different here

1. **Objectives are versioned records linked per activity part, and four mechanisms read the links (Extends P-46, P-33, P-17, P-03).** An objective is a `resource` of type `objective` with the same revision chain as pages, and a resource ID that is global across projects (from code; design doc). An activity revision stores `objectives` as a map from part ID to objective IDs; a page stores `objectives.attached` (from code). What reads them:
   - **Proficiency:** each evaluated part attempt is credited to the objectives tagged on *the activity revision the learner attempted*, counting first attempts, correct answers and hints, with sub-objectives rolled into parents (from code, `summary.ex`, `metrics.ex`).
   - **Bank selection:** filters by objective, tag or type (help).
   - **Pedagogy review:** dismissable "no attached objectives" (activity) and "no attached activities" (page) warnings, each tied to a revision ID (from code).
   - **Delete guards:** a sub-objective still referenced by a page, an activity part or a selection condition can't be deleted, and unlinking from its last parent is refused; detaching previews every referencing page and activity (from code, `objective_editor.ex`, `publishing.ex`; no equivalent guard found on the general objective delete).

   Unlike Canvas's separate alignment row (P-46), the link lives inside the content revision, so old evidence keeps the tags it was earned under.
2. **The measurement model is pinned per section, with parameters on content revisions (Extends P-46; the version pin and parameter envelope are added to P-46).** Projects and sections carry `learning_model_version` (`naive` or `lkt_aoa`); delivery dispatches on "the Section's pinned semantic model version" (from code). Parameters are a typed, self-describing envelope (schema version, model, model version, type, payload): `beta_lo` on an objective revision, `beta_difficulty` per activity part. Validation rejects a type mismatch and drops parameters for deleted parts (from code). Legacy OLI's own 2014 paper says it did not allow "pluggable predictive models of mastery" and "When the skills map is changed, all pre-existing student mastery data is deleted." The code is recent (`metrics.ex` cites a 2026-09-01 decision). Canvas declares a named mastery rule per outcome, course or account (P-46), but unversioned, and moving it up a level reset records (R-13); DataShop's alternative models (P-49) are scored after the fact, not chosen for delivery. Claude's inference: Torus is the first reviewed tool to pin a versioned scoring model to a delivery cohort.
3. **Publish classifies its own changes (Extends P-37; a type-8 "usually missing" item).** `diff_publications` marks resources added, changed or deleted; any added, changed or deleted container makes the release major, anything else minor (from code; help, Dec 2022). Sections stay on their publication until updated; an update keeps a declared list of section-owned fields (dates, attempts, scoring, feedback mode) (from code, `updates.ex`). Crude, but computed rather than judged.
4. **Instructive failure: the legacy skills spreadsheet.** Legacy OLI kept objectives, skills and part mappings in a three-tab spreadsheet loaded by shell script, one error per run; its makers called it "painful, error-prone, and inaccessible" (slides). Torus moved tagging into the editor. The course-digest migrator turns legacy skills into Objective resources (`originalType: 'skill'`; BKT-style fields `p`, `gamma0`, `gamma1`, `lambda0` are set, but the helper returns defaults, so legacy values are dropped) and stores skillref IDs on the parent objective as sub-objective references, and still needs per-course repairs such as a "French 1 ordinal repair" for mappings keyed by question position (from code, `convert.ts`).

*If Torus disappeared,* the idea lost would be objectives that ride inside versioned content all the way to learner evidence, with the scoring model pinned per cohort.

## 2. Snapshot
Torus (launched Fall 2020) is OLI's MIT-licensed authoring, delivery and analytics platform, launched into LMSs over LTI 1.3. It hosts OLI's mainly STEM catalog plus faculty-authored courses. It sits between courseware platforms such as Open edX and research tutors such as CTAT and OATutor: OLI's learning-engineering methods, delivered as a hosted service.

## 3. Baseline check

| Type | Baseline item | Present / partial / missing | Note |
|---|---|---|---|
| 3 | Fixed hierarchy | Present | |
| 3 | Hosted or LTI with passback | Present | LTI 1.3 (AGS, NRPS) |
| 3 | Open, exportable source | Present | JSON zip: `_project`, `_hierarchy`, `_media-manifest`, one file per resource (from code) |
| 3 | Banks with selection rules | Present | By objective, tag or type |
| 3 | Learner analytics | Present | Per-objective, page and container proficiency |
| 11 | Steps with expected answers | Present | Parts with rule-string responses |
| 11 | Hints and feedback on steps | Present | Three default hints per part ("deer in headlights, cognitive, bottom out") |
| 11 | Step-level skills driving mastery | Present | Objectives or sub-objectives per part |
| 11 | Wrong-answer branches | Present | Targeted feedback; adaptive rules and trap states |
| 11 | Research-grade logs | Present | DataShop export |
| 11 | LMS delivery | Present | LTI only |

**"Usually missing" items present:** type 11 objectives above skills (objectives parent skill-level sub-objectives); type 11 stable skill identity (sub-objectives are resources with global IDs); type 3 review tied to a revision, partly (automated warnings carry a revision ID; no human sign-off). **Still missing:** SCORM, rationale, designer-friendly editing (UCF: "an overwhelming degree of granular control"). **Lens:** depth on the objective model, authoring, upstream design and the data loop.

## 4. Facts
- **Maturity:** 8,704 commits, 119 stars, 41 forks (2026-11-27); v0.35.0; two or three releases a year (v.33, Jun 2026). Since v.33, PRD, design and plan documents for features are required in the repo under an AI-agent workflow (docs/README).
- **Deployment and price:** managed instance or self-hosted (Elixir/Phoenix, PostgreSQL, ClickHouse); MIT. OLI courses are CC BY-NC-SA; sections can carry student paywalls (from code).
- **Adoption:** no current counts. Legacy paper (30 Apr 2014): over 100,000 students in academic OLI courses, over one million in free versions.
- **Output:** LTI only; JSON export; DataShop and analytics snapshots (from code).

## 5. Data model

```
Project {slug, version, family, parent_project (project_id), learning_model_version,
         auto_update_sections, experiments_enabled, alternatives_enabled}  [code]
  <-> Resource (many-to-many: projects share resources; global id)        [code; design doc]
Resource 1--* Revision                                                    [code]
  Revision {resource_type: page|container|activity|objective|tag|
            alternatives|bibentry|secondary, previous_revision_id, slug
            (changes with title), title, content(JSON), children[],
            objectives: page {attached:[obj_res_id]} | activity {part_id:[obj_res_id]},
            tags[], activity_refs[], purpose: foundation|application|deliberate_practice,
            relates_to[], graded, max_attempts, scope: embedded|banked,
            resource_scope: project|blueprint|section,
            learning_model_parameters: {schema_version, model:lkt_aoa,
              model_version, parameter_type: learning_objective{beta_lo} |
              activity{parts:{part_id:{beta_difficulty}}}}}               [code]
  Objective revision: children[] = sub-objective resource ids;
    a sub-objective may have several parents; unlink refused if it would orphan;
    sub-objective delete refused while referenced by page, part or selection condition [code]
    UI: two levels only                                                   [documented, help 2022]
Activity content.authoring.parts[] {id, responses[{rule|matchConfig, score,
    feedback, correct, showPage}], hints[], explanation, scoringStrategy,
    gradingApproach: automatic|manual, targets[], triggers[(AI)]}         [code]
ActivityRegistration {slug, authoring/delivery/preview element+script,
    allow_client_evaluation, globally_available, variables[], LTI deployment?} [code]
Publication {project, edition.major.minor, published}                     [code]
  PublishedResource (publication, resource) -> revision                   [design doc]
Section {type: enrollable|blueprint(product), blueprint_id, base_project,
    learning_model_version, apply_major_updates, lti_1p3_deployment}      [code]
  SectionsProjectsPublications (section, project) -> publication (remix: many projects) [code]
  SectionResource {resource, revision, section-owned settings kept on update,
    objectives (projected), scheduling}                                   [code]
ResourceAccess -> ResourceAttempt {revision_id} -> ActivityAttempt {revision_id}
    -> PartAttempt {part_id, response, feedback, hints[], score}          [code]
ResourceSummary (section, project, user, resource_id [objective|activity|page],
    part_id, num_correct, num_attempts, num_hints, num_first_attempts(_correct)) [code]
Qa.Review(project, type) -> Warning {revision_id, subtype, is_dismissed}  [code]
```

- **Enables:** evidence tied to the tagging in force when earned; where-used and delete guards; shared sub-objectives (one skill under two objectives) without a skill type; one resource ID across a project family for diff and migration (project says).
- **Prevents:** alignment as a queryable relation with provenance: links are JSON on content revisions, so checks run `jsonb_path` scans (from code).
- **Prevents:** more than two levels (UI). The parent rollup double-counts an activity tagged to both parent and child, an accepted risk ("Option B," decision dated 2026-09-01, cited in code).
- **Variants:** an `alternatives` resource groups variants under select-all, learner-preference or experiment-controlled strategies; the old `upgrade_decision_point` value survives as a read alias (from code). No locale model.

## 6. How it works
- **Authoring model:** form editors per activity type; adaptive pages use screens and rules (Smart Sparrow/ETX lineage); a flowchart mode (v.24, 2023) sits between basic and full adaptive authoring for novices (vendor). No demonstration or mass production.
- **Upstream design (lens):** legacy practice wrote objectives, then a skills map built by "a more intuitive process" or by formal cognitive task analysis, decomposed "only to the point of being actionable" (slides). Torus keeps objective → sub-objective → part tags; no CTA artifact or rationale is stored.
- **Data loop:** author Insights (relative difficulty, first-try and eventually-correct; changelog 2021–22); DataShop export (about 2021); low-proficiency sub-objective views (v.32); a GenAI Instructor Intelligent Dashboard (v.33, vendor, unverified). Legacy DataShop learning curves drove skill splits and merges (slides). No route from Insights to an author task was found.
- **QA:** Accessibility, Content, Pedagogy (and optional Equity) reviews; advisory only (from code).
- **AI:** DOT activation points (v.30, May 2025): author prompts on parts (hint, wrong answer, feedback), objectives ("explain objective") or adaptive components; the runtime adds the question model and learner response for answer, hint and feedback triggers; "explain objective" carries the objective title in the trigger's own data (from code). Learner-facing only.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Activities shared by reference; project families share resources; sections pull new publications |
| Updating a delivered course | Pinned publication per section; major/minor computed; section settings preserved; attempts pin revisions |
| Localization and variants | None; `alternatives` groups for preference or experiment |
| Identity | Global resource IDs; slugs per revision; part IDs inside activity JSON |
| How AI writes reach content | They don't (runtime tutor only) |
| How review binds | Automated warnings per revision; no human sign-off |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Alignment storage: separate link ↔ field on content | Field on content revision | Evidence inherits the attempted revision's tags; no orphan link rows | No link provenance; JSON scans for where-used | Code |
| Skill model: separate KC type ↔ second objective level | Sub-objectives | One editor; stable IDs | Two levels max; double-counting accepted | Code; help 2022 |
| Change: push ↔ pin | Pin per section, computed classification | Live sections stay stable | A coarse rule (containers = major) | Code; help |
| Surface: one editor ↔ tiers | Basic, flowchart, full adaptive | Novice entry point | Three models to support | v.24 post; roadmap |
| Author | Learning engineer first, faculty-approachable (core beliefs) | Rich data | "Overwhelming" controls | UCF 2024 |
| Scope | Platform | Closed data loop | No SCORM; content stays on Torus | Code |

## 8. Reversals and removals
- **Legacy skills spreadsheet → in-editor sub-objectives (2020 onward).** Stated reasons (slides): painful, error-prone spreadsheets; rigid two tiers; no pluggable model; map changes erased mastery data. Torus kept two tiers (help, Nov 2022); pluggable models came only with section-pinned `learning_model_version` (code, 2026). Lesson (Claude's read): moving alignment into the editor fixed authoring; the measurement rigidity took six more years.
- **Page-level objectives added** in 0.19.0 (2022-05-03, changelog: "Allow learning objective attachment to pages"); legacy OLI attached objectives to pages, so Claude reads this as a restoration; no reason stated.
- **Adaptive authoring absorbed, then simplified.** Pearson's purchase of Smart Sparrow forced ETX to move more than $15M of lessons onto Torus (e-Literate, Nov 2020). Flowchart authoring followed in 2023; in Dec 2025 the roadmap still aimed to lower "the barrier to entry."
- **Checked, none found:** changelog removals (feature notes stop Oct 2023), release posts, roadmaps; GitHub releases rate-limited.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Resource/revision/publication model, pinned per section; diff between publications | Code; design docs |
| 1b | Export after every change | No: publish once, sections take the update | Code |
| 8 | Objectives unused | Objectives drive proficiency, bank selection, QA warnings and AI prompts | Code |
| 9 | Manual QA | Warnings for missing objectives or activities; advisory | Code |
| 3 | SMEs can't see alignment | Objectives page shows attachments; instructors see objective-to-question maps (v.32) | Vendor |

Nothing notable on: 1c–1g, 2, 4–7, 10.

## 10. Distribution and standing
- **Channel:** research and nonprofit network (Simon Initiative, Hewlett origins), institution-hosted LMS links, a free catalog.
- **Standing:** no current adoption figures. UCF's 2024 evaluation found "limited external adoption examples" and could locate no Torus-specific efficacy studies (independent). Claude's hypothesis: the payoff (objective data) reaches instructors and researchers, while authoring cost lands on faculty without learning-engineer support. The pattern is the same as CTAT's.

## 11. What users say
Practitioner talk is scarce. UCF (Jun 2024, independent desk evaluation): sparse docs, excessive controls, hard batch import, thin accessibility docs, strong functionality scores. Villanova (Jul 2026): STEM-heavy catalog, content reachable only via the LMS link, NC licence limits remixing.

## 12. Implications for SuperStructure (all Claude's leans)
- **Pattern cards:** No new card: the version-pinned measurement model per delivery is folded into P-46. Extends P-46, P-33, P-17, P-03, P-37, P-01 (static list of section-owned fields), P-09 (flowchart tier), P-44 and P-04 (one variant mechanism for preference and experiment).
- **Pitfalls:** alignment hidden in content JSON; positional spreadsheet mappings; a double-counting rollup.
- **Feature scope candidates:** objective links per item part, credited through the attempted revision · Later, designed for in v1; advisory "no objective"/"no practice" warnings keyed to revisions · v1; objective delete guard with where-used preview · v1; computed change classification on publish · Later, designed for in v1; objective-filtered bank selection · Later (CoQui/Quiver).
- **ADR candidates:** measurement model version pinned per delivery, with typed, schema-versioned parameter envelopes on objective and item-part revisions · Armature; parent-objective rollup policy as a named record · Armature (extends the mastery-rule candidate); sub-objective sharing with a no-orphan rule · Armature (evidence for relation cardinality).
- **Open questions:** new evidence for "Knowledge components as their own record type": Torus uses a second objective level instead. Options: (a) separate KC type (OATutor, DataShop); (b) KCs as sub-objectives (Torus); (c) sub-objectives with a `kind` facet. Lean: (c). Evidence for "one canonical KC map or several": one model pinned per section, alternates left to DataShop. Evidence for "learner data back into authoring": Insights and dashboards exist, no author-task routing.

## 13. Gaps
- No hands-on use; Insights, the objectives UI and the v.33 dashboard were not seen.
- The GitHub tree, releases page and code archive were blocked or rate-limited, and the DataShop export module could not be located. How KCs are written to DataShop is unverified.
- What `lkt_aoa` stands for, how its parameters are estimated, and the proficiency thresholds are unverified. The learning-model PRDs cited in the code returned 404.
- Whether minor updates are applied automatically is inferred from field names (`auto_update_sections`, `apply_major_updates`) and release posts.

## 14. Sources
All accessed 2026-11-27. Code files are raw files from github.com/Simon-Initiative/oli-torus (master).
- [oli-torus repository page](https://github.com/Simon-Initiative/oli-torus)
- [README.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/README.md) · [ARCHITECTURE.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/ARCHITECTURE.md) · [CHANGELOG.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/CHANGELOG.md) · [docs/README.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/docs/README.md)
- Design docs: [high-level.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/docs/design-docs/high-level.md), [publication-model.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/docs/design-docs/publication-model.md), [core-beliefs.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/docs/design-docs/core-beliefs.md), [introduction.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/docs/design-docs/introduction.md), [attempt.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/docs/design-docs/attempt.md), [genai.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/docs/design-docs/genai.md), [index.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/docs/design-docs/index.md), [guides/activities/overview.md](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/guides/activities/overview.md)
- Code: [revision.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/resources/revision.ex), [resource_type.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/resources/resource_type.ex), [publication.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/publishing/publications/publication.ex), [publishing.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/publishing.ex), [objective_editor.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/authoring/editing/objective_editor.ex), [project.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/authoring/course/project.ex), [section.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/sections/section.ex), [section_resource.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/sections/section_resource.ex), [updates.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/sections/updates.ex), [blueprint.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/sections/blueprint.ex), [remix.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/remix.ex), [resource_attempt.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/attempts/core/resource_attempt.ex), [activity_attempt.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/attempts/core/activity_attempt.ex), [part_attempt.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/attempts/core/part_attempt.ex), [activity_registration.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/activities/activity_registration.ex), [qa.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/qa.ex), [qa/reviewers/pedagogy.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/qa/reviewers/pedagogy.ex), [qa/warning.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/qa/warning.ex), [snapshots/worker.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/snapshots/worker.ex), [analytics/summary.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/analytics/summary.ex), [metrics.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/metrics.ex), [learning_model.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/learning_model.ex), [model_version.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/learning_model/model_version.ex), [parameters.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/learning_model/parameters.ex), [parameters/validation.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/learning_model/parameters/validation.ex), [v2 parameter structs](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/learning_model/v2/learning_objective_parameters.ex), [alternatives.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/resources/alternatives.ex), [explanation_strategy.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/resources/explanation_strategy.ex), [conversation/triggers.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/conversation/triggers.ex), [interop/export.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/interop/export.ex), [section_resource_migration.ex](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/lib/oli/delivery/sections/section_resource_migration.ex), [activities/types.ts](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/assets/src/components/activities/types.ts), [multiple_choice/manifest.json](https://raw.githubusercontent.com/Simon-Initiative/oli-torus/master/assets/src/components/activities/multiple_choice/manifest.json)
- course-digest: [README](https://raw.githubusercontent.com/Simon-Initiative/course-digest/master/README.md), [objectives.ts](https://raw.githubusercontent.com/Simon-Initiative/course-digest/master/src/resources/objectives.ts), [skills.ts](https://raw.githubusercontent.com/Simon-Initiative/course-digest/master/src/resources/skills.ts), [convert.ts](https://raw.githubusercontent.com/Simon-Initiative/course-digest/master/src/convert.ts)
- OLI help: [How to add objectives and sub-objectives (Nov 2022)](https://olihelp.freshdesk.com/support/solutions/articles/32000033141-how-to-add-objectives-and-sub-objectives); [What are learning objectives and skills? (Jun 2018)](https://olihelp.freshdesk.com/support/solutions/articles/32000023904-what-are-learning-objectives-and-skills-); [Activity bank](https://olihelp.freshdesk.com/support/solutions/articles/32000033142-how-to-use-torus-s-activity-bank); [Publish (Dec 2022)](https://olihelp.freshdesk.com/support/solutions/articles/32000033143--publish-how-publish-to-torus-and-to-linked-lms); [Torus Authoring Capabilities folder](https://olihelp.freshdesk.com/support/solutions/folders/32000036837)
- OLI site: [Torus releases](https://oli.cmu.edu/category/torus/torus-releases/); [v.24](https://oli.cmu.edu/torus-v-24-update); [v.27](https://oli.cmu.edu/torus-v27/); [v.29](https://oli.cmu.edu/?p=32681); [v.32](https://oli.cmu.edu/torus-v-32-blog-post/); [Roadmap Dec 2025 (PDF)](https://oli.cmu.edu/wp-content/uploads/2025/11/Torus-Product-Roadmap-Dec-25.pdf); [Torus page](https://oli.cmu.edu/torus/); [Torus Community](https://oli.cmu.edu/?p=29646); [About](https://oli.cmu.edu/about/); [Home](https://www.oli.cmu.edu/); [CC-OLI pilot evaluation](https://oli.cmu.edu/cc-oli-pilot-evaluation/)
- Papers and talks: [Bier, Lip, Strader, Thille, Zimmaro 2014, An Approach to KC/Skill Modeling in Online Courses (project-authored)](https://research.google/pubs/an-approach-to-knowledge-componentskill-modeling-in-online-courses/); [Strader, An approach to skill mapping in online courses (slides/paper text, project-authored, dated 30 Apr 2014)](https://www.slideshare.net/slideshow/an-approach-to-skill-mapping-in-online-courses/58808235)
- Independent: [UCF CDL, 2024 Personalized Adaptive Learning Platforms Evaluation (Jun 2024)](https://cdl.ucf.edu/wp-content/uploads/2024/08/UCF2024PALEvaluation.pdf); [Villanova KB: OLI Torus (Jul 2026)](https://villanova.teamdynamix.com/TDClient/2759/UNIT/KB/PrintArticle?ID=163404); [Feldstein, A Next-Generation Open Source Courseware Platform Collaboration (e-Literate, Nov 2020)](https://eliterate.us/a-next-generation-open-source-courseware-platform-collaboration/); [A Courseware Platform for Expressing Pedagogical Intent (e-Literate via TagTeam, Jan 2021)](https://tagteam.harvard.edu/hub_feeds/2060/feed_items/2853337); [CMU Simon news, Mar 2021](https://www.cmu.edu/simon/news/stories/oli-learning-tool-library-elixir.html)

Failed fetches: GitHub releases page (rate limited twice); github.com tree pages (robots); codeload archive (repository not enabled for this session); simon-initiative.github.io search data (proxy 403); learning-model PRD paths and DataShop module paths (404); Bier 2014 PDF (proxy 403).
