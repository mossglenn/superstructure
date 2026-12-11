Snapshot as of 2026-11-26. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#7a372e69-206d

# Review: LiaScript

LiaScript (André Dietrich and Sebastian Zug, TU Bergakademie Freiberg) · as of 2026-11-26, backfilled to v2 from the Nov 19 review · Reviewer: Claude · Depth: Full · Type: 3. Courseware platforms (borderline; text-first) · Basis: desk research, hands-on no, Amos's notes no · Sources opened: 16 (13 this run, 3 on Nov 19) · Evidence tier: C → B (primary docs and code only)

**Expected idea:** the most mature text-first course format: an open Markdown dialect plus interpreter (from "Why review it") · **Held?** yes, with two additions: header macros bind a term to its formatting, and learner state is keyed by position plus an author-declared major version · **Matches queue description?** yes

## 1. What's different here

- **Macros that carry a value and its presentation together (Extends P-06; counter-evidence to its Limits line).** A header defines `@name: value` or a block `@name … @end`, with parameters `@0…@n`; the value can hold Markdown, HTML and inline style (docs: `@highlight: <b style="color: red">@0</b>`). So `@AllOfUs: *All of Us*` defines a term and its italics once. Section headers override; imported template macros lose to local ones (project says, docs "Macros"; code `Definition.add_macros`). P-06 says no reviewed tool binds value and presentation; LiaScript does. Limit: untyped text substitution, with no where-used list, no per-locale variant, and the name as the only identity.
- **An author-declared version that decides whether learner state survives (Extends P-42).** Learner state is stored per course URL under [section index + major version] (code: `Browser/database.ts`). The docs say: patch for typos, minor for slides appended at the end, major when quizzes or code move; a major bump starts a fresh store and keeps the old one restorable; major 0 stores nothing. A content-level learner-impact label, where tessera's (P-42) labels runtime updates.
- **Course text that drives an AI agent (New, P-55).** An `agent:<agent>/<command>?<params>` link or button sends the command, plus the open file, slide, title and selection, to a connected agent, whose skills define what `tutor/explain` means. DevServer `--mcp` (1.4.0, 17 Nov 2026) adds `get_state`, `goto`, a `chat` with answer buttons and git tools; the agent edits the file directly (project says, DevServer README; docs "Experimental Agent Links"). Experimental; location context only, not design context.
- **Most instructive failure: identity is positional end to end (Confirms R-18, P-38 counter-case).** A section's `id` is "the position of this section in the section array", and a quiz's `id` "is its index within this vector" (code comments, `Section.elm`, `Quiz/Types.elm`). SCORM 2004 interactions are named `quiz:<section>-<index>` (code). Any reorder breaks state unless the author bumps the major version. The opt-in suspend connector (2.6.0) names interactions by question text (`Q14.1_What_is_the_capital_of_France`), still positional at the front.

*If LiaScript disappeared,* the lost idea would be the macro layer: terms, formatting and interaction patterns defined once in a header, shared by URL, overridden locally.

## 2. Snapshot

LiaScript is an open Markdown dialect plus a browser interpreter (Elm) that plays one Markdown file as an interactive course, presentation or book, offline as a PWA. Its users are mostly German higher-ed and OER authors, technical educators and NGOs; it sits outside commercial procurement and is distributed by URL and LMS plugins.

## 3. Baseline check

Type 3, courseware platforms (borderline: there is no platform, only an interpreter and a file).

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Fixed content hierarchy | Partial | Flat array of sections with heading depth |
| Hosted delivery, or LTI with grade passback | Partial | Any URL or iframe; no LTI found |
| Open or exportable source format | Present | |
| Question banks with selection rules; attempt policies | Partial | No banks; per-quiz trial limits and randomizing |
| Learner analytics | Partial | Classroom views; xAPI; no dashboard |

**Beyond the baseline:** macros and cross-course import (section 1); narration with TTS voice fallback across 200+ languages (1.0.5); runnable code; peer-to-peer classrooms with per-learner state layers (2.5.0).

**"Usually missing" items it has:** SCORM output, via the separate exporter (SCORM 1.2/2004, xAPI, IMS, H5P, PDF, ePub, DOCX, Android).

## 4. Facts

- **Maturity:** started 2017–18. Interpreter 2.7.0 (17 Nov 2026); 28 releases in 2026, including 1.0.0 (6 Jan) and 2.0.0 (9 Sep). Exporter 3.8.1 (21 Nov 2026); DevServer 1.4.0 (17 Nov 2026). One named author in `package.json`. Stars unverified this run (290 on Nov 19).
- **Pricing and licence:** free; BSD-3-Clause (exporter ISC, DevServer MIT).
- **Output standards:** exporter targets above, with Moodle 4, ILIAS and OPAL presets and a GitHub Action; RDF export as schema.org `Course`.
- **Accessibility:** the project says 2.3.0 (20 Oct 2026) brought WCAG AA colors, an APG treeview contents, keyboard access to all quiz types and screen-reader labels. No audit or VPAT.

## 5. Data model

```
Course = one Markdown file; identity = its URL                       [documented]
  Definition (header comment)                                        [code: Lia/Definition/Types.elm]
    author, email, date, language, narrator, logo, comment,
    version "M.m.p"            -- major keys learner state
    translation {langName → url}                                     -- other-language files
    imports [url]              -- header of other courses (templates)
    macro {name → text}        -- incl. author-defined terms/patterns
    resources [Link|Script|Module], formulas, attributes, onload, mode
  sections : Array Section                                           [code: Lia/Section.elm]
Section
  id : Int                     -- "position of this section in the section array"
  title, indentation (# depth), code (raw Markdown, parsed on first visit)
  definition? (sub-header comment, merged over course Definition)
  body : Markdown blocks       -- refer to state by vector index
  quiz_vector | survey_vector | task_vector | code_model | table_vector | gallery_vector
                               -- element id = index within the section
  effect_model (animation steps, narrator comments, scripts), seed
QuizElement {solved, state: Block|Multi|Vector|Matrix|Generic, trial, hint,
             opt{randomize, maxTrials, score, showResolveAt, showHintsAt, texts}}   [code: Quiz/Types.elm]
Browser store: IndexedDB per course URL; tables code|quiz|survey|task|offline
               keyed [section id + major version]                    [code: Browser/database.ts]
SCORM 2004 default: cmi.interactions.n.id = "quiz:<section>-<i>", type long-fill-in   [code: SCORM2004/index.ts]
Suspend connector / xAPI: interaction named by question text; state in suspend_data   [documented: exporter README]
```

- **Enables:** whole-course text diffs; a template ecosystem (GitHub topic `liascript-template`) through `import:` with local-wins merging; one header line changes a term everywhere.
- **Prevents:** stable identity below the course; reordering breaks learner state and LMS reports unless the major version changes. A minor release that inserts a slide mid-course would silently misalign state (Claude's inference from the key).
- **Variants:** one file per language, linked from the header; no staleness tracking. Learners can machine-translate at runtime unless authors set `translateWithGoogle: false`.
- **Where design context could attach:** nowhere today. Nearest hooks: custom header and section sub-header keys, and `<!-- data-* -->` block annotations (2.2.0 passes them to narrator avatars). Export metadata has only tags and an injectable `educationalLevel`.
- **Versioning:** none in the tool; Git supplies history, and the DevServer's `git_tag` tags a version.

## 6. How it works

- **Authoring model:** writing is authoring, in the LiveEditor, VS Code previews, the DevServer or CodiLIA (a HedgeDoc fork).
- **Collaboration, review and handoff:** Git; CodiLIA co-editing; peer-to-peer classrooms (Yjs) share chat, code and answers. Review is a Git diff; nothing records sign-off.
- **QA and checks:** the parser degrades instead of failing (2.7.0 caps nesting at 64 levels and macro expansion per section); a loading screen lists failed templates and scripts (2.3.1). No content, logic or alignment checks; CI style checks (Nov 19) are project practice.
- **Output and interoperability:** open by URL with no build; exporter for packages. Since 2.6.0 an opt-in suspend connector keeps the whole learner state in SCORM 1.2 and 2004, and xAPI restores state from statements. This **overturns** the Nov 19 pitfall that SCORM 1.2 loses quiz state.
- **AI features:** LiaSkill (Apr 2026) is a SKILL.md plus references (advanced macros, templates, voices); the model writes the whole .md file. DevServer `--mcp` and agent links (section 1). Neither carries objectives; both edit the file directly with no plan or changeset step.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | `import:` loads other courses' headers at every open; local macros win; no preview; pinned only by a commit URL |
| Updating a delivered course (and learner progress) | URL courses update on next load; major version bump starts a new state store |
| Localization and variants | One file per language; UI in 45 languages; learner-side machine translation |
| Identity of items and records | Course = URL; section and element = position; SCORM IDs `quiz:<section>-<i>` |
| How AI writes reach content | The agent rewrites the file; review through Git |
| How review or sign-off binds to content | Not inside the tool; Git only |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Surface | Text only | Diffable, AI-writable | Authors must learn syntax | Docs |
| Reuse | Link with override (macros by URL, local wins) | One fix reaches every importing course | No preview or pin; a template change lands unseen | `add_macros`; docs "import" |
| Change | Persistent rule (macros, `@style`) | Terms and formatting defined once | Rules are untyped text; debugging needs `@@` boxes | Docs "Macros" |
| Source | Files | Git, forks, offline | No record identity below the file | `Section.elm` |
| Delivery | Live by URL, packages optional | No re-upload for web courses | LMS records need re-export and break on reorder | Exporter README |
| Identity | Position plus author-declared major version | No IDs to manage in text | Silent misalignment if the author misjudges a change | `database.ts`; docs "version" |
| Design context | Absent | Low floor | Nothing for checks or AI to read | Section 5 |
| AI role | Generates and edits files | Any model can write it | No guard on AI writes beyond Git | LiaSkill; DevServer README |

## 8. Reversals and removals

Sources checked: interpreter CHANGELOG (2019–2026), docs course, exporter and DevServer READMEs. The exporter has no CHANGELOG file at its repository root.

- **Classroom backends renamed, old links broken (R-28).** 2.6.0, 2 Nov 2026: MQTT, Torrent and IPFS became Trystero-MQTT, Trystero-Torrent and Trystero-IPFS, and "links and saved classrooms with the old names are no longer recognized." No reason stated beyond adding Trystero-Nostr. *Claude's read:* display names used as stored identifiers break saved references on rename; compare R-14 (Canvas kept the math under a new name).
- **Matrix classroom removed for bundle size (R-29).** 0.10.29, 16 Feb 2023: "Removed Matrix classroom due to size"; `matrix-crdt` dropped in 0.12.4 (Jul 2023). *Claude's read:* when every learner downloads the runtime, each optional backend is a cost paid by all; code splitting followed.
- **Smaller changes (not carded):** Google Analytics removed (0.7.12, Oct 2020); OS and browser voices replaced responsiveVoice for unlisted languages (1.0.2, Feb 2026; cf. R-17); 2.0.0 (Sep 2026) tightened quiz indentation, a breaking grammar change for existing files.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a, 5 | Version control; duplicated files | Git-native files, forks and merges | Docs |
| 1b | Export after every change | None for web; GitHub Action for packages | Exporter README |
| 1c | No CSS-like styling | `@style` CSS and macros with markup | Docs |
| 2, 7 | One editable format; editable exports | One Markdown file is source and artifact | — |

Nothing notable on: 1d, 1e, 1f–1g (free and open, as expected), 3, 4, 6, 8, 9, 10.

## 10. Distribution and standing

- **Channel:** research network and public funders, plus embedding in incumbents (OPAL native, per Nov 19 excerpts; Moodle, ILIAS and H5P via packages).
- **Why it stayed niche:** evidence is thin. Claude's Nov 19 hypotheses stand: the syntax is the gate, there is no sales channel, and the maintainer base is small (one named author). The 2026 work (28 releases, H5P and SCORM connectors) goes into reaching existing LMSs, not a no-code editor.

## 11. What users say

No independent pages could be opened this run. The Nov 19 picture stands: evidence is mostly the project's blog and talks (students co-editing Freiberg lectures; one case repository with 60 forks). Partisan.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** new P-55. Extended: P-06 (counter-evidence), P-42, P-01, P-07, P-04 (counter-model), P-38. Reversals R-28, R-29.
- **Pitfalls to avoid:** positional identity that makes authors predict state breakage; presentation baked into each term value; renaming identifiers users have saved.
- **Feature scope candidates:**
  - Term definitions with a value plus a named style rule, overridable per section · v1 · one-line definitions work for LiaScript authors; a style name keeps presentation in one place.
  - Change-impact class computed on publish (cosmetic / additive / structural) deciding whether learner state carries over · Later, designed for in v1 · LiaScript leaves it to author semver judgment.
  - Authorable AI actions in content that pass the current element and its design record · Open · LiaScript has the mechanism without design context.
- **ADR candidates:** learner-state and interaction keys from stable element IDs, never position · Armature · LiaScript's state, SCORM and xAPI keys are all positional. Imported rule sets: pin by version, preview upstream changes, local-wins merge · tool · LiaScript's live URL import has no pin or preview.
- **Open questions:** new evidence for *adopt or extend an existing text format* (extending LiaScript would mean adding IDs) and for *AI with design context* (agent links carry location, not objectives).

## 13. Gaps

- No hands-on use; how a non-technical author fares is untested.
- GitHub API blocked: stars, contributors, commit activity and issue counts unverified this run; file paths for Elm and TypeScript sources were guessed and read raw.
- Independent evidence: none opened (all non-GitHub, non-npm hosts were refused). The OPAL integration, grant and adoption figures rest on Nov 19 search excerpts.
- Data model: the IndexedDB key using only the major version is read from code comments and the docs; how `version` is parsed into it was not traced. The misalignment risk on a minor-version insert is Claude's inference, untested.
- Whether macros expand alike in quiz solutions, TTS and exports was not checked.

## 14. Sources

Opened 2026-11-26:
- [LiaScript CHANGELOG](https://raw.githubusercontent.com/LiaScript/LiaScript/master/CHANGELOG.md) (raw file, 0.x–2.7.0)
- [LiaScript README](https://raw.githubusercontent.com/LiaScript/LiaScript/master/README.md) and [package.json](https://raw.githubusercontent.com/LiaScript/LiaScript/master/package.json)
- [Lia/Section.elm](https://raw.githubusercontent.com/LiaScript/LiaScript/master/src/elm/Lia/Section.elm), [Lia/Definition/Types.elm](https://raw.githubusercontent.com/LiaScript/LiaScript/master/src/elm/Lia/Definition/Types.elm), [Lia/Markdown/Quiz/Types.elm](https://raw.githubusercontent.com/LiaScript/LiaScript/master/src/elm/Lia/Markdown/Quiz/Types.elm) (source code)
- [connectors/Browser/database.ts](https://raw.githubusercontent.com/LiaScript/LiaScript/master/src/typescript/connectors/Browser/database.ts) and [connectors/SCORM2004/index.ts](https://raw.githubusercontent.com/LiaScript/LiaScript/master/src/typescript/connectors/SCORM2004/index.ts) (source code)
- [LiaScript documentation course](https://raw.githubusercontent.com/LiaScript/docs/master/README.md) (sections Tools, Macros, Basic Macros: version, import, translation, style; Experimental Agent Links)
- [@liascript/exporter on npm](https://registry.npmjs.org/@liascript/exporter) (README: SCORM learner data, xAPI, H5P, RDF; version history) and [LiaScript-Exporter README](https://raw.githubusercontent.com/LiaScript/LiaScript-Exporter/master/README.md)
- [@liascript/devserver on npm](https://registry.npmjs.org/@liascript/devserver) (README: `--mcp` tools; version history)
- [LiaSkill README](https://raw.githubusercontent.com/LiaScript/LiaSkill/main/README.md)

Opened 2026-11-19: [LiaScript repository](https://github.com/liascript/liascript), [LiaScript Exporter docs](https://liascript.github.io/exporter/), [LiaSkill blog post](https://liascript.github.io/blog/liaskill-creating-liascript-courses-with-ai/).

Failed or refused 2026-11-26: GitHub API (not enabled for this run), repos.ecosyste.ms, jsDelivr, unpkg, liascript.github.io blog, ceur-ws.org, library.iated.org, files.eric.ed.gov, blog.rwth-aachen.de.
