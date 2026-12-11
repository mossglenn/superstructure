Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#e45e3a3a-9fa9

# Review: Mindsmith

Mindsmith (Mindsmith, Inc., Utah) · as of 2026-11-27 · reviewer: Claude · depth: Full · tool type: AI-native content generators (unbaselined; provisional baseline proposed here) · basis: desk research; hands-on: no; Amos's notes: no · 68 pages opened · evidence tier: B (deep primary docs; almost no independent evidence: 0 reviews on G2, Capterra and eLearning Industry)

**Expected idea:** An agent turns source material into courses and recasts designers as editors: the content-first contrast to backward design · **Held?** partly. The agent starts from sources and authors mostly edit, but it plans objectives first, keeps them on a storyboard and tags pages with them. What's missing is evidence: questions never link to objectives, and nothing checks them · **Matches queue description?** yes

## 1. What's different here

1. **Objectives outlive generation as page tags (Extends P-28).** Vendor says the agent runs brief → planning chat → storyboard (objectives plus a page plan in which "objective tags show which objectives each page supports") → build. Afterwards an Objectives side panel shows "the learning objectives tied to the current page" (help center). Coassemble drops `learningOutcomes` after generation and Easygenerator keeps objectives only as display text. Obojobo already stores objective tags on any node, but nothing displays them, and CourseCode keeps per-slide "contributes to" notes only as outline prose. So Mindsmith is the first reviewed tool where AI-planned objectives persist as page tags that the editor shows (Claude's inference). The limits: the tags sit on pages, not tiles or questions. Question banks group items by "topics" that never link to objectives. The API and MCP docs mention neither, and no report or check reads them. The links are displayed, not checked.
2. **Reviewer comments become agent input (New, P-63; documented in the Comments & Review help article and changelog, 5 Nov 2026).** Vendor says the agent "can read the comments on the lesson or course you have open," including attached screenshots (changelog), and can summarize them or make the requested changes, but "doesn't reply to or resolve comments." Comments anchor to a text span, page, lesson or course, and guest reviewers without accounts can leave them. This puts AI between review and revision (problem 6), but the agent sees the comment without the design reasoning behind it.
3. **Org themes are live rules, with an affected count and a fork (Extends P-07).** Saving a theme restyles every lesson and course using it, published ones included. Mindsmith shows how many items will change and asks first; "Save New" forks the theme instead, and admins can lock editing (Themes & Branding). This is counter-evidence to the type-1 baseline line "applied as a preset, not as live rules." Rise Brands, by contrast, are pulled per course.
4. **The delivery format decides which pedagogy survives (Extends P-37).** Static SCORM removes AI Conversation tiles, makes AI-graded short answers ungraded, and drops certificates and interaction analytics. Dynamic SCORM keeps them all through the hosted player.

**Most instructive failure:** term knowledge is split by consumer. Mindsmith keeps three separate stores: translation glossaries per language pair (which guide new translations only and never rewrite existing ones), a narration glossary for pronunciation, and learner-label sets (Nov 2026). None is a source-text term value, and no doc links them to each other (Claude's inference from the docs). This strengthens the typed-term ADR candidate.

## 2. Snapshot
Mindsmith is a browser-based, AI-native authoring tool. Its agent builds tile-based lessons, courses, branching "Experiences," AI role-play Conversations and avatar video from documents, decks, video or prompts, and delivers them by link, dynamic or static SCORM, xAPI, LTI or HTML. It sells to corporate L&D (Laing O'Rourke, HubSpot), targets Rise directly, and imports Rise, Easygenerator, Evolve and (beta) Storyline output.

## 3. Baseline check (provisional baseline proposed)

No prior reviews of this type exist. The proposed baseline is drawn from Mindsmith, Coursebox and Docebo Creator (vendor pages) and checked against the AI features already recorded for Rise, Easygenerator and Coassemble (type 1; P-24, P-27, P-28).

| Proposed baseline item | Mindsmith | Coursebox / Docebo Creator |
|---|---|---|
| Generation from prompt plus documents; outline first | Present (also video, screen recordings, lessons) | Present / Present |
| Chat edits in place, plus a block editor | Present (scoped tile → course) | Present / Present |
| AI questions; AI grading of open answers | Present | Present / questions only |
| AI images, narration, avatar video | Present | Partial / Present |
| One-click translation into many languages | Present (70+) | Claimed / 45–46 |
| Brand kit | Present, live | Present / Present |
| SCORM plus hosted link, often "dynamic" | Present | SCORM, LTI / SCORM |
| AI metered by credits | Present | Present / not stated |
| Draft state, review link, comments | Present | Draft / comments "coming" |

**Usually missing (proposed):** objectives that items link to and checks read; claim-level citations; stored generation provenance (model, prompt, sources); AI edits as reviewable changesets; persistent rules or term values; open, re-importable source; independent evidence of learning quality. **Mindsmith beyond the baseline:** page-level objective tags; a per-page fidelity setting kept in the storyboard; org agent skills and memory; MCP writes only through user-bound OAuth; course-level versions with staging; Conversation tiles graded against an author agenda. The homepage claims "Source-backed content with citations," but no doc describes a mechanism (unverified).

**Proposed review lens:** spend depth on (1) which generation inputs persist and what reads them; (2) how AI writes reach content; (3) fidelity and grounding controls; (4) the content model and exit routes; (5) the changelog, where weekly releases hide reversals. Summarize avatar, voice and image models in a line.

## 4. Facts
- **Maturity:** ideas from 2022; Product Hunt launch Apr 2023; $4.1M seed Nov 2025 (Next Frontier Capital; Aaron Skonnard on the board). The changelog runs 17 pages, 300+ entries, Aug 2024 to Nov 2026.
- **Pricing (2026-11-27):** Free (450 one-time credits); Professional $39 per author per month (2,000 credits); Business $65 (5,000 credits); Enterprise custom. Conversations cost $2 per learner session after 100 free. xAPI is Enterprise only; the API needs Business or Enterprise.
- **Output and format:** SCORM 1.2/2004 (dynamic or static; SCORM 2004 reports per-question interactions since 29 Jun 2026), xAPI packages (Enterprise; release date unverified), LTI passback, HTML, PDF and storyboard PDF. The format is closed: the API exports Markdown and XLIFF 1.2 and imports XLIFF only.

## 5. Data model

```
Organization {themes, saved prompts, skill bundles (.zip), Memory, glossaries,   [documented]
              label sets, API keys, webhook URL}
  Teamspace/Workspace -> Projects/Folders                                         [documented; API]
    Course {outline (units -> lessons), settings, theme, versions, localization}  [documented]
      Lesson {title, theme ref, settings{General, Learning, Grading, Certificate,
              Localization}, version history, language versions[]}               [documented]
        Storyboard {style, tone, objectives[], page outline, generation settings,
                    per-page document strategy / verbatim flag}                  [documented; changelog Mar 2025]
          page plan -> objective tags (many)                                     [documented: "objective tags"]
        Section (divider page) -> Page {title, tiles[], template?}               [documented]
          Tile {type (~35), width S/M/L/Full, style overrides, repeating parts}   [documented]
          -> Objectives panel shows objectives "tied to the current page"         [documented]
        Assessment (between pages; makes lesson "branching") {bank, topics[1 per
              question], draw minimums per topic, attempts, time limit,
              routing by score or topic score}                                   [documented]
        Experience (scenario graph: choice, explore, video, modal nodes)          [changelog]
        Conversation tile {character, mode, steps[] {learner text, AI notes,
              grading notes, max points}, pass %, attempts}                      [documented]
      Language version -> linked to main; tone; regenerate replaces content       [documented]
      Comment {anchor: page | lesson | course | text span; thread; resolved}      [documented]
      Version {manual | auto around publish, restore, agent use, storyboard build} [documented]
Element identity: XLIFF re-import maps reordered items to the right translations,
  so tiles have stable internal IDs                                               [inferred from XLIFF behaviour]
SCORM 2004 per-question interactions (Jun 2026); ID format                        [changelog; IDs unverified]
```

- **Enables:** "which pages serve objective X" can be read in the editor, and reviewers see objectives in the storyboard before the build (storyboard review links, Nov 2025).
- **Prevents:** evidence alignment. Objectives tag pages and topics tag questions, and the two never meet, so "objective with no assessment" can't be computed (Claude's inference).
- **Prevents:** exit. Markdown export is one-way; the API and MCP docs don't mention objectives, storyboards or topics.
- **Versioning:** per lesson and per course, with automatic versions around agent runs. Learner records don't point to a version.
- **Variants:** linked language versions only; no audience or edition variants.

## 6. How it works
- **Authoring model:** the agent drafts and the author refines in a tile editor. Since May 2026, LMS-embedded orgs start in the agent "rather than the classic editor." Fidelity controls (Extends P-27): Verbatim import (Sep 2024), Plain Import with no AI (Aug 2025), a creativity-versus-instruction slider (Oct 2025), a per-page "document strategy / verbatim" setting stored in the storyboard (Mar 2025), and per-source instructions. Storing the setting with the plan answers part of P-27's limit. On E-Learning Heroes (Nov 2026), users complain that Rise's AI "completely re-writes" source text.
- **Design context:** objectives come in by chat or the "+" menu and are read by humans (panel, storyboard, PDF) and by the agent at build time; later reads are undocumented. Pedagogy otherwise lives in prompt text: saved prompts, five built-in instructional skills (Jun 2026), admin-uploaded skill bundles and org Memory.
- **Collaboration and QA:** co-editing; text-span comments; account-less reviewers who can't resolve; no sign-off state. An accessibility panel and course-wide "diagnostics" (Aug 2026; contents undocumented).
- **AI:** vendor says "Max" mode runs Claude Opus 5 (changelog, 28 Jul 2026). MCP writes need a user-bound OAuth connection with write access granted; API-key connections are read-only (Extends P-32). How writes are labelled in Mindsmith is undocumented.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Live org themes; templates and page templates are copies |
| Updating a delivered course | Dynamic SCORM plays the published state; staging (Enterprise) holds changes until "Publish Changes"; progress handling undocumented |
| Localization and variants | Linked language versions; XLIFF; side-by-side review; regenerating or changing tone overwrites human edits; no stale flag (counter-model to P-04) |
| Identity | Internal tile IDs (inferred from XLIFF remapping); SCORM IDs unverified |
| How AI writes reach content | Applied directly; grouped change summaries; per-request "Restore to checkpoint," which can replace later lesson edits, with no confirmation; auto-versions (counter-model to P-24) |
| How review binds to content | Comments anchored to text, not to a version |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Author | Agent drafts; designer or SME directs | 4 weeks → "a couple of days" (vendor) | Reasoning lives in chat and prompt text | Case study; agent docs |
| AI role | Generates and applies; recommends only when asked | Speed | Review comes after the change | Using the Agent |
| Design context | Displayed (page tags), not checked | Visible objectives | No coverage view; separate topic taxonomy | Lesson Editor; Assessments |
| Delivery | Live by default | Updates, AI tiles, analytics | Static packages lose AI pedagogy; content depends on the subscription | SCORM types |
| Change | Rules for themes only | Brand consistency | Text and term edits stay one-off | Themes; changelog |

## 8. Reversals and removals
- **Microlearning cards → general-purpose authoring.** In Jan 2023 Mindsmith was a microlearning card tool for non-specialists ("BookerAI"; podcast, 2 Jan 2023). A co-founder later says it "pivoted several times" and is now general-purpose and corporate (interview, undated). Lesson (Claude's read): the card model didn't carry corporate buyers.
- **Generator form fields → conversational agent.** The 5 Mar 2025 generator had "broken-out objective fields." The agent followed: beta for "a select group of customers" 18 Aug 2025; all paid tiers 5 Nov 2025; "agentic generation" beta 21 Jan 2026 ("more autonomy, follow-up questions, and visible reasoning"); default for LMS-embedded orgs 20 May 2026. Objectives are now negotiated in chat rather than entered in a field. This bears on the generation-inputs ADR candidate.
- **Adaptive learning: "not yet" → "all in"** (CEO post, 24 Jun 2026). Adapting mediocre content "would just add friction"; designers become "architects of that underlying structure."
- **Unlimited AI → credits.** Older listings show "unlimited premium generations" (Capterra) and "unlimited AI usage" (eLearning Industry). Today the same tier gets 2,000 credits. Date unverified.
- **Smaller:** Projects converted to courses (Oct 2024); course grid mode removed, then "brought back by popular request" (24 Sep 2025; removal date not found); Expert mode moved from Claude Opus 4.7 (12 May 2026) to 4.8 (14 Jul 2026) under the same name, then Fast/Expert were renamed Lite/Max with Max on Claude Opus 5 (28 Jul 2026), with no record found of which model produced which content; Email/SMS sharing labelled "legacy."

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a/1b | Version control; re-export | Lesson and course versions with staging, no documented diff; dynamic SCORM | Version History; SCORM types |
| 1c | CSS-like styling | Live themes with an impact count | Themes & Branding |
| 1f | Lock-in | Markdown/XLIFF out, no structured import | Public API |
| 3 | SMEs can't see alignment | Storyboard review link before build | Changelog, Nov 2025 |
| 6 | Review is reverse-engineering | Comments feed the agent; no rationale | Comments & Review; changelog, Nov 2026 |
| 7 | Exports aren't editable | Inverse: imports competitors' SCORM as editable lessons | Changelog 2025–26 |
| 8 | Objectives unused | Kept and shown per page; never checked | Lesson Editor; Analytics |

Nothing notable on: 1d, 1e, 1g, 2, 4, 5, 9, 10.

## 10. Distribution and standing
Free tier, direct sales, and embedding in LMS platforms (partners unnamed). No adoption data beyond vendor logos. An E-Learning Heroes post (about Mar 2026) reports a Rise customer moving to Mindsmith; another poster names a large Rise/Storyline library as the switching barrier.

## 11. What users say
Thin. G2, Capterra and eLearning Industry list zero reviews; Product Hunt shows 4.0 from 2 reviews, with no text. E-Learning Heroes users called a Storyline importer "pretty groundbreaking" but found it not yet working (Nov 2026). Easygenerator's competitor page says Mindsmith's "review burden grows as training needs scale" (a competitor claim). A co-founder names hallucination "the biggest hurdle."

## 12. Implications for SuperStructure (all Claude's leans)
- **Pattern cards:** P-63; extends P-28 (objectives persist as page tags), P-07, P-27, P-32 and P-37; counter-models to P-24 and P-04; P-06 partial forms.
- **Pitfalls:** objectives and question topics as unlinked taxonomies; checkpoint rewind that discards later human edits; retranslation that overwrites corrections; model swaps under a fixed mode name; "citations" claimed without stored source spans.
- **Feature scope candidates:**
  - Objective tags carried from plan to page · v1 · cheap and visible; Armature makes them real links
  - Live style rules with an affected count and "save as new" · v1
  - Per-page fidelity setting stored with the plan · v1 lean
  - Reviewer comments routed to AI along with the design record · Later, designed for in v1
- **ADR candidates:**
  - One term record feeding display, translation and pronunciation · Armature
  - Generation provenance includes model ID and version · Armature (extends the item-generation config candidate)
- **Open questions:** new evidence for style propagation (option (a), with an impact count and a fork), the Storyline bridge (Mindsmith rebuilds from published output with an agent), translation segment provenance, and AI write proposals (MCP writes are user-bound, in-app agent writes apply directly). New: should objective tags reach items, or stop at pages?

## 13. Gaps
- No hands-on use. Unverified: whether objective tags are records or text, whether the agent re-reads objectives on later edits, what "diagnostics" contains, and the citation mechanism.
- The reviewer-comments update page failed; the changelog summary and the Comments & Review help article were read.
- SCORM interaction IDs, xAPI shape and progress handling on dynamic updates are undocumented.
- The credits switch is undated; the co-founder interview is undated, and CEO titles differ between sources.
- No independent user reviews; peers come from vendor pages only.

## 14. Sources
All accessed 2026-11-27.
- [Mindsmith homepage](https://www.mindsmith.ai)
- [Updates (changelog), pages 1–17](https://www.mindsmith.ai/updates) (pages 1–17 each opened via `?page=N`)
- [Update: Now introducing our AI agent in early beta (18 Aug 2025)](https://www.mindsmith.ai/updates/now-introducing-our-ai-agent-in-early-beta)
- [Update: Course Agent beta access (1 Apr 2026)](https://www.mindsmith.ai/updates/course-agent-beta-access)
- [Update: Enhanced page generation (29 Oct 2025)](https://www.mindsmith.ai/updates/enhanced-page-generation)
- [Update: AI assistant smart navigation (6 May 2025)](https://www.mindsmith.ai/updates/ai-assistant-smart-navigation)
- [Update: LMS-embedded orgs default to the AI agent (20 May 2026)](https://www.mindsmith.ai/updates/lms-orgs-default-to-ai-agent)
- [Update: Storyboard review mode (5 Nov 2025)](https://www.mindsmith.ai/updates/storyboard-review-mode)
- [Update: Storyboard generator (27 Nov 2024)](https://www.mindsmith.ai/updates/storyboard-generator)
- [Help center home](https://help.mindsmith.ai)
- [Help: Building Content collection](https://help.mindsmith.ai/en/collections/14648311-building-content-in-mindsmith)
- [Help: Managing and Sharing collection](https://help.mindsmith.ai/en/collections/14648332-managing-and-sharing-content-in-mindsmith)
- [Help: The Mindsmith Agent](https://help.mindsmith.ai/en/articles/14095680-the-mindsmith-agent)
- [Help: Creating a Lesson with the Mindsmith Agent](https://help.mindsmith.ai/en/articles/12036959-creating-a-lesson-with-the-mindsmith-agent)
- [Help: Using the Mindsmith Agent](https://help.mindsmith.ai/en/articles/12039250-using-the-mindsmith-agent)
- [Help: The Lesson Editor](https://help.mindsmith.ai/en/articles/12037477-the-lesson-editor)
- [Help: Public API Keys](https://help.mindsmith.ai/en/articles/16813321-public-api-keys)
- [Help: Connect Mindsmith to an AI Tool with MCP](https://help.mindsmith.ai/en/articles/14986327-connect-mindsmith-to-an-ai-tool-with-mcp)
- [Help: SCORM Package Types & Feature Support](https://help.mindsmith.ai/en/articles/16014732-scorm-package-types-feature-support)
- [Help: Sharing & Publishing](https://help.mindsmith.ai/en/articles/12044733-sharing-publishing)
- [Help: Translation & Localization](https://help.mindsmith.ai/en/articles/12044471-translation-localization)
- [Help: Themes & Branding](https://help.mindsmith.ai/en/articles/14095355-themes-branding)
- [Help: Version History](https://help.mindsmith.ai/en/articles/14091000-version-history)
- [Help: Comments & Review](https://help.mindsmith.ai/en/articles/14090998-comments-review)
- [Help: Assessments](https://help.mindsmith.ai/en/articles/18529229-assessments)
- [Help: Analytics & Reporting](https://help.mindsmith.ai/en/articles/12031948-analytics-reporting)
- [Help: AI Conversations](https://help.mindsmith.ai/en/articles/14095635-ai-conversations)
- [Help: Billing & Credits](https://help.mindsmith.ai/en/articles/14091509-billing-credits)
- [AI Course Creator page](https://www.mindsmith.ai/ai-course-creator)
- [Authoring page](https://www.mindsmith.ai/authoring)
- [Pricing](https://www.mindsmith.ai/pricing)
- [Compare: Articulate Rise](https://www.mindsmith.ai/compare/articulate-rise)
- [About](https://www.mindsmith.ai/about)
- [Blog index](https://www.mindsmith.ai/blog)
- [Blog: We put off adaptive learning; now we're going all in (24 Jun 2026)](https://www.mindsmith.ai/blog/we-put-off-adaptive-learning-now-were-going-all-in)
- [Blog: Mindsmith has built the Agent for E-Learning (17 Feb 2026)](https://www.mindsmith.ai/blog/mindsmith-has-built-the-agent-for-e-learning)
- [Case study: Laing O'Rourke](https://www.mindsmith.ai/case-studies/laing-o-rourke-mindsmith)
- [Business Wire: Mindsmith $4.1M seed (5 Nov 2025)](https://www.businesswire.com/news/home/20251105314887/en/Mindsmith-Secures-%244.1-Million-Seed-Round-to-Redefine-Corporate-e-Learning-Design-with-AI-Native-Platform)
- [Podcast transcript: Demystifying Instructional Design, interview with Ethan Webb (undated)](https://www.buzzsprout.com/1847152/16952400/transcript)
- [Goodpods: S3E3 Mindsmith ~ Simple is beautiful (2 Jan 2023)](https://goodpods.com/podcasts/demystifying-instructional-design-250687/s3e3-mindsmith-simple-is-beautiful-28848274)
- [G2: Mindsmith reviews](https://www.g2.com/products/mindsmith-mindsmith/reviews)
- [Capterra: MindSmith](https://www.capterra.com/p/10019493/MindSmith/)
- [eLearning Industry directory: Mindsmith](https://elearningindustry.com/directory/elearning-software/mindsmith)
- [Product Hunt: Mindsmith launches](https://www.producthunt.com/products/mindsmith/launches)
- [There's An AI For That: Mindsmith](https://theresanaiforthat.com/ai/mindsmith/)
- [There's An AI For That: comment page](https://theresanaiforthat.com/ai/mindsmith/comment/345046)
- [iTechGuides: Mindsmith review (editorial, Nov 2026)](https://itechguides.com/products/mindsmith/review)
- [Easygenerator: The best Mindsmith alternative (updated 24 Nov 2026)](https://www.easygenerator.com/en/blog/e-learning/the-best-mindsmith-alternative-for-scalable-learning/)
- [E-Learning Heroes: Lack of Rise innovation (thread)](https://community.articulate.com/discussions/discuss/lack-of-rise-innovation/1254478)
- [E-Learning Heroes: Lack of Rise innovation (reply)](https://community.articulate.com/discussions/discuss/lack-of-rise-innovation/1254478/replies/1263147)
- [E-Learning Heroes: AI course creation alters source text too much](https://community.articulate.com/discussions/discuss/ai-course-creation-alters-source-text-too-much/1259893)
- [Coursebox homepage](https://www.coursebox.ai)
- [Docebo Creator page](https://www.docebo.com/shape/)

Failed fetches: Mindsmith update "The AI assistant can act on reviewer comments" (client error); E-Learning Heroes reply 1266848 (client error).
