Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#4c3be821-b939

# Review: Cognota

Cognota (Cognota Inc., Toronto) · as of 2026-11-29 (originally reviewed 2026-11-21; backfilled to v2 2026-11-29) · reviewer Claude · Full · tool type: 4. Design and mapping · basis: desk research, hands-on no, Amos's notes no · 71 sources opened (21 carried from the Nov 21 review, 50 new; 11 carried pages re-opened) · **evidence tier: A** (help center, changelog and release notes, plus independent BetaKit, Capterra, G2)

**Expected idea:** A LearnOps platform covering training intake, planning, capacity and storyboard design in one place: the upstream design-and-handoff workflow most authoring tools ignore, covering the storyboarding gap. · **Held?** Partly. Intake, planning and capacity hold; the storyboard half is being left behind (Design docs archived, "[Classic]" labels, absent from the Nov 2026 Next Gen launch). · **Matches queue description?** Partly: in Nov 2026 it is an operations platform with a legacy design module.

## 1. What's different here

1. **Objectives typed by evaluation level, on the program record (New, P-95).** Program Strategy, built with the ROI Institute (announced 28 Jul 2023; limited availability), gives each program a chain of objectives. Level 0 holds the business need and linked requests. Levels 1–4 (Reaction, Learning, Application, Impact) each hold objectives with a measurement scale, an evaluation plan and recorded results ("met"). Level 4 adds a benefits calculator; Level 5 sets a target ROI against costs (vendor help). No reviewed tool stores reaction, application and impact objectives as records beside learning objectives. The catch: they don't link to the Objective assets in a design or to any assessment (Claude's reading of the docs).
2. **Every hop from request to project to design copies (Extends P-16).** Since 18 Dec 2025, a new project copies description, business unit and priority from its request (release note); nothing says later edits flow through. The design was the original unit of work: Synapse renamed "Project" to "Design" on 19 Jan 2021 (changelog), then grew operations projects around it. Goal, project and design are joined by links and copies, never by a typed relation.
3. **A structured handoff that is still one-way (Confirms the type-4 "usually missing" live link).** Designs export as an XML zip (`course.xml` plus media named by asset title) and as JSON. A documented recipe imports the XML into Xyleme Studio (help, Jan 2026; first written about 2021), and the changelog improved XML "for XSLT customers" (20 Oct 2021). That corrects the Nov 21 reading that no authoring-tool path exists. But the import makes a new course, and edits need "Generate new file". The live link runs the other way: the SCORM 1.2 wrapper and share link open the latest published blueprint, so for simple courses the design *is* the course.
4. **AI access set as policy per team (Extends P-24, P-32).** Governance (11 Nov 2026) lets admins set once which teams may switch on Digital Teammates, what data each sees and what each may change; teammates only propose, and the audit log records actor, action, target and source. The launch release (3 Nov 2026) says Digital Teammates are "Coming Q1 2027".

**Most instructive failure:** the design tool didn't survive the rebuild (R-77, Extends R-07). *If Cognota disappeared,* evaluation-level objectives held as program records next to intake data would be lost.

## 2. Snapshot
Cognota is a cloud "operating system for workforce enablement" (intake, projects, capacity, governance, a contractor marketplace, AI agents) bought by enterprise L&D leaders (about 200 enterprises, ~40 staff; BetaKit, Jun 2026). Its roots, Synapse (2015–2022), were an instructional design tool.

## 3. Baseline check

Type 4, Design and mapping.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Objective or outcome hierarchy | Partial | Lesson/topic Objective assets and program objectives, unlinked |
| Mapping to outcome sets or frameworks | Missing | Bloom verb picker only; programs map to business priorities |
| Coverage or orphan view | Missing | |
| Export to documents or LMS push | Present | PDF, PPTX, SCORM 1.2, xAPI, XML, JSON, link |
| *Usually missing:* live link from design to built content | Missing (one-way) | XML into Xyleme is a copy; the blueprint itself can be the course |
| *Usually missing:* rationale, typed evidence | Missing | Requirement cards hold free context |
| *Usually missing:* checks that block | Missing | Section locks are manual |
| *Usually missing:* payoff for the data-entry person | Partial | Requirement and design entries render straight into the blueprint, preview and SCORM |

**Beyond the baseline:** intake scoring; capacity planning; evaluation-level objectives (P-95); per-team AI policy. No review lens exists for type 4.

## 4. Facts
- **Vendor:** founded 2016 (BetaKit); Synapse launched 2015 "mainly for instructional designers" (vendor); renamed Cognota 27 Apr 2022; new CPTO and CRO 28 Aug 2026.
- **Funding:** about $11M by Sep 2023 (BetaKit) plus a $5.75M Series B (closed Jan, announced 10 Mar 2026): about $17M.
- **Pricing (29 Nov 2026):** quote-based; a $10K 60-day pilot; credits pay for agents and marketplace hours. A $25,000/yr floor, transcribed 9 Oct 2026 (APIs.io), is no longer shown. G2's $1,499/yr is stale.
- **Products:** Cognota Classic (app.cognota.com), Cognota Next Gen (my.cognota.com), Assist Marketplace (app.learnexus.com) (help, Nov 2026). The help centre now requires sign-in.
- **Signals:** Cornerstone resale agreement (2 Mar 2026; no integration described); Fosway 9-Grid 2026; Brandon Hall Gold 2025.
- **Output and source:** SCORM 1.2 wrapper, xAPI start and completion (2018), PDF, PPTX, XML, JSON. Closed source; XML schema undocumented. API, webhooks and MCP are marketed with no public reference.

## 5. Data model

No public schema, API reference or export sample. The model comes from help articles, release notes and the 2021 changelog.

```
Account → Classic workspace | Next Gen workspace                          [documented: sign-in article]
User: Learning Team (licensed) | Business user (free requester)          [documented: Apr 2026 note; pricing]
RequestForm {pages, 13 field types, conditional logic,
             internal-only fields, Approval page → approvers}             [documented: Jun, Aug 2026 notes]
Request {title, description, requesters, business unit, owners, reviewers,
         business reviewers, internal priority, status,
         approval record = current decision only}                         [documented]
  business goal, sponsor; score {alignment, impact, risk, capacity}       [vendor marketing]
Project {description, business unit, priority  ← copied from Request;
         privacy = Private; tasks, bundles with dependencies, hours}      [documented: Dec 2025, May 2026]
Program {Level 0: business need, linked Requests;
         Objective* per level {Reaction | Learning | Application | Impact}
           {met?, measurement scale, evaluation plan, results};
         L4 benefits {unit, value, monthly change}; L5 {target ROI %, costs}}  [documented; field names unknown]
Design  (Classic; called "Project" until 19 Jan 2021)                    [documented: changelog]
  ← Template {branding, hierarchy labels, visible tabs, default cards with
              help {title, summary, example}, placeholder lessons/topics}  [documented; propagation unknown]
  Course {title, description, audience, design owner, status, due date}
  RequirementCard* {type radio|checkbox|range|url|text|number|date|
                    dropdown|file; question; options}
     defaults: Overview, Performance Goal, Audience, Delivery Method(s)   [documented]
  locks {Requirements, Design}                                             [documented]
  Lesson* (ordered) → Topic* (ordered)
    Asset* (ordered) {Objective (Bloom verb + sentence) | Editor | Attachment |
                      Embed | Knowledge Check | Assessment (9 item types)} [documented]
  comments, action items {assignee, due} on elements                      [documented]
  Publication {link off|public|private; SCORM 1.2 → latest published;
               xAPI; PDF; PPTX; XML zip {course.xml, media by asset title}; JSON}  [documented; schema unknown]
AuditLog (Next Gen) {timestamp, actor person|teammate, action, target,
                     source, status change, comment}                      [vendor marketing]
AIPolicy {teams allowed, data scope, write scope, approver}               [vendor marketing]
```

- **Relations:** objectives align by position, with the assets that follow them. Requirement cards, Objective assets and Program Strategy objectives are three unlinked places for intent (Claude's inference).
- **Identity:** no IDs documented. XML media are named by asset title, so renames may break round trips (inferred).
- **Versioning:** publish and "update" only; SCORM launches the latest published version; no design history documented; the Classic approval record keeps only the current decision.
- **Variants:** none. The interface is "simple English"; help suggests the Google Translate extension (Jan 2026).
- **Design context hooks:** the Performance Goal card, Objective assets and program objectives. A typed link from program objectives to Objective assets is the obvious missing hook.

## 6. How it works
- **Authoring:** a template-driven outline editor; templates preset context fields (with help text and an example per card), labels, placeholders and branding.
- **Design context:** a Bloom verb picker drafts objective sentences; nothing reads them.
- **Collaboration and handoff:** comments and action items; the owner locks Requirements, then Design, to mark the next workflow step (Extends P-57).
- **QA:** none for content; operations get risk flags.
- **AI:** six proposal-only Digital Teammates plus a Reporting Teammate "coming Q1". None designs or writes learning content; an "AI App Builder" is "Coming FY27".

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copy (templates, assets, request to project) |
| Updating a delivered course | "Update" pushes to link and SCORM wrapper |
| Localization and variants | None |
| Identity of items and records | Undocumented; media keyed by title |
| How AI writes reach content | Logged proposals; never to designs |
| How review or sign-off binds to content | Owner section locks; approval keeps current decision only |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Scope | Platform, leaving design | Budget holder's problem | Designer value shed | Next Gen release |
| Author | Ops leader over designer | Licences fit buyers | Design record unfunded | Pricing; R-07 |
| Structure | Template admin imposes fields | Consistency | Meaning stays free text | Template help |
| Design context | Three unlinked places | Need and evaluation plan exist | No computable alignment | Program Strategy |
| Handoff | Copy at every hop | Simple | The "why" stops at boundaries | Dec 2025 note |
| Delivery | Live link to latest blueprint | No re-upload | No version pinning | Export help |
| AI role | Proposes, by team policy | Governed adoption | Not GA; no design help | Governance |

## 8. Reversals and removals

Checked: the Synapse 2021 product changelog, help-centre release notes (Dec 2025–Aug 2026), the Synapse Learning Centre archive, Learning News 2026 stories and press releases (2022–2026).

- **R-07 (dated more precisely).** Operations grew inside Synapse first: planning cards (Feb–Mar 2021), intake form routing (14 Jun 2021), capacity planning (26 Aug 2021) (changelog). The rename (27 Apr 2022) came with a large feature update. Stated reasons: Synapse began for instructional designers but now served "the whole learning team", and the name collided with other products. A former VP Product (Mar 2021–May 2024) calls it a shift from "SMB point solution to enterprise suite" (profile).
- **R-77 · Design not carried into the next-generation platform.** On 19–20 Jan 2026 the Design articles were re-published in a "Synapse Learning Centre" of "archived help articles and documentation from Synapse, Cognota's former platform". In Nov 2026 the remaining Design articles carry "[Classic]". The Next Gen launch (3 Nov 2026), pricing and platform pages list Workflow, Governance, Marketplace and Digital Teammates, not Design; "Storyboard" survives only as an example task. No reason stated. Whether Next Gen contains Design is unverified (help behind sign-in). Claude's read: the storyboard record was the first thing left in the legacy stack once the buyer became the ops leader.
- **R-78 · Objectives and assessments became positional assets (evidence thin).** The "June 2, 2021 Design Section Refresh" made Learning Objectives and Assessments "new asset types" placeable anywhere in a lesson or topic. The earlier form is undocumented. Stated reason: flexibility. Claude's read: placement freedom removed the last structural tie between objective and check (compare R-43, R-39).
- **Not reversals:** Performitiv (30 Oct 2024) added to the ROI Institute work; the pricing change; 2021 renames.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 2 | No single editable format | Simple courses: the blueprint is the course | Export help |
| 3, 8 | Alignment unseen; objectives unused | Three unlinked places; only the ROI calculator reads any | Program Strategy |
| 4 | Handoff isn't standard | XML to Xyleme; otherwise PPTX | Xyleme help |
| 6 | Review reverse-engineers design | Need and evaluation plan upstream; no design rationale | Program Strategy |
| 10 | Syllabus drifts | Every hop copies | Dec 2025 note |

Nothing notable on: 1a–1g (cost now quote-only), 5, 7, 9.

## 10. Distribution and standing
- **Channel:** different buyer (L&D, talent and HR leaders), resale through Cornerstone (Mar 2026), a marketplace bought in (Learnexus, Jun 2026). The Nov 21 hypothesis holds, now dated: the design tool found its market only by moving to the manager's problem, and the 2026 rebuild completed the move.

## 11. What users say
Capterra: 10 reviews, 5.0, none after 19 Jul 2022. G2: 10 reviews, 4.9, text behind login. Praise: intuitive interface, centralised requests, faster development from templates. Complaints: weak reporting, a design section limited to titles and tags, locked colours, price. No practitioner talk on the 2026 platform found.

## 12. Implications for SuperStructure (all Claude's leans)
- **Pattern cards:** new P-95; extends P-16, P-24, P-32, P-57, R-07; confirms P-37. Adds R-77, R-78.
- **Pitfalls:** objectives as positional blocks; copying intent across handoffs; a design record whose only payoff is a PDF once delivery moves elsewhere.
- **Feature scope candidates:**
    - Evaluation-level objectives (reaction, application, impact) as typed records linked to learning objectives and assessments · Later, designed for in v1 · buyers want the chain; the link to item-level objectives is what Cognota lacks.
    - Intake records imported into a need record by stable ID, as a reference, not a copy · Later · every Cognota hop copies.
- **ADR candidates:**
    - Evaluation level as a typed attribute of objectives, with plan and result fields · Armature · program and learning objectives in one graph.
    - Copy or link at lifecycle handoffs (need → project → design → build) · Armature · Cognota copies at each boundary.
- **Open questions (new evidence):**
    - *Own intake or integrate:* integration looks stronger now that Next Gen drops design, but Cognota's API and MCP have no public reference, so it would need a partnership.
    - *Test the competitive thesis:* the designer tool was archived as the "former platform" in 2026.
    - *AI and MCP writes as proposals:* per-team AI policy; agents not GA until Q1 2027.

## 13. Gaps
- No hands-on access; the help centre requires sign-in and Next Gen articles failed to load.
- Unverified: Design in Next Gen; API and MCP tools; XML and JSON schemas; Program Strategy fields; template propagation; which teammates are live; R-78's "before" state.
- An export file, an API key or a customer ID-team interview would settle the model and whether designers still use Design.

## 14. Sources

New, accessed 2026-11-29:
- [Sign in to access the Cognota Help Center (help)](https://help.cognota.com/en/articles/17644536-sign-in-to-access-the-help-center)
- [Synapse Learning Centre (help collection)](https://help.cognota.com/en/collections/17913523-synapse-learning-centre)
- [Synapse Instructional Design (help collection)](https://help.cognota.com/en/collections/18009613-synapse-instructional-design)
- [LEARN (help collection)](https://help.cognota.com/en/collections/3364723-learn)
- [[Classic] I want to create a design (help)](https://help.cognota.com/en/articles/6155730-i-want-to-build-learning-content)
- [[Synapse] Exporting your designs (help, 19 Jan 2026)](https://help.cognota.com/en/articles/13432427-synapse-exporting-your-designs)
- [[Synapse] Exporting and Importing in Xyleme (help, 19 Jan 2026)](https://help.cognota.com/en/articles/13432434-synapse-exporting-and-importing-in-xyleme)
- [[Synapse] Understanding your design structure (help, 19 Jan 2026)](https://help.cognota.com/en/articles/13432121-synapse-understanding-your-design-structure)
- [[Synapse] Requirement Cards (help, 19 Jan 2026)](https://help.cognota.com/en/articles/13432118-synapse-requirement-cards)
- [[Synapse] Leveraging Different Asset and Content Types (help, 20 Jan 2026)](https://help.cognota.com/en/articles/13440318-synapse-leveraging-different-asset-and-content-types)
- [[Synapse] Optimizing Your Templates (help, 20 Jan 2026)](https://help.cognota.com/en/articles/13440303-synapse-optimizing-your-templates)
- [[Synapse] How do you use the verb picker? (help, 19 Jan 2026)](https://help.cognota.com/en/articles/13432135-synapse-how-do-you-use-the-verb-picker)
- [[Synapse] Can you lock sections in a design? (help, 19 Jan 2026)](https://help.cognota.com/en/articles/13432149-synapse-can-you-lock-sections-in-a-design)
- [[Synapse] Is the app available in multiple languages? (help, 19 Jan 2026)](https://help.cognota.com/en/articles/13432141-synapse-is-the-app-available-in-multiple-languages)
- [Request to Project Auto-population (release note, 18 Dec 2025)](https://help.cognota.com/en/articles/13188230-request-to-project-auto-population-dec-18-2025)
- [Dynamic Forms (release note, 1 Jun 2026)](https://help.cognota.com/en/articles/15263617-dynamic-forms-june-1-2026)
- [Approval Workflows for Dynamic Requests (release note, 17 Aug 2026)](https://help.cognota.com/en/articles/16515480-approval-workflows-for-dynamic-requests-august-17-2026)
- [Configurations: Requests (help)](https://help.cognota.com/en/articles/14979906-configurations-requests)
- [Exporting Data (help)](https://help.cognota.com/en/articles/14049243-exporting-data)
- [Importing Data (help)](https://help.cognota.com/en/articles/6496333-importing-data)
- [Program Strategy (help)](https://help.cognota.com/en/articles/9191185-program-strategy)
- [Program Strategy [Limited Availability] (help)](https://help.cognota.com/en/articles/9016475-program-strategy-limited-availability)
- [Cognota Help Center (intercom mirror)](https://intercom.help/cognota/en/)
- [Synapse: 2021 Product Changelog](https://intercom.help/synapse/en/articles/5321563-2021-product-changelog)
- [Synapse: June 2, 2021 Design Section Refresh](https://intercom.help/synapse/en/articles/5297734-june-2-2021-design-section-refresh)
- [Synapse help: Instructional Design collection](https://intercom.help/synapse/en/collections/2067302-projects)
- [Synapse help: Export XML and SCORM files](https://intercom.help/synapse/using-synapse/export-xml-and-scorm-files)
- [Synapse help: Exporting and importing in Xyleme](https://intercom.help/synapse/en/articles/5272915-exporting-and-importing-in-xyleme)
- [Synapse help: Optimizing your learning objectives](https://intercom.help/synapse/en/articles/3281314-optimizing-your-learning-objectives)
- [Synapse help: What is the purpose of the Blueprint?](https://intercom.help/synapse/design-your-training/lifecycle-activities/what-is-the-purpose-of-the-blueprint)
- [Cognota FAQ (modified 1 Dec 2025)](https://cognota.com/?p=24306)
- [Cognota Governance (modified 11 Nov 2026)](https://cognota.com/platform/governance/)
- [Cognota platform overview (modified 17 Nov 2026)](https://cognota.com/platform-for-workforce-enablement-teams/)
- [Cognota Assist Marketplace (modified 11 Nov 2026)](https://cognota.com/platform/marketplace/)
- [We've Got a New Name! Synapse is Now Cognota (27 Apr 2022)](https://cognota.com/?p=23513)
- [Meet Cognota (27 Apr 2022)](https://cognota.com/?p=23456)
- [Creative Ways to Use Your Design Outputs (23 Feb 2022)](https://cognota.com/?p=21872)
- [Cognota Feature Update: xAPI (3 Jan 2018)](https://cognota.com/blog/cognota-feature-update-the-experience-api-xapi/)
- [Cognota Raises $5.75M Series B (10 Mar 2026)](https://cognota.com/blog/cognota-series-b-agentic-learning-operations/)
- [Cognota in the 2026 Fosway 9-Grid (26 Feb 2026)](https://cognota.com/?p=29961)
- [Cornerstone and Cognota expanded partnership (press release, 2 Mar 2026)](https://www.cornerstoneondemand.com/company/news-room/press-releases/cornerstone-and-cognota-announce-expanded-partnership-delivering-learnops-powered-ecosystem-for-learning-and-talent-teams/)
- [Learning News: Cognota stories 2026](https://learningnews.com/news/cognota/2026)
- [Learning News: Cognota expands into workforce enablement with next-generation platform (3 Nov 2026)](https://learningnews.com/news/cognota/2026/cognota-expands-into-workforce-enablement-with-next-generation-platform)
- [Learning News: Cognota appoints CRO and CPTO (28 Aug 2026)](https://learningnews.com/news/cognota/2026/cognota-appoints-beth-gantz-as-chief-revenue-officer-and-james-spere-as-chief-product-technology-off)
- [Training Industry: Cognota and ROI Institute collaborate (28 Jul 2023)](https://trainingindustry.com/press-release/measurement-and-analytics/cognota-and-roi-institute-collaborate-to-bring-new-learning-measurement-features-to-the-ld-industry/)
- [Training Industry: Cognota and Performitiv partnership (30 Oct 2024)](https://trainingindustry.com/press-release/measurement-and-analytics/cognota-and-performitiv-announce-strategic-partnership-to-revolutionize-learning-operations-and-program-measurement-in-one-unified-platform/)
- [DevLearn 2026 session EXPOA108 (4 Nov 2026)](https://devlearn.com/learning-technology-conference-overview/session-details/7a61f72d-3e02-4f8c-89af-e2b6f336f3a1/)
- [Brandon Hall: The Rise of LearnOps (6 Sep 2024)](https://brandonhall.com/the-rise-of-learnops-how-cognota-is-redefining-learning-development) (analyst; sponsorship undisclosed)
- [APIs.io: Cognota plans and pricing (transcribed 9 Oct 2026)](https://apis.io/plans/cognotalearnopssoftware/cognotalearnopssoftware-plans-pricing/) (independent)
- [CB Insights: Cognota](https://www.cbinsights.com/company/cognota) (independent)
- [Darren Card profile (torre.ai)](https://torre.ai/darrencard) (former VP Product; independent)

Re-opened and re-verified 2026-11-29 (first opened 2026-11-21): [Cognota home](https://cognota.com); [Cognota pricing](https://cognota.com/pricing/); [Cognota Workflow](https://cognota.com/platform/workflow/); [Cognota Digital Teammates](https://cognota.com/platform/ai-agents/); [Cognota LearnOps solution page](https://cognota.com/solutions/learning-operations-platform/); [Cognota help: Instructional Design](https://help.cognota.com/en/articles/12260213-instructional-design); [Cognota help centre home](https://help.cognota.com/en/); [BetaKit: Series A (27 Sep 2023)](https://betakit.com/cognota-closes-5-5-million-usd-series-a-to-make-corporate-learnops-a-thing/); [BetaKit: Learnexus acquisition (25 Jun 2026)](https://betakit.com/cognota-broadens-corporate-learning-platform-with-learnexus-acquisition/); [G2: Cognota reviews](https://www.g2.com/products/cognota/reviews); [Capterra: Cognota reviews](https://www.capterra.com/p/165902/Cognota/reviews/).

Carried from the Nov 21 review (accessed 2026-11-21): [Cognota help: Design templates](https://help.cognota.com/en/articles/6125126-design-templates); [Intake management](https://help.cognota.com/en/articles/11165337-intake-management); [Reviewing intake requests](https://help.cognota.com/en/articles/15118202-reviewing-intake-requests); [Intake planning worksheet](https://help.cognota.com/en/articles/7231892-intake-planning-worksheet); [4 Ready-to-Use eLearning Storyboard Templates](https://cognota.com/?p=22208); [How Generative AI Can Elevate L&D Workflows](https://cognota.com/?p=26862); [Learning News: Series B](https://learningnews.com/news/cognota/2026/cognota-raises-575m-series-b-to-lead-agentic-operations-for-enterprise-learning); [G2: Synapse reviews](https://www.g2.com/products/synapse-synapse/reviews); [Capterra Canada](https://www.capterra.ca/reviews/165902/cognota); [eLearning Industry directory](https://elearningindustry.com/directory/elearning-software/synapse-learning-design-system).

Failed: help.cognota.com sitemap (client error); Next Gen help articles 17301218, 17301219, 17301516 and Classic article 6770224 (client error, likely sign-in); Wayback Machine (blocked); getsynapse.com (302 redirect to cognota.com, recorded as evidence only).
