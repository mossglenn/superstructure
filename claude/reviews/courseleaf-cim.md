Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#bbe8f1cc-9c6d

# Review: CourseLeaf CIM

CourseLeaf CIM (Curriculum Inventory Management), with CourseLeaf CAT (catalog), Leepfrog Technologies · as of 2026-12-01 · reviewer: Claude · depth: Light · tool type: 13. Curriculum planning and governance (third review, after Atlas and Kuali) · basis: desk research, hands-on no, Amos's notes no · 26 pages opened · evidence tier: B, with a caveat (vendor product pages plus 13 institution guides; no vendor help center, API reference, export or release notes is public, so the outcome-mapping model rests on one vendor page and two institution documents)

**Expected idea:** Outcome mappings as governed records with their own approval workflow (assessment → course outcome → program outcome); whether any evidence link exists in higher-ed governance. · **Held?** partly. The vendor says mappings are a record type separate from courses and programs, approved through their own workflow, with leveling and an "assessment point" flag. But in the institution guides the assessment end of the chain isn't stored as records: assignment-level mapping stays outside CIM (Toledo), or sits as a table inside an attached syllabus (Wichita State) or an attached worksheet or matrix (GWU, UVU). No link to assessment results was found. · **Matches queue description?** yes

## 1. What's different here

- **Alignment as a separately governed record (New, P-110; checked against P-11, P-17, P-18 and P-60).** The vendor says outcome mappings (assessments → course learning outcomes (CLOs) → program learning outcomes (PLOs)) "go through their own approval workflow" and can be edited "independently of both the course and the program". Each mapping can carry an outcome level (the product page names "outcome leveling" but not its values; the vendor article speaks generically of outcomes "introduced, practiced, and mastered") and an assessment-point flag, which shows as a check mark on the map. The map has a program view (which courses support each PLO) and a course view (which PLOs each course supports) (vendor page; vendor article). In Kuali the Outcomes gadget "can't be used in workflow", and in Atlas the link is set inside the unit with no approval. CourseLeaf is the first tool in the series to treat the alignment edge itself as something a committee proposes and approves. Two costs follow (Claude's inference). First, the edge has its own lifecycle, so changing a course outcome could leave approved mappings pointing at text that no longer exists, and nothing found flags them (contrast P-60). Second, the record is described only in marketing: no field names, ID scheme or version behaviour were found.
- **Rollback reruns every step, and markup is per editor (Extends P-18).** Approvers can Edit, Rollback or Approve. Edits made in workflow don't advance the proposal and show as red/green markup. A "Filter By" control shows each editor's changes "compared to the document they received (Penn State guide; paraphrase). Rollback sends the proposal back to a chosen earlier step, needs a reason that "stays with the proposal" and can't be edited, and "erases any prior approvals" (Mary Washington guide, Aug 2025). The proposal then has to "go through all previously completed workflow steps again" (Penn State). Once a step approves, further changes need a rollback (GWU). Kuali leaves open whether edits during review reset approvals. CourseLeaf's answer, as documented, is no: an approver can edit and then approve, and only rollback resets approvals (Claude's reading of the guides). The per-editor diff is a cheap form of binding review to a revision: each approver can see exactly what changed since they last saw the proposal.
- **Where-used adds a workflow step (Extends P-03).** The Ecosystem report lists courses, programs and catalog pages that reference the item under change. Affected departments are added through a "Related Departments FYI workflow step", and icons on affected courses stay visible as the proposal moves through workflow (vendor proposal-impact page). Kuali shows dependents to reviewers. CourseLeaf goes further and notifies the owners of dependents through the workflow. It is still advisory: no block was found, and the page doesn't say whether outcome mappings count as dependents.
- **Most instructive failure: the evidence end of the chain is a document attached to the proposal.** Wichita State tells instructors to put an activities × outcomes table in their syllabus and "attach your completed syllabus to the CIM proposal". GWU's 2024 program guide asks for a curriculum map built with the Academic Planning mapping worksheet (format not stated) and attached. UVU (Aug 2026) requires a Program Assessment Matrix as an attachment for new programs. Toledo's Graduate Council slides (Nov 2024) report a conversion of mapping into CIM, still in progress, that left three things out: "course mapping of individual assignments to program-level assessment", co-curricular mapping, and program measures given outside courses. Toledo also found that courses sharing a number (Special Topics) "cannot be mapped correctly" (Toledo Graduate Council, 12 Nov 2024). That suggests the map is keyed by course code, not by a course or outcome ID (Claude's inference). As in Kuali (Waterloo's prose field) and Atlas (AI reading prose), the governance system holds course→program links while assessment design stays in documents.

*If CourseLeaf disappeared,* the lost idea would be the alignment edge as a governed record, approved apart from the things it connects.

## 2. Snapshot

CIM is a hosted system of record for course and program proposals: configurable forms prefilled from the SIS, field-driven approval workflows, and a proprietary bi-directional SIS Sync to Banner, PeopleSoft and Workday. It feeds CourseLeaf CAT (catalog), Syllabi (SYL) and scheduling products. Leepfrog (founded 1994, Iowa City) says it serves "over 500 institutions"; registrars and provosts' offices buy it.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Configured template from typed field definitions | Present | Forms built to campus policy with conditional logic and SIS prefill (vendor). Outcome fields are line lists ("Add another SLO"; Colorado Mesa CIM guide, 2021, CourseLeaf unconfirmed) |
| Mapping to standards; horizontal and vertical views | Partial, in a different form | CLO→PLO maps with outcome leveling (values undocumented), assessment points, and program and course views (vendor). No external standards browser: higher ed maps outcome to outcome |
| Standards as records with computed gap reports | Missing (not found) | No gap report or coverage figure described; the map is displayed |
| Higher-ed governance: proposals, workflows, editions | Present | Workflow chosen from form data ("recommends approval workflows"); UVU's runs 14 steps from Curriculum Impact to Final Processing. Catalog editions are **site copies** (CURR and NEXT, an annual "Advance", PDF archive; Leepfrog timeline, 2021), plus an effective term on CIM proposals |

**"Usually missing" items:** per-record history and diff is **present** (a History tab with numbered versions, red/green markup, a per-editor filter; UVU, Penn State, NYIT). Review bound to a revision is **partial** (per-editor diffs against the version received; rollback erases approvals; no hash or lock). An open API is **missing**: none found; integration is vendor-run SIS Sync. Evidence links to non-standard Stage 1 elements are **missing**. **Lens:** depth went to template storage (§5) and governance (§1, §6); the Stage 1→2→3 question is answered by the attachment pattern.

## 4. Facts

- **Maturity:** Leepfrog founded 1994; CIM adopters' guides opened date from 2015 (CMU catalog guide, Leepfrog) to Aug 2026 (UVU); a 2014 GWU "PIM" guide is cited in the draft but is not in the source list and was not re-found (verifier). No acquisition or rename was found. The vendor's About page names no owner.
- **Output and openness:** SaaS. Catalog web output and PDF; proposals export to PDF. No public API, export schema or release notes found.
- **Integrations (one line):** SIS Sync (Banner, PeopleSoft, Workday; partners page also lists Colleague); Nuventive is the only assessment partner, syncing "curriculum changes" and "outcomes" with no IDs or direction stated; LMS partners Canvas, Brightspace, Blackboard and Moodle go through SYL.

## 5. Data model

No schema, API or export was found. Each part is labelled.

```
Course | Program record { code (subject+number), title, credits, …, effective term,        [institution guides]
    CLO list (lines, unnumbered; numbers added at catalog step) | PLO list,             [Colorado Mesa guide, 2021]
    attachments (syllabus, curriculum map, assessment matrix) }                          [Wichita, GWU, UVU guides]
History: numbered versions per record; each approval creates a new one                 [GWU, UVU guides]
Proposal { type ∈ {add, edit, inactivate}, form data, comments (immutable),             [PSU, NYIT, LBCC guides]
    workflow: ordered steps chosen from form data; per-editor change sets }             [vendor; PSU guide]
  actions: Edit (no advance) | Approve | Rollback(toStep, reason) → clears approvals,
           re-run from toStep                                                            [UMW 2025; PSU]
Ecosystem(item) = referencing courses, programs, catalog pages → "Related Departments FYI" step [vendor]
OutcomeMapping { assessment? → CLO → PLO, level (values undocumented), assessmentPoint: bool,      [vendor page]
    own workflow, edited independently of course and program }                          [vendor page]
  keyed by course code? (Special Topics can't be mapped)                                 [inferred: Toledo 2024]
Catalog edition = site copy (CURR, NEXT) advanced yearly; old edition archived as PDF     [Leepfrog timeline 2021]
Nuventive sync: curriculum changes + outcomes; fields unknown                             [vendor page]
```

- **Enables:** a mapping change can be approved without reopening the course or program proposal; per-editor diffs let each approver see what changed since their turn.
- **Prevents:** linking an assessment design, or its results, to an outcome as records in the documented institutions, since those live in attachments. Outcome identity looks positional or textual: outcomes are unnumbered lines whose numbers are added at the catalog step (Colorado Mesa), and Toledo found Excel numbering "may not match the order" in CIM.
- **Versioning:** per record per approval, plus a yearly edition copy in CAT. Whether mappings are versioned is unknown.
- **Design-context hook:** the OutcomeMapping record. It is the only place in the series where an alignment edge has its own approval, so provenance (who approved this link, when) could attach there (Claude's inference).

## 6. How it works

- **Authoring:** proposers edit a copy of the record, then Save or Start Workflow. During workflow only the current step's reviewer can edit (NYIT).
- **QA:** Ecosystem impact report; SIS validation before write-back (vendor). Outcome measurability is checked by people (Oregon State reviews a year of Canvas syllabi for CLOs, Oct 2022; COCC estimated up to 80% of outcomes had measurability problems, vendor case study).
- **AI:** none found.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Ecosystem lists dependents and adds an FYI step; no propagation |
| Updating a delivered course | Not applicable; effective term on the proposal |
| Localization and variants | None found |
| Identity of items and records | Course codes; outcomes as unnumbered lines (inferred) |
| How AI writes reach content | No AI |
| How review or sign-off binds to content | Approval per step on a proposal; per-editor diffs; rollback erases approvals |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Alignment: part of the endpoint ↔ governed edge | Governed edge | Maps change without reopening course or program | Edges can outlive the outcome text they point to; no staleness flag found | Vendor page |
| Editions: snapshot ↔ computed | Snapshot copies (CAT), effective term in CIM | A stable artifact for "what the 2025 catalog said" | Dual editing near rollover (CURR edits need a fresh PDF) | Leepfrog timeline |
| Re-approval: edits reset ↔ only rollback resets | Only rollback resets | Approvers fix typos in place | Substantive edits by a late approver aren't re-seen by earlier steps (inferred) | PSU, UMW guides |
| Design context: absent ↔ displayed ↔ linked and checked | Linked course→program, displayed; evidence in attachments | Accreditation maps | No checks, no evidence records | Toledo, Wichita, UVU |

## 8. Reversals and removals

None found with dates. Changes noted: Colorado Boulder moved program curriculum content from the catalog into CIM in Jun 2021 (an adoption change, not a vendor reversal); GWU's 2024 guide calls the program module "CourseLeaf Program Management (PM)"; an earlier "PIM" name is unverified (no 2014 guide in the sources). Checked: vendor product pages, About page, institution guides 2014–2026. No public release notes or changelog exist to check.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Numbered history, red/green diff per editor | UVU, PSU |
| 6 | Review means reverse-engineering | Per-editor diffs and Ecosystem impact inside the approval screen | PSU; vendor |
| 8 | Objectives sit unused | CLO→PLO maps feed catalog and accreditation; assessment links in attachments | Vendor; Toledo; Wichita |
| 10 | Syllabus drifts | SYL builds syllabi from CIM-governed course data (whether outcomes flow is undocumented) | SYL page |

Nothing notable on: 1b–1g, 2, 3, 4, 5, 7, 9.

## 10. Distribution and standing

**Channel:** different buyer (registrar and governance), suite bundle (CIM, CAT, SYL, scheduling). Adoption shows through many institution guides; the vendor claims 500+ institutions.

## 11. What users say

Skipped (Light). Guides note friction: forms time out (save hourly, CU Boulder), markup hidden on public links (UVU), rollback to be used "sparingly" (UMW).

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-110; extends P-03, P-11, P-18; adds a snapshot data point to P-75's contrast.
- **Pitfalls:** an alignment edge with its own lifecycle but no staleness flag when an endpoint changes; evidence design held as attachments; outcomes without IDs.
- **Feature scope:** alignment links carrying who approved them and against which objective revision · Later, designed for in v1. Per-reviewer "changes since you last saw it" · v1.
- **ADR candidate:** alignment edges as first-class Armature records with their own status and provenance, versioned against both endpoints · Armature.
- **Open questions:** new evidence for "review freeze vs snapshot" (CourseLeaf: no freeze; per-editor diffs; only rollback resets) and for the ONE dependency-validity mechanism question (a governed edge needs it most).

## 13. Gaps

No hands-on access, help center, API or export. The OutcomeMapping record (fields, IDs, versioning, whether it appears in Ecosystem, whether assessment nodes are records) rests on one vendor page plus Toledo's slides; no institution guide showing the mapping screens was found. Colorado Mesa's and Toledo's guides say "CIM" without naming CourseLeaf. Nuventive sync contents and direction are unknown. Whether edits in workflow are visible to earlier approvers is inferred.

## 14. Sources

All accessed 2026-12-01.
- [CourseLeaf: Learning Outcomes (CIM)](https://www.courseleaf.com/software/cim/learning-outcomes/)
- [CourseLeaf: Curriculum Management (CIM)](https://www.courseleaf.com/software/cim/)
- [CourseLeaf: Data model](https://www.courseleaf.com/software/cim/data-model/)
- [CourseLeaf: Proposal impact tools](https://www.courseleaf.com/software/cim/proposal-impact-tools/)
- [CourseLeaf: Integration partners](https://www.courseleaf.com/partners/)
- [CourseLeaf: CourseLeaf and Nuventive](https://www.courseleaf.com/courseleaf-nuventive/)
- [CourseLeaf: Syllabi (SYL)](https://www.courseleaf.com/software/syl)
- [CourseLeaf: CAT effective term](https://www.courseleaf.com/software/cat/effective-term/)
- [CourseLeaf: Learning outcomes article](https://www.courseleaf.com/articles/learning-outcomes/)
- [CourseLeaf: Learning outcomes case study](https://www.courseleaf.com/case-studies/learning-outcomes)
- [CourseLeaf: About](https://www.courseleaf.com/about/)
- [Example Catalog Annual Timeline, Leepfrog 2021 (UC Davis copy)](https://catalog.ucdavis.edu/departments-programs-degrees/agricultural-resource-economics/managerial-economics-bs/Example_-_Catalog_Annual_Timeline_Leepfrog_2021.pdf)
- [Penn State: CIM user guides](https://cim.psu.edu/user-guides) · [Administrative](https://cim.psu.edu/user-guides/administrative/) · [Workflow management](https://cim.psu.edu/user-guides/workflow-management/) · [Approval screen](https://cim.psu.edu/user-guides/workflow-management/reviewers/approval-screen)
- [Mary Washington: CIM Approvers Guide, rev. Aug 2025](https://provost.umw.edu/wp-content/blogs.dir/191/files/2025/07/UMW-CourseLeaf-CIM-Approvers-Guide-Rev.-August-2025.pdf)
- [LBCC: Understanding the CIM Proposal Lifecycle (Aug 2026)](https://launch.lbcc.edu/TDClient/146/Portal/KB/PrintArticle?ID=21984)
- [NYIT: CourseLeaf Help Guide, Aug 2025](https://files.nyit.edu/files/academic_affairs/NewYorkTechCourseleafHelpGuide_August2025.pdf)
- [UVU: CIM How-to Manual, Aug 2026](https://www.uvu.edu/curriculumoffice/docs/howtomanual2026august.pdf)
- [GWU: Guide to Modifying and Proposing Programs in CourseLeaf (Jul 2024)](https://academicplanning.gwu.edu/sites/g/files/zaxdzs6066/files/2025-01/cim_program_guide_updated_july2024.pdf)
- [GWU: Learning Outcomes and Curriculum Mapping](https://academicplanning.gwu.edu/node/316)
- [Wichita State: General Education Learning Outcomes](https://www.wichita.edu/services/registrar/CourseLeaf/CIM/GE_learning_outcomes.php)
- [Toledo Graduate Council: Assessment update, 12 Nov 2024](https://www.utoledo.edu/graduate/facultystaff/gradcouncil/docs/assessment-update-fall-2024.pdf)
- [Colorado Mesa: Student Learning Outcomes in CIM (2021)](https://www.coloradomesa.edu/faculty-senate/committees/curriculum/sloeditors.pdf)
- [Oregon State: Updating CLOs (Oct 2022)](https://senate.oregonstate.edu/sites/senate.oregonstate.edu/files/2022-10/updating_clos.pdf)
- [EWU: Learning Outcomes](https://inside.ewu.edu/cpac/learning-outcomes/)
- [CU Boulder: Catalog & Curriculum Integration (Nov 2021)](https://www.colorado.edu/registrar/2021/11/02/catalog-process-changes-and-known-issues)
- [CMU: Catalog user guide (Leepfrog 2015)](https://www.cmu.edu/es/catalog-process/user-guide.pdf)
- [College of the Sequoias: Mapping learning outcomes (Aug 2019)](https://www.cos.edu/en-us/Outcomes-Assessment/Documents/Convocation-Presentation-FA19.pdf)

Failed or empty: Toledo 2024 CIM program procedures (404); Binghamton mapping page (not CourseLeaf; WEAVE). Searches for a CourseLeaf API, release notes and an acquisition found nothing.
