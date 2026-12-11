Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#e722ad86-b001

# Review: Kuali Curriculum Management

Kuali Curriculum Management (Kuali, Inc., "Academic Ops" suite with Kuali Catalog) · as of 2026-11-28 · reviewer: Claude · depth: Light · tool type: 13. Curriculum planning and governance (second review, after Atlas) · basis: desk research, hands-on no, Amos's notes no · 27 sources opened · evidence tier: A, with a caveat (vendor help, API index and dated announcements, plus independent institution guides; the CM endpoint bodies in the API docs didn't render, so version identity and outcome storage are only partly sourced; no practitioner reviews found)

**Expected idea:** Course change proposals with approval workflows and catalog-year editions. · **Held?** yes, with a correction: catalog "editions" aren't snapshots. Each record version owns an effective-term range, and each catalog is a rule-filtered view over those ranges. · **Matches queue description?** yes

## 1. What's different here

- **Effective-dated versions, revisions merged into a version, and catalogs as queries (New, proposed card P-75; checked against P-04, P-37, P-61).** Every course or program version has a Start Term (`dateStart`) and an End Term or "Indefinite". The Start Term is required, and the vendor says it "marks the item's version". To change an approved record, a proposer chooses **New Version** (sets a new effective term; Waterloo calls it "the correct option for the majority of submissions") or **Revision** (a draft copy of an existing version that keeps its term range and, once approved, is merged into that version; creation and approval are logged in document history if History is enabled; the feature applies to any versioned form, with CM as the vendor's example). Waterloo's tip of 17 Jun 2024 says changing the effective date on a revision "will override the data already approved". Duplicate Term Validation (announced about Aug 2026) refuses to save or submit a version whose term range overlaps a sibling's. A catalog doesn't copy anything. It shows each item whose Catalog Activation Date is on or before the catalog's end date and whose end date is after the catalog's start date. When a newer version activates, it replaces the old one in that catalog, and the catalog gains addenda (vendor help). Atlas instead freezes a read-only snapshot each year. Kuali keeps one timeline per record and computes each edition from it.
- **Dependencies shown inside the proposal (Extends P-03).** Requisites and program requirements are rules that reference course and program records (the OmegaRules gadget). The Dependencies gadget lists which programs and courses rely on the item being changed. Waterloo's reviewer guide tells committees to read the Dependencies section of each proposal, next to its Changes summary and compare boxes. This is where-used for curriculum, shown at decision time. The vendor says it alerts users when a proposed change would affect other programs; no block and no downstream marker were found (vendor resource page; Waterloo guide). It differs from P-60 suspect links because nothing downstream gets marked.
- **Course outcomes linked to program and institutional outcomes (Extends P-11).** The Outcomes gadget holds a list of outcomes on a course or program. A course outcome can select a program outcome, and the course then appears as linked to that program. Outcomes can come from a governed option list, and they can link to institutional outcomes. The vendor says the gadget "can't be used in workflow". It shows in the catalog and in reports, but nothing checks it. An older LearningObjective gadget and an OutcomeDependencies gadget are listed as deprecated in the API docs (undated).
- **Most instructive failure: outcome changes declared in prose.** On 5 Aug 2025 Waterloo added a "Change to Learning Outcomes" Yes/No field to its Programs and Plans proposals (New and Change types), plus a "Learning Outcomes Change Details" field asking for a "detailed comparison between the current and new learning outcomes". Kuali can show version diffs, yet the institution still asks proposers to declare and narrate outcome changes so that governance can see them (Claude's reading). That parallels Atlas, where AI reads prose because links are missing.

*If Kuali disappeared,* the lost idea would be one effective-dated timeline per curriculum record, with catalog editions computed from it.

## 2. Snapshot

Kuali CM is a hosted system of record for courses, programs, specializations and "experiences". Faculty propose changes on configurable forms, multi-step governance workflows approve them, and Kuali Catalog publishes the approved versions. Buyers are registrars and provosts' offices in higher education (Waterloo, Boise State, URI, Utah, UNM, ASU and others publish guides).

## 3. Baseline check

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Configured template from typed field definitions | Present | Forms built from about 60 "gadgets" (Text, RichText, OmegaRules, Outcomes, Dependencies, Changes, TermsPicker…), set up by Kuali support or admins |
| Mapping to standards; horizontal and vertical views | Partial | Course→program→institutional outcome links; no standards browser or scope-and-sequence view found |
| Standards as records with computed gap reports | Partial | Outcomes can be governed options; no gap report found |
| Higher-ed governance: proposal and approval workflows with catalog-year editions | **Present (confirms the baseline)** | Editions are effective-dated views, not snapshots |

**"Usually missing" items found shipped:** an open, documented REST API (developers.kuali.co: versions, latest active version, dependencies, course schema, proposal in review, approve and reject); per-record revision history and diff ("Show Changes" between versions; word-level Rich Text diff, Aug 2026 release update; "Time Machine" views of a version at past points). Review bound to a revision is partial: approval acts on the proposal copy, but whether edits made during review reset earlier approvals is unverified. **Lens:** depth went to versioning and governance (§1, §5). Template storage is typed gadgets, with outcomes as list items, not prose.

## 4. Facts

- **Maturity:** a descendant of the Kuali Foundation (2004). The Foundation-era Kuali Student project board voted to sunset the project and move development to the for-profit KualiCo; eLiterate (9 Oct 2014) says the meeting was "yesterday", so 8 Oct 2014 (inferred). Kuali raised $10M from Owl Ventures in 2018 (EdSurge headline; unverified: seen in search results only, not opened). Monthly release updates run to Nov 2026.
- **Output and openness:** SaaS. REST API with user-bound keys that expire after one year by default (shorter or "Never" can be chosen; help article), dates as Unix milliseconds and the version in the URL. Catalog web output and PDF. No export schema beyond the API.
- **SIS and catalog integration (one line):** approved course versions are pushed to the SIS after approval (Waterloo: the Registrar pushes to Quest), and Kuali Catalog re-indexes from CM every morning.

## 5. Data model

```
Item (course | program | specialization | experience)                        [API: queryAll endpoints]
  { id, number, subjectCode → Option, title, credits{min,max}, status ∈ {draft, review, active, …},
    dateStart (Start Term; version key; ms timestamp or term label),           [API how-to; catalog help]
    endTerm | Indefinite, catalogActivationDate?, versionType (immutable once created),
    <form gadget values> }                                                     [announcements; help]
  versions[]; latestActiveVersion                                             [API index]
  constraint: sibling versions' term ranges may not overlap                    [announcement, ~Aug 2026]
Revision = draft copy of one version → workflow → merged into that version; logged [announcement, ~Jul 2026]
Proposal { type ∈ {New, Change, Retire}, workflowPath, routing fields, comments, Changes list } [Waterloo guides]
Workflow steps → Groups/Categories with roles; groups versioned { startDate, versionId } [API]
Rules (OmegaRules) reference Items → Dependencies (computed where-used)          [help; API "Get Dependencies"]
Outcome (Outcomes gadget) { title, tag/category, governedOption?, linkedProgramOutcome?,
    linkedInstitutionalOutcome?, customFields }                                [help]
Catalog { startDate, endDate, ordered display rules }                          [help]
  shows Item version iff activationDate ≤ catalog.end ∧ endDate > catalog.start; replacement → addenda
Form template (Forms v2) nodes { type, formKey, label, required }; renameKey endpoint [API]
```

- **Enables:** each catalog year computed from one timeline; future-dated approvals queued without touching the current catalog; reviewers see dependents and diffs.
- **Prevents:** a sign-off fixed to an immutable edition, since a revision can amend a version that is already published. Also prevents linking outcomes to assessments: the Outcomes gadget stops at course→program→institution.
- **Identity:** whether `id` names the record or the version, and whether a separate record-level ID (the "pid" the queue asked about) exists, is **unverified** (the CM endpoint bodies didn't render). When a course is renumbered, associated proposals show the old number until approval (Waterloo), which suggests links by ID with display taken from the approved version (Claude's inference).
- **Variants:** an option `locale` field exists, but a "Multiple Language Learning Objectives" feature flag is marked non-functional (vendor feature-flag article).
- **Design-context hook:** outcome records with typed links upward. Evidence would need a new link type.

## 6. How it works

- **Authoring:** proposers fill in a form copy of the record. Rich-text and rule fields show tracked changes; a Waterloo known issue on requisite markup, reported Jun 2024, was fixed 21 Mar 2025.
- **Governance:** workflows are routed by field values. At Waterloo, career sets the step list (12 steps for undergraduate courses, 2 for editorial changes). The proposer picks the "Editorial" or "Committee approvals" path, and a reviewer can revoke editorial status and send the proposal back. A quality office classifies program changes as major, minor or editorial. Committees review agenda packages (online or PDF).
- **QA:** overlap validation on term ranges blocks saving; dependency lists inform reviewers; selection rules prevent referencing a course before it is Under Review.
- **AI:** none found in 2025–26 announcements.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Rules reference records; Dependencies shows impact; no propagation flags |
| Updating a delivered course | Not applicable; new version with a later term |
| Localization and variants | Effectively none for content |
| Identity of items and records | Record IDs; versions keyed by start term (version ID scheme unverified) |
| How AI writes reach content | No AI |
| How review or sign-off binds to content | Approval of a proposal copy, then merge into the version; history logged |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Editions: snapshot ↔ effective-dated query | Query over term ranges | One timeline; future versions queued | A revision can change a published edition | Catalog help; revisions announcement |
| Change class: computed ↔ declared | Declared by proposer, policed by reviewers | Light path for typos | Misclassification relies on people | Waterloo workflows |
| Design context: absent ↔ displayed ↔ linked and checked | Linked upward, displayed only | Program maps for accreditation | No evidence links, no checks | Outcomes help |
| Structure: architect ↔ author | Kuali/admin-configured forms | Institution-specific governance | Form changes require system pauses (URI paused submissions from 15 May 2026) | URI update page |

## 8. Reversals and removals

- **Kuali Student sunset; development moved to KualiCo** (board vote 8 Oct 2014, inferred from "yesterday" in the 9 Oct post; no vote count given). This is a business and governance change in the product's lineage, not a design reversal in today's CM; eLiterate doesn't mention curriculum management, so the link between Kuali Student and today's CM rests on lineage, not this source. Investors were moving to "Kuali 2.0" on a multi-tenant stack; the author understood the code would move to AGPL with KualiCo holding copyright. Claude's read: a community-sourced, single-tenant suite gave way to vendor SaaS, the same pull toward hosting seen in R-10 and R-27. Kept as a lineage note; not added to the pattern library's reversals table (main-session decision, 2026-11-28).
- **Rules and ProgramRules gadgets replaced by OmegaRules.** Feature flags tied to the old gadgets "no longer function" (vendor article, undated). LearningObjective, OutcomeDependencies, Benchmarks and YearlyPlan gadgets are marked deprecated, and the start-date uniqueness API endpoint is deprecated (API index, undated). These are changes noted without dates, not dated reversals.
- **Start-date uniqueness moved from an API call to save-time validation** (Duplicate Term Validation, about Aug 2026). That the two are connected is Claude's inference.

Checked: AnnounceKit (2025–26, relative dates), API index, feature-flag article.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Effective-dated versions, revisions, diffs, Time Machine | Announcements; Versions Overview |
| 6 | Review means reverse-engineering | Changes summary, compare boxes and Dependencies in each proposal | Waterloo reviewer guide |
| 8 | Objectives sit unused | Outcomes linked course→program; read by catalog and reports, not checks | Outcomes help |
| 10 | Syllabus drifts | Catalog is computed from the approved record; syllabi sit outside | Catalog help |

Nothing notable on: 1b–1g, 2, 3 (beyond the program-side outcome list), 4, 5, 7, 9.

## 10. Distribution and standing

**Channel:** different buyer (registrar and governance), suite bundle (Academic Ops with Catalog, Build). One line: adoption shows through public institution guides; no figures were found.

## 11. What users say

Skipped (Light). Institution guides suggest friction: wrong-option deletes ("the only fix is to delete the proposal"), dependency ordering workarounds (submit, update, withdraw), and system-wide pauses for form updates.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-75; extends P-03, P-11, P-18 (partial).
- **Pitfalls:** revisions that can rewrite a published edition; outcome changes declared in prose.
- **Feature scope:** effective-dated versions of objectives and courses with non-overlap validation · Later, designed for in v1. Dependencies shown in the change request · v1.
- **ADR candidate:** effective-term ranges on Armature entities vs. snapshot editions · Armature.
- **Open questions:** new evidence for edition and variant questions (time as a variant axis).

## 13. Gaps

No hands-on access. CM endpoint bodies (version and record identity, outcome storage) didn't render. Whether edits during review reset approvals is unverified, as is whether Dependencies covers outcome links. Announcement dates are relative ("n months ago"). CourseLeaf CIM was checked from one marketing page only: it maps assessments→CLOs→PLOs with mappings on their own approval workflow (vendor), one link deeper than Kuali.

## 14. Sources

All accessed 2026-11-28.
- [Kuali Developers API documentation](https://developers.kuali.co/)
- [Kuali help: CM API how-to (queryAll, dateStart)](https://kuali.zendesk.com/hc/en-us/articles/21947623706779)
- [Kuali help: API keys (default one-year expiry, user-bound)](https://kuali.zendesk.com/hc/en-us/articles/21947848052763) (opened by the verifier)
- [Announcements: August Release Update (word-by-word Rich Text diff in Show Changes)](https://announcekit.app/kuali/announcements) (index entry, opened by the verifier)
- [Kuali help: API FAQ section](https://kuali-ccm.zendesk.com/hc/en-us/sections/15215369220635-API)
- [Kuali help: Kuali Curriculum Management](https://kuali-ccm.zendesk.com/hc/en-us/articles/360003358014)
- [Kuali help: Outcomes gadget](https://kuali-ccm.zendesk.com/hc/en-us/articles/34918825564187)
- [Kuali help: Feature Flags](https://kuali-ccm.zendesk.com/hc/en-us/articles/360053508493)
- [Kuali help: Academic Ops suite overview](https://kuali.zendesk.com/hc/en-us/articles/27090570782747)
- [Kuali help: CM to Catalog sync](https://kuali.zendesk.com/hc/en-us/articles/42733273922203)
- [Kuali help: Catalog display rules and activation date](https://kuali-ccm.zendesk.com/hc/en-us/articles/13680305865627)
- [Kuali help: Versions Overview](https://kuali.zendesk.com/hc/en-us/articles/27281949116827)
- [Kuali resource: Dependencies Gadget](https://www.kuali.co/resource/dependencies-gadget)
- [Kuali: Company](https://www.kuali.co/company/)
- [Kuali Announcements index](https://announcekit.app/kuali/announcements)
- [Announcement: Duplicate Term Validation](https://announcekit.app/kuali/announcements/new-academic-ops---duplicate-term-validation-13CE24)
- [Announcement: Propose Revisions to Completed Documents](https://announcekit.app/kuali/announcements/new-propose-revisions-to-completed-documents-4lWg36)
- [Waterloo: How to modify/change a record](https://uwaterloo.ca/academic-calendar-curriculum-management-resources/kuali-cm/navigating-proposal-form/how-modifychange-record)
- [Waterloo: Understanding workflows](https://uwaterloo.ca/academic-calendar-curriculum-management-resources/kuali-cm/understanding-workflows)
- [Waterloo: Reviewer guide, Kuali curriculum packages](https://uwaterloo.ca/academic-calendar-curriculum-management-resources/kuali-cm/reviewer-guide-kuali-curriculum-packages)
- [Waterloo: When to use new version vs revision (17 Jun 2024)](https://uwaterloo.ca/academic-calendar-curriculum-management-resources/blog/tip-week-when-use-new-version-vs-revision-your-proposal)
- [Waterloo: Selecting your proposal's Effective Term and Year (4 Nov 2024)](https://uwaterloo.ca/academic-calendar-curriculum-management-resources/blog/tip-month-selecting-your-proposals-effective-term-and-year)
- [Waterloo: New learning outcomes fields (5 Aug 2025)](https://uwaterloo.ca/academic-calendar-curriculum-management-resources/blog/tip-month-new-learning-outcomes-fields)
- [Waterloo: Known issue resolved, track changes in requisite fields (21 Mar 2025)](https://uwaterloo.ca/academic-calendar-curriculum-management-resources/news/known-issue-resolved-track-changes-requisite-fields)
- [Waterloo: Order of operations for proposals](https://uwaterloo.ca/academic-calendar-curriculum-management-resources/kuali-cm/planning-work-kuali-cm-order-operations-proposals)
- [Waterloo blog index](https://uwaterloo.ca/academic-calendar-curriculum-management-resources/blog?page=0)
- [URI: Summer 2026 Kuali System Updates](https://web.uri.edu/facsen/curriculum/summer-2026-kuali-system-updates/)
- [eLiterate: Kuali Student sunsetting, moving to KualiCo (9 Oct 2014)](https://eliterate.us/kuali-student-sunsetting-40-million-project-moving-kualico/)
- [CourseLeaf CIM: Learning Outcomes](https://www.courseleaf.com/software/cim/learning-outcomes/)
- [KualiCo drupal-module README (raw GitHub)](https://raw.githubusercontent.com/KualiCo/drupal-module/master/README.md)

Failed or partial: the CM endpoint bodies on developers.kuali.co (only the index and the Groups, Categories, Jobs and Forms sections rendered); the article titles in the help-center API section had no links.
