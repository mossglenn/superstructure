Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#341aab04-0548

# Review: Coursebox

Coursebox (Coursebox Pty Ltd, Adelaide, Australia) · as of 2026-12-01 · reviewer: Claude · depth: Light · tool type: 16. AI-native content generators (third review, after Mindsmith and Docebo Creator; settles the provisional baseline) · basis: desk research; hands-on: no; Amos's notes: no · 22 pages opened · evidence tier: A, borderline (primary help center, changelog, pricing and API guide, plus one independent source: Capterra, 99 reviews, page 2 read; no G2, Reddit or E-Learning Heroes evidence found)

**Expected idea:** Speed-first AI course generation; quick comparison with Mindsmith (SCORM and LTI, AI grading and an AI tutor, no stored objectives seen) · **Held?** partly. Speed-first holds, and so do SCORM, LTI, AI grading and the tutor. But two things moved in Oct 2026: generated text can now carry numbered references to source documents (file name and page), and generation settings persist as named, reusable "setups." Objectives appear on the landing page (May 2026) and each page is "written to a clear learning goal" (Oct 2026), but no doc says either is a stored field, and nothing reads them · **Matches queue description?** yes. Also an LMS: white-label portals, groups, gamification, payments.

## 1. What's different here

1. **Per-fact source references generated with the content (New; a type-16 "usually missing" item found partly shipped).** Vendor says (changelog, 22 Oct 2026): optional settings add numbered web citations with links, and label document-sourced facts with "the file name and page" (changelog wording). Learners see numbered references (hover and References-list behaviour is not described in the changelog text; unverified). Two toggles (show web references, on by default; show references to your documents, off by default) sit in Course Setup and in course settings, and the course-settings help says changing them "only changes what learners see. It doesn't rewrite any course content." So the references appear to be stored in the content whether shown or not (Claude's inference from the toggle wording; storage format unverified). This is the first reviewed type-16 tool with a documented claim-level citation mechanism. Mindsmith's homepage claims "source-backed content with citations," but its docs describe no mechanism. The limits: nothing says a reference survives an AI Editor rewrite or a manual edit, or that anything checks the cited page supports the claim (P-22: "quote found" vs. "claim supported").
2. **Named generation setups: inputs persist, but only forward (Extends P-92).** Course Setup (6 Oct 2026) saves a named bundle: learner level, tone, text per page, page content (including "Structure + Titles only," which spends no credits), interactivity and assessment difficulty, media switches, sources (web search, reference display), AI tutor and theme. A setup is chosen at each new course. This answers part of the lens question "which inputs persist": audience level, difficulty and grounding switches outlive the prompt. But the docs describe no way to reapply a setup to an existing course, and no record that a course was built with setup X. Objectives and outcomes are not among the fields: the help says to put "audience, goals, and key topics" in the prompt text. Compared with 360Learning's group policy (P-92), this is user-level and structured, not org-level prose, and has no compliance check.
3. **The vendor hands alignment checking to an outside AI agent (instructive; bears on problems 3, 8 and 10).** For Australian RTOs, Coursebox builds from a Unit of Competency URL on training.gov.au (elements, performance criteria, knowledge evidence). Its own guide (21 Oct 2026) calls the one-step course "earlier output, not recommended" and recommends this instead: export the five-document RTO package, finalise "the Word documents and the mapping" (use "Claude or ChatGPT to check them against the unit, or work with a trainer, compliance lead or instructional designer"), rebuild with "Strict Import" so headings become sections and pages, then run a gap check with Claude in Chrome in learner view against the knowledge evidence and performance criteria. The mapping is finalised outside the platform alongside the Word documents (vendor says; its format isn't stated, and whether any criterion-to-page link is stored is undocumented). A framework with stable identifiers goes in by URL, and the links come out as prose plus a manual or agent re-check. Claude's read: the clearest evidence so far that type-16 users need a coverage check, and that the generator doesn't keep the structure to run one.
4. **Derived outputs go stale by documented design, now including the tutor (Extends R-53).** The AI tutor page says to "Retrain it from the course editor whenever you update your material"; until then it answers from the old version (Claude's reading). Dynamic SCORM picks up most content edits, but the package must be re-exported when the course structure changes. Self-hosted SCORM is a snapshot (help suggests writing a version or date on the cover page so trainers can tell copies apart). No stale flag is documented for any of these.

**Most instructive failure:** the self-hosted package drops five features at once: listen mode, short-answer questions, assignment submissions, discussions and the AI tutor, plus any embedded third-party SCORM. A limitations dialog lists them before download (Jun 2026), which is a small instance of P-104 (per-standard loss accounting). That makes three of three type-16 tools whose static package removes the AI pedagogy (Extends P-37).

## 2. Snapshot
Coursebox is a browser-based AI course generator with a built-in, white-label LMS (portals, groups, paid memberships, badges and pathways, reports). It sells to small training companies, RTOs and corporate teams on a free tier and self-serve plans, and claims 300,000+ courses and 1,000+ paying customers (history page).

## 3. Baseline check (type 16)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Generation from prompt plus documents, outline first | Present | Plan in chat, outline at left with each page labelled Knowledge, Practice or Assessment; nothing is written before "Generate course" (help, Nov 2026). Approval is implicit |
| Chat edits in place, plus block editor | Present | AI Editor scoped to page, section or whole course, with Annotate (mark text, image, block or field to attach to the request; Oct 2026); Visual Editor (Oct 2026) |
| AI questions; AI grading of open answers | Present | Four marking modes, including "AI drafts, a facilitator approves"; rubric criteria and weights required for AI feedback; audio answers graded by rubric (Aug 2026) |
| AI images, narration, avatar video | Present | One line: AI images, avatar video from one photo, presentation-to-video, Azure OpenAI stated for the tutor |
| One-click translation into linked language versions | Partial | "Whole-Course Translation" is one AI Editor request (Oct 2026); no linked language versions documented. Learner-side Google Translate widget (option to hide it added May 2026) |
| Brand kit or org theme | Present | Per-course colours (Dec 2025), portal branding (Pro), theme inside a saved setup; live-rule behaviour undocumented |
| SCORM plus hosted link, often dynamic | Present | Dynamic SCORM (Creator plan) and self-hosted SCORM (Pro); SCORM 1.2/2004 with a single 2004 implementation; LTI 1.3 provider with grade passback (Aug 2026); no xAPI (FAQ) |
| Credit-metered AI | Present | Creator 6,000 credits a year; Pro 84,000 per admin; tutor messages metered separately |
| Draft state and reviewer comments | Partial | Drafts, page-level version history with recover, recycle bin; no reviewer comments documented (Annotate is for AI requests); a Sep 2025 Capterra review notes no team collaboration |

**Usually missing, item by item:** objectives that items link to and checks read: missing (objectives on the landing page and a per-page learning goal, storage undocumented). Claim-level citations: **partly found** (section 1, item 1). Stored generation provenance: missing (setup used, model and prompt not recorded on the course). AI changesets with per-change accept: missing ("every change the AI Editor makes can be undone"; no preview or accept). Persistent rules or term values: missing. Open, re-importable source: missing (PDF, HTML, SCORM out; the package holds `course.js`, format unverified). Independent evidence of quality: partial (99 Capterra reviews, about usability and speed, none on learning effect). Dependency records for derived outputs: missing (tutor retrain, re-export). Declared fidelity kept through generative AI: partial ("Strict Import" vs. "Convert into a Course" is a chat request, not a stored setting; Document to Course "keeping your outline and titles," Oct 2026).

**Beyond baseline:** built-in white-label LMS with multi-tenant portals (Enterprise); intake from a framework URL (training.gov.au units); AI drafts with facilitator release; named generation setups. **Lens applied:** depth on persistent inputs, AI write path, grounding, exits and the changelog; media in one line.

## 4. Facts
- **Maturity:** founded Aug 2021; rebuilt around AI after ChatGPT (late 2022); AI creator launched May 2023; US$750k seed (Purpose Ventures, Sep 2025); "Coursebox 2.0" agent-based (2026); version label 2.4 on Oct 2026 entries. Founder's earlier LMS, Opentute (2015), was shut down (history page).
- **Pricing (2026-12-01):** Free (150 one-time credits; 3 mini courses of 5 pages); Creator, Pro and LMS prices not shown in the page text; Enterprise custom with a minimum two-year term. Unlimited learners on all plans. The API is a paid add-on on LMS and included in Enterprise; MCP is "coming soon" (homepage, AI LMS page).
- **Output and format:** dynamic and self-hosted SCORM 1.2/2004, LTI 1.3, PDF (v2, Mar 2026), HTML. No xAPI. The API covers users, enrolment, course lists, course details and page ("Activity") content reads; the FAQ says pushing results is not supported. Closed source format.

## 5. Data model

```
Portal (white-label tenant; Enterprise: many) {branding, domain, login page,
        email templates, security policy, roles Creator|Admin|Learner}       [documented]
  Saved Setup {name, writing{learner level, tone, text per page, page content},
        interactivity{interactive, assessment difficulty},
        media{extract images, AI images, YouTube}, sources{web search,
        show web refs, show doc refs}, tutor, theme}                        [documented]
  Course chat (saved, resumable; prompt memory within the session)          [documented]
  Course {title, description, cover, duration, objectives?, summary, skills
        (shown on landing page), settings{grading method, pass grade, points,
        enrolment length, restart, references toggles}, prerequisites[],
        theme, tutor{name, image, personality, sources[], restrict-to-sources},
        version label?}                                                     [documented; objectives field format unverified]
    Section -> Page ("Activity" in the API) {role Knowledge|Practice|
        Assessment (outline label), learning goal? , blocks[], references[]} [documented; goal storage unverified]
      Block {text | quiz (MC, open answer, scenario, drag-drop) | assignment |
        HTML/JS | video | flashcards | scenario | ...}                       [documented]
        Assignment {who marks: AI instant | AI draft + facilitator |
          facilitator | feedback only; rubric{criteria, weights}; scale
          % | satisfactory; pass mark; submission limit}                    [documented]
      Reference {n, source: web URL | document file + page}                 [documented in changelog; record shape unverified]
    Page version history (per page; recover replaces the page)              [documented]
  Learner data: progress, scores, time (dynamic SCORM reports to Coursebox) [documented]
Self-hosted SCORM: index.html, imsmanifest.xml, course.js, player.js, media/ [documented]
```

- **Enables:** the same audience, difficulty and grounding switches across many courses; source display decided per course without regenerating.
- **Prevents:** knowing which setup, sources or model produced a course; any objective-to-item query (no objective slot below the landing page is documented; Claude's inference).
- **Identity:** page IDs exist in the API (`/api/Activities/<id>`); whether they survive regeneration or translation is unverified. RTO criteria keep no identity inside the course.
- **Versioning:** per page only, with no course version; learner records don't point to a version.
- **Variants:** none documented beyond whole-course AI translation.

## 6. How it works
- **Authoring model:** prompt or documents → plan in chat → outline → generate → AI Editor and Visual Editor. Free-plan generation decides for you; paid plans ask decision prompts (for example a pass mark) with a suggested answer.
- **Design context:** objectives and goals in prompt prose; page roles (Knowledge, Practice, Assessment) in the outline; rubrics on assignments. Read by: the generator once; humans on the landing page. Nothing checks them.
- **AI writes and review:** applied directly, with undo; page version history; "AI drafts, a facilitator approves" gates grades, not content.
- **AI tutor:** trained per course on course content, uploads, YouTube transcripts and links; restrictable to uploaded material; must be retrained after content changes; whether objectives reach it is undocumented (Contrast P-82).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Saved setups apply to new courses only; duplicate course copies |
| Updating a delivered course | Dynamic SCORM plays the live course; structure changes need re-export; self-hosted is a snapshot |
| Localization and variants | One AI request translates the whole course; learner-side Google Translate |
| Identity of items and records | Page IDs in the API; reference record shape unknown |
| How AI writes reach content | Directly, undoable; Annotate scopes the request |
| How review or sign-off binds to content | No content review state; grade release by facilitator |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Scope | Generator plus LMS | One subscription; tutor and grading work live | AI features vanish in self-hosted packages | SCORM help |
| Change | Saved setups forward only | Consistent first drafts | No reapply, no record of what a course used | Generation help |
| Design context | Displayed (landing page), mapping outside the platform | Learners see objectives | Coverage checks outsourced to an outside agent | RTO guide |
| AI role | Generates; grades with optional human release | Speed; facilitator control on grades | No proposal step for content | AI Tools; grading help |
| Source grounding | References stored, display toggled | Traceable facts for learners | No support check; persistence through edits unknown | Changelog; settings help |

## 8. Reversals and removals
- **R-98: Simplicity-first → AI rebuild (vendor history page).** In 2022 the founders set aside AI course creation and aimed for course creation "as fast and intuitive as Canva"; after ChatGPT (late 2022) they rebuilt around generating courses from documents; launch May 2023. Lesson (Claude's read): positioning followed the model capability, not a design thesis.
- **R-99: Two form fields → chat agent plus structured setup (partial; pairs with R-31).** The Freshdesk help (last modified 16 Dec 2025) describes "Describe your Course" and "Describe your Learner" boxes, with outcomes inside the course description. The Course Agent (22 Oct 2026) moved generation into chat, and Course Setup (6 Oct 2026) turned learner level and difficulty into structured, saved fields. Unlike Mindsmith, audience became more structured; outcomes stayed prose in both versions. No stated reason.
- **Checked, none found:** the changelog (Oct 2025–Oct 2026) lists no removals; the Freshdesk help center has been superseded by support.coursebox.ai (date not found). MCP has stayed "coming soon" on the homepage (first date not found).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1b | Export after every change | Dynamic SCORM, except on structure changes | SCORM help |
| 1f | Lock-in | No source export, no xAPI, read-only content API; dynamic SCORM stops if the account lapses | Pricing; API guide |
| 8 | Objectives unused | On the landing page and as a per-page goal; nothing reads them | Changelog May and Oct 2026 |
| 10 | Syllabus drifts from activities | RTO mapping kept outside the platform; gap check delegated to an outside AI agent | RTO guide |

Nothing notable on: 1a, 1c, 1d, 1e, 1g, 2, 3, 4, 5, 6, 7, 9.

## 10. Distribution and standing
Free tier plus self-serve plans, with an Australian VET niche (training.gov.au intake, Arlo and aXcelerate integrations). Capterra 4.7 from 99 reviews is the only independent volume among type-16 tools so far.

## 11. What users say
Capterra (page 2, reviews dated Jul 2023–Mar 2026): praise for speed (a six-module course in under four hours, Dec 2025) and ease for non-technical users; complaints about generic content, a course summary drawn from an unrelated topic (Jan 2026; vendor promised a fix), rigid branding (vendor replied per-course colours added), credit limits on video, no team collaboration (Sep 2025), and a refused refund.

## 12. Implications for SuperStructure (all Claude's leans)
- **Cards:** P-111 (per-fact source references stored with generated content); extends P-92, P-27, P-37, P-104, R-53, P-24 (counter-model), P-82 (contrast).
- **Pitfalls:** objectives typed into a prompt and re-shown as text; a coverage check that only an outside agent can run; derived tutors and packages with no stale flag.
- **Feature scope:**
  - Source references as records linked to source document revision and span, with a separate "supports the claim" state · v1 lean (Later, designed for in v1) · cheap to generate, and they give reviewers a check point.
  - Named generation profiles recorded on the content they produced · v1 · the profile becomes provenance, and reapplying it becomes possible.
  - Framework intake by URL that keeps criterion identity (for example training.gov.au units) · Later, designed for in v1.
- **ADR candidates:** extends "Generation inputs stored as design records": the setup and reference toggles are the first commercial example of persisted inputs, and also show the missing half (no link from the course back to the setup).
- **Open questions:** new evidence for AI/MCP writes as revision-stated proposals (direct writes plus undo, third tool of three); for "evaluation tier on AI content" (references without a support check); for "hosted delivery vs dispatch" (self-hosted drops five features). New: should a source reference be a link to a source-document revision, and does it survive edits to the sentence it supports?

## 13. Gaps
No hands-on use. Unverified: whether objectives, the per-page learning goal and references are stored as fields or text; whether references survive edits; how whole-course translation stores languages; `course.js` structure; the reference record shape; prices for Creator, Pro and LMS (not in page text); whether the Claude logo on the AI LMS page means any integration. The API guide and xAPI FAQ show no year. Only one Capterra page read; G2, Reddit and E-Learning Heroes not found. Inferred parts of the data model: objective and goal fields, reference records, page identity across regeneration.

## 14. Sources
All accessed 2026-12-01.
- [Coursebox homepage](https://www.coursebox.ai)
- [What's new in Coursebox (changelog, support.coursebox.ai)](https://support.coursebox.ai/article/whats-new-in-coursebox)
- [What's New in Coursebox (Freshdesk, older entries)](https://courseboxptyltd.freshdesk.com/support/solutions/articles/51000513358-what-s-new-in-coursebox)
- [Help: Generation of course content (current)](https://support.coursebox.ai/article/generation-of-course-content)
- [Help: Generation of Course Content (Freshdesk, older)](https://courseboxptyltd.freshdesk.com/support/solutions/articles/51000491689-generation-of-course-content)
- [Help: How do I describe my course and learners? (Freshdesk, Dec 2025)](https://courseboxptyltd.freshdesk.com/support/solutions/articles/51000493596-how-do-i-describe-my-course-and-learners-)
- [Help: Use AI Tools & Elements](https://support.coursebox.ai/article/ai-tools-elements)
- [Help: Course editing](https://support.coursebox.ai/article/course-editing)
- [Help: Course setup (advanced settings)](https://support.coursebox.ai/article/course-setup-a-b7ag38qqhmit3mwsgdxml9oe)
- [Help: Dynamic SCORM and self-hosted SCORM explained](https://support.coursebox.ai/article/dynamic-scorm-and-self-hosted-scorm-explained)
- [Help: Offline learning with self-hosted SCORM](https://support.coursebox.ai/article/offline-learning-with-self-hosted-scorm)
- [Help: Assignment grading options](https://support.coursebox.ai/article/assignment-grading-options)
- [Help: RTOs, two ways to build eLearning from a Unit of Competency](https://support.coursebox.ai/article/rtos-two-ways-to-build-elearning-from-a-unit-of-competency)
- [Help: What Ask CourseboxAI can and can't do](https://support.coursebox.ai/article/what-ask-courseboxai-can-and-cant-do-4j0u74ull4ww5thd7a8phteq)
- [Help center home](https://support.coursebox.ai/)
- [Coursebox API Guide for Enterprise Clients (Freshdesk)](https://courseboxptyltd.freshdesk.com/support/solutions/articles/51000491921-coursebox-api-guide-for-enterprise-clients)
- [FAQ: Does Coursebox support xAPI export?](https://courseboxptyltd.freshdesk.com/support/solutions/articles/51000501224-does-coursebox-support-xapi-export-)
- [AI Tutor page](https://www.coursebox.ai/ai-tutor-chatbot)
- [AI LMS page](https://www.coursebox.ai/ai-lms)
- [Pricing](https://www.coursebox.ai/pricing)
- [History](https://www.coursebox.ai/history)
- [Capterra: Coursebox reviews, page 2](https://www.capterra.com/p/276074/Coursebox/reviews?page=2)

Failed or not useful: the help center home listed categories only, with no article links.

---
