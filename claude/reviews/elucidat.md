Snapshot as of 2026-12-07. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#2d8a32c1-79fe

# Review: Elucidat (now "Create" by Confirm, formerly Learning Pool)

Elucidat Author and Elucidat Create, now marketed as "Create (formerly Elucidat)" by Confirm (Learning Pool until Aug 2026) · as of 2026-12-07 · reviewer Claude · Full · tool type: 1. Block/rapid authoring · basis: desk research, hands-on no, Amos's notes no · 58 pages opened (two vendor help centers, 7 API reference pages, 14 dated release notes and roundups, Confirm/Learning Pool announcements, G-Cloud 15 service definition; independent: G2 ×2, Capterra, Brandon Hall ×2, Training Industry; competitor: Easygenerator ×2, iSpring) · **evidence tier: A** (primary help, API reference and dated release notes, plus independent reviews and analyst pages)

**Expected idea:** Guided Authoring: L&D-built frameworks that SMEs fill in, plus live re-release without re-upload. · **Held?** Partly. Re-release holds, and underneath it sits a sharper idea than expected: the tool computes, from the kind of edit, whether a re-release can keep learner progress. "Guided Authoring" turned out to be a permission split (a Guided Author role that can't touch structure, configuration or releases) on templates that are copied, not linked; the marketing page for it now redirects to Confirm. · **Matches queue description?** Partly. The product is now two products (Author and Create), and "Create" is the simpler one.

## 1. What's different here

1. **A computed learner-impact class for every edit, exposed on the release. Extends P-37 (computed form), contrast P-42.** Elucidat Author publishes a catalogue of "bookmark-clearing" edits (adding, moving, duplicating or deleting pages, chapters or parts; changing page type, completion requirement, Rules, Achievements or Question Pools; applying a page lock; score weighting; menu visibility; adding or deleting Variations; Scoring & Completion settings; learner tracking options) and non-clearing ones (text, fonts and formatting, adding, resizing or removing media, links, changing answers to correct or incorrect, button style, Style changes, imported translations, time limits, uploading Resources) (Author help). The release API returns `cosmetic_rerelease_available` and, inside the nested `project` object, a `last_bookmark_clearing_edit` timestamp (API: Get Release Details, sample only; neither field is defined on the page). If every change since the last release is non-clearing, the author may "Re-release and retain bookmarking"; otherwise a re-release resets in-progress learners, who return to the first page with their score reset (re-release help; retain option needs a last release made after Apr 2022). Create's rule is stricter, not the same: "most of the changes you make to the content of your Project will update the save version", which blocks a partial re-release; only Brand Style updates, library-status changes and Variation content edits leave it available, and restoring an older save "will not re-enable" it (Create help). The class is computed, not declared, and is defined by what the runtime's bookmark state depends on rather than by container changes as in OLI Torus. Claude's inference: a computed change class is already in P-37 (Torus, Scenari); what is new here is a published edit-kind table that works as a contract between authoring and learner state, exposed in the API. Its limits are instructive (Claude's inference from the lists): appending one page resets every learner, while changing which answer is correct does not, so learners keep scores earned against the old answer key; the rule tracks the bookmark structure, not learning impact, and combines no learner status (contrast Rustici Engine).
2. **Parent and Variations: one structure, per-variant text, media and style, with scoped sync. Extends P-90, P-04, P-01, P-08.** A Parent Course owns structure and configuration; Variations may edit text, media, TTS, some layout presets and colour styling but may not add, delete or move components, pages or chapters, or change pass rates (Create help). Parent and Variations "share page IDs and part IDs", which is what translation import keys on (Author help). Parent edits never reach Variations automatically: a banner, a red dot and "Sync required" flag the family, and a sync has three scopes: auto-translate changes since last sync (keeps direct text and media edits in Variations), auto-translate the entire project (overwrites them), or "Don't translate changes now" (syncs all Parent changes except text). Structural changes always sync (Create help). Same-language Variations inherit text live (Author help), and "Manage in Variations" is a page-by-Variation inclusion matrix in the Parent: hide a page from some Variations and add a duplicated localized page only they see, for regional law or right-to-left layouts (Author help; display refined 24 Aug 2025). Claude's inference: one family mechanism covers translation and regional adaptation (P-04's locale plus local adaptation, not edition), with a coarse override record (text edits survive a "since last sync" run) and a family-level stale flag, not a per-segment one.
3. **Styles as live rules that reach delivered courses, with permanent per-part disconnect. Extends P-07; counter-evidence to the type-1 baseline.** In Author, editing a Style passes changes "simultaneously to all Projects that are using that Style"; a direct edit on a part overrides the Style, and "once a part's connection to the Style has been disconnected, there's no way to restore it" (Author help). Style changes are non-clearing edits, so a re-release carries a rebrand into live courses without resetting learners (item 1). Create keeps admin-only Brand Styles with a project-level colour palette for one-off changes, bulk apply from the project list (2026), and no transfer of styles between Author and Create (Create help; G2 Feb 2025).
4. **Guided authoring as a permission tier on copied templates. Extends P-78.** Author ships 14 default roles that split content from structure: Author (content, no Layout), Layout Designer (structure), Restricted Layout Designer (no Style or account-wide page-type edits), Guided Author ("novice authors": edit page content, upload assets, start from templates; no structural or configuration changes and no releases), Translator, Reviewer and others; Advanced User Management (Team and Enterprise, or Growth add-on) allows up to 30 custom roles (Author help). Templates are projects copied as a starting point, with guidance text "built into its components"; nothing documents a live link from template to project, and Elucidat's best-practice article recommends "a guidance document to accompany each Template" on likely edits (Author help). Learning Accelerator (Aug 2020) added recommended "blueprints" with storyboards and design advice (Brandon Hall, 2020). Claude's read: L&D configures form and permissions, not design intent; there is no objective or evidence field in a template.

**Most instructive failure: the SME edition was built as a second product.** Elucidat Create launched in Q1 2024 as a "rapid authoring experience" beside Author (2024 roundup). Styles don't transfer, Create→Author copies are "not designed to deliver a one-to-one replica" (competitor quoting vendor), Create relearned features Author had for years (re-release, Online Link and xAPI only on 26 Nov 2025), it has three fixed roles and no Guided Author, and after the Aug 2026 rebrand only Create is marketed while elucidat.com redirects to it. Calling this a failure is Claude's reading: Author's help center is still live and there is no deprecation notice or vendor statement on Author's future, so this is a **lineage note, not a reversal** (proposed as a reversal, demoted in verification).

*If Elucidat disappeared:* the clearest shipped example of a published edit-kind table that decides whether delivered learners keep their progress would be lost.

## 2. Snapshot

A cloud authoring platform for enterprise L&D teams producing courses at volume, especially multilingual ones, delivered by hosted SCORM wrapper or link with re-release. Learning Pool bought it on 23 Oct 2025; Learning Pool became Confirm on 10 Aug 2026, and Create now sits in Confirm's Frontline and Scale-up suites feeding its LMSs.

## 3. Baseline check

Type 1, Block/rapid authoring.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Block or page-template library with knowledge checks | Present | Pages → sections → parts; Learning Accelerator blueprints; Create Drag and Drop (Jan 2025), Hotspots (Nov 2025) |
| Theme plus brand kit | Present, **live** | Author Styles cascade to all projects (item 3) |
| SCORM, xAPI, link/embed | Present | SCORM 2004 3rd/4th out of beta 25 Apr 2025; Create gained Online Link and xAPI 26 Nov 2025 |
| AI draft, questions, translation | Present | AI Content Creation in Create (22 Apr 2026); DeepL "natural phrasing" (29 Jan 2026); AI question generation not verified |
| Languages as variants in one course | Present | Parent/Variations (item 2) |
| Update without re-upload | Present | Re-release, except Backup SCORM |
| Accessibility claim | Present | WCAG 2.2 AA updates (15 Jul 2026); Section 508 claim (G-Cloud 15) |
| *Split:* account-free review link with comments | Present | External collaborators take no seat; optional expiry; can't see others' comments |
| *Split:* version list with restore | Present (Create) | A version per save, kept 90 days, restore non-destructive; restore removed from Variations (Jun 2025) |
| *Split:* author-time checks | Partial | Styles wizard checks colour legibility; accessible page types flagged; no link, alignment or content checks found |
| *Split:* real-time co-editing | Unverified | Co-authoring praised on G2; concurrency undocumented |
| *Usually missing:* term values, persistent bulk rules | Missing | Translation glossary only (Q1 2024) |
| *Usually missing:* linked reuse with override | Partial | Within a Parent family and for Styles and assets; no cross-course content linking |
| *Usually missing:* objectives as records | Missing | "Learning objectives" is an AI-generation input only |
| *Usually missing:* open source export | Missing | Offboarding: SCORM "no longer editable outside the Elucidat platform" (G-Cloud 15) |
| *Usually missing:* triggers, variables, conditions | Partial | Rules show pages by score, completion, overall result or an answer; Achievements; no general variables found |
| *Usually missing:* course-wide find-and-replace | Missing (not found) | Account-wide asset replace with where-used in Create instead |

**Beyond the baseline:** the computed bookmark-clearing class (item 1); a page-by-Variation inclusion matrix (item 2); account-wide asset replacement with a where-used modal (Create; live courses update only on re-release); a 14-role permission model that separates content, layout, style and release. No type-1 lens exists; depth went to update semantics, variants and styles.

## 4. Facts

- **Vendor:** Elucidat Ltd, UK, now part of Confirm (Learning Pool, Marlin Equity portfolio). Acquired 23 Oct 2025 ("will continue to operate as a core product", deeper integration "already underway"); Learning Pool acquired Confirm (19 May 2026, eLearning Industry press release) and rebranded as Confirm on 10 Aug 2026, launching a "Workforce Enablement System" whose announcement doesn't name Elucidat (Training Industry).
- **Products:** Elucidat Author (advanced: Layout, branching, Rules, API, custom roles) and Elucidat Create (rapid; launched Q1 2024; Projects can move Create → Author, Q2 2024). Two help centers (support.elucidat.com, createsupport.elucidat.com).
- **Pricing:** quote only (Confirm page "Get pricing"; G2 perceived cost "`$$$$$`", 9% average discount). Tiers named in help: Growth, Team, Enterprise. Translation, SSO and consultancy are add-ons (G-Cloud 15, Jan 2026).
- **Hosting:** AWS, data centres in Dublin; ISO 27001, SOC 2 Type 2, RTO 4 h, RPO 24 h (G-Cloud 15).
- **Market signals (independent):** G2 Elucidat 4.4/5 (184); G2 "Create" 4.3/5 (185, updated 4 Nov 2026); Capterra UK 4.6/5 (28, newest visible 2021).
- **Output:** SCORM 1.2/2004 (2nd–4th), xAPI 1.0, Online Link (public or identified), Backup SCORM (self-contained, no re-release); XLIFF 1.2 and CSV translation files (JSON not confirmed on the translation-files page).
- **Source:** closed. API manages projects, releases, authors, account and four webhooks; no content endpoints.

## 5. Data model

Built from the Project API reference (v2), help articles and xAPI examples.

```
Account                                                              [API: Get/Update Account; documented]
  Style {theme, theme_skin_id, theme_version_number} ; Basic + 8 Advanced tabs
     → Projects using it (live); part override = permanent disconnect   [API fields; help]
  Asset library; Replace → every project using the asset (where-used modal in Create)   [help]
  Roles: 14 defaults (Author) | 30 custom (AUM) | 3 fixed (Create)   [help]
  Template = Project of type template; copied on use                  [help; "copied" inferred]
Project {project_code, name, created, language, type, theme, theme_version_number,
         scorm_mode, lrs_endpoint, learner_access any|identify, use_learner_service,
         name_in_release, project_description, edit_url}   [API: List Projects]
  last_bookmark_clearing_edit   [API: seen only nested in Get Release Details' project object]
  save versions: one per save, numbered, 90-day retention, non-destructive restore   [Create help]
  lock (admin; blocks Pages, Configure, Author, Layout; releases still allowed)   [help]
  Chapter (≤10 pages in Create) → Page {page type, completion requirement (open | open all parts |
        submit score | submit correct score), score weighting (default 50), Rules, Achievements,
        in menu, page lock, Manage-in-Variations inclusion}           [help]
    Section → Part {ID; question title + tags for xAPI}              [help; part IDs documented]
Parent Course → Variation {project_code, language} ; shares page and part IDs with Parent;
   last import date, method (CSV | XLIFF | Auto-Translate | manual), in-release flag, order;
   sync state: "Sync required" (family level)                         [API: List Project Variations; help]
Release {release_code, project{project_code, name, last_bookmark_clearing_edit}, version_number,
         release_mode online-public|online-private|scorm|offline-backup, release_type, status,
         description, cosmetic_rerelease_available, launch_url, created, modified,
         views, passes, fails}                                        [API: Get Release Details]
  re-release = Create Release with existing release_code             [API: Create Release]
Learner state: bookmark in a hosted micro-service (wrapper and link releases);
   suspend data only in Backup SCORM                                  [help]
xAPI statement: object = page activity; context.extensions
   {https://app.elucidat.com/xapi/title, https://app.elucidat.com/xapi/tags}   [help example, Apr 2025]
Webhooks: release_course | project_created | project_deleted | release_deleted   [API]
```

- **Identity:** opaque codes for projects and releases; page and part IDs shared across a Parent family, so translations survive in variants; xAPI objects identify pages, not questions (the title extension exists because of this). Whether part IDs survive duplication isn't documented.
- **Versioning:** per save (90 days) and per release (`version_number`; whether a re-release increments it is undocumented). Learner bookmarks live host-side and are discarded on a clearing re-release; no record carries a content revision.
- **Variants:** languages and regional page sets in one family; structure only in the Parent.
- **Design context:** none stored. Nearest hooks: AI generation fields (audience, objectives, competency level, length, description; persistence undocumented) and free xAPI tags per question ("competencies they assess").
- **Prevents:** content export or write via API; per-segment staleness in translations; restoring a broken Style link.

## 6. How it works

- **Authoring model:** Author and Layout modes (a persistent G2 complaint, 2023–2026); Create is a single simplified editor. Start from blank, a template, a Learning Accelerator blueprint (recommended by four questions), PowerPoint import, or AI from up to 10 PDFs.
- **Design context:** the AI flow asks for learning objectives and audience, proposes an outline of typed pages (introduce, explain, demonstrate, practice, summarise) and says output is "60–80% of the way there", leaving the author to "check the content against your learning objectives". Nothing reads objectives after generation (P-28).
- **Collaboration and review:** Author: send for review, comments, resolve, external collaborators. Create (2026): named reviews with due dates, comment visibility, per-reviewer submission with a 500-character summary, close to read-only. No approval state and no version binding in either.
- **QA and checks:** the clearing-edit rule is the only computed check; no content, link or alignment checks.
- **Output and interoperability:** see Facts; Backup SCORM is the only offline route and loses re-release.
- **AI features:** AI Content Creation (Create, 22 Apr 2026); Auto-Translate with glossary (Q1 2024), tone and brevity (Jul 2025), DeepL natural phrasing (29 Jan 2026); TTS; "Luci" support agent (Jul 2025). No AI editing changeset documented.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Styles and assets live across projects; Parent → Variations by manual sync; templates copied |
| Updating a delivered course (and learner progress) | Re-release; bookmarks kept only if no clearing edit since last release (computed) |
| Localization and variants | Parent family; shared page/part IDs; scoped sync; page inclusion matrix |
| Identity of items and records | Project/release codes; shared page and part IDs; xAPI keyed to page |
| How AI writes reach content | Generated project opens in the editor; translations written into Variations |
| How review or sign-off binds to content | Comments on the live project; no sign-off, no version pin |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed by a Layout Designer, filled by Authors or Guided Authors | SMEs can't break structure or releases | Framework is a copy; guidance is text, not rules | Roles; templates help |
| Author | Designer and SME, split by role (Author) or by product (Create) | Two price and skill points | Two data models; lossy transfer | 2024 roundup; Easygenerator 2026 |
| Reuse | Live link for style and assets; parent-child for variants; copy for templates | Rebrands and fixes propagate | Disconnect is permanent; no cross-course content reuse | Styles help; asset help |
| Change | Computed impact class per edit kind | Typo fixes and rebrands keep learners in place | Rule tracks the bookmark structure, not learning; appending a page resets everyone, an answer-key change doesn't; Create blocks retain on almost any saved edit | Clearing-edits help; API |
| Delivery | Hosted wrapper or link; Backup SCORM as escape | Live updates | Learner state lives with the vendor | Bookmarking help |
| Variants (added) | One structure, many languages and regions | Comparable courses; regional pages without forks | Manual sync; family-level stale flag only | Sync help |
| Design context | Generation input only | Better first draft | Problems 3, 6, 8 untouched | AI help |
| Scope | Authoring tool folding into a workforce suite | Distribution | Author's future unclear | Confirm pages |

## 8. Reversals and removals

Checked: Author release notes (2023–Jan 2026), Create release notes (Jul 2025–Jul 2026), 2024 and 2025 roundups, Confirm/Learning Pool announcements, marketing-site redirects.

- **Lineage note (proposed as a reversal, demoted: no deprecation notice or vendor statement) · SME edition forked as a second product (Q1 2024 → Aug 2026).** Create launched beside Author with incompatible Styles and a one-way, lossy move to Author; it gained re-release, Online Link and xAPI only on 26 Nov 2025; after the Confirm rebrand only Create is marketed and elucidat.com, including the Guided Authoring page, redirects to Confirm. Stated reason: Create is being built to make editing "more intuitive" (vendor reply on G2, 2024). Claude's read: simplifying for SMEs by forking the model costs every shared mechanism (styles, roles, release semantics) twice; a permission tier inside one model (Guided Author) did the same job without the fork.
- **R-147 · Restore of previous saves removed from Variations in Create (19 Jun 2025).** Stated reason: "to ensure the Variations don't diverge from their Parent" (release note). Claude's inference: per-save restore in a child conflicts with Parent-controlled structure and sync; the same tension that made Easygenerator drop linked sections (R-01), resolved the other way (the link stayed, child history went).
- **Converting to or from a Parent Course deletes existing releases** (Author help, undated). A standing destructive rule, not a reversal; noted as a pitfall.
- **Lineage, not reversals:** Learning Accelerator blueprints were a paid add-on with three free (Aug 2020); today "pre-built templates" are listed as standard. Create's role model went from preset roles to adding Restricted Author (Jun 2025). Retain-bookmarking needs a release made after Apr 2022, dating the clearing-edit mechanism to about then.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1b | Export after every change | Re-release for hosted modes; progress kept for non-clearing edits | Re-release and bookmarking help |
| 1c | No CSS-like styling | Live Styles across projects; no CSS; overrides disconnect permanently | Styles help |
| 1f | Lock-in | Learner bookmarks host-side; exported SCORM not editable | Bookmarking help; G-Cloud 15 |
| 5 | Collaboration means duplicating files | Variations replace per-language copies; regional pages without forks | Variations help |
| 6 | Review reverse-engineers design | Comments and summaries, no sign-off, no rationale | Review help |
| 8 | Objectives sit unused | Objectives typed into the AI form, then unused | AI help |

Nothing notable on: 1a, 1d, 1e, 1g, 2, 3, 4, 7, 9, 10.

## 10. Distribution and standing

- **Channel:** parent and suite bundle (Confirm Frontline and Scale-up suites, feeding Learn:Go and Learn:Up), plus enterprise direct sales and G-Cloud. Claude's hypothesis: Elucidat's niche was multilingual enterprise volume (translation praised as "a major strength", G2 Aug 2025); inside Confirm, authoring becomes a feeder to per-learner platform pricing, which may explain marketing only the simpler product.

## 11. What users say

- **Praise:** ease of use for non-technical staff (G2, Dec 2025); "the Re-Release feature changed everything for us" (G2, Jul 2025); translation (G2, Aug and Dec 2025); support (Capterra, 4.9 sub-score; G2 2024–25).
- **Complaints:** switching between Author and Layout modes (G2, Oct 2025, Jan 2026); no free layout or design customization, few animations (G2, Oct and Dec 2025); slow on large projects (G2, Aug 2024, Oct 2025); translation and re-translation bugs (Oct 2025); price for small teams and paid seats for reviewers who fix AI translations (Aug and Oct 2025; vendor points to free external collaborators and a Translator role); Author and Create not interoperable (Feb 2025); comments hard to track (2024; centralized comments shipped May 2025).
- No Reddit or E-Learning Heroes threads found.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** no new card proposed (see Proposed changes). Extends P-37, P-42 (contrast), P-90, P-04, P-01, P-08, P-07, P-78, P-03, P-28, P-19. New reversal R-147 (the proposed product-fork reversal was demoted to a lineage note).
- **Pitfalls to avoid:** an SME edition built as a separate model; style overrides that can't be restored; a learner-impact rule keyed to the runtime's bookmark format rather than to what the learner did; a family-level stale flag that can be dismissed so later changes no longer alert ("subsequent changes won't re-trigger the alert"); converting a project's variant role deleting its releases.
- **Feature scope candidates:**
  - Learner-impact class computed from entity diffs and shown at publish (keep progress / reset / per-learner), with the edit-kind table published to authors · Later, designed for in v1 · Elucidat proves a published table works; SuperStructure's could read Armature revisions instead of a bookmark schema.
  - Variant sync with named scopes (changes since last sync, keeping local edits; full overwrite; everything but text) and a per-segment, not per-family, stale flag · Later, designed for in v1 · Elucidat's scopes are clear; its flag is coarse.
  - Restorable style overrides with an override list per element · v1 (with P-07) · Elucidat's permanent disconnect is the failure to avoid.
  - Role tier that edits content only within an L&D-set structure · v1 · Guided Author shows demand without a product fork.
- **ADR candidates:**
  - Edit-kind compatibility classes between content entities and runtime learner-state keys · Armature · the class should be computed from typed changes, not from a vendor's bookmark format.
  - Variant entities share stable IDs with their reference (Elucidat page and part IDs) · Armature · new evidence for "Stable IDs from design record into runtime data".
- **Open questions:** new evidence for "Should style propagation be live, pulled, or both per property?" (Rise review): Elucidat Author is live with a permanent per-part opt-out; Create restricts styles to admins plus a project palette. New evidence for "Who authors": an incumbent split designer and SME by permission tier, then by product, and markets only the SME product after acquisition.

## 13. Gaps

- No hands-on use; no export file, LRS capture or API key. Unverified: whether a re-release increments `version_number`; whether template-derived projects keep any link; whether Variations' "since last sync" preservation is per part or per field; how localized pages behave when the original Parent page changes; account-wide page-type editing (Restricted Layout Designer wording implies it); AI question generation; co-editing concurrency.
- Dates missing on most help articles; the clearing-edit mechanism is dated only by the Apr 2022 cutoff.
- The Guided Authoring marketing page redirects to Confirm and the Wayback Machine is blocked, so its original claims (frameworks, locking) are known only from Brandon Hall (2020, 2022).
- Author's future after the Confirm rebrand: no vendor statement found; the competitor's reading that Author "sits outside Confirm's current product lineup" is unconfirmed.
- No practitioner forum threads; an interview with an enterprise localization lead using Variations would show how often sync scopes overwrite local edits.

## 14. Sources

Opened 2026-12-07.

Vendor help, Elucidat Author (support.elucidat.com):
- [API category index](https://support.elucidat.com/hc/en-us/categories/4728045367697-API)
- [API: List Projects](https://support.elucidat.com/hc/en-us/articles/5249923328401-API-List-Projects)
- [API: Get Release Details](https://support.elucidat.com/hc/en-us/articles/5250358207761-API-Get-Release-Details)
- [API: Create Release](https://support.elucidat.com/hc/en-us/articles/5250609502481-API-Create-Release)
- [API: Subscribe To Event](https://support.elucidat.com/hc/en-us/articles/5250861784977)
- [API: List Project Variations](https://support.elucidat.com/hc/en-us/articles/7579320969873)
- [API: Duplicate a Project](https://support.elucidat.com/hc/en-us/articles/7578217425041)
- [New API methods (Sep 2022)](https://support.elucidat.com/hc/en-us/articles/7630469481617)
- [Understanding the Guided Author User Role](https://support.elucidat.com/hc/en-us/articles/8947556675857-Creating-a-Guided-Author-user)
- [Understanding User Roles and Access Levels](https://support.elucidat.com/hc/en-us/articles/37360484190097)
- [Understanding Advanced User Management](https://support.elucidat.com/hc/en-us/articles/5231090148753-Understanding-Advanced-User-Management)
- [Preventing unauthorised editing to your Projects](https://support.elucidat.com/hc/en-us/articles/4954073558417)
- [Editing your Project and its content](https://support.elucidat.com/hc/en-us/articles/5281473535249)
- [Using Templates to create reusable Project structures](https://support.elucidat.com/hc/en-us/articles/8947473520273)
- [Using Learning Accelerator templates](https://support.elucidat.com/hc/en-us/articles/8575576228369)
- [Best Practice: Planning an effective and flexible Template](https://support.elucidat.com/hc/en-us/articles/9085718953489)
- [Styles in detail](https://support.elucidat.com/hc/en-us/articles/5439791253393)
- [Editing a Style](https://support.elucidat.com/hc/en-us/articles/12651108859537)
- [Feature Focus: Styles](https://support.elucidat.com/hc/en-us/articles/4752348418193)
- [Updating a live course using re-release](https://support.elucidat.com/hc/en-us/articles/4419812065809)
- [Understanding the types of edits that clear bookmarking](https://support.elucidat.com/hc/en-us/articles/33993010760337)
- [Preserving your learners' bookmarking following a re-release](https://support.elucidat.com/hc/en-us/articles/14488360300049)
- [Understanding bookmarking in Elucidat](https://support.elucidat.com/hc/en-us/articles/4955915982097)
- [Understanding how Rules work](https://support.elucidat.com/hc/en-us/articles/5314450060817)
- [Understanding how progress and scoring work](https://support.elucidat.com/hc/en-us/articles/5411133228305)
- [Choosing an accessible page type](https://support.elucidat.com/hc/en-us/articles/4406973218321)
- [Creating a Variation in the same language as your Parent Course](https://support.elucidat.com/hc/en-us/articles/5168412783249)
- [Managing your translated courses using Variations Manager](https://support.elucidat.com/hc/en-us/articles/8613299869073-Managing-your-translated-courses-using-Variations-Manager)
- [Setting up localized page versions in Variations](https://support.elucidat.com/hc/en-us/articles/10374000974865)
- [Creating and translating Variations manually](https://support.elucidat.com/hc/en-us/articles/8475953707537)
- [Translating your content with specialized translation files](https://support.elucidat.com/hc/en-us/articles/8475815230993)
- [Using Auto-Translate to update a translated Project](https://support.elucidat.com/hc/en-us/articles/27026836291601)
- [Support statement on Auto-Translate](https://support.elucidat.com/hc/en-us/articles/17831909909777)
- [Using xAPI labelling](https://support.elucidat.com/hc/en-us/articles/34167293085457)
- [Adding xAPI learner tracking](https://support.elucidat.com/hc/en-us/articles/5286584883473)
- [Sending your Project to be reviewed](https://support.elucidat.com/hc/en-us/articles/6213064995089)
- [Feature Focus: External Collaborators](https://support.elucidat.com/hc/en-us/articles/11007583291281)
- [Replacing a single Asset globally](https://support.elucidat.com/hc/en-us/articles/5305080720401-Replacing-a-single-Asset-globally)
- Release notes: [24/08/2025 localized pages](https://support.elucidat.com/hc/en-us/articles/38290328548881); [25/04/2025 SCORM 2004 and xAPI labelling](https://support.elucidat.com/hc/en-us/articles/34691161903249-25-04-2025-SCORM-2004-3rd-and-4th-edition-now-supported-and-xAPI-labelling-now-included-as-standard); [19/06/2025 Restricted Author; Variation restore removed](https://support.elucidat.com/hc/en-us/articles/36334386660881-19-06-2025-New-user-role-and-learner-data-filtering-for-languages-in-Create); [29/01/2026 DeepL phrasing](https://support.elucidat.com/hc/en-us/articles/43310465250705-29-01-2026-Achieve-more-natural-sounding-translations-with-Auto-Translate-s-phrasing-control); [19/10/23–16/11/23](https://support.elucidat.com/hc/en-us/articles/21140183277457-Elucidat-Release-Notes-19-10-23-16-11-23); [16/02/2024–09/04/2024](https://support.elucidat.com/hc/en-us/articles/23838467530641-Elucidat-Release-Notes-16-02-2024-09-04-2024); [2026 section](https://support.elucidat.com/hc/en-us/sections/43310443810449-2026); [Product Roundup 2024](https://support.elucidat.com/hc/en-us/articles/24134692793105-Elucidat-s-Product-Roundup-2024); [Product Roundup 2025](https://support.elucidat.com/hc/en-us/articles/32579612984593-Elucidat-s-Product-Roundup-2025)

Vendor help, Elucidat Create (createsupport.elucidat.com):
- [Understanding how syncing works in Parents and Variations](https://createsupport.elucidat.com/hc/en-us/articles/33420212789649)
- [Syncing changes between your Parent and its Variations](https://createsupport.elucidat.com/hc/en-us/articles/34313917423377-Syncing-changes-between-your-Parent-and-its-Variations)
- [Permitted editing actions in Variations](https://createsupport.elucidat.com/hc/en-us/articles/34368797740817)
- [Retaining learner progress after re-releasing a course](https://createsupport.elucidat.com/hc/en-us/articles/41248335806609)
- [Restoring a previously saved version](https://createsupport.elucidat.com/hc/en-us/articles/18686977898001)
- [How to Create a Project Review](https://createsupport.elucidat.com/hc/en-us/articles/49973460459793-How-to-Create-a-Project-Review)
- [Replacing images in the Asset Library](https://createsupport.elucidat.com/hc/en-us/articles/31770797980177)
- [How to Bulk Apply Brand Styles](https://createsupport.elucidat.com/hc/en-us/articles/47819760756369-How-to-Bulk-Apply-Brand-Styles-to-Projects)
- [Using the Style editor](https://createsupport.elucidat.com/hc/en-us/articles/19625718008977)
- [Creating a Brand Style](https://createsupport.elucidat.com/hc/en-us/articles/19622627866385)
- [Checking the permissions included in a User Role](https://createsupport.elucidat.com/hc/en-us/articles/37398556532753)
- [How to Generate a Project Using AI](https://createsupport.elucidat.com/hc/en-us/articles/45700691003921)
- Release notes: [section index](https://createsupport.elucidat.com/hc/en-us/sections/38025765472017-Release-notes); [22/04/2026 AI Content Creation](https://createsupport.elucidat.com/hc/en-us/articles/45807094694033-22-04-2026-Introducing-AI-Content-Creation); [15/07/2026](https://createsupport.elucidat.com/hc/en-us/articles/48759472381457-15-07-2026-Product-Release-Notes); [26/11/2025 Online Links, re-release, xAPI](https://createsupport.elucidat.com/hc/en-us/articles/41316569813649-26-11-2025-Introducing-Online-Links-re-release-and-xAPI-tracking-in-Create); [Create Product Roundup 2025](https://createsupport.elucidat.com/hc/en-us/articles/38025947481745-Elucidat-Create-Product-Roundup-2025)

Vendor and parent company:
- [Elucidat joins the Learning Pool team (23 Oct 2025, on confirm.com)](https://www.confirm.com/news/elucidat-joins-the-learning-pool-team)
- [The first truly end-to-end learning ecosystem (7 Nov 2025)](https://www.confirm.com/news/the-first-truly-end-to-end-learning-ecosystem)
- [Confirm: Customisable Learning Platform, formerly Elucidat](https://www.confirm.com/learning-platform)
- [Confirm: Create (Frontline)](https://www.confirm.com/frontline/products/create)
- [G-Cloud 15 service definition: Learning Pool Authoring (Elucidat), Jan 2026](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/documents/92438/876193186116944-service-definition-document-2026-01-22-1832.pdf)

Independent:
- [eLearning Industry: Learning Pool acquires Confirm (press release, 19 May 2026)](https://elearningindustry.com/press-releases/learning-pool-acquires-confirm-to-drive-workforce-performance-with-ai-insights) (added in verification)
- [Training Industry: Learning Pool rebrands as Confirm (10 Aug 2026)](https://trainingindustry.com/press-release/learning-technologies/learning-pool-rebrands-as-confirm-and-launches-the-workforce-enablement-system/)
- [Brandon Hall: Major update to Elucidat (7 Aug 2020)](https://brandonhall.com/major-update-to-elucidat-makes-producing-elearning-4x-faster/)
- [Brandon Hall: Collaborative content creation (Nov 2022)](https://brandonhall.com/the-importance-of-collaborative-content-creation-in-learning-technology/)
- [G2: Elucidat reviews](https://www.g2.com/products/Elucidat/reviews)
- [G2: Create reviews](https://www.g2.com/products/confirm-create/reviews)
- [Capterra UK: Elucidat](https://www.capterra.co.uk/software/131388/elucidat)
- [eLearning Industry: Elucidat pricing](https://elearningindustry.com/directory/elearning-software/elucidat/pricing)
- [SourceForge: Absorb Create](https://sourceforge.net/software/product/Absorb-Create/) (queue screening only)

Competitor:
- [Easygenerator: Create by Confirm review (Aug 2026)](https://alpha.easygenerator.com/en/blog/e-learning/create-by-confirm-review/)
- [Easygenerator: Create by Confirm alternatives (Sep–Nov 2026)](https://www.easygenerator.com/en/blog/e-learning/elucidat-alternatives/)
- [iSpring: iSpring Suite AI vs Elucidat (updated 24 Sep 2026)](https://www.ispringsolutions.com/blog/ispring-suite-vs-elucidat)

Failed or redirected: learningpool.com blog URLs (302 to confirm.com, followed); elucidat.com/features, /faqs, /llms.txt, /features/all-features/guided-authoring/ and customer stories (302 to Confirm pages, original content lost); Enterprise Times article on the rebrand (client error); Wayback Machine (blocked).

---

