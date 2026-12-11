Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#3e4b16f0-c0d3

# Review: 360Learning

360Learning (360Learning SA, Paris and New York) · as of 2026-11-29 (originally reviewed 2026-11-21; backfilled to v2 2026-11-29) · reviewer: Claude · depth: Full · tool type: 1. Block/rapid authoring (authoring inside an LMS/LXP) · basis: desk research; hands-on no; Amos's notes no · 60 sources opened (23 carried over, 37 new; 9 carried pages re-opened) · evidence tier: A (public API v2 OpenAPI specs, help center, release notes 2022–2024, plus independent G2, Capterra, Brandon Hall and press)

**Expected idea:** A collaborative learning model where subject-matter experts across the company author and maintain courses, and L&D orchestrates rather than produces: the strongest SME-first counterpoint to designer-first tools. · **Held?** Partly. SMEs author, but the orchestration tools are thin: project review ends with "Complete review", not an approval, and Projects needs the top plan. L&D's real lever is group AI policy and catalog automation. · **Matches queue description?** Yes, though the vendor now leads with "AI-driven LMS".

## 1. What's different here

- **Versions as labels on a live course, recorded on every attempt. Extends P-38.** Authors release a version with notes (up to 20; enabled on request). The API stores `currentVersionNumber` on the course and `versionNumber` plus `lang` on each attempt (`CourseStatDTO`), which few type-1 tools can do. But edits go live without a release: learners "always get the most recent applicable changes, whether or not those changes were released as a new version" (help). A learner part-way through a path keeps the first-attempt version until they retry. So the number is an audit label, not a pointer to the content seen (Claude's inference). SCORM courses can't be versioned.
- **Most instructive failure: releasing a version wipes the feedback loop. Extends P-20.** A release resets every activity's reactions and comments, empties the forum and zeroes per-question stats; the help says to handle open comments first. The tool's best idea (learner "Outdated" flags routed to the authors' Feedback Inbox) collides with its audit feature.
- **Organization policy that every AI generation reads, with a compliance refusal. New (P-92).** Group admins set culture (tone, formatting, language variant, glossary), pedagogy (plan, maximum duration that sets the number of cheat sheets, takeaways, questions per activity) and compliance (sections of prompt text, built-in templates). Under compliance the AI adds legal references, underlines non-compliant parts of uploaded documents, and stops generation with an error when an instruction "directly" contradicts a rule (help, undated; compliance tab Nov 2023). Other reviewed tools keep org guidance as unchecked prompt text.
- **A demand-to-staffing chain as records. Extends P-16.** Any user posts a learning need; others upvote, volunteer and suggest experts. "Launch Project" links the need to a project and shows the volunteers while the team is picked. Admins set its status by hand (seven values, from new to discarded; `LearningNeedDTO`). The link stops at the project: no objective or course inherits from the need.

*If 360Learning disappeared,* the clearest shipped SME-first chain (demand, staffing, authoring, learner flags) governed by AI policy rather than design records would be lost.

## 2. Snapshot

A cloud LMS/LXP with built-in authoring, sold on SMEs writing and maintaining courses while L&D sets guardrails. Mid-size and enterprise L&D teams buy it (2,500+ customers, vendor); it competes with LMS suites, not Storyline.

## 3. Baseline check

Type 1, Block/rapid authoring. No review lens exists for type 1.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Block library incl. knowledge checks | Present | 10 scored plus 2 opinion types |
| Theme plus brand kit | Partial | Group branding only |
| SCORM/xAPI output; link or embed | Missing (native courses) | Delivery stays in the platform |
| Review link without account | Missing | Reviewers are group users |
| Version list with restore | Partial | History with notes; no restore found; 20 cap |
| AI draft, questions, translation | Present | |
| Languages as variants in one course | Present | |
| Update without re-upload | Present | Live LMS |
| Accessibility claim | Present | Help lists inaccessible types |
| *Usually missing:* term values, rules | Missing | Glossary feeds AI and translation |
| *Usually missing:* linked reuse with override | Partial | Linked questions, no override |
| *Usually missing:* objectives as records | Missing | Skills tag courses and paths |
| *Usually missing:* author-time checks | Partial | AI compliance check at generation |
| *Usually missing:* open source export | Missing | Owner-only JSON platform export |

**Beyond the baseline:** learner flags routed to authors (P-20); attempts that carry a version; needs → projects; manager-validated skills; positioning quizzes that waive path steps; a read-only MCP server.

## 4. Facts

- **Vendor:** founded 2013; CEO Benjamin Marchal since Jan 2025; $242M raised (TFN, Jul 2025). ARR "nearly $80 million" (Brandon Hall, 24 Jun 2026, vendor figures). €1.8M France 2030 grant for AI skills work (Jul 2025).
- **Pricing (rechecked 29 Nov 2026, unchanged):** Team $8 per user per month, up to 100 users; Business and Enterprise quoted.
- **Market signals (29 Nov 2026):** G2 4.6/5 (662); Capterra 4.7/5 (525). No 2025–26 layoff or M&A news in English or French searches (result lists only).
- **Stack and API:** Vue.js, Node.js, MongoDB (Feb 2024 brochure). API v2 (OAuth 2.0, spec v147); v1 deprecated, working "until mid-2027".

## 5. Data model

Built from the API v2 OpenAPI specs (core, bulk, webhook), the help center and release notes. Course content (activities, questions) and version records are not in the API.

```
Group {_id: ObjectId, branding, media}                                         [API]
  catalog / library ← content IDs (course | path | path-session)               [API]
  AI generation policy: culture {tone, formatting, language variant, glossary}
                        pedagogy {plan, title/summary rules, max duration, takeaways, questions/activity}
                        compliance {sections of prompt text; templates}       [help]
Course {_id, type native | "elearning standard" | external, name, description, duration,
        authorId, coAuthorIds[], groupId, sourceLang, defaultLang,
        status published | archived | deleted, currentVersionNumber, collaborativeLearning,
        modifiedAt (not bumped by translation or archiving),
        translations[] {lang, published, translatorIds[], translatedFields{name, description}},
        tags[] {tagId, source native | integration}}                           [API]
  activities[]: cheat sheet | media | document | eLearning file | question     [help; not in API]
    Question {type; correction; "Keep link" → origin question, edits flow both ways}   [help]
    reactions {like, learned, useful, outdated*, question*, notUseful}  *comment required
      → forum post → Feedback Inbox task; resolved → flag cleared             [help, release notes]
  versions[≤20] {number, releasedAt, creator, notes, eLearning file}          [help]
  skills ← "Skills added to courses" webhook                                   [API]
CourseStat (one attempt) {_id, courseId, userId, versionNumber, lang, progress, score,
        timeSpent, firstActivityAt, completedAt, pathId?, pathSessionId?}      [API]
Path {_id, name, authorId, coAuthorIds, groupId, sourceLang, defaultLang, status,
      options {linearProgression, mandatoryReplay, lockStats, …}, translations[],
      steps[≤300] {_id, type course | assessment | classroom | email | path | program |
                   slackMessage | teamsMessage, options}}                      [API]
  course step options {optional, minScore, attemptsLimit, timeLimit, availability}
  positioning quiz {attemptsLimit = 1, thresholds[] {thresholdValue, waivedStepIds[]}}   [API]
  PathSession {instructorIds, audiences, enrollments, user stats}              [API]
LearningNeed {_id, groupId, authorId, name, status (7 values), questions[] {title, answer},
              suggestedExpertIds[], volunteerIds[]}                            [API]
Project {_id, name, completed, groupId}  + team, phases with tasks, linked need,
        courses, outline items, project-scoped reviewers                       [API; help]
Tag {_id, name, isMain, externalId}       — called "skills" until Jul 2024     [API; release notes]
Skill {_id, name, status, parents[] (skills or libraries, no cycles), translations[],
       externalId, libraryId};  Job {skills with expected qualifier value and weight}   [API; help]
Power (user × skill) {status toAssess | pendingValidation | validated,
       qualifiers[] {singleChoice | multiChoice | text | number | date}}       [API]
```

- **Relations:** ID references throughout (from API). Skills attach to courses and paths, never to questions (help). Programs survive only as a step type.
- **Identity:** ObjectIds on every exposed entity, plus `externalId` on tags, skills and external courses (from API). Activity identity isn't exposed; duplicates carry no lineage.
- **Versioning:** per course, author-declared, at most 20; content isn't frozen per version. No webhook fires on a course edit or release; course events are attempt closed and skills added or removed (webhook list).
- **Variants:** languages inside course and path records, each with a published flag and translators; reordered or removed answers keep stale translations, and no stale flag is documented (help).
- **Design context:** no record. Nearest hooks: description, tags, skills, group AI policy. The AI builder's objective is a prompt paragraph and isn't stored (help).

## 6. How it works

- **Authoring:** direct editing, or AI generation (prompt plus optional document → outline refined in AI Companion → 3–10 cheat sheets with questions).
- **Review:** in a project, reviewers (any group user) leave internal comments per activity and click "Complete review", which closes a task. No approval state or publishing block found. Projects need the Champion plan (others get 2 per group).
- **Output:** platform, mobile and offline; read-only MCP server (Ping, Search catalog; on request).
- **AI:** generation, suggested questions, translation, AI grading of open answers ("Smart Review", Jul 2025), roleplay; AI Companion modes Search, Analysis, Execution, Coaching. Action Mode is catalog-only (share, tag, authors, archive), with revert.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Linked questions edit both ways; duplicates are copies |
| Updating a delivered course (and learner progress) | Edits go live; a started path learner keeps the first-attempt version; forced replay means copying the course |
| Localization and variants | Languages in one course; AI, manual or XLIFF; no stale flag |
| Identity of items and records | ObjectIds on courses, paths, attempts, needs; activities unexposed |
| How AI writes reach content | Generation makes a draft; Action Mode applies live with revert |
| How review or sign-off binds to content | Activity comments; "Complete review" closes a task; no version pin |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Author | SME; L&D sets AI policy | Throughput | Design reasoning has no home | Homepage; help |
| Structure | Author's; AI policy sets counts | Low floor | No objective slot | AI help |
| Reuse | Copy; two-way linked questions | Course independence | Links have no master | Release notes 2023 |
| Change | Live one-off edits | No export cycle | Version label ≠ content seen | Version help |
| Feedback vs. audit (added) | Release resets feedback | Clean per-version stats | Open flags lost | Version help |
| AI role | Generates, checks compliance | Policy without line review | Accuracy unmeasured | AI help |
| Scope | Platform | Distribution | No exit format | Download help |

## 8. Reversals and removals

Checked: Release Notes 2022 and 2023, Web Release Notes 2024 (no public web notes for 2025–26 found), the API changelog index and v1 migration page, product-update posts (2025–26).

- **R-72 · course duplicates unlinked (1 Feb 2023).** Duplicates became standalone instead of "staying tied to the original course (and having the frustrating dependencies that come along with that)". Claude's read: the same move as Easygenerator (R-01); a link between copies with no override or history gets cut.
- **R-73 · Programs retired for Paths.** Paths left beta 30 Nov 2022; new platforms had no programs from 28 Jun 2023; program sessions had to end by 31 Mar 2024; a Path Migration Report (4 Dec 2024) maps each path to its program. No reason stated. Claude's read: two sequencing objects merged into one with typed steps and sessions, through a forced migration with a mapping report.
- **R-74 · "skills" renamed "tags" (10 Jul 2024)** so the eLamp-based Skills (libraries, jobs, qualifiers, validated assessments; Apr–May 2024) could take the name. Data Connect's "Skills" tables gave way to "Tags", old ones removed 14 Oct 2024. No reason stated. Claude's read: labels and a competency model shared one name, and splitting them broke stored data and consumers.
- **Model swaps behind fixed names** (24 Jan and 19 Dec 2024, the second "less costly"). Extends R-32.
- **No R-number:** API v1 deprecated (2025); positioning drift to "AI-driven LMS built for Enterprise growth" (homepage, Nov 2026), undated.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Release labels on attempts; content not frozen | Version help; API |
| 1f | Lock-in | Native courses can't become SCORM | Download help |
| 6 | Review reverse-engineers design | Per-activity comments, then "Complete review" | Project review help |
| 7 | Exported assets not editable | Learner flags on the live activity | Feedback Inbox help |
| 8 | Objectives unused | A prompt paragraph; skills tag courses only | AI help |

Nothing notable on: 1b–1e, 1g, 2, 3 (no alignment exists), 4, 5, 9, 10.

## 10. Distribution and standing

Channel: different buyer (L&D buying an LMS with SME authoring included) plus HR-suite partnerships (SAP, Workday). Growth from about $10M to nearly $80M ARR (vendor figures); the Nov 21 hypotheses (bundling, workflow over authoring power) stand.

## 11. What users say

- **Praise:** SME-friendly authoring; AI course creation (G2, Jul 2026); learner outdated flags (G2, Oct 2026); localization (Capterra, Oct 2026).
- **Complaints:** reporting (Capterra, Nov 2026); export limits (Capterra, 13 Nov 2026); resetting a learner's SCORM version needs a ticket (Capterra, Oct 2026); translated modules shown as separate paths (G2, Nov 2026); AI search got weaker (G2, Oct 2026).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** new P-92. Extends P-38, P-20, P-16, P-01, P-56, P-73, P-24. Adds R-72, R-73, R-74; extends R-32.
- **Pitfalls:** version labels that don't pin content; releases that erase open feedback; one name for labels and competencies; links with no master side.
- **Feature scope candidates:**
  - Release labels over per-save revisions, with learner records on the revision and open flags carried across releases · Later, designed for in v1 · both failure modes shown here.
  - Org generation policy as typed records (culture, pedagogy, compliance) read by AI and Lint, refusals stored as findings · Later, designed for in v1 · P-92 works only at generation.
  - Test-out that waives steps by objective, not step ID · Later · positioning quizzes show demand.
- **ADR candidates:** release vs. revision in learner records · Armature · `versionNumber` alone can't say what a learner saw. Tags and objective or competency records as separate types · Armature · R-74. Kept, strengthened: feedback signals tied to an entity revision · Armature.
- **Open questions (new evidence):** *Who authors:* the SME-first leader governs through AI policy; human review ends without sign-off. *Reuse by reference:* another link between copies removed (R-72). *Generation inputs as records:* the objective is a prompt paragraph.

## 13. Gaps

- No hands-on access, export or API key: activity and question schemas, version contents and XLIFF unit IDs remain unseen.
- Undated: the versioning launch, the compliance-refusal wording, the project review article; no public 2025–26 web release notes found.
- Unverified: whether review can block publishing; where-used for linked questions; refusal accuracy; Looop's fate; headcount (not rechecked).
- The core OpenAPI spec was read in windows through a summarizer, not line by line.
- Interviews with an L&D validator and an SME author would show whether versions, projects and compliance policies are used.

## 14. Sources

New, accessed 2026-11-29:
- [360Learning API v2 introduction](https://360learning.readme.io/docs)
- [API changelog index](https://360learning.readme.io/changelog) and [page 2](https://360learning.readme.io/changelog?page=2)
- [API changelog, 18 Nov 2026](https://360learning.readme.io/changelog/2026-11-18)
- [OpenAPI specifications index (v147)](https://360learning.readme.io/openapi)
- [Core API OpenAPI spec](https://360learning.readme.io/openapi/core-api.json)
- [Bulk API OpenAPI spec](https://360learning.readme.io/openapi/bulk-api.json)
- [Plugin API OpenAPI spec](https://360learning.readme.io/openapi/plugin-api.json)
- [Docs index (llms.txt, incl. webhook events)](https://360learning.readme.io/llms.txt)
- [Why migrate from API v1 to v2?](https://360learning.readme.io/docs/api-v1-to-v2-migration-1)
- [About the 360Learning MCP server](https://360learning.readme.io/docs/mcp)
- [MCP tools reference](https://360learning.readme.io/docs/tools-reference)
- [Create a new version of a course (help)](https://support.360learning.com/hc/en-us/articles/36368237265300)
- [Course versioning (blog, updated 7 Sep 2026)](https://360learning.com/blog/product-update-course-versioning/)
- [Gestion des versions (blog FR, updated 16 Oct 2026)](https://360learning.com/fr/blog/mise-a-jour-produit-gestion-versions/)
- [Release Notes 2022](https://support.360learning.com/hc/en-us/articles/12887289850900-Release-Notes-2022)
- [Release Notes 2023](https://support.360learning.com/hc/en-us/articles/22301469653780)
- [Web Release Notes 2024](https://support.360learning.com/hc/en-us/articles/33757739248020-Web-Release-Notes-2024)
- [Review a project course (help)](https://support.360learning.com/hc/en-us/articles/4416209057172)
- [Create a project (help)](https://support.360learning.com/hc/en-us/articles/360059839252)
- [Create or edit a project course (help)](https://support.360learning.com/hc/en-us/articles/8811000510612)
- [Projects Tool (blog, updated 17 Jun 2026)](https://360learning.com/blog/projects-tool/)
- [Change the status of a learning need (help)](https://support.360learning.com/hc/en-us/articles/43099155362068-Change-the-status-of-a-learning-need)
- [Skills glossary (help)](https://support.360learning.com/hc/en-us/articles/37188399136788-Skills-glossary)
- [Validate skill assessments (help)](https://support.360learning.com/hc/en-us/articles/25968260692500-Validate-skill-assessments)
- [Download a course (help)](https://support.360learning.com/hc/en-us/articles/360030087352)
- [Technical documentation brochure v6.3 (Feb 2024, help attachment)](https://support.360learning.com/hc/en-us/article_attachments/25286707732116)
- [Product updates tag page](https://360learning.com/blog/tag/product-updates/)
- [AI Smart Review (blog, 11 Jul 2025, updated 17 Jun 2026)](https://360learning.com/blog/product-update-ai-smart-review/)
- [Prompt engineering in the AI Content Builder (blog, updated 7 Sep 2026)](https://360learning.com/blog/l-and-d-prompt-engineering/)
- [One-click AI translations (blog, updated 7 Sep 2026)](https://360learning.com/blog/360learning-ai-translations/)
- [Guide to AI-powered course authoring (blog, updated 13 Oct 2026)](https://360learning.com/blog/product-authoring-tool/)
- [Compagnon IA, tous modes (blog FR, updated 31 Jul 2026)](https://360learning.com/fr/blog/mise-a-jour-produit-companon-ia/)
- [360Learning homepage](https://360learning.com/)
- [TFN: 360Learning €1.8M AI grant (23 Jul 2025)](https://techfundingnews.com/360learning-ai-skills-crisis-funding-europe/) (independent)
- [tech.eu: 360Learning acquires eLamp (9 Oct 2023)](https://tech.eu/2023/10/09/360learning-acquires-elamp-to-boost-upskilling-and-reskilling-market-presence) (independent)
- [Business Wire: 360Learning integrates with Workday Learning (13 Nov 2025)](https://businesswire.com/news/home/20251113372917/en/360Learning-Integrates-with-Workday-Learning-to-Transform-Enterprise-Learning-Experiences)

Carried over, accessed 2026-11-21 (marked items re-opened 2026-11-29):
- [AI Content Builder (authoring tool)](https://360learning.com/product/authoring-tool/)
- [360Learning Pricing](https://360learning.com/pricing/) (re-opened)
- [Add a question to a course (help)](https://support.360learning.com/hc/en-us/articles/115001513506) (re-opened)
- [Create a course using AI (help)](https://support.360learning.com/hc/en/articles/18756214814228) (re-opened)
- [AI course creation guidelines (help)](https://support.360learning.com/hc/en-us/articles/32484618596498) (re-opened)
- [Update outdated activities (help)](https://support.360learning.com/hc/en-us/articles/4402561621780-Update-outdated-activities)
- [Track course impact with the reaction score (help)](https://support.360learning.com/hc/en-us/articles/360056263611)
- [Create a learning need (help)](https://support.360learning.com/hc/en-us/articles/360041650032)
- [Translate a course (help)](https://support.360learning.com/hc/en-us/articles/41554975559700) (re-opened)
- [Create a course by importing an eLearning file (help)](https://support.360learning.com/hc/en-us/articles/38322663301268)
- [Reactions blog post](https://360learning.com/blog/reactions/)
- [How to Scale Learning With Internal Experts as Course Creators](https://360learning.com/blog/scale-learning-internal-experts-course-creators/)
- [AI Companion Action Mode (blog, updated 5 Oct 2026)](https://360learning.com/blog/product-update-ai-companion-action-mode/) (re-opened)
- [Business Wire: AI Companion launch (Oct 2025)](https://businesswire.com/news/home/20251001382117/en/360Learning-Launches-AI-Companion-to-Transform-LD-With-Intelligent-Learning-Partner)
- [Business Wire: Benjamin Marchal appointed CEO (Sept 2024)](https://www.businesswire.com/news/home/20240918967919/en/360Learning-Appoints-Benjamin-Marchal-as-CEO-Founder-Nick-Hernandez-to-Chair-the-Board)
- [UNLEASH: 360Learning acquires Looop for $20M](https://unleash.ai/hr-technology/news/360learning-acquires-looop-for-20m)
- [Built In: stability and growth](https://builtin.com/company/360learning/faq/stability-growth)
- [Brandon Hall: Collaborative Learning Has Grown Up (24 Jun 2026)](https://brandonhall.com/collaborative-learning-has-grown-up-and-360learning-is-proof/) (re-opened)
- [SchoolMaker: 360Learning pricing 2026](https://schoolmaker.com/blog/360learning-pricing)
- [PricingSaaS: 360Learning](https://pricingsaas.com/companies/360learning)
- [G2 reviews](https://www.g2.com/products/360learning/reviews) (re-opened)
- [Capterra reviews](https://www.capterra.com/p/230567/360Learning/reviews/) (re-opened)
- [Training Industry: Employee-generated learning content (Sept 2024)](https://trainingindustry.com/articles/content-development/employee-generated-learning-content-is-a-must/)

Failed: direct download of the OpenAPI spec from the shell (proxy 403; read through WebFetch instead); centre-inffo.fr article on eLamp (robots unreachable); Wayback Machine snapshot of the 2024 homepage (blocked).
