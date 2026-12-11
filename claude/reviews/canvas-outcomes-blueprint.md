Snapshot as of 2026-11-26. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#d906bf28-dbff

# Review: Canvas Outcomes + Blueprint Courses

Canvas LMS Outcomes, rubric alignment, Learning Mastery Gradebook and Blueprint Courses (Instructure; open-source canvas-lms, AGPL-3.0) · as of 2026-11-26 · reviewer: Claude · depth: Full · tool type: 12. LMS outcomes and course blueprints · basis: desk research; hands-on: no; Amos's notes: no · 50 sources opened · evidence tier: A

**Expected idea:** Outcomes aligned to rubric criteria, with mastery computed from the links; blueprint sync with locked fields across course copies. Could overturn "no commercial tool links objectives to evidence." · **Held?** yes. The alignment is a typed record, evidence rows point to it, and mastery is computed from them. Identity across copies is weaker than expected, and use is low · **Matches queue description?** yes

## 1. What's different here

1. **Evidence is keyed to the alignment record, and mastery is computed from it by a declared rule (New, proposed card "Alignment-keyed evidence with a declared mastery rule").** An alignment is a `ContentTag` row (`tag_type = 'learning_outcome'`) tying an outcome to a rubric, Classic question bank or assignment. A rubric criterion carries `learning_outcome_id`, and saving the rubric re-syncs the alignment rows. Each `LearningOutcomeResult` belongs to an alignment row and takes its outcome from it: `self.learning_outcome_id = alignment.learning_outcome_id` (all code). Rollups apply one of seven calculation methods, set per outcome, course or account (code; API). This is the first commercial, shipping tool in the review set where objective → evidence → computed mastery is a chain of foreign keys, not tags or names: counter-evidence to the current reading (Claude's read). Qualifications: it is a delivery-side LMS, not an authoring tool, and the alignment is made inside the LMS after content exists; Canvas's code is also open source (AGPL). Easygenerator once marketed mastery reported by objective (R-02, undated, unverified mechanism), and OATutor computes mastery from step-level skill tags (open research tool), so "computed mastery per objective" itself is not new; the alignment-keyed result row in a widely deployed commercial product is.
2. **Blueprint sync merges by field group, using a record of local edits (Extends P-01: a different mechanism for linked reuse with local overrides).** Each copied object in an associated course keeps `downstream_changes`, "an array of changed columns," so that a sync does not "overwrite intentional changes … (unless the object gets locked)" (code comment). The restrictor compares those columns per category: content, settings, points, due dates and availability dates. Local deletion is tracked separately as a `manually_deleted` pseudo-column, and a locally deleted item is not restored unless locked. Locked categories overwrite local edits. In an unlocked category where the copy has local edits, every incoming change in that category is reverted and the item is recorded as skipped on the migration (code, `restrictor.rb`). The API reports these per course as `ExceptionRecord.conflicting_changes`, one or more of content, points, due_dates, availability_dates (documented). This is finer than P-01's "override" and coarser than a three-way merge.
3. **The link stops propagating once evidence exists (Extends P-17).** When an outcome is edited, Canvas updates only rubrics that are "unassessed" and have at most one association (`updateable_rubrics`, code). A rubric save that would remove a criterion with results is blocked (`RubricAssessedAlignments`, code). The last link to an aligned outcome cannot be deleted (code, `content_tag.rb`).
4. **A coverage figure read from the links (Confirms P-11, as a display).** A Canvas admin reports that the course Outcomes tab "has % coverage for alignments" (independent forum post), and a 2022 vendor preview said there "will also be an option to filter the list by outcomes that do not contain alignments" (vendor blog; shipped form not seen hands-on). It does not block anything, and it is course-level only. The same admin, wanting institution-wide coverage, wrote SQL joining `content_tags` to `learning_outcomes` in Canvas Data 2 (independent).

**Most instructive failure:** identity across copies. Copying a rubric can create a new copy of its outcome. Blueprint and import syncs create "duplicate outcomes" that share an ID but show as separate sets in the gradebook. Question-level alignments can be lost on copy. Importing into another Canvas instance turns account outcomes into plain criteria ("external Learning Outcome couldn't be found") (independent forum threads). The record chain is sound inside one course and fragile across the copies that blueprints exist to make.

## 2. Snapshot
Canvas Outcomes defines outcomes at account, sub-account or course level, aligns them to rubric criteria and quiz content, and reports mastery in the Learning Mastery Gradebook (LMGB) and Outcome Results report; assessment offices and K-12 standards-based grading drive its use. Blueprint Courses pushes a master course to many sections with per-item locks, used by multi-section programs and online units.

## 3. Baseline check
Type 12 has no reviews yet, so this checks Claude's expected baseline.

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Outcome or competency records, importable from frameworks (sometimes CASE) | Present; CASE unverified | CSV keyed by `vendor_guid`; global outcomes; Common Core, state and ISTE sets (documented; SBCTC copy of Canvas guide) |
| Outcomes aligned to rubrics, rubric criteria, quiz banks or activities | Present | Rubric criterion, Classic bank (with mastery %), New Quizzes quiz or question. Pages only planned (2022) |
| Mastery calculation from aligned evidence; outcome-level reporting | Present | Seven methods; LMGB (student view not opened); rollups API; Outcome Results report |
| Course templates or blueprints pushed to many copies, with some content locked | Present | Four lock categories plus settings; locks by type or per item |

Beyond the baseline: field-group sync merge with exception records (section 1.2); propagation that stops at assessed rubrics (1.3); a coverage percentage (1.4). Lens applied: depth went to the alignment model, mastery, sync semantics and use. General LMS features are skipped.

## 4. Facts
- **Maturity:** Blueprint launched 2017-06-24; Improved Outcomes Management (IOM) 2022. Code is public (AGPL). Several outcome features are hidden flags that only a Customer Success Manager can enable (vendor Q&A, 2022). No separate price.
- **Output and openness:** REST APIs, outcomes CSV, Canvas Data 2 tables. Outcomes do not leave the instance as linked records (section 1).

## 5. Data model

```
LearningOutcome  [code; API]
  id, context (Account|Course|null=global), title, display_name, description,
  vendor_guid (external key for imports), calculation_method, calculation_int,
  data.rubric_criterion {ratings[], mastery_points, points_possible}
  copied_from_outcome_id -> LearningOutcome      # copy lineage tree [code]
LearningOutcomeGroup  [API]  tree; vendor_guid; context
ContentTag (tag_type='learning_outcome_association')   # "outcome link" [code; API]
  content -> LearningOutcome, associated_asset -> LearningOutcomeGroup, context
  # linking an account outcome into a course creates a link, not a copy [API]
ContentTag (tag_type='learning_outcome')               # ALIGNMENT [code; API]
  learning_outcome_id, content -> Rubric | AssessmentQuestionBank | Assignment,
  context -> Course, mastery_score (bank alignments) [code, inferred from align()]
Rubric.data[criterion] {learning_outcome_id, mastery_points, ignore_for_scoring} [code]
  -> after save: sync ContentTag alignments from criteria [code]
New Quizzes quiz/item -> outcome alignment, held outside canvas-lms
  (Outcomes Service)  [unverified: service not opened; results reach LMGB since 2022-11-09, vendor says]
LearningOutcomeResult  [code; API]
  alignment -> ContentTag (FK content_tag_id); learning_outcome (inferred from alignment)
  user, artifact (RubricAssessment|Submission|QuizSubmission), association (RubricAssociation|Quiz|Assignment)
  score, possible, percent, original_score/possible/mastery (first save), attempt; versioned
OutcomeProficiency (mastery scale) and OutcomeCalculationMethod  [code]
  context -> Account|Course; methods: decaying_average(1-99), weighted_average(1-99),
  standard_decaying_average(50-99), n_mastery(1-10), highest, latest, average
OutcomeRollup = f(results for user x outcome, calculation method) [API; code]

MasterCourses::MasterTemplate  [code; API]
  course (one full-course template), default_restrictions {content:true by default},
  default_restrictions_by_type, use_default_restrictions_by_type
MasterContentTag  (blueprint side, per object; restrictions) [inferred from code + API]
ChildSubscription  (associated course <-> template)  [API]
ChildContentTag  [code]  downstream_changes: [columns changed locally]
Restriction categories [code]: content, settings, points[points_possible],
  due_dates[due_at], availability_dates[lock_at, unlock_at]
  (deletion: "manually_deleted" pseudo-column; workflow_state/file_state restored
   unless locked [code]; API restrictions object lists only the four non-settings ones)
BlueprintMigration -> ChangeRecord {asset, change_type, locked,
  exceptions[{course_id, conflicting_changes[]}]}  [API]
```

- **Enables:** "which outcomes have no evidence path" is a query, not a judgment (the admin thread's CD2 SQL is that query). Results know which alignment produced them.
- **Enables:** mastery policy inherited from account or course, or set per outcome (since 2022).
- **Prevents:** stable identity across courses and instances. Course outcomes copy with a lineage pointer, and only account and global outcomes are shared by link. `vendor_guid` is the only portable key, and nothing shows that it survives a course export.
- **Prevents:** finer alignment granularity than the rubric criterion or bank. There is no link from an outcome to a page, module or activity step. Mastery Paths releases content on a single item's score, not on outcomes (Boise State guide, 2022).
- **Missing:** rationale or provenance on the alignment row, and outcome versioning. Edits are guarded but not versioned.

## 6. How it works
- **Authoring model:** admins import outcomes; instructors link them into courses and build rubric criteria "from outcome" or align banks and quiz items. Blueprints sync manually, whole course only (code comment; QU guide, Nov 2025).
- **Design context and checks:** read by humans (LMGB, coverage %, reports) and by guards on assessed links. "Alignment does not work retroactively" (K-State, 2026). No AI found.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Blueprint push. Locked categories overwrite; edited unlocked categories are skipped and logged as exceptions |
| Updating a delivered course (and learner progress) | Sync into live sections. Outcome edits reach only unassessed rubrics |
| Localization and variants | Not part of these features |
| Identity of items and records | DB IDs within an instance; `vendor_guid` for imports; copy lineage for outcomes; duplicates on copy |
| How AI writes reach content | n/a |
| How review or sign-off binds to content | None. Sync history is the audit trail |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed by admin (account outcomes, mastery scales) | Comparable data for assessment offices | Faculty who want another scale must make course outcomes and may grade twice | Ling blog, May 2022; idea 595655 |
| Mastery policy: per outcome ↔ per account | Both, by flag (reversed 2022) | Consistency or flexibility | Enabling account scales overwrote existing outcomes to a default 4-point "highest" scale | Idea 487705 |
| Reuse: copy ↔ link ↔ link with override | Blueprint is link with per-category override; outcomes are link (account) or copy (course) | Sections keep local due dates | Locking after a local edit silently overwrites it; duplicate outcomes | Tips blog 2017–18; idea 438407 |
| Design context: absent ↔ displayed ↔ linked and checked | Linked and computed; checked only by display | Mastery without double entry | Gaps surface only if someone opens the page; admin view needs SQL | Forum 639735 |
| Scope: add-on ↔ platform | Platform feature | Zero adoption cost | Breaks at platform seams (New Quizzes, cross-instance import, Nuventive feed) | Cuyamaca guide, 2025 |

## 8. Reversals and removals
- **Account-level mastery scales, then per-outcome again.** On 2020-12-19 "Account and Course Level Outcome Mastery Scales" separated scales and calculation from outcomes, "replacing per-outcome criterion ratings and calculation methods" (release notes). Turning it on (required for IOM) overwrote existing account outcomes to "a default 4-point scale and the 'highest score' calculation method" (user's original post on idea 487705; the release notes do not mention this). On 2022-03-19 Instructure shipped "Individual Outcome Rating and Calculation Method Options" as an alternative flag, and the idea to decouple them was marked Completed (Rutgers release copy; idea 487705; Q&A 512420). Lesson (Claude's read): moving policy up a level must not rewrite records that already carry evidence. Offer inherit-or-override per record.
- **"Decaying Average" renamed.** Announced for the 2023-09-16 release (vendor pre-announcement; the code now lists both `decaying_average` and `weighted_average`), the old method became "Weighted Average" (latest score × weight + mean of prior × rest), and a new "Decaying Average" used the traditional formula. The stated reason was that the old one didn't match educators' practice or the standard formula, plus consistency with Mastery Connect. Existing outcomes kept their math under the new name (vendor blog 579866). Practitioner guides still mix them up (Puget Sound, 2025). Lesson: a computed rule needs a stable ID separate from its display name.
- **New Quizzes broke the evidence chain.** Its outcome results reached the LMGB only on 2022-11-09 (vendor blog); the Nuventive feed still failed for New Quizzes in March 2025 (Cuyamaca). Lesson: moving assessment into a separate service orphaned the alignment chain.
- **Misnomer:** Mastery Paths releases content by score ranges on one item; it "does not support association with outcomes" (Boise State, 2022).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 3 | SMEs can't see alignment | Instructors and students see outcomes via the LMGB; alignment lists per outcome; no SME-facing design view | A-State guide; vendor blog 2022 |
| 5 | Collaboration means duplicating files | Blueprint replaces copy-per-section with a tracked push | API; restrictor.rb |
| 8 | Objectives unused in spreadsheets | Strongest case found: outcomes drive computed mastery and reports | Code; Burrack & Thompson 2021 |
| 9 | QA is manual | Coverage % and an unaligned filter, advisory only | Forum 639735 |

Nothing notable on: 1a–1g, 2, 4, 6, 7, 10.

## 10. Distribution and standing
- **Channel:** embedded in an incumbent LMS.
- **Why underused:** in one college, 11 of 81 courses (14%), and 16 of 130 sections (12%), were reporting course learning outcomes in Canvas; some training was offered, use not required (Ling, May 2022, the author's own college). K-State's assessment office (Canvas since 2014) names faculty burden, confusing "Group/Outcome" terms and paid data access (Burrack & Thompson 2021). Claude's hypothesis: the payoff goes to the assessment office, as with Coursetune (P-11 limits), while faculty do the alignment work.

## 11. What users say
- Duplicate outcomes after blueprint or import syncs confuse teachers and students (idea 438407, undated).
- Account mastery scales are "too rigid," and turning them off erases data for assessed outcomes (idea 595655).
- Question alignments are lost when quizzes are copied, which is costly for 50+ question quizzes (idea 599748).
- Admins can't see coverage across courses without CD2 (forum 639735).
- Blueprint: decide locks before the first sync; locking an assignment doesn't lock its file; embedded rubrics can't be locked (Tips blog, 2017–18). Campus guides describe sync more coarsely than the code does (QU, Nov 2025; Montana State).

## 12. Implications for SuperStructure (all Claude's leans)
- **Pattern cards:** new P-46 "Alignment-keyed evidence with a declared mastery rule." Reversals R-13 and R-14. Extends P-01 (field-group locks with downstream-edit tracking), P-17 (propagate only to unassessed copies; block removal of assessed criteria), P-11 (coverage %), P-01 (category-level override, no preview).
- **Pitfalls:** course-scoped copies of objectives (duplicates break rollups); a policy change that rewrites assessed records; renaming a formula in place; a separate assessment service that drops the alignment chain.
- **Feature scope candidates:**
  - Alignment rows that evidence points to (result → alignment → objective) · Later, designed for in v1 · Canvas shows the chain works at scale; Armature's IDs make it cheap to keep
  - Coverage %, plus a list of objectives with no evidence path · v1 · Canvas's only check, and still useful
  - Per-field-group lock and local-edit record for shared content · Later · a tested answer to R-01
  - Publish objectives to Canvas account outcomes by `vendor_guid` · Open · lets higher-ed teams report in the LMS
- **ADR candidates:**
  - Mastery rule as a named, versioned policy that a record inherits or overrides · Armature · from the 2020–23 reversals
  - Objective identity across copies and editions: links, not copies; copy lineage when copying is unavoidable · Armature
  - Field-group change tracking for synced content (content, points, dates, settings) · Tool
- **Open questions:** new evidence for "Publish Armature objectives into LMS-side outcome vocabularies" (notes file has details); new question on whether SuperStructure should emit rubric criteria with outcome IDs.

## 13. Gaps
- No hands-on use: coverage %, the unaligned filter and exception display are unseen; conflict UI not observed.
- Community KB pages render only metadata to the fetcher. The alignment summary's exact metrics are from a forum thread and a 2022 preview post.
- The Outcomes Service (New Quizzes) data model was not opened. Whether New Quizzes alignments are ContentTags is unverified.
- `lib/master_courses.rb` failed to fetch, so the list of restricted object types, and whether `LearningOutcome` rows sync via blueprint, are unverified. A 2017–18 blog says sub-account outcomes "can be embedded" via blueprints.
- CASE, Academic Benchmarks and Certica sources were not found or opened.
- No adoption figures beyond one college and one institution's account; the Pacific paper failed to fetch.

## 14. Sources
All accessed 2026-11-26.
- [Outcomes API (developerdocs)](https://developerdocs.instructure.com/services/canvas/resources/outcomes)
- [Outcome Groups API](https://developerdocs.instructure.com/services/canvas/resources/outcome_groups)
- [Outcome Results API](https://developerdocs.instructure.com/services/canvas/resources/outcome_results)
- [Outcomes CSV format](https://developerdocs.instructure.com/services/canvas/outcomes/file.outcomes_csv)
- [Blueprint Courses API (developerdocs)](https://developerdocs.instructure.com/services/canvas/resources/blueprint_courses)
- [Blueprint Courses API (UW–Madison instance)](https://canvas.wisc.edu/doc/api/blueprint_courses.html)
- [learning_outcome.rb](https://raw.githubusercontent.com/instructure/canvas-lms/master/app/models/learning_outcome.rb)
- [outcome_calculation_method.rb](https://raw.githubusercontent.com/instructure/canvas-lms/master/app/models/outcome_calculation_method.rb)
- [rubric.rb](https://raw.githubusercontent.com/instructure/canvas-lms/master/app/models/rubric.rb)
- [content_tag.rb](https://raw.githubusercontent.com/instructure/canvas-lms/master/app/models/content_tag.rb)
- [learning_outcome_result.rb](https://raw.githubusercontent.com/instructure/canvas-lms/master/app/models/learning_outcome_result.rb)
- [assessment_question_bank.rb](https://raw.githubusercontent.com/instructure/canvas-lms/master/app/models/assessment_question_bank.rb)
- [master_courses/child_content_tag.rb](https://raw.githubusercontent.com/instructure/canvas-lms/master/app/models/master_courses/child_content_tag.rb)
- [master_courses/master_template.rb](https://raw.githubusercontent.com/instructure/canvas-lms/master/app/models/master_courses/master_template.rb)
- [master_courses/restrictor.rb](https://raw.githubusercontent.com/instructure/canvas-lms/master/app/models/master_courses/restrictor.rb)
- [More Than Average: Outcome Calculation Methods (Instructure blog)](https://community.instructure.com/en/instructure/discussion/519687/more-than-average-using-outcome-calculation-methods-in-canvas)
- [Canvas Outcomes: New and Updated Proficiency Calculations (2023)](https://community.instructure.com/en/instructure/discussion/579866/canvas-outcomes-new-and-updated-proficiency-calculations-coming-soon)
- [Preview Improvements for Viewing and Creating Outcome Alignments (2022)](https://community.instructure.com/en/instructure/discussion/comment/531502)
- [Canvas Outcomes & New Quizzes Pt. 2 (2022)](https://community.instructure.com/en/instructure/discussion/comment/540258)
- [Canvas Outcomes and New Quizzes Update (2022)](https://community.instructure.com/en/instructure/discussion/543168/canvas-outcomes-and-new-quizzes-update)
- [How do I view all aligned items in IOM? (metadata only)](https://community.instructure.com/en/en/kb/articles/660944-how-do-i-view-all-aligned-items-in-improved-outcomes-management)
- [Blueprint Sync Functionalities (KB)](https://community.instructure.com/en/en/kb/articles/628548-unknown)
- [Canvas Release Notes 2020-12-19](https://community.canvaslms.com/t5/Releases/Canvas-Release-Notes-2020-12-19/ta-p/424284)
- [Canvas Release Notes 2022-03-19 (Rutgers copy)](https://canvas.rutgers.edu/2022/03/21/canvas-release-notes-2022-3-19/)
- [Releases Q&A: 2022-03-19 Improved Outcomes Management](https://community.canvaslms.com/t5/Canvas-Releases-Q-A/Releases-Q-amp-A-2022-03-19-Improved-Outcomes-Management/m-p/512420)
- [Blueprint Courses feature release 2017-06-26 (Rutgers copy)](https://canvas.rutgers.edu/2017/06/26/canvas-blueprint-courses-feature-release-2017-06-26)
- [Idea: Allow IOM without Account and Course Level Mastery Scales](https://community.canvaslms.com/t5/Canvas-Ideas/Allow-quot-Improved-Outcomes-Management-quot-without-quot/idi-p/487705)
- [Idea: Account and Course Level Mastery Scales optional](https://community.canvaslms.com/t5/Canvas-Ideas/Outcomes-Account-and-Course-Level-Mastery-Scales-Allow-the-use/idi-p/595655)
- [Idea: Eliminate duplicate outcomes from blueprint sync](https://community.canvaslms.com/t5/Idea-Conversations/Eliminate-Duplicate-Outcomes-created-from-Import-Sync-Between/idi-p/438407)
- [Idea: Keep outcome alignment on copied quizzes](https://community.canvaslms.com/t5/Canvas-Ideas/Import-Export-Copy-Outcomes-across-new-courses-and-keep/idi-p/599748)
- [Idea: Badging outcomes in the Mastery Gradebook](https://community.canvaslms.com/t5/Canvas-Ideas/Credentials-Badges-Badging-Outcomes-in-the-Mastery-Gradebook/idi-p/582478)
- [Forum: Summary of Outcomes Alignment for Canvas Admin](https://community.instructure.com/en/instructure/discussion/639735/summary-of-outcomes-alignment-for-canvas-admin)
- [Forum: Outcomes on copied rubrics don't connect to LMG](https://community.canvaslms.com/t5/Canvas-Question-Forum/Outcomes-on-copied-rubrics-don-t-connect-to-LMG/m-p/499865)
- [Forum (archived): "external Learning Outcome couldn't be found"](https://community.canvaslms.com/t5/Archived-Questions/ARCHIVED-How-do-you-get-around-the-quot-external-Learning/m-p/226119)
- [Known issue: New Quizzes with outcomes not working when copied](https://community.instructure.com/en/instructure/discussion/650733/new-quizzes-with-outcomes-attached-not-working-when-copied-to-new-course)
- [Tips for Designing and Maintaining Blueprint Courses](https://community.canvaslms.com/t5/Canvas-LMS-Blog/Tips-for-Designing-and-Maintaining-Blueprint-Courses/m-p/271103)
- [SBCTC copy: Manage content in a blueprint-associated course](https://support.corrections.sbctc.edu/a/1940783-how-do-i-manage-content-for-a-course-associated-with-a-blueprint-course)
- [SBCTC copy: Find learning standards for a course outcome](https://support.corrections.sbctc.edu/m/127848/l/2000226-how-do-i-find-learning-standards-to-add-to-a-course-level-outcome)
- [Montana State: Blueprint Course Management Guide](https://www.montana.edu/ecat/help/instructors/blueprint/blueprint-management-guide/index.html)
- [Qatar University: Blueprints syncing content (Nov 2025)](https://qilt.qu.edu/knowledge-resources-learnings-posts/blueprints-syncing-content-across-canvas-courses)
- [Arkansas State: Creating and Using Outcomes in Canvas](https://kb.astate.edu/books/learning-technology/page/creating-and-using-outcomes-in-canvas)
- [K-State: Align outcomes with rubrics and question banks](https://www.k-state.edu/assessment/training/canvas/studentlearningassessment-canvas/alignoutcomes.html)
- [K-State: Transfer outcomes, rubrics, question banks (intro only)](https://www.k-state.edu/assessment/training/canvas/canvas/transfer.html)
- [Weber State: Canvas Outcomes](https://www.weber.edu/ie/Review-and-Assessment/Canvas-Outcomes.html)
- [USU: Managing Outcomes in New Quizzes](https://www.usu.edu/teach/help-topics/canvas/managing-outcomes-in-new-quizzes)
- [Cuyamaca College: Using Canvas Outcomes to Assess SLOs (2025)](https://www.cuyamaca.edu/faculty-staff-resources/academic-senate/files/documents/2025/10-09-2025/10-09-2025-canvas-assessing-slo-guide.pdf)
- [Puget Sound: Decaying vs Weighted Average (2025)](https://support.pugetsound.edu/TDClient/158/Portal/KB/ArticleDet?ID=15427)
- [Boise State: Canvas Mastery Paths (2022)](https://talk.confluence.boisestate.edu/wiki/spaces/LTS/pages/1889730561/Canvas+Mastery+Paths)
- [Dana Lee Ling: New management tooling for Canvas outcomes (May 2022)](https://danaleeling.blogspot.com/2022/05/new-management-tooling-for-instructure.html)
- [Burrack & Thompson (2021), Canvas as a means for effective student learning assessment](https://journals.flvc.org/assessment/article/download/125129/128013/212219)

Failed fetches: raw `lib/master_courses.rb` (client error); Pacific scholarly commons paper (client error); full text of Community KB articles 660944 and similar (navigation/metadata only).
