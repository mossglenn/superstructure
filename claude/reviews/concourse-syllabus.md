Snapshot as of 2026-12-06. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#4e8ca9cb-90d1

# Review: Concourse Syllabus

Concourse Syllabus (Intellidemia, Inc.; Canyon GBS since 27 May 2026; resold in Modern Campus's Connected Curriculum suite; Watermark partner, described in the library as a referral (R-130)) · as of 2026-12-06 · reviewer: Claude · depth: Light · tool type: 10. Documents and LMS pages (fifth review) · basis: desk research; hands-on no; Amos's notes no · 41 pages opened (15 searches), plus one API client repo cloned · evidence tier: B (third-party client code for the vendor API, 2020–21; guides from 14 institutions, 2015–2026; vendor, partner and acquisition pages; no schema, feed spec, admin docs or release notes; Capterra has 0 reviews)

**Expected idea:** Catalog-to-syllabus feed from Modern Campus Catalog and Watermark Curriculum Strategy: outcomes as records or text, live or pinned, and whether it pulls from CMU's approved master syllabus by link or by copy. · **Held?** no. Neither catalog integration is documented beyond marketing ("direct syllabus integration"). Watermark's 2023 page announces a "nationwide partnership" and describes no feed. Outcomes are locked text items: descriptions come from the catalog at SJR State, and descriptions and outcomes are "created and set by each program" at Lansing CC. CMU's master syllabi sit in SharePoint, so a copy is likely (Claude's inference). · **Matches queue description?** partly (ownership and partnerships confirmed; feed undocumented).

## 1. What's different here

- **A review status that includes "Modified Since Review", while publication stays live (Extends P-18; partial answer to the type-10 notice item).** The vendor API filters syllabi by `audit_status`: 1 In Progress, 2 Reviewed, 3 Modified Since Review, 4 Submitted For Review (third-party code: concourseClient 0.0.1, Sep 2020, parameter docs). That status 3 is set by an edit after review is Claude's inference from the name; CGC says reviewers "can also see whether editing has taken place" and can mark syllabi complete or send them back (CGC reviewer training page, published Apr 2026, modified Jun 2026). Marking a syllabus for review "does not do anything for student viewing": once the course is published, "the current version of the syllabus in whatever state of editing will display" (CGC submit guide). The review mark goes stale, but nothing pins or gates the published copy. That is the inverse of Simple Syllabus, which pins the copy and has no stale mark (P-130). Whether feed or template changes trip status 3 is undocumented. Claude's read: the stale flag and the pin are separable choices.
- **Parent-set ranges that section values must stay within, as a policy written into the template (Extends P-108; retagged from New at verification).** At Lansing CC, required grading criteria and percentages "have rolled into your section syllabus from the master course template" and appear "in a shaded comments box in the Notes column". Where a weight is a range, the instructor clicks the pencil icon to enter a percentage that "must fall within the range identified for the course", and is told to "verify that the sum of all your criteria weights equals 100%" (LCC reference guide, rev. 7 May 2018). The range is text the instructor reads and checks by hand; no system validation is described, so this is a governance convention on top of lock or unlock, not a shipped constraint mechanism.
- **Feed-generated sections, linked items and overwriting copy (Confirms P-108; counter-model to P-01).** Vendor listings name "institutional, intermediate, and course-level templates". Section syllabi are created by "feed processing… prior to each term" from Banner or Colleague (South Texas; LCC; UWG). Items are editable, locked, or "linked", which means "only… removed or edited by an administrator" (South Texas). Copying works per item category (Copy From, Copy to One, Copy to Many, à la carte; Albany State) and, where the item exists, "the entire item is replaced and cannot be undone" (Barton 2015–16; South Texas similar; Ohio 2026: "permanently overwritten; this action is irreversible").
- **Instructive failure: one syllabus partner between two rival catalog vendors, with no documented feed from either.** Watermark announced a "nationwide partnership" giving its clients a Concourse option on 25 Jul 2023 and now refers syllabus clients to Concourse (R-130). Modern Campus (Acalog) added Concourse to its suite around 1 Apr 2025. Canyon GBS bought Intellidemia together with Apidapter, an integration tool (Dealroom, 3 Jun 2026). No page names fields, direction or frequency. Claude's read: the problem-10 join now spans three companies.

*If Concourse disappeared,* the lost idea would be a reviewer worklist, served by the API, of syllabi changed since sign-off.

## 2. Snapshot

A hosted syllabus template editor, audit tool and public repository, in use since 2007 (vendor claims 1.5 million syllabi). Provosts' offices buy it for accreditation and state transparency laws (Ohio SB 1, Indiana HB 1001).

## 3. Baseline check

| Baseline item (type 10) | Present / partial / missing | Note |
|---|---|---|
| *Split:* platform side | Present, with an exception | Locked and linked items, term dashboard, LTI 1.3 (vendor), public search; but some institutions upload PDF or Word syllabi into it (Loyola; Blinn, Sep 2026) |
| *Usually missing:* outcome ↔ activity link | Missing | Outcomes are locked text; no LMS activity feed found |
| *Usually missing:* notice on source change after approval | Partial | "Modified Since Review" for reviewers, triggered by edits; source triggers unknown. Located student change alerts since Feb 2010 |

**Lens applied:** The header and meetings come from the SIS feed; the description comes from the catalog ("automatically populated with information from the current College Catalog/Handbook and cannot be edited", SJR State), and descriptions and outcomes are "created and set by each program" and locked for faculty (LCC FAQ). The rest is authored. Feeds run one way, creating syllabi per term; post-approval source changes are undocumented. Outcomes and activities are not linked. With no LMS row feed, the fifth question applies only to copy, which overwrites.

## 4. Facts

- **Maturity:** in use since 2007; acquired 27 May 2026, contracts unchanged.
- **Output:** hosted page via LTI (Canvas, D2L, Blackboard, Moodle and others); public library; PDF export loses formatting (Ohio pilot, 2025–26); token-keyed read API (third-party client code).

## 5. Data model

No vendor schema. Built from the API client code and institution guides; each part is labelled.

```
Server (per institution: <univ>.campusconcourse.com; sandbox + production)        [third-party code]
API: GET /api?api=0&operation=… , header X-AUTH-KEY                               [third-party code]
  course_ids  filters{keyword, title, prefix, number, campus_id, school_id, department_id,
              instructor, session, year, timeframe(past…future), delivery, credits,
              template(templates|non), audit_status(0–4)} → [external_id, …]     [third-party code]
  course_info(external_id | course_id) → {…, syllabus{children[ item{pretty_name, …} ]}} [third-party code]
  change_log(id)   → change entries (fields not shown)                             [third-party code]
  syllabus_access(id) → registrants[] ("syllabus activity"; fields not shown)      [third-party code]
Course: course_id (internal) + external_id (SIS key; "SIS key" inferred); template flag [third-party code]
TemplateTree: Institutional → intermediate (school/department) → Course template ("master course syllabus")
                                                                                   [vendor listing; LCC 2018]
SectionSyllabus: created by SIS feed ~2–3 weeks before term; instructor assigned    [LCC; South Texas; UWG]
  Item (standard heading, fixed position) {notes (student-visible), comments (editor-only)}
     state ∈ editable | locked | linked (admin-only edit/remove)                   [SJSU; Bucks; South Texas]
     source ∈ SIS feed (meetings, textbooks daily) | catalog (description, read-only) | program-set (description, outcomes, locked)
              | course template (criteria, weights; ranges as comment text, instructor-checked) | authored  [Bucks; SJR; LCC]
  Copy: per item category, From | To One | To Many | à la carte; replaces whole item; no undo [Albany; Barton; South Texas; Ohio]
  audit_status: In Progress | Submitted For Review | Reviewed | Modified Since Review [third-party code; CGC]
  visibility: live to students when the LMS course is published, independent of audit [CGC]
  notify: "Save & Notify" student alert naming and linking the changed spot          [CT 2010; button named in SJSU, Bucks]
  alt mode: uploaded file as the syllabus                                          [Loyola; Blinn]
Outcome: text inside an item; no ID or link found                                  [inferred]
```

- **Enables:** reviewer worklists of changed syllabi; item-presence reports across a department's templates (README example); per-student access data.
- **Prevents:** an outcome join, because outcomes are untyped item text; recovery after a bad copy.
- **Identity:** courses carry the SIS `external_id`, and items are keyed by heading and position; no item ID appears in the client (Claude's inference).
- **Hook:** `change_log` plus status 3 already track post-review change. An outcome ID on the outcome item would let a catalog edit raise the same status (Claude's inference).

## 6. How it works

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Locked policies appear to follow the current template; course-template propagation undocumented |
| Updating a delivered syllabus | Edit in place, live at once; status drops to Modified Since Review; optional student alert |
| Identity | SIS external_id per course; items by heading |
| How review binds | Status only; no pin, hash or visibility gate |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Review: gate ↔ status | Status, live publication | Newest text always shown | Students see unreviewed text | CGC; API |
| Template control: lock ↔ range ↔ free | Lock or free in the tool; ranges as written policy | Weights bounded, not fixed | Instructor checks the range by hand | LCC 2018 |
| Copy: merge ↔ overwrite | Whole-item overwrite, no undo | Simple | Lost local text | Barton; Ohio |

## 8. Reversals and removals

None found with dated evidence. Lineage only: located student change alerts and file embedding (Feb 2010); Jenzabar partnership (May 2012); Watermark referral (25 Jul 2023); Modern Campus suite (about 1 Apr 2025); Canyon GBS acquisition (27 May 2026; Apidapter named alongside by Dealroom, 3 Jun 2026), with "continuity for customers" first and no product changes stated. Checked: Campus Technology 2010–12, the partner pages, the acquisition release, Dealroom and the vendor homepage. There is no public changelog.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 10 | Syllabus drifts | Outcomes as locked catalog text; no activity feed; catalog partners undocumented | SJR; LCC; partner pages |
| 6 | Review means reverse-engineering | "Modified Since Review" state and an API change log; no diff found | API client; CGC |

Nothing notable on: 1a–1g, 2–5, 7–9.

## 10. Distribution and standing

Parent or reseller (Modern Campus, Watermark, Canyon GBS), driven by state transparency mandates. No adoption data beyond vendor counts.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** extends P-18, P-108 (including range-as-policy), P-130 (contrast), P-01 (counter-model: copy overwrites). No new card (the bounded-override card was withdrawn at verification).
- **Pitfalls:** a review status with no pin (students see unreviewed text); overwrite copy with no undo.
- **Feature scope:** syllabus review state computed from the revisions of the Armature records it renders · v1. Template constraints as ranges or allowed sets · Later, designed for in v1.
- **ADR candidates:** constraint values on template fields · Armature · recurs for weights, credits and counts.
- **Open questions:** Problem 10: 5 of 5 unjoined, which strengthens (a). "Review freeze vs snapshot+flag": a fifth form, live publication plus a stale review status.

## 13. Gaps

No hands-on use, admin docs, feed spec or vendor API reference. Unverified: what the Modern Campus and Watermark integrations carry; how CMU's MCS reaches Concourse; whether source or template changes trip status 3; course-template propagation to existing sections; range enforcement; `change_log` fields; the write API the client describes; what LTI carries beyond launch.

## 14. Sources

All accessed 2026-12-06.
- [erikpal/concourse_client (R Intellidemia Concourse API client, v0.0.1, 2020-09-21; last commit 28 Sep 2021)](https://github.com/erikpal/concourse_client) and [rdrr.io man index](https://rdrr.io/github/erikpal/concourse_client/man)
- [Modern Campus: Concourse Syllabus partnership](https://moderncampus.com/partnerships/concourse-syllabus); [legacy page](https://legacy.moderncampus.com/partnerships/concourse-syllabus.html); [Indiana page](https://moderncampus.com/partnerships/indiana-concourse-syllabus); [Newsroom: partnership (updated 1 Apr 2025)](https://moderncampus.com/newsroom/concourse-syllabus-partnership-2025.html)
- [Canyon GBS acquires Intellidemia (27 May 2026, via AOL)](https://lite.aol.com/sports/motorracing/story/0022/20260527/9727390.htm); [Dealroom: Canyon GBS acquires two edtech firms (3 Jun 2026)](https://dealroom.co/news/131677-canyon-gbs-acquires-two-edtech-firms-expanding-to-150-universities)
- [Watermark partners with Concourse (25 Jul 2023)](https://www.watermarkinsights.com/resources/faculty-activity-reporting/watermark-partners-with-concourse-syllabus-to-offer-a-comprehensive-syllabus-management-solution)
- [Intellidemia homepage](https://www.intellidemia.com); [TrustRadius listing](https://www.trustradius.com/products/concourse-syllabus/details); [EduAppCenter listing](https://www.eduappcenter.com/apps/128); [Capterra](https://www.capterra.com/p/186389/Concourse-Syllabus/) (0 reviews, updated 21 Oct 2026)
- [Campus Technology: Intellidemia updates syllabus software (3 Feb 2010)](https://campustechnology.com/Articles/2010/02/03/Intellidemia-Updates-Syllabus-Software.aspx); [Jenzabar, Intellidemia partner (3 May 2012)](https://campustechnology.com/articles/2012/05/03/jenzabar-intellidemia-partner-to-streamline-administrative-functions.aspx)
- [Lansing CC: Concourse faculty reference guide (rev. 7 May 2018, PDF)](https://www.lcc.edu/cte/documents/concourse-ref-guide.pdf); [Concourse frequent questions (PDF)](https://www.lcc.edu/cte/documents/concourse_frequent_questions.pdf)
- [Central Michigan: Academic Systems Support (Watermark)](https://cmich.edu/offices-departments/curriculum-instructional-support/curriculum-and-assessment-support/academic-systems-support-watermark); [CMU LibAnswers: master course syllabus (8 Aug 2025)](https://libanswers.cmich.edu/faq/25723); [CMU new faculty: course syllabus](https://www.cmich.edu/academics/new-faculty-orientation/pre-orientation/course-syllabus)
- [Coastal Georgia CTLA: Reviewer training (Apr–Jun 2026)](https://ctla.cgc.edu/instructional-tech/teaching-tech/concourse/review-training/); [Submit the syllabus for review](https://ctla2.cgc.edu/instructional-tech/teaching-tech/concourse/submit-syllabus-for-review/); [Step-by-step guide](https://ctla2.cgc.edu/instructional-tech/teaching-tech/concourse/step-by-step-guide/); [Institutional template changes](https://ctla2.cgc.edu/instructional-tech/teaching-tech/concourse/syllabus-changes-and-updates-to-cg-institutional-template/)
- [South Texas College: Concourse instructor quick guide (PDF)](https://academicaffairs.southtexascollege.edu/syllabi/pdf/Concourse-Instructor-Quick-Guide.pdf); [Bucks: Concourse training handout (PDF)](https://www.bucks.edu/media/bcccmedialibrary/pdf/tlc/facstaff/Concourse-Training-Handout.pdf); [Barton CC: Concourse training materials (2015–16, PDF)](https://docs.bartonccc.edu/iss/documents/facultyresources/2015-2016%20Web%20Documents/Concourse%20Training%20Materials.pdf); [SJSU syllabus editing guide (PDF)](https://phones.sjsu.edu/cfeti/docs/SJSU-syllabus-editing-guide.pdf); [Albany State: Editing a Concourse syllabus (PDF)](https://www.asurams.edu/docs/distance-learning/downloads/Editing%20a%20Concourse%20Syllabus.pdf)
- [SJR State: Concourse description](https://learningresources.sjrstate.edu/Concourse/Description); [Syllabus items and sample](https://learningresources.sjrstate.edu/Concourse/SyllabusItemsandSample)
- [West Georgia: Concourse](https://westga.edu/administration/provost/concourse.php); [Lamar: Syllabus management with Concourse (15 Aug 2023)](https://www.lamar.edu/lu-online/instructional-support/blog/2023/08/syllabus-management-with-concourse.html); [Blinn: Getting started (modified 23 Sep 2026)](https://support.blinn.edu/TDClient/277/Portal/KB/PrintArticle?ID=20298); [Stony Brook: Link Brightspace to Concourse (28 Apr 2026)](https://it.stonybrook.edu/help/kb/link-your-brightspace-course-concourse-syllabus); [Loyola New Orleans: Concourse syllabus](https://cfi.loyno.edu/syllabus); [Louisville registrar: Concourse](https://student.louisville.edu/registrar/concourse); [Liberty: Concourse](https://www.liberty.edu/information-services/products/concourse/)
- [Ohio University: Concourse for faculty (2026)](https://www.ohio.edu/index%2Ephp/provost/concourse-syllabus/faculty); [Course syllabus tool pilot appendix](https://www.ohio.edu/index%2ephp/provost/projects-initiatives/advance-ohio-higher-education-work-groups/public-syllabus/appendix); [Concourse FAQs (OID sunset 31 Aug 2026)](https://www.ohio.edu/instructional-design/resources/concourse-syllabus/concourse-syllabus-faqs)
- Opened and discarded: [Chapman Syllabus admin training](https://www.chapman.edu/campus-services/information-systems/software/canvas/chapman-syllabus/chapman-syllabus-admin-training.aspx) (Simple Syllabus, not Concourse).

Failed or empty: Kish College Concourse user reference guide (client error); Pasadena CC Canvas page (needs JavaScript).
