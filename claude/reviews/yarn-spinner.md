Snapshot as of 2026-12-02. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#acd19776-7318

# Review: Yarn Spinner

Yarn Spinner 3.x, core compiler and Unity integration (Yarn Spinner Pty Ltd, Australia, a Secret Lab spin-off; MIT) · as of 2026-12-02 · reviewer: Claude · depth: Light · tool type: Adjacent: game narrative (also scored against type 7) · basis: desk research (source, changelogs, docs); hands-on: no; Amos's notes: no · 21 sources opened (7 doc pages, 14 raw files; 3 searches; verifier added 1 doc page) · evidence tier: B (code and project docs only)

**Expected idea:** Line IDs written into the source text (`#line:`) by a tagger, with string tables keyed by them; whether anything detects stale translations · **Held?** yes, with a limit: a `lock` column (8 hex characters of SHA-256 of the base text) detects changes, but only when someone runs "Update Existing Strings Files", and staleness is recorded as a "(NEEDS UPDATE)" text prefix while the lock advances · **Matches queue description?** yes

## 1. What's different here

1. **Identity minted once by a tool and written into the human-edited source (New, P-119).** A line without an ID gets a derived one, `line:` + CRC32 of file, node and string-table count, which shifts when lines are added above it (from code, `StringTableManager`). A tagger writes `#line:` IDs into the `.yarn` text for untagged lines only (documented; `Utility.TagLines`). Since 3.2.1 (5 May 2026) taggers are pluggable: random hex (`#line:c792e31a`), descriptive (`#line:Tutorial_0100_Alice`: node, sequence spaced by 100, speaker; insertions take the midpoint, a full gap adds `_g1`) or custom (project says). Unity won't generate or update strings files while any implicit ID remains (`CanGenerateStringsTable`, from code), so localization forces the pin; duplicate explicit IDs are compiler errors (`DuplicateLineID`, from code). tessera made authors supply IDs (R-89); Yarn writes them for the author, readable and then frozen.
2. **Stale-translation check by source hash, carried in the translator's file (Extends P-83 and P-77; contrast P-25).** CSV columns: language, id, text, file, node, lineNumber, lock, comment (documented); `lock` is SHA-256 of the base text cut to 8 hex characters (from code). The update step (`UpdateLocalizationFile`, from code) adds empty rows for new IDs, **deletes** rows whose ID left the base, and where locks differ prefixes "(NEEDS UPDATE)" and copies in the new lock. Costs (Claude's inference from that code): deleting the prefix erases the stale state; a typo fix flags like a rewrite (contrast P-67); a deleted or re-tagged line loses its translation with no tombstone (compare R-70). Docs say the marker is "appended"; code prepends it. No lock check on import (grep only). articy's segment states (P-77, P-25) are richer; this is the plain-CSV minimum.
3. **Content chosen by condition specificity: storylets (New, P-120).** Line groups and node groups (both new in 3.0, May 2025, per the "Coming in v3" docs page) hold conditional alternatives (`when: once | always | <expr>`). A saliency strategy picks one: First, Best (highest condition complexity), Best Least Recently Viewed, or Random Best Least Recently Viewed (default since 3.0.1). Complexity is 1 per `once` or expression plus 1 per boolean operator (documented; the 3.0.1 changelog stopped counting `not`, the docs still count it). Custom strategies keep selection read-only and record state in `ContentWasSelected`; `has_any_content(group)` tests eligibility (documented; changelog 3.0.2). In ID terms (Claude's inference): "most specific feedback wins" without hand-written if/else chains.
4. **Typed state with named computed conditions (Extends P-45).** `<<declare>>` with `///` descriptions, enums, `once`, `visited()` tracking, and smart variables (declared expressions reused by name; 3.0 changelog): named rules, close to "styles as rules" (Claude's link).

**Most instructive failure: runtime state keyed by derived identities.** `once` state is a variable named from the line ID; the block form "is inherently unstable" (3.2.1 changelog). Node-group members are `title.subtitle` if a `subtitle:` header exists (3.0), else `title.` + CRC32(file, title, start line) (from code, `GetNodeUniqueName`), so visit counts and saves follow source position. Elsewhere nodes, jumps and variables are keyed by name (from code, `yarn_spinner.proto`).

*If Yarn Spinner disappeared, the lost idea would be item 1:* identity the tool writes into plain text once, required before localization can start.

## 2. Snapshot

A screenplay-like dialogue language, compiler and runtime for Unity, Godot and other engines; the README names Night in the Woods, A Short Hike, DREDGE and Venba among others (project says). Text-first like Twine, but compiled, typed and localized.

## 3. Baseline check

Type 7 (provisional):

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Scene graph editor | Partial | Text is the model; VS Code Graph View |
| Choices with feedback | Partial | Conditional options; no feedback concept |
| Consequence scoring | Partial | Author variables only |
| Embedding plus SCORM | Missing | Engine runtimes only |
| Usually missing: state | **Present** | Typed variables, enums, smart variables |
| Usually missing: objectives behind scores | Missing | |

3 of 4 type-7-scored tools now have state, all outside the ID market.

## 4. Facts

- **Maturity:** 1.0.0 Jan 2020; 2.0.0 Dec 2021; 3.0.0 May 2025; 3.3.2 26 Nov 2026. NYU Game Center and Epic MegaGrant support; paid add-ons (README).
- **Source and output:** `.yarn` text plus JSON `.yarnproject`; compiles to a protobuf `Program` and a separate string table (strings and `-metadata` CSVs in Unity).

## 5. Data model

```
YarnProject (JSON, projectFileVersion 2) {sourceFiles[glob], excludeFiles,
   baseLanguage BCP47, localisation{lang: {strings: csv, assets: dir}},
   definitions (.ysls.json), compilerOptions}                         -- documented (changelog 2.3.1)
Program (protobuf) {name, nodes: map<name, Node>,
   initial_values: map<varName, Operand>, language_version}            -- from code
 Node {name (title, or title.subtitle / title.CRC32(file,title,line)
       for node-group members), headers[{key, value}], instructions[]} -- from code
  Instruction: runLine{lineID, substitutionCount} | addOption{lineID,
       destination, hasCondition} | runNode{nodeName} | detourToNode |
       push/storeVariable{variableName} | callFunc{functionName} |
       addSaliencyCandidate{contentID, complexityScore} | ...          -- from code
StringTable: map<lineID, StringInfo{text|null (shadow), nodeName, lineNumber,
       fileName, isImplicitTag, metadata[] (hashtags), shadowLineID}>  -- from code
  lineID: explicit "#line:x" | implicit "line:"+CRC32(file+node+count) -- from code
Strings CSV row {language, id, text, file, node, lineNumber,
       lock = SHA-256(base text)[0..8], comment = "Line metadata: ..."} -- documented; from code
Declaration {$name, type bool|number|string|enum, default | expression (smart),
       description from /// comment}                                   -- documented (changelog)
```

- **Enables:** one ID for text, voice-over, metadata, `once` state and events; `#shadow:` lines reuse a translation (error if text differs).
- **Prevents:** node renames without broken jumps and saves (the language server only flags missing targets).
- **Design context could attach** to free node headers (`Node.headers`, `GetHeaderValue` since 3.0) and line hashtags (metadata CSV); nothing reads them as typed data (Claude's inference).

## 6. How it works

Covered in sections 1 and 5 (localization, identity, saves keyed by line IDs and names).

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Identity: derived ↔ minted | Derived, pinned by tagger | Writers never type IDs | Unpinned IDs drift | Code |
| Stale state: field ↔ text marker | Text marker | Any spreadsheet works | One delete erases it | Code |

## 8. Reversals and removals

Checked: core CHANGELOG (1.0–3.3.2 plus Unreleased), Unity CHANGELOG.
- **R-113:** Twine-inherited `[[Option|Destination]]` / `[[Destination]]` syntax removed (2.0.0-beta2, 14 Jan 2021) for `->` options and `<<jump>>`. Stated: it conflated jumps and options, hid state for options in unrun `if` branches, and options silently accumulated to the node's end. Lesson (Claude's read): hypertext link syntax made control flow implicit (bears on P-41, R-84).
- **R-114:** inference leniency reversed for functions: 2.0-beta5 (17 Aug 2021) made declarations optional with type inference; 3.3.0 (17 Nov 2026) makes undeclared functions errors (warnings for old project files). Variables stay inferred. Lesson: host-supplied functions need a declared contract.
- **Minor:** settings moved from Unity `.meta` files to JSON `.yarnproject` (2.3.0-beta2, 17 May 2023; localisations had to be re-added); raw-text nodes and the v1→v2 upgrader removed (2.4.1, 30 Jan 2024); default saliency First → Random Best LRV (3.0.1).

## 9. Against Amos's problem list

Nothing notable on 1–10 beyond 1a/2 (diffable script text).

## 10. Distribution and standing

Free, embedded per engine; standing from shipped indie games.

## 11. What users say

Not researched (Light; no user sources opened).

## 12. Implications for SuperStructure (all Claude's leans)

**In an ID tool:** write a readable ID into each localizable block on first save and block translation export until all are pinned; hash the source on each translation row; choose feedback alternatives by condition specificity. **Cost:** authors can damage visible IDs (needs a duplicate-ID error); stale state must be a field, not a text prefix; deletions need tombstones; derived IDs must never reach learner records.

- **Cards:** P-119, P-120; extends P-83, P-77, P-45.
- **Feature scope:** tool-minted block IDs written into the text form, required before translation export · v1. Condition-specificity selection for feedback and remediation · Later, designed for in v1.
- **ADR candidates:** evidence for "Stable IDs from design record into runtime data" and "Block identity separate from display label..." (line ID is the translation unit, separate from text; node identity is the label).
- **Open questions:** evidence for "One dependency-validity mechanism" (hash-on-row is the cheapest form) and "Trigger-action recipes before general state".

## 13. Gaps

No hands-on use; no real strings CSV or compiled program opened. GitHub API unavailable; raw files at guessed paths. Unverified: Godot and VS Code taggers, the Unity Localization package path, lock checks outside the Unity importer and `YarnProjectUtility` (verifier grep found none). No independent sources.

## 14. Sources

All accessed 2026-12-02.
- Docs: [Line tagging](https://docs.yarnspinner.dev/yarn-spinner-for-unity/assets-and-localization/line-tagging); [Inbuilt localisation](https://docs.yarnspinner.dev/yarn-spinner-for-unity/assets-and-localization/inbuilt-localisation); [StringTableEntry API](https://docs.yarnspinner.dev/api/csharp/yarn.unity/yarn.unity.stringtableentry); [Node groups](https://docs.yarnspinner.dev/write-yarn-scripts/advanced-scripting/node-groups); [Saliency](https://docs.yarnspinner.dev/write-yarn-scripts/advanced-scripting/saliency); [Shadow lines](https://docs.yarnspinner.dev/write-yarn-scripts/advanced-scripting/shadow-lines); [Tags and metadata (2.5)](https://docs.yarnspinner.dev/2.5/getting-started/writing-in-yarn/tags-metadata); [Coming in v3 (2.5 docs, added by verifier)](https://docs.yarnspinner.dev/2.5/coming-in-v3)
- Core repo (raw, main): [CHANGELOG.md](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/CHANGELOG.md), [README.md](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/README.md), [yarn_spinner.proto](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/YarnSpinner/yarn_spinner.proto), [Compiler.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/YarnSpinner.Compiler/Compiler.cs), [CompilationResult.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/YarnSpinner.Compiler/CompilationResult.cs), [StringInfo.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/YarnSpinner.Compiler/StringInfo.cs), [StringTableManager.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/YarnSpinner.Compiler/StringTableManager.cs), [Utility.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/YarnSpinner.Compiler/Utility.cs), [NodeGroupVisitor.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/YarnSpinner.Compiler/Visitors/NodeGroupVisitor.cs), [NodeGroupCompiler.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner/main/YarnSpinner.Compiler/NodeGroupCompiler.cs)
- Unity repo (raw, main): [CHANGELOG.md](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner-Unity/main/CHANGELOG.md), [YarnProjectImporter.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner-Unity/main/Editor/Importers/YarnProjectImporter.cs), [YarnProjectUtility.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner-Unity/main/Editor/Utility/YarnProjectUtility.cs), [YarnImporter.cs](https://raw.githubusercontent.com/YarnSpinnerTool/YarnSpinner-Unity/main/Editor/Importers/YarnImporter.cs)

Failed: GitHub API tree listing (not enabled for this run); raw 404s at guessed paths for StringTableEntry.cs and tagger classes.
