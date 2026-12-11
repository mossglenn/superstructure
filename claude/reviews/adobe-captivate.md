Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#f989ab02-8443

# Review: Adobe Captivate (new), with Captivate Classic as the contrast

Adobe Captivate 12–13 ("all-new") and Captivate Classic 11.8.x (Adobe) · as of 2026-11-28 · reviewer Claude · Full · tool type: 15. Slide/interaction authoring (Storyline class) · basis: desk research, hands-on no, Amos's notes no · 36 sources opened · evidence tier A (vendor docs and release notes, Adobe eLearning blog, independent review sites, community threads; published-output data model partly unrecovered)

**Expected idea:** A ground-up rewrite: which features and project files didn't survive the move from Classic to new Captivate, and why. · **Held?** Yes, and sharper than expected: the rewrite removed exactly the type-15 "usually missing" items Classic had (author-set interaction IDs, a printable interaction table, parameterized logic reusable across projects), and the migration path still excludes responsive Classic projects. Adobe's stated reasons are thin ("two different technology stacks", Flash-dependent widgets). · **Matches queue description?** Yes.

## 1. What's different here

1. **Parameterized logic reusable across projects (Classic shared actions), then removed.** A Classic shared action is an advanced action whose objects, states and audio become compulsory parameters and whose variables and literals can be optional ones, each described for reuse. It is stored in the project Library with a Usage list, exported as a `.cpaa` file and imported into other projects, where missing variables are created automatically (vendor says). One expert reports "more than 50%" of her actions end up shared (independent, Weymeis 2021). The new Captivate (12.0, Jul 2023) has no equivalent: interactions are reused by copy and paste only. **New**, proposed P-76; its removal is part of R-50. It answers P-45's limit line ("logic is per slide and copied, not shared").
2. **Classic had two type-15 "usually missing" items; the rewrite dropped both.** (a) **Author-set interaction IDs:** each scorable object and question carries an editable Interaction ID (Properties panel, Quiz tab; practitioner threads 2018, 2021), shown as a column of the Advanced Interaction panel, and an expert states it stays the same across sessions and users (2019). The new Captivate docs describe only a quiz-level prefix plus generated IDs per learner action (an incorrect then correct answer yields two IDs). (b) **A logic listing:** Classic's Advanced Interaction panel (F9) lists every interactive object by slide with success and failure targets, points, attempts and Objective/Interaction IDs, and prints as a table; the Advanced Actions dialog has a Usage button (where-used per action). Neither appears in the new Captivate docs. **Counter-evidence** to the baseline reading that positional IDs and no logic listing hold across the type. **Extends R-18** (identity) and **P-03** (where-used for logic).
3. **A rewrite whose migration excludes the product's own premise.** The Classic importer (13.1 beta, 15 Apr 2026) is one-way, needs 11.8.3+, and imports slides only as non-responsive. It refuses responsive (Fluid Boxes or Breakpoints), VR and video-demo projects outright; it drops masters and themes, drag-and-drop, motion paths, slide notes and several question types (pretest, Likert, hotspot, fill-in-the-blank); multi-state objects arrive view-only; advanced actions import but must be verified. An Import Logger lists issues by error type and severity with slide links and workarounds, and resolved issues can be archived. **Extends R-45** (retire linked reuse only with a tested migration) and **R-21** (a rewrite drops fine controls); the logger **Extends P-33**.
4. **Instructive failure: a sunset deadline set, then lifted.** Adobe told users in Jul 2024 it would bring "all the functionality from Captivate Classic" over by the end of 2025 and migrate everyone before sunsetting Classic; on 17 Mar 2025 it said "the previous 2027 deadline has been lifted" and Classic would be supported "until you've successfully transitioned". As of Nov 2026 the FAQ still says Video Demo and VR "will be added" in upcoming updates, and both apps ship in one subscription. **R-51**.

*If Captivate disappeared:* the only shipped example of logic packaged as a parameterized, cross-project template, and the clearest record of what a rewrite costs an installed base.

## 2. Snapshot

Captivate is Adobe's slide-based authoring tool for simulations, quizzes and interactive eLearning, sold by subscription (Windows and macOS). Since Jul 2023 it ships as two incompatible apps: the rebuilt, responsive-by-default Captivate (`.cpt`) and the legacy Captivate Classic (`.cptx`), kept for existing projects.

## 3. Baseline check (type 15, provisional)

| Baseline item | New / Classic | Note |
|---|---|---|
| Fixed canvas, timeline, layers, object states | Partial / Present | New is responsive by default, "Fixed" is a project setting; no layers found in new docs; custom states in both |
| Triggers/actions with conditions | Present / Present | New: 32 actions listed, If-Else and While, AND/OR (P-45). Classic: advanced and shared actions |
| Variables (Boolean, Number, Text) shown in text | Present / Present | New `$$var$$`; Classic had many more system variables |
| ~20 question types, banks, draws | Partial / Present | Pools returned in 12.4 (13 Sep 2024) |
| Spreadsheet question import | Present (CSV, 12.3) / Present (GIFT, CSV) | New CSV has no partial scores |
| Masters, themes, live text styles | Partial / Present | New: theme cascades to unmodified objects; no master slides |
| HTML5, SCORM 1.2/2004, xAPI, AICC | Present / Present | |
| JavaScript escape hatch | Partial / Present | New API: get/set variables, play/pause/next, show/hide, events |
| Translation export | Partial / Present | New: Word export/import of project content (12.3); Classic: Word captions and XML |
| Desktop single-author; cloud review | Present / Present | New: Share for Review (12.3) |
| AI assistant | Partial / Missing | New: text, images, avatars, transcripts, TTS; no AI writes logic |
| *Usually missing:* author-controlled interaction IDs | Missing / **Present** | Classic Interaction ID field (buggy revert reported 2018) |
| *Usually missing:* logic listing | Missing / **Partial** | Classic Advanced Interaction panel, printable; Usage per action |
| *Usually missing:* cross-project shared logic | Missing / **Present** | Classic shared actions (`.cpaa`) |
| *Usually missing:* author-time logic checks | **Partial** / Missing | New flags incomplete interactions (red dot, warning on action card) |
| *Usually missing:* responsive reflow | **Present** / **Present** | New blocks; Classic Fluid Boxes |

Lens applied: depth on interaction model, reported identity, logic review, localization and the rewrite's losses; media in one line.

## 4. Facts

- **Timeline (vendor):** 12.0 "all-new" announced 30 Jun/1 Jul 2023, when 11.8 updated to 11.8.2 and was renamed Classic; 12.3 (2 Apr 2024: Share for Review, CSV import, theme reset); 12.4 (13 Sep 2024: question pools, project dimensions); 12.5 (21 Jan 2025: theme export, renamable text presets, AI TTS); 12.6 (2025, date not verified); 13.0 (3 Nov 2025: generative AI, PowerPoint import); 13.1 (15 Apr 2026: Classic and simulation import in beta, RTL authoring); 13.1.1 (23 Apr 2026); 13.2 (25 Aug 2026: avatar settings, WCAG 2.2 AA).
- **Pricing (adobe.com, Nov 2026):** US$39.99/month individual; team and enterprise via buying guide; Classic included at no extra cost; perpetual licences discontinued (Feb 2022); generative credits per plan.
- **Market signals:** Capterra 4.4 (222 reviews); G2 3.9 (204), Nov 2026. Community experts read falling forum activity as lost share (Oct 2025).
- **Source format:** both closed, mutually incompatible; no project recovery from published output (expert, 2020).

## 5. Data model

No project file or new-Captivate publish was opened; Classic structure comes from snippets quoted in community threads.

```
NEW CAPTIVATE (.cpt, closed)                                   [documented: FAQ]
Project { size: Responsive | Fixed, theme, variables[], quiz prefs }   [documented]
  Theme { colors[9] (as variables), textPresets[] (renamable, e.g. "heading 2"),
          imagePresets, componentPresets }  → export .cpth / zip     [documented]
  Variable { name, type: Number | True/False | String, initial,
             description, acceptedValues? }; system vars Quiz.Score, Date.*  [documented]
  Slide → content blocks (H1/H2 titles, 12.3) → objects { states: standard | custom }
  Interaction (slide | object) {                                   [documented]
    trigger: slide { Slide enter, Slide exit, Bookmark, Objects clicked,
                     Custom states viewed } | object { Click/Tap, Double-click,
                     Hover, Right-click, Mouse out },
    conditions?: If-Else | While over { standard state, custom state, variable,
                 content of element }, operators (equal, containing, empty…), AND/OR,
    actions[]: 32 kinds listed, ordered; merged actions run together; "Run JavaScript" }
  Reporting { standard, interactionIdPrefix, ID generated per attempt,
              objectiveId = quiz ID }                              [documented]
Published: SCORM package with dist/ webpack bundles (main.chunk.js,
  runtime~main.bundle.js) still referencing CPProjInit             [practitioner report, 2023]
  data schema inside the bundle                                    [unverified]

CAPTIVATE CLASSIC (.cptx, closed)
Published assets/js/CPM.js = CPProjInit (project data) + runtime components  [code: CPExternalizer]
  cp.model.data (alias cp.D) keyed by object name:                [from export snippets]
    SmartShape_1 { type:612, from, to, mdi:'SmartShape_1c', oca:'cp.jumpToNextSlide();' }
    SmartShape_1c { b:[l,t,r,b], uid:8827, dn:'SmartShape_1', accstr }
    Slide5832 { si[...] }; project_main.slides[]
  Actions stored as JavaScript strings (oca)                       [from export; advanced actions inferred]
Quiz object { Interaction ID (author-editable, Quiz tab), Objective ID, points }  [practitioner threads; panel columns documented]
Shared action { parameters (compulsory objects/states; optional variables,
  literals), descriptions } → Library + Usage → .cpaa              [documented]
Localization: Word captions {slide ID, item ID, text, updated text};
  XML with <trans-unit><source> (XLIFF-like)                        [documented]
```

- **Enables (Classic):** author-set LMS IDs; a printed scoring and branching table; cross-project logic templates.
- **Prevents (new):** author-keyed reports; the LMS sees prefix plus generated IDs (Claude's inference from the docs).
- **Logic as data:** Storyline publishes triggers as JSON; Classic publishes actions as JavaScript strings, harder to parse back into records (Claude's inference); the new bundle's format is unknown.
- **Design context:** no objective field. "Objective ID" is the quiz's ID; pools (12.4) can be named "by objective", nothing more.
- **Variants:** none in either; one project per language.

## 6. How it works

- **Authoring model (new):** responsive blocks with device previews, a Fixed mode, and a widget gallery. Classic offered Fluid Boxes (one flow layout) or Breakpoints (per-device layouts, edits repeated; Adobe blog, 2019).
- **Logic review:** new interactions are visible only per object or slide; a red dot and an action-card warning flag incomplete ones. No listing, print or export.
- **Styles:** theme edits "cascade to all the slides and objects" except objects changed in Visual properties; a reset clears overrides. Storyline's live-style shape (P-07), without documented semantic roles.
- **Localization:** Classic: Word caption export (slide and item IDs) and XLIFF-like XML. New: Word export/import (12.3, practitioner reports), no Preferences export (quiz labels re-entered per project), RTL (13.1); Adobe Support (Apr 2026) suggests separate projects plus a language-selector slide. One project per language in both; no in-file variants.
- **AI (13.0+):** text, images (Firefly), avatar narrators and transcripts; AI TTS (12.5). Gated by user preferences and Admin Console roles, though third-party audio generation "can't currently be blocked at the organization level". No AI quiz or logic writing documented.
- **Media and skins (one line):** screen simulations (demo, training, assessment from one recording), TTS, avatars, playbar and TOC; Video Demo and VR remain Classic-only.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | New: copy/paste and theme export. Classic: shared actions (template, edit propagation unverified) |
| Updating a delivered course | Republish and re-upload |
| Localization and variants | One project per language; Word/XML export (Classic), Word export (new) |
| Identity of items and records | Classic: author-set interaction IDs. New: prefix plus generated per-attempt IDs |
| How AI writes reach content | Direct generation into slides; no changeset documented |
| How review binds to content | Share for Review comments on an uploaded copy |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Rewrite ↔ evolve | Ground-up rewrite, two apps in one licence | Responsive blocks, modern UI, AI | Three years without parity; one-way partial import | FAQ; roadmap; import doc |
| Structure | Blocks imposed (new) vs free layout (Classic) | Reflow without per-view work | "Wildly inflexible" layouts; no masters | Aug 2023 thread |
| Reuse | Copy (new) vs parameterized template (Classic) | Simpler model | Duplicated logic per object | Shared actions docs |
| Identity | Generated per attempt (new) | No ID upkeep | Reports can't be keyed by the author | Quizzing preferences |

## 8. Reversals and removals

- **R-50: the rewrite's removals (12.0, Jul 2023).** Practitioner lists (Jun–Aug 2023, Jul 2024): advanced and shared actions, most system variables, Fluid Boxes and Breakpoints, theme masters, object styles, libraries and Creative Cloud round-trips, question pools, Branch Aware, quiz On Enter events, Preferences export, GIFT partial scores, Video Demo, VR. Restored: conditional "interactions", pools (12.4), fixed size (12.4–12.5), theme export (12.5), Classic import (13.1 beta). Still missing Nov 2026: shared actions, masters, Video Demo, VR. Stated reason (FAQ, differentiation page): "two different technology stacks"; Flash-dependent widgets. Lesson (Claude's): **Extends R-21 and R-06**; a rewrite needs a parity list and migration tests from day one.
- **R-51: Classic sunset deadline lifted (17 Mar 2025).** The 2027 end of support was dropped for "until you've successfully transitioned"; the Jul 2024 promise of full parity by end of 2025 was missed. **Extends R-45** (retire only with a migration that keeps what users rely on) and R-04.
- **Instructive failure, the importer:** section 1, item 3; imported increment/decrement can also show NaN (13.1 known issue).
- **R-15 confirmed:** Flash-dependent Classic widgets and SWF content don't import.
- Checked: release notes 12.1–13.1, 13.2 announcement, FAQ, differentiation page, roadmap and migration posts.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1f | Lock-in | Two closed formats, mutually incompatible; one-way import | FAQ; import doc |
| 6 | Review means reverse-engineering | Classic printed an interaction table; new has none | Advanced Interaction doc |
| 7 | Exported assets aren't editable | No project recovery from output | Expert reply, 2020 |
| — | Amos: positional interaction IDs | Not in Classic (author-set); new generates per attempt | Section 1 |

Nothing notable on: 1a, 1b, 1c (see P-07), 1d, 1e, 1g, 2, 3, 4, 5, 8, 9, 10.

## 10. Distribution and standing

Channel: standalone subscription with direct publish to Adobe Learning Manager (12.4). No adoption data; Claude's hypothesis: the rewrite chased Rise's responsive market and lost Classic's ceiling users.

## 11. What users say

- **Praise:** modern UI and drag-and-drop blocks; simulations and quizzes (Capterra 2025).
- **Complaints:** missing Classic features, inflexible layouts (Adobe Community, 2023–2025); learning curve, bugs, cost (Capterra 2024–26; G2); "multiple versions" confusion (G2, 2024).

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** New P-76; extends P-45, P-07, P-03, P-33, P-04, R-18, R-21, R-45, R-06, R-15.
- **Pitfalls:** a rewrite without a parity list; unsettable reported IDs; logic reused only by copy.
- **Feature scope / ADR / open questions:** logic templates with described parameters (Later, designed for in v1); a printable logic and scoring table (v1); reported IDs defaulting to record IDs (v1); a template-and-instance trigger schema (Tool ADR). Details in the proposals file.

## 13. Gaps

- No hands-on use; no `.cpt`, `.cptx` or new-Captivate publish opened. The new bundle's schema, and whether new Captivate allows per-question interaction IDs, are unverified (docs mention only the prefix).
- Classic CPM.js structure comes from short snippets; advanced actions compiled to JS strings is inferred. The Classic Interaction ID field's location comes from practitioner threads, not a vendor doc.
- Whether editing a Classic shared action updates existing instances is undocumented.
- New Captivate's Word export scope comes from practitioner threads, not a vendor doc.
- The 13.2 release notes and Classic 11.8.4 notes were blocked; Classic import's status after 13.1 (still beta?) is unverified.

## 14. Sources

All accessed 2026-11-28.

- [Adobe Captivate 13.1 release notes](https://helpx.adobe.com/captivate/help/adobe-captivate--13-1--release-notes.html)
- [Adobe Captivate 13.0 release notes](https://helpx.adobe.com/captivate/help/adobe-captivate--13-0-update--release-notes.html)
- [Adobe Captivate 12.5 release notes](https://helpx.adobe.com/captivate/help/adobe-captivate-12-5-update-release-notes.html)
- [Adobe Captivate release notes index](https://helpx.adobe.com/se/captivate/help/adobe-captivate-release-notes.html)
- [What's new in Adobe Captivate](https://helpx.adobe.com/captivate/help/whats-new.html)
- [Import Captivate Classic projects into Adobe Captivate](https://helpx.adobe.com/ro/captivate/help/import-captivate-classic-projects-into-adobe-captivate.html)
- [Adobe Captivate FAQ](https://helpx.adobe.com/captivate/help/frequently-asked-questions-adobe-captivate.html)
- [Captivate Classic vs All-New Captivate](https://helpx.adobe.com/captivate/help/how-to-differentiate-between-captivate-classic-and-all-new-captivate.html)
- [Create interactions](https://helpx.adobe.com/captivate/help/create-interactions.html)
- [Variables and conditional actions](https://helpx.adobe.com/fi/captivate/help/variables-conditional-actions.html)
- [Quizzing preferences](https://helpx.adobe.com/captivate/help/quizzing-preferences.html)
- [JavaScript interface for Adobe Captivate](https://helpx.adobe.com/captivate/help/javascript-interface-adobe-captivate.html)
- [Themes in Adobe Captivate](https://helpx.adobe.com/captivate/help/themes-captivate.html)
- [Generative AI overview](https://helpx.adobe.com/captivate/help/generative-ai-overview.html)
- [Captivate Classic: Advanced actions](https://helpx.adobe.com/se/captivate/using/advanced-actions.html)
- [Captivate Classic: Shared actions](https://helpx.adobe.com/captivate/using/shared-actions.html)
- [Captivate Classic: Advanced Interaction panel](https://helpx.adobe.com/captivate/using/edit-object-information-using-advanced.html)
- [Captivate Classic: Localized projects](https://helpx.adobe.com/captivate/classic/localizing-captivate-projects.html)
- [Captivate Classic: Import, export and delete content](https://helpx.adobe.com/captivate/classic/import-export-delete-content.html)
- [Upload Captivate output on SharePoint](https://helpx.adobe.com/captivate/kb/upload-captivate-published-output-sharepoint.html)
- [Adobe Captivate product page](https://www.adobe.com/products/captivate.html)
- [Coming soon: migrate Classic courses (Adobe eLearning, Mar 2025)](https://elearning.adobe.com/2025/03/coming-soon-solution-to-migrate-your-captivate-classic-courses-to-the-new-adobe-captivate)
- [New Captivate roadmap thread (Jul 2024)](https://elearning.adobe.com/2024/07/new-captivate-roadmap/)
- [Captivate 12.4 launch (Sep 2024)](https://elearning.adobe.com/2024/09/announcing-the-launch-of-adobe-captivate-12-4)
- [Captivate 13.2 is here (Aug 2026)](https://elearning.adobe.com/2026/08/adobe-captivate-13-2-is-here-discover-whats-new/)
- [Shared actions tip 5: parameters (Weymeis, 2021)](https://elearning.adobe.com/2021/09/shared-actions-tip-5-parameters)
- [Quiz localisation in new Captivate (Weymeis, Jul 2024)](https://elearning.adobe.com/2024/07/quiz-localisatton-new-captivate-tips-part-1)
- [Breakpoints vs Fluid Boxes (Adobe blog, 2019)](https://elearning.adobe.com/2019/03/breakpoints-fluid-boxes-whats-right-decision)
- [How to translate Captivate projects (Feb 2026)](https://elearning.adobe.com/2026/02/how-to-translate-adobe-captivate-projects-to-another-language-step-by-step/)
- [Captivate Classic files: migrate to new Captivate (community post, Mar 2026)](https://elearning.adobe.com/2026/03/open-captivate-classic-files-in-new-captivate/)
- [Adobe Community: Say hello to the all-new Adobe Captivate](https://community.adobe.com/questions-567/say-hello-to-the-all-new-adobe-captivate-229889)
- [Adobe Community: Captivate becomes Classic Captivate](https://community.adobe.com/t5/captivate-discussions/captivate-becomes-classic-captivate/m-p/13906530)
- [Adobe Community: Captivate 12 removes flexibility](https://community.adobe.com/questions-567/captivate-12-removes-flexibility-230098)
- [Adobe Community: Serious question, why use new Cp?](https://community.adobe.com/questions-567/serious-question-why-use-new-cp-231459)
- [Adobe Community: Classic support and timeline](https://community.adobe.com/questions-567/captivate-classic-support-and-timeline-1612722)
- [Adobe Community: Do you translate your eLearning modules?](https://community.adobe.com/questions-567/do-you-translate-your-elearning-modules-for-a-global-audience-229551)
- [Adobe Community: Captivate 12.3 import project content not working](https://community.adobe.com/questions-567/captivate-12-3-import-project-content-not-working-230736)
- [Adobe Community: Unable to change interaction ID (2018)](https://community.adobe.com/questions-567/unable-to-change-interaction-id-219305)
- [Adobe Community: Unique interaction ID per attempt (2019)](https://community.adobe.com/questions-567/unique-interactionid-per-attempt-223820)
- [Adobe Community: Interaction ID name/number (2021)](https://community.adobe.com/questions-567/interaction-id-name-number-227685)
- [Adobe Community: Setting cmi.interactions data (2022)](https://community.adobe.com/questions-567/how-to-set-cmi-interactions-data-in-captivate-228797)
- [Adobe Community: cp.model.data object information (2017)](https://community.adobe.com/questions-567/cp-model-data-get-information-of-object-215527)
- [Adobe Community: object text from CPM.js (2023)](https://community.adobe.com/questions-567/javascript-colon-get-object-text-from-cpm-js-229863)
- [Adobe Community: SCORM 1.2 file from Captivate 12](https://community.adobe.com/t5/captivate-discussions/issue-with-scorm-1-2-file-generated-using-captivate-12-version/m-p/14027422/highlight/true)
- [Adobe Community: reverse-engineering a cptx](https://community.adobe.com/questions-567/reverse-engineering-a-cptx-file-out-of-a-zip-file-226439)
- [Adobe Community: responsive design in Captivate 12.5](https://community.adobe.com/questions-567/responsive-design-in-captivate-12-5-231239)
- [CPExternalizer and CPCluster-example READMEs (raw GitHub)](https://github.com/perfectstrong/CPCluster-example)
- [Capterra: Adobe Captivate reviews](https://www.capterra.com/p/227148/Adobe-Captivate/reviews) (independent)
- [G2: Adobe Captivate reviews](https://g2.com/products/adobe-captivate/reviews) (independent)
- [Localazy: Adobe Captivate integration](https://localazy.com/integrations/adobe-captivate) (independent)

Failed fetches (robots or client error): import doc (uk locale), What's new (id_en), 13.2 release notes (in, sg), Classic 11.8.4 notes, custom design options page, a published Classic CPM.js on ohnb.uscourts.gov; raw GitHub sample module paths in CPCluster-example (404).
