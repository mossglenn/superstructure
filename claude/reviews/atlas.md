Snapshot as of 2026-11-26. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#7d89260c-a332

# Review: Atlas

Atlas (formerly Rubicon Atlas; Rubicon West LLC, part of Faria Education Group since Oct 2018) · as of 2026-11-26 · reviewer: Claude · depth: Full · tool type: 13. Curriculum planning and governance · basis: desk research, hands-on no, Amos's notes no · 51 sources opened · evidence tier: A (detailed, dated vendor help center; independent evidence thin)

**Expected idea:** UbD's three stages (desired results, evidence, learning plan) held as linked records in a commercial K-12 tool. · **Held?** partly. Standards are linked records that assessments and lessons point to, and reports compute gaps from those links. The rest of Stage 1 (understandings, essential questions, knowledge, skills) and the Stage 3 learning plan are free-text fields, and assessments can link only to standards. · **Matches queue description?** yes

## 1. What's different here

- **Directional gap queries over standard links (Extends P-11 and P-33).** A unit (or a lesson) "targets" benchmarks. Each assessment ticks benchmarks from the standards targeted in its unit or lesson planner, or from an explicit "Additional Standards" tab for cross-curricular standards that aren't intended targets. Reports then compute three separate gap sets: "Unit Standards Not Assessed", "Lesson Standards Not Assessed" and "Assessed Standards Not in Units". Inside each unit there is also a filter for "Standards Targeted but Not Assessed in this Course" (help: Standards Analysis; Unit Planner > Standards; Assessments). Coursetune (P-11) shows orphans by eye, and nextcourse and the alignment repos (P-33) already compute "outcome without evidence"; what Atlas adds is the reverse direction (assessed but not targeted) and an evidence link set scoped to the unit's targets with an explicit escape. Claude's reading of the earlier reviews: this is the first *commercial* tool in the series where objectives (here, standards) are linked records that a report reads to find evidence gaps.
- **Obsolete status for retired framework items (New; proposed card "Obsolete, not deleted"; checked against P-15, P-17, P-36).** When a standard set from the Atlas database is retired, the school asks Atlas Support for Obsolete or Delete. Obsolete keeps existing alignments, flags them as out of date (a yellow triangle in units and lessons) and blocks new ones; Delete removes the standards and their alignments. Since Sep 2025, Standards Overview lists every unit, lesson and assessment still aligned to outdated standards (help: Adopted Standards; Standards Overview; What's New). It is a narrow form of requirements-style "suspect links": it fires on retirement, not on change (Claude's reading). It differs from P-17 (links frozen because learner evidence exists) in that the state sits on the target item and governs new links.
- **Adopted Curriculum: master to copies with additive-only overrides (Extends P-01).** A district publishes one master map per course into teachers' copies. Master items arrive locked: teachers can't delete AC units or AC standards, but they can add their own units, target additional standards, add attachments, reorder AC assessments, edit an AC assessment's method, and change AC units' colour and calendar placement. Re-publishing is manual and copies changes "without overwriting existing Curriculum writers' work" (help: Adopted Curriculum).
- **Typed status on the alignment edge (Extends P-12).** A unit–standard link can carry a school-defined status (Priority, Interdisciplinary), set when the teacher picks the unit's standards; Standards Analysis filters on it and Standards Overview displays it (help: Standards Prioritization). That it lives on the edge rather than the standard is Claude's reading of the help text.
- **Most instructive failure: UbD's own template asks for links Atlas doesn't store.** The UbD 2.0 template has a "Code" column beside Stage 2 criteria ("Are all desired results being appropriately assessed?") and beside each Stage 3 learning event, coded T, M or A against Stage 1 (UbD Guide, Fig. B.1). In Atlas those Stage 1 elements are prose. Since May 2026, the AI Curriculum Insights report reads that prose for "gaps and overlaps", while its help page sends users back to Standards Analysis for actual missing standards. AI is reading prose where links are missing (Claude's reading).

*If Atlas disappeared,* the lost idea would be gap reports that use link direction, run at district scale.

## 2. Snapshot

Atlas is a hosted curriculum-mapping and unit-planning system. A district designs one unit template (often UbD), teachers fill it in per course and align units, assessments and lessons to adopted standards, and leaders read coverage, scope-and-sequence and assessment reports for accreditation. It sits beside the LMS: it is not student-facing and holds no grades (Faria front-office guide, Oct 2026).

## 3. Baseline check

Type 13 (provisional; this is the first review).

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Unit or course plans on a fixed design template (e.g. UbD) | Present, but **configurable per school**, not fixed | Built from shared, typed categories. Atlas staff create typed categories and assign templates; admins edit layout and free-text categories |
| Mapping to standards; horizontal and vertical views | Present | Scope and Sequence shows one or several categories vertically (across grades) or horizontally (across subjects) |
| Proposal, review and approval workflows; catalog-year editions | **Partial** | Lessons go submit → pending → reviewed → "Approved Example". Unit review is only a map-type label ("Awaiting Review" / "Reviewed"). No proposal object, no re-approval trigger. Editions are an annual read-only snapshot, with live maps moving forward |

**Beyond the baseline:** directional gap reports, obsolete-standard handling, Adopted Curriculum, status on alignment edges, a public curriculum site, and per-standard AssessPrep mastery shown beside planned alignment (Oct 2024). From type 4's "usually missing" list, Atlas has checks computed from typed evidence links (they report, never block). **Lens:** depth went to template storage (§5), Stage 1→2→3 links (§1, §5) and governance (§6–7).

## 4. Facts

- **Maturity:** first built in 1999 by Rubicon (a consultancy founded in 1989; edtech-only from 2002) (vendor About page). v8 shipped in Sep 2013. Monthly release notes run 2024–2026.
- **Vendor:** Faria bought Rubicon from Quad Partners, announced 10 Oct 2018; terms undisclosed (Kramer Levin). CurriculumTrak schools are migrating into Atlas from Spring 2025.
- **Pricing and deployment:** SaaS; quotes by email only (Capterra AU, 2026). Atlas staff create the typed categories and assign templates to schools (vendor help). Implementation takes 1–3 months (vendor; unverified: not found in the Overview 2025 PDF or the features page on re-check).
- **Adoption:** "over 6,000 schools and districts" (vendor, 2025).
- **Buyer and users:** district curriculum offices and principals buy it; teachers do the data entry.
- **Output and openness:** PDF/print, a public site, view-only LTI launch. Export "as PDF or structured data" (unspecified; unverified: source not relocated on re-check). **No public API or export schema found.**
- **Integrations:** SSO (Google, Office 365, Clever, ADFS), OneRoster via ClassLink, LTI (Canvas, Schoology, Moodle), ManageBac, Google Classroom lesson push, AssessPrep mastery by standard.

## 5. Data model

No API or export was found. The model below is **documented in the help center** unless marked inferred.

```
System (district) ─ School[] ─ SchoolYear (archive date; one "year in development")      [documented]
Template { name, schools[], layout: rows of ≤3 boxes }                                    [documented]
  box = SectionHeader | TextBlock | CategoryRef                                           [documented]
Category { id, identifier (internal code), name, description,                             [documented]
           attribute ∈ {FreeText, Outcomes(Standards), Assessment, Checklist, ComplexChecklist},
           public: bool, adoptedCurriculum: bool }    // shared across templates; rename propagates
Course { title, subject, grade, school, mapType ∈ {C, DM, PM, SG, LP, AR, R, ...}, AC master? } [documented]
Unit { id, course, name, timeSegment/dates, colour, draft: bool, fromAC: bool }           [documented]
  CategoryValue(unit, category):                                                          [documented]
    FreeText     → rich text + attachments            // understandings, EQs, K&S, activities
    Outcomes     → Alignment[] { benchmark, status? (Priority, Interdisciplinary...) }
    Assessment   → Assessment[] { title, type, method, additionalMethods, description,
                                  attachments, benchmarks[] ⊆ (unit- or lesson-targeted) ∪ AdditionalStandards }
    Checklist    → selected items from admin list (simple or nested "complex")
Lesson { unit, dates[], details, additionalDetails, editors[], reviewStatus ∈               [documented]
         {none, pending, reviewed, districtLesson}, benchmarks[] (targeted), LessonAssessment[] } [documented: Assessments, Unit Planner]
StandardSet ─ Strand ─ Standard ─ Benchmark { state ∈ {active, obsolete} ; source: Atlas | school } [documented]
Archive(year) = read-only snapshot of all maps; live maps move forward                    [documented]
ACMaster(course) ─publish→ user map items (locked: no delete; add units/standards/attachments, reorder AC assessments, recolour/re-place AC units) [documented]
ActivityLog per unit ("Actions"); Comments (public/private) per unit                       [documented]
External: AssessPrep mastery keyed by benchmark                                            [documented, vendor blog]
```

- **Enables:** coverage, assessed-vs-targeted gaps, vertical progression of standards and per-standard mastery beside the plan, all from three typed links: unit→benchmark, assessment→benchmark and lesson→benchmark.
- **Prevents:** tracing an assessment to an understanding, essential question or skill, or tracing an activity to anything. Those are prose in a template slot.
- **Identity:** categories keep an internal identifier through renames. A category removed from a template keeps the content users entered and can be restored. Faria warns that renaming units or changing course attributes breaks reporting and master–copy links, which suggests some links are keyed on names and attributes (Claude's inference).
- **Versioning:** an activity log, with the annual snapshot as the only version boundary. Several reports read the current year only.
- **Hook for design context:** the alignment edge already carries a status. Linking evidence to understandings would need understandings as list items, which complex checklists nearly provide (Claude's inference).

## 6. How it works

- **Authoring:** teachers type into template categories, pick benchmarks from a browse tree and add assessments in a modal. A category locks while someone edits it (it releases after 5 minutes idle). Units are copied across years, with per-category choices since Jun 2026.
- **Design context:** standards are linked and read by reports. The rest of UbD is displayed only. Category descriptions and pre-populated examples carry the district's design rules.
- **Review and governance:** Comments replaced Notes & Discussions (2021). Lesson Managers review lessons, with bulk weekly submission since Dec 2025. Unit review is a map type. One school guide tells teams to mark proposed edits in a different font colour, so change proposals live inside the prose (Kuwait school guide, undated).
- **QA:** report-time gap queries, outdated-standard lists and the assessment-method mix. Nothing blocks.
- **AI:** Atlas AI (announced Jan 2024; in units and lessons from Apr 2024) drafts one free-text category from course, grade, unit name, the category's name and up to 10 standards. The teacher reviews or regenerates, then clicks "Add to {category}". "Generate Assessment with AI" (Jul 2026) drafts an assessment description from its type, methods and linked standards. Curriculum Insights (May 2026) is an AI report across up to 15 courses. Admin AI toggles arrived in May 2026. Unverified: a vendor claim that collaborators can see AI use; neither the AI help article nor the Jan 2024 release post says so, and no marker is described.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | AC re-publish updates locked items in copies without overwriting additions; manual |
| Updating a delivered course | Not applicable (no learner delivery) |
| Localization and variants | UI languages only; map types for design variants |
| Identity of items and records | Categories and benchmarks have IDs; unit and course links break on renames (vendor warning) |
| How AI writes reach content | Draft in a modal, then explicit "Add to category"; free text only |
| How review or sign-off binds to content | Lesson status flag; unit map-type label; no revision binding |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure: architect ↔ author ↔ inferred | District architect; vendor builds typed categories | One planning language; comparable reports | Teachers can't add structure | Template, Category articles |
| Design context: absent ↔ displayed ↔ linked and checked | Linked and checked for standards; displayed for the rest | Accreditation-grade coverage | Understandings can't be traced to evidence | Assessments; Standards Analysis |
| Reuse: copy ↔ link ↔ link with override | Additive-only override (AC) | District control, teacher work kept | Optional master content skews reports (vendor warns) | AC article |
| Governance: workflow ↔ labels | Labels (map types, lesson flags) | Light process fits K-12 | Review isn't tied to content; edits after review go unnoticed (inferred) | Admin FAQs; Review lessons |
| AI role: generates ↔ proposes ↔ checks | Proposes drafts; "checks" by reading prose | Fast prose; district summaries | AI gaps aren't repeatable or computable | AI articles |
| Scope: one job ↔ platform | Back to mapping after the AtlasNext LMS push | Clear lane beside the LMS | Planned and taught curriculum stay in separate systems | AtlasNext 2020; guide 2026 |

## 8. Reversals and removals

- **AtlasNext LMS push, then retreat to curriculum mapping.** May 2020: AtlasNext launched as a "Curriculum-First learning platform" with an Online Lessons mode (Faria press release, 4 May 2020); by Oct 2020 it also had a gradebook, student portfolios and a calendar shared by teachers, students and parents (vendor post, 27 Oct 2020). Faria's guide (updated 14 Oct 2026) says "Atlas is a curriculum mapping platform", "not a student-facing tool", parents don't log in, and it holds no grades. LMS functions now reach Atlas only through integrations (ManageBac, LTI, Google Classroom; integration pages, not the guide). No retirement notice was found, so this is a change noted with both ends dated, not a documented retirement. Claude's read: the remote-learning expansion didn't hold, and the planning record did.
- **Standards Overview: change noted, not a confirmed reversal.** It was introduced as "new" in Dec 2024. It was still live after the Jun 2025 Standards/Assessments Analysis redesign: in Sep 2025 "The Standards Overview now reports on any outdated standards in use." The Mar 2026 note ("Standards Overview report within the Standards Analysis") says the update "brings back the detailed Overview view" and moves it under the Standards Analysis page. If it was removed, that happened between Sep 2025 and Mar 2026; the phrase may instead mean the detailed view was relocated (Claude's inference either way). No reason was stated. Possible lesson: per-standard drill-down was a view people relied on.
- Relabels: Notes & Discussions → Comments (2021); Curriculum Map → Course Plan (Nov 2023). CurriculumTrak is being folded into Atlas (from 2025).

Checked: help-center What's New (2021–Jul 2026), vendor blog, Faria press releases.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Annual snapshot plus activity log; no per-unit diff | Archive; Unit Planner |
| 3 | SMEs can't see alignment | The public site and Standards Overview show where each standard is taught and assessed | Standards Overview |
| 8 | Objectives sit unused | Standards drive gap reports; teacher-written understandings sit unused | Standards Analysis |
| 9 | QA is manual | Gap queries are automatic but advisory and run only at report time | Standards Analysis |
| 10 | Syllabus drifts | Calendar and lessons share the unit record; AC keeps a district baseline | AC |

Nothing notable on: 1b–1g, 2, 4, 5, 6 (beyond §1), 7.

## 10. Distribution and standing

**Channel:** a different buyer (district curriculum office and accreditation), plus the Faria suite. The vendor sells on Cognia, HRS and NJ QSAC readiness (vendor resource pages on Cognia accreditation and QSAC). Claude's hypothesis: as with Coursetune, leaders get the payoff while teachers do "labour-intensive" entry (UBC wiki, 2013). Here, state and accreditation mandates make the reports necessary, which may explain the larger footprint.

## 11. What users say

Evidence is very thin. G2 and Capterra show 0 reviews for Atlas (Nov 2026). AtlasNext has 2 G2 reviews averaging 3.5; one (Apr 2023) likes "everything all together" but has to use other tools for missing features. The UBC wiki (2013, vendor-derived) records costly first data entry. Studies of curriculum mapping as a practice (not of Atlas) report weak teacher buy-in and thin training (Pepperdine 2008; OSU case study).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** new P-50 "Obsolete, not deleted". Reversal R-22 (AtlasNext narrowed; retirement undated). Extends P-01, P-11, P-12 and P-33 (directional, scoped gap queries).
- **Pitfalls:** a backward-design template whose Stage 1 is prose; review status as a label with no revision binding; links keyed by names; AI inferring alignment that should have been stored.
- **Feature scope candidates:**
  - Directional gap checks (objective not assessed; assessed but not targeted; activity unlinked) · v1 · cheap once links exist, and buyers value them.
  - Evidence alignment limited to the unit's objectives, with an explicit "additional objectives" escape · v1 · keeps links intentional.
  - Obsolete status on retired objectives and framework items · Later, designed for in v1.
  - Master-to-copy curriculum with locked items and additive local changes · Later.
- **ADR candidates:**
  - Lifecycle state on framework items and attributes on alignment edges · Armature · needed for imported standards sets.
  - Understandings, essential questions and skills as records that evidence can link to · Armature · Atlas shows the cost of text.
- **Open questions:** new evidence for "How should alignment findings reach designers?" (computed, but in reports only) and for "First users" (K-12 buys alignment for accreditation).

## 13. Gaps

- No hands-on access, API or export: the model is documented UI behaviour, not a schema.
- Unconfirmed: whether complex checklists feed computed reports; whether editing a reviewed lesson resets its status.
- The AtlasNext retirement date is undocumented, and whether Standards Overview was ever removed (vs. relocated) is unclear.
- No public unit map was opened. Independent evidence is nearly absent.

## 14. Sources

All accessed 2026-11-26.
- [Admin: Manage Unit Planner Templates](https://help.onatlas.com/hc/en-us/articles/360035705412-Admin-Manage-Unit-Planner-Templates)
- [Admin: Unit Template Categories](https://help.onatlas.com/hc/en-us/articles/360036063131)
- [My Courses > Unit Planner](https://help.onatlas.com/hc/en-us/articles/360035705572)
- [My Courses > Unit Planner > Standards](https://help.onatlas.com/hc/en-us/articles/360036063451-My-Courses-Unit-Planner-Standards)
- [Assessments](https://help.onatlas.com/hc/en-us/articles/360035705472-Assessments)
- [Standards Analysis](https://help.onatlas.com/hc/en-us/articles/360035705672-Standards-Analysis)
- [Standards Overview](https://help.onatlas.com/hc/en-us/articles/360036063531)
- [Assessments Analysis](https://help.onatlas.com/hc/en-us/articles/360038454611)
- [Scope and Sequence](https://help.onatlas.com/hc/en-us/articles/360035705632)
- [Unit Comparison](https://help.onatlas.com/hc/en-us/articles/51950117942809)
- [Reports section](https://help.onatlas.com/hc/en-us/sections/360007261791-Reports)
- [Curriculum Insights](https://help.onatlas.com/hc/en-us/articles/57462702960025)
- [Standards Prioritization in Units](https://help.onatlas.com/hc/en-us/articles/360055574052-Standards-Prioritization-in-Units)
- [Adopted Standards](https://help.onatlas.com/hc/en-us/articles/360035705072)
- [Adopted Curriculum (AC)](https://help.onatlas.com/hc/en-us/articles/360036062771-Adopted-Curriculum-AC)
- [Annual Archive](https://help.onatlas.com/hc/en-us/articles/360035705172-Annual-Archive)
- [Archive Settings](https://help.onatlas.com/hc/en-us/articles/360035705372-Archive-Settings)
- [Admin FAQs](https://help.onatlas.com/hc/en-us/articles/360046289911-Admin-FAQs)
- [Review lessons as an admin or a Lesson Manager](https://help.onatlas.com/hc/en-us/articles/23936007826969)
- [What's New in Atlas?](https://help.onatlas.com/hc/en-us/articles/360035705132-What-s-New-in-Atlas)
- [AI Settings](https://help.onatlas.com/hc/en-us/articles/57924629190169)
- [Using AI in Unit Planning](https://help.onatlas.com/hc/en-us/articles/22970798124953)
- [Moving Forward Together with Atlas](https://help.onatlas.com/hc/en-us/articles/51199140324505-Moving-Forward-Together-with-Atlas)
- [What the Front Office Needs to Know About Atlas (Faria Service Hub)](https://servicehub.faria.org/hc/en-us/articles/56257088017049-What-the-Front-Office-Needs-to-Know-About-Atlas-A-Non-Academic-Admin-s-Guide)
- [Atlas: Discover Our New Features](https://onatlas.com/atlas-features)
- [Unit Templates That Work (Atlas resource library)](https://www.onatlas.com/resource-library/unit-template-examples)
- [New Standards & Assessments Analysis (blog, Aug 2025)](https://www.onatlas.com/blog/standards-assessments-august-2025)
- [New Release: AI in Atlas (blog, Jan 2024)](https://www.onatlas.com/blog/new-release-atlas-ai)
- [Atlas integrates with AssessPrep (blog, Oct 2024)](https://www.onatlas.com/blog/new-release-atlas-integrates-with-assessprep-for-data-driven-curriculum-management)
- [Atlas: LTI Integration (blog, Sep 2019)](https://www.onatlas.com/blog/atlas-lti-integration-learning-management-systems)
- [New updates to AtlasNext (blog, Oct 2020)](https://onatlas.com/blog/new-updates-to-atlasnext)
- [AtlasNext press release (Faria, May 2020)](https://faria.org/news/press-releases/atlasnext-a-curriculum-first-learning-platform-is-now-available)
- [Hello, We are Atlas (About)](https://onatlas.com/about)
- [Atlas Overview 2025](https://www.onatlas.com/wp-content/uploads/2025/09/Atlas-Overview-2025.pdf)
- [Guide: Supporting curriculum review with Atlas reports](https://www.onatlas.com/files/pdf/guide-support-curriculum-review-atlas-reports.pdf)
- [Guide: Creating templates that work](https://www.onatlas.com/files/pdf/guide-creating-templates-work.pdf)
- [Multicourse AI Analysis page](https://www.onatlas.com/multicourse-ai-analysis)
- [Faria Education Group acquires Rubicon (Faria)](https://www.faria.org/news/articles/faria-education-group-acquires-rubicon)
- [Kramer Levin: sale of Rubicon to Faria (Oct 2018)](https://kramerlevin.com/en/perspectives-search/kramer-levin-advises-quad-partners-in-sale-of-rubicon-to-faria-education-group.html)
- [Rubicon releases Atlas v.8 (PR.com, Sep 2013)](https://www.pr.com/press-release/513202)
- [Rubicon Atlas guide (Kuwait school)](https://www.bbs.edu.kw/uploads/public/files/rubicon-atlas-guide.pdf)
- [Atlas Quick Start Guide 2016 (NJ district)](https://nj02213295.schoolwires.net/cms/lib/NJ02213295/Centricity/Domain/658/Atlas_Quick_Start_Guide2016.pdf)
- [Irvington School District: Rubicon Atlas](https://www.irvingtonschools.org/Page/4481)
- [Ann Arbor Public Schools: More about Atlas Rubicon](https://www.a2schools.org/teaching-learning/teaching-learning-home/more-about-atlas-rubicon)
- [UBC MET wiki: Curriculum Collaboration through Atlas Rubicon (2013)](https://wiki.ubc.ca/MET:Curriculum_Collaboration_through_Atlas_Rubicon)
- [G2: Atlas reviews](https://www.g2.com/products/atlas-2025-09-01/reviews)
- [G2: AtlasNext review (Apr 2023)](https://g2.com/products/faria-education-group-atlasnext/reviews/atlasnext-review-7945139)
- [Capterra AU: Atlas](https://www.capterra.com.au/software/1239166/Atlas)
- [The UbD Guide to Creating High-Quality Units: forms (SlideShare)](https://www.slideshare.net/slideshow/the-understanding-by-design-guide-to-creating-highquality-units-forms-and-faqs/63969956)
- [ASCD: UbD 2.0 template video notes](https://pdo.ascd.org/lmscourses/PD12OC002/media/CCSS_UbD_M1_Video2_New_Template.pdf)
- [ISBE: Ready, Set, Reverse! UbD activity](https://www.isbe.net/Documents/Activity-3-1-Ready-Set-Reverse!.pdf)
- [Using Atlas to Support Cognia Accreditation (Atlas resource library)](https://www.onatlas.com/resource-library/using-atlas-to-support-cognia-accreditation) (added in verification)
- [Atlas + QSAC (New Jersey resource)](https://onatlas.com/new-jersey-resource) (added in verification)
- [Mathiesen (2008), Pepperdine dissertation on curriculum mapping tools](https://digitalcommons.pepperdine.edu/etd/14)
- [Case study of curriculum mapping implementation in one high school (OSU)](https://hdl.handle.net/11244/7569)

Failed or empty fetches: Business Wire "Atlas and ManageBac join forces" (returned a newsroom index); the Faria acquisition article body (embedded document not readable); the Multicourse AI Analysis page (no feature content).
