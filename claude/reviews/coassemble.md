Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#aecb5958-87be

# Review: Coassemble

Coassemble (Coassemble Pty Ltd, Australia) · as of 2026-12-01 · reviewer Claude · Light · tool type: 1. Block/rapid authoring · basis: desk research, hands-on no, Amos's notes no · 63 sources opened (34 new) · **evidence tier: A** (API reference, help center, dated release notes; G2, Capterra, iTechGuides) · v2 backfill

**Expected idea:** API-first microlearning authoring with mobile-style templates; a look at authoring exposed as an API. · **Held?** Partly. Course JSON is readable but not writable. Writes go through agent tools; Classic templates end in the dashboard on 31 Jan 2027. · **Matches queue description?** Partly.

## 1. What's different here

1. **Review fixes are checked again before a finding closes.** Course Coach (the Review tab) runs:
   - mechanical checks: alt text, contrast, placeholders, reading level, broken links, stale narration;
   - four AI "specialists", including alignment: does a question assess untaught material?

   Most findings come with a one-click fix that the agent applies. A mechanical finding closes only when its check passes again, and dismissals persist per course. **New** (P-114). The alignment judgment **extends P-80 and P-91**: it compares content with content, not with outcomes.
2. **One tool layer is the write API.** REST (`POST /agent/tools/{name}`), the Embed MCP, the Consumer MCP (OAuth; edits "block by block"), the in-builder agent and Coach fixes all call the same tools; REST has no block-edit endpoint. v2.0.2 cut default token life from 30 days to 4 hours, read-only by default. **Extends P-32** (R-104).
3. **A content-model migration that keeps IDs.** Classic → Builder 2 starts with a trial copy that learners don't see; "Migrate" is final.
   - Course and screen IDs survive, so "enrolments, progress, completions and quiz results all carry across".
   - Each course reports `migrated`, `already_modern` or `blocked`, with counts and a `reason`.
   - One blocked screen holds back the whole course.

   **New** (P-115).
4. **Translations are child courses that sync one way.** The child inherits a locked structure and can edit text and images. Source deletes cascade automatically; added screens arrive only through a manual sync per language. Any translation can become the default. **Extends P-90.**

**Instructive failure:** outcomes still aren't records. They feed intake, a one-off "every outcome is taught" check at build and an `AssistantContext`, but no course field holds them, and Coach doesn't read them. *If it disappeared:* we'd lose fixes that are checked before they count.

## 2. Snapshot

A hosted microlearning builder and player. It began as an SMB course tool with an LMS and now sells as "the API-first training platform" (26 Aug 2026) to SaaS and HR-tech teams that embed it.

## 3. Baseline check

| Baseline item | Status | Note |
|---|---|---|
| Blocks and knowledge checks | Present | 7 question types |
| Theme plus brand kit | Partial | Brand Kit since Feb 2026; propagation unverified |
| SCORM, xAPI, embed | Partial | No xAPI |
| Account-free review link | Missing (unverified) | |
| Version list with restore | Partial | Revert to the published version only |
| AI draft, questions, translation | Present | |
| Languages as variants | Present | |
| Update without re-upload | Present | Dynamic SCORM |
| Accessibility claim | Present | WCAG 2.2 AA (vendor) |
| *Usually missing:* author-time checks | **Found shipped** | Course Coach |
| *Usually missing:* source export, objectives, terms, linked reuse | Missing | |

**Beyond the baseline:** co-editing with block locks; SCORM converted to editable blocks.

## 4. Facts

- **Pricing** (re-verified 2026-12-01; unchanged): Build $2,500/yr, Scale $5,000/yr, Partner from $20,000/yr. Metered on recipients, with soft allowances; creators unlimited. Standalone SCORM is a Partner add-on.
- **Legacy plans:** the self-serve plans (Flow, Pulse, Hub) are closed to new sign-ups; changes go through sales (help, undated).
- **Market:** G2 4.6 from 170 reviews; Capterra 4.5 from 36, the newest from Jan 2025.
- **Source:** closed. The only way back in is SCORM conversion, which creates a new course.

## 5. Data model

```
Workspace {API keys (named; test | production), themes, Brand Kit, brand voice, asset library (tags, alt text),
   folders, collections}                                                              [documented]
Course {id int, key, legacy bool (Classic | Builder 2), type, source, documentFlow, parentId, language,
   narrationLanguage, translations[], translationCount, draftId, revision, collabSeq, published, reviewKey,
   themeId, courseTheme, identifier (owner), clientIdentifier (tenant), startScreenId, finishScreenId,
   timeEstimateMinutes, calculatedTimeEstimateMinutes, timeEstimateExcluded[{type,count}], deleted (soft)}
                                                      [API reference; most fields undescribed]
  Section {id, title, type, screens[int]}                                        [API]
  Screen {id, uid, sequence, typeId → type{completable}, scored, passingGrade, quizGroupUid, sourceId,
     aiGenerated, background}; created from a catalog layoutId                  [API]
    Block {id, uid, type, content, column, row, columnSpan, rowSpan, sequence, revision int, questionId,
       aiGenerated}; 6-column grid, min width 2; reading order; mobile order and hide
                                   [API; grid and orders from help; storage of orders unrecovered]
    Question {id, questionType{klass, template}, text, correct, matchOptions[], caseSensitive,
       serverGraded, sourceId, aiGenerated}                                      [API]
Translation = child course {language}; structure inherited and locked; text and images editable;
   list → {id, language, missingScreens}                          [help + API; ID relation ambiguous]
CourseContent {defaultLanguage, languages[], variants{}, assets[]}               [API]
Generation input {prompt, documents[], fidelityLevel verbatim|structured|adaptive, assessment[],
   audience, learningOutcomes[], tone, language, timeEstimateMinutes, useBrandVoice}
   → AssistantContext {brief, outline, conversation}, deleted if discardSourceDocuments
                                                      [Generate API; source-documents page]
Tracking {id, identifier, email, clientIdentifier, language, commenced, completed, score, passed,
   attempt_count} → attempts → progresses[{questionId, answerChoiceIds, correct, views, elapsedTime}]   [API]
HostedScormPackage {courseId, status uploaded|processing|ready|failed, maxAttempts}; never editable   [API]
MigrationItem {jobId, courseId, status, total, changed, blocked, screens, error, reason}   [API, webhooks]
AgentToken {identifier, clientIdentifier?, courseId?, tools[]?, readonly = true, expiresIn ≤ 24h (4h default)}   [API]
```

- **Identity:**
  - Integer IDs on courses, screens, blocks and questions; screens and blocks also have a `uid`.
  - IDs survive migration (vendor).
  - Duplicating, re-uploading or converting creates a new course with no lineage.
- **Versioning:**
  - A draft plus the published version (5 Nov 2025); `revert` discards the draft.
  - Block `revision` and `collabSeq` look like co-editing sequence numbers (Claude's inference).
  - Tracking records carry `language` but no revision (inferred from the fields).
- **Design context:** outcomes, audience and fidelity exist only as generation input and in `AssistantContext`. The nearest hooks are `Section` and the `questionId` that analytics already key on.
- **Prevents:** external writes to course JSON and source export.

## 6. How it works

- **Authoring:** "Create with agent" runs intake questions and shows a summary of every choice before building, with no outline approval. Fidelity applies only at build ("no switch to flip afterwards").

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copy only |
| Updating a delivered course | Publish; dynamic SCORM follows |
| Localization and variants | Child courses; deletes cascade, adds are pulled; no stale flag |
| Identity of items and records | Integer IDs kept through migration |
| How AI writes reach content | Directly, through shared tools; revert to published |
| How review binds to content | Findings tied to screens; no approval |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Surface | Read-only JSON; writes go through tools | One permission model | No bulk import or diff | API, MCP |
| AI role | Generates, then checks its own work | Fewer defects | Checks ignore outcomes | Coach help |
| Exit (added) | Standalone SCORM on Partner only | Lock-in | Subscription dependence | Pricing |

## 8. Reversals and removals

Checked: release notes (Jan 2025 to v2.0.9), help center, API reference, plan pages.

- **R-04, dated:**
  - Builder 2 entered beta in v2.0, which is undated but falls between 26 May and 25 Nov 2026.
  - It left beta in v2.0.7, which ends Classic creation in the dashboard on 31 Jan 2027.
  - The API and embeds still default to Classic.
  - Stated reason: in Classic "the screen type decided everything".
- **R-104:** embed agent tokens went from 30 days to 4 hours and became read-only by default (v2.0.2). No reason was stated.
- **R-105:** Standalone SCORM launched inside a new Enterprise plan (v1.7.0, 14 Jul 2025) and is now a Partner-only add-on.
- **R-11, partly dated:**
  - Embeddables and workspace keys arrived on 26 May 2026.
  - The "API-first" claim dates from 26 Aug 2026.
  - The self-serve plans closed on an undated day.
- **Minor:** Unsplash was removed (20 Mar 2025) and later replaced by Pexels; GET signed URLs were deprecated (22 Sep 2025).

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 7 | Exported assets aren't editable | SCORM converts to blocks as a new course | SCORM help |
| 8 | Objectives unused | Checked once at build, then not stored | Agent help |
| 9 | QA restarts after every change | Re-runnable Coach review; dismissals persist | Coach help |

Nothing notable on: 1a–1g, 2–6, 10.

## 10. Distribution and standing

Embedded in other products; Claude, ChatGPT and Copilot connectors.

## 11. What users say

Nothing new. No review discusses Builder 2 or the agent.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-114 and P-115. Extends P-32, P-80, P-91, P-90, P-27, P-28, P-24, P-38 and P-104.
- **Pitfalls:**
  - an alignment check that never reads the outcomes;
  - fidelity that can't be seen after the build;
  - an API default left on the model being retired.
- **Feature scope:** fixes that are checked again before a finding closes · Later, designed for in v1.
- **ADR candidate:** model migrations keep entity IDs and report per entity · Armature.
- **Open questions:** evidence for "Course source language" (the default can move to a translation).

## 13. Gaps

- No hands-on use. Unverified:
  - whether theme edits reach existing courses;
  - whether translated text survives a sync;
  - the full MCP tool list (coassemble.com/mcp shows 4 tools; other pages claim "50+");
  - v2.0.x release dates;
  - `reviewKey`, `uid` and how reading and mobile order are stored.

## 14. Sources

Opened 2026-12-01 (new):
- [Developer docs: Agent API](https://developers.coassemble.com/api/agent)
- [Developer docs: Themes API](https://developers.coassemble.com/api/themes)
- [Developer docs: Tracking API](https://developers.coassemble.com/api/tracking)
- [Developer docs: Events](https://developers.coassemble.com/events)
- [Developer docs: Course Agent embeddable (agent-coach)](https://developers.coassemble.com/embeddables/agent-coach)
- [Release notes (v1.6.0, 8 Jan 2025 – v2.0.9)](https://coassemble.com/resources/updates/release-notes)
- [Updates index](https://coassemble.com/resources/updates)
- [Our new course builder experience](https://coassemble.com/resources/updates/our-new-course-builder-experience)
- [New builder section index](https://coassemble.com/resources/new-builder)
- [What happens to my existing courses…](https://coassemble.com/resources/new-builder/what-happens-to-my-existing-courses-if-i-am-using-the-new-course-builder-experience)
- [Move a Classic course to the new builder](https://coassemble.com/resources/new-builder/move-a-classic-course-to-the-new-builder)
- [What are blocks?](https://coassemble.com/resources/new-builder/what-are-blocks)
- [How do I change a course by asking the agent?](https://coassemble.com/resources/new-builder/how-do-i-change-a-course-by-asking-the-agent)
- [How do I build a course using the AI agent?](https://coassemble.com/resources/new-builder/how-do-i-build-a-course-using-the-ai-agent)
- [Verbatim, Structured and Adaptive](https://coassemble.com/resources/new-builder/what-is-the-difference-between-verbatim-structured-and-adaptive)
- [What is Course Coach?](https://coassemble.com/resources/new-builder/what-is-course-coach-and-how-do-i-use-it)
- [How do I bring a SCORM course into Coassemble?](https://coassemble.com/resources/new-builder/how-do-i-bring-a-scorm-course-into-coassemble)
- [Real-time collaboration](https://coassemble.com/resources/new-builder/real-time-collaboration)
- [How do I connect Coassemble to Claude?](https://coassemble.com/resources/new-builder/how-do-i-connect-coassemble-to-claude)
- [Coassemble in ChatGPT](https://coassemble.com/resources/new-builder/coassemble-in-chatgpt)
- [Connect via MCP](https://coassemble.com/resources/the-model-that-builds/connect-via-mcp)
- [Coassemble AI agent](https://coassemble.com/resources/the-model-that-builds/coassemble-ai-agent)
- [MCP page](https://coassemble.com/mcp)
- [Blog: Which learning platforms support AI agents or MCP? (R. Macpherson, 26 Aug 2026)](https://coassemble.com/blog/learning-platforms-ai-agents-mcp)
- [Languages (What you can build)](https://coassemble.com/resources/what-you-can-build/languages)
- [Headless resources: Translations](https://headless-resources.coassemble.com/resources/translations)
- [Headless resources: Pricing](https://headless-resources.coassemble.com/resources/pricing)
- [Plans and pricing overview](https://coassemble.com/resources/plans-billing/plans-pricing-overview)
- [Plan changes](https://coassemble.com/resources/plans-billing/plan-changes)
- [Flow plan](https://coassemble.com/resources/plans-billing/flow)
- [Partner resources: release process](https://partner-resources.coassemble.com/resources?resource=what-is-the-new-course-builder-and-what-does-it-mean-for-my-integration)
- [TrustRadius: Coassemble pricing (stale listing)](https://www.trustradius.com/products/coassemble/pricing)
- [iTechGuides: Coassemble (updated 14 Nov 2026)](https://www.itechguides.com/products/coassemble/)
- [Capterra: Coassemble](https://www.capterra.com/p/148070/eCoach/)

Re-opened and re-verified 2026-12-01 (first opened 2026-11-25): [Developer docs home](https://developers.coassemble.com/); [Courses API](https://developers.coassemble.com/api/courses); [Screens API](https://developers.coassemble.com/api/screens); [Generate API](https://developers.coassemble.com/api/generate); [Translations API](https://developers.coassemble.com/api/translations); [SCORM packages API](https://developers.coassemble.com/api/scorm-packages); [Course Builder embeddable](https://developers.coassemble.com/embeddables/course-builder); [Embed MCP](https://developers.coassemble.com/embed-mcp); [Webhooks](https://developers.coassemble.com/webhooks); [Source documents](https://developers.coassemble.com/source-documents); [Pricing](https://coassemble.com/pricing); [MCPBundles: Coassemble](https://www.mcpbundles.com/skills/coassemble); [G2: Coassemble reviews](https://g2.com/products/coassemble/reviews).

Opened 2026-11-25 (Nov 25 review, kept): [Homepage](https://www.coassemble.com); [Templates](https://coassemble.com/templates); [Academy](https://coassemble.com/academy); [Screens (What you can build)](https://coassemble.com/resources/what-you-can-build/screens); [Classic screen types](https://headless-resources.coassemble.com/resources/screen-types); [Guide to headless authoring (Aug 2026)](https://coassemble.com/blog/guide-headless-authoring-embedded-learning); [Help: Headless](https://coassemble.com/help/en/articles/9784658-headless); [Get started](https://developers.coassemble.com/get-started); [AI Course Creator embeddable](https://developers.coassemble.com/embeddables/agent-create); [Business Wire: Series A (Feb 2020)](https://www.businesswire.com/news/home/20200220005162/en/Coassemble-Lands-%244.4M-Series-A-Funding-Round-to-Democratize-Online-Training-for-Business); [SmartCompany (Feb 2020)](https://www.smartcompany.com.au/startupsmart/coassemble-funding-revenue-growth/); [inkl (2020)](https://www.inkl.com/news/coassemble-scales-with-high-hopes-in-us); [G2 product page](https://www.g2.com/products/coassemble/); [G2 reviews page 2](https://g2.com/products/coassemble/reviews_and_filters?page=2); [Capterra reviews page 2](https://capterra.com/p/148070/eCoach/reviews/?page=2); [Software Advice](https://www.softwareadvice.com/lms/coassemble-profile/reviews/).

Failed or empty: shell curl to developers.coassemble.com (proxy 403); web.archive.org (blocked); support.coassemble.com articles (302 redirects; the "what should I consider" target was a generic index); help-center "Course Builder release notes" (no entries).
