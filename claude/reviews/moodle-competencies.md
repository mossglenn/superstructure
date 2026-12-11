Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#0a82e938-d424

# Review: Moodle competencies and completion

Moodle core competencies (`core_competency`, `tool_lp`, `tool_lpimportcsv`, `tool_lpmigrate`, `report_competency`; Moodle HQ, GPL-3.0) · as of 2026-11-28 · reviewer: Claude · depth: Light · tool type: 12. LMS outcomes and course blueprints · basis: desk research, mostly source code; hands-on: no; Amos's notes: no · 21 source files and 12 web pages opened (11 searches); docs.moodle.org user pages failed to fetch · evidence tier: B (primary code; thin independent evidence)

**Expected idea:** Competency frameworks linked to activities, with completion rules that award competencies. · **Held?** yes. Each course and activity link is a typed row that declares what completion does (nothing, log evidence, send for review, or complete), and parent competencies complete by rules over their children. But evidence is not keyed to the link, and a rating is a single event, not a computed mastery · **Matches queue description?** yes

## 1. What's different here

1. **Each link declares the action that completion triggers (New, proposed `P-73` "Per-link evidence action").** A course-module link (`competency_modulecomp`) and a course link (`competency_coursecomp`) each carry `ruleoutcome`: none, attach evidence, send for review or complete. Activity-module links also carry `overridegrade` (from code). When the activity's completion state becomes complete or complete-pass, an observer walks the module's links and calls `add_evidence` with the declared action (`observe_course_module_completion_updated`). Course completion does the same for course links. "Send for review" logs the evidence and, if the learner's competency is idle, moves it to *waiting for review*, so a person rates it. "Complete" sets the competency's default scale value. That value is set only when no rating exists yet, unless `overridegrade` is on (code; MDL-56567). Canvas instead computes mastery from scores with a named calculation (P-46). Open edX Core CBE (in P-46) also attaches a rule to each content-competency tag, but its rule is a grade threshold that computes status. Moodle routes each piece of evidence through an action declared on the link, and that action can hand the decision to a human. No existing card covers this action ladder with a review route (Claude's read, checked against P-46, P-56, P-17).
2. **Ratings at three scopes, with a frozen snapshot when a plan completes (New, proposed `P-74` "Scoped ratings with a completion snapshot"; related to P-17 and P-38).** A rating lives in three places (code):
   - `competency_usercompcourse`: one row per learner, competency and course.
   - `competency_usercomp`: one site-wide row per learner and competency, with review status and reviewer.
   - `competency_usercompplan`: one row per completed plan.

   A per-course switch, `pushratingstouserplans`, decides whether course ratings flow up to the site-wide row. `complete_plan()` copies each site-wide rating and proficiency into `competency_usercompplan` inside a transaction, and from then on the plan reads its competencies from that archive. `reopen_plan()` deletes the archive (code). Dev docs call these rows "frozen." The archive freezes the learner's state, not the competency definition.
3. **Identity across copies and sites is an agreed key, and a migration tool remaps links (Extends P-70).** A framework `idnumber` is unique site-wide, and a competency `idnumber` is unique within its framework (validators, code). Backup writes course and activity links as (framework idnumber, competency idnumber, ruleoutcome). Restore looks both up and **silently skips** a link it can't match (`restore_stepslib.php`). Course copy and import reuse backup and restore, so links survive within a site. They survive across sites only if the same framework was imported there with the same idnumbers. When a framework is revised, `tool_lpmigrate` auto-maps old to new competencies by idnumber, reports missing mappings, and can remove the originals. It moves course and activity links only, not learner ratings (code). This is the crosswalk P-50 says Atlas lacks, but for links only.
4. **Templates link to plans, and unlinking copies (Extends P-01).** A plan built from a template reads the template's competencies live. Unlinking copies them into `competency_plancomp` and records `origtemplateid` (code).

**Most instructive failure:** evidence is keyed to the learner's competency plus a context, not to the link that produced it. An evidence row holds `usercompetencyid`, `contextid`, action, `actionuserid`, a language-string id plus the activity's name at that moment, the URL, the grade and a note. It has no foreign key to the module link (code). Deleting an activity deletes its link rows *and every evidence row in that activity's context* (`hook_course_module_deleted`). An upgrade step placed after the 5.1.0 release line purges evidence whose context no longer exists (`2025103000.01`, code). Ratings stay, but the trail that justified them goes. Canvas does the opposite: it blocks deleting assessed alignments (P-17).

## 2. Snapshot
Moodle has shipped competency frameworks, learning plans and competency links on courses and activities in core since 3.1 (2016), built by HQ with the Université de Montréal (forum). Users are institutions doing competency-based programs and workplace training. Gradebook "Outcomes" remains a separate, optional mechanism.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Outcome or competency records, importable from frameworks | Present; no CASE | CSV import/export keyed by idnumber; CASE integration requested in MDL-74008 (open) |
| Outcomes aligned to rubric criteria, banks, quizzes | Partial | Course and activity level only; no question- or rubric-criterion links (asked for in 2015, not shipped) |
| Mastery calculated from aligned evidence | Different | Event-driven: per-link action plus parent rules (all children, or points with required children); no score-based calculation |
| Blueprints pushed to copies with locks | Missing | Nearest are backup/restore, course copy and Import (one-off copies; links remapped by idnumber); meta courses share enrolments only |
| Candidate: coverage figure from alignment records | Present, advisory | Template statistics show "x out of y competencies linked to courses"; the course page shows "No activities" per competency |

Beyond the baseline: link-declared actions with human review routing (1.1), the plan snapshot (1.2) and a framework migration tool (1.3). Usually-missing items found: **outcome-driven release, partial.** Completion awards a competency, and a parent rule can award the parent, but release is not gated by competencies in core (Claude's read; not checked against completion conditions). **Blocking checks, partial.** Scale changes are refused once ratings exist, and a competency in use can't be deleted. Lens applied: depth went to the data model, rule semantics, copy identity and use. Learning-plan workflow is summarized.

## 4. Facts
- **Maturity:** core since 3.1 (2016). The CSV importer was a plugin before it moved into core (plugin directory). Main moved code under `public/` in 5.1. Little feature work since: one override option (MDL-56567, about 4.1, 2022).
- **Output and openness:** CSV framework export (14 columns, including rule type, rule config and related idnumbers); web services; backup XML. No CASE or IMS export.

## 5. Data model

```
competency_framework [code]  idnumber (unique site-wide), shortname, contextid (system|category),
  scaleid + scaleconfiguration (default value, proficient values), taxonomies (per level:
  behaviour|competency|concept|domain|indicator|level|outcome|practice|proficiency|skill|value), visible
competency [code]  idnumber (unique per framework), shortname, parentid, path, sortorder,
  scaleid? (override), ruletype (rule_all|rule_points), ruleconfig (JSON: points, per-child points, required),
  ruleoutcome (0 none,1 evidence,2 complete,3 recommend)   # NB: numbering differs from links below
competency_relatedcomp  (competencyid, relatedcompetencyid)  # display only [code; dev spec]
competency_coursecomp   (courseid, competencyid, sortorder, ruleoutcome 0 none,1 evidence,2 recommend,3 complete) [code]
competency_modulecomp   (cmid, competencyid, sortorder, ruleoutcome, overridegrade) [code]
competency_coursecompsetting (courseid, pushratingstouserplans) [code]
competency_template -> templatecomp, templatecohort; plan (userid, templateid?, origtemplateid?,
  status draft|active|complete|waiting|in review, duedate, reviewerid) -> plancomp (only if not template-based) [code]
competency_usercomp       (userid, competencyid, status idle|waiting|in review, reviewerid, grade, proficiency) [code]
competency_usercompcourse (userid, competencyid, courseid, grade, proficiency) [code]
competency_usercompplan   (userid, competencyid, planid, grade, proficiency, sortorder)  # snapshot on complete_plan [code]
competency_evidence (usercompetencyid, contextid, action log|complete|override, actionuserid,
  descidentifier+desccomponent+desca, url, grade, note)   # no FK to the link [code]
competency_userevidence (+ userevidencecomp): learner-uploaded prior learning [install.xml]
Backup: links as (frameworkidnumber, idnumber, ruleoutcome[, overridegrade]); course ratings with user data [code]
```

- **Enables:** "which plan competencies have no course" is a query, and the template statistics run it.
- **Enables:** each link carries its own policy, so the same competency can be "evidence only" in one activity and "complete" in another.
- **Enables:** a plan's outcome is preserved as an explicit archive.
- **Prevents:** tracing a rating to the link and rule that produced it. Evidence knows the context, not the alignment.
- **Prevents:** finer granularity than the activity. A quiz with five competencies awards all five on completion.
- **Missing:** versions of competencies (only the scale is locked once ratings exist); a retired or obsolete state (the framework-level `visible` flag only); rationale on links.

## 6. How it works
- **Authoring model:** admins import or build frameworks. Teachers add competencies to the course, then to activities, and set the completion action per link. Ratings are entered with a scale in the course, plan or profile (each rating writes an override evidence).
- **Design context and checks:** read by runtime rules (completion observers, parent rules), by humans (breakdown report, course competencies page, plan view) and by guards (scale lock, delete refusal).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Template edits reach every linked plan; courses are copies |
| Updating a delivered course | Edits are live; course reset deletes course ratings |
| Identity of items and records | DB IDs; idnumber pairs across backup and sites; silent drop on mismatch |
| How review or sign-off binds | Review status on the learner's competency, not on content |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Evidence: computed ↔ event plus human | Event action per link, with a review route | Teacher judgment stays in the loop | First rating wins unless overridden per link; one completion can make a learner "competent" | Code; MDL-56567; forum d=371829 |
| Ownership: course ↔ learner | Learner (plans follow the student) | Program-wide view | Teachers can't see plans; supervisors can't reach course evidence | Dougiamas in d=316151; d=371829 |
| Reuse: copy ↔ link | Template→plan link with unlink-to-copy; course copies remapped by key | Simple | No sync between course copies; unmatched links vanish | Code |
| Two mechanisms | Outcomes (gradebook) beside competencies | No forced migration | Two parallel vocabularies | d=316151 |

## 8. Reversals and removals
- **First rating wins, then an opt-in override.** Originally, automatic completion never changed an existing rating; evidence was logged but the rating stayed. MDL-56567 added "Override existing competency grade when completed" per activity link (`overridegrade`). The branch list ends at 4.1 and a screenshot is dated 2022-10-13; exact release unverified. The new field then broke restoring older backups: 3.11 courses with activity competencies failed with a fatal error on 4.1/4.2, so the only way to restore them was to leave competencies out (MDL-77779, reporter's analysis). The tracker page shows the issue in "Team Alpha - Sprint 3 I1-2024" but no resolution or fix version; main's restore code now defaults a missing `overridegrade` to 0 (`$data->overridegrade ?? 0`, code), so it is fixed in main, release unverified. Lesson (Claude's read): rating precedence is a policy that belongs on the record, and a schema addition needs defaults for older exports.
- **Evidence goes with the activity (instructive failure, dated by an upgrade step).** Main's `upgrade.php` adds a step after the 5.1.0 release line (version 2025103000.01) that deletes evidence pointing to missing contexts, and `hook_course_module_deleted` deletes evidence in the module context. The tracker issue was not found. Lesson: the trail that justifies a learner's rating was treated as dependent data of the activity.
- **Spec vs. shipped:** the 2015 spec said CSV import updates competencies with matching idnumbers. The shipped importer always creates a new framework (`api::create_framework`), so revising a framework means duplicating it plus `tool_lpmigrate`.
- **Outcomes kept, not deprecated:** at launch Martin Dougiamas said core Outcomes would remain optional (forum, around 2015). No deprecation was found in the code or upgrade notes; the 5.x user docs could not be fetched.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives unused in spreadsheets | Competencies drive runtime awards and plan progress; an institution still ran assessment in cloud spreadsheets and postponed its pilot | Code; d=371829 |
| 10 | Syllabus drifts from activities | Plan-template coverage ("x of y linked to courses") is advisory and template-level | tool_lp code |

Nothing notable on: 1a–1g, 2–7, 9.

## 10. Distribution and standing
- **Channel:** embedded in an open-source incumbent LMS.
- **Use:** thin evidence. The add-on report "Monitoring of learning plans" (Université de Montréal team) shows 1,315 sites (plugin stats, 2026-11-28). A 2021 MoodleMoot talk calls competencies a "hidden gem." Exabis Competencies, a separate competence-grid block, is still maintained (4.6.7, Dec 2025), which suggests some institutions use a parallel model. The forum's last HQ word was that no further competency work was known (Mary Cooch, d=371829, undated).

## 11. What users say
Teachers can't see learning plans; a single course completion can make a student competent; competencies can't be retired, replaced or marked equivalent; rules need child competencies; plans can't be bulk-edited (forum d=371829, undated). At launch, users asked for question- and rubric-criterion-level links, multiple raters and named levels (d=316151, around 2015).

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** proposed P-73 and P-74; extends P-01, P-17 (counter-case), P-46 (contrast), P-50 (missing), P-70.
- **Pitfalls:** evidence with no link to the alignment; cascade deletes of evidence; silently dropping unmatched links on import.
- **Feature scope:** a per-alignment evidence policy (evidence, review, award) · Later, designed for in v1 · lets designers say what an activity proves without a calculation engine.

## 13. Gaps
- No hands-on use; docs.moodle.org user pages (Competencies, FAQ, Outcomes, Breakdown report) all failed to fetch, so the UI and the 5.x Outcomes status are unverified.
- The tracker issue behind the evidence-deletion hook and orphan purge was not found; it is not known whether it was backported to 5.0 or 4.5.
- Whether plans auto-complete on their due date (per the spec) was not traced in code.
- Adoption figures beyond one plugin count are missing; no independent study of core-competency use was found (the 2018 RED paper is about Moodle tool use in general).

## 14. Sources
All accessed 2026-11-28. Code from raw.githubusercontent.com/moodle/moodle/main/public/…
- [competency/classes/competency.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/competency.php)
- [competency_framework.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/competency_framework.php)
- [course_competency.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/course_competency.php)
- [course_module_competency.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/course_module_competency.php)
- [user_competency.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/user_competency.php)
- [user_competency_plan.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/user_competency_plan.php)
- [evidence.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/evidence.php)
- [plan.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/plan.php)
- [template.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/template.php)
- [related_competency.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/related_competency.php)
- [competency_rule_points.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/competency_rule_points.php) and [competency_rule_all.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/competency_rule_all.php)
- [course_competency_settings.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/course_competency_settings.php)
- [competency/classes/api.php](https://raw.githubusercontent.com/moodle/moodle/main/public/competency/classes/api.php)
- [lib/db/install.xml](https://raw.githubusercontent.com/moodle/moodle/main/public/lib/db/install.xml) and [lib/db/upgrade.php](https://raw.githubusercontent.com/moodle/moodle/main/public/lib/db/upgrade.php)
- [backup_stepslib.php](https://raw.githubusercontent.com/moodle/moodle/main/public/backup/moodle2/backup_stepslib.php) and [restore_stepslib.php](https://raw.githubusercontent.com/moodle/moodle/main/public/backup/moodle2/restore_stepslib.php)
- [tool_lpimportcsv framework_importer.php](https://raw.githubusercontent.com/moodle/moodle/main/public/admin/tool/lpimportcsv/classes/framework_importer.php) and [framework_exporter.php](https://raw.githubusercontent.com/moodle/moodle/main/public/admin/tool/lpimportcsv/classes/framework_exporter.php)
- [tool_lpmigrate framework_processor.php](https://raw.githubusercontent.com/moodle/moodle/main/public/admin/tool/lpmigrate/classes/framework_processor.php) and framework_mapper.php
- [tool_lp template_statistics.php](https://raw.githubusercontent.com/moodle/moodle/main/public/admin/tool/lp/classes/template_statistics.php), course_competency_statistics.php, lang/en/tool_lp.php; lang/en/competency.php; competency/upgrade.txt
- [Competency Based Education (dev spec)](https://docs.moodle.org/dev/Competency_Based_Education)
- [Competency API (dev docs)](https://docs.moodle.org/dev/Competency_API)
- [Learning Plans spec (Damyon Wiese)](https://docs.moodle.org/dev/User:Damyon_Wiese/Learning_Plans)
- [Forum: Competency Based Education (HQ announcement, c. 2015)](https://moodle.org/mod/forum/discuss.php?d=316151)
- [Forum: An overall discussion on competencies in Moodle](https://moodle.org/mod/forum/discuss.php?d=371829)
- [MDL-56567 Override competency rating on activity completion](https://tracker-old.moodle.org/browse/MDL-56567)
- [MDL-77779 Restore of 3.11 course with competencies fails on 4.1](https://tracker-old.moodle.org/browse/MDL-77779)
- [MDL-74008 Integration with IMS CASE Network](https://tracker-old.moodle.org/browse/MDL-74008)
- [MDL-85093 Category deletion orphans frameworks and templates](https://tracker-old.moodle.org/browse/MDL-85093)
- [MDL-80274 Amend the final deprecation process](https://tracker-old.moodle.org/browse/MDL-80274) (not competency-specific)
- [Plugin: Monitoring of learning plans, stats](https://moodle.org/plugins/report_lpmonitoring/stats)
- [Plugin: Exabis Competencies versions](https://moodle.org/plugins/block_exacomp/versions?lang=rw)
- [Henrick, Moodle competencies a hidden gem (MoodleMoot UK&I 2021)](https://www.slideshare.net/slideshow/moodle-competencies-a-hidden-gem/244443777)
- [González-Segura et al. 2018, RED 58](https://revistas.um.es/red/article/download/351091/251561)

Failed fetches: docs.moodle.org/503, /404, /502 and /35 user pages (Competencies, competencies, Competencies_FAQ, Learning_plans), all client errors; moodle.org forum d=334087 (client error); web.archive.org (blocked); the unversioned `main` raw paths without `public/` (404, moved in 5.1).
