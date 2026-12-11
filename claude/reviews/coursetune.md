Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#b8227536-5b3d

# Review: Coursetune (and Catalyst)

Coursetune and Catalyst (Coursetune, Inc., a Risepoint company) · as of 2026-11-27 (originally reviewed 2026-11-20; backfilled to template v2 2026-11-27) · reviewer: Claude · depth: Full · tool type: 4. Design and mapping · basis: desk research; hands-on: no; Amos's notes: no · sources opened: 68 (26 original + 42 new; 8 original pages re-opened) · evidence tier: A

**Expected idea:** commercial higher-ed curriculum mapping where alignment lives on the learning objective and every field is relationally connected, with Catalyst adding course development on top; the closest commercial product to Armature's alignment model (queue "Why review it") · **Held?** partly: the relational model holds, but only objective-to-outcome mappings sit on the objective; unit, goal and activity links are lists held by the other end (from export docs). · **Matches queue description?** yes

## 1. What's different here

1. **A locked design nucleus with free delivery variants (Variations). New: P-64.** The Base Variation holds the "nucleus": course name, ID and credits; C-layer goals; the learning objectives (LOs) and their arrangement under goals; and LO-to-outcome mappings. Each variation (8-week, online, one instructor's section) owns its bundles (type, number, order), the arrangement of base LOs within them, and its activities and assessments. Nucleus edits reach every variation at once; per-variation editors ("editor-v") can't touch it (vendor help). The lock line is the backward-design line: objectives and outcomes fixed, sequence and activities free. Canvas Blueprint locks by content field category instead (P-01). This is the idea lost if Coursetune disappeared.
2. **Outcome crosswalks applied as mapping shortcuts (Mapping Cascades). New: P-65.** An admin anchors an outcome in the lowest-level set and connects outcomes in same- or higher-level sets. Mapping an element to the anchor maps all connections; each connection can be removed alone; unmapping the anchor removes the cascade (vendor help). The exported mapping record has no origin field, so cascade provenance doesn't survive export (from export docs).
3. **Shared courses keep alignment local to the context. Extends P-01.** A "proxy" in another program is a live representation of its source, not a copy, editable only at the source. Each proxy keeps its own program mappings by outcome-set level: institution mappings shared by all proxies, division mappings shared within the division, other divisions mapping to their own sets (vendor help).
4. **Instructive failure: identity stops at the file and the LMS.** Export `design` ids are unique only within a file; only higher-level outcomes carry a cross-file `realId`. Course and program exports flatten proxies; a re-imported variation or archive becomes a new course; the only Canvas link stored is the course's `canvasId` (export docs, help), which fits the dated duplicates on re-push (Claude's inference). Catalyst then makes drift policy: after the push, future-term edits go into the Canvas DEV shell, "not in Catalyst" (vendor FAQ). Confirms the type-4 gap (no live link to built content).

## 2. Snapshot
Coursetune is a web curriculum design and mapping system linking goals, units, objectives and activities to outcome sets from course to institution level; Catalyst is a faculty course-building layer that pushes a module shell into Canvas. Users are higher-ed teaching centers, ID teams and assessment offices, mostly Risepoint partners.

## 3. Baseline check
Type 4, design and mapping.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Objective or outcome hierarchy | Present | Four levels, plus C-layer, bundle and LO inside a course |
| Mapping to outcome sets or frameworks | Present | Typed mapping records; outcome scales; cascades |
| Coverage or orphan view | Present | Orphans are stored lists in the export; depth-of-coverage heat map |
| Export to documents or LMS push | Present | Reports (HTML, RTF, PDF), Syllabus Report, Canvas push, Moodle LTI |

**Usually missing, as found:** live link to built content missing, by stated policy; rationale partial (suggestion threads, no field); typed evidence partial (`is_assessment` flag); blocking checks missing; payoff for data entry partial (Catalyst captures alignment as faculty build; vendor says).

**Beyond the baseline:** Variations, per-context mappings on shared courses, mapping cascades, read-only archives, a versioned interchange format with field docs.

## 4. Facts
- **Maturity:** founded about 2017; acquired by Academic Partnerships in Sept 2021, which promised it "will remain available to customers on a stand-alone basis" (Campus Technology, 13 Sep 2021); Risepoint since May 2024. Risepoint reports 100+ university partners (5 Feb 2026, up from 55+) and bought Keypath's North American business (18 Aug 2026); neither source mentions Coursetune.
- **Pricing (2026-11-27):** none published. Risepoint offers it to "all Risepoint programs"; the help mentions a "Gold-tier" level. CoursePlan ($8/month, 2020) appears nowhere in the help; status unknown.
- **Web presence (2026-11-27):** www.coursetune.com fails; coursetune.com redirects to the app login; the help center's first category is "Catalyst for Risepoint". Release notes are referenced but not public.
- **Output and format:** no SCORM, xAPI or cmi5. Canvas push, Moodle LTI "Graph Tool", JSON/YAML export with published field docs, read-only REST API (institutions, divisions, programs). Institution import is support-only and overwrites.

## 5. Data model
Built from the JSON documentation (v1.05 and v1.18B, undated; *from export docs*), help articles (*documented*) and the patent (*from a paper*).

```
# from export docs (v1.18B) unless marked
Division {design, name, programs[], outcomesets[], c_layer label}           # L2 file
  paths {design, program[0..1], course[0..1]}                               # source of a shared course
  coursereferences {design, course, program}                                # its proxies
Program {design, id, name, courses[], outcomesets[], default_bundle_type, default_lo_scale, c_layer label}
Course {design, id, name, credits, bundletype, canvasId,
        bundles[], c_layers[], activities[]            # ordered arrays of design ids
        outcomesets[], loscale, bundle_orphans, competency_orphans}
  C_layer {design, id, name, description, los[] (ordered), mapped[]}
  Bundle  {design, id, name, description, los[] (ordered), mapped[]}
  LO      {design, id, description, savedwords, details[], mapped[], loscale}
  Activity {design, id, name, type, modality, engagement, grading, averageTime,
            points, is_assessment, los[], engagement_active[], links[]}
  mappedOutcome {design, outcome -> Outcome, state: "2" mapped | "3" mapped and unsure (partial, on bundles/C-layers)}
  loscale {scale_3bloom, scale_6bloom, scale_complexity4pt, lo_webb_dok, lo_fink_taxonomy, lo_esil_lens}
OutcomeSet {design, id, name, outcomes[], realId?, level?}
Outcome {design, id, name, suboutcomes, realId?, level?: DataProgram | DataInstitution}
# documented in help, absent from the export docs
Variation {base course; own bundles, LO arrangement, activities; editor-v roles}
Archive {name, auto date stamp; read-only copy incl. mappings, activities, suggestions}
Suggestion {element (LO, bundle, activity, course), thread, status: closed | planned | implemented}
MappingCascade {anchor outcome; connections in same- or higher-level sets}
# outcome scales (I/R/M etc.) nest under outcomes and are chosen when mapping (documented)
```

- **Relations:** only LO-to-outcome links are records on the objective (`mappedOutcome`, with a state). LO-to-bundle, LO-to-goal and activity-to-LO are ordered id lists held by the other end, so "exactly one bundle per LO" is a UI convention (orphans), not structure, and holds per variation (Claude's inference from export docs).
- **Identity:** a file-scoped `design` id plus the institution's `id` code. Cross-file identity only for higher-level outcomes (`realId`, `level`); nothing element-level matches Canvas.
- **Versioning:** named, date-stamped, read-only archives; no documented restore or diff. The patent's per-objective version explorer was not found in the help.
- **Variants:** Variations; the patent: "variations exist when the delivery of the learning objectives has been reconfigured" (from a paper).
- **Design context hooks:** LO `details[]`, mapping state, suggestion threads; no rationale or evidence field.
- **Enables / prevents:** coverage computed from typed mappings; no identity round trip across files, systems or re-push.

## 6. How it works
- **Authoring model:** direct editing on the ring graph, linear and grid views, batch editors; imports from xlsx, coded text, JSON or YAML.
- **Design context:** typed mappings read by reports and coverage heat maps; outcome scales (I/R/M) chosen when mapping; LO scales (Bloom, DOK, Fink, Marzano, ESIL) on the LO. Humans and reports read them.
- **Collaboration and review:** in Tune mode, suggestions attach to LOs, bundles, activities or the course; a manager marks each closed ("won't do"), planned or implemented, and planned ones join the next run's task list (vendor help).
- **QA and checks:** visual and advisory only.
- **AI features:** none found in the help center, Risepoint's product pages, its AI tag page or its Jan 2025 AI webinar (2026-11-27).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Proxies update live, mappings per context; nucleus edits reach all variations |
| Updating a delivered course | Re-push adds dated duplicates; later edits go into Canvas |
| Localization and variants | No locale support found; Variations cover modality, instructor, term |
| Identity of items and records | File-scoped `design` ids plus user codes; `canvasId` on the course only |
| How AI writes reach content | No AI |
| How review binds to content | Suggestion status on an element; archives keep suggestions; no revision binding |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed levels and layers; labels from fixed lists (10 bundle types, 10 C-layer names) | Comparable maps | Vocabulary limited to the list | Export docs |
| Reuse | Link with override only on alignment (proxies) or delivery (variations) | One curriculum, many contexts | Three mechanisms with different rules | Help |
| Change | Rule (cascade) applied as one-off mappings | Fast crosswalks | Origin lost; removals diverge from the rule | Help; export docs |
| Design context | Linked and visualized, never checked | Visible to viewers | Gaps only if someone looks | Help |
| Delivery | One-way push; then the LMS is the source | Faculty finish in Canvas | Drift by policy | Catalyst FAQ |

## 8. Reversals and removals
No reversal with a dated vendor statement was found. Checked: help center (home, Getting Started, Importing Data, Variations, Archives, Integrations), both JSON doc versions, Risepoint faculty pages and news (Feb, Aug 2026), searches for release notes (none public).
- **Format change (undated, version numbers only):** from JSON v1.05 to v1.18B, scale fields moved off the LO into a `loscale` object; I/R/M left the LO scales (it remains a program default and an outcome scale); share relationships moved from institution to division files. Claude's read: I/R/M describes an LO's role toward a program outcome, so it belongs on the mapping side.
- **Observation (not a reversal):** stand-alone availability promised Sept 2021; by 27 Nov 2026 the domain points at the app login, the help leads with "Catalyst for Risepoint" and Risepoint offers it to partner programs. No vendor statement.
- **CoursePlan (2020):** no trace in the current help.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Read-only archives; no restore or diff | Archive articles |
| 3 | SMEs can't see alignment | Core strength; viewer and commenter roles | Help |
| 6 | Review reverse-engineers design | Element suggestions with status feeding the next run | Faculty guide |
| 7 | Exported assets aren't editable | Re-push duplicates; re-imports become new courses | Push, export articles |
| 8 | Objectives sit unused | LOs are the hub; outcome mappings are typed records | Export docs |
| 10 | Syllabus drifts | Syllabus Report from the map, but Catalyst sends faculty to Canvas after the push | Catalyst FAQ |

Nothing notable on: 1b–1g, 2, 4, 5, 9.

## 10. Distribution and standing
- **Channel:** parent company (OPM partner perk), after earlier direct sales.
- About 50 customers by 2021, then absorbed; absent from Risepoint's Feb 2026 impact report. Hypothesis (Claude's): once the LMS becomes the source after the push, the map's day-to-day payoff ends at handoff.

## 11. What users say
Still thin; no G2 or Capterra listing. A vendor-hosted Millersville nursing case uses the coverage heat map against AACN standards; Georgia State used it for fast prototyping (SREB, May 2018). Earlier findings stand.

## 12. Implications for SuperStructure (all Claude's leans)
**Pattern cards:** new P-64 (design nucleus with delivery variants) and P-65 (crosswalk applied as mapping shortcut). Extended: P-11, P-01, P-19, P-06, P-15.

**Pitfalls to avoid:** kept: a non-idempotent push (NEW: the cause, no element-level external IDs); payoff going to someone else; visual-only checks. NEW: file-scoped export IDs that make every re-import a fork; derived mappings that forget their rule; handing source-of-truth status to the LMS after the first build.

**Feature scope candidates:** the seven original rows stand (live syllabus, v1; placeholder objectives, v1; renamable labels, v1, noting Coursetune's are a pick-list; regroup by goal or unit, Later; program recurrence view, Later; LMS push by stable ID, Open; LMS course import, Open). NEW:

| Feature | Tier lean | Why |
|---|---|---|
| Delivery variants over a locked objective nucleus (sequence and activities per variant) | Later, designed for in v1 | One design, many modalities and sections, alignment intact |
| Outcome crosswalks that create mappings, each recording its crosswalk | Later | Accreditation users map to several frameworks at once |
| Shared units whose alignment to host-context outcomes is stored per placement | Later | Program reuse without copying |

**ADR candidates:** the four original rows stand (cardinality as schema or Lint, now known to be UI conventions in Coursetune; levels above the course; provisional status; curriculum-map import adapter, now specifiable from the v1.05/v1.18B fields). NEW:

| Topic | Armature or tool | Why |
|---|---|---|
| Variant scope: which records and relations are invariant across variants | Armature | Coursetune fixes objectives and mappings, varies sequence and activities; refines Variant records |
| Derived-relation provenance: relations made by a rule record it; rule edits propagate or flag | Armature | Cascade origin is lost in export |

**Open questions:** new evidence for the shared-layer question (Variations add a delivery axis with a locked design core), for "levels above the course" (cascades; mapping inheritance by outcome-set level) and for "where is problem 10 solved?" (Catalyst moves the source to the LMS after the push). Earlier evidence items stand.

## 13. Gaps
- No hands-on access or sample export; the JSON docs are undated and the current emitted version is unknown.
- The database may differ from the export; storage of variations, archives, suggestions and cascades is inferred from help text.
- Undocumented: re-push and re-import matching, cascade-edit retroactivity, the API's course endpoint.
- Unknown: Catalyst launch date and price, CoursePlan status, customers after 2021, when the web presence changed. AI absence is inferred from silence.

## 14. Sources
Original sources, accessed 2026-11-20:
- [Coursetune help: What, When, Why, How](https://coursetune.zendesk.com/hc/en-us/articles/360041311474)
- [Coursetune help: Importing alignment](https://coursetune.zendesk.com/hc/en-us/articles/4404805713175-Seeing-the-Connection-Importing-Alignment-in-Coursetune)
- [Coursetune help: Catalyst FAQ](https://coursetune.zendesk.com/hc/en-us/articles/14197769194391) (re-opened 2026-11-27)
- [Coursetune help: Integrate with Canvas](https://coursetune.zendesk.com/hc/en-us/articles/360013467994-How-do-I-integrate-Coursetune-with-Canvas) (re-opened 2026-11-27)
- [Coursetune help: Canvas LTI 1.3](https://coursetune.zendesk.com/hc/en-us/articles/19964088243863)
- [Coursetune help: Push to Canvas](https://coursetune.zendesk.com/hc/en-us/articles/360013351553-) (re-opened 2026-11-27)
- [Coursetune help: Import from Canvas](https://coursetune.zendesk.com/hc/en-us/articles/29000330504343) (re-opened 2026-11-27)
- [Coursetune help: Export data](https://coursetune.zendesk.com/hc/en-us/articles/360004529114/) (re-opened 2026-11-27)
- [Coursetune help: Admin Guide for Higher Education](https://coursetune.zendesk.com/hc/en-us/articles/4417230453527-Admin-Guide-for-Higher-Education)
- [Coursetune help: Viewer orientation and reports](https://coursetune.zendesk.com/hc/en-us/articles/4410724384023)
- [Coursetune help: Syllabus Report](https://coursetune.zendesk.com/hc/en-us/articles/360036768273-How-do-I-use-the-Syllabus-Report)
- [US Patent 10,379,705](https://uspto.report/patent/grant/10379705) (re-opened 2026-11-27)
- [Risepoint: The Patented Power of Coursetune](https://faculty.risepoint.com/?p=4977293)
- [Risepoint: Coursetune Catalyst](https://faculty.risepoint.com/?p=4977285) (re-opened 2026-11-27)
- [Risepoint: Closer Look at Coursetune and Catalyst](https://faculty.risepoint.com/?p=4977578)
- [Risepoint: Duplicate learning objectives](https://faculty.risepoint.com/?p=4978123)
- [Risepoint faculty site: EdTech category](https://faculty.risepoint.com/category/edtech)
- [Risepoint: How Risepoint leverages AI (Jan 2026)](https://risepoint.com/insights/how-risepoint-leverages-ai-to-improve-the-student-experience/)
- [Wikipedia: Risepoint](https://en.wikipedia.org/wiki/Risepoint)
- [EdSurge (2018): Startup aims to help colleges tune curriculums](https://www.edsurge.com/news/2018-05-08-startup-aims-to-help-colleges-tune-their-curriculums)
- [EdSurge (2021): Is curriculum mapping becoming a priority?](https://www.edsurge.com/news/2021-09-02-is-curriculum-mapping-becoming-a-priority-for-online-college-programs)
- [Campus Technology (2020): Planning software helps instructors visualize courses](https://campustechnology.com/Articles/2020/07/09/Planning-Software-Helps-Instructors-Visualize-Courses.aspx)
- [Canvas Community: CourseTune partner listing (2021)](https://community.canvaslms.com/t5/Partner-Listings/Partner-Listing-CourseTune/ta-p/445945)
- [Texas State: Coursetune Catalyst service](https://services.txst.edu/TDClient/39/ITAC/Requests/ServiceDet?ID=403) (re-opened 2026-11-27 via the Service/403 URL)
- [Fort Hays State: Course development process (2025)](https://tigerlearn.fhsu.edu/instructional-design-course-development-process-4-topics)
- [Coursetune overview session (Aug 2023)](https://teaching.missouri.edu/events/2023-08-02-coursetune-overview)

New sources, accessed 2026-11-27:
- [JSON Coursetune v1.18B Documentation (Google Doc)](https://docs.google.com/document/d/1q6xoNcH73Py3-bcMat3J1Ry4MiCTBkowwXgOcmSuuTU/export?format=pdf)
- [JSON Coursetune v1.05 Documentation (Google Doc)](https://docs.google.com/document/d/11her5cXFME39CKPHs8pg-BUDim2wSXlPg0AT01cL4pc/export?format=pdf)
- [Coursetune help: Importing Data section](https://coursetune.zendesk.com/hc/en-us/sections/360000247694-Importing-Data)
- [Coursetune help: How do I import a course?](https://coursetune.zendesk.com/hc/en-us/articles/360013661214-How-do-I-import-a-course-)
- [Coursetune help: How do I use APIs?](https://coursetune.zendesk.com/hc/en-us/articles/360013580593-How-do-I-use-APIs-in-Coursetune)
- [Coursetune help: Generate an API request string](https://coursetune.zendesk.com/hc/en-us/articles/360057727954-How-do-I-generate-an-API-request-string-in-Coursetune)
- [Coursetune help: Glossary: Course Nucleus](https://coursetune.zendesk.com/hc/en-us/articles/1500004366002-Glossary-Course-Nucleus)
- [Coursetune help: Edit a Base Variation](https://coursetune.zendesk.com/hc/en-us/articles/1500004074382-How-do-I-edit-a-Base-Variation)
- [Coursetune help: Edit a course variation](https://coursetune.zendesk.com/hc/en-us/articles/1500004789422-How-do-I-edit-a-course-level-4-object-variation)
- [Coursetune help: Turn on Variations](https://coursetune.zendesk.com/hc/en-us/articles/1500004565061-How-do-I-turn-on-the-Variations-feature)
- [Coursetune help: Turn off Variations](https://coursetune.zendesk.com/hc/en-us/articles/1500004784842-How-do-I-turn-off-the-Variations-feature)
- [Coursetune help: Course Variations](https://coursetune.zendesk.com/hc/en-us/articles/1500003979362)
- [Coursetune help: Variations overview](https://coursetune.zendesk.com/hc/en-us/articles/1500003957021)
- [Coursetune help: Base Variation](https://coursetune.zendesk.com/hc/en-us/articles/1500004926402)
- [Coursetune help: Shared courses (source and proxy)](https://coursetune.zendesk.com/hc/en-us/articles/360042876114)
- [Coursetune help: Shared courses and Variations](https://coursetune.zendesk.com/hc/en-us/articles/115004012874)
- [Coursetune help: Create an archived course](https://coursetune.zendesk.com/hc/en-us/articles/360059557913-How-do-I-create-an-archived-course-level-4-object)
- [Coursetune help: Who can edit archived courses](https://coursetune.zendesk.com/hc/en-us/articles/1500005693822-Who-can-edit-Archived-Courses-level-4-objects)
- [Coursetune help: Faculty User Guide: Continuous Improvement](https://coursetune.zendesk.com/hc/en-us/articles/14940646907031-Faculty-User-Guide-Using-Coursetune-for-Continuous-Improvement)
- [Coursetune help: Faculty Guide to Editing](https://coursetune.zendesk.com/hc/en-us/articles/4410797602583)
- [Coursetune help: Outcome scales](https://coursetune.zendesk.com/hc/en-us/articles/115001588754)
- [Coursetune help: Outcome sets in the Mappings panel](https://coursetune.zendesk.com/hc/en-us/articles/360000743313)
- [Coursetune help: Program Mappings Report](https://coursetune.zendesk.com/hc/en-us/articles/360061289774-How-do-I-use-the-Program-Level-3-Mappings-Report)
- [Coursetune help: Mapping Cascades (mapping to a cascade)](https://coursetune.zendesk.com/hc/en-us/articles/10123204449303)
- [Coursetune help: Edit a Mapping Cascade](https://coursetune.zendesk.com/hc/en-us/articles/10123193299223)
- [Coursetune help: Turn on a mapping cascade](https://coursetune.zendesk.com/hc/en-us/articles/7945956005143)
- [Coursetune help: Anchors and connections](https://coursetune.zendesk.com/hc/en-us/articles/10123115878551)
- [Coursetune help: Guided Course](https://coursetune.zendesk.com/hc/en-us/articles/360052320873)
- [Coursetune help: Moodle Graph Tool](https://coursetune.zendesk.com/hc/en-us/articles/360031834393-How-do-I-integrate-the-Coursetune-Graph-Tool-with-Moodle)
- [Coursetune help center home](https://coursetune.zendesk.com/hc/en-us)
- [Coursetune help: Resources for Getting Started](https://coursetune.zendesk.com/hc/en-us/categories/4414052406935-Resources-for-Getting-Started)
- [Risepoint: Intentional Course and Program Design with Coursetune](https://faculty.risepoint.com/?p=4977904)
- [Risepoint: Academic Services and Products](https://faculty.risepoint.com/?p=4978027)
- [Risepoint: How Curriculum Mapping Improves Higher Education Learning](https://faculty.risepoint.com/?p=4978121)
- [Risepoint Faculty Center: AI tag, page 2](https://faculty.risepoint.com/tag/ai/page/2)
- [Risepoint webinar: Working with AI, drafting course content (Jan 2025)](https://faculty.risepoint.com/webinars/working-with-ai-drafting-course-content/)
- [Campus Technology (2021): Academic Partnerships acquires curriculum mapping software](https://campustechnology.com/articles/2021/09/13/academic-partnerships-acquires-curriculum-mapping-software.aspx?m=1&p=1)
- [PR Newswire: 2025 Risepoint Impact Report (Feb 2026)](https://www.prnewswire.com/news-releases/2025-risepoint-impact-report-shows-strong-student-outcomes-and-community-impact-across-university-partnerships-302679971.html)
- [On EdTech: Risepoint acquires Keypath's North American business (Aug 2026)](https://onedtech.philhillaa.com/p/risepoint-acquires-keypaths-north-american-business)
- [SREB webinar: Coursetune at Georgia State (May 2018)](https://sreb.org/webinar/coursetune)
- [Fort Hays State: Using CourseTune for course and program development (Aug 2021)](https://tigerlearn.fhsu.edu/aiovg_videos/using-coursetune-for-course-and-program-development)
- [IxDF jobs: Instructional Designer, Partner-Specific](https://ixdf.org/jobs/instructional-designer-partner-specific-remote) (no Coursetune mention; opened in error)

Failed fetches (2026-11-27): www.coursetune.com (client error); app.coursetune.com (server error; coursetune.com redirects there); app.dealroom.co/companies/coursetune (robots disallowed).
