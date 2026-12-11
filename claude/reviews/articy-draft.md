Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#b695e50d-d170

# Review: articy:draft

articy:draft X (4.0–4.4), with articy:draft 3 as contrast (Articy Software GmbH, Germany) · as of 2026-11-29 · reviewer: Claude · depth: Light · tool type: Adjacent: game narrative (also scored against type 7, branching and scenario authoring) · basis: desk research; hands-on: no; Amos's notes: no · about 48 pages opened (11 web searches; 7 Unreal importer source files and one real export file read) · evidence tier: A (vendor help, changelogs and importer source code, plus independent press and practitioner threads; independent evidence on the data model itself is thin)

**Expected idea:** Flow plus an entity database, with variables and localization export · **Held?** yes, and more than expected: localization is a per-segment state machine inside the data model (with automatic "Outdated" and import-time conflict checks), not just an export; the entity database sits on a user-defined typed schema (property definitions → features → templates) · **Matches queue description?** yes

## 1. What's different here

1. **Translation round trips that know their source base.** Vendor says: each localizable property has a text state per language (In Progress, Final, Outdated) and, for VO languages, a separate VO state. Editing primary-language text flips Final entries to Outdated; since 4.4 a speaker change sets VO to Outdated. The Excel export takes a reference and a target language, can be password-locked so only the "Target Language (New)" and "Text State" cells are editable, and can skip lines already Final. On import, a project change since export is a conflict ("What is in the exported Excel and in the project no longer matches"); conflicts are typed, and the documented example is a "conflict in the Reference Text" after a primary-language edit (whether target-text changes also conflict is undocumented). Options: abort, import only non-conflicts, or resolve each by skipping or importing with a chosen state; skipped rows can go to a `-skipped.xlsx` for a later pass. VO round trips work the same way (Localization View, Export/Import and VO help). **Extends P-25 and P-77**. The base check on return is P-25's mechanism (a change carries its base and is refused when the base moved), applied to human translator files with per-row resolution instead of reject-only; the In Progress / Final / Outdated state with automatic Outdated is P-77's reconciliation state at segment level (never complete, complete, complete then out of phase).
2. **A user-built typed schema for every record.** Vendor says: reusable property definitions (changes reach every property based on them unless a parameter is overridden) → features (named property sets, "not bound to specific object types") → templates (features in a layout; "Every object can only have one template assigned"). Properties carry a technical name, mandatory and read-only flags, defaults, limits and, for slots and strips, allowed types and templates; violations show inline and in Conflict Search. Text and drop-down properties can be flagged Multi-language, and voice-over only on top of that (Templates and Localize Template Data help). **New (P-89).** Type-13 templates (Atlas, Kuali), P-78 and P-10 are fixed or per-form; none composes reusable property sets into user-defined record types that a check reads.
3. **State on the graph's pins, with built-in visit memory.** Input pins hold conditions, output pins hold instructions, in C-like articy:expresso (`Inventory.key == true`, `getProp(getObj("Chr_Manfred"), "Morale.MoraleValue")`). Since 4.1, `seen`, `seenCounter` and `fallback()` track visits without hand-made flags. The Unreal flow player "scans ahead", running instructions in a shadow state to decide which choices are valid (README). **Extends P-45**; this is the type-7 "usually missing" state, shipped.
4. **Instructive failure: two identities, and scripts use the weak one.** Objects have 64-bit hex IDs, and slots, speakers, jump targets and connections reference them (export sample; `FArticyId`, from code). Scripts reference variables by name (`Set.Variable`) and objects through `getObj`, which takes a technical name or an ID (vendor says), so names are the convenient path, not the only one. A variable rename defaults to rename-and-update but offers "Rename without update" ("can lead to errors in your current scripts"). Script errors are underlined in red while editing; duplicate technical names surface through Conflict Search, whose results are "temporary and will not be saved" (vendor says). The Unreal importer generates C++ from script text (from code: `ExpressoScriptsGenerator.cpp`), so names reach the engine. **Extends R-14 / P-70**: references inside free text escape the ID.

*If articy disappeared, the lost idea would be item 1:* translation state as data, with stale returns caught at import (the parts exist in other cards, P-25 and P-77; articy is where they meet in one shipped localization workflow).

## 2. Snapshot

articy:draft is a desktop narrative-design database (Windows and Mac, per the feature list's "Cross-Platform Collaboration between Windows and Mac OS"; when Mac support arrived is unverified) for branching dialogue, characters, items and locations, exported to Unity, Unreal or generic JSON. It is a common tool for story-heavy games (Disco Elysium is its best-known showcase) and is sold by subscription, with a free tier.

## 3. Baseline check

Type 7 (branching and scenario authoring), against the provisional baseline from BranchTrack:

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Scene graph editor | Present | Nested flow fragments, dialogues, hubs, jumps; auto-layout (4.4) |
| Choices with feedback | Partial | Choices are dialogue fragments; no feedback concept |
| Consequence scoring | Partial | Only through author variables and instructions |
| Embedding in authoring tools, SCORM | Missing | Engine and data exports only (an ID-specific baseline item) |

Usually missing, found here: **state** (typed global variables, pin conditions and instructions, seen counters). Still missing: objectives behind score dimensions. Lens: only flow, templates, variables, localization, checks, partitions and export were reviewed.

## 4. Facts

- **Maturity:** articy:draft 3 era through 2023; X 4.0.0 on 28 Nov 2023, 4.4 current (Nov 2026). Free tier: 700 objects per project, all exports, commercial use (FAQ).
- **Output and source:** JSON (segmented since 4.0), XML, Excel, Word, XPS, Unity and Unreal packages, generic-engine JSON archive; rulesets choose exported properties. Source is a closed binary project, partitioned into files under SVN or Perforce; a .NET API (NuGet) reads and writes it.

## 5. Data model

```
Project { languages [primary + secondary, VO flag each] }                 -- documented
GlobalVariableSet { name, description } → Variable {name, type Boolean|Integer|String,
   default, description}; referenced as Set.Var                          -- documented; export
Template design (admin-only partition):
  PropertyDefinition {base type, preset params}  ← linked unless overridden -- documented
  Feature {display name, technical name, properties[]}                     -- documented
  Property {technical name, type Text|Number|Boolean|DropDown|Slot|Strip|
     CalculatedStrip(query)|Script(condition|instruction), mandatory, read-only,
     default, limits, allowed types/templates, Multi-language, Has VO}     -- documented
  Template {features[] in a layout; one per object}                        -- documented
Object (Entity | Location | Asset | Document | FlowFragment | Dialogue |
   DialogueFragment | Hub | Jump | Condition | Instruction) {
   Id: 64-bit hex, TechnicalName (unique, editable; default e.g. DFr_97DB3541),
   ExternalId, Parent Id, Template{feature.property values}, Speaker Id,
   InputPins[{Id, Owner, Text=condition}],
   OutputPins[{Id, Owner, Text=instructions, Connections[{Target Id, TargetPin Id}]}] }
                                                                           -- export sample; from code
LocalizedText per (object.property, language) {text, state InProgress|Final|Outdated,
   VO file, VO state, remark}                                              -- documented (states); remark field not verified
Engine export archive (ADFA): manifest.json → sections {FileName, Hash}:
   Settings, Project, GlobalVariables, ObjectDefinitions {Types, Texts}, Packages
   {Objects, Texts per package}, Hierarchy, ScriptMethods; per-language string
   tables; packages track PreviousName                                     -- from code (Unreal importer)
Partition = top-level folder by default (admin can repartition) {claimed by, state} -- documented
Journey {start-state overrides, journey points (node, choice, action type)} -- documented
```

- **References survive renames** (IDs); **scripts don't** unless the rename dialog updates them.
- **Template edits propagate** through property definitions unless overridden; the effect of removing a feature on stored values is undocumented.
- **Incremental import** (from code): only sections whose manifest hash changed are re-read; C++ is regenerated only when definitions, variables or scripts change.
- **Localization keys** are per object and property in package string tables; exact format unverified.
- **Design context could attach** (Claude's inference) as a template feature on flow fragments (objective slot constrained to objective entities, rationale text); variable descriptions are the nearest field today.

## 6. How it works

- **QA:** Conflict Search (invalid property values, duplicate technical names, script errors, invalid references, defective assets, localization errors) keeps no results; that it runs only on demand and blocks nothing is inferred from the help page, not stated. Script errors also show inline while editing. Simulation evaluates pin and node scripts in "analysis mode" (invalid options in red) or "player mode" (hidden). Journeys save a path with initial-variable overrides; "Sync to global variables" refreshes them. Journeys' fate after flow edits is undocumented.
- **Collaboration:** pessimistic locking: "update and claim" a partition, then "publish and unclaim"; admins repartition in exclusive mode, set admin-only partitions (4.4) and can force an unclaim that discards changes. Template design is admin-only.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Property definitions linked unless overridden; objects reference entities by ID |
| Updating a delivered course | Re-export; importer re-reads changed sections by hash |
| Localization and variants | Languages inside the project; per-segment text and VO states; Excel round trip with base check |
| Identity of items and records | 64-bit IDs for references; technical names for scripts and code |
| How AI writes reach content | AI extensions (barks, dialogue, images, ElevenLabs VO) write drafts; admins can disable |
| How review or sign-off binds | None beyond localization states and commit messages |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Admin-defined schema | Typed, validated records | Template design admin-only | Templates help; Partitions |
| Surface | Graph plus C-like script | Branching and state visible | Writers draft elsewhere and paste in ("write your game twice") | intfiction, Dec 2017 |
| Identity | ID for links, name for scripts | Readable scripts | Renames can break scripts silently | Global Variables help |

## 8. Reversals and removals

Checked: What's new (4.0–4.4), Changes 4.0, Upgrade guide, FAQ, the sunsetting and launch posts, the Unity importer changelog.
- **Product-generation switch with a one-way migration (R-67):** X launched 28 Nov 2023 as subscription-only (perpetual articy:draft 3 licences "not upgradeable"), 64-bit only, Unreal 5 only, with segmented JSON exports and recompiled plugins; migrated projects "can no longer be opened with older versions ... there is no way back!" On 5 May 2026 Articy announced articy:draft 3 "is being removed from sale" (no exact withdrawal date given), existing licences kept, with only critical fixes promised. Stated reasons: narrative is more systemic, nearly all projects involve localization, VO and live updates, and two generations split development. Claude's read: moving localization into the data model's core justified a forced generation break.
- Minor: articy:draft 3 FREE (Apr 2022, 660 objects) became X FREE (700); 4.4 dropped direct conversion of articy:draft 1 projects (convert in 4.3 first).

## 9. Against Amos's problem list

Nothing notable on 1–10 beyond the mechanisms above; problem 5 is answered by locking rather than duplication.

## 10. Distribution and standing

Free tier plus a professional standard in story-heavy game studios (Disco Elysium showcase); one Capterra review.

## 11. What users say

Good for branching and engine export; poor for drafting prose; variables hard to track in playtests (one poster moved them to Excel); performance froze at Disco Elysium's scale (intfiction 2017; Capterra Dec 2023; PC Gamer Jan 2026).

## 12. Implications for SuperStructure (all Claude's leans)

**What it would look like in an ID tool:** a branching scenario on Armature records: personas and settings as entities, pins carrying conditions and instructions over typed, described variable records, score dimensions bound to objectives; template features as record types designers extend; every localizable field with per-language text and VO states and base-checked spreadsheet returns.

**What it would cost:** a scripting floor (users still lose track of variables); script references must be IDs shown as names; checks must persist and run before export; pessimistic locking clashes with the file-and-git lean unless partitions map to files; schema authoring needs an owner.

- **Pattern cards:** P-89 (new); the translation round trip extends P-25 and P-77 rather than getting its own card; extends P-45, P-03 (calculated strips: query-filled back-reference lists), R-14/P-70.
- **Feature scope:** per-segment localization states with automatic Outdated and base-checked round trips · v1 · core idea (built-in localization). Branching with typed state on pins and simulation with analysis/player modes and saved journeys · Later, designed for in v1. User-extensible record templates with constraints read by Lint · Open.
- **ADR candidates:** evidence for existing ones (trigger and state schema; scenario state model; translation segment provenance; co-editing persistence; design variables never keyed by name; export provenance envelope).
- **Open questions:** evidence for build-branching-natively, recipes-vs-general-state, and the localization layer question.

## 13. Gaps

- No hands-on use; no articy:draft X JSON export opened (the sample is an articy:draft 3 Unity export, format 1.2, localization off).
- Localization key format, Excel ID columns and how import matches rows: unverified; which conflict types exist besides "Reference Text" is undocumented.
- Effect of removing a feature from a template on stored values; rename behaviour for technical names in scripts; saved journeys after flow edits: undocumented.
- Pricing not published on pages opened.

## 14. Sources

All accessed 2026-11-29.
- [articy:draft X feature list](https://www.articy.com/en/articydraft/feature-list/)
- [articy:draft X help home](https://www.articy.com/help/adx/)
- [Object Templates (TOC)](https://www.articy.com/help/adx/Object_Templates_TOC.html); [Object templates overview](https://www.articy.com/help/adx/Templates_Overview.html); [Templates](https://www.articy.com/help/adx/Templates_Templates.html); [Features](https://www.articy.com/help/adx/Templates_Features.html); [Properties](https://www.articy.com/help/adx/Templates_Properties.html); [Slots & Strips](https://www.articy.com/help/adx/Templates_Reference.html); [Calculated Strip](https://www.articy.com/help/adx/Templates_Calculated_Strip.html)
- [Localization (TOC)](https://www.articy.com/help/adx/Localization_TOC.html); [Localization – What's this?](https://www.articy.com/help/adx/Localization_WhatsThis.html); [Language Settings](https://www.articy.com/help/adx/Localization_Settings.html); [Localization View](https://www.articy.com/help/adx/Localization_View.html); [Localize Template Data](https://www.articy.com/help/adx/Localization_Templates.html); [Localization Export/Import](https://www.articy.com/help/adx/Localization_TextExport.html); [Voice-Over Export/Import](https://www.articy.com/help/adx/Localization_VoExport.html)
- [Scripting (TOC)](https://www.articy.com/help/adx/Scripting_TOC.html); [Scripting in articy:draft](https://www.articy.com/help/adx/Scripting_in_articy.html); [Global Variables](https://www.articy.com/help/adx/Scripting_GlobalVariables.html); [Conditions & Instructions](https://www.articy.com/help/adx/Scripting_Conditions_Instructions.html)
- [Flow (TOC)](https://www.articy.com/help/adx/Flow_TOC.html); [Pins and connections](https://www.articy.com/help/adx/Flow_PinsConnections.html); [Jumps](https://www.articy.com/help/adx/Flow_Objects_Jump.html)
- [Presentation View (TOC)](https://www.articy.com/help/adx/Presentation_View_TOC.html); [Simulation Mode](https://www.articy.com/help/adx/Presentation_Simulation.html); [Journeys](https://www.articy.com/help/adx/Presentation_Journeys.html)
- [Multi-user collaboration (TOC)](https://www.articy.com/help/adx/Multi-user_collaboration_TOC.html); [Partitions](https://www.articy.com/help/adx/MU_Partitions.html); [Conflict Search](https://www.articy.com/help/adx/UI_Conflicts.html)
- [Exports and Imports (TOC)](https://www.articy.com/help/adx/Exports_and_Imports_TOC.html); [Export to .json](https://www.articy.com/help/adx/Exports_JSON.html); [Export to Generic Engine](https://www.articy.com/help/adx/Exports_GenericEngine.html)
- [What's new (4.0–4.4)](https://www.articy.com/help/adx/WhatsNew.html); [Changes 4.0](https://www.articy.com/help/adx/Changes_4_0.html); [Migrate to articy:draft X](https://www.articy.com/help/adx/UpgradeToArticyX.html); [FAQ](https://www.articy.com/en/frequently-asked-questions/)
- [Coming soon: articy:draft X (6 Nov 2023)](https://www.articy.com/en/coming-soon-articydraft-x/); [Sunsetting articy:draft 3 (5 May 2026)](https://www.articy.com/en/sunsetting-articydraft-3-looking-ahead/); [articy:draft X basics: localization (10 Sep 2024)](https://www.articy.com/en/adx_basics_localization/)
- [ArticyXImporterForUnreal README (raw)](https://raw.githubusercontent.com/ArticySoftware/ArticyXImporterForUnreal/master/README.md); source files (raw, master): `ArticyImportData.cpp`, `ArticyImportData.h`, `ArticyArchiveReader.cpp`, `ArticyJSONFactory.cpp`, `PackagesImport.cpp`, `ObjectDefinitionsImport.cpp`, `ArticyBaseTypes.h` under [github.com/ArticySoftware/ArticyXImporterForUnreal](https://github.com/ArticySoftware/ArticyXImporterForUnreal)
- [Unreal importer: Localization](https://articysoftware.github.io/ArticyXImporterForUnreal/localization.html); [Unity importer: Localization](https://www.articy.com/articy-importer/unity/html/howto_localization.htm); [Unity importer changelog](https://www.articy.com/download/adx-importer-unity/changelog.txt)
- [Real articy:draft 3 Unity export (ViaVr.articyu3d, Univ. Würzburg GitLab)](https://gitlab2.informatik.uni-wuerzburg.de/via-vr/dialog-system/-/raw/493b25f7a796bc81c46d5da102446d8245260539/Assets/Plugins/ArticyTestData/ViaVr.articyu3d)
- [PC Gamer: Disco Elysium had so much text it broke the branching narrative software (15 Jan 2026)](https://www.pcgamer.com/games/rpg/disco-elysium-had-so-much-text-it-broke-the-branching-narrative-software-we-were-writing-too-much)
- [intfiction.org: Design question – working with Unity / articy:draft (Dec 2017)](https://intfiction.org/t/design-question-working-w-unity-articy-draft/12914)
- [GameFromScratch: articy:draft 3 new free edition (9 Apr 2022)](https://gamefromscratch.com/articydraft-3-new-free-edition/)
- [Capterra: articy:draft 3 reviews](https://www.capterra.com/p/246158/articydraft3/reviews/)
- Steam discussions: [JSON export format (Aug 2019)](https://steamcommunity.com/app/570090/discussions/0/1640919103693522110); [Unreal 5 export troubleshooting (Jun 2022)](https://steamcommunity.com/app/570090/discussions/0/3419934180311928542)
- [Yarn Spinner: line tagging](https://docs.yarnspinner.dev/yarn-spinner-for-unity/assets-and-localization/line-tagging) (for queue comparison)

Failed or empty: gamedeveloper.com free-edition press release (listing page only); direct curl of the Würzburg export (proxy refused; read via WebFetch); Unreal `ArticyTextImport.cpp` (404). GitHub API not enabled for this run (repository ArticySoftware/ArticyXImporterForUnreal); raw files were used.
