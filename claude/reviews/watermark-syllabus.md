Snapshot as of 2026-12-04. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#d49c47fa-6d0e

# Review: Watermark Syllabus (Syllabus Management)

Watermark Syllabus Management (a module of Curriculum Strategy, formerly SmartCatalog; Watermark Insights) · as of 2026-12-04 · reviewer: Claude · depth: Light · tool type: 10. Documents and LMS pages (fourth review) · basis: desk research; hands-on no; Amos's notes no · 28 pages opened (15 searches) · evidence tier: B (Watermark support center and implementation guide, vendor press pages 2019 and 2023, Planning & Self-Study release notes 2025–26; institution pages from Central Michigan and Hagerstown CC; no API, schema, export file or independent reviews of the syllabus module)

**Expected idea:** Syllabus outcomes shared with an outcomes-assessment module (Planning & Self-Study, Outcomes Assessment, Student Learning & Licensure), and whether syllabus outcomes link to assessed evidence (problem 10). · **Held?** no. The syllabus pulls catalog outcomes as read-only text. Assessed evidence is keyed, through measures, to Planning & Self-Study outcomes, which are separate records loaded from a CSV file. No shipped feature keys evidence to the outcome record the syllabus shows, and the syllabus displays no evidence. Watermark also stopped offering the syllabus module by July 2023. · **Matches queue description?** partly. "Watermark Syllabus" is SmartCatalog's Syllabus Management, not the former Concourse. Watermark now refers syllabus clients to Concourse as a partner.

## 1. What's different here

- **Reversal: the one suite holding both halves of problem 10 dropped the syllabus (R-130).** Watermark launched Syllabus Management on 18 Jun 2019 as part of SmartCatalog. It was pitched as helping chairs "directly link courses to learning outcomes" and "close the loop" so that outcomes and assessment results drive improvement (vendor press release). On 25 Jul 2023 Watermark announced a Concourse partnership, "with Watermark no longer offering a syllabus management solution" (vendor page). The support articles are still live (Syllabus Management updated 19 Feb 2026; Modifying forms 23 Feb 2026), so legacy customers probably remain (Claude's inference). Central Michigan, a Curriculum Strategy and Planning & Self-Study customer, replaced its own Syllabus Build Tool with Concourse in Fall 2024. Concourse works by "automatically incorporating content from the approved Master Course Syllabus" (CMU page; the page doesn't say where the Master Course Syllabus is held). Claude's read: the vendor that held catalog outcomes and assessment evidence handed the document where activities are listed to a partner. That makes any outcome-to-activity join a job across two vendors.
- **Evidence keyed to a copied outcome, not to the syllabus's outcome (Extends P-46, P-70; confirms the type-10 gap, now 4 of 4).** In Planning & Self-Study (PSS), evidence attaches to a *measure* under an outcome. Measures align to LMS activities or rubrics (Advanced Canvas, D2L Brightspace or Blackboard integration), and the alignment selectors show only activities and rubrics from terms within the plan's reporting year (release notes, 14 Jul 2026; PSS Canvas flyer). The PSS outcome, though, is not the catalog outcome. Curriculum Strategy outcomes are imported keyed by subject, course number and an outcome number, with no ID column (CLO import guide). An Export Outcomes tool (under Tools in Watermark's unified navigation) downloads them as CSV or JSON; for Curriculum Strategy plus PSS customers, "the downloaded CSV will be formatted for importing into Planning and Self Study", and only outcomes built with the Outcomes template are extracted (support article, undated). PSS then imports them by organization or course code, auto-titling each one "ENG 101 CLO 1" if no title is given; the upload "checks for duplicate outcomes", but what it does with them isn't documented. Nothing syncs, and nothing records which catalog outcome a PSS outcome came from (support articles; no link field found). The syllabus shows the catalog copy, assessment computes on the PSS copy, and a catalog edit reaches neither the PSS copy nor its evidence.
- **Syllabus as a curriculum proposal, pinned by catalog year (Extends P-130, contrast P-123 and P-75).** Every syllabus change is a proposal on a form (New Master, Modify Master, New or Modify Sectional, "Create New Based on Existing"). It runs through the same linear or branching workflow engine as course proposals, branching on a committee or a form answer. On approval it becomes a record in an "All Syllabus" folder (support articles). Course data (code, title, description, credits, requisites, cross-listings) and, optionally, Curriculum Management outcomes appear as read-only text at the top of the form. The forms are bound to a catalog year, and "each year, your forms will need to be updated to pull from the most current catalog" through a Form Relink Tool or a support ticket (Yearly Maintenance). So governed data is pinned for a whole catalog year and re-pointed by an admin. That is a third position, coarser than Simple Syllabus's per-document pin (P-130) and the opposite of SYL's live fields (P-123). Whether an approved syllabus picks up a mid-year catalog change is undocumented.
- **A document with no document: Course Outlines (Extends P-123).** Curriculum Strategy now generates a formatted outline per course from catalog fields, outcomes included, with "no separate document to create or update by hand". An outline reflects any change to the course data, and each catalog course page links to it. Support configures the fields and layout once (support article, undated). This is P-123 taken to the limit: the whole document is a live view, with nothing authored and no approval of its own. It covers only the course level, never sections or activities.
- **Instructive failure: outcomes as pasted text at an adopter.** Hagerstown CC's Curriculum Strategy manual (16 Feb 2026) has proposers paste "current and proposed outcomes" into text areas and upload the master syllabus and the assessment plan as files. Where the institution configures outcomes as text, no feed has a key to join on, however the suite is built.

*If Watermark Syllabus disappeared* (it largely has), the lost idea would be the catalog-year binding: governed data held stable for a year and re-pointed by an explicit admin act. Its exit is the stronger lesson for problem 10.

## 2. Snapshot

A form-and-workflow syllabus module inside Watermark's curriculum and catalog product (SmartCatalog, renamed Curriculum Strategy in 2021). Registrars and curriculum offices bought it, and since 2023 it has been closed to new sales in favour of a partner. Watermark's wider suite (Planning & Self-Study, Student Learning & Licensure, Course Evaluations & Surveys) is assessment and accreditation software. TCV agreed to sell Watermark to Main Capital Partners, announced 17 Sep 2026 (Simpson Thacher news item; Watermark's press page lists it undated).

## 3. Baseline check

| Baseline item (type 10) | Present / partial / missing | Note |
|---|---|---|
| *Split:* platform side (locked, required, ordered sections; visibility; archive; LTI) | Partial | Required fields and read-only course data; field order fixed by a vendor-built final template; no visibility tiers, LMS or LTI found |
| *Usually missing:* outcome ↔ activity link | Missing | Outcomes are text at the top of the form; no activity feed at all |
| *Usually missing:* notice on source change after approval | Missing | Catalog-year binding; no notice found |

**Beyond the baseline:** syllabus changes governed as curriculum proposals with branching workflows; master → sectional setup options; form and schema changes made only by vendor support "so that existing proposals stay intact" (revision-request article). **Lens applied:** sections come from the catalog (read-only) or are authored. The only feed runs one way, from the catalog, bound to a catalog year. A source change after approval isn't documented. Outcomes and activities aren't linked, and there is no LMS feed, so the fifth question (local corrections surviving a re-sync) doesn't arise. On the assessment side it does: PSS's "Manual mappings remain intact during data syncs" (14 Jul 2026).

## 4. Facts

- **Maturity:** launched 18 Jun 2019; not offered to new clients by 25 Jul 2023; legacy support articles still updated in Feb 2026.
- **Output:** a final approved syllabus rendered from a vendor-built template, plus PDF (implied by the "final syllabus and PDF templates" revision type). No LMS, API or export found.

## 5. Data model

No schema or API. Built from support articles; each part is labelled.

```
CatalogYear ─┬─ Course {subject, number, title, description, credits, requisites, cross-lists} [Existing Course Data; imported from SIS]
             └─ CourseOutcome {subject, courseNumber, outcomeNumber, description}   [CLO import guide; no ID column]
SyllabusForm (per setup: Master | Sectional | Based-on-Existing) linkedTo CatalogYear,
     relinked yearly by admin or support                                    [Yearly Maintenance; Launch article]
  fields: dropdown | checkbox | radio | text | richtext | outcome(list) | header | button(repeating group)
          Required (enforced on submit), help text, WorkflowTrigger (dropdown/radio only)  [Form Template Basics]
  readOnly block: Existing Course Data (+ "Outcomes" if Curriculum Mgmt holds them)       [Form Template Basics]
  Policies tab: label + statement shown on the final syllabus                              [Form Template Basics]
SyllabusProposal: Draft | In Progress | Removed → workflow (linear | branching) → approved
     → record in "All Syllabus"; reject archives it                         [Syllabus Mgmt; Workflows article]
Master → Sectional: master is the "foundation"; propagation to sectionals undocumented   [implementation guide]
--- separate product, Planning & Self-Study ---
PSS Outcome {orgId | courseCode, title (auto "ENG 101 CLO 1"), type: Learning | Success}   [Importing Outcomes]
  loaded from a CSV download of catalog outcomes (Export Outcomes tool); no source link   [Export Outcomes]
  → Measure → alignment to LMS activity or rubric → Results (selectors limited to reporting-year terms) [PSS release notes Jul 2026]
Course Outline = live view over Course fields + outcomes; no stored document              [Course Outlines]
```

- **Enables:** a syllabus that can't contradict its catalog year; syllabus approval routed like curriculum, by committee or answer.
- **Prevents:** any join between the syllabus outcome and evidence. The two outcome copies share only a course code and an ordinal or title, and a renumbered or reworded catalog outcome probably forks on the next import; PSS's duplicate check is undocumented (Claude's inference).
- **Identity:** catalog outcomes are keyed by course plus outcome number, and PSS outcomes by course code plus title. No minted IDs were found in either.
- **Design-context hook:** the PSS measure is already the evidence-to-outcome edge. Keying it to a catalog outcome ID, and showing its results in the syllabus outcome block, would close problem 10 inside one vendor (Claude's inference).

## 6. How it works

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Catalog data read-only per linked catalog year; yearly relink; master → sectional copy |
| Updating a delivered syllabus | A new Modify proposal through workflow |
| Variants | Master vs sectional; Based-on-Existing copies for new terms |
| Identity | No IDs found; course code plus outcome number |
| How AI writes reach content | None in the syllabus module; AI features are in other products (Instructor Insights) |
| How review binds | Proposal workflow; approval converts the proposal into the record |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Governed data: live ↔ per document pin ↔ per year pin | Per catalog year | Stable for a year with no per-document bookkeeping | Mid-year catalog fixes unseen; relink is a manual admin act | Yearly Maintenance |
| Outcome identity across suite modules: shared record ↔ file copy | File copy | Modules ship independently (acquired products) | Evidence can't be traced to the published outcome | Export Outcomes; Importing Outcomes |
| Schema change: admin ↔ vendor | Vendor support only | Existing proposals stay intact | Every form change is a ticket, sometimes paid | Revision-request article |
| Syllabus scope: own ↔ partner | Partner (since 2023) | Focus on assessment and accreditation | The join becomes cross-vendor | Concourse partnership page |

## 8. Reversals and removals

- **R-130: syllabus management launched (18 Jun 2019), then withdrawn and replaced by referral to a partner (by 25 Jul 2023).** Stated reasons are about client choice only: the partnership is meant to give clients access to "a wide array of resources and solutions". No reason for dropping the module was found. Lesson (Claude's): see section 1.
- **Lineage notes (not reversals):** SmartCatalog "joined the Watermark family" on 16 Oct 2018, terms undisclosed (PR Newswire), and was renamed Curriculum Strategy (announced 27 Jul 2021, in-product changes from 10 Aug; support article). Taskstream AMS → Planning & Self-Study; Taskstream LAT, LiveText and Tk20 → Student Learning & Licensure; Outcomes Assessment Projects → Assessment Projects. Each move happens "when the time is right for you", with no end dates published. Getting data out of AMS runs through its report catalog, and no outcome migration is described (Making the Move articles). Concourse's owner Intellidemia was acquired by Canyon GBS on 27 May 2026 (GlobeNewswire via AOL), with contracts unchanged.
- Checked: the Watermark press page (2024–26), PSS release notes (Sep 2025, Jul 2026), the Making the Move articles and the support center syllabus section.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 10 | Syllabus drifts | Outcomes fed from the catalog; no activity feed; evidence lives on a CSV-copied outcome in another module; the module itself withdrawn | Support articles; 2023 partnership page |
| 8 | Objectives unused | Catalog outcomes reach syllabi and course outlines as text; assessment reads its own copy | Export Outcomes; Course Outlines |
| 4 | Handoff isn't standard | Curriculum → assessment handoff is a downloaded file formatted for one importer | Export Outcomes |

Nothing notable on: 1a–1g, 2, 3, 5–7, 9.

## 10. Distribution and standing

Sold as part of a suite (SmartCatalog / Curriculum Strategy) or standalone (2019 release). It stayed niche and was withdrawn. No adoption data was found to explain why.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** extends P-46, P-70, P-123, P-130; R-130.
- **Pitfalls:** joining suite modules by file export, which forks outcome identity; leaving catalog-year relinks to an annual admin checklist.
- **Feature scope:** one outcome record, referenced by the syllabus block, the evidence measure and the course outline · v1 (Armature already holds the record; the point is never to copy it). A syllabus view that shows each outcome's aligned activities and latest evidence status · Later, designed for in v1.
- **ADR candidates:** none new. This is evidence for keeping outcome identity in Armature as the single key that assessment and syllabus outputs both reference.
- **Open questions:** Problem 10: 4 of 4 type-10 tools are fed but unjoined, and the one suite with an evidence store didn't join them either, which strengthens (a). "Review freeze vs snapshot+flag": a fourth form, a pin per catalog year re-pointed by an admin.

## 13. Gaps

No hands-on use, API, export or proposal record. Unverified: whether an approved syllabus updates when its catalog year's data changes mid-year; master → sectional propagation; the Export Outcomes file's columns (no ID column is documented on the import side); whether PSS stores any link to the source outcome; whether Concourse's feed at CMU comes from Curriculum Strategy and whether it carries outcomes; the reason for withdrawal; whether the Main Capital deal has closed; what PSS does with duplicate outcomes on import. The 2024 Watermark faculty form letter on "Curriculum-Catalog-Syllabus" couldn't be downloaded (proxy refused the host). The Concourse feed is left to queue #116.

## 14. Sources

All accessed 2026-12-04.
- [Watermark support: Creating Workflows for Syllabus](https://support.watermarkinsights.com/hc/en-us/articles/9514398613915-Creating-Workflows-for-Syllabus)
- [Watermark support: Syllabus Form Template Basics](https://support.watermarkinsights.com/hc/en-us/articles/9515194422171-Syllabus-Form-Template-Basics)
- [Watermark support: Syllabus Management](https://support.watermarkinsights.com/hc/en-us/articles/4414776408475-Syllabus-Management) (updated 19 Feb 2026)
- [Watermark support: Modifying Syllabus Management Forms](https://support.watermarkinsights.com/hc/en-us/articles/4414759184027) (updated 23 Feb 2026)
- [Watermark support: Contacting Support for Syllabus Management Revision Requests](https://support.watermarkinsights.com/hc/en-us/articles/4414760089371)
- [Watermark support: Yearly Maintenance of Syllabus Management](https://support.watermarkinsights.com/hc/en-us/articles/4414760363931)
- [Watermark support: Preparing to Launch Syllabus Management](https://support.watermarkinsights.com/hc/en-us/articles/4414783726107)
- [SmartCatalog implementation: Syllabus Form Template Guide](https://implementation.smartcatalogiq.com/syllabus-form-template-guide), [Master & Sectional tabs](https://implementation.smartcatalogiq.com/syllabus-form-template-guide/master-sectional-syllabus-form-tabs), [Existing Course Data](https://implementation.smartcatalogiq.com/syllabus-form-template-guide/existing-course-data)
- [Watermark support: Course Learning Outcomes Import Guidelines](https://support.watermarkinsights.com/hc/en-us/articles/9507847880731)
- [Watermark support: Export Outcomes Tool for Course and Program Outcomes](https://support.watermarkinsights.com/hc/en-us/articles/45717922070043-Export-Outcomes-Tool-for-Course-and-Program-Outcomes)
- [Watermark support: Importing Outcomes (PSS)](https://support.watermarkinsights.com/hc/en-us/articles/4686320492827-Importing-Outcomes)
- [Watermark support: Learning Outcomes vs Success Outcomes](https://support.watermarkinsights.com/hc/en-us/articles/9484493597979)
- [Watermark support: Standards & Outcomes for Courses](https://support.watermarkinsights.com/hc/en-us/articles/4414782384155-Standards-Outcomes-for-Courses)
- [Watermark support: Assessment Planning: Adding Course-Level Outcomes (Tk20)](https://support.watermarkinsights.com/hc/en-us/articles/4414781926683-Assessment-Planning-Adding-Course-Level-Outcomes)
- [Watermark support: Course Outlines](https://support.watermarkinsights.com/hc/en-us/articles/55347228353307-Course-Outlines)
- [PSS Release Notes, 30 Sep 2025](https://support.watermarkinsights.com/hc/en-us/articles/41478833422875-Planning-Self-Study-Release-Notes-for-September-30-2025) and [14 Jul 2026](https://support.watermarkinsights.com/hc/en-us/articles/52763748176411)
- [Making the Move to Watermark's Most Innovative Solutions](https://support.watermarkinsights.com/hc/en-us/articles/35825930064539-Making-the-Move-to-Watermark-s-Most-Innovative-Solutions) and [AMS to Planning & Self-Study](https://support.watermarkinsights.com/hc/en-us/articles/35826739426203)
- [Watermark: Introduces Centralized Syllabus Management (18 Jun 2019)](https://www.watermarkinsights.com/?p=821)
- [Watermark: Partners With Concourse Syllabus (25 Jul 2023)](https://www.watermarkinsights.com/resources/faculty-activity-reporting/watermark-partners-with-concourse-syllabus-to-offer-a-comprehensive-syllabus-management-solution)
- [Watermark: Curriculum Strategy solution tour](https://www.watermarkinsights.com/resources/curriculum-catalog-management/watermark-curriculum-strategy-flyer); [PSS + SLL flyer](https://www.watermarkinsights.com/learn/flyer/watermark-pss-sll) (modified 28 Aug 2026); [PSS Canvas flyer (PDF)](https://resources.watermarkinsights.com/m/74b6c7789454b9b7/original/Watermark-Planning-Self-Study-Canvas.pdf); [Press & news](https://www.watermarkinsights.com/resources/press-news)
- [Central Michigan: Academic Systems Support (Watermark)](https://www.cmich.edu/offices-departments/curriculum-instructional-support/curriculum-and-assessment-support/academic-systems-support-watermark)
- [Hagerstown CC: Watermark Curriculum Strategy End-User Manual (16 Feb 2026, PDF)](https://www.hagerstowncc.edu/sites/default/files/2026-02/Watermark%20Curriculum%20Strategy%20End-User%20Manual.pdf)
- [PR Newswire: Watermark Expands into Curriculum Management with SmartCatalog (16 Oct 2018)](https://prnewswire.com/news-releases/watermark-expands-into-curriculum-management-with-smartcatalog-300730320.html); [Watermark support: Curriculum Strategy, A New Name for SmartCatalog (27 Jul 2021)](https://support.watermarkinsights.com/hc/en-us/articles/6064281933851-Watermark-Curriculum-Strategy-A-New-Name-for-SmartCatalog); [Simpson Thacher: TCV to sell Watermark Insights to Main Capital (17 Sep 2026)](https://www.stblaw.com/about-us/news/view/2026/09/17/tcv-to-sell-watermark-insights-to-main-capital)
- [Canyon GBS acquires Intellidemia (27 May 2026, via AOL)](https://lite.aol.com/sports/motorracing/story/0022/20260527/9727390.htm)

Failed or empty: Modern Campus Concourse partnership page (no body text); Ohio University Concourse FAQ (no data details); a blog-path duplicate of the Concourse partnership page (rendered a generic page); the Watermark 2024 faculty form letter .docx (binary in WebFetch; proxy refused curl); simplesyllabus.com/smart-catalog-watermark (no Watermark content).
