Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#e03d1584-3bd5

# Review: Lectora (ELB Learning) — Lectora Desktop and Lectora Online

Lectora Desktop 22.x and Lectora Online 7.3.x (ELB Learning, formerly Trivantis, then eLearning Brothers) · as of 2026-12-01 · reviewer Claude · Full · tool type: 15. Slide/interaction authoring (Storyline class) · basis: desk research, hands-on no, Amos's notes no · 56 pages opened, about 26 searches · evidence tier A (vendor help, both release-note streams, VPAT, published runtime code, independent review sites, community threads; title-file schema only partly recovered)

**Expected idea:** Action and condition model plus accessibility depth; what context its AI Course Wizard uses. · **Held?** Partly. The action model is the type-15 standard plus a twist: actions are objects in the content tree and inherit like any other object. Accessibility is deep (a project-wide accessibility mode, a checker, a VPAT marking every criterion "Supports"), though a 2026 practitioner report shows real screen-reader problems. The AI Course Wizard uses no design context at all: a topic, a page count and a theme. The bigger finding was the one the brief flagged as a maybe: inheritance of objects down the title tree. · **Matches queue description?** Yes.

## 1. What's different here

1. **Objects placed on a container appear on every page below it, with per-container exclusion lists. New (proposed P-108).** A title is a tree: title → (assignable unit) → chapter → section → page, plus tests. Any object (image, text, button, menu, *action*) placed on the title, a chapter, a section or a test shows on every descendant page, and new pages get it automatically (vendor help, "Understanding inheritance"). Each chapter, section and page has Inherit Settings with three choices: inherit ALL objects from parents, NO objects, or Specific objects, chosen by moving parent objects between an Inherited and an Excluded list. An exclusion on a chapter or section applies to every page below it (vendor help 21.5; KB, last reviewed Dec 2015). Because actions are objects, navigation logic is written once at section level (the help's worked example: Next, Previous and Glossary buttons with their actions on a section, with Next excluded on the last page). Screen-reader order follows the same tree: title-level objects are read first, then chapter-level, then page-level (vendor accessibility checklist, Oct 2023). P-85 covers values inherited down a tree and states that modes "never" vary which components appear; this is the structural counterpart. Masters in Storyline and Captivate are chosen per slide; Lectora's is decided by where a page sits.
2. **Device views inherit properties from each other, and overrides are marked. Extends P-85 and P-01.** Responsive Course Design has five views. Changes flow Desktop → Tablet → Phone (portrait and landscape). A move, resize or text-scale in a lower view is recorded as an override. Overrides show as coloured arrows (green tablet, orange phone), coloured object outlines and coloured ribbon labels, and can be reset per object for the current view or all views. Actions, triggers, transitions and form properties *cannot* be overridden per view, so behaviour stays the same across devices (vendor help 21.5, "Responsive Course Design"). A 2016 practitioner says Reset returns the computed layout, rarely what he wants.
3. **Languages as build inputs, not stored variants. Extends P-08; a P-04 counter-model.** Desktop's Multi-language Publishing takes one source title plus, for each language, a translated RTF file, a language code and a Publish String Set. One publish writes a separate course per language into named subfolders, and the source keeps a single language (vendor blog, Dec 2014; KB guide, last reviewed Nov 2021). Strings are matched through numbered do-not-edit marker lines in the RTF. XLIFF export arrived in Desktop 19 (2020) and Online 4.10 (6 Nov 2020). The translation export can optionally include chapter, section and page names (for page titles, breadcrumbs and the table of contents) and image and button names, the latter because those names are used for the alt text.
4. **Reported interaction IDs are author name + internal ID (+ optional timestamp). This settles the type-15 "to confirm" item.** Lectora builds `cmi.interactions.n.id` from the question's Name, then an internal title ID, then (if "Append timestamp to interaction to create unique ID" is ticked) a timestamp (community, 2007; example `TU-SR-100_24760_1255559890216` from a 2009 thread that doesn't explain the numeric parts; option documented in vendor help, SCORM options). That the first two parts stay constant for a question across learners is Claude's inference (the 2009 reply says the numbers are generated at publish). So the IDs are neither positional (Storyline, R-18) nor generated per learner action (new Captivate). The catch is that one Name field does three jobs: report ID prefix, alt text and translation unit (Claude's inference from the checklist and translation docs). Renaming an image for better alt text, or translating its name, changes the identity reported to the LMS.
5. **Instructive failure: a blocking publish check downgraded to a warning.** Before Online 7.3 (20 Sep 2026), publishing to SCORM without an Exit Project action failed with error E5043. Since 7.3 it publishes with a warning and the publish report keeps a reminder (vendor release notes). The only reason given is that SCORM itself doesn't require an exit action, so the tool's block was stricter than the standard. See R-95.

*If Lectora disappeared:* the only reviewed tool where structure, logic and screen-reader order are all inherited by position in the course tree, with explicit per-container exclusion.

## 2. Snapshot

Lectora is a long-running page-based authoring tool (Trivantis, founded in the 1990s; acquired by eLearning Brothers 28 Apr 2020; renamed ELB Learning May 2022). It is sold as Windows Lectora Desktop and browser-based Lectora Online inside ELB's Gold Suite, and positioned on power and accessibility for corporate and government buyers.

## 3. Baseline check (type 15, provisional; this is its third review)

| Baseline item | Status | Note |
|---|---|---|
| Fixed canvas, timeline, layers, states | Partial | Fixed page size; timeline for timed actions since 19 (Jun 2020); custom button states (19, 21); no Storyline-style layers found (show/hide, groups and inheritance instead) |
| Triggers/actions with conditions | Present | Action objects: trigger, action, target, conditions All/Any, an Else action; action groups; On Variable Change trigger (Online 7.1, Mar 2025; Desktop 22.2, May 2025) |
| Variables in on-screen text | Present | Values "of numbers or strings" (untyped), `VAR()` inline; reserved variables; descriptions (Online 7.0, Sep 2024) |
| ~20 question types, banks, draws | Present | Test, test sections and surveys; type count not verified |
| Spreadsheet question import | Present | CSV import/export (Online 4.0, Nov 2017) |
| Masters, themes, live text styles | Partial | Themes and style packs; **inheritance stands in for masters**; live text styles not verified |
| HTML5, SCORM, xAPI, cmi5, AICC | Present | SCORM 1.1/1.2/2004 3rd ed., AICC, xAPI, cmi5, offline; direct publish to several LMSs |
| JavaScript escape hatch | Present | HTML Extension objects, Run JavaScript; minified runtime |
| Translation export | Present | RTF/HTML and XLIFF; multi-language publish (Desktop) |
| Desktop single-author; cloud review | **Beyond** | Online: check-out at any tree node; ReviewLink for review |
| AI assistant | Partial | Online only: course and page drafts; no logic writing; Desktop has none |
| *Usually missing:* stable, author-controlled interaction IDs | **Partial** | Name prefix + internal ID; timestamp optional |
| *Usually missing:* open or diffable source; co-editing | **Partial** | Title is XML (community, 2014); Desktop "export as XML" (KB 2015); Online co-editing by locks; no diff |
| *Usually missing:* linked reuse, shared variables across projects | Missing | Library objects are copies (community 2008; vendor blog); cross-title variables only through cookies |
| *Usually missing:* logic listing or export | **Partial** | Actions are visible as nodes in the Title Explorer; Variable Manager has Usage and an Unused tab; title XML |
| *Usually missing:* objectives or tags on questions | Missing | None found |
| *Usually missing:* update without re-upload | Missing | Republish |
| *Usually missing:* responsive reflow | Partial | Views auto-position and scale with overrides; not a flow layout |

**Beyond baseline:** tree inheritance with exclusion lists; device-view property inheritance with marked overrides; per-language builds from translation files; a project-wide "Use Web Accessibility Settings" mode; an AI disclosure notice inserted into generated courses.
Lens applied: depth on the interaction data model (help, runtime JS, community XML snippets), reported identity, logic review, localization and AI writes. Media in one line: screen recorder and editor since 19, TTS with lexicons (21), characters, the Asset Library, CenarioVR, Training Arcade and BranchTrack bundles.

## 4. Facts

- **Timeline (vendor):** Online 4.0 (10 Nov 2017: Seamless Play default, HTML5-only option, CSV questions); Desktop 19 (Jun 2020: timeline, screen recorder, XLIFF; Camtasia and Snagit no longer bundled); Desktop 21 (18 May 2021: "Titles are now called Projects", ModDev frameworks); 21.2 (3 May 2022: ELB Learning rebrand, "no new features"); Online 6.0 (10 Jun 2023: AI Course Wizard); Desktop 22 (27 Aug 2024: SaaS, no version numbers, WCAG 2.2 checker); Desktop 22.4.0 (11 Aug 2026: multi-language captions); Online 7.3 (20 Sep 2026), 7.3.1 (8 Nov 2026), 7.3.4 (24 Nov 2026).
- **Lifecycle:** support for Publisher 18 and Inspire 18 ended 31 Dec 2024 (vendor KB).
- **Pricing (G2, Nov 2026):** from US$999 per authoring seat per year (Silver or Gold), US$1,999 (Platinum with CenarioVR); Gold Suite bundles Lectora, MicroBuilder, ReviewLink and the Asset Library (vendor page).
- **Market signals:** G2 4.1 (55 reviews); Capterra 4.4 (63), Nov–Dec 2026. Both are far fewer reviews than Captivate (204/222).
- **Source format:** XML title files (.awt per users; Online `.pkg` is a zip holding the title XML, community 2013); library objects `.awo` (Desktop) and `.wwo` (Online), moved between them through `.pkg`.
- **Online/Desktop divergence:** AI is Online-only; Multi-language Publishing is Desktop-only (translation KB, Nov 2021); title and text-block language options and audio captions were Desktop-only per the Oct 2023 checklist (whether the Web Accessibility option itself is Desktop-only isn't stated). Online notes since then mention "accessible projects" (6.1, Aug 2023), so the Online gap may have narrowed (unverified).

## 5. Data model

Recovered from vendor help, the published runtime (`trivantis-cookie.js`, `trivantis.js`, read as code) and community snippets of title XML. No title file was opened.

```
Title (Project since 21) .awt = XML                            [community 2014; KB export 2015]
  props: page size, theme, Web Accessibility mode, publish string set,
         RCD views enabled{tablet, phone}                       [documented]
  resource { id (integer, e.g. 380), resourcetype: image|… }   [from export snippet, 2016]
  Tree: Title → AssignableUnit? → Chapter → Section* → Page;    [documented]
        Test → TestSection → QuestionPage; Survey
    every container: objects[], inheritSettings {
        mode: ALL | NONE | SPECIFIC, excluded: [objectRef] }   [documented]
    order of objects in a container = z-order = screen-reader order;
        inherited title → chapter → page order; "Set Reading Order to Last" on groups  [documented]
  Object { name (→ alt text, → translation unit, → interaction-ID prefix),
           emptyAlt?, alwaysOnTop?, states{normal, hover, down, selected, visited, disabled, custom},
           perView overrides {position, size, textScale, resource}  [documented]
           — NOT overridable per view: actions, triggers, transitions, form props }  [documented]
  Action (an object in the tree) { trigger (On click, On show, Scroll into view,
           On Variable Change, timeline…), action (Go To, Modify Variable, Change Contents,
           Run Action Group, Process Question, Focus, Reset Variable, Run JavaScript…),
           target, conditions[] { variable | AU/chapter/section/page/test/survey,
           relation (Equal…Contains, Is Correct, Is Passed, Is Empty, Is Completed…),
           value | VAR(x) | RAND(a,b) }, combine: All | Any, else action? }  [documented (help 4300, 4310); Else from community 2016; trigger and action lists partial]
  Variable { name (unique, spaces → _), value: number | string, description?,
             retainBetweenSessions: bool }; Reserved vars incl. AICC_* and CM_*  [number|string documented (help 4340); description from 7.0 notes; reserved vars and retention from code; naming rule not found in the help pages opened]
  Question { name, type, internal ID }                          [community; inferred]
Published HTML: one page file per page + trivantis*.js runtime (minified)  [community; from code]
  variable persistence: LectoraPermCookie_<title>/LectoraTempCookie_<title>, |name=value| chunks
    of < 4000 chars, path=/; under SCORM, non-AICC vars → cmi.suspend_data "name=value;";
    AICC_* vars mapped onto cmi.core.* (1.2) or cmi.* (2004)  [from code]
  cmi.interactions.n.id = <question name>_<internal id>[_<timestamp>]  [documented option; community format]
Library object (.awo/.wwo) = selected objects + their variables, inserted as a copy  [vendor blog; community 2008]
Translation: RTF/HTML or XLIFF per scope; marker lines "##~~Do not edit this line.N~~##";
  Publish String Set per language; multi-language publish → /<folder>/ per language  [documented]
Online history: check-out {title | chapter | section | page | object}; check-in {comment};
  versions {date, author, comment}; restore | restore as new title  [documented]
```

- **Enables:** structure and logic written once per subtree; per-device layout as recorded overrides of one source; per-language builds without stored variants; LMS reports keyed by a name the author controls.
- **Prevents:** reuse across titles (copies only); identity that survives a rename (the name is the ID prefix, and alt text and translation edits change it, Claude's inference); typed variables (strings and numbers only).
- **Logic as data:** actions sit in the same tree as content, so the Title Explorer *is* a logic listing, but there is no filtered or printable view. The XML title file holds the logic (inferred from the export and repair threads; schema unverified).
- **Variables are name-keyed everywhere:** in cookies, suspend data and VAR() references. Reserved variables model the LMS data model as variables (from code).
- **Design context:** nothing. No objective field on questions, tests or pages. The nearest hooks are AU and test containers, the per-container tracking conditions (Is Started, Is In Progress, Is Completed) and Is Passed / Is Correct on test and question variables (help 4310).

## 6. How it works

- **Authoring model:** a page tree with inheritance; ModDev frameworks and wireframe templates (21); responsive views; PowerPoint import.
- **Design context:** none read by anything.
- **Collaboration (Online):** check out a title, chapter, section, page or single object. Locked items show green to the holder and red to others. Check-in takes a comment, "Keep Checked Out" holds the lock, Title History lists versions, and restore works in place or as a new title (vendor blog, undated). No diff. Collaborators can view dialog fields without checking out (7.0, Sep 2024). Merge messages were improved in 7.3 (Sep 2026).
- **QA:** the Accessibility Checker gives red errors and blue warnings, jumps to the page, and warns about media it can't verify; it was updated to WCAG 2.2 (Desktop 22, Aug 2024). Whether it blocks publishing isn't documented. Publish errors such as E5043 did block until 7.3.
- **Accessibility:** one switch, "Use Web Accessibility Settings", changes many defaults at once: alt tags always published, inaccessible media skins and rollover controls off, a language property on text blocks, visible focus indicators with author-set colour and width (checklist, Oct 2023). Since Online 6.1 (Aug 2023), images and shapes in accessible projects default to empty alt. The VPAT (12 Oct 2023) marks every WCAG 2.0–2.2 criterion A–AAA "Supports", including 2.1.3 Keyboard (No Exception) while listing drag-and-drop, matching and Likert as exceptions. Its entries describe what authors *can* do. Independent: a 2026 forum post reports JAWS reading Next/Previous up to three times, unclear multiple-choice keyboard use and a Help button that moves at 200–400% zoom in a Lectora Online SCORM course aimed at AAA. No reply resolved it (Articulate community, posted about Nov 2026). Online 7.3 (Sep 2026) stopped tabbing from changing button states, which may bear on the first issue.
- **AI (Online only):** the Course Wizard (6.0, 10 Jun 2023) takes a topic, 1–15 pages and a theme, and in about 60 seconds produces text pages with image placeholders (vendor blog, 15 Jun 2023). AI Insert Page (6.2, Oct 2023) adds one page. Prompts aren't saved, so refining means a new prompt. The provider is OpenAI as a sub-processor. Org admins can turn AI off (6.2.3, Mar 2024). The preview shows content in the chosen translation language (7.3.1, Nov 2026). Generated courses get an editable **learner notice** on the first page ("The author generated this course, in part, using AI", plus a statement that the author reviewed it and takes responsibility) and an author notice; orgs can override both (vendor KB, undated). The vendor's own blog says "This isn't really a full course" and authors should add a title page, a learning objectives page and a quiz or knowledge check. AI writes no logic, questions or objectives.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Within a title: inheritance (live, with exclusions). Across titles: library objects copied, and an inserted object "forgets that it is a library object" (community 2008); no update path for shared pieces across courses ("no way to auto-update", community 2014) |
| Updating a delivered course | Republish and re-upload; direct publish to CourseMill and several LMSs |
| Localization and variants | One source language; translated RTF/XLIFF either imported over the text or used as per-language publish inputs |
| Identity of items and records | Integer resource IDs in XML; reported IDs = name + internal ID (+ timestamp); variables by name |
| How AI writes reach content | New course or inserted page, generated directly; disclosure notice added; no changeset |
| How review or sign-off binds to content | ReviewLink comments on a published copy; check-in comments in Online history |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Reuse: copy ↔ link ↔ link with override | Link with exclusion *inside* a title (inheritance); copy *across* titles | Navigation, branding and logic written once per subtree | Two reuse models; cross-title changes are manual | Inheritance help; library threads |
| Change: one-off ↔ rule | Position in the tree is the rule | New pages are right by default | Exceptions are exclusion lists per container, invisible from the inherited object (Claude's inference) | Inherit Settings help |
| Variants (device) | Property inheritance with marked overrides; logic fixed across views | One logic model per page | Overrides are layout only; Reset returns the computed layout | RCD help; 2016 thread |
| Variants (language) | Build-time inputs, not stored variants | Source stays clean | No stale flag; translation files drift from the source unseen | Translation blog |
| Identity | Author name as ID prefix | Readable reports | The same name is alt text and translation text | SCORM options; checklist |
| Collaboration | Pessimistic locks at any tree node | No merge conflicts | Lock waits; no diff | Version control blog |
| AI role | Generates a draft from a topic | Fast start | No objectives or audience; prompts discarded | AI KB; blog |

## 8. Reversals and removals

- **R-95: a blocking publish check became a warning (Online 7.3, 20 Sep 2026).** Publishing SCORM without an Exit Project action used to fail with E5043; it now warns, and the publish report keeps a reminder. Stated reason (partial): SCORM itself doesn't require an exit action; the note still calls the action best practice. Lesson (Claude's): a block stricter than the delivery standard, on a best-practice item, gets softened to advice. A gate should say whether it enforces the standard or house practice, with an override route from day one. Bears on P-33 and the gate-policy candidate.
- **R-96: numbered perpetual versions became SaaS (Desktop 22, 27 Aug 2024).** "Say goodbye to version numbers", with continuous updates through the Gold Suite subscription; v18 support ended 31 Dec 2024. The change forced republishing once: the Chrome Unload→Pagehide fix (22.0.1, Oct 2024; Online 7.1, Mar 2025) says older content "may need republishing". Extends R-51 (Captivate's lifecycle) as another subscription move; lesson (Claude's): continuous runtime updates need learner-impact labels (P-42).
- **R-97: the Inspire bundle ended (Lectora 19, Jun 2020).** "Lectora Inspire 18" became "Lectora 19". Camtasia and Snagit were no longer included and were replaced by a built-in recorder and editor; v18 owners kept them without updates (Learning Guild, 24 Jun 2020; community thread, 30 Sep–1 Oct 2020). No vendor reason was found.
- **Flash and browsers:** an HTML5-only publish option (Online 4.0, Nov 2017); IE9 and earlier dropped (4.9, Sep 2020); all IE blocked with a message (7.3, Sep 2026). Confirms R-15. The date Flash output was finally removed wasn't found.
- **Minor:** "Titles" renamed "Projects" (21, May 2021); the "Convert to short names" option removed, short names always used (Online 6.1, Aug 2023); SOM retired (Online 5.2.5, Jan 2023; Desktop 21.4.1, Feb 2023; what SOM was is unverified).
- Checked: Online release notes 4.9–7.3.4, Online 4.0 notes, Desktop 21.x and 22.x notes, the v18 end-of-life notice, the "new name" announcement.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Online: commented check-ins, history, restore; no diff or branch | Version control blog |
| 1c | No CSS-like styling | Tree inheritance acts like a cascade for *objects*, not styles; the accessibility mode is a project-wide behaviour rule | Inheritance help; checklist |
| 1f | Lock-in | XML title source (Desktop export), but no documented schema | KB 2015; community |
| 5 | Collaboration means duplicating files | Online check-out per node avoids copies | Version control blog |
| 6 | Review means reverse-engineering | Logic sits in the tree beside content; Variable Manager usage; no printable logic table | Help 4360 |
| 9 | QA is manual | Accessibility Checker with jump-to; one publish block downgraded (R-95) | Checklist; 7.3 notes |

Nothing notable on: 1b, 1d (page metaphor kept), 1e, 1g, 2, 3, 4, 7, 8, 10.

## 10. Distribution and standing

Channel: suite bundle (Gold Suite with ReviewLink, MicroBuilder, the Asset Library, BranchTrack, CenarioVR and Training Arcade) plus direct publish into its own CourseMill LMS and partner LMSs. Review counts are a quarter of Captivate's. Claude's hypothesis: it holds an accessibility- and government-led niche, with little development seen by some users (Capterra, 5 Mar 2025: "there hasn't been a ton of development into it over the years").

## 11. What users say

- **Praise:** power through variables, JavaScript and custom code; accessibility and responsive output (Capterra 2023); value against competitors in some reviews.
- **Complaints:** a steep learning curve (Capterra 2017–2025; G2 summary); bugs and breakage on new versions (Capterra 2017, 2025); converting fixed-size courses to mobile (Capterra Oct 2025); "Only about 3/4 of features" of Captivate and Storyline 360 (Capterra 6 Mar 2025); price for small firms.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-108 (tree inheritance with exclusion), P-109 (AI disclosure notice in generated content); extends P-85, P-01, P-08, P-04, P-03, P-45, P-07, P-33, P-57, R-18, R-15, R-51.
- **Pitfalls:** one name field serving as report ID, alt text and translation unit; exclusions invisible from the parent; two reuse models (live in a course, copied across courses); a block stricter than the delivery standard that later had to be softened.
- **Feature scope candidates:** blocks placed on a module or section that appear on every descendant page, with exclusions listed on the source block too (v1, small); effective-source display ("inherited from Section 2", "excluded here"); device-view overrides marked and resettable, with logic not overridable per view (Later, designed for in v1); per-language builds from translation files as an export option (Later); AI-content disclosure as a configurable output block (v1, cheap).
- **ADR candidates:** separate identity, label, alt text and translation unit on every block (Armature/tool, v1); inheritance semantics: what a descendant can exclude or override, and whether logic inherits (tool).
- **Open questions:** new evidence for "Positioned (canvas) content… reading order" (reading order = layer order = tree order, inherited first); "one layer mechanism for locale/adaptation/edition" (a build-input model as a fourth option); "Reuse by reference vs rule" (Lectora shows reuse by *position* as a third form); the gate-policy candidate (R-95).

## 13. Gaps

- No hands-on use, no `.awt` or `.pkg` opened, no published Lectora page HTML read (one fetch failed). Action and trigger lists are partial, and how actions and conditions are stored in XML is unverified.
- The interaction-ID format rests on 2007 and 2009 community posts plus the documented timestamp option; current output is unverified. That the internal ID equals the XML resource `id` is inferred.
- How edits to an inherited object behave (one object, so edits show everywhere) is inferred from the model; the help doesn't say. Exclusion when a parent and child define the same object is undocumented.
- Whether the Accessibility Checker blocks publishing; Online's current accessibility parity with Desktop.
- Whether Desktop's XML export survives in 22.x; whether the title XML has a published schema (a `lectora.dtd` is mentioned in a thread title only).
- Whether variables sharing a name across titles share retained values. The cookie name includes the title (from code), so probably not.
- AI notice text and admin controls come from an undated KB page.

## 14. Sources

All accessed 2026-12-01.

- [ELB Learning: Lectora product page](https://products.elblearning.com/create-learning/lectora)
- [Lectora Online release notes](https://knowledgebase.elblearning.com/lectora-online-release-notes)
- [Lectora Desktop release notes (22.x)](https://knowledgebase.elblearning.com/lectora-desktop-release-notes-1)
- [Lectora Desktop version 21 release notes](https://knowledgebase.elblearning.com/lectora-desktop-version-21-release-notes)
- [Lectora Desktop release notes hub and v18 end-of-life statement](https://knowledgebase.elblearning.com/lectora-desktop-release-notes)
- [Lectora Online 4.0 release notes](https://www.trivantis.com/release-notes/lectora-online-4-0)
- [New Lectora Desktop update: new name and enhancements](https://elblearning.com/lectora-updates-collection/new-lectora-desktop-update-new-name-new-enhancements)
- [Help 21.5: Inheritance settings](https://public.lectora.com/help/Lectora/21.5/ENG/Lectora_Help/Content/780.html)
- [Help 21.5: Understanding inheritance](https://public.lectora.com/help/Lectora/21.5/ENG/Lectora_Help/Content/120.html)
- [KB: Working with inheritance in Lectora](https://knowledgebase.elblearning.com/working-with-inheritance-in-lectora)
- [Help 21.5: Specifying conditions](https://public.lectora.com/help/Lectora/21.5/ENG/Lectora_Help/Content/4300.html)
- [Help 21.5: Defining conditions](https://public.lectora.com/help/Lectora/21.5/ENG/Lectora_Help/Content/4310.html)
- [Help 21.5: Working with variables](https://public.lectora.com/help/Lectora/21.5/ENG/Lectora_Help/Content/4330.html)
- [Help 21.5: About variables](https://public.lectora.com/help/Lectora/21.5/ENG/Lectora_Help/Content/4340.html)
- [Help 21.5: Using the Variable Manager](https://public.lectora.com/help/Lectora/21.5/ENG/Lectora_Help/Content/4360.html)
- [Help 21.5: Responsive Course Design](https://public.lectora.com/help/Lectora/21.5/ENG/Lectora_Help/Content/91.html)
- [Help 21.5: Specifying SCORM options](https://public.lectora.com/help/Lectora/21.5/ENG/Lectora_Help/Content/6561.html)
- [CourseMill 7.5 admin guide: publishing from Lectora](https://www.trivantis.com/help/CourseMill/7.5/en/AdminGuide/Content/FromLDLO.html)
- [KB: Guide to translation in Lectora and Lectora Online](https://knowledgebase.elblearning.com/the-guide-to-translation-in-lectora-and-lectora-online)
- [ELB blog: Translating content in Lectora (Dec 2014)](https://blog.elblearning.com/translating-content-lectora-tools-publishing-features)
- [KB: Utilizing generative AI features in Lectora](https://knowledgebase.elblearning.com/utilizing-generative-ai-features-in-lectora)
- [ELB blog: AI Course Wizard in Lectora Online (Jun 2023)](https://blog.elblearning.com/magically-create-courses-with-the-ai-course-wizard-in-lectora-online)
- [KB: Creating accessible content (checklist, Oct 2023)](https://knowledgebase.elblearning.com/how-to-use-lectora-to-create-accessible-courses)
- [Lectora VPAT (12 Oct 2023)](https://knowledgebase.elblearning.com/hubfs/Downloadables/Customer%20Success%20and%20Knowledge%20Base/Lectora%C2%AE%20and%20Asset%20Library/LectoraVPAT-Document_2023_10_v2.pdf)
- [KB: Seamless Play](https://knowledgebase.elblearning.com/seamless-play-lectora)
- [KB: Customizing views in RCD](https://knowledgebase.elblearning.com/customizing-views-in-responsive-course-design-rcd)
- [KB: Disabling responsive views](https://knowledgebase.elblearning.com/disabling-publish-of-responsive-design-in-lectora)
- [KB: Saving a value in a cookie](https://knowledgebase.elblearning.com/how-do-i-save-a-value-in-a-cookie-in-the-users-browser-to-be-accessed-in-another-session)
- [KB: Exporting a title for sharing](https://knowledgebase.elblearning.com/how-to-export-your-title-for-sharing)
- [KB: .awt file associations](https://knowledgebase.elblearning.com/lectora-file-associations-awt-files)
- [KB: Status action conditions](https://knowledgebase.elblearning.com/status-action-conditions)
- [ELB blog: Reusing content with library objects](https://oldies.elblearning.com/blog/reusing-content-library-objects-lectora-lectora-online-2)
- [ELB blog: Version control in Lectora Online](https://oldies.elblearning.com/blog/version-control-lectora-online-cloud-authoring-tool)
- [Published runtime: trivantis-cookie.js (HHS LMS)](https://lms.learning.hhs.gov/content/prod_content/cninv000000000025775/trivantis-cookie.js) (code)
- [Published runtime: trivantis.js (NYS)](https://nyslearn.ny.gov/Scorm/DTF/SOC22/trivantis.js) (code)
- [Business Wire: Lectora Desktop 21 (18 May 2021)](https://www.businesswire.com/news/home/20210518005012/en/eLearning-Brothers-Releases-Lectora-Desktop-21-for-Powerful-eLearning-Authoring)
- [Business Wire: eLearning Brothers acquires Trivantis (28 Apr 2020)](https://www.businesswire.com/news/home/20200428005627/en/eLearning-Brothers-Expands-Learning-Solutions-with-Acquisition-of-Trivantis-and-Edulence)
- [Learning Guild: Toolkit, the Lectora 19 update (Ganci, Jun 2020)](https://www.learningguild.com/articles/toolkit-the-lectora-19-update) (independent)
- [G2: Lectora reviews](https://www.g2.com/products/Lectora/reviews) (independent)
- [Capterra: Lectora reviews](https://www.capterra.com/p/205885/Lectora/reviews/) (independent)
- [Articulate community: ELB Lectora accessibility issues with JAWS (2026)](https://community.articulate.com/discussions/accessibilityforum-board/elb-lectora-accessibility-issues-with-jaws/1245811) (independent)
- [WebAIM list message (Sep 2020)](https://webaim.org/discussion/mail_message?id=45297) (independent; no Lectora content)
- ELB community threads: [XML format error (.awt is XML)](https://community.elblearning.com/topics/quoterror-in-xml-format-invalid-data-in-tagquot-message-when-opening-lectora-file-3dad68fb); [Test interaction and question variable name (2007)](https://community.elblearning.com/topics/test-interaction-ampamp-question-variable-name-33d42f73); [Decoding the LMS question code (2009)](https://community.elblearning.com/topics/question-code-decoding-the-lms-reported-question-code-ea840704); [Unique question ID in LMS reporting (2013)](https://community.elblearning.com/topics/unique-question-id-in-lms-reporting-166f45cc); [How library objects function (2008)](https://community.elblearning.com/topics/how-library-objects-function-544e3b79); [Templates and universal changes (2014)](https://community.elblearning.com/topics/lectora-templates-and-universal-changes-86ae60ae); [Attached external folder (2013)](https://community.elblearning.com/topics/updating-files-from-attached-external-folder-3543aa17); [Export to XML from Lectora Online (2013)](https://community.elblearning.com/topics/export-to-xml-from-lectora-online-d1de5d03); [Pass variables between titles (2009)](https://community.elblearning.com/topics/pass-variables-between-lectora-titles-1edc62da); [Multiple conditions (2016)](https://community.elblearning.com/topics/multiple-conditions-a6a69a36); [RCD reset overrides (2016)](https://community.elblearning.com/topics/rcd-reset-overrides-3b76ed49); [Camtasia and Snagit (2020)](https://community.elblearning.com/topics/camtasia-ampamp-snagit-9a5b8d66); [Function of .js files (2018)](https://community.elblearning.com/topics/help-with-the-function-of-js-files-876f73fa); [HTML page names (2009)](https://community.elblearning.com/topics/html-page-names-1929cee3)

Failed fetches: Capterra product 127307 (client error); a published Lectora course folder on tac.vic.gov.au (client error); www.elblearning.com/lectora and trivantis.com help URLs redirected (followed to products.elblearning.com and public.lectora.com).

---
