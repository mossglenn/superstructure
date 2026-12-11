Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#3266fb30-8fdd

# Review: D2L Brightspace Learning Outcomes and Awards

D2L Brightspace Learning Outcomes (outcome sets, alignment, achievement scales, Mastery View), legacy Competencies, Awards, and course copy / Source Courses (D2L Corporation; proprietary) · as of 2026-11-30 · reviewer: Claude · depth: Light · tool type: 12. LMS outcomes and course blueprints · basis: desk research (Valence API reference, vendor help via institutional mirrors, release notes, BDS docs); hands-on: no; Amos's notes: no · 38 pages opened (22 searches) · evidence tier: A (API reference and vendor help plus independent sources; most community.d2l.com KB article bodies did not render, so vendor help was read through institution-hosted copies)

**Expected idea:** Outcomes aligned to rubric criteria and activities with a Mastery View; tests whether alignment-keyed evidence (Canvas, P-46) or per-link actions (Moodle, P-73) is the norm. · **Held?** partly. Alignment to rubric criteria, quiz questions and activities with a Mastery View holds. Brightspace is neither model: each evaluation row stores a computed level beside the level a person entered, and the overall level is a suggestion that the instructor confirms, overrides and publishes. Whether evaluation rows point to the alignment record is unverified · **Matches queue description?** partly. There is no blueprint sync. Copied outcomes are linked to their source, and a Createspace sync is on the roadmap.

## 1. What's different here

1. **The computed level is stored beside the entered level, on every evaluation (New, proposed P-97 "Computed suggestion kept beside the human judgment").** An outcome demonstration carries both `AutomaticallyGeneratedScaleLevelId` and `ExplicitlyEnteredScaleLevelId`, and override is detectable as the two differing (BDS columns via a third-party ETL guide; D2L's field reference not opened). At activity level, a rubric criterion's level maps to an achievement level by percentage, or by level count with a documented fitting rule. At course level, Mastery View suggests an overall level per learner and outcome by Most Common, Most Recent, Highest or Decaying Average (author-set decay rate), or none, over instructor-chosen activities (vendor help). A method change recalculates suggestions, but "Any prior evaluations with manual overrides or feedback are not affected by changing calculation methods" (vendor help, SDBOR copy). Overall levels are published per learner and can be retracted (D2L KB article titles "Publishing and retracting achievement evaluations in Mastery View"; bodies not read); the data sets call them "checkpoints," and draft evaluations are left out of the demonstrations data set (vendor BDS intro, 19 May 2021). Canvas computes with no human step (P-46); Moodle routes to a human with no computation (P-73). Brightspace computes a proposal and keeps the human decision beside it: "the rule proposes, a person decides," shipped for mastery (Claude's read; checked against P-46, P-73, P-24, P-25).
2. **Copied outcomes stay linked to their source (Extends P-01, P-17; a type-12 "usually missing" item, partly shipped).** A course copy gives the target a *reference* to each course outcome. Source edits flow to every target; targets edit only after an irreversible unlink ("there is no undoing this function"), allowed for authored outcomes only, while ASN and program outcomes stay linked. A program outcome can't be deleted while any target uses it, and rubric-criterion alignments copy "as expected" (vendor help, SDBOR copy). The API's `SourceOrgUnitId` records where an outcome instance was defined (API). Canvas copies duplicate outcomes instead. Limits: source adds and deletes don't propagate (MSU guide), there are no per-field overrides or version pins, and it works within one instance.
3. **Identity rules are written into the import contract (Extends P-70).** Outcomes have an `OutcomeId` GUID; `SourceType` is `asn` (ASN URI as `SourceId`) or `lores` (authored). Bulk import merges into the set matched by `ImportId` and "will never remove or alter existing outcomes"; authored outcomes count as the same when short code, description and parent match (API). Re-import identity is therefore *content equality*: fix a typo and the next import makes a new outcome. That is a third key style beside the agreed key (Moodle, Open edX) and the publisher UUID (CASE); the no-delete rule is the opposite of R-70.
4. **Outcome-driven release (a type-12 "usually missing" item, found shipped; Confirms P-56 only loosely).** Since 20.24.11 (Nov 2024), a release condition fires when a learner reaches a set achievement level on an outcome in an assignment, quiz or discussion (TCU's summary of the D2L release notes), stored as outcome ObjectId plus `ScaleLevelId` (D2L's Release Conditions data set documentation, via BCIT's copy). It can be aligned only to activities in those three tools. Conditions stay met once met (TMU guide). Whether it can read the overall Mastery View level is unverified.

**Most instructive failure:** the replacement shipped with less than the tool it replaced, and the old one was frozen anyway. Legacy Competencies had automatic thresholds, program aggregation and alignment to overall quizzes and grade items; Learning Outcomes "is strictly course based" and "There is no reporting tool for Learning Outcomes in the LE" (Minnesota State comparison), and thresholds are a paid add-on (Achievement+; API). Creating competencies was switched off on 2026-05-21 (section 8).

## 2. Snapshot
Brightspace Learning Outcomes (backed by the LOReS microservice) holds org- and course-level outcome sets, imported from ASN or CSV or authored, aligned to activities and rubric criteria, evaluated per activity and summarized in the gradebook's Mastery View. It is used for ABET and program assessment and in K-12 standards-based grading. Awards issues badges and certificates by release condition and is Open Badges 2.0 Issuer certified.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Outcome records importable from frameworks | Present; **no CASE** | ASN URI import, CSV, JSON bulk import/export (API 1.92, Feb 2026). `SourceType` is only `asn` or `lores`. Not CASE certified in the 1EdTech directory |
| Aligned to rubric criteria, banks, quizzes | Present, finer than Canvas | 10 activity types incl. ContentObject, LtiLink, Checklist, QuizQuestion, RubricCriterion. Alignments are typed direct or indirect (inherited from a rubric). Only leaf outcomes are assessable (LCC) |
| Mastery calculated from aligned evidence | Present, as a suggestion | Four methods plus none. Human override and publish (1.1) |
| Blueprints pushed to copies with locks | Missing (watch) | One-to-one copy only (community thread; Sinclair crosswalk). Source Courses need manual updates. Createspace: the roadmap's Nov–Jan item "Sync to Unlimited Linked Courses" says it "removes the batch limit of 50", which implies a linked-course sync of learning objects already exists in some form; no release note or help for it was found (unverified). Locks unknown |
| Coverage figure from alignment records | Present, advisory | Content Standards gauge (% of outcomes aligned) and a "no course material" filter |

Usually-missing items found: objective identity across copies (partial, 1.2); outcome-driven release (1.4). Lens applied: depth went to the alignment and evaluation model, copy identity and the Competencies reversal. Awards is summarized.

## 4. Facts
- **Maturity:** Learning Outcomes has been on its own data sets since 20.21.06 (Jun 2021). "Programs" was renamed "Outcome Sets" (20.25.07, high-impact timeline); multiple sets per course in 20.25.11 is unverified (not in the timeline, the Minnesota State 2026 list or D2L's What's new); Outcome Sets, Alignment and Scale APIs followed in 2026 (20.26.2, .4, .8); set-level scales came in 20.26.07.
- **Pricing signal:** achievement thresholds and the Outcome Achievement Dashboard need the Achievement+ add-on (API; vendor article). No prices published.
- **Output:** REST API (OAuth2 scopes per sets, alignments and scales), BDS data sets, Open Badges 2.0 (Issuer, certified 2026). No CASE or CLR.

## 5. Data model

```
OutcomeSet [API]          OutcomeSetId (D2LID; 0 = primary course set), Name, ScaleId,
                          AchievementThresholdLevelId (Achievement+ only), Outcomes[] (roots)
                          org level, or org-unit level with Change: Override|Remove|Reset of scale/threshold
Outcome [API]             OutcomeId (GUID), SourceType asn|lores, SourceId (ASN URI | =OutcomeId),
                          SourceOrgUnitId (where defined; null = org set), ShortCode, Description, Children[]
ImportExportOutcomeSet [API]  ImportId (string ≤256) -> merge, never remove/alter;
                          authored equivalence = (ShortCode, Description, parent)
Alignment [API]           (OutcomeSetId, OutcomeId, Direct bool) on an activity
AlignedActivity [API]     ActivityType {ContentObject, DiscussionTopic, Assignment, LtiLink, Quiz, Survey,
                          Checklist, SelfAssessment, QuizQuestion, RubricCriterion}, ObjectId
                          (RubricCriterion = "{rubricId}_R_{criterionId}"), RubricId, QuestionId
                          UpdateAlignment: add|remove|replace; locked rubric -> refused
Scale / ScaleLevel [API]  2–10 levels, Color, Name, PercentThreshold, IsAchievementThreshold
Rubric level -> achievement level mapping [documented]  by % or by level count, editable per rubric
Outcomes Demonstrations [BDS, via third-party ETL; field list not opened]
                          RegistryId, OutcomeId, AssessedUserId, AssessedDate, IsPublished,
                          AutomaticallyGeneratedScaleLevelId, ExplicitlyEnteredScaleLevelId
                          two kinds: activity evaluation | overall "checkpoint"  [documented]
                          link from demonstration to alignment row: UNVERIFIED
Outcomes Assessed Checkpoints [BDS]  Mastery View calculation settings
Registry / Registry Owners [BDS]   registry per course or program; Outcomes in Registries
Release condition (outcome) [documented: D2L BDS docs, BCIT copy]  guid_1 = outcome ObjectId, guid_2 = ScaleLevelId
Course copy [documented]  target references source outcome; unlink = permanent copy
Award [API]               AwardId, AwardType Badge|Certificate, Criteria (text), Expiry rule, Issuer*
  Association             OrgUnitId, ConditionSet(ReleaseConditions), Credit, HiddenAward
  IssuedAward             IssuedToUserId, Criteria + Evidence (free text, required), IssuedDate,
                          ExpiryDate, Share{Profile, Mozilla, Eportfolio}   # no outcome field
```

- **Enables:** gap and where-used queries by API; `AlignedOrgUnits` is a cross-course where-used per outcome. The direct/indirect flag separates authored alignments from rubric-inherited ones. Overrides stay detectable.
- **Prevents:** versioning. A source outcome edited mid-term silently changes the meaning of evaluations already given in linked targets (Claude's inference; the trigger for "locked" icons is undocumented).
- **Prevents:** a typed award-to-outcome link; award criteria and evidence are free text.

## 6. How it works
- **Authoring model:** admins build scales and org outcome sets; courses import them, or instructors author in a development course and copy it out. Alignment happens inside each tool. Quiz-level alignment is "scheduled for future release" in the UI (MSU) though the API lists `Quiz`.
- **Design context:** read by humans (Mastery View, coverage gauge), suggestion rules and release conditions. AI: D2L Lumi Outcomes (with Lumi Pro enabled per course) suggests up to three outcome alignments for an assignment, discussion, page or quiz question from the course outcomes and the item's content; the instructor selects and saves (vendor help, University of Central Arkansas copy, created Mar 2026; release date not found). Related to TAO's per-tag accepted AI suggestions; no provenance on accepted alignments was found.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Outcomes: linked copies inherit edits; content: one-off copy (Createspace sync on roadmap) |
| Identity of items and records | OutcomeId GUID; ASN URI; authored dedupe by content tuple; SourceOrgUnitId lineage |
| How review or sign-off binds | Instructor publishes overall achievement per learner; no design review |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Evidence: computed ↔ human | Computed suggestion plus entered level, both stored | Judgment stays visible; method changes spare overrides | Two values for analysts to reconcile; ETL guides rank rows by IsPublished and date | BDS; ETL guide; community thread 1885 |
| Reuse: copy ↔ link | Link with irreversible unlink, no override | No duplicate outcomes | Source edits rewrite meaning in live targets; adds and deletes don't flow | Vendor help; MSU |
| Policy level | Scale per outcome set with course override (2026) | Consistent cross-course data | Migration leaves the set scale empty where courses disagree | Vendor article, Jul 2026 |
| Scope: add-on ↔ platform | Platform feature with a paid tier | Base alignment is free | Thresholds and dashboard are add-ons; results can't be downloaded for programs | API; ASEE 2025 |

## 8. Reversals and removals
- **Competencies frozen, replacement thinner (R-81).** On 2026-05-21 (May 2026 release) D2L removed creating competencies and learning objectives; existing ones can still be aligned and assessed (Minnesota State release summary). The tools can't coexist in one course; a migration tool was noted in Nov 2026 (Minnesota State comparison, modified 2026-11-05). Per that comparison (as of 20.25.09), the successor lacked overall rubric and quiz alignment, gradebook alignment, automatic thresholds (now Achievement+) and program aggregation; another guide says it "has less functionality" (Jun 2025). No reason stated beyond "newer tool." Lesson (Claude's read): retiring the richer model before parity strands users, and the thresholds that turn alignment into a decision moved behind a paywall.
- **Scale policy moved up without rewriting (R-82; counter-model to R-13).** 20.26.07 moved scales and thresholds from the course to the outcome set, with course override. Migration assigned a set-level scale *only* where every course using the set already agreed, leaving others untouched (vendor article). Stated reason: consistent configuration so the Achievement+ Outcomes Achievement Dashboard shows threshold achievement accurately across courses (PIE ideas D6605, D9382). Canvas's 2020 move overwrote assessed outcomes (R-13). Lesson: lift policy only where the data already agrees.
- **Rename:** "Learning Outcomes – Programs" became "Outcome Sets" (20.25.07, high-impact timeline).
- **Blueprint sync** requested since 2019, marked "in development" (community thread); Source Courses shipped without sync ("Updates must be manually applied," D2L staff); Createspace linked-course sync and where-used are on the roadmap (Nov–Jan window).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 3 | SMEs can't see alignment | Lessons show aligned-outcome summaries per unit; coverage gauge; no design view | MSU guide |
| 6 | Review reverse-engineers thinking | Override is stored against the computed level, so the judgment is inspectable | BDS |
| 8 | Objectives unused | Outcomes drive suggestions, release conditions and ABET reporting; yet results "are only viewable within the system and cannot be downloaded" | ASEE 2025 (independent) |
| 10 | Syllabus drifts | Linked copies keep outcome text consistent across sections | Vendor help |

Nothing notable on: 1a–1g, 2, 4, 5, 7, 9.

## 10. Distribution and standing
- **Channel:** embedded in an incumbent LMS, with a paid analytics add-on.
- **Use:** institution guides from UTAS, LCC, Minnesota State, MSU, Winona, UMaine (2021) and Purdue Fort Wayne (ABET pilot in four ECE courses since fall 2023). No adoption figures found.

## 11. What users say
Cross-course reporting is inadequate, results can't be downloaded, non-submissions can't be excluded (ASEE 2025). BDS work needs "14+" joined data sets (thread 7027); Mastery View disagrees with the latest BDS row (thread 1885).

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** P-97; extends P-01, P-17, P-70, P-11, P-46/P-73. **Pitfalls:** retiring a model before parity; linked objectives that change meaning under existing evidence; identity by content equality.
- **Feature scope / ADR:** see FOR MAIN SESSION.

## 13. Gaps
- No hands-on use. Most community.d2l.com KB bodies (alignment article 34629, Outcomes data sets 4796, Source Courses 33183, comparison 18089) rendered only titles. Vendor help was read via SDBOR, MSU and LCC copies, some of them dated 2019-era.
- Whether a demonstration row references the alignment (P-46 test) is unverified. The BDS field reference was not opened.
- What makes an outcome "locked," whether evaluated outcomes can be edited, and whether outcome release conditions can gate Awards are unverified.
- The outcome release condition is sourced from TCU's summary of the 20.24.11 notes plus BCIT's copy of D2L's data set docs, not D2L's own pages. Both are vendor-derived, not independent.
- Institution-hosted copies of D2L help (SDBOR, UCA, BCIT) count as vendor docs. Independent sources here: ASEE 2025, the third-party ETL guide, community threads and institution-written guides (Minnesota State, MSU, LCC, UTAS, TMU, UMaine).
- Createspace: unlimited sync and where-used are roadmap (Nov–Jan); the roadmap's "removes the batch limit of 50" implies a capped sync exists, not verified. The 1EdTech directory lists the current Open Badges 2.0 Issuer certification as 2026-09-10 (an earlier 2025-10-02 entry is marked out of date); the 2026-10-09 reading does not appear there.

## 14. Sources
All accessed 2026-11-30.
- [Valence: Learning Outcomes API](https://docs.valence.desire2learn.com/res/outcomes.html)
- [Valence: Awards API](https://docs.valence.desire2learn.com/res/awards.html)
- [Valence: Release Conditions API](https://docs.valence.desire2learn.com/res/releaseconditions.html)
- [D2L: Enhancing outcome set management and achievement scales (20.26.07)](https://community.d2l.com/brightspace/kb/articles/35000-enhancing-outcome-set-management-and-achievement-scales)
- [D2L: Introducing Learning Outcomes data sets (2021)](https://community.d2l.com/brightspace/kb/articles/5568-introducing-learning-outcomes-data-sets)
- [D2L: High impact changes timeline](https://community.d2l.com/brightspace/kb/articles/1047-high-impact-changes-timeline)
- [D2L product roadmap](https://www.d2l.com/product-roadmap/)
- [D2L What's new 2026](https://www.d2l.com/en-in/whats-new)
- [1EdTech: D2L Brightspace certifications](https://site.imsglobal.org/certifications/d2l-corporation/d2l-brightspace)
- [SDBOR copy of D2L help: Overall achievement calculation settings](https://boris.sdbor.edu/d2ldocs/InstructorHelp/le/grades/admin/gradebook_mastery_overall_achievement_calculation_settings.htm)
- [SDBOR copy: Mapping rubrics to outcome levels](https://boris.sdbor.edu/d2ldocs/InstructorHelp/le/learning_outcomes/admin/outccomes_mapping-rubrics-to-outcome-levels.htm)
- [SDBOR copy: Copy standards between courses](https://boris.sdbor.edu/d2ldocs/InstructorHelp/le/content/admin/copy_standards_between_courses.htm)
- [SDBOR copy: Edit outcomes](https://boris.sdbor.edu/d2ldocs/InstructorHelp/le/learning_outcomes/admin/learning-outcomes_edit-outcomes.htm)
- [SDBOR copy: Bulk Course Create with outcome alignments](https://boris.sdbor.edu/d2ldocs/InstructorHelp/le/content/admin/import_standard_alignments_bcc.htm)
- [SDBOR copy: Learning outcomes workflow](https://boris.sdbor.edu/d2ldocs/InstructorHelp/le/learning_outcomes/instructor/LO_learning_outcomes_workflow.htm)
- [SDBOR copy: Competencies vs learning outcomes](https://boris.sdbor.edu/d2ldocs/InstructorHelp/le/learning_outcomes/instructor/LO_Intro_difference-between-competencies-and-lo.htm)
- [SDBOR copy (2019): Locate gaps in standards coverage](https://boris.sdbor.edu/d2ldocs/InstructorHelp_201912/le/content/instructor/locate_gaps_in_standards_coverage.htm)
- [Minnesota State: Understanding Competencies and Learning Outcomes](https://servicedesk.minnstate.edu/TDClient/30/Portal/KB/ArticleDet?ID=144)
- [Minnesota State: What's New, May 2026](https://servicedesk.minnstate.edu/TDClient/30/Portal/KB/ArticleDet?ID=654)
- [Minnesota State: D2L Upgrades 2026](https://servicedesk.minnstate.edu/TDClient/30/Portal/KB/Article/623/D2L-Upgrades-Major-Features-from-January-to-December-2026)
- [Minnesota State: Implement institution or program outcomes](https://servicedesk.minnstate.edu/TDClient/30/Portal/KB/Article/306/Implement-institution-or-program-outcomes-using-D2L-Brightspace-Learning-Outcomes)
- [TCU: October 2024 continuous delivery highlights (20.24.11)](https://tcuonline.tcu.edu/october-2024-continuous-delivery-highlights/)
- [BCIT open data: Brightspace data set schemas](https://open-data.ltc.bcit.ca/)
- [Brightspace ETL dataflows: Mastery View](https://github.com/jenniferwagner18/brightspace-etl-dataflows/blob/main/mastery-view.md)
- [MSU: Add & Align Learning Outcomes](https://help.d2l.msu.edu/msu-docs/standards-lessons-tool/add-and-align-learning-outcomes)
- [LCC: Learning outcomes practices](https://elearning.lcc.edu/instructors/help/assessments/outcomes/practices.html)
- [UTAS: Assessing learning outcomes](https://www.utas.edu.au/mylo/staff/staff-resources/learning-outcomes/assessing-learning-outcomes)
- [UMaine OIRA: Brightspace learning outcomes assessment tools (2021)](https://umaine.edu/oira/?p=3261)
- [Wang, Direct Assessment of Student Achievement through D2L (ASEE 2025)](https://nemo.asee.org/public/conferences/365/papers/46726/download)
- [TMU: All About Release Conditions](https://www.torontomu.ca/courses/instructors/tutorials/course-user-mgt/all-about--release-conditions/)
- [UHI: Brightspace release conditions (PDF)](https://staffresources.uhi.ac.uk/support_portal/docs/Release%20conditions.pdf)
- [SUNY Online: Release conditions glossary](https://sunyonline.teamdynamix.com/TDClient/1985/Portal/KB/ArticleDet?ID=166899)
- [Sinclair: D2L to Canvas crosswalk (Jan 2026)](https://www.sinclair.edu/academics/divisions/elearning-division/elearn-canvas-migration/lms-migration-communications/d2l-to-canvas-crosswalk-language-january-2026/)
- [Community: One to many course sync](https://community.d2l.com/brightspace/discussion/5184/one-to-many-course-sync)
- [Community: Source Course changes and associated courses](https://community.d2l.com/brightspace/discussion/comment/15272)
- [Community: How to change a course from competency to outcome](https://community.d2l.com/brightspace/discussion/6729/how-to-change-a-course-from-competency-to-outcome)
- [Community: Learning Outcomes and BDS](https://community.d2l.com/brightspace/discussion/7027/any-experience-with-learning-outcomes-and-brightspace-data-sets)
- [Community: AssessedDate and IsPublished in outcomes](https://community.d2l.com/brightspace-nl-NL/discussion/1885/im-not-entirely-understanding-how-assesseddate-and-ispublished-are-reported-in-the-outcomes)
- [Community: How to import core competencies](https://community.d2l.com/brightspace/discussion/3856/how-to-import-core-competencies)

Added by the verifier (accessed 2026-11-30):
- [UCA copy of D2L help: Generate learning outcome alignments using D2L Lumi Outcomes](https://uca.teamdynamix.com/TDClient/1923/Portal/KB/PrintArticle?ID=171560) (vendor docs)
- [D2L KB: Publishing and retracting achievement evaluations in Mastery View](https://community.d2l.com/brightspace/kb/articles/3646-publishing-and-retracting-achievement-evaluations-in-mastery-view) (title seen in search only)
- [D2L blog: Createspace foundational tools (Oct 2025)](https://www.d2l.com/blog/createspace-foundational-tools-for-smarter-course-creation/), [D2L press release: Createspace (22 Jul 2025)](https://www.d2l.com/newsroom/d2l_announces_createspace_to_help_simplify_course_creation/)
- [D2L release notes, August 2026 (20.26.08)](https://community.d2l.com/brightspace/kb/articles/35155-august-2026-20-26-08) (only the opening rendered)

Failed or empty fetches (title and navigation only): KB 34629 (alignment), 18089 (comparison), 4796 and 8713 (Outcomes data sets, EN and ES), 33183 (Source Courses).

---

