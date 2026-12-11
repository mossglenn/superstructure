Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#f1ec0ba2-a05d

# Review: Twine

Twine 2.x editor (Chris Klimas and contributors; specs under the Interactive Fiction Technology Foundation) with its bundled story formats Harlowe, SugarCube, Chapbook and Snowman, plus the Twee 3 text route · as of 2026-11-30 · reviewer: Claude · depth: Light · tool type: 7. Branching and scenario authoring (also game narrative in the Adjacent fields map) · basis: desk research (IFTF specs, Twine source, reference and release notes, format manuals, practitioner posts); hands-on: no; Amos's notes: no · 24 pages opened (14 searches) · evidence tier: B (specs, code and project docs; independent evidence is practitioner talk only)

**Expected idea:** Text-first branching with story formats and variables, the stateful contrast to BranchTrack. · **Held?** yes, and sharper: a format-neutral archive (passage = name + tags + text) under pluggable formats that own runtime and logic language, which makes state cheap, the format the lock-in point and names the only identity · **Matches queue description?** yes

## 1. What's different here

1. **The graph is computed from the text, and identity is the passage name (Extends P-41).** Twine stores no edges. Links are `[[...]]` patterns in passage text, and the map draws them by parsing (from code). Typing a link to a missing passage creates it. Broken links show as a red line ending in a "no entry" symbol, and Story → Details counts them (documented). Renaming a passage rewrites links elsewhere, but only the core bracket forms (`[[Name]]`, `|`, `->`, `<-`, with setters). Format code that names passages is left alone; the reference says a rename "won't, however, update any references to a passage that use story format-specific functionality, like code" (from code; documented). Underneath, the name is the only durable key. Publishing writes `pid` as the 1-based position, and import mints new UUIDs (from code, `publish.ts`, `import.ts`). Only the story IFID survives round trips, so reviews, learner paths and analytics can key a passage only by name (Claude's inference).

2. **The runtime plugin teaches the editor its language (New, P-99).** Since 2.4 (Jul 2022), a story format can ship `editorExtensions`, gated by a semver range of Twine versions: a syntax mode, a toolbar, and a reference parser, `parsePassageText(text)`, that returns the passage names the format's own code refers to. The editor draws these as dotted lines (EXTENDING.md). It stops short of a check: format references show no broken line, create no passage and aren't rewritten on rename, and extensions must be optional. The idea still carries over (Claude's inference): the component that defines a language also supplies its static analysis, so where-used and broken-reference checks can span component types the editor doesn't know.

3. **Logic lives in the text, so the export holds every rule (Extends P-45, against its Limits).** Each format writes state into passage text: Harlowe story-wide `$var`, passage-scoped `_temp` and typed variables; SugarCube also `State.variables`, `setup` and `<<widget>>`; Chapbook vars sections with conditional lines (documented). A score is just a variable the author sets. Because logic is text, a Twee 3 export lists every condition in a diffable file. P-45 says no reviewed tool exports its logic for review. Twine does, but in a format-specific language nothing neutral can check.

4. **Review is a swappable output format (New, P-100).** Twine has a separate "proofing format" slot. The bundled Paperthin renders the same story data as plain text for review. The community format Illume records reviewer edits as tracked changes exported as HTML, but saves no review state, and nothing imports the changes back (Tucker, Apr 2021).

**Most instructive failure: the format owns the language, so changing format means a rewrite (R-84).** Twine upgrades a story to the newest format version "that does not contain breaking changes"; "Changing the story from version 2.1.0 to 3.0.0 must be done manually" (reference). Harlowe 2.0 and SugarCube 2.11 were opt-in in Twine 2.1 because they had "backwards-incompatible changes" (IFTF blog, 15 Dec 2016). The current Harlowe 3.3.8 manual announces an unreleased 4.0 with "intentional incompatibility with Harlowe 3 code, Harlowe 3 CSS, and Harlowe 3 browser support" (no release date; unstable build last updated 2025-05-27). Switching formats means rewriting every macro. The archive is neutral, but all the meaning sits in the format (Claude's inference).

## 2. Snapshot
A free (GPL-3) hypertext-story editor publishing one self-contained HTML file per story. In ID it is mostly a prototyping and SME-review tool for branching scenarios that are later rebuilt in Storyline, and sometimes the delivered scenario (Tucker; Moore).

## 3. Baseline check (type 7, provisional)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Scene graph editor | Present | Computed from link text |
| Choices with feedback | Partial | Feedback is the next passage's text |
| Consequence scoring | Partial | Author variables only; no dimensions |
| Embedding plus SCORM | Missing | HTML only; Moore: not built "to work seamlessly in an LMS" |
| Usually missing: state | **Present** | A general interactive-fiction tool, not an ID-market product; used by some ID practitioners (Tucker prototypes in it and rebuilds in Storyline or Captivate; Moore builds her toolkit scenarios in it) |
| Usually missing: objectives behind scores | Missing | Tags only |

Beyond the baseline: author-time broken-link counts; Twee 3 text; swappable runtime and proofing formats. No type-7 lens; depth went to the data model.

## 4. Facts
- **Maturity:** since 2009; current 2.12.1 (6 Oct 2026); about two releases a year.
- **Source and output:** open IFTF specs (HTML Output v1.0.2, Twee 3 v3.0.2); no SCORM or xAPI. Rustici's "Twine" (SAP LSO) is unrelated.

## 5. Data model

```
Story {id: UUID (editor-local), ifid: v4 UUID upper (kept on import,
       minted if missing), name, storyFormat, storyFormatVersion,
       startPassage → Passage.id, script, stylesheet, tags[],
       tagColors (library-local), zoom}                               [from code: stories.types.ts]
 └ Passage* {id: UUID (regenerated on every import), name (unique;
       only durable key), tags[] (no spaces), text, left, top,
       width, height}                                                  [from code]
      └ link (implicit) = [[…]] in text → Passage.name                 [from code: parsed, never stored]
      └ reference (implicit) = format parser → names                   [documented: EXTENDING.md]
Archive <tw-storydata name ifid format format-version
   startnode=<1-based index> creator options zoom hidden>
   <tw-passagedata pid=<1-based index> name tags position size>text    [spec + code: publish.ts]
Twee 3 ":: Name [tags] {position,size}" + StoryData {ifid, format,
   format-version, start: <passage NAME>, tag-colors}                 [from spec]
Runtime state per format: $vars, _temp, history, saves in browser      [documented; save schema unverified]
```

- **Enables:** a diffable, AI-editable whole-story file; formats swapped without schema change.
- **Prevents:** stable outside references; everything keys on renamable names.
- **Variants:** none (Chapbook date names follow the browser language, nothing more).
- **Design context hook:** free-string tags; nothing reads them.

## 6. How it works
- **Styles:** story stylesheet plus format CSS; Chapbook styles via conditional `config.*` variables (Extends P-07).

| Mechanism | This tool's answer |
|---|---|
| Localization and variants | None |
| Identity of items and records | Story IFID; passage name; positional pid |
| How review binds to content | Proofing output keyed by name; no return path |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Surface: graph ↔ text | Text is the model | Diffable source, cheap state | Identity only by name | Code |
| Runtime: built-in ↔ plugin | Formats pinned per story by semver | Many runtimes | Separate languages; breaking majors | Reference; IFTF 2016 |

## 8. Reversals and removals
- **R-84** (section 1): breaking format majors are opt-in rewrites (Dec 2016; Harlowe 4 announcement; Twine 1 not importable). Lesson: when the renderer owns the logic language, swapping it is a migration, not a restyle.
- Minor removals only (middle-click passage creation, 2.5; tag toolbar, 2.11). SugarCube 2.37 (Jul 2024) rewrote its Save API; save migration is unverified.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a / 2 | Version control; one editable format | Twee 3 holds the whole story as text | Spec |
| 1f | Lock-in | Open archive; logic locked to one format major | Section 8 |
| 6 | Review | Proofing formats; edits don't flow back | Tucker 2021 |
| 9 | Manual QA | Broken links shown while authoring; format references unchecked | Reference |

Nothing notable on: 1b–1e, 1g, 3, 4, 5, 7, 8, 10.

## 10. Distribution and standing
Free and open source; ID use comes from practitioner advocacy (Tucker, Moore), not ID features.

## 11. What users say
SMEs follow click-through prototypes better than storyboards where they "get lost trying to jump back and forth following 'jump to slide 15' notes" (Tucker 2022). Friction: a story on a shared drive isn't playable, so reviewers download the HTML file (Tucker 2022); Illume "requires some training" and poof needs Twine installed by every reviewer (Tucker 2020); unstyled output is "pretty rough" (Tucker 2020); output "isn't designed to work seamlessly in an LMS" (Moore, undated). Tucker herself usually sends SMEs a plain-text export to edit in Word (Tucker 2021).

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** P-99, P-100; extends P-41, P-45, P-07; R-84.
- **Pitfalls:** name-keyed links; positional export IDs; logic owned by the renderer; one-way review outputs.
- **Feature scope:** components declare the records they reference, read by where-used, rename and broken-reference checks · v1. A review renderer whose edits return as proposals keyed by ID · Later, designed for in v1. Twee 3 import as a scenario bridge · Later.
- **ADR candidates:** a component reference-declaration contract (Tool); scenario logic neutral to the renderer (Armature).
- **Open questions:** new evidence for "Build branching scenarios natively…" and "What is the editing surface?"

## 13. Gaps
No hands-on use. The SugarCube docs blocked fetches (robots), so the save schema is unverified. Harlowe's older change logs weren't opened, and 4.0 has no release date. Tweego is unverified. No Twine SCORM wrapper was found. (A draft inference that the shared global rename regexes could skip links through `lastIndex` was removed in verification: `String.replace` with a global regex resets `lastIndex` to 0, and a failed `test()` does too.)

## 14. Sources
All accessed 2026-11-30.
- [Twine 2 HTML Output spec v1.0.2 (raw)](https://raw.githubusercontent.com/iftechfoundation/twine-specs/master/twine-2-htmloutput-spec.md)
- [Twee 3 spec v3.0.2 (raw)](https://raw.githubusercontent.com/iftechfoundation/twine-specs/master/twee-3-specification.md)
- twinejs source (raw): [update-passage.ts](https://raw.githubusercontent.com/klembot/twinejs/develop/src/store/stories/action-creators/update-passage.ts), [stories.types.ts](https://raw.githubusercontent.com/klembot/twinejs/develop/src/store/stories/stories.types.ts), [publish.ts](https://raw.githubusercontent.com/klembot/twinejs/develop/src/util/publish.ts), [import.ts](https://raw.githubusercontent.com/klembot/twinejs/develop/src/util/import.ts), [EXTENDING.md](https://raw.githubusercontent.com/klembot/twinejs/develop/EXTENDING.md)
- [Twine reference (print view, incl. release notes 2.3–2.10)](https://twinery.org/reference/en/print.html)
- [Release notes 2.12](https://twinery.org/reference/en/release-notes/2-12.html); [2.11](https://twinery.org/reference/en/release-notes/2-11.html)
- [twinejs releases (GitHub)](https://github.com/klembot/twinejs/releases)
- [IFTF blog: The Next Release (15 Dec 2016)](https://blog.iftechfoundation.org/2016-12-15-twine.html)
- [Twine 2.1.1 released (forum)](https://twinery.org/forum/discussion/8419/twine-2-1-1-released)
- [Harlowe 3 manual](https://twine2.neocities.org/)
- [Harlowe 3.0.0 install (Q&A)](https://twinery.org/questions/45336/harlowe-3-0-0-install)
- [SugarCube v2.37.3 published (intfiction, Jul 2024)](https://intfiction.org/t/sugarcube-v2-37-3-has-been-published/69797)
- [Twine Cookbook: SugarCube saving games](https://twinery.org/cookbook/savinggames/sugarcube/sugarcube_savinggames.html)
- [Chapbook guide (print view)](https://klembot.github.io/chapbook/guide/print.html)
- [Wikipedia: Twine (software)](https://en.wikipedia.org/wiki/Twine_(software))
- [Christy Tucker: Branching Scenario Prototype in Twine (2017, upd. 2020)](https://christytuckerlearning.com/branching-scenario-prototype-in-twine/)
- [Christy Tucker: Twine Makes Branching Scenarios Easier (2022)](https://www.christytuckerlearning.com/twine-makes-branching-scenarios-easier/)
- [Christy Tucker: Illume Proofing Format for Twine (2021)](https://www.christytuckerlearning.com/illume-proofing-format-for-twine/)
- [Cathy Moore: What is Twine?](https://blog.cathy-moore.com/what-is-twine/)
- [Rustici: The benefits of using Twine (unrelated product, name collision)](https://rusticisoftware.com/?p=22340)

Failed fetches: SugarCube docs at motoslave.net (robots_disallowed; not retried by other means).

