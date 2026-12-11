Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#f71c5aba-00ab

# Review: Docebo Creator (formerly Docebo Shape)

Docebo Creator (Docebo Inc., Toronto; TSX/Nasdaq: DCBO) · as of 2026-11-28 · reviewer: Claude · depth: Light · tool type: 16. AI-native content generators (second review, after Mindsmith) · basis: desk research; hands-on: no; Amos's notes: no · 32 pages opened · evidence tier: B (primary help center, release pages, developer docs and an SEC filing, plus customer posts on the vendor's community forum; no G2 or Capterra review mentioning Creator or Shape was found)

**Expected idea:** AI generation bundled with an LMS: whether translations and generated content stay linked to their source, and what design context the generator keeps · **Held?** partly. Translations are linked for structure, theme and media slots, but not for text, and there is no stale flag. Derived outputs (assessments, narration) are snapshots with no link back to content. The generator keeps no documented design context: audience, depth and tone are asked for in chat, and nothing says they are stored · **Matches queue description?** partly. "Shape" and "Creator" are two different products. Shape (2021) was a standalone, non-generative summarizer that has been in end-of-maintenance since 27 Jun 2025. Creator is a generative lesson editor built into the Docebo LMS, first called the "AI Authoring Tool" (late 2024).

## 1. What's different here

1. **Translations split by layer: structure linked, text detached, media localized (Extends P-04, counter-model).** Vendor says in the Creator editor help: element and theme changes made in the default language "will be reflected in the translations"; text edits "will not be updated automatically." Translations can't change structure, but they can swap media and documents. "Update with AI" regenerates a translation, "overwriting any previous manual edits while keeping any localized media untouched." The default language is set once and can't be changed. No outdated-translation indicator is documented. The marketing page says "Every translation stays connected to the source" (page modified 23 Nov 2026). That is true of the skeleton only. Compared with Mindsmith (regenerate overwrites everything) and Easygenerator (structure only in the default language), Creator adds one useful distinction: per-language media overrides survive AI retranslation. Storyline's Articulate Localization has the source-change flag that Creator lacks (Claude's inference from the docs).
2. **Derived AI outputs are snapshots with no dependency record (instructive failure; R-53).** Vendor says "AI assessments are based on the lesson content at the time of creation," and if content changes the author can "manually revise the assessment or generate a new one." Narration "may no longer match the lesson" after edits and must be regenerated per language. Translations behave the same way for text. Creator thus produces three derived artifacts (questions, voice, translations), and nothing records which content version each came from. The help center hands the staleness check to the author's memory. This is the generation-provenance gap (baseline "usually missing") seen from the maintenance side, not the audit side.
3. **The LMS is the delivery lane; export came later (Extends P-37).** A Creator lesson is a Training Material in the Docebo Central Repository, assigned to courses. Republishing "updates the lesson in every course where it's assigned"; existing progress and status are kept; learners in the lesson see changes only after they re-enter (help). There is no restart-or-keep choice, because keep is the only policy. Packages lagged behind: in July 2025 Creator produced only xAPI inside Docebo (webinar Q&A). SCORM 1.2/2004 export shipped on 15 Jun 2026 (community answer citing the product update). It carries all languages in one package and excludes AI roleplay and Creator games (help; the marketing page's "all activities intact" contradicts this). As with Mindsmith, the static package drops the AI pedagogy.
4. **Shape → Creator: a declared-fidelity control lost in the move to generative AI (Extends P-27; R-52).** Shape (launched 30 Mar 2021) used non-generative AI ("Uses generative AI: No" for each): summarization, keyword extraction, semantic image matching, AWS Translate and Polly (help, "AI functionalities in Shape"; the help doesn't say the summarizer was extractive, though a 2023 user complaint that Shape "leaves out the vast majority" of content fits selection). It offered an explicit coverage setting: short, medium or long, at about 10%, 40% or 70% of the source (help, "Creating a Shape from Sources"). Creator's generation guide has no comparable coverage or fidelity setting; the nearest is that authors can "specify the desired number of screens if needed" in the prompt (a length request, not a share of the source). It says "AI will not verify facts" (a heading: "The system does not fact-check external information"), and that each generation "may differ slightly." Shape also had explicit versioning: republish as a new version or override the current one; override updates existing shares, and a change to access control forces a new version. Creator's help documents no version history, and the product page lists version history as "coming."

**Most instructive failure:** two locale models in one vendor suite. Creator embeds every language in one package, while Docebo's multi-language course feature (GA week of 6 Oct 2025) expects a separate training-material file per language folder. A customer asked Docebo to "consider aligning both product teams" (community feedback, 21 Oct 2025; 0 replies when checked). Localization built into the authoring tool collided with localization built into the delivery platform.

## 2. Snapshot
Creator is Docebo's in-LMS, AI-first lesson editor. It produces screen-based lessons with knowledge checks, flashcards, games, AI roleplay and avatar video, drafted by an "Authoring agent" from a prompt, document or connected knowledge source. Since April 2025 it has been included for all platform customers on new pricing tiers. The buyer is the LMS customer, not a designer choosing an authoring tool, and practitioners compare it with Rise and find it less flexible.

## 3. Baseline check (type 16, provisional)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Generation from prompt plus documents, outline first | Partial | Prompt, document (up to 500,000 words; the limit was not found in the pages re-opened at verification) or knowledge source; the agent asks about audience, depth and tone; no storyboard or outline-approval step documented |
| Chat edits in place, plus block editor | Present | Agent refinement in the side panel; screen and element editor; AI rephrase/expand/reduce |
| AI questions; AI grading of open answers | Partial | AI questions; AI roleplay feedback reports, not graded open answers |
| AI images, narration, avatar video | Present | See media line in section 6 |
| One-click translation into linked versions | Partial | 45 or 46 languages (the page gives both); linked for structure and media, not text |
| Brand kit or org theme | Partial | Reusable themes; no custom CSS; a user reports no precise hex input (Apr 2025) |
| SCORM plus hosted link, often dynamic | Partial | Hosted inside Docebo; static SCORM since Jun 2026; Shape-style public links gone |
| Credit-metered AI | Present | Agent use "consumes credits" (AgentHub help) |
| Draft state and reviewer comments | Present | Auto-saved draft vs. published; a comments article exists; marketing lists role-based collaboration and version history as coming |

**Beyond baseline:** per-language media overrides kept through AI retranslation; republish reaches every assigned course with progress kept; Creator Games (seven types). **Usually missing:** all confirmed missing (objectives on items, citations, stored provenance, per-change accept, term values, open source, independent evidence). Custom translation dictionaries were promised for Q3 2025 (webinar Q&A); no shipped glossary was found. **Lens applied:** depth on inputs, AI writes, fidelity, exits and change history; media in one line.

## 4. Facts
- **History:** Shape launched in the Docebo Learning Suite on 30 Mar 2021 (Business Wire). Docebo's AI product manager said an LMS-integrated "AI Authoring tool" would ship before the end of 2024 (community, 15 Oct 2024). "AI Creator" was included for all customers from Inspire on 8 Apr 2025. Shape reached end of maintenance on 27 Jun 2025, with no end of life planned (deprecations page). AgentHub and the Authoring agent were announced 28 Oct 2026. Related acquisitions: 365Talents (skills intelligence, 20 Jan 2026) and Zive (knowledge; both in the H1 2026 MD&A). No documented link from these to Creator content beyond knowledge sources as agent input. Edugo.AI: not found, unverified.
- **Pricing:** unlimited Creator seats for Superadmins and Power Users on new tiers from 8 Apr 2025; legacy customers had access until the end of 2025 (webinar Q&A).
- **Output:** xAPI tracking inside Docebo (needs a learner email); SCORM 1.2/2004 export; xAPI and PDF export "planned" (product FAQ). No Creator endpoints in the API browser or the 37 MCP tools (Nov 2026).

## 5. Data model

```
Docebo platform
  Central Repository -> Training Material: Creator Lesson                  [documented]
    {folder, thumbnail, description, tags[<=15], view mode inline|theater|window,
     default language (immutable), theme, navigation free|sequential,
     state: auto-saved draft | published}                                   [documented]
    -> Assigned courses[] (many; republish updates all, progress kept)      [documented]
    Screen {type content|assessment, layout (6), name, background}          [documented]
      Element {text | media | activity (5 types) | flashcards | accordion |
               tabs | hotspot | process | game | AI roleplay | AI presenter |
               iframe | HTML/CSS block | PDF viewer | table}                [documented]
      Assessment {pass score, attempts, show answers}
               -- generated from a content snapshot, no source link          [documented]
    Narration per language (regenerate after edits)                         [documented]
    Translation per language {text copy; structure and theme inherited;
               media/documents overridable; "Update with AI" overwrites text} [documented]
    Comments                                                                [documented: article exists; schema unknown]
    Generation inputs (prompt, docs, audience/depth/tone answers)           [not documented as stored]
    Images from generation: attributed to the initiating user               [documented]
  xAPI statements: lesson, screen, activity, score, attempt, video events   [documented; IDs unverified]
  SCORM export: all languages, last saved version, minus roleplay & games   [documented]
Shape (legacy): Shape {source doc|link|text, size S|M|L (10/40/70%), title,
  scenes[], languages[], versions[] new|override (<=20 advised),
  access control anonymous|email|domain, shares embed|TinCan zip|Docebo
  training material|asset}                                                  [documented]
```

- **Enables:** one lesson reused across many courses with live updates; a translation skeleton that can't drift structurally.
- **Prevents:** knowing whether a translation, assessment or narration is out of date; recovering why the lesson says what it says (inputs not kept). Objectives have no slot: the nearest hooks are tags and the course (Claude's inference).
- **Identity and versioning:** element IDs undocumented; no per-lesson version history documented, so learner records can't point to a revision.

## 6. How it works
- **Authoring model:** blank or agent-generated; the agent asks about audience, depth and tone, drafts, then keeps refining in the editor. Admins can't change the prebuilt agent's instructions.
- **Design context:** objectives only as prompt text ("know your learning goals"); not stored, not read later.
- **AI writes and review:** agent refinements apply in the editor; no plan, changeset or checkpoint is documented. AgentHub lets admins require human approval for specific agent actions, with every action logged (press release, 28 Oct 2026). The AgentHub help says custom agents ask "for user confirmation before executing an action" by default, with a per-action Auto run toggle; it doesn't mention the Authoring agent, so whether this covers Authoring-agent edits is unverified.
- **Media (one line):** images extracted from uploads or generated (attributed to the user); Lesson Narrator AI voice per language; AI video presenter (30 minutes of generation shared per account); Interactive Podcasts (2026).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | One lesson in many courses, live on republish |
| Updating a delivered course | Republish; progress kept; in-session learners see changes on re-entry |
| Localization and variants | Languages inside one lesson; structure inherited, text detached, media overridable; no stale flag |
| Identity of items and records | Undocumented |
| How AI writes reach content | Directly; optional admin approval for agent actions platform-wide (scope unverified) |
| How review binds to content | Comments; no version binding documented |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Scope | Platform feature, bundled | Zero procurement; live updates in courses | Exit came late; two locale models in one suite | Help; community Oct 2025 |
| Author | Admins and Power Users, often non-L&D | Fast first drafts | "Not suited to scenario-based" work (customer pilot, Aug 2025) | Community |
| Change | One-off; derived outputs regenerate by hand | Simple | Staleness invisible | Editor help |
| AI role | Generates; non-generative summarizer (Shape) → generative (Creator) | Richer lessons | Lost the coverage control (only a screen-count request remains) | Shape and Creator help |

## 8. Reversals and removals
- **Shape → Creator (R-52).** A standalone non-generative summarizer with public, email-gated sharing, a TinCan download, explicit versions and a 10/40/70% coverage setting was replaced by an LMS-embedded generative editor. Dates: Shape 30 Mar 2021; AI Authoring Tool promised Oct 2024; AI Creator for all customers 8 Apr 2025; Shape end of maintenance 27 Jun 2025. No stated reason beyond "switch to Creator." This is a product replacement in which two Shape features were not carried over, not a stated decision to remove them. Lesson (Claude's read): the move to generative AI and LMS embedding dropped the coverage control and versioning that the older tool had (pairs with R-31, Mindsmith's structured fields giving way to chat).
- **xAPI-only, Docebo-only → SCORM export.** July 2025 Q&A (Docebo staff, 4 Jul 2025): "we will only be able to create xAPI packages" and content "can only be exported into the Docebo system"; SCORM shipped 15 Jun 2026 (date from a community member's best answer, 17 Jun 2026, quoting the product update; not identified as staff). Claude's read: lock-in eased after repeated customer requests in the forum.
- **Smaller:** video embeds missing at a customer pilot (Aug 2025) and added by 14 Oct 2025; multi-user collaboration promised for "later this year" (DU Live Q&A, 7 May 2025), still partly "coming" in Nov 2026.
- Checked: the Docebo deprecations page, the Jan and Apr 2026 release pages, the product-updates page, and the Jul 2025, Oct 2025 and Apr 2025 Q&As.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | Version control | Shape had new-vs-override versions; Creator documents none | Shape publishing help; Creator page |
| 1b | Export after every change | Not needed inside Docebo (republish reaches all courses) | Editor help |
| 1f | Lock-in | Docebo-only until SCORM in Jun 2026; no API | Q&A; developer docs |
| 8 | Objectives unused | Objectives live only in the prompt | Best-practices help |

Nothing notable on: 1c, 1d, 1e, 1g, 2, 3, 4, 5, 6, 7, 9, 10.

## 10. Distribution and standing
Suite bundle: included with the LMS on new pricing tiers, used by admins who already own Docebo. Customers who use Rise keep it for polish and use Creator for quick procedural drafts (community, Aug 2025). No adoption figures; the Q2 2026 MD&A describes Creator in general terms only.

## 11. What users say
Thin and all from the vendor's community forum. Shape "leaves out the vast majority" of source content (Sep 2023); Shape translation garbled abbreviations (Apr 2024); Creator's first drafts were rated "okay" to "good" for procedural content but less flexible than Rise (Aug 2025); assessment-settings ordering and roleplay completing on launch (Aug 2025); a republish that hung and lessons completing early (Dec 2024).

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** extends P-04, P-27, P-37, P-24; R-52, R-53.
- **Pitfall:** derived artifacts (questions, voice, translations) with no record of the content version they came from.
- **Feature scope:** derived-artifact dependency records with stale flags · v1 lean (Later, designed for in v1) · the generator makes these artifacts cheap, so staleness becomes the main cost.
- **ADR candidate:** a derived-from record (source entity revision → derived artifact, with generator ID) · Armature · one mechanism covers translations, narration and generated items.
- **Open questions:** new evidence for translation segment provenance (structure inherited, text detached) and generation provenance.

## 13. Gaps
No hands-on use. Unverified: element and xAPI IDs; whether comments bind to anything; whether Authoring-agent edits pass through AgentHub approval; whether generation inputs or uploaded sources are stored; a glossary or custom dictionary; Edugo.AI. The editor help has no visible date. The 365Talents price (US$54M) is from a search snippet only.

## 14. Sources
All accessed 2026-11-28.
- [Docebo Creator product page (AI Authoring Tool)](https://www.docebo.com/shape/)
- [Help: Editing Creator lessons with the Creator editor](https://help.docebo.com/hc/en-us/articles/26032328516114)
- [Help: Creating and managing Docebo Creator lessons](https://help.docebo.com/hc/en-us/articles/22017806044946)
- [Help: Best practices for creating lessons with AI in Creator](https://help.docebo.com/hc/en-us/articles/31213565868434-Best-practices-for-creating-lessons-with-AI-in-Creator)
- [Help: Using Creator lessons](https://help.docebo.com/hc/en-us/articles/30776780158610-Using-Creator-lessons)
- [Help: Introducing Enterprise Knowledge and AgentHub](https://help.docebo.com/hc/en-us/articles/34887846858002-Introducing-Enterprise-Knowledge-and-AgentHub)
- [Help: Deprecations of features and integrations](https://help.docebo.com/hc/en-us/articles/19751037466130-Deprecations-of-features-and-integrations)
- [Help: Publishing and sharing Shapes](https://help.docebo.com/hc/en-us/articles/360020762340)
- [Help: Creating a Shape from sources](https://help.docebo.com/hc/en-us/articles/360020791179)
- [Help: AI functionalities in Shape](https://help.docebo.com/hc/en-us/articles/28459932954898-AI-functionalities-in-Shape)
- [Docebo: January 2026 product release](https://www.docebo.com/whatsnew/2026-january/)
- [Docebo: April 2026 product release](https://www.docebo.com/whatsnew/2026-april/)
- [Docebo: Product updates](https://docebo.com/product-updates/)
- [Docebo blog: Inspire 2026 announcements](https://www.docebo.com/learning-network/blog/inspire-2026-announcements/)
- [Developer docs: Supported MCP tools](https://developer.docebo.com/docs/supported-mcp-tools.md)
- [Developer docs: Overview of API services and endpoints](https://developer.docebo.com/docs/overview-of-api-services-and-endpoints)
- [Business Wire: Docebo launches multi-product learning suite (30 Mar 2021)](https://businesswire.com/news/home/20210330005315/en/Docebo-Launches-Multi-Product-Learning-Suite-to-Address-Challenges-Across-Entire-Learning-Lifecycle)
- [Business Wire: Docebo unveils AI-first learning platform at Inspire 2025 (8 Apr 2025)](https://businesswire.com/news/home/20250408521985/en/docebo-unveils-ai-first-learning-platform-at-docebo-inspire-2025)
- [Training Industry: Docebo expands workforce readiness platform with Knowledge and Agents (28 Oct 2026)](https://trainingindustry.com/press-release/artificial-intelligence/docebo-expands-workforce-readiness-platform-with-launch-of-knowledge-and-agents/)
- [SEC: Docebo Q2 2026 MD&A (Form 6-K)](https://www.sec.gov/Archives/edgar/data/0001829959/000162828026054559/docebo2026q2mda.htm)
- [Community: Creator alignment to new course MVP framework (21 Oct 2025)](https://community.docebo.com/docebo-feedback-68/creator-alignment-to-new-course-mvp-framework-14937)
- [Community: Multi-language course support MVP (Aug 2025)](https://community.docebo.com/product-tips-tricks-3/multi-language-course-support-mvp-overview-and-prototype-14584)
- [Community: Q&A July 2025 release readiness webinar](https://community.docebo.com/product-q-a-7/q-a-july-2025-release-readiness-webinar-14142)
- [Community: Q&A DU Live, develop content at scale with Creator (Apr 2025)](https://community.docebo.com/product-q-a-7/q-a-du-live-develop-content-at-scale-with-creator-13651)
- [Community: Q&A October 2025 what's new](https://community.docebo.com/product-q-a-7/q-a-october-2025-what-s-new-in-docebo-14810)
- [Community: Download a Creator course as SCORM (Jun 2026)](https://community.docebo.com/pdg-ai-virtual-coaching-143/is-there-a-way-for-customers-to-download-a-creator-course-that-they-create-either-into-a-video-or-scorm-file-16143)
- [Community: Docebo Creator vs. SCORM (Aug–Oct 2025)](https://community.docebo.com/product-tips-tricks-3/docebo-creator-vs-scorm-let-s-talk-content-14426)
- [Community: Shape AI updated? (Oct 2024)](https://community.docebo.com/product-q-a-7/shape-ai-updated-12146)
- [Community: AI Authoring Tool publishing issue (Dec 2024)](https://community.docebo.com/product-q-a-7/ai-authoring-tool-publishing-issue-and-training-materials-completing-early-12704)
- [Community: Why does Shape leave out so much of my content? (Sep 2023)](https://community.docebo.com/product-q-a-7/why-does-shape-leave-out-so-much-of-my-content-8927)
- [Community: Translating Shape (Apr 2024)](https://community.docebo.com/product-q-a-7/translating-shape-10886)
- [G2: Docebo review 8960513 (checked for Creator mentions; none)](https://www.g2.com/survey_responses/docebo-review-8960513)

Failed or not opened: none failed. The Creator comments article was not found by search; the 365Talents press release was seen as a search result only.
