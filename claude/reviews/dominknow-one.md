Snapshot as of 2026-11-26. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#0c34653e-a932

# Review: dominKnow ONE

dominKnow | ONE, dominKnow Inc. · as of 2026-11-26 (backfilled to v2 from the Nov 18 digest review; no earlier snapshot) · Reviewer: Claude · Depth: Full · Tool type: 2. Structured single-source and content management · Basis: desk research; hands-on no; Amos's notes no · Sources opened: 16 on Nov 26 plus 11 on Nov 18 · Evidence tier: C → A (several Nov 26 pages are collection listings; the data model is still inferred)

**Expected idea:** the closest existing "describe once" tool (queue "Why review it"; no Expected idea entry) · **Held?** partly: it describes once by reference (linked learning objects, shared profiles, themes), never by rule · **Matches queue description?** yes

## 1. What's different here

- **The objective is the unit of content, and the runtime reads it.** A learning object (LO) is a reusable bundle whose required title is its objective, plus pages, optional practice and its own test-question bank; the vendor advises one objective per LO ([reuse article](https://dominknow.com/blog/6-1-2-types-of-elearning-content-you-can-reuse-in-dominknow-one)). Tests draw from each LO's bank, and a final test can draw from every pool ([quiz sample](https://community.dominknow.com/showArticle/Sample--Quizzes---Final-Test-b615367f)). Since 7.3 (Oct 2019), "Objectives" can be set as LO metadata tracked through xAPI, and a publishing-profile setting lets learners who completed an objective skip it, across all projects or within one ([7.3 highlights](https://community.dominknow.com/showArticle/Fall-2019--7-3--Feature-Release-Highlights-706ba14f)). No reviewed tool makes the objective the container that carries its own evidence and drives exemption. **New (P-56).** Limits: the vendor itself says an LO "might not always be equivalent to a Learning Objective" ([LO introduction](https://community.dominknow.com/showArticle/Learning-Objects---an-Introduction-f4ae731e)); whether the objective is a record or a string is undocumented; no per-objective report or coverage check was found.
- **Linked reuse with a severable instance and an edit warning.** Editing a reused LO updates every instance; questions travel with it; one instance can be "severed." Since 7.4 (Jun 2021), editing a shared LO warns that changes reach every sharing project ([7.4 release](https://community.dominknow.com/showArticle/dominKnow---ONE-Summer-2021-Feature-Release-1c77cd3e)). Media show where they are used; glossary terms and citations carry usage counts and admin reports. Claro layers and Flow sections are "a static 'copy' function." **Extends P-01** (sever and a warning, instead of field-level override and preview) and **Confirms P-03**.
- **All languages in one package, without a stale flag.** One project holds every language and publishes one package; the learner's browser language selects, or the learner picks ([single-project translation](https://community.dominknow.com/showArticle/Working-with-Translations-in-a-Single--Multiple-language-Project-5ad5ca36)). Text goes out as Excel, XML or XLIFF 1.1/1.2/2.1. No source-change flag was found; new content and renamed page, LO or module names need a fresh export. The AI Translator (Mar 2026) adds a terminology CSV and locks the project in Pending Translation while text is out ([AI Translator](https://community.dominknow.com/showArticle/Working-with-the-AI-Translator-feature-service-5f8e25a1)). **Extends P-04** (locale only, no change signal; contrast Storyline's "source language changes found" and Oppia's needs-update flag).
- **Instructive failure: differentiation without distribution.** Single-sourcing, multilingual projects and co-authoring for years, yet 38 G2 reviews (4.1/5), about two months to implement, and a steep learning curve as the top complaint ([G2](https://g2.com/products/dominknow-one/reviews?page=3)). Reuse pays only if someone structures content into LOs up front, and the payoff lands on the organization. **Confirms** the queue's "distribution, not differentiation" reading and R-09's lesson.

*If dominKnow disappeared,* the lost idea would be the objective-titled unit that carries its own question bank and lets a learner skip what they have already mastered.

## 2. Snapshot

dominKnow ONE is a browser-based authoring tool inside a learning content management system, from a small Canadian company founded in 1997. It sells to enterprise, government and regulated L&D teams with high, multilingual volume, in the LCMS niche beside Xyleme.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Reuse by reference with "where used" | Present | LOs, publishing profiles, HTML widgets linked; where-used on media; no LO usage count found |
| Several outputs from one source | Present | SCORM 1.2/2004, AICC, xAPI, cmi5, web, print and Word |
| Style separate from content | Present | Themes with CSS; shared master pages (Winter 2025) |
| Lifecycle or review states; per-item history | Partial | Element-level review comments; version history listed on the pricing page (Nov 18), but docs show only a History item (7.4) and a "Page Versions" article title |
| Translation through XLIFF or layers | Present | Multilingual project; XLIFF 1.1/1.2/2.1 |

Beyond the baseline: objective metadata read by the runtime (section 1); full-site search across projects (7.4). "Usually missing": design context **partial**; term values bound to presentation **unverified**; approachable onboarding **missing**. Type 2 has no review lens.

## 4. Facts

- **Maturity:** LCMS since 2002; Claro (2011); ONE merged Claro, Flow and Capture (2018); 7.3 (Oct 2019); 7.4 (Jun 2021); 7.4.6 (Nov 2025); AI Translator (Mar 2026). About 25–40 staff (estimates). Geoff Surkamer became CEO in Jan 2026.
- **Deployment:** cloud SaaS; on-premise and air-gapped for Enterprise; browser-only.
- **Pricing (2026-11-26):** per author, learners free. G2 lists Business at $2,000 per user per year (vendor-provided) and a 14-day trial; other tiers quote-only.
- **Source format:** closed; a shareable link imports a *copy* into another dominKnow site, with no cross-site linking.

## 5. Data model

No schema, API or export file was available. Structure comes from vendor and community documentation; relations are **documented** where marked, otherwise **inferred**.

```
Site
 ├─ Theme, MasterPage (shared, Winter 2025)              -- documented
 ├─ MediaAsset {file, description→alt, whereUsed}        -- documented
 ├─ GlossaryTerm, Citation {usageCount}                  -- documented
 ├─ PublishingProfile {objective-exemption scope: all projects | this project} -- documented (7.3)
 ├─ Variable                                             -- scope undocumented (global per Nov 18 excerpt)
 └─ Project {languages[], mode per LO: Claro | Flow}
     └─ Module                                           -- documented; menu level, module-level tests
         └─ LearningObject {title/objective (required), objectives metadata → xAPI} -- documented
             ├─ Page[] → Element[] {languageTargets}     -- documented
             ├─ PracticeQuestion[]                       -- documented
             └─ QuestionBank → TestQuestion[] {weight=10} -- documented
     Test {scope: LO | module | course; draw n per bank; pre-test reuses banks} -- documented
LO in another project: shared link (edit warns) | severed copy  -- documented
Claro layer, Flow section: copy only                    -- documented
Translation: text per element per language, same project; export XML | Excel | XLIFF -- documented
```

- **Enables:** one LO edit reaches every sharing project; the objective travels with its pages and items; a learner's completed objectives can exempt them across projects (via xAPI).
- **Prevents:** objectives can't be shared between LOs, mapped to a framework, or counted for coverage in anything documented; sever is all-or-nothing.
- **Identity:** LOs and assets need stable internal IDs for linking, usage and xAPI objective tracking (inferred). The ID format in xAPI statements is unknown.
- **Versioning:** undocumented beyond a History item; whether learner records pin a revision is unknown.
- **Variants:** languages inside the project; brands through themes; audiences through publishing targets (Nov 18). Three mechanisms, not one layer.
- **Where design context could attach:** the LO's objective metadata. Making it a reference to an Armature objective would add identity without changing authoring.

## 6. How it works

- **Authoring model:** Claro (fixed), Flow (responsive) and Capture (simulation) in one project; direct manipulation; Flow gained a Design Assistant and drag-and-drop reordering in 7.4.6 ([release](https://trainingindustry.com/press-release/content-development/dominknow-announces-major-2025-update-new-features-boost-elearning-design-speed-and-accessibility/)).
- **Design context:** objective titles and xAPI objective metadata on LOs; banks, pre-tests and test-out scoped by LO, module or course. The vendor blog's "identify weak objectives" is an outcome claim, not a documented report ([assessment blog](https://dominknow.com/blog/how-to-optimize-your-learning-with-a-smarter-approach-to-assessments)).
- **Collaboration and review:** real-time co-authoring in one site; roles; element-level comments; reviewers without author seats (2019–20 sources).
- **QA and checks:** Accessibility tab and Publishing Checklist (7.3); ARIA and keyboard work (7.4.6). No item, logic or alignment checks found.
- **Output:** all major standards; cmi5 added for Convey (7.4). Convey's live-update behaviour was not found in documents opened.
- **AI:** AI Translator, opt-in, "off by default in client sites," per-language AI or manual, terminology CSV. Vendor figures conflict: "over 125 languages" vs "up to 75," and "a few minutes" vs "same day."

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Shared LOs update everywhere, with an edit warning; sever per instance; layers and sections copy |
| Updating a delivered course | Convey hosting claimed (Nov 18); update and progress behaviour undocumented |
| Localization and variants | One multilingual project; XLIFF/Excel/XML; no stale flag; renames need re-export |
| Identity of items and records | Internal only; objectives tracked through xAPI |
| How AI writes reach content | Translations return as imported XLIFF; project locked meanwhile |
| How review binds to content | Comments on live source elements; no revision binding found |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed: project → module → LO | Reusable, objective-scoped units | Up-front planning; rigid containers | LO intro; G2 |
| Author | Designer in an L&D team | Governance | Steep learning curve; ~2 months to implement | G2 |
| Reuse | Link with sever, plus copy | Safe escape hatch, edit warning | Authors must know which things update | Reuse article; 7.4 |
| Change | One-off edits to shared objects | Simple model | No rules; renames force re-translation export | Translation article |
| Source | Hosted, closed | Co-authoring, no files | Lock-in; cross-site only by copy | LO intro |
| Design context | Objective as container, read at runtime | Exemption and per-objective banks | No coverage, rationale or framework links | 7.3 highlights |
| Localization | All languages in one package | One publish, learner chooses | No change signal; lock during AI translation | Translation articles |
| AI role | Translates with a term list | Governance-first, opt-in | Narrow scope | AI Translator |

## 8. Reversals and removals

No major reversal found. Change history checked: 7.3 and 7.4 release highlights, the 7.4.6 and AI Translation press releases, and the Summer 2021 and Fall 2019 collection listings. Small removals in 7.4 (Jun 2021): the Notes tab left Project Properties, and the Animate tab became the FX tab; no reason given. Positioning shifts: a Solo tier (about $997) seen in older listings is gone, and published tiers became quote-only (undated, third-party). Claude's read: the core model (LOs with objectives, banks, multilingual projects) has been stable since at least 2019. Its additions (edit warnings in 7.4, language deletion in 7.4.4.7/7.4.5.2, a recycle bin in 7.4.5) patch the cost of shared, centralized content rather than change it.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1c | No CSS-like styling | Themes with CSS; shared master pages | Learning Guild 2022; Winter 2025 listing |
| 1f / 1g | Lock-in, cost | Closed; $2,000+ per author per year | G2 |
| 2 | No single editable format | One project holds languages and outputs (proprietary) | Translation article |
| 5 | Collaboration duplicates files | Solved inside the platform | Nov 18 sources |
| 8 | Objectives sit unused | Partly: objectives scope banks and exempt learners via xAPI | 7.3 highlights |

Nothing notable on: 1a, 1b, 1d, 1e, 3, 4, 6, 7, 9, 10.

## 10. Distribution and standing

- **Channel:** none distinctive; direct enterprise sales.
- **Why niche:** evidence: small staff; 38 G2 reviews; price above Articulate's personal plan; ease of use the lowest-rated category; Fosway/Elearnity's four reasons LCMSs lag. Hypotheses (Claude's): the organization gets the benefits while the designer pays; reuse must be planned before it pays; careers are tied to Articulate.

## 11. What users say

Praise: support (G2, though "inconsistent" in places), collaboration and review, xAPI setup, responsive plus fixed layouts. Complaints: learning curve, slow editing, unintuitive actions and assessments, wanting more assessment flexibility and better variable and media-library management (G2, 2025–26).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-56 new; extends P-01 and P-04; confirms P-03.
- **Pitfalls:** reuse as an up-front architecture decision; mixed link and copy semantics without a marker; translations with no stale signal; renames that force re-export.
- **Feature scope candidates** (carried from Nov 18): "where used" (v1); reviewer seats (v1); per-instance detach with an edit warning (v1); publishing profiles and targets (Later); bulk Rise conversion (Open). New: objective *references* on reusable units, readable by the runtime for exemption (Later, designed for in v1; from dominKnow ONE backfill).
- **ADR candidates:** reference semantics (linked, copied, detached; Nov 18); usage index computed on read (Nov 18). New: whether an objective can *contain* its content and evidence or only *link* to it, and whether learner exemption reads the objective ID (Armature; from dominKnow ONE backfill).
- **Open questions:** reuse by reference, rule or both; who creates shared values (Nov 18). New evidence for alignment: containment is the commercial precedent for "the objective organizes the content," but one objective per unit breaks when an item serves two.

## 13. Gaps

- Data model inferred from docs: an export, xAPI statement sample or trial would show objective identity and ID formats.
- Variable scope: the Nov 18 "site-wide global variables" claim came from a search excerpt; pages opened tonight don't define scope. Formatting is unknown.
- Convey live updates and learner-progress behaviour: not found in documents opened.
- Version history: listed on pricing (Nov 18) but not documented.
- Per-objective reporting: claimed in marketing, not documented.
- Several Nov 26 sources are listings (titles only), and the Nov 18 pages were not re-opened. No hands-on use; no Amos notes.

## 14. Sources

Opened 2026-11-26:
- [How to optimize your learning with a smarter approach to assessments](https://dominknow.com/blog/how-to-optimize-your-learning-with-a-smarter-approach-to-assessments) (vendor blog, Feb 2026)
- [Learning Objects – an introduction](https://community.dominknow.com/showArticle/Learning-Objects---an-Introduction-f4ae731e) (community, Nov 2025)
- [Assessment (Test) and Practice questions](https://community.dominknow.com/collection/Assessment--Test--and-Practice-questions-d2a2350b) (collection listing)
- [6½ types of eLearning content you can reuse](https://dominknow.com/blog/6-1-2-types-of-elearning-content-you-can-reuse-in-dominknow-one) (vendor, Nov 2022)
- [Working with translations in a single, multiple-language project](https://community.dominknow.com/showArticle/Working-with-Translations-in-a-Single--Multiple-language-Project-5ad5ca36) (community, Jun 2025)
- [Working with the AI Translator feature service](https://community.dominknow.com/showArticle/Working-with-the-AI-Translator-feature-service-5f8e25a1) (community, Mar 2026)
- [eLearning language management](https://dominknow.com/elearning-translation-and-localization) (vendor, 2026)
- [dominKnow announces major 2025 update](https://trainingindustry.com/press-release/content-development/dominknow-announces-major-2025-update-new-features-boost-elearning-design-speed-and-accessibility/) (Training Industry, Nov 2025)
- [dominKnow introduces AI translation](https://trainingindustry.com/press-release/artificial-intelligence/dominknow-introduces-ai-translation-to-accelerate-global-learning-and-employee-value/) (Training Industry, Mar 2026)
- [Summer 2021 (7.4) Feature Release](https://community.dominknow.com/collection/Summer-2021--7-4--Feature-Release-63c498e7) (listing)
- [Fall 2019 (7.3) Feature Release](https://community.dominknow.com/collection/Fall-2019--7-3--Feature-Release-e7c71101) (listing)
- [dominKnow ONE reviews, page 3](https://g2.com/products/dominknow-one/reviews?page=3) (G2, modified Nov 2026)
- [The fast guide to dominKnow translation (2026)](https://redokun.com/blog/dominknow-translation) (Redokun, competitor)
- [Sample: quizzes & final test](https://community.dominknow.com/showArticle/Sample--Quizzes---Final-Test-b615367f) (community, Feb 2022)
- [dominKnow ONE Summer 2021 feature release](https://community.dominknow.com/showArticle/dominKnow---ONE-Summer-2021-Feature-Release-1c77cd3e) (community, Jun 2021)
- [Fall 2019 (7.3) feature release highlights](https://community.dominknow.com/showArticle/Fall-2019--7-3--Feature-Release-Highlights-706ba14f) (community, Oct 2019)

Opened 2026-11-18 (not re-opened): [AI info](https://dominknow.com/official-ai-info), [pricing](https://dominknow.com/pricing), [LCMS](https://dominknow.com/lcms), [Rise conversion](https://dominknow.com/rise-content-conversion), [Learning Guild review](https://www.learningguild.com/articles/dominknow-one-streamlines-authoring-workflow) (Mar 2022), [G2 reviews](https://www.g2.com/products/dominknow-one/reviews), [Software Advice reviews](https://www.softwareadvice.com/lms/dominknow-profile/reviews/), [7.4.6 release](https://trainingindustry.com/?p=140049), [CEO appointment](https://builtin.com/articles/dominknow-appoints-geoff-surkamer-as-chief-executive-officer-20260115) (Built In), [Why aren't there more LCMS vendors?](https://www.fosway.com/?p=228) (Fosway/Elearnity).

Failed or excerpt-only: community articles on global variables and project export, the AI FAQ (Nov 18 excerpts); fork-level page fetches were blocked on Nov 26 and replaced by the main session's fetches above.
