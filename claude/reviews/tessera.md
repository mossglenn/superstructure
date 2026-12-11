Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#54f10e77-d363

# Review: tessera

tessera (redmodd/tessera, npm `tessera-learn`; Derek Redmond, individual open-source project) · as of 2026-11-30 (originally reviewed 2026-11-23; backfilled to v2 2026-11-30 from the 2026-11-23 review) · reviewer Claude · Light · tool type: 6. AI-first frameworks and runtimes · basis: desk research, hands-on no, Amos's notes no · 28 sources opened (17 new, 11 carried from Nov 23; 6 of those re-opened and re-verified) · **evidence tier: B** (project docs, changelog, npm registry and the published source; no independent sources exist)

**Expected idea:** a JavaScript eLearning framework written for AI-assisted authoring: an output architecture where AI writes against a framework (compare CourseCode). · **Held?** Yes; underneath, the most explicit public record in the series of what each runtime change does to learner data. · **Matches queue description?** Yes.

## 1. What's different here

1. **Question identity moved from derived to declared, with the old rule published.** Until 0.13.0 a question without an `id` got one from its prompt text (`What is 2 + 2?` → `mc-what-is-2-2`), so rewording re-keyed the learner's saved answer and LMS record. 0.13.0 (7 Nov 2026) made a string `id` required and printed the derivation rule so authors could pin old values and keep learner history (CHANGELOG, **Saved progress reset**); 0.14.0 did the same for titles. **R-89; Extends P-52** (an automatic re-key on every edit, abandoned); confirms R-47.
2. **A computed resume gate.** Saved state carries `f`, an FNV-1a hash of a save-format version plus the ordered page file names; any mismatch discards the save (`fingerprint.ts`, from code). Impact is computed, not declared (qualifying P-42's "nothing computes impact"), but the only response is discard. **Extends P-38, P-42.**
3. **Data-only config, enforced by parsing.** `course.config.js`, `_meta.js` and `pageConfig` are read from the AST as static literals, never executed; functions are rejected and belong in `course.runtime.js`, keyed by the config's own IDs (0.7.0, 27 Sep 2026; from code). **New (P-105).**
4. **Per-standard loss accounting.** Validation and runtime warn wherever a standard will rewrite, cap, collide or drop data (sanitized interaction IDs, 250-character parts, more than 36 options, ranges SCORM 1.2 can't express); on `suspend_data` overflow, saved answers give way before scores and locks (export.md). **New (P-104).**

**Instructive failure:** identity scopes disagree. Saved answers sit under page index → question ID; LMS interaction IDs are the bare question ID, unique only within a page (Claude's inference from code); and since 0.13.0 SCORM 2004 records answers as position plus text (`3.Paris_France`) that rewording changes. **R-91.**

*If tessera disappeared:* the clearest worked record of which runtime change resets learners would be lost.

## 2. Snapshot

An MIT Svelte runtime that an AI coding agent writes courses against, then validates, audits and packages for five standards. One developer's pre-1.0 project, with modest npm traffic and no named users, beside CourseCode.

## 3. Baseline check

Type 6 (three reviews; thin baseline).

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Content as files | Present | |
| AI guide shipped | Present | AGENTS.md 5,336 words plus six docs files, 8,598 words |
| Several standards from one source | Present | Five |
| Validator plus axe | Present | Six `tessera/*` accessibility rule IDs |
| *Usually missing:* designer surface | Missing | `correct={1}` is still a zero-based index |
| *Usually missing:* learning objectives | Missing | One SCORM 2004 `primaryObjective`, under quiz completion only; no `cmi.objectives` (from code) |
| *Usually missing:* users | Missing | 975 npm downloads, 31 Oct–29 Nov 2026 (includes CI); none named |

**Beyond the baseline:** items 2–4 of section 1; agent-read impact labels (P-42). No type-6 lens.

## 4. Facts

- **Maturity:** 37 npm versions, 9 May–15 Nov 2026, ten minors since August, most breaking; none since 15 Nov. GitHub still shows 5 stars, 1 fork, 521 commits (possibly cached).
- **Output:** SCORM 1.2, SCORM 2004 4th ed., cmi5, xAPI 1.0.3, web. **Source:** open, MIT, Svelte 5.57+.

## 5. Data model

Recovered from the 0.14.0 npm tarball (source ships in the package), the guide and the changelog.

```
Workspace {one tessera-learn version; shared/ ($shared) components; AGENTS.md}        [documented]
 Course courses/<name>/
  course.config.js  export default <static literal; AST-checked, JSON5-parsed, never run>  [from code]
   {title*, id 'urn:uuid:…' (minted by new and duplicate), language* (BCP-47, canonicalised),
    version? (zip file name only), resume auto|never, a11y{level warn|error, standard, ignore[rule IDs]},
    branding{logo}, navigation{free|sequential}, completion{manual|quiz|percentage},
    success{from quiz|fixed|none}, scoring{passingScore}, export{standard, csp}, xapi[{id, endpoint, activityId}]}
  course.runtime.js {canAccess(), xapi{<destination id>: {auth(), actor()}}}             [from code]
  styles/*.css → 33 --tessera-* custom properties; framework CSS in @layer tessera         [from code]
  pages/<NN-section>/_meta.js {title*} → <NN-lesson>/_meta.js {title*, pages[file names]}
     → <name>.svelte {pageConfig{title*, quiz?, graded?, required?, weight?, completesOn?}; markup}  [from code]
       Question {id* (unique per page), question, options[string | {id, text}], correct (0-based index | values)}  [documented]
Manifest (build) {sections{slug = folder minus prefix} → lessons → pages{index = global position,
   slug = file name, title, graded, weight, questions[ids]}}                               [from code]
SavedState (SCORM suspend_data | xAPI State 'tessera-state' | localStorage tessera-<id>-<f>)  [from code]
  {f = FNV-1a('2' + ordered page slugs), b bookmark index, v[visited indices],
   g{"<page index>": {s best, a attempts, q{questionId: score | [score, weight, flags, retries, response]},
     r{questionId: response}, w[unanswered]}}, c{chunks}, u{usePersistence key: value}, d seconds, latches}
  restore only if f matches and resume ≠ never; otherwise discard, no migration
LMS records                                                                                [from code; documented]
  SCORM: interaction id = question id, sanitized per standard; 2004 learner_response = "position.text"
         (since 0.13.0), description = question text; manifest primaryObjective only under quiz completion
  cmi5/xAPI: course and AU IRIs urn:tessera:course|au:<hash of course id>, stable across re-export;
         Answered activity = <launch activity>#<encoded question id>; options as {id, text} components
```

- **Identity:** the course UUID survives all but `duplicate`, by design. Question IDs survive edits and page moves in LMS records, but saved answers sit under a page index, so adding, removing, reordering or renaming a page file discards them; folder renames alone don't (Claude's inference from code).
- **Versioning:** none per entity. `version` only names the zip, so no learner record names the build; the save-format version sits inside the fingerprint, so a format change resets everyone.
- **Variants:** one `language` per course; no strings or terms.
- **Where design context could attach:** `pageConfig` for an objective reference; the question `id` is the only key reaching LMS records (Claude's inference).

## 6. How it works

- **Authoring:** an agent edits files in a workspace whose courses share a `$shared` design system; seven content components and four question types, with custom widgets scored through hooks (`useQuestion`, `useQuiz`, `useProgress`). No design context, built-in AI or MCP. On upgrade the agent reads the changelog, reports reset entries and asks first (updating.md).
- **QA (Nov 23 findings hold):** static rules plus a headless axe pass over every page, quiz-gated ones included; `tessera dev` re-validates on save (0.9.1); the repo runs Playwright tests across all five export modes plus NVDA and VoiceOver checks (TESTING.md). No import paths; lock-in is to Svelte and the runtime API.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | `$shared` components live; courses copied |
| Updating a delivered course (and learner progress) | Re-export; structural edits discard progress; upload as a new LMS version |
| Localization and variants | One language per course |
| Identity of items and records | Course UUID; author question IDs; pages by index and file name |
| How AI writes reach content | Directly to files, gated by validate and check |
| How review or sign-off binds to content | None; git only |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Surface | Code pages, data-only config | Checkable config | Designers can't read pages | manifest.ts |
| Identity (added) | Declared, after derived | Rewording keeps data | One reset to migrate | 0.13.0 |
| Change | Discard on structural change | No stale restores | Every reorder resets learners | fingerprint.ts |
| Reported data (added) | Readable over stable | LMS reports show answers | Reports split on upgrade or rewording | 0.13.0 |

## 8. Reversals and removals

Checked: the full CHANGELOG (0.0.2–0.14.0), npm registry and 0.14.0 source.

| What changed | When | Stated reason | Claude's read |
|---|---|---|---|
| **R-89:** question IDs no longer derived from prompt text (string `id` required, old rule printed for migration); titles no longer derived from file and folder names | 0.13.0, 7 Nov 2026; 0.14.0, 15 Nov 2026 | "a question's id keys its saved answer and its LMS record" | Content-derived identity breaks on the first edit; publish the old rule when replacing it |
| **R-90:** `branding.primaryColor` and `fontFamily` removed; theme values live only in course CSS; the config contrast rule replaced by a rendered axe check | 0.14.0, 15 Nov 2026 | "one place, your course CSS" | Values held in both data and CSS lost the data copy, and the check moved to the rendered page |
| **R-91 (instructive failure):** releases changed learner-data keys: discard on structural change (0.4.0), older saves dropped (0.6.0), de-duplicated pages reset learners (0.9.0), SCORM IDs re-sanitized and 2004 answers recorded as position plus text (0.13.0), LMS text tagged with the course language (0.14.0) | 28 Jun–15 Nov 2026 | Strict-LMS correctness; readable reports | Labelled, never migrated, and unevenly: "Saved progress reset" appears once in 37 versions; the 0.6.0 and 0.9.0 resets carry no label |

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a, 1c, 1e–1g | Version control, styling, framework, lock-in, cost | Git, CSS tokens, Svelte, MIT, free | README |
| 9 | Manual QA | Re-validates on save; axe on every page | 0.9.1 |

Nothing notable on: 1b, 1d, 2–8, 10 (Nov 23 rows hold; 2 is met only as code).

## 10. Distribution and standing

- **Channel:** none (npm, GitHub, a project site). 975 downloads in 30 days, but no named users or posts; the Nov 23 hypotheses stand (Svelte-literate audience, no channel, frequent breaking changes).

## 11. What users say

Nothing found (searched again 30 Nov 2026).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-104, P-105 (new). Extends P-38, P-42, P-52; confirms P-29, P-34, R-47. Adds R-89, R-90, R-91.
- **Pitfalls to avoid:** IDs derived from text or file names; position-keyed saved state that can only be discarded; mismatched identity scopes; reported values that change with wording.
- **Feature scope candidates:** NEW (from tessera backfill): upgrade preflight that computes, from the source and both runtime versions, which shipped courses would lose saved state or change reported IDs · Later, designed for in v1 · tessera computes the resume effect yet labels releases by hand.
- **ADR candidates:** NEW (from tessera backfill): identity-rule changes as versioned migrations, shipping an old → new ID map and a check against shipped courses · Armature (ID scheme) and Tool · R-89, R-91. Kept: stable-ID saved state (section 5 is new evidence).
- **Open questions (new evidence):** *Adopt an existing open runtime?* Adopting tessera means inheriting five unmigrated learner-data key changes in five months. *Course source language:* P-105 is a middle position.

## 13. Gaps

- No hands-on use or LMS test: cross-page question-ID collisions (inferred from code) and LMS handling of position-plus-text answers are unverified.
- GitHub API, ecosyste.ms and tesseralearn.dev were blocked: last commit, contributors and pending changesets unknown. Downloads can't separate use from CI; a maintainer interview would.

## 14. Sources

Opened 2026-11-30 (new):
- [npm downloads API, tessera-learn, last month](https://api.npmjs.org/downloads/point/last-month/tessera-learn)
- [tessera-learn 0.14.0 package tarball](https://registry.npmjs.org/tessera-learn/-/tessera-learn-0.14.0.tgz), with these files inside it:
  - `src/runtime/fingerprint.ts` (structure fingerprint and resume gate)
  - `src/runtime/persistence.ts` (SavedState format)
  - `src/plugin/manifest.ts` (page walk, slugs, static-literal reads)
  - `src/runtime/types.ts` (CourseConfig, course identity, language)
  - `src/plugin/export.ts` (manifests, cmi5 IRIs, SCORM 2004 objective)
  - `src/runtime/adapters/base.ts` (LMS adapter interface)
  - `src/runtime/adapters/web.ts` (localStorage key)
  - `src/runtime/adapters/scorm-base.ts`, `scorm12.ts`, `scorm2004.ts`, `xapi-launch-base.ts` (suspend data, interactions, State API, activity IDs)
  - `src/plugin/duplicate-cli.ts` and `new-cli.ts` (course UUID minting)
  - `src/plugin/validation/a11y.ts` and `question.ts` (rule IDs, promotion, duplicate IDs)
  - `templates/course/` (scaffolded config and `_meta.js`)
  - `styles/theme.css` (theme tokens)
  - `docs/hooks.md`
  - `docs/scoring.md`
  - `docs/xapi.md`

Re-opened and re-verified 2026-11-30 (first opened 2026-11-23): [redmodd/tessera repository page](https://github.com/redmodd/tessera); [tessera-learn CHANGELOG](https://raw.githubusercontent.com/redmodd/tessera/main/packages/tessera-learn/CHANGELOG.md) (full, 0.0.2–0.14.0); [tessera-learn on the npm registry](https://registry.npmjs.org/tessera-learn); [Course authoring guide, AGENTS.md](https://raw.githubusercontent.com/redmodd/tessera/main/packages/tessera-learn/AGENTS.md) (0.14.0 copy in the tarball); [Updating the framework (docs/updating.md)](https://raw.githubusercontent.com/redmodd/tessera/main/packages/tessera-learn/docs/updating.md); [Export and LMS behaviour (docs/export.md)](https://raw.githubusercontent.com/redmodd/tessera/main/packages/tessera-learn/docs/export.md).

Opened 2026-11-23 (Nov 23 review, kept): [Monorepo AGENTS.md](https://raw.githubusercontent.com/redmodd/tessera/main/AGENTS.md); [Monorepo CLAUDE.md](https://raw.githubusercontent.com/redmodd/tessera/main/CLAUDE.md); [TESTING.md](https://raw.githubusercontent.com/redmodd/tessera/main/TESTING.md); [tessera-demo-courses README](https://raw.githubusercontent.com/redmodd/tessera-demo-courses/main/README.md); [tessera on Svelte Themes](https://sveltethemes.dev/redmodd/tessera).

Failed: api.github.com repo and commits (not enabled for this session); tesseralearn.dev (proxy refused; WebFetch client error); packages.ecosyste.ms and repos.ecosyste.ms APIs (proxy refused); awesome.ecosyste.ms project page (client error); the npm downloads range API (proxy refused from the shell). A web search (30 Nov) found no practitioner mentions.
