Snapshot as of 2026-12-03. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#886f4115-33a2

# Review: Simple Syllabus

Simple Syllabus (Simple Higher Ed, formerly Simple Syllabus, Tampa FL) · as of 2026-12-03 · reviewer: Claude · depth: Light · tool type: 10. Documents and LMS pages (third review) · basis: desk research; hands-on no; Amos's notes no · 29 pages opened (17 searches) · evidence tier: B (vendor pages and press releases, plus institution guides from Toledo, Lone Star, Alamo, Pima, FAU, Montclair, McMaster, CCS, SLCC, San Diego and Auburn; one independent faculty piece (Valpo, 2023); no public API, schema, export or vendor release notes)

**Expected idea:** Curriculum-fed outcomes pinned and republished by faculty (vs CourseLeaf SYL's live locked fields), and whether its API links syllabus outcomes to LMS activities (problem 10). · **Held?** partly. Outcomes arrive as locked "blocks" from the SIS or catalog (Banner, CIM, Colleague) on a scheduled feed, and the published copy changes only when the syllabus is resubmitted (and approved, where approval is on). That is pin-and-republish, as expected, but with no stale flag found. The API half isn't held: no public API was found, and the LMS feed runs the other way (activities pulled into a schedule table with deep links), with no outcome link. · **Matches queue description?** yes

## 1. What's different here

- **Upstream changes written into the downstream document's version history, with a republish step (New, P-130; checked against P-40, P-123, P-18, P-69, and on verification P-01, P-03, P-38, P-60, P-77, P-83 and group H).** Data blocks (header, course information, description, learning outcomes) come from Banner feeds and "cannot be overwritten" (Alamo, Apr 2025). At Toledo, CIM-approved SLOs added later "will automatically load", and instructors "may review and republish" (Toledo CETL, May 2026). Since 23 Apr 2026, a Versions and History log records three causes of change: manual edits, "template changes impacting the document", and changes to integration data. A template change creates a new version of each affected document, and the log names the person who edited the parent template. The version number advances each time an approver approves (Lone Star, Aug 2026). Template edits don't touch published syllabi retroactively (FAU department guide), but Montclair says a higher-level template change "will be reflected on all syllabi using that template". So, for template changes at FAU, the published copy is pinned, the source change reaches the draft, and a person republishes. For integration data the pin is Claude's inference from Toledo's "review and republish" wording; Alamo says Banner changes "reflect in Simple Syllabus when the next daily feed runs" without saying which copy. This sits between DQ's pin-and-flag (P-40) and SYL's live replacement (P-123). No flag that tells the instructor a source changed was found: Toledo relies on an announcement page (Claude's inference).
- **Synced activity rows detach one cell at a time, and deletions stay deleted (Extends P-01; contrast R-121).** Activity Sync pulls Canvas assignments, quizzes and discussions (title, type, points, due date) into the Schedule component, with each title linking back to the Canvas item (vendor Canvas sheet, 2023; Alamo). Editing a synced cell severs only that cell: it "will not reflect any additional changes made in the LMS until the entire Schedule Component is reset" (San Diego, May 2024). Deleted rows go to "Show Deleted" and can be recovered (Alamo; Lone Star D2L guide, Aug 2026). That fixes CourseLeaf SYL's failure, where deletions return on every refresh (R-121). But Reset discards every override at once, and the D2L guide calls a break both permanent and reversible by Reset.
- **A four-level template tree with lock, editor-class and destructive-push controls per component (Extends P-108).** Montclair's tree runs university → college → department → subject. Each template is tied to a term and copied into the next term automatically (Montclair, Jun 2026). Per component, a parent sets Lock, which editor classes may edit (Course editor or CRN instructor), Required, Visible, Public/Private, help text and Auto-Import (Pima); FAU adds "Ignore previous content" and McMaster conditional content. An "Override" pushes the parent's content down, and "Any edits made by other users will be erased" (Pima, Aug 2026). That is a push with no merge.
- **Most instructive failure: the accessibility checker only sees what you can edit.** The vendor claims WCAG 2.2 AA and "the only" document-wide checker (vendor page). Alamo's guide says it "will only detect issues within components you have the ability to edit" (Feb 2026). Problems in locked institutional text go unreported to the person publishing (Claude's inference). A check scoped by edit rights rather than by output is a P-33/P-35 pitfall.

*If Simple Syllabus disappeared,* the lost idea would be the published-copy pin: governed data flows into the draft, and the change is recorded in that document's history with its upstream author before anyone republishes.

## 2. Snapshot

A hosted syllabus template editor, repository and LTI publisher that registrars and teaching centres buy, now one product of Simple Higher Ed (vendor says "nearly 600 colleges and universities", Apr 2026). Its siblings are Simple Prep (LMS course-readiness review) and Simple TA (an AI course assistant).

## 3. Baseline check

| Baseline item (type 10, provisional) | Present / partial / missing | Note |
|---|---|---|
| *Split:* platform side (locked, required, ordered sections; visibility tiers; archive; LTI) | Present | Confirms the Split's platform side, third tool |
| *Usually missing:* shared records behind pages | Partial (both feeds, no join) | Like SYL, governed blocks plus an LMS activity feed. Feed timing is configurable "real time, hourly, or nightly" (vendor); in practice it runs nightly at Lone Star and twice a day at Alamo |
| *Usually missing (proposed rewording):* outcome ↔ activity link | Missing | Outcomes and schedule rows share a page, unjoined |

**Beyond the baseline:** a per-cell sync break, with tombstoned deletions; content that rolls forward to the course's other section syllabi on submit (Alamo); students can follow a syllabus and get change alerts, plus an acknowledgement report; per-term templates; quick-pick policy statements (an AI-policy picker at FSCJ, 2026). **Lens applied:** sections are governed, LMS-fed or authored. Governed and LMS data flow in one way only. When a source changes after approval, the draft and history absorb it and the published copy waits for resubmission. No outcome–activity link.

## 4. Facts

- **Maturity:** in market since at least 2018 (PRWeb 2018 result, not opened). Rebranded as Simple Higher Ed on 3 Apr 2025. G2 lists 3 reviews.
- **Output:** a hosted page in the LMS by LTI, a public library, and web and PDF archives created at term end. LMSs named: Canvas, Brightspace, Blackboard (Prep); Canvas and D2L sync documented. No public API, schema or export format found. The vendor names "API connections", "flat file transfer" and a "Data Hub" for field mapping.

## 5. Data model

No schema, API or export found. Each part is labelled.

```
TemplateTree per term: University > College > Department > Subject   [Montclair guide]
  copied to the next term automatically; "Ignore previous content" per component [Montclair; FAU]
  Component (parent-set): Lock, Editors{Course editor, CRN instructor}, Required, Visible,
     Public|Private, HelpText, AutoImport, Override(push, erases) [Pima]; IgnorePreviousContent [FAU]; ConditionalContent [McMaster]
Syllabus (per section × term; "Master" per course × term at SLCC)   [SLCC; Alamo]
  component kind = block    → Banner/CIM/Colleague fields; read-only; scheduled feed [Alamo; Toledo; CCS]
                 | schedule → rows {title→LMS deep link, type, points, due date}
                              one-way LMS pull (Canvas, D2L); per-cell detach on edit;
                              deleted rows tombstoned (Show Deleted / Recover); Reset relinks all [Alamo; San Diego; Lone Star]
                 | authored → rich text, autosaved                    [Alamo]
  access ∈ {General Public, Campus Community, My Students}            [SLCC]
  status: Not Ready → To Do → Awaiting Approval → Completed (approved, locked; reject needs comment, returns to Not Ready) [Lone Star approvers; CCS]
  versions (since 23 Apr 2026, new courses only): number++ on approval;
     history entries cause ∈ {manual, template change (names parent editor), integration data}  [Lone Star]
  published copy: followers alerted on resubmit, without details [Alamo]; unchanged by template edits [FAU; Montclair differs];
     unchanged by integration data until resubmit [inferred]
  archive: locked web + PDF at term end                               [vendor]
Outcome inside syllabus: text block from SIS/catalog; ID or link unknown [inferred]
Schedule row: copy of LMS activity + deep link; no outcome field     [Alamo; vendor Canvas sheet]
```

- **Enables:** a published syllabus that never changes without a resubmission; a record of which upstream editor caused each version; LMS rows that keep local corrections.
- **Prevents:** joining an outcome to an activity, since neither carries an ID the other references. Seeing a stale-source flag on a published syllabus (none found).
- **Identity:** the LMS deep link is the only cross-system identity seen. Per-cell override state is implied by the reset behaviour (Claude's inference).
- **Design-context hook:** a schedule row already holds a link to the LMS activity. An outcome column keyed to catalog outcome IDs would close problem 10 within the existing table (Claude's inference).

## 6. How it works

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Parent templates flow down by term; Lock or Override (push, erase); FAU says published syllabi are untouched |
| Updating a delivered syllabus | Resubmit, approve where required; followers emailed; history logs the cause |
| Variants | Per section; submit rolls content to sibling sections; next term copies |
| Identity | LMS deep links on rows; no outcome IDs found |
| How AI writes reach content | None in Simple Syllabus; Simple TA is "grounded in the syllabus, course materials, and instructor-provided content", delivered in the LMS by LTI (vendor says, Apr 2026) |
| How review binds | Approval locks the syllabus and numbers the version; edits need a reopen |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Governed data: pinned ↔ live | Pinned published copy, live draft | Approved text stays as approved | Stale published outcomes until someone republishes; no flag | Toledo; Lone Star; FAU |
| LMS rows: overwrite ↔ override | Per-cell override, all-or-nothing reset | Corrections survive sync | Reset loses every override; guides contradict each other | San Diego; Lone Star D2L |
| Template push: merge ↔ erase | Override erases | Compliance text enforced at once | Faculty edits silently lost | Pima |
| Checks: by output ↔ by edit rights | By edit rights | No unfixable findings | Locked text never checked by the publisher | Alamo checker |

## 8. Reversals and removals

None found with dated evidence of a removal or replacement.

- **Lineage note (not a reversal): syllabus vendor → "Simple Higher Ed" with course readiness (3 Apr 2025), faculty collaboration in Prep (9 Sep 2025) and an AI TA (21 Apr 2026).** Nothing was removed: the CEO says "Simple Syllabus remains a foundational part of our platform, our new name reflects a broader mission" (vendor says, 3 Apr 2025 release; the release's own narration says Simple Prep goes "beyond the syllabus"). Claude's read: the vendor moved from the document into the LMS course, where activities live, yet ships no outcome link in either product. (Drafted as a draft reversal; demoted on verification because it is an expansion, not a removal.)
- Versions and History (23 Apr 2026, "only be available for new courses and sections created after that date") applies only to courses created after that date: an addition, not a reversal.
- Checked: three press releases (2025–26), the FSCJ Summer 2026 update and institution guides dated 2023–2026. No vendor changelog is public.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives unused | Catalog outcomes reach every syllabus as locked blocks; reports check presence only | Alamo; vendor reporting |
| 10 | Syllabus drifts | Both halves fed (outcomes from SIS/catalog, activities from the LMS with deep links), unjoined; corrections survive sync | Alamo; Toledo; vendor |
| 1a | Version control | Per-document version log with cause, since Apr 2026; no diff or restore found | Lone Star |

Nothing notable on: 1b–1g, 2–7, 9.

## 10. Distribution and standing

Institution-bought, LTI-embedded and increasingly driven by state syllabus-transparency laws and ADA Title II (vendor). The vendor says it serves nearly 600 institutions. Concourse (Ohio University pilot, 2025–26) is the contrast: it captures only the five legally required elements, edited separately from the Canvas syllabus. It "can effectively support" compliance, with PDF formatting loss.

## 11. What users say

Valpo faculty (Sep 2023) praised automatic policy import, shared syllabi across 20+ Core sections and the library. Their complaints: "less room for creativity", tables distorted, limited fonts, and a chair's instructor change in the SIS (Colleague) that "did not immediately update"; an editor's note adds that the overnight exchange added the new instructor instead of replacing the old one.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-130 (upstream change logged in the downstream document, republish-gated); extends P-01, P-108, P-23; contrasts P-123, P-40; pitfall for P-33/P-35.
- **Pitfalls:** checks scoped to edit rights; a template push that erases; a reset that discards every override.
- **Feature scope:** for the syllabus output, a published copy pinned to Armature record revisions, with a "source changed since approved" flag that names the upstream change and its editor · v1. Schedule rows keyed to activity records, each carrying outcome IDs · Later, designed for in v1.
- **ADR candidates:** none new. Evidence for "Schedule records": a shipped table already holds activity links, and the missing column is the outcome.
- **Open questions:** Problem 10: the three reviewed type-10 tools all stop at "fed but unjoined", which supports (a) now. "Review freeze vs snapshot+flag": a fourth shipped position, pinned published copy plus a live draft with cause-logged history, no flag.

## 13. Gaps

No hands-on use, API, export or vendor knowledge base (the vendor help desk is linked from guides but wasn't found open). Unverified: whether an integration change to an approved syllabus automatically sends it back to the approver; whether faculty are notified of new SLOs; whether template changes reach in-progress drafts (Montclair and FAU differ); Data Hub field mapping; Simple Prep's checks (no outcome checks named); WCAG 2.2 AA conformance (VPAT not opened). Outcome identity is inferred.

## 14. Sources

All accessed 2026-12-03.
- [Toledo CETL: Managing course information and SLOs](https://www.utoledo.edu/offices/provost/utc/syllabus/mangaing-course-information-and-slo.html) (updated 19 May 2026)
- [Simple Syllabus: Integration](https://simplesyllabus.com/integration/)
- [Simple Syllabus: Syllabus management software](https://simplesyllabus.com/syllabus-management-software)
- [Simple Syllabus: Canvas syllabus](https://simplesyllabus.com/canvas-syllabus/)
- [Simple Syllabus Canvas sheet (PDF, 2023)](https://simplesyllabus.com/wp-content/uploads/2023/01/Simple-Syllabus-Canvas.pdf)
- [Simple Syllabus: Syllabus accessibility](https://simplesyllabus.com/syllabus-accessibility/)
- [PRWeb: Simple Syllabus rebrands as Simple Higher Ed, launches Simple Prep (3 Apr 2025)](https://www.prweb.com/releases/simple-syllabus-rebrands-as-simple-higher-ed-launches-simple-prep-to-elevate-course-delivery-302418141.html)
- [PRWeb: Simple Higher Ed expands Simple Prep with faculty collaboration tools (9 Sep 2025)](https://www.prweb.com/releases/simple-higher-ed-expands-simple-prep-with-direct-faculty-collaboration-tools-302547387.html)
- [PRWeb: Simple Higher Ed launches Simple TA (21 Apr 2026)](https://www.prweb.com/releases/simple-higher-ed-launches-simple-ta-an-ai-teaching-assistant-built-for-scaling-instructional-support-and-strong-data-governance-302749048.html)
- [Brightspace Integration Hub: Simple Prep](https://integrationhub.brightspace.com/details/simple-prep)
- [Lone Star VTAC: View Versions and History Log](https://vtac.lonestar.edu/help/simple-syllabus-view-versions-and-history-log-in-simple-syllabus) and [PDF export](https://vtac.lonestar.edu/help/pdfexport/id/6a076f2f3f3871cc530b2830) (modified 21 Aug 2026)
- [Lone Star VTAC: Syncing D2L graded activities to the tentative schedule](https://vtac.lonestar.edu/help/ss-syncing-d2l-graded-activities-tentative-schedule) (21 Aug 2026)
- [Lone Star VTAC: Dashboard for approvers](https://vtac.lonestar.edu/help/simple-syllabus-dashboard-for-approvers) (4 Sep 2026)
- [Alamo Colleges: Editing and publishing a syllabus](https://alamocolleges.screenstepslive.com/a/1508220-editing-and-publishing-a-syllabus) (2 Apr 2025)
- [Alamo Colleges: Syncing Canvas assignments into the Schedule component](https://alamocolleges.screenstepslive.com/a/1508222-syncing-your-canvas-assignments-discussions-and-quizzes-into-the-schedule-component) (2 Apr 2025)
- [Alamo Colleges: Accessibility checker](https://alamocolleges.screenstepslive.com/a/1865465-simple-syllabus-accessibility-checker) (18 Feb 2026)
- [Pima: Editable component settings (department templates)](https://pimacc.screenstepslive.com/a/2103147-simple-syllabus-editable-component-settings-department-templates-only) (26 Aug 2026)
- [FAU: Simple Syllabus department level (PDF)](https://www.fau.edu/canvas/documents/simple-syllabus/simple-syllabus-dept-level.pdf)
- [Montclair: Simple Syllabus templates](https://inside.montclair.edu/faculty/teaching-technology/montclair-syllabus/syllabus-templates) (about Jun 2026)
- [McMaster: Template Editor's Guide](https://courseoutlinehelp.mcmaster.ca/exec/template-editors-guide/) (May 2023)
- [San Diego: Canvas schedule sync in Simple Syllabus](https://sites.sandiego.edu/sb-ols/canvas-schedule-sync-in-simple-syllabus/) (30 May 2024)
- [SLCC: Simple Syllabus basics](https://support.slcc.edu/TDClient/105/Portal/KB/Article/2325/Simple-Syllabus-Basics) (19 Nov 2026)
- [CCS: Review and approve course content and syllabi](https://campus.collegeforcreativestudies.edu/ed-tech/review-and-approve-course-content-and-syllabi-in-simple-syllabus/) (24 Jun 2026)
- [FSCJ: Simple Syllabus updates for Summer 2026](https://it.fscj.edu/it-blog/simple-syllabus-updates-for-summer-2026)
- [Auburn: Syllabus Success FAQs](https://auburn.edu/academic/provost/syllabus-success/faqs.php)
- [Valpo CITAL: Faculty perspectives on Simple Syllabus (29 Sep 2023)](https://intra.valpo.edu/cital/?p=3747)
- [Ohio University: Course syllabus tool pilot (Concourse)](https://www.ohio.edu/provost/projects-initiatives/advance-ohio-higher-education-work-groups/public-syllabus/appendix) and [Concourse Syllabus FAQ](https://www.ohio.edu/index%2ephp/provost/faculty/resources/concourse-syllabus/faq)

Failed or empty: UAB Instructor Editing Guide PDF (redirected to a homepage); Purdue Sep 2026 updates blog ("URL was rejected"); Learnwise integration page (no Simple Syllabus content).
