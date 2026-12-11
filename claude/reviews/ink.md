Snapshot as of 2026-12-03. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#1d7625f5-2fa7

# Review: ink

ink 1.2.1 with Inky 0.15.2, inklecate and inkjs 2.4.0 (inkle Ltd, UK; inkjs maintained by the community; MIT) · as of 2026-12-03 · reviewer: Claude · depth: Light · tool type: 7. Branching and scenario authoring (an adjacent game-narrative tool; Adjacent fields map, game-narrative row) · basis: desk research (shallow clones of ink, inky and inkjs; project docs; release pages; teaching and practitioner posts). Hands-on: no. Amos's notes: no · 33 sources opened (8 searches) · evidence tier: B (code and project docs; independent sources are practitioner and teaching posts only)

**Expected idea:** A declarative scripting language for branching with state (knots, stitches, weave); test "rules in near-natural language" · **Held?** Mostly. The weave is the distinctive part: branches rejoin by construction. The near-natural-language test is only partly met (closer than Twine or Yarn, not Inform 7) · **Matches queue description?** Yes

## 1. What's different here

1. **Weave: branching that rejoins by construction, with addresses added only where needed (New, P-127).** Choices are bullets (`*` once-only, `+` sticky), nested by repeating the bullet (`* *`). After an option's content, flow falls to the next gather (`-`) at that depth with no link written. Weave points have no address unless the writer adds a `(label)`, and only labelled points can be diverted to or tested (WritingWithInk, Part 2). The compiler collects unjoined choices as "loose ends", joins them to the next gather, and otherwise warns: "Apparent loose end exists where the flow runs out" (from code, `Weave.cs`, `FlowBase.cs`). The project says "flow errors are impossible in a basic weave structure", so writers needn't play every branch. That claim is unevaluated. In ID terms (Claude's inference), this makes branch-and-bottleneck the default grammar, and a free graph is the exception, which takes an explicit divert.
2. **The address is the condition: implicit read counts (Extends P-45).** Each knot, stitch, labelled choice or labelled gather counts its visits, and its name is the test: `* { not visit_paris } [Go to Paris]`, `{seen_clue > 3}`, `TURNS_SINCE(-> knot)` (documented). The JSON reads them with `CNT?` and sets per-container count flags: 0x1 visits, 0x2 turns, 0x4 count from start only (documented). By default the compiler counts a container only if some condition, divert target or once-only choice needs it, unless `countAllVisits` is set (from code). Inky always compiles with `-c` (`inklecateOptions = ["-ckj"]`, `inklecate.js`), so stories built in Inky count everything; the referenced-only default applies to `inklecate` without `-c` and to the compiler API (from code; verifier, 2026-12-03). articy and Yarn also count visits. What ink adds is no declaration, sub-node granularity and recency.
3. **Saves survive script edits by approximating (Extends P-42; contrast P-38).** The save JSON holds call stacks as container path plus index, plus non-default variables, `visitCounts` and `turnIndices` keyed by path, the random seed and `inkSaveVersion` 10 (from code, `StoryState.cs`). On load, a missing path is "approximated" to a nearby container, with a runtime warning to the host, "Has the story changed since this save data was created?"; if nothing near is found, loading throws (from code, `CallStack.cs`). New variables take their defaults, and undeclared ones are dropped silently (`VariablesState.SetJsonToken`; added in 0.8.0/0.8.1, Apr 2018). Defaults aren't saved (since 0.9.0, 2019), so an edited default reaches old saves and a renamed variable loses its value. This is a fourth answer for in-progress state, beside CourseCode (reconcile), tessera (discard) and Obojobo (invalidate). Its recovery is approximate and invisible to the player: the position change surfaces only as a developer warning, and dropped variables raise nothing (Claude's inference from code).
4. **Near-natural-language rules: partly.** Conditions take `and`, `or`, `not`, `has`, `hasnt` and `mod` (from code, `InkParser_Expressions.cs`). Read counts read as plain names, and LISTs work as flags, state machines or properties (`{ PhoneState ? (on, charged) }`, `~ PancakeState++`). This is closer to prose than Yarn's `<<if $x>>`, but it is still expression syntax in braces. The strong form of the pattern remains for Inform 7.

**Most instructive failure: positional identity under a readable surface, and no localization.** Every choice's content container is named `c-N` in order, labelled or not, and unlabelled gathers are named `g-N` (from code: `Weave.cs` names the inner container unconditionally, and `Choice.containerForCounting` is that container). So even a labelled choice's count is saved under a positional path. Once-only choices test their own container's count, so inserting a choice can shift which saved count belongs to which choice. Where a story is compiled without `-c` (not Inky, which always passes it), counting only referenced containers means a condition added in an update reads 0 for earlier visits. Both are Claude's inferences from code, not run (a verification attempt to run them was not permitted). inkle: "We strongly suggest never updating to a major new version of ink for a game that's publicly released!" (1.1.1 release notes). The docs have no localization section. An inkle developer wrote that there is no "official" solution "since we've never attempted it ourselves", and that they would prefer translators "willing to learn ink" (issue #98, undated). Studios bolt on line IDs as `#` tags, which works only if writers avoid the compositional features that make ink pleasant: "mid-line diverts, glue, joining, or variable text" (Nordhagen 2019, *Where the Water Tastes Like Wine*).

*If ink disappeared, the lost idea would be item 1:* branching that rejoins by default, with addresses and memory added only where the writer needs them.

## 2. Snapshot

A markup-first narrative scripting language. Inky is a play-as-you-type editor, and C# and JS runtimes load the compiled JSON. It powers inkle's 80 Days, Sorcery! and Heaven's Vault and other studios' games (project says). It is taught in writing courses, not used in instructional design.

## 3. Baseline check

| Baseline item (type 7, provisional) | Present / partial / missing | Note |
|---|---|---|
| Scene graph editor | Missing | Text only; outline view, no graph |
| Choices with feedback | Partial | No feedback concept |
| Consequence scoring | Partial | Author variables or LISTs |
| Embedding plus SCORM | Missing | Web export via inkjs; no SCORM found |
| Usually missing: state | **Present** | VAR, CONST, LIST, temps, read counts, functions, EXTERNAL functions |
| Usually missing: objectives behind scores | Missing | Tags only |

4 of 5 type-7-scored tools now have state, all outside the ID market. Beyond the baseline: the weave plus a loose-end check, implicit read counts, tunnels (`-> scene ->` … `->->`) and threads (`<-`), parallel named flows (beta, 1.0), saves that tolerate edits, and replay on recompile. The adjacent lens was applied: depth went to the weave, state, identity and localization.

## 4. Facts

- **Maturity:** open-sourced 3 Mar 2016; 1.0.0 22 Feb 2021; 1.1.1 20 Oct 2022; 1.2.0 10 Jun 2024; 1.2.1 5 May 2026 (tag dates). Inky 0.15.2 shares that last date; inkjs was last committed 1 Nov 2026.
- **Source and output:** `.ink` plain text with `INCLUDE`, compiled to `.ink.json` (`inkVersion` 21, minimum loadable 18). The published format doc still says version 10 and omits `listDefs` and the tag commands (doc vs code).

## 5. Data model

```
ink source (documented)
 Story = global tags, VAR/CONST/LIST decls, top-level weave, knots
  Knot "=== name ===" (params) → Stitch "= name" (params) → Weave
   Weave = content lines | Choice{*|+, (label)?, {cond}*, start[choice-only]output, #tags}
           | Gather{-, (label)?} | divert "->" | tunnel "->t->" / "->->" | thread "<-"
  function "=== function f(ref x) ===", EXTERNAL f(...) with ink fallback
  LIST L = a, (b), c=5   -- a declared value set; VAR holds subsets, items numbered

.ink.json (documented + from code: Story.cs, JsonSerialisation.cs)
 {inkVersion: 21, root: Container, listDefs: {L: {item: int}}}
 Container = [ ...ordered content, {named sub-containers, "#f": flags, "#n": name} | null ]
   flags: 0x1 visits, 0x2 turns, 0x4 count-start-only (set only where referenced
          unless countAllVisits; Inky always passes -c)            -- from code
   auto names: every choice's content container "c-N" (labelled or not),
               unlabelled gather "g-N"                              -- from code (Weave.cs, Choice.cs)
 content: "^text", "\n", control cmds ("ev","/ev","str","done","end","#","/#",...),
          {"->": path}, {"f()": path}, {"->t->": path}, {"x()": name, exArgs},
          {"*": path, "flg": bits}, {"VAR=": n, "re": true}, {"CNT?": path}
 Path = dot-separated names | indices | "^" parent, e.g. "knot.stitch.0.c-1"

Save state (from code: StoryState.cs, CallStack.cs, VariablesState.cs)
 {flows: {name: {callstack: {threads: [{callstack: [{cPath, idx, exp, type}],
          threadIndex}]}, outputStream, currentChoices, choiceThreads}},
  currentFlowName, variablesState (non-default values only), evalStack,
  visitCounts {path: int}, turnIndices {path: int}, turnIdx, storySeed,
  previousRandom, inkSaveVersion: 10, inkFormatVersion: 21}
```

- **Identity:** the only stable keys are names the writer gives to knots, stitches, gathers and variables. A choice label is a source-level name only: the compiled count and divert target sit at the choice's positional `c-N` path (from code). Everything else is a path with indices. No line IDs exist; a string is identified by its position in a container (from code).
- **Enables:** a whole script that is diffable and reviewable as text, with every condition listed. State needs no declaration of "seen" flags. A save is a small, readable delta.
- **Prevents:** translation units with stable keys, and rename-safe saves (renamed knots and variables lose their counts and values silently).
- **Design context could attach** to knot tags (`TagsForContentAtPath`, readable before entering) and to line or choice tags, which can be dynamic since 1.1 (documented). Nothing reads them as typed data. Inky's web template interprets a few tags as presentation (`# CLASS:`, `# IMAGE:`, `# AUDIO:`; Inky 0.10–0.12 release notes).


## 6. How it works

- **Authoring and QA:** Inky compiles continuously and lists errors, warnings and TODOs. On every recompile it replays the recorded choice sequence by choice number (from code, `liveCompiler.js`), a cheap regression walk of one path that is positional. There is no path coverage or test runner.

| Mechanism | This tool's answer |
|---|---|
| Updating a delivered story (saved progress) | Saves load across edits, positions approximated with a developer warning (or an exception if nothing near is found); dropped variables are silent; runtime majors not advised for shipped games |
| Localization and variants | None built in. Line IDs as `#` tags plus an external string database (Nordhagen 2019); fans edit compiled files (Until Then guide). The community brink toolchain adds XLIFF matched by content hash and a `#@was(old_name)` rename alias (3 stars, LLM-built, "not yet production-hardened") |
| Identity of items and records | Writer-given names plus positional paths (`c-N` for every choice, `g-N` for unlabelled gathers, indices) |
| How review binds to content | None (text files in the team's version control) |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure: graph ↔ rejoining outline | Rejoin by default | Fewer dangling paths; skimmable | Unlabelled points are positional | Docs; code |
| Memory: declared ↔ implicit | Implicit; counted where referenced by default, everything in Inky builds | "Seen it" by name | Without `-c`, late conditions miss early visits (inference) | Code |
| Text: composed ↔ unit strings | Composed | Varied prose | No translation unit | Nordhagen; #98 |
| Saved state: strict ↔ tolerant | Tolerant; developer warning only | Old saves load | Plausible but wrong state | Code |

## 8. Reversals and removals

Checked: ink releases 0.7.4–1.2.1, Inky releases 0.9.1–0.15.2, runtime version constants, inkle blog posts on inklewriter.

- **R-124, inklewriter shelved, then revived by a community port.** inkle's free browser story tool (in classroom use by 2012, when a linked teacher review appeared; launch date not in the pages opened; education page, AASL "Best 2013") went into "permanent beta" on 12 Sep 2017, with the server kept for about a year and no fixes. Stated reasons: it had "never been entirely stable", browser changes made fixes costly, and inkle lacked time. Stories were also lost to save errors when many connections came from one source, "such as a school classroom". Users were pointed to ink. On 11 Mar 2019 an open-source port by outside developers (credited as Maxence and Alban, with "an amazing team of open-source developers") went live, with a new database, so users had to make new accounts and re-import their stories. Lesson (Claude's read): the beginner tier that reached schools was the part a studio couldn't afford to run, and student work broke at the handover.
- **R-126, external functions stop running during lookahead (1.0.0, 22 Feb 2021; breaking; weak as a reversal: a runtime-semantics fix, dated and with a stated reason).** Game functions had run speculatively while the engine looked ahead for glue. They now run once by default, and pure functions opt back in with `lookaheadSafe`. Lesson: side effects called from content need a declared purity contract (compare R-114).
- **Minor:** 0.8.0 (19 Apr 2018) ended temp-variable access across stitches; 0.8.2 changed LIST semantics; 1.1 was "a bit buggy" and "immediately" replaced by 1.1.1 (1.1.1 notes; no 1.1.0 tag found, so the gap is undated).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a / 2 | Version control; one editable format | Whole story as plain text; Inky watches files | Inky README |
| 9 | Manual QA | Loose-end warnings; path replay on recompile | Code |

Nothing notable on: 1b–1g, 3–8, 10.

## 10. Distribution and standing

Free middleware with standing from shipped games. In education it is taught as creative writing with code: a CC BY-SA open textbook (Toronto Metropolitan University, 2023), and a teaching post (2 Aug 2018) that chose ink as inklewriter wound down. No ID or e-learning use was found.

## 11. What users say

Play-as-you-write and error highlighting help new coders, but the tutorial is "perhaps a bit daunting" and the syntax strict (ProfHacker 2018). Localizers advise simple flow and a tag on every line (Nordhagen 2019).

## 12. Implications for SuperStructure (all Claude's leans)

**In an ID tool:** make branch-and-bottleneck the default scenario grammar. Choices rejoin at the next decision point unless the designer adds a jump, and a loose-end check runs while authoring. Any scene or choice can be tested as "seen" by its ID, with no declared flag. **Cost:** every rejoin point and choice needs a minted ID (P-119). "Seen" must be counted for all units, or later conditions misread earlier learners. Saves must report when content moved, not approximate.

- **Cards:** P-127. Extends P-45, P-42 and P-119 (counter-example: no line IDs); contrast with P-38.
- **Pitfalls:** composed sentences with no translation unit; counters switched on by reference (a compiler default that Inky overrides); choice labels that don't reach the compiled identity; save approximation reported only to developers; runtime upgrades that strand saves.
- **Feature scope:** rejoin-by-default branching with a loose-end check · Later, designed for in v1. "Seen" conditions on scene and choice IDs, counted for every unit · Later, designed for in v1. Path replay after edits, keyed by choice ID · Later.
- **ADR candidates:** evidence for "Saved-state format keyed by stable IDs and versioned" and "Scenario state model" (read counts as a middle tier between a stateless graph and variables).
- **Open questions:** new evidence for "Build branching scenarios natively…" and "Trigger-action recipes before general state".

## 13. Gaps

No hands-on use. The effects of `c-N` shifts and late-added counters on saves are inferred from code and were not run (the verifier's attempt to run them with inkjs was not permitted in this session). The GitHub API and issue HTML were blocked, so issue dates are unknown (#98's low number suggests about 2016; Claude's inference). Release dates are tag commit dates. inkle's own game localization wasn't found. Only one search was made for ID use. ink-unity-integration wasn't opened. brink is immature, and its features are documented only.

## 14. Sources

All accessed 2026-12-03. Code read from shallow clones at master (ink 4011b8c, inky 3d46aa9, inkjs fdc440a).
- ink docs: [WritingWithInk.md](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md); [RunningYourInk.md](https://github.com/inkle/ink/blob/master/Documentation/RunningYourInk.md); [ArchitectureAndDevOverview.md](https://github.com/inkle/ink/blob/master/Documentation/ArchitectureAndDevOverview.md); [ink_JSON_runtime_format.md](https://github.com/inkle/ink/blob/master/Documentation/ink_JSON_runtime_format.md); [README.md](https://github.com/inkle/ink/blob/master/README.md)
- ink code: [StoryState.cs](https://github.com/inkle/ink/blob/master/ink-engine-runtime/StoryState.cs); [CallStack.cs](https://github.com/inkle/ink/blob/master/ink-engine-runtime/CallStack.cs); [VariablesState.cs](https://github.com/inkle/ink/blob/master/ink-engine-runtime/VariablesState.cs); [Story.cs](https://github.com/inkle/ink/blob/master/ink-engine-runtime/Story.cs); [JsonSerialisation.cs](https://github.com/inkle/ink/blob/master/ink-engine-runtime/JsonSerialisation.cs); [Weave.cs](https://github.com/inkle/ink/blob/master/compiler/ParsedHierarchy/Weave.cs); [FlowBase.cs](https://github.com/inkle/ink/blob/master/compiler/ParsedHierarchy/FlowBase.cs); [VariableReference.cs](https://github.com/inkle/ink/blob/master/compiler/ParsedHierarchy/VariableReference.cs); [InkParser_Expressions.cs](https://github.com/inkle/ink/blob/master/compiler/InkParser/InkParser_Expressions.cs)
- [ink releases](https://github.com/inkle/ink/releases); [Inky releases](https://github.com/inkle/inky/releases); [Inky README](https://github.com/inkle/inky/blob/master/README.md); [Inky liveCompiler.js](https://github.com/inkle/inky/blob/master/app/renderer/liveCompiler.js); [inkjs README](https://github.com/y-lohse/inkjs/blob/master/README.md)
- [inkle: ink](https://www.inklestudios.com/ink/); [inklewriter update (12 Sep 2017)](https://www.inklestudios.com/2017/09/12/inklewriter-status.html); [inklewriter is back online (11 Mar 2019)](https://www.inklestudios.com/2019/03/11/inklewriter-is-back-online); [inklewriter for education](https://www.inklestudios.com/inklewriter/education/)
- [ink issue #98 (localization)](https://github.com/inkle/ink/issues/98); [ink issue #514 (export all strings)](https://github.com/inkle/ink/issues/514)
- [Nordhagen: Localizing Ink with Unity (4 May 2019)](https://johnnemann.medium.com/localizing-ink-with-unity-42a4cf3590f3); [How to localize Until Then (inkcpp Localization Editor)](https://dmitriysalnikov.itch.io/inkcpp-localization-editor/devlog/860952/how-to-localize-until-then); [brink localization overview](https://syynth.github.io/brink/toolchain/localization/overview.html); [brink XLIFF workflow](https://syynth.github.io/brink/toolchain/localization/xliff.html); [brink repo](https://github.com/syynth/brink)
- [Andriano: Creating Playable Stories with Ink and Inky (TMU Pressbooks, 2023)](https://pressbooks.library.torontomu.ca/playablestoriesink/front-matter/introduction/); [ProfHacker: Teaching Choice-Based Narratives with ink (2 Aug 2018)](https://tagteam.harvard.edu/hub_feeds/2016/feed_items/2454973/content)

Failed: GitHub REST API (not enabled for this session), the releases.atom feed and issue HTML through curl (403), npm downloads API and ecosyste.ms (proxy refused).
