Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#0917e1c4-0404

# Review: Easygenerator

Easygenerator (Easygenerator B.V., Rotterdam) · as of 2026-11-27 (originally reviewed 2026-11-22; backfilled to template v2 2026-11-27) · reviewer Claude · Full · tool type: 1. Block/rapid authoring · basis: desk research, hands-on no, Amos's notes no · 63 sources opened (32 from the Nov 22 review, 31 new; 16 old sources re-opened and re-verified) · **evidence tier: A** (help center, product-update posts and a 2018 vendor npm package, plus independent reviews from Capterra, G2 and the Learning Guild)

**Expected idea:** Built around SMEs authoring across departments, not specialist designers; tests whether SuperStructure's user is the designer or the SME. · **Held?** Yes. An independent source dates the SME turn to 2016, and the 2026 changes show what it cost: the objective-centred structure kept shrinking until objectives were only text on optional sections. · **Matches queue description?** Yes.

## 1. What's different here

Easygenerator is the clearest case so far of a tool consolidating ownership and history at the course. It has given up shared structure to do it.

1. **Linked reuse gave way to per-course version control.** The versions article says Save version is disabled for any course containing re-used sections. Version control entered beta in May 2026 and left it on 29 Jun 2026. The same 29 Jun post announced Re-use sections would be "phased out"; removal followed on 21 Sep 2026. Linking wasn't blind: the legacy article shows a where-used indicator and a choice to delete from this course or all courses. It lacked any override. Claude's inference: versions were per course, links ran between courses, and Easygenerator kept the versions. **Extends R-01 and P-01** (new dated evidence; it corrects the Nov 22 reading of "no visibility").
2. **The objective-centred model has now dissolved, with dates.** In 2013 co-founder Kasper Spiro wrote that Easygenerator makes objectives "the center of course design" and reports to the LMS by objectives met (eLearning Industry, 2 Apr 2013, updated May 2021). In 2016 an independent reviewer found objectives defined before content and, in Test mode, "used for tracking and tracing". He also found the product "now primarily aims at authors who do not have an eLearning background" (Learning Guild, 23 Feb 2016). In 2026 the docs list xAPI verbs with no objective. Sections are optional (the Mastery Score article describes a "no-sections structure"), and questions became blocks inside content pages (R-43). **Extends R-02** (now dated); **new reversal R-43**.
3. **A mastery gate by containment.** A course's mastery threshold can be required in every section, so failing one section fails the course (Mastery Score help). Each section opens with an objective, so this is an objective-shaped gate that reads the container, never the objective. **Extends P-56.**
4. **Instructive failure: AI revert depends on chat history.** EasyAI's per-request "Revert changes" survives only as long as the chat. Clearing the chat history "cannot be undone and will affect your ability to revert past changes" (help, 18 Aug 2026). Agent changes are not saved versions. **Extends P-24** (limits).

*If Easygenerator disappeared:* the best dated record of a tool trading design structure for SME reach would be lost, as would the clearest case of course-level history conflicting with cross-course links.

## 2. Snapshot

Easygenerator is a cloud block-based authoring tool with hosting, tracking and an AI agent in every plan. It sells "employee-generated learning" to L&D leaders whose SMEs build courses, as a complement to Articulate.

## 3. Baseline check

Type 1, Block/rapid authoring.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Block library incl. knowledge checks | Present | 11 question types; blocks since Sep 2026 |
| Theme plus brand kit | Present | Applied at creation |
| SCORM, xAPI, link/embed | Present | Also LTI 1.2/1.3, PENS; no cmi5 |
| Review link with comments | Present | No approval |
| Version list with restore | Present (new) | GA 29 Jun 2026; 20 cap |
| AI draft, questions, translation | Present | |
| Languages as variants in one course | Present | Master-only structure |
| Update without re-upload | Present | Dynamic SCORM, not xAPI |
| Accessibility claim | Present | |
| *Usually missing:* term values, rules | Missing | Glossary serves translation only |
| *Usually missing:* linked reuse with override | Removed | 21 Sep 2026 |
| *Usually missing:* objectives as records, checks, open export | Missing | Search (Oct 2026) has no replace |

No review lens exists for type 1.

## 4. Facts

- **Vendor:** founded 2013; about 204 staff and $23.9M revenue (GetLatka estimates, 2024; Nov 22).
- **Pricing (PricingSaaS, checked 9 Nov 2026):** Pro $1,499/yr, Team $7,495/yr, up from $1,399 and $6,995 in the week of 5 Oct 2026; Enterprise and add-ons quote-only; EasyAI in every plan since Q2 2026.
- **Market signals (independent, 27 Nov 2026):** Capterra 4.8/5 (116 reviews); G2 4.7/5 (207).
- **AI providers:** OpenAI, Azure OpenAI, Anthropic and, since 29 Jun 2026, Google (vendor), though the EasyAI help (18 Aug 2026) says "powered by OpenAI".
- **Source format:** closed; exits are SCORM/xAPI and XLIFF 1.2 (Enterprise, text only).

## 5. Data model

No API, schema or export file is public. The integration overview lists no REST API. The model below comes from help articles, one deep-link convention and a 2018 vendor npm package.

```
Organization                                            [documented]
  glossary (one per org): keyword → translation, one direction, case-sensitive,
    200 chars, admin-only, CSV import/export (Oct 2026)  [documented]
  templates (independent copies), branded theme, groups [documented]
  roles: Owner | Admin | Member; Group Admin | Group Member  [documented]
Course                                                  [documented]
  title, introduction (Course Builder goal lands here), afterword
  settings: scoring = overall | per-section mastery; question pool (course-level
    mastery, hides content pages); score content pages; restricted navigation; login
  guidelines (EasyAI): goal, tone/style, ≤3 reference files  [documented]
  media: course-owned since 10 Jun 2026 (was tied to the adding author)  [documented]
  languages: default + translated versions; structure only in default  [documented]
  versions: ≤20 manual snapshots {content, settings, languages}; comments,
    results, publish settings not restored  [documented]
  Section (optional; "no-sections structure")          [documented]
    title; objective text ≤255 chars (XLIFF limit)      [documented]
    id: GUID, course-scoped                             [documented: deep link; scope inferred]
    Page (content page)                                 [documented]
      route #/sections/<SECTION-ID>/questions/<PAGE-ID> [documented]
      blocks[]: text, media, hotspot, walkthrough …
        Question block {title, options, instructions, hints, feedback,
          scoring: scored | not scored | survey}        [documented, Sep 2026]
Review comment {courseId, text, createdBy, createdByName,
  context {type: course|section|question|informationContent,
           id, title, property}}  — no version field  [from code: easygenerator-plugins 2.1.10, Jan 2018]
Results
  xAPI verbs: started, progressed, experienced, answered, mastered,
    passed, failed, completed; "question and section levels"  [documented]
  activity ID formats; any objective activity           [undocumented; none found]
  SCORM 2004: per-question interactions; SCORM 1.2: status only;
    mastery and final score sent as null; LTI: one score  [documented]
```

- **Hierarchy:** until Sep 2026 questions were their own page type under sections; existing question pages became content pages holding one question block (documented). The 2018 context types and the `/questions/` route suggest pages and questions began as one entity family (Claude's inference).
- **Relations:** all positional. An objective is section text; a question "aligns" only by sitting under it, and can now sit on any page.
- **Identity:** GUIDs on sections and pages; deep links "only work in the course they come from" (documented), so copies presumably get new IDs (inferred).
- **Versioning:** per course, manual, 20 cap; learner records point to no version (inferred); agent reverts live in chat history.
- **Variants:** languages inside the course; edited source blocks get no stale flag (documented).
- **Design context hooks:** section objective, course introduction, course guideline. Course Builder "automatically create[s] learning objectives for your sections"; its audience and proficiency inputs aren't documented as persisting.

## 6. How it works

- **Authoring model:** block editor; Course Builder shows an outline for approval before generating.
- **Design context, review, QA:** objective text is display only; review comments have no sign-off; no authoring-time checks.
- **AI features:** EasyAI agent (Aug 2026): plan, approve, before/after, whole-request revert; context is the guideline, documents and the current page or block.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copy only since 21 Sep 2026; templates are copies |
| Updating a delivered course (and learner progress) | Dynamic SCORM "Update course"; listed settings changes and structural migrations reset learners |
| Localization and variants | Languages in one course; master-only structure; auto-translate overwrites manual edits |
| Identity of items and records | Course-scoped GUIDs; no objective IDs; activity IDs undocumented |
| How AI writes reach content | Plan → approve → revert per request; revert lost if chat is cleared |
| How review or sign-off binds to content | Comments on elements, not versions; no sign-off |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Author | SME | Throughput, a different buyer | Structure shrank to display text | Learning Guild 2016 |
| Structure | Loosening: optional sections, questions as blocks | Fewer rules | Positional alignment loses its position | Mastery Score; question blocks |
| Reuse | Copy | Course ownership; versioning works | Shared fixes are manual | Copy sections; versions |
| Design context | Displayed | SMEs see objectives | Nothing checks or reports them | LRS verbs |
| AI role | Proposes | Undoable requests | Revert depends on the chat | EasyAI help |
| Ownership (added) | Course (sections, media) | Survives author turnover | No shared library | Media update |

## 8. Reversals and removals

Checked: product-update index (2025–Nov 2026), monthly and editor posts (Dec 2025; Feb, Mar, Apr, May, Jun 2026) and the help center's deprecation articles.

- **R-01 (updated):** "phasing out" announced 29 Jun 2026, in the post that made version control GA; removed 21 Sep 2026. Stated reason: "Each course owns its own content, so an edit in one place can't unexpectedly change a course someone else maintains." Claude's read: where-used visibility wasn't enough without override and per-entity history.
- **R-02 (dated):** 2013 vendor model → 2016 independent (objectives tracked) → 2022 vendor guide ("start [each section] with a learning objective") → 2026 docs (no objective in xAPI; optional sections). No reason stated. Claude's read: structure SMEs don't see paying off erodes quietly.
- **R-42 · media ownership:** media moved from the adding author to course-owned libraries in a one-time migration (10 Jun 2026), so courses work "without depending on which author added each file."
- **R-43 · questions became blocks:** announced 29 Jun 2026, shipped Sep 2026. Question pages were auto-migrated to content pages with one question block, which "may cause learners currently in progress to restart the course". No reason stated. Related: the "Show content pages" toggle was removed (undated) to drop "an unnecessary dependency between course settings".

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Arrived 2026 (20 snapshots), after linking was dropped | Versions help; Jun 2026 post |
| 5 | Collaboration means duplicating files | Co-editing yes; cross-course reuse is copying | Copy sections |
| 8 | Objectives sit unused | In the course as text; mastery reads sections | Mastery Score; LRS verbs |

Nothing notable on: 1b–1g, 2, 3, 4, 6, 7, 9, 10 (Nov 22 rows still hold).

## 10. Distribution and standing

- **Channel:** different buyer (L&D leaders paying for SME throughput), plus LMS/LXP pushes and SSO/SCIM. Claude's hypothesis (unchanged): it chose a market where design structure doesn't sell, and its history shows the structure fading as that choice played out. A competitor (dominKnow, Apr 2026) frames it as built for "standalone courses quickly".

## 11. What users say

- **Praise:** intuitive for non-specialists; support; AI translation; about 50% time saved per training piece (Capterra, Nov 2026).
- **Complaints:** the AI push reduced usability (Capterra, May and Nov 2026); avatars unhelpful; SME review needing licences; preview mismatch and limited layouts (all Nov 2026); questions wanted inside pages (Mar 2026, since shipped). G2's summary asks for version history and better reporting.
- Still no Reddit or E-Learning Heroes threads.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** no new card. Extends P-01, P-24, P-56, P-06, P-04, P-19; updates R-01, R-02; adds R-42, R-43.
- **Pitfalls to avoid:** history scoped to a container that shared content crosses; AI undo outside content history; migrations that restart learners; Nov 22 pitfalls still hold.
- **Feature scope candidates:**
  - Guided objective builder storing parts as fields · v1 · (kept)
  - AI request as a reviewable changeset · v1 · (kept; NEW: reverts recorded as content revisions, not chat state)
  - Protected human edits in machine translation · Later, designed for in v1 · (kept)
  - NEW: Mastery gate per objective that reads objective links, not containers · Later, designed for in v1 · the per-section gate shows demand
- **ADR candidates:**
  - Positional vs. explicit alignment · Armature · (kept; strengthened)
  - Translation segment provenance · Tool · (kept)
  - NEW: Version scope: course snapshots vs. per-entity revisions, so shared content stays versionable · Armature · linked sections blocked versioning and were removed
  - NEW: Asset ownership scope (author, course, organisation) and author departure · Tool · R-42
- **Open questions and ADRs (new evidence):**
  - Reuse by reference or rule: linking with where-used visibility still failed without override and per-entity history.
  - Who authors: an independent 2016 date for the SME turn; objectives faded afterwards.
  - Objective tags to items or pages: objectives stop at sections, and items now move freely across pages.
  - Stable IDs: the Sep 2026 question migration may restart learners.
  - Generation inputs as records: Course Builder's audience and proficiency aren't documented as persisting.
  - Generation provenance: four AI providers sit behind one "EasyAI" name.

## 13. Gaps

- No hands-on access, export file or LRS capture: xAPI activity IDs, XLIFF trans-unit IDs and whether objective text reaches any learner record are unverified.
- The June post says Enterprise users can "compare" versions; the help article shows no diff.
- Undated: the question-block help article, the "Show content pages" removal, the agent's exact August launch day; the legacy reuse article's 29 Jul 2026 date may be an update stamp.
- Whether course-owned media can be shared across courses; whether the 2018 plugin matches today's review app.
- An interview with an L&D lead running SME programs would show whether anyone uses section objectives or per-section mastery.

## 14. Sources

Opened 2026-11-27 (new):
- [Results reporting (xAPI) (help)](https://help.easygenerator.com/en/articles/1390811-results-reporting-xapi.md)
- [Results Tracking via LRS (help)](https://help.easygenerator.com/en/articles/1459405-results-tracking-via-lrs.md)
- [Overview of Integration Options (help)](https://help.easygenerator.com/en/articles/3054438-overview-of-integration-options.md)
- [Show content pages: setting removal (help)](https://help.easygenerator.com/en/articles/15793823-show-content-pages-setting-removal.md)
- [Understanding the course outline (help)](https://help.easygenerator.com/en/articles/10715719-understanding-the-course-outline.md)
- [How to duplicate, move, delete and link content (help)](https://help.easygenerator.com/en/articles/677418-how-to-duplicate-move-delete-and-link-content.md)
- [Questions as content blocks (help)](https://help.easygenerator.com/en/articles/15197828-questions-as-content-blocks.md)
- [Mastery Score (help)](https://help.easygenerator.com/en/articles/677401-mastery-score.md)
- [How to search within a course (help)](https://help.easygenerator.com/en/articles/17608288-how-to-search-within-a-course-in-easygenerator.md)
- [How to add questions and feedback (help, 4 Dec 2025)](https://help.easygenerator.com/en/articles/10041327-how-to-add-questions-and-feedback)
- [Course Builder (help)](https://help.easygenerator.com/en/articles/8019127-course-builder.md)
- [Create and manage your organization (help)](https://help.easygenerator.com/en/articles/677404-create-and-manage-your-organization-in-easygenerator.md)
- [EasyTranslate: create a glossary (help)](https://help.easygenerator.com/en/articles/8386321-easytranslate-create-a-glossary-for-your-translations.md)
- [Reuse sections (legacy help)](https://help.easygenerator.com/content-items/reuse-sections)
- [Media is now course-owned (product update, 10 Jun 2026)](https://www.easygenerator.com/en/product-updates/media-is-now-course-owned/)
- [Product updates index](https://www.easygenerator.com/en/product-updates)
- [A smarter, more flexible course builder (2 Feb 2026)](https://www.easygenerator.com/en/product-updates/a-smarter-more-flexible-course-builder/)
- [Your AI co-author is here (5 Dec 2025)](https://www.easygenerator.com/en/product-updates/your-ai-co-author-is-here/)
- [Product updates June 2026](https://www.easygenerator.com/en/blog/product-update/product-updates-june-2026/)
- [Product updates May 2026](https://www.easygenerator.com/en/blog/product-update/product-updates-may-2026/)
- [Editor improvements April 2026](https://www.easygenerator.com/en/product-updates/editor-improvements-april-2026/)
- [Editor improvements March 2026](https://www.easygenerator.com/en/product-updates/editor-improvements-march-2026/)
- [Product updates December 2025](https://www.easygenerator.com/en/blog/product-update/product-updates-december-2025/)
- [Easygenerator pricing page](https://www.easygenerator.com/pricing) (no figures shown)
- [easygenerator-plugins 2.1.10 (npm registry; review plugin code, Jan 2018)](https://registry.npmjs.org/easygenerator-plugins)
- [eLearning Authoring Revisited (eLearning Industry, Kasper Spiro, 2 Apr 2013, updated 12 May 2021)](https://elearningindustry.com/elearning-authoring-revisited-learning-objectives-adaptive-elearning)
- [Toolkit: Easygenerator, what a difference five years make (Learning Guild, Joe Ganci, 23 Feb 2016)](https://www.learningguild.com/articles/toolkit-easygeneratorwhat-a-difference-five-years-make) (independent)
- [How to create the perfect course (vendor PDF, uploaded Nov 2022)](https://www.easygenerator.com/wp-content/uploads/2022/11/009-EN_How-to-create-the-perfect-course.pdf)
- [Authoring tool comparison: Easy Generator vs dominKnow ONE (dominKnow, 7 Apr 2026)](https://dominknow.com/blog/authoring-tool-comparison-easy-generator-vs-dominknow-one) (competitor)
- [EasyGenerator (Tufts ETS)](https://sites.tufts.edu/ets/?p=4185) (independent)
- [Easygenerator on dev.to (feed)](https://dev.to/feed/easygenerator)

Re-opened and re-verified 2026-11-27 (first opened 2026-11-22): [Help center index (llms.txt)](https://help.easygenerator.com/llms.txt); [XLIFF 1.2 export and import](https://help.easygenerator.com/en/articles/2929564-xliff-1-2-export-and-import.md); [Export SCORM/xAPI](https://help.easygenerator.com/en/articles/2600495-export-a-scorm-xapi-package-and-publish-it-to-your-lms.md); [Copy sections between courses](https://help.easygenerator.com/en/articles/16627773-copy-sections-between-courses.md); [Manage course versions](https://help.easygenerator.com/en/articles/13514854-manage-course-versions.md); [What is a course?](https://help.easygenerator.com/en/articles/677380-what-is-a-course.md); [Learning Objective Maker](https://help.easygenerator.com/en/articles/1938285-learning-objective-maker.md); [Question Pool](https://help.easygenerator.com/en/articles/13004583-question-pool.md); [Roles](https://help.easygenerator.com/en/articles/5939047-roles-in-easygenerator.md); [EasyAI (help, 18 Aug 2026)](https://help.easygenerator.com/en/articles/7328985-easyai); [EasyAI agent page](https://www.easygenerator.com/en/features/easyai-agent/); [EasyTranslate multi-language](https://help.easygenerator.com/en/articles/11426294-easytranslate-multi-language-authoring-and-publishing.md); [Share a course with reviewers](https://help.easygenerator.com/en/articles/677402-how-to-share-a-course-with-reviewers.md); [PricingSaaS](https://pricingsaas.com/companies/easygenerator); [Capterra](https://www.capterra.com/p/129281/Easygenerator/reviews); [G2](https://www.g2.com/products/Easygenerator/reviews).

Opened 2026-11-22 (Nov 22 review, kept): [EasyAI features page](https://www.easygenerator.com/en/features/ai); [AI features overview](https://help.easygenerator.com/en/articles/11032480-ai-features-overview); [Start collaborating](https://help.easygenerator.com/en/articles/2793779-start-collaborating-with-easygenerator.md); [Organization templates](https://help.easygenerator.com/en/articles/7055176-organization-templates-for-courses.md); [Easygenerator LMS overview](https://help.easygenerator.com/en/articles/3534169-easygenerator-lms-overview.md); [Results tracking options](https://help.easygenerator.com/en/articles/3828496-results-tracking-options.md); [Meet the new editor (May 2025)](https://www.easygenerator.com/en/blog/product-update/meet-the-new-editor-of-easygenerator/); [Editor update Q1 2026](https://www.easygenerator.com/en/blog/product-update/easygenerator-editor-update-q1-2026/); [About Easygenerator](https://www.easygenerator.com/en/about-easygenerator); [Employee-generated learning: creation](https://www.easygenerator.com/en/blog/employee-generated-learning/creation-empowering-employees-to-generate-and-share-their-own-content/); [Easygenerator vs. Articulate](https://www.easygenerator.com/en/comparison-lp/); [Use learning objectives (blog)](https://www.easygenerator.com/en/blog/e-learning/use-learning-objectives/); [cmi5: what it is (blog, Feb 2025)](https://alpha.easygenerator.com/en/blog/results-tracking/cmi5-what-it-is-and-why-you-need-it/); [eLearning authoring revisited (AMP)](https://elearningindustry.com/elearning-authoring-revisited-learning-objectives-adaptive-elearning/amp); [Rise 360 vs. Easygenerator, CommLab India](https://www.commlabindia.com/blog/rapid-elearning-articulate-rise-easygenerator-comparison); [GetLatka](https://getlatka.com/companies/easygenerator); plus the sources above re-verified today.

Failed: [eLearning Industry advertiser copy](https://elearningindustry.com/advertise/elearning-marketing-resources/blog/elearning-authoring-revisited-learning-objectives-adaptive-elearning) (client error); a 2011 elearninfo247 review (redirects to an unrelated site); GitHub raw probes for Easygenerator repos (404, likely private or removed).
