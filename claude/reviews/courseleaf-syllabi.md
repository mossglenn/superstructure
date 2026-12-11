Snapshot as of 2026-12-02. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#ea6b1bcc-8944

# Review: CourseLeaf Syllabi (SYL)

CourseLeaf Syllabi (SYL), Leepfrog Technologies · as of 2026-12-02 · reviewer: Claude · depth: Light · tool type: 10. Documents and LMS pages (second review) · basis: desk research; hands-on no; Amos's notes no · 22 pages opened (9 searches) · evidence tier: B (vendor pages, case study and 2020 brochure; institution guides from YSU (7 pages, Mar–Nov 2026), STLCC, VCC, APU and IU; no public help center, API, export or release notes)

**Expected idea:** Syllabi generated from governed curriculum records and pushed to the LMS: whether course outcomes flow as records into the syllabus and LMS (problem 10). · **Held?** partly. Governed fields (outcomes, descriptions) flow in from CIM, SIS or a course template as locked, live sections. But SYL pulls assignments from Blackboard rather than pushing outcomes to the LMS, which it reaches only by an LTI link. Outcomes and assignments share a page with no link between them. · **Matches queue description?** yes

## 1. What's different here

- **Governed fields live in the document: locked, unpinned, refreshed from the source (New, P-123; checked against P-40, P-01, P-48, P-79).** At YSU, information from "the SIS, CAT, CIM, etc." is pre-populated. Those sections "are locked at the syllabus level", "cannot be edited in SYL and will update automatically if source data changes" (YSU create guide, Jul 2026). At STLCC, course learning outcomes "populate for your course automatically" from the template; APU says SYL "autopopulates fields that are tied to faculty governance". Concordia's registrar says course details "are always pulling from what is current in our SIS" (vendor case study). The opposite of P-40 (DQ pins and flags, never silently replaces): SYL's are live, with no pin and no flag. STLCC's textbook data refreshes on a manual icon, so "automatic" may mean on refresh (unverified). No guide says whether a source update to an approved syllabus versions, notifies or reopens approval, while at YSU "any revisions" by faculty re-enter chair review. So governed changes can reach an approved syllabus unreviewed (Claude's inference).
- **The schedule is fed from the LMS, not the other way round (confirms the type-10 split noted in living-syllabus).** Entering a Blackboard course ID syncs each assignment's title, type and points (plus weighting, per the FAQ) into Assignments, and its due date and name into the Schedule of Topics. Updates go one way: "make the updates in Blackboard first", then Refresh in SYL (YSU FAQ and integration guide, modified Sep 2026). Dates look term-relative: "If dates change in new terms, SYL will automatically adjust the dates throughout the document" (vendor says). So two record feeds sit behind the page, curriculum (outcomes) and LMS (activities): the type's "usually missing" item in part, without the outcome-to-activity link problem 10 needs.
- **Publication tiers per section for state mandates (Extends P-23).** At YSU each syllabus yields an "Everyone" PDF (public) and an "Anyone Logged in" PDF; instructor details split into Public and "Private" ("visible to anyone logged into YSU") sections (YSU FAQ, edit guide).
- **Most instructive failure: synced rows resist edits, and edits come back (R-121).** YSU's status page (16 Nov 2026) says hidden Blackboard assignments don't import and SYL "cannot accommodate the advanced grade configuration". Unwanted attendance points can be removed, but "if you refresh the connection the unintended points will reappear"; YSU is asking the vendor for a fix. There is "limited ability to edit or delete" imported data, and the reset is to "delete the syllabus and create or copy a new one". The overwrite P-01 and P-79 prevent (Claude's read).

*If SYL disappeared,* the lost idea would be a mandated document whose governed sections are live views of curriculum records, set beside LMS-fed and authored sections.

## 2. Snapshot

SYL is a hosted syllabus editor and repository in the CourseLeaf suite (CIM, CAT, CLSS, PATH). Registrars buy it, increasingly for state syllabus-transparency laws.

## 3. Baseline check

| Baseline item (type 10, provisional) | Present / partial / missing | Note |
|---|---|---|
| Markdown or Word compiled to sanitizer-safe LMS HTML, PDF and DOCX | Partial, different form | Web editor with paste-in sections and no file upload (YSU); output is a hosted page plus PDFs, reaching Blackboard by LTI link |

**"Usually missing":** shared records behind the pages are **partly present** (governed fields, LMS assignments, the term calendar). The paste step is replaced by an LTI link (YSU, Mar 2026); whether it shows the live record is unstated. **Beyond the baseline:** institution templates whose sections can't be added, removed or reordered (YSU, citing SB 1); required-to-publish fields; chair review; Copy From an earlier term; one syllabus per section; an automatic archive. **Lens:** none for type 10.

## 4. Facts

- **Maturity:** sold since at least Jan 2020 (Oregon State brochure); APU piloting in 2026. IU's CourseLeaf "syllabus module" (Sep 2025) reads Canvas syllabi; whether it is SYL is unverified.
- **Output:** hosted public repository, PDF and LTI; no API or export found. LMSs named: Canvas, Blackboard, Brightspace, Moodle (vendor).

## 5. Data model

No schema, API or export found. Each part is labelled.

```
Syllabus (one per course section × term)                         [YSU create guide; STLCC]
  sections[] from institutional template: fixed order, can't add/remove   [YSU FAQ]
    kind = governed  → fields from SIS | CAT | CIM | course template,
                       locked, auto-updated when source changes       [YSU create guide; STLCC; APU]
         | lms-fed   → Assignments{title, type, points, weight},
                       Schedule{due date, name}; one-way pull by Blackboard ID,
                       manual Refresh overwrites local deletions      [YSU FAQ; YSU integration; YSU status]
         | authored  → rich text pasted per section; may be hidden    [YSU edit guide]
    visibility ∈ {Everyone (public), Anyone logged in}               [YSU FAQ; YSU edit guide]
  required-to-publish fields (outcomes, readings, schedule, ...)      [YSU FAQ]
  state: draft ↔ chair review → approved/published (YSU pages disagree on order);
         revisions re-enter review                                    [YSU all-things page; edit guide]
  copiedFrom: earlier syllabus ("Copy New Syllabus From…")           [YSU; Concordia]
  dates: term-relative? (adjust when term dates change)               [inferred: vendor page]
  versions: "archived automatically" (granularity unknown)            [vendor mandates article]
Outcome inside syllabus: text from CIM/template; ID or link unknown   [inferred]
Assignment inside syllabus: copy of Blackboard row; no outcome link   [YSU integration guide]
```

- **Enables:** governed fields can't contradict the catalog; schedule rows track LMS due dates on refresh.
- **Prevents:** linking a syllabus outcome to an assignment or to an LMS outcome; corrections to synced rows survive only until refresh.
- **Identity:** none stable found; the LMS link is keyed per Blackboard section shell (parent shells can't integrate; YSU).
- **Design-context hook:** the governed Outcome field is already a live reference to CIM, so an outcome ID could ride in it (Claude's inference).

## 6. How it works

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Governed fields update live, with no pin or flag; LMS rows update on refresh and overwrite local edits |
| Updating a delivered syllabus | Faculty edits re-enter chair approval (YSU); students "see syllabus updates and track changes" (vendor) |
| Variants | One per section; Copy From for the next term; term-relative dates |
| How review binds | Chair approval per syllabus; source updates not documented as reopening it |

AI: none found.

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Governed data: pinned copy ↔ live reference | Live, locked | Syllabus always matches the catalog | Approved syllabus changes unreviewed, no flag | YSU create guide |
| Schedule source: syllabus ↔ LMS | LMS | Dates match on refresh | No local override; hidden items lost | YSU FAQ, status page |

## 8. Reversals and removals

None dated. The instructive failure R-121 is dated 16 Nov 2026 (YSU). Checked vendor pages, the brochure and guides from 2020 to 2026; no release notes exist.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives sit unused | CIM outcomes reach every section syllabus as locked live text, but nothing reads them | YSU, STLCC, APU |
| 10 | Syllabus drifts | Two halves shipped (governed fields live, LMS assignments pulled); the join is absent | YSU guides; vendor |

Nothing notable on: 1a–1g, 2–7, 9.

## 10. Distribution and standing

Suite bundle sold to registrars; state mandates drive sales. Contrast: Simple Syllabus at Toledo loads CIM SLOs and faculty "review and republish" (Toledo CETL, May 2026): pin and republish where SYL updates live. Neither links outcomes to activities.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-123; extends P-23; adds to P-40 (the live counterpart) and P-01 (a refresh without overrides fails).
- **Pitfalls:** live governed fields with no version note or re-review; a sync that can't keep local deletions.
- **Feature scope:** syllabus generated from Armature with outcome sections as live references plus a "changed since approved" flag · v1. Schedule rows keyed to activity records, not LMS copies · Later, designed for in v1.
- **ADR:** new evidence for "Schedule records" (term-relative dates ship, but per syllabus, not per activity).
- **Open questions:** Problem 10 (supports (a) now; (c) must own activity identity); Review freeze vs snapshot+flag (a third position: live, no flag); Publish objectives into LMS outcome vocabularies (SYL publishes none).

## 13. Gaps

No hands-on access, help center, API or export. Unverified: fields per institution; whether source updates are pushed or on refresh, and whether they version, notify or reopen approval; LTI liveness; non-Blackboard LMS depth; archive granularity. Outcome identity is inferred.

## 14. Sources

All accessed 2026-12-02.
- [CourseLeaf: Syllabi Management (SYL)](https://www.courseleaf.com/software/syl)
- [CourseLeaf: Syllabi publication mandates](https://www.courseleaf.com/articles/syllabi-publication-mandates/)
- [CourseLeaf: Ohio SB 1 syllabus transparency](https://www.courseleaf.com/articles/ohio-sb1-syllabus-transparency/)
- [CourseLeaf case study: Concordia University Wisconsin](https://www.courseleaf.com/insights/case-studies/concordia-university-wisconsin/)
- [CourseLeaf support: Sync data](https://www.courseleaf.com/support/sync-data/)
- [CourseLeaf Syllabi brochure (Oregon State Curriculum Council, Jan 2020)](https://senate.prod.acquia.cws.oregonstate.edu/sites/senate.oregonstate.edu/files/courseleaf_syllabi_brochure.pdf)
- [YSU: Course Leaf SYL FAQ](https://ysu.teamdynamix.com/TDClient/2000/Portal/KB/PrintArticle?ID=172995)
- [YSU: How to Edit and Publish a Syllabus Using SYL](https://ysu.teamdynamix.com/TDClient/2000/Portal/KB/Article/172462/Course-Leaf-SYL-How-to-Edit-and-Publish-a-Syllabus-Using-SYL)
- [YSU: How to Create a New Syllabus via SYL](https://ysu.teamdynamix.com/TDClient/2000/Portal/KB/ArticleDet?ID=172490)
- [YSU: Add the syllabus to Blackboard using the SYL LTI](https://ysu.teamdynamix.com/TDClient/2000/Portal/KB/PrintArticle?ID=171473)
- [YSU: Integrating Assignment Data into Your Syllabus](https://ysu.teamdynamix.com/TDClient/2000/Portal/KB/PrintArticle?ID=173116)
- [YSU: SYL Status Updates (16 Nov 2026)](https://ysu.edu/syl-status-updates)
- [YSU: All Things SYL](https://ysu.edu/institute-teaching-and-learning/all-things-syl)
- [STLCC: SYL (CourseLeaf Syllabi)](https://help.stlcc.edu/support/solutions/articles/23000137410)
- [VCC: KB1367 How to create a syllabus using CourseLeaf SYL](https://vcc.teamdynamix.com/TDClient/50/Portal/KB/PrintArticle?ID=14958)
- [APU: CourseLeaf](https://www.apu.edu/ocs/courseleaf/)
- [IU Indianapolis CTL: Syllabi FAQ](https://ctl.indianapolis.iu.edu/Resources/Syllabi-FAQ)
- [IU Today: IU launches new digital platform (18 Sep 2025)](https://today.iu.edu/live/news/47232-iu-launches-new-digital-platform-for-course)
- [Toledo CETL: Managing course information and SLOs (Simple Syllabus)](https://www.utoledo.edu/offices/provost/utc/syllabus/mangaing-course-information-and-slo.html)
- [Simple Syllabus: CourseLeaf Syllabus vs Simple Syllabus](https://simplesyllabus.com/courseleaf-syllabus-vs-simple-syllabus/)
- [UVU OTL: CourseLeaf](https://uen.pressbooks.pub/idsproceduresresources/?p=203) · [UVU OTL: Course Outcomes and Objectives](https://uen.pressbooks.pub/idsproceduresresources/?p=2007) (designers align lesson objectives to read-only CourseLeaf outcomes by hand)

Failed: bama.atlassian.net page (empty); UCSD campus notice (redirect to Atlassian, not followed).
