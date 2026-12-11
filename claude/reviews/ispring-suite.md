Snapshot as of 2026-12-03. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#55b214a1-d5e3

# Review: iSpring Suite

iSpring Suite / iSpring Suite AI (formerly Suite Max), with iSpring Cloud AI (iSpring Solutions, Alexandria, VA) · as of 2026-12-03 · reviewer Claude · Full · tool type: 15. Slide/interaction authoring (Storyline class), fourth review · basis: desk research, hands-on no, Amos's notes no · 46 pages and repositories opened, 28 searches · evidence tier A (vendor help, changelog, vendor XSD and SDK, a published course read as files, a third-party parser, G2, Capterra, practitioner threads)

**Expected idea:** PowerPoint as the authoring surface: what a high-ease first hour looks like, and what a slide source costs later. · **Held?** Yes, with a correction. G2 Ease of Use is 9.1 against dominKnow ONE's 6.8 (verified), but only 9.1 vs 8.9 against Articulate 360. The costs are real, but they sit in iSpring's sidecar folder (quizzes, interactions, role-plays, narration) and in a stateless slide layer, not in the .pptx, which stays open. The vendor also built a second, non-PowerPoint surface (iSpring Cloud scrollable courses). · **Matches queue description?** Yes.

## 1. What's different here

1. **The host application's editor and file are the source, and the tool's own data lives in a sidecar. New (proposed P-128).** A project is the author's own .pptx plus a folder with the same name. iSpring creates the folder only when content can't live in PowerPoint. The .pptx keeps the publishing settings and the folder path. The folder holds narration WAVs under random hex names, video, `quiz1.quiz` and later quizzes, interactions and role-plays (vendor help, "Managing projects"). The first hour is PowerPoint (Capterra: "if you know how to use PowerPoint, it is an easy upskill"). The later costs follow from the split:
   - The vendor says not to move or rename the sidecar or keep it on OneDrive or network drives.
   - Collaboration means exporting a ZIP of .pptx plus folder.
   - Versioning means renaming files (Capterra, Nov 2026).
   - Migration keeps only the PowerPoint half. In a Nov 2026 E-Learning Heroes thread (relative date), slides imported into Storyline (not all animations), but "none of the iSpring triggers" came across, and narration still had to be redone.
   The model is set by what the host format can carry. No other reviewed tool authors inside another product's file (DQ QuestionBank Core writes managed blocks into Word, P-40, but the document is a derived output, not the source).
2. **An accessible rendition generated from the same source, which learners switch to. New (proposed P-129).** Accessibility mode publishes a second rendering learners open with a "?" button: high-contrast text, reading order from PowerPoint's Selection Pane, no animations or master resources, textless shapes dropped, images without alt text ignored. The vendor lists what it loses:
   - Dialog simulations and web objects aren't supported.
   - Hotspot and drag-and-drop questions don't work, and "In an LMS, these questions will be reported as unanswered."
   - QuizMaker Slide View content disappears; desktop only (vendor blog, Nov 2019, updated 21 Oct 2026).
   The Accessibility Conformance Report (6 Oct 2025, player 11.15.3) covers *this mode*, not the default player. Its WCAG 2.2 tables list 55 A/AA rows: 44 Supports, 3.1.2 Partially Supports, 2.5.7 Does Not Support, 9 Not Applicable (Claude's count). They still list 4.1.1 Parsing (obsolete in 2.2) and omit 2.4.11 Focus Not Obscured (Minimum), a 2.2 AA criterion. Lectora's accessibility mode reconfigures its single output (P-07); P-08 builds variant outputs from author-set conditions and P-100 renders a swappable review output. iSpring's is an automatic parallel learner output in the same package, with a declared loss list (related to P-104).
3. **Question identity is an automatic GUID that reaches iSpring's own reports, while answers are positional. Extends P-38; contrast R-18.**
   - A published course (iSpring 7/8 era) gives each question `i:"{38C2262B-…}"` and the presentation a `uid` GUID.
   - The server-report schema requires a question `id`, "automatically assigned"; answers go by zero-based index; group results (in the schema since May 2023) were name-keyed until an optional `id` arrived on 2 Sep 2026 (QuizReport.xsd, git log).
   - Later output, as read by a third-party parser (Jun 2024), keys answers by ID with an order array; iSpring LMS matches replacements by name.
   Neither positional (Storyline) nor author-controlled. The SCORM interaction-ID format wasn't recovered.
4. **The AI drafts slides from a stored brief that names goal, audience and objectives. Extends P-28.** The slide generator (30 Jul 2026) proposes an editable brief (goal, audience, objectives, style), then an outline that can be printed for stakeholder approval, then slides each carrying a stated learning purpose. The outline is stored in the file and can be regenerated as replacement slides or a separate deck. "Interactions, quizzes and visual design remain the author's work" (press release, 3 Aug 2026). Nothing found reads the objectives after generation.
5. **Instructive failure: translation overwrites the source.** Both XLIFF import and the built-in AI Translator replace the text in place. The vendor's advice is "create a copy before translating" (blog, Sep 2026): each language is an unlinked file copy, where Storyline keeps variants in one file.

*If iSpring disappeared:* the clearest evidence of what authoring inside a ubiquitous editor buys and costs.

## 2. Snapshot

iSpring Suite is a Windows PowerPoint add-in plus companion editors: QuizMaker, Visuals interactions, TalkMaster role-plays and Cam Pro. It publishes HTML5, SCORM 1.2/2004, xAPI and cmi5 for corporate trainers who start from slide decks. iSpring Cloud AI is a separate browser tool for scrollable courses, and iSpring LMS sits beside both.

## 3. Baseline check (type 15)

| Baseline item | Status | Note |
|---|---|---|
| Fixed canvas, timeline, layers, states | Partial | PowerPoint canvas and animation steps; no layers or states |
| Triggers/actions over variables | **Missing** | Per-slide targets, quiz pass/fail jumps, PowerPoint trigger animations; QuizMaker branches by outcome or choice |
| Variables in on-screen text | Partial | Quiz result variables and user-info fields only |
| ~20 question types, banks, draws | Present | 14 question types in the result schema (graded and Likert survey); random pools |
| Spreadsheet question import | Present | Excel; no ID, tag or group column (QuizMaker 8) |
| Masters, themes, live text styles | Present | PowerPoint's own; quiz themes (2024) |
| HTML5; SCORM, xAPI, cmi5, AICC | Present | Flash dropped in Suite 9 (2018) |
| JavaScript escape hatch | Partial | Web objects; QuizMaker "Execute JavaScript" on results only |
| Translation export; AI localization | Present | XLIFF 1.2/2.1; AI translation (2025), overwriting |
| Desktop single-author; cloud review | Present | Cloud comments per slide; desktop projects as ZIPs |
| AI assistant | Present | Text, images, voices, slide drafts, choice quiz questions (Mar 2024); no branching logic |
| *Usually missing:* stable author-controlled IDs | Partial | Stable generated GUIDs, not author-set; SCORM format unverified |
| *Usually missing:* open source, co-editing | Partial | .pptx open; sidecar closed; no co-editing of desktop projects |
| *Usually missing:* logic listing or export | N/A | Little logic to list |
| *Usually missing:* objectives on questions | Missing | |
| *Usually missing:* update without re-upload | Partial | iSpring LMS replace keeps best results |
| *Usually missing:* responsive reflow | Partial | Reflow only in Cloud courses |

**Beyond baseline:** the learner-switchable accessible rendition (P-129); the vendor's quiz-result XML schema, public and versioned on GitHub since Feb 2015. Lens applied: depth on data model, identity, logic, localization; media tools (most of the changelog) skipped.

## 4. Facts

- **Vendor:** "since 2001" (vendor; renamed iSpring 2008, per Wikipedia); HQ Alexandria, VA; 520 employees; "61,000+ clients" (vendor).
- **Versions:** Suite 9 (Apr 2018), 10 / Max (Sep 2020), 11 (Sep 2022), 11.8 (Sep 2024), then continuous updates; Max became Suite AI (Oct 2025).
- **Pricing (vendor, Dec 2026):** iSpring Suite $970, Suite AI $1,290, Cloud AI $720 per author per year; education and team prices on quote. Below Articulate 360 AI ($1,449–1,749).
- **Market signals:** G2 4.6 (925); Capterra 4.6 (1,779; features 4.4). G2 Ease of Use 9.1 vs dominKnow 6.8, Captivate 6.8, Articulate 360 8.9.
- **Source format:** .pptx (open) plus a sidecar folder of closed formats (`.quiz` and others); one-way publish ("Published courses can't be edited").

## 5. Data model

```
Project = <name>.pptx + sidecar folder <name>/                              [documented: Managing projects]
  .pptx: slides, PowerPoint animations and trigger animations, notes, masters/themes,
         iSpring publishing settings, path to sidecar; characters, templates   [documented]
  sidecar: audio2/files/<random hex>.wav, video2/, quiz1.quiz, quiz2.quiz …;
           interactions, role-plays, recordings, web objects (names undocumented) [documented]
  iSpring slide props: branching{forward: next|slide|none, backward: …,
           quiz passed→slide, failed→slide}, outline nestingLevel, presenter      [documented (Suite 10 help mirror); SDK]
Published Web output (~2015 sample) index.html + data/                          [from export]
  presentation.xml <presentation uid="{GUID}" title width height pptVersion type="compound">
     navigation key map, skin colour ids                                         [from export]
  slideN.js = loadHandler(index, HTML of absolutely positioned <span>s and <img>s) [from export]
  quizN.js  = quizInfo: base64(zlib(JSON))                                      [from export]
    {t:"g", T:title, s.q:{ps:{p:80}, af.f:[{t:"Name", vn:"USER_NAME"}…]},
     q:[{t:"mc"|"mr"|"tf"…, i:"{GUID}", d:html, cf/if/pf feedback,
         a:[{t:html, c:true?, I:imageId}]}]}       (answers positional)         [from export]
Later SCORM output res/data-1.json (Jun 2024)        [inferred from a third-party parser's code, independent]
  state.q.B{<questionId>: {t, d.b.B{<blockId>:{c:[{t}]}},
            c:{B{<answerId>:{t, c:correct}}, o:[answer order]}}}
Player JS API (SDK, 2020): Presentation{uniqueId, title, slides}; Slide{id (8.1+), index,
  type, nestingLevel, title, text, notes, animationSteps[], metaCommands[]}     [documented: Player-SDK]
Server report QuizReport.xsd (rev. 2 Sep 2026)                                  [from code]
  quizSettings{quizType graded|survey, passingScore|passingPercent, timeLimit}
  summary{score, percent, passed, grade, variables[{name, title, value}]}
  questions[<14 types>Question{id (required, auto-assigned), groupId? (2026),
     evaluationEnabled, status, maxPoints, awardedPoints, maxAttempts, usedAttempts,
     direction, feedback, answers by zero-based index}]
  groups[{id? (2026), name, passingScore, awardedScore, totalQuestions…}]
xAPI: attempted | experienced | answered | passed | failed; response "7_Neptune[,]0_Mercury" [documented]
LMS package: Identifier, Course name, Lesson title per standard                  [documented]
Design context: none in content. AI brief (goal, audience, objectives, style) and outline
  stored in the .pptx; per-slide "learning purpose" text                        [vendor press release]
```

- **Enables:** question reports that survive reorders; a parseable package; a public results schema.
- **Prevents:** state on slides; answer identity in older output; one course in many languages.
- **Answer keys ship in the client:** base64 + zlib in the ~2015 sample, plain JSON correct flags in the 2024 `data-1.json` that a public bot reads; nothing is encrypted.
- **Design context:** only the stored AI brief, which nothing reads after generation.

## 6. How it works

- **Authoring and logic:** slides in PowerPoint; quizzes, interactions and role-plays in companion editors; per-slide targets and quiz pass/fail jumps; quiz branching by outcome or choice to a slide, group start or random pool. No variables.
- **Collaboration and review:** Cloud comments per slide or per question, permissions per folder or file; desktop co-editing is download, edit, re-upload (a new Cloud version).
- **QA:** none found beyond preview; a Capterra reviewer (25 Nov 2026) notes no full spell-check before publishing.
- **AI:** assistant (Sep 2023), single-choice and multiple-response question generation (Mar 2024), translation (Sep 2025), images (Dec 2025), Course Creator (May 2026, drafts said to include "interactivities, and quizzes"; which surface is unverified), slide generator (Jul 2026, excludes interactions and quizzes), text tools and voices (2026). "Dynamic quizzes and complex interactions", put on the roadmap in Oct 2025, were not found shipped.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copy; iSpring LMS linked copies update every course |
| Updating a delivered course | Republish; iSpring LMS replace (by name) keeps best result |
| Localization and variants | Text replaced in place (XLIFF or AI); languages are file copies |
| Identity of items and records | Auto GUIDs; answers by index; groups by name until 2026 |
| How AI writes reach content | New deck or replacement slides from a stored outline; translation overwrites |
| How review or sign-off binds to content | Comments on an uploaded published version in Cloud |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Surface | A host app's editor (PowerPoint) | Zero-training first hour; existing decks become courses | Slide layer can hold no state; logic split across companion editors | G2; Capterra; branching help |
| Source: hosted ↔ files | Host file + sidecar folder | The slides stay readable in any PowerPoint | Sidecar fragile on cloud drives; ZIP handoff; version by renaming | Managing projects; Capterra |
| Variants (language) | Overwrite, copy the file | Simple | No link, no stale flag, N copies to maintain | Translation blog |
| Variants (access) | Second rendition from the same source | Accessibility without a second build | Drag and hotspot items count as unanswered | Section 508 blog |
| Identity | Generated GUIDs, author can't see them | Stable reports | Can't key to a design record; LMS replace matches by name | XSD; iSpring LMS help |
| AI role | Generates drafts from a stored brief | Objectives named before slides | Brief unused after generation; the slide generator skips quizzes and interactions; quiz AI limited to choice questions | Press release, Aug 2026; changelog |

## 8. Reversals and removals

- **Flash publishing ended in Suite 9 (2018)** for mobile, security and Adobe's 2020 deadline (vendor blog); three years before Storyline; confirms R-15.
- No other reversals found. Lineage notes (renames and an addition, not reversals; verifier demoted the draft's three proposed reversals):
  - The team workspace: iSpring Space replaced iSpring Cloud with Suite 10 / Max (Sep 2020, per Wikipedia citing Learning Solutions), then "iSpring Space is now iSpring Cloud… features unchanged" (1 Feb 2024, vendor changelog). No reason given.
  - Suite Max became Suite AI (30 Oct 2025): rename, "keeps all the features"; "dynamic quizzes and complex interactions" put on the roadmap, not found shipped. Choice-question generation had shipped in Mar 2024.
  - Group results entered QuizReport.xsd in May 2023 keyed by name; an optional group `id`, question `groupId`, `grade` and `maxScore` were added on 2 Sep 2026. Identity added later arrives optional, with no backfill (Claude's inference); recorded as a P-70 contrast.
- Checked: the vendor changelog (Sep 2022 to Nov 2026), the 2018 Flash post, press releases (2020, 2024, 2025, 2026), QuizResults git history (2015–2026).

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | None on desktop; Cloud keeps re-uploads as versions | Capterra; Suite Max blog |
| 1b | Export after every change | Republish; iSpring LMS replace keeps results | iSpring LMS help |
| 1d | Slide metaphor | Source is a deck; vendor added a scrollable surface | Cloud page |
| 1f | Lock-in | Split: .pptx open, sidecar closed; iSpring triggers don't migrate | ELH thread, Nov 2026 |
| 1g | Cost | $970–1,290 vs Articulate $1,449–1,749 | Pricing pages |
| 5 | Collaboration duplicates files | ZIP handoff | Help; Capterra |
| 7 | Exported assets aren't editable | "Published courses can't be edited" | Help |

Nothing notable on: 1c (PowerPoint's own masters), 1e, 2, 3, 4, 6, 8, 9, 10.

## 10. Distribution and standing

Channel: low price and the most familiar editor, bundled with Cloud and iSpring LMS (plus a Moodle module, Sep 2024). Review volume rivals Articulate's (G2 925, Capterra 1,779). r/instructionaldesign commenters (Jul 2025) cite its Russian origin, a "PPT converter" reputation and Windows-only desktop, while praising role-plays and QuizMaker. Claude's hypothesis: ease ratings come from users whose courses fit a deck.

## 11. What users say

- **Praise:** PowerPoint workflow, support (G2 9.5), price, role-plays.
- **Complaints (Capterra, May–Dec 2026):** no triggers or states (17 Nov); "clunky" quizzes; looks like a presentation; Mac needs an emulator; local files hamper collaboration; versions by renaming.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-128 (host-editor add-in with sidecar), P-129 (accessible rendition from the same source); extends P-28, P-38, P-104, P-70; confirms R-15; contrast P-45, R-18. No new reversals (three lineage notes in section 8).
- **Pitfalls:** tool data split between a host file and a folder that breaks when moved; translation that overwrites; GUIDs the author can't see or set; a rendition that silently scores unsupported questions as unanswered.
- **Feature scope candidates:**
  - .pptx import as a first-hour on-ramp (slides → blocks, notes → narration text, titles → outline) · v1 · new evidence for the existing Open item.
  - Accessible rendition with a declared drop list per component type, and items that can't render excluded from scoring rather than reported unanswered · Later, designed for in v1 · P-129.
  - AI brief (goal, audience, objectives) stored as design records the outline and slides link to · v1 · iSpring stores it but nothing reads it.
- **ADR candidates:** imported deck slide IDs kept as source references, so re-import merges by ID (tool). Rendition contract: which component types declare an accessible fallback, and how unsupported items score (tool).
- **Open questions:** new evidence for "What is the editing surface?" and A1c (the type's top ease rating goes to a borrowed editor; the same vendor added a web surface) and for "Could accessibility be built in?" (a generated parallel rendition is a shipped option). New: meet authors in an editor they own (a PowerPoint or Google Slides add-in writing to Armature) or only import? (a) import only; (b) add-in; (c) both. Lean: (a) for v1; (b) inherits the sidecar costs.

## 13. Gaps

- No hands-on use, trial or current project file; `.quiz` format unopened.
- The published sample is iSpring 7/8 era (about 2015); later output is known only through a third-party parser (Jun 2024), and no 2025–2026 package was read. Whether GUIDs survive copy, re-import or translation is unverified.
- The SCORM `cmi.interactions.n.id` format and whether the package Identifier is author-set were not found.
- The Excel doc is for QuizMaker 8. The ACR tally is Claude's count; no independent accessibility test found.

## 14. Sources

All accessed 2026-12-03.

- [iSpring Suite: What's new (changelog, 2022–2026)](https://ispringsolutions.com/ispring-suite/whats-new)
- [iSpring Suite product page](https://www.ispringsolutions.com/ispring-suite)
- [iSpring Suite pricing](https://www.ispringsolutions.com/ispring-suite/pricing)
- [iSpring company page](https://www.ispringsolutions.com/company)
- [Help: Managing projects in iSpring](https://ispringhelpdocs.com/ispring-suite/troubleshooting/managing-projects-in-ispring)
- [Help: QuizMaker branching](https://ispringhelpdocs.com/ispring-quizmaker/branching-35667300.html)
- [Help: QuizMaker 11 reporting (server POST fields)](https://ispringhelpdocs.com/qm11/reporting-62857127.html)
- [Help: Importing questions from Excel (QuizMaker 8)](https://ispringhelpdocs.com/quizmaker/importing-questions-from-excel-2000976.html)
- [Help: QuizMaker JavaScript customization (QM7)](https://ispringhelpdocs.com/iq/javascript-customization-1540533.html)
- [Help: Visuals LMS profile settings](https://ispringhelpdocs.com/ispring-visuals/lms-profile-settings-6788192.html)
- [Help (mirror): Managing slide branching options, Suite 10](https://docs.ispring.jp/suite10/managing-slide-branching-options-30415186.html)
- [Help: iSpring LMS replacing content](https://ispringhelpdocs.com/ispring-learn/replacing-content-28053066.html)
- [Tin Can API statements descriptions](https://pg.ispringsolutions.com/articles/tin-can-api-statements-descriptions) (also the www copy, which lacked the content)
- [GitHub: ispringsolutions/QuizResults (README, QuizReport.xsd, git log)](https://github.com/ispringsolutions/QuizResults) (code)
- [GitHub: ispringsolutions/Player-SDK (JS API docs, sample player.xml)](https://github.com/ispringsolutions/Player-SDK) (code)
- [GitHub: drintoul/elearning-courses (published iSpring courses)](https://github.com/drintoul/elearning-courses) (export sample; presentation.xml, slide1.js, quiz1.js read)
- [GitHub: Radio125/SCORM-Test-iSpring-Decoder-Telegram-Bot](https://github.com/Radio125/SCORM-Test-iSpring-Decoder-Telegram-Bot) (independent code)
- [GitHub topic: ispring](https://github.com/topics/ispring)
- [Accessibility Conformance Report, iSpring Suite (6 Oct 2025)](https://www.ispringsolutions.com/articles/accessibility-mode-ispring-suite)
- [Blog: Section 508 compliant content in iSpring Suite (2019, updated Oct 2026)](https://ispringsolutions.com/blog/section-508-compliant-content-in-ispring-suite)
- [Animation effects support](https://www.ispringsolutions.com/overview/animation_effects_support.html)
- [Blog: How to translate courses (Mar 2022, updated Sep 2026)](https://www.ispringsolutions.com/blog/how-to-translate-test)
- [Blog: iSpring Suite AI updates (Sep 2026)](https://www.ispringsolutions.com/blog/ispring-suite-ai-updates)
- [Blog: Waving goodbye to Flash (c. 2018)](https://www.ispringsolutions.com/blog/?p=15275)
- [Blog: New iSpring Suite Max for teamwork (c. 2020)](https://ispringsolutions.com/blog/?p=19712)
- [Blog: feedback options in iSpring Suite Max (beta)](https://www.ispringsolutions.com/blog/?p=20795)
- [Press: iSpring Suite Max released (1 Sep 2020)](https://www.ispringsolutions.com/company/press-releases/ispring_suite-max_has_been_released)
- [Press: Suite Max evolved into Suite AI (30 Oct 2025)](https://www.ispringsolutions.com/company/press-releases/ispring-suite-max-has-evolved-meet-ispring-suite-ai)
- [Training Industry: Suite 11.7 (3 Jun 2024)](https://trainingindustry.com/press-release/learning-technologies/ispring-launches-suite-11-7-its-authoring-tool-update-ai-powered-quiz-generation-customization-and-enhanced-accessibility-features/)
- [Training Industry: AI course generation for slide courses (3 Aug 2026)](https://trainingindustry.com/press-release/content-development/ispring-extends-ai-course-generation-to-slide-based-courses/)
- [iSpring Cloud AI page](https://ispringsolutions.com/ispring-cloud)
- [Wikipedia: iSpring Suite](https://en.wikipedia.org/wiki/ISpring_Suite) (independent; version dates cited to Learning Solutions Magazine and eLearning Industry)
- [G2: iSpring Suite reviews](https://www.g2.com/products/ispring-suite/reviews) (independent)
- [G2: dominKnow ONE vs iSpring Suite](https://www.g2.com/compare/dominknow-one-vs-ispring-suite) (independent)
- [G2: Articulate 360 vs iSpring Suite](https://www.g2.com/compare/articulate-360-vs-ispring-suite) (independent)
- [G2: compare page requested for Storyline 360, served Adobe Captivate vs iSpring Suite](https://www.g2.com/compare/articulate-storyline-360-vs-ispring-suite) (independent)
- [Capterra: iSpring Suite vs Articulate 360](https://www.capterra.com/compare/124358-156978/iSpring-Suite-vs-Articulate-360) (independent)
- [Capterra: iSpring Suite reviews](https://www.capterra.com/p/124358/iSpring-Suite/reviews/) (independent)
- [r/instructionaldesign: Why is iSpring not that popular? (Jul 2025, mirror)](https://reddit.zackpollard.pro/r/instructionaldesign/comments/1m3rzwx/why_is_ispring_not_that_popular) (independent)
- [E-Learning Heroes: Storyline migration from iSpring (about Nov 2026)](https://community.articulate.com/discussions/discuss/storyline-migration-from-ispring/1267005) (independent)
- [GitLab: scorm-to-xapi-wrapper issue 1](https://gitlab.com/eduplex-api/scorm-to-xapi-wrapper/-/issues/1) (no iSpring content)

Failed fetches: moodle.org forum d=257642 and moodle.org/plugins/mod_ispring (client errors); community.ispringsolutions.com thread t=6030 (robots.txt unreachable); several ispringsolutions.com/docs and /articles URLs redirected to ispringhelpdocs.com and were refetched there.
