Snapshot as of 2026-12-11. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#7236bb3a-fdd0

# Review: Simple Prep

Simple Prep (Simple Higher Ed, formerly Simple Syllabus, Tampa FL; launched 3 Apr 2025) · as of 2026-12-11 · reviewer: Claude · depth: Light · tool type: 10. Documents and LMS pages, adjacent to 12 (course-readiness QA over LMS course data), with type 9's QA view · basis: desk research; hands-on no; Amos's notes no · 20 pages opened (7 searches) · evidence tier: B (vendor site and three press releases; four College for Creative Studies (CCS) guides dated Nov 2025 to Aug 2026, the only institution guides found; Brightspace Integration Hub listing; two OLC Accelerate 2025 pages; no API, schema, help centre, changelog or independent review)

**Expected idea:** Configurable course-readiness validations over LMS course data; whether any check reads outcomes or syllabus records (problems 9 and 10). · **Held?** partly. A plan is an institution-defined task list, chosen per term and given a due date. Each task is an automated check or a manual review. Shipped checks seen at CCS read the Canvas course (published, modules published, due dates set) and the Simple Syllabus record (published, started). No documented check reads outcomes or compares the syllabus with LMS activities. The vendor claims the tool validates "course structure and activities to objectives and materials" (For academic affairs page, undated); no example was found. · **Matches queue description?** yes

## 1. What's different here

- **A term-scoped review plan: one check list instantiated on every course in a term, with a due date, automated and manual tasks side by side, and per-task human override (New, P-163; closest prior P-114, P-154, P-97, P-20, P-33).** The vendor says a plan holds "unlimited custom tasks", each either an "automatic validation based on custom business rules" or a manual review that can "engage a campus stakeholder through a manual review", with "custom scoring and response scales" (Plan Builder page; routing by expertise is the vendor's framing elsewhere). Plans "can be assigned to individual courses, subjects, or even campus wide". At CCS, a plan is chosen per term (the chairs guide says Winter 2026 uses "Initial Course Readiness Check" and future semesters "Course Readiness"; other listed plans: "End of Course Assessment", "ET+I Content"). The Plan Due Date is filled in by CCS's Educational Technology + Innovation team (CCS Prep Step guide, Apr 2026), and CCS requires instructors to meet all Course Readiness Check items by the first day of class (CCS instructor guide, modified 6 May 2026). In the chairs' dashboard, automated cells such as "Syllabus Published" (Yes/No), "Assignment Due Dates" (a count) and "Modules Published" (a count) each offer Complete or Reject (CCS chairs guide, Jan 2026; the guide, written for chairs and program managers, doesn't say who may override). Coassemble's Course Coach (P-114) is a per-course review with no term, deadline or owner. Here the unit is the plan × course pair, and the plan is the institution's standard. Whether an override stores the computed value beside it (P-97) is undocumented.
- **Check status changes are written into the course's message thread (Extends type-9 "persistent finding history"; partial).** Each course in a plan has a Thread with two buttons: Public Reply and Internal Note ("just for your team"); "Instructors receive e-mail notifications of messages you send via this interface", without saying whether that covers internal notes (CCS chairs guide). A screenshot shows timestamped "Automatic Update" posts such as "System changed the task 'Assignment Due Dates' status to Incomplete" (CCS chairs guide, image caption and alt text only). The vendor says "replies via email are automatically logged within the tool" and threads "keep a historical record of changes" (Faculty page). That is a dated log of finding transitions, interleaved with human messages, per course and plan. Type 9 lists persistent finding history as usually missing (Vale, tracebook, DataShop and others recompute each run). Here, first-seen and resolved times can be read off the thread (Claude's inference). The cost: the history is conversational. No finding ID, rule version or input fingerprint was found (contrast P-103).
- **A check that reads the syllabus record, presence only (Extends P-130; problem 10 still unjoined).** The "Syllabus Published" task checks that the syllabus is published in Simple Syllabus (CCS chairs guide), and the instructor view shows a Syllabus Status field (values not given; CCS instructor guide). Prep Step, the reviewer view, has ten tabs: eight Canvas tabs (Announcements, Assignments, Course, Discussions, Modules, Pages, Quiz, Rubrics) with total and published counts and item details such as due dates, points and rubric criteria, plus a Syllabus tab showing the Simple Syllabus document and a "Simple Attributes" tab of catalog attributes (term, subject, title, credits, description; the text also mentions CLOs) (CCS Prep Step guide, Apr 2026). The syllabus and the activities are shown side by side for a person to compare. No check compares them. The integrations page says Simple Prep "automatically gathers" learning outcomes and objectives, so both halves reach one product, still unjoined (vendor says).
- **Most instructive failure: one-click deletion of live course content from a readiness tool.** Clean Up lists course pages, assignments, discussions, files and folders with published, has-content and in-module flags, and lets the user select and Delete. The CCS guide warns that published items can be deleted while students can see them. Recovery is Canvas's "Undelete" trick (not 100% guaranteed), copying imported content back from the original course, or a support email (CCS Clean Up guide, updated 27 Aug 2026). "Unused" isn't defined; the user judges from the flags. A QA tool that can also act destructively, with no dry run, tombstone or undo of its own, inverts Simple Syllabus's own tombstoned rows (P-01). A second, smaller failure: the vendor sells "real-time data sync", but CCS reviewers must press Sync and wait for "Last Updated" to change before data is current (Prep Step guide). A finding can therefore describe a course state that is already out of date (Claude's inference).

*If Simple Prep disappeared,* the lost idea would be the plan: an institution's standard expressed as one list of automated and manual tasks, stamped onto every course in a term with a deadline, an owner, overrides and a threaded log.

## 2. Snapshot

A hosted course-readiness review tool sold to registrars, teaching centres and academic affairs. It reads the LMS (Canvas, Brightspace, Blackboard), the SIS and Simple Syllabus, scores courses against configurable plans before term starts, and is embedded in the LMS by LTI for instructors. It sits beside Simple Syllabus (same login and Plan Dashboard) and Simple TA (AI assistant).

## 3. Baseline check

Type 10 doesn't fit the product's core (it's a QA tool, not a document). So the table scores type 10's items briefly and type 9's QA items, which fit.

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| T10: hosted template editor with governed fields | n.a. | Plans, not documents; Simple Syllabus holds the template |
| T10: approval or review step | present | Per-task Complete/Reject override, plan due date; no approval that locks or versions |
| T10 usually missing: outcome ↔ activity link | missing (vendor claim only) | Shown side by side in Prep Step; no check joins them. Still 0 documented of 6 |
| T10 usually missing: notice on source change | partial | Thread posts automatic status updates (screenshot only); instructors get e-mail for messages staff send; whether status posts alone email is undocumented |
| T9: deterministic checks with reason codes | partial | Deterministic checks, counts and Yes/No; no reason codes, rule IDs or fix text seen; the vendor shows one message, "One assignment needs a due date" |
| T9 usually missing: persistent finding history | partial | Status transitions logged in the per-course thread with dates |
| T9 usually missing: stable IDs to key results on | unverified | Tasks and plans are named; no IDs found |

**Beyond the baseline:** term-scoped plans with deadlines and owners; a reviewer side-by-side view of LMS content and syllabus (Prep Step); instructor LTI view with tasks and editor initials; Clean Up. **Lens applied:** feed directions are one-way into Prep (LMS, SIS, syllabus). Nothing is written back except Clean Up's deletions and publishes. The outcome–activity question gets a vendor claim and no mechanism.

## 4. Facts

- **Maturity:** launched 3 Apr 2025. Reviewer messaging and task assignment to instructors, with email notice and an LTI readiness module in the LMS, were announced 9 Sep 2025 (the release doesn't say "threads"). CCS went live for Winter 2026 courses (guides from Nov 2025). Vendor says Simple Higher Ed serves "over 600" institutions; Prep's own count is not given. Brightspace Hub lists no reviews.
- **Output:** dashboards, reports with "sharing and export" (formats unnamed), email. No API or export schema found. Built-in plans named: Course Readiness, Accessibility, RSI, Accreditation; frameworks named: HLC, MSCHE, OLC, POCR (vendor home page).

## 5. Data model

No schema, API or export found. Each part is labelled.

```
Plan {name, tasks[], scale(s)}                                 [vendor Plan Builder]
  owner(s) by focus area                                       [vendor framing; unverified]
  assigned to: course | subject | campus                       [vendor]
  instance per term (CCS: "Initial Course Readiness Check" Winter 2026 → "Course Readiness" planned) [CCS chairs guide]
  PlanDueDate (set by central team)                            [CCS Prep Step]
Task {name, description, kind ∈ {automated validation, manual review}, scale}  [vendor]
  automated examples: Course Published, Syllabus Published (Yes/No), Modules Published (count),
                      Assignment Due Dates (count; red when not met)   [CCS guides]
  vendor examples: intro module exists, graded assignments exist, images have alt text,
                   links describe destination, "learning objectives are listed"   [vendor home]
CoursePlan (plan × course section × term)
  OverallStatus ∈ {Not Started, In Progress, Completed}; "Sync" state  [CCS chairs guide]
  SyllabusStatus (from Simple Syllabus record)                 [CCS]
  per task: computed value | override {Complete, Reject}       [CCS chairs guide]; computed kept? [unknown]
  Editors (initials per task)                                  [CCS instructor guide]
  LastUpdated (manual Sync)                                    [CCS Prep Step]
  Thread: Public Reply | Internal Note (team only); instructors e-mailed for messages sent [CCS chairs guide]
          automatic status-update posts [CCS screenshot alt text only]; email replies logged [vendor Faculty page]
PrepStep view: tabs {Announcements, Assignments, Course, Discussions, Modules, Pages, Quiz,
  Rubrics, Simple Attributes, Syllabus} with counts and item details   [CCS Prep Step]
CleanUp: LMS content | Files | Folders, flags {published, has content, in module}; Delete/Publish/Move [CCS Clean Up]
Sources: LMS API; SIS by API or flat file; Simple Syllabus; "learning outcomes and objectives" gathered [vendor Integrations]
```

- **Enables:** one standard applied to every course in a term, with progress counts per department and a dated trail per course.
- **Prevents:** knowing which syllabus outcome an activity serves (no join), and knowing which LMS state a finding was computed on (no snapshot or revision; Sync timestamp only).
- **Identity:** the LMS course section is the key; tasks are keyed by name as far as seen. Whether overrides survive the next Sync is undocumented.
- **Design-context hook:** a task's rule could read the syllabus's catalog outcome blocks and the schedule rows that already deep-link LMS activities (P-130 review), so a "every outcome has an activity" task fits the existing model (Claude's inference).

## 6. How it works

- **QA and checks:** automated checks run in the background on synced data (vendor); at CCS they are presence and count checks. Manual tasks cover what rules can't. Checks are advisory: nothing blocks publishing in the LMS; the gate is institutional policy plus a due date (P-33 advisory form).
- **Collaboration:** reviewers assign tasks and message instructors in the thread; instructors see their plan inside Canvas.
- **AI:** none in Prep itself. The vendor home page says that when Simple Prep is paired with Simple TA, AI makes an initial assessment against a custom rubric, "reporting results against individual criteria" (paraphrase except the quote). Simple TA's launch release (21 Apr 2026) doesn't mention course review. Unverified.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Plans reused across terms by choosing them per term; change to a plan mid-term undocumented |
| Updating a delivered course | Out of scope; Clean Up acts directly on the live LMS |
| Localization and variants | UI in English, Spanish, French (Hub listing); none for plans |
| Identity of items and records | Course section; tasks by name |
| How AI writes reach content | None documented (Simple TA rubric assessment claimed) |
| How review or sign-off binds to content | Override per task; not bound to an LMS snapshot |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Checks: computed ↔ attested | Both in one plan, with override on computed ones | Rules where possible, people elsewhere, one progress count | A Complete override can hide a still-failing rule | CCS chairs guide; vendor |
| Finding history: recomputed ↔ logged | Logged as thread posts | Who changed what, when, beside the conversation | Prose log, no IDs or inputs | CCS chairs guide |
| Freshness: live ↔ synced | Synced on demand | Cheap LMS API use | Stale findings; vendor says "real-time" | Prep Step guide vs vendor |
| Scope: inspect ↔ act | Both (Clean Up deletes) | Fix in place | Live content deleted with no tool-level undo | Clean Up guide |
| Design context: absent ↔ displayed ↔ checked | Displayed (syllabus beside activities) | Reviewer sees both halves | No outcome check documented | Prep Step guide |

## 8. Reversals and removals

None found. Lineage note: the CCS chairs guide (Jan 2026) says Winter 2026 uses "Initial Course Readiness Check" and future semesters will use "Course Readiness" (a planned change, not observed; no reason stated). Checked: three press releases (Apr 2025, Sep 2025, Apr 2026), the vendor site, four CCS guides with modification dates, the Brightspace listing and OLC pages. No vendor changelog is public.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 9 | QA restarts | One plan per term on every course; automated tasks recompute on sync; status changes logged; but no finding identity, so a re-sync can't tell new from recurring (Claude's inference) | CCS guides; vendor |
| 10 | Syllabus drifts | Reads syllabus presence and shows it beside LMS activities; no join | CCS Prep Step |
| 8 | Objectives unused | Vendor claims outcomes are gathered and validated; the only documented example is "Learning objectives are listed" | vendor |

Nothing notable on: 1a–1g, 2–7.

## 10. Distribution and standing

Upsold to Simple Syllabus customers (same dashboard and login at CCS) and listed in the Brightspace Integration Hub; OLC Accelerate 2025 sponsored session (19 Nov 2025). One adopting institution found with public guides. Adoption data is too thin to explain standing.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-163 (term-scoped review plan); extends P-114, P-97, P-20, P-130, P-33; pitfall for P-01 (destructive clean-up without tombstones).
- **Pitfalls:** overrides that mark a failing check Complete with no record of the computed value; "real-time" findings computed on a manual sync; destructive actions inside a review tool.
- **Feature scope:** a review plan as a record (tasks = check IDs or attestation prompts, due date, owner), instantiated per course release, with each task result storing computed value, override, reason and the course revision it read · Later, designed for in v1. A built-in task "every syllabus outcome has at least one linked activity", reading Armature alignment records · v1 lean (it's the one check none of the six type-10 tools ships).
- **ADR candidates:** none new. Evidence for an existing theme: check results keyed to revision plus override records (P-103, P-97).
- **Open questions:** "How should alignment findings reach designers?": a fourth channel, a per-course thread where findings post status changes beside human messages. Problem 10 / outcome–activity link: six type-10-adjacent tools now, and the vendor that holds both halves in one product still shows them side by side unjoined.

## 13. Gaps

No hands-on use, help centre (zendesk, login), API or export. Unverified: the full list of shipped checks and whether any reads outcomes; how overrides persist across Sync; whether automatic status posts email instructors; whether the CLOs mentioned in "Simple Attributes" are records or text (the tab otherwise holds catalog attributes); the Simple TA rubric assessment; accessibility checks (claimed, method unknown); reason codes. Only one institution (CCS, Canvas) documents use; Brightspace and Blackboard behaviour is unseen.

## 14. Sources

All accessed 2026-12-11.
- [Brightspace Integration Hub: Simple Prep](https://integrationhub.brightspace.com/details/simple-prep)
- [PRWeb: Simple Syllabus rebrands as Simple Higher Ed, launches Simple Prep (3 Apr 2025)](https://www.prweb.com/releases/simple-syllabus-rebrands-as-simple-higher-ed-launches-simple-prep-to-elevate-course-delivery-302418141.html)
- [PRWeb: Simple Higher Ed expands Simple Prep with faculty collaboration tools (9 Sep 2025)](https://www.prweb.com/releases/simple-higher-ed-expands-simple-prep-with-direct-faculty-collaboration-tools-302547387.html)
- [PRWeb: Simple Higher Ed launches Simple TA (21 Apr 2026)](https://www.prweb.com/releases/simple-higher-ed-launches-simple-ta-an-ai-teaching-assistant-built-for-scaling-instructional-support-and-strong-data-governance-302749048.html)
- [CCS: Course Readiness Check for instructors](https://campus.collegeforcreativestudies.edu/ed-tech/wp-json/wp/v2/posts/4572) (13 Nov 2025, modified 6 May 2026)
- [CCS: Course Readiness Check for department chairs and program managers](https://campus.collegeforcreativestudies.edu/ed-tech/wp-json/wp/v2/posts/4514) (12 Nov 2025, modified 29 Jan 2026)
- [CCS: Simple Syllabus – Prep Step](https://campus.collegeforcreativestudies.edu/ed-tech/wp-json/wp/v2/posts/6481) (17 Feb 2026, modified 28 Apr 2026)
- [CCS: Clean up old files and pages from a Canvas course](https://campus.collegeforcreativestudies.edu/ed-tech/wp-json/wp/v2/posts/4587) (13 Nov 2025, updated 27 Aug 2026)
- [OLC Accelerate 2025: Syllabus management and course readiness by Simple Higher Ed](https://olc.secure-platform.com/accelerate2025/gallery/rounds/82045/schedule/items/28381) (session 19 Nov 2025) and [exhibitor page](https://olc.secure-platform.com/accelerate2025/gallery/rounds/82053/details/21224)
- [Simple Prep home](https://simpleprep.com/), [Automated course validation](https://simpleprep.com/automated-course-validation/), [Plan Builder](https://simpleprep.com/course-plan-builder/), [Review Dashboard](https://simpleprep.com/course-review-dashboard/), [Course reports](https://simpleprep.com/course-readiness-reports/), [Integrations](https://simpleprep.com/course-integrations/), [For instructional designers](https://simpleprep.com/instructional-designers-course-readiness/), [For academic affairs](https://simpleprep.com/academic-affairs-course-readiness/), [For faculty](https://simpleprep.com/faculty-course-readiness/)
- [Simple Higher Ed home](https://simplehighered.com/)

Failed or empty: none failed; the OLC pages and the Plan Builder page named no specific checks.
