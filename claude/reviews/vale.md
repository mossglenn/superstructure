Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#f95f6c31-424d

# Review: Vale

Vale (prose linter; maintainer jdkato; repo errata-ai/vale, now vale-cli/vale; MIT) · as of 2026-11-27 · reviewer: Claude · depth: Light · tool type: Adjacent: prose linting · basis: desk research; hands-on: no; Amos's notes: no · 37 sources opened · evidence tier: A (primary docs and code, plus independent use at GitLab, Grafana and Datadog)

**Expected idea:** Terminology and style rules as data, run while authoring and in CI · **Held?** yes (plus: a term list compiled into several checks, and fixes carried as data) · **Matches queue description?** yes

## 1. What's different here

1. **One term list compiled into several checks; at Grafana, typed term records generate the rules.** A vocabulary is two regex lists. Accept entries become exceptions in every enabled style (including third-party ones) and a generated `Vale.Terms` rule that enforces exact case ("MongoDB" flags "mongoDB"). Reject entries become a generated `Vale.Avoid` rule at error level (project says: Vocabularies and Styles docs). At Grafana each word is a Jsonnet record (`word.new(stem, affixes, part of speech) { product, abbreviation, description }`) that feeds the spelling dictionary and generates rules. For example, `ProductPossessives` selects the `product: true` entries and flags their possessive forms (independent: Writers' Toolkit docs and `ProductPossessives.jsonnet`). A glossary record that generates lint rules is already in production. **New (P-62)**, proposed card: *Term records compiled into checks*.
2. **A consistency check catches "Confirmation bias / Confirmatory bias", but only within one file.** The `consistency` check takes `either` pairs: the first spelling seen sets the expectation, and later uses of the other are flagged (documented). The seen-state lives on the file object (`f.Sequences`), so a bank split across files is never compared (from code). `conditional` (acronym defined before first use) works within its scope, in practice the file (documented). Limits of P-62.
3. **Severity is policy data, mapped to channels and promoted over time.** Rules are switched on, off or re-levelled per glob section, and since v3.24 per front-matter condition (`[*.md if .Meta.published == false]`). Only `error` sets a non-zero exit. GitLab maps levels to channels: error fails CI, warning shows only in the merge-request diff, and suggestion only in editors. A new error rule must first clear existing violations; otherwise it ships as a warning and is promoted later (independent: GitLab docs). `vale test --coverage` exits 1 when any rule produces no alert in its test cases (testing requires v3.24+). **Extends P-33 and P-34.**
4. **The fix travels with the rule.** A rule's `action` (replace, remove, edit, convert, suggest) is resolved when it fires and emitted in JSON (`Action`, `Suggestions`, `Span`). `vale-ls` applies it as a one-keystroke quick fix; the Agents guide says that in the edit-time hook a rule with a fix "is applied without a decision." A Claude Code hook lints files as the assistant writes them (project says). **Extends P-30**: the error is machine-applicable, not just readable.

**Instructive failure: alert volume, and suppressions that live in the content.** GitLab's Nov 2022 audit counted 5,401 SentenceLength warnings ("so many warnings, they are often ignored") and proposed re-levelling about a dozen rules, SentenceLength and others down to suggestion and some suggestions up to warning (independent: issue 382360). Suppressions are HTML comments in the source (`<!-- vale Rule = NO -->`), with no reason, owner or report.

*If Vale disappeared, the lost idea would be the term list compiled into checks.*

## 2. Snapshot

Vale is a Go command-line linter. It checks Markdown, AsciiDoc, reStructuredText, HTML, DITA, code comments and JSON/YAML fields against YAML style rules. Docs teams at GitLab, Grafana, Datadog, Red Hat and Elastic run it in editors and CI. It sits beside authoring tools as a check, not as an editor.

## 3. Baseline check

There is no prose-linting baseline. All three Adjacent-map expectations are present: rules as YAML (12 check types), checks while authoring (LSP for VS Code, Neovim, Zed, Sublime and Emacs; a browser extension; an agent hook) and in CI (a GitHub Action via reviewdog that reports added lines by default; pre-commit). Vale is an off-the-shelf form of the block-authoring "usually missing" author-time checks, for prose and terms only. Type 9 gaps hold: no persistent findings, no IDs beyond rule names. Lens: only rules, vocabularies, scoping, levels, fixes and integrations were reviewed.

## 4. Facts

- **Maturity:** 6.3k stars. The vendor says 395 teams and 18.5M downloads. Releases were frequent in 2026: v3.17.1 (5 Aug) through v3.25.1 (22 Oct); pkg.go.dev confirms v3.20.0 on 2 Sep 2026. The docs cite features up to v3.29.0.
- **Source format:** INI config, YAML rules and plain-text vocabularies in a git folder tree. Packages are zips synced by name or URL, pinnable by SHA-256 since v3.29.
- **Commercial layer:** Vale CMS (paid) authors whole style projects; its hosted MCP server (27 tools to scaffold, test and diff rules) is paid. The CLI, styles and agent skills are free.

## 5. Data model

```
.vale.ini                                                    -- documented
  StylesPath, MinAlertLevel, Packages[], Vocab[]
  [formats] ext = ext                                         -- parse-as mapping
  [<glob>( if <expr over .Path .Dir .Name .Ext .Meta>)?]      -- later sections win; v3.24 conditions
    BasedOnStyles[] | NONE, Vocab[], View
    <Style>.<Rule> = YES | NO | suggestion | warning | error  -- per-section policy
    <Style>.<Rule>[param] = value
StylesPath/
  <Style>/<sub>/<Rule>.yml        -- rule ID = Style.sub.Rule (name = path) -- documented
  config/vocabularies/<Name>/accept.txt, reject.txt  -- one regex per line -- documented
  config/dictionaries/*.dic|*.aff (Hunspell), config/views/*.yml, config/templates/*
Rule { extends: <check> | <Style.Rule>, message ("%s"), level, scope (selector expr),
       link, description, limit, vocab: bool, tests[],
       action { name: replace|remove|edit|convert|suggest, params } }      -- documented
  substitution { swap: {observed-regex: "expected|alt"}, ignorecase, exceptions }
  consistency  { either: {a: b} }        -- seen-state per FILE (from code)
  conditional  { first, second, exceptions }   -- within scope, usually the file (documented)
  existence | occurrence | repetition | capitalization | metric | readability
  | spelling | sequence | script (Tengo)
Generated at runtime: Vale.Terms (accept → exact-case substitution), Vale.Avoid
  (reject → existence, error), Vale.Spelling, Vale.Repetition;
  accept → exceptions in every BasedOnStyles style; section vocab → Vale.<Name>.Terms
View { engine: dasel|tree-sitter|textfsm, scopes: [{name, expr, type}] }  -- lints fields of JSON/YAML
Scope selectors: heading(.h1), alt, link, table.cell, list, blockquote, sentence,
  paragraph, summary, raw, ~negation, & (AND), [a, b] (OR); code ignored by default
Alert (JSON, keyed by file) { Check, Message, Severity, Line, Span, Match,
  Description, Link, Action{Name, Params}, Suggestions[] }               -- documented
Suppression: comment in the content  <!-- vale Style.Rule = NO --> … = YES  -- documented
```

- **Identity is name and path.** A rule is `Style.Rule`, a term is a regex line, and there is no term ID, definition or where-used list.
- **Findings are stateless.** There is no first-seen or resolved state (confirms R-08).
- **Scopes make rules structure-aware.** Rules can target alt text or table cells. Views pull named fields out of JSON or YAML, so an item's stem or feedback could be linted separately (Claude's inference).
- **Suppressions are untyped text inside the content,** invisible to reports.

## 6. How it works

Rules come hand-written or from packages (Microsoft, Google, write-good, proselint, Red Hat). AI support covers voice-as-rules (Voices), linting of AGENTS.md and SKILL.md (Prompts), 13 agent skills and the paid MCP server. Locale handling is per-glob sections (`[*.fr.md]`).

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Terms: values ↔ rules | Rules over free text | Works on any text (imports, AI output); no author workflow change | After the fact; regex upkeep; no rename propagation | Vocabularies docs |
| Check scope: file ↔ project | File | Fast, parallel | Cross-file consistency invisible | `consistency.go` |
| Suppression: record ↔ inline comment | Inline | Local, simple | No reason, owner or report | Markdown docs |

## 8. Reversals and removals

- **Vocabularies moved** from `StylesPath/Vocab` to `config/vocabularies` (v3.0.0, 10 Jan; year not shown, likely 2024 from newreleases.io's "2 years ago"). This was the only breaking change, and it came with a shared `config/` tree so styles can share one dictionary. *Lesson (Claude's read):* term lists became shared infrastructure across styles.
- **Vale Server ceased development.** The VS Code extension dropped it at v0.15.0, was then deprecated in favor of a community fork (ChrisChinchilla/vale-vscode), and was archived on 14 Apr 2023. Editors now use `vale-ls` or the CLI (project says: LSP docs). *Lesson:* one engine binary behind thin surfaces (LSP, Action, hook) outlived a separate desktop server.
- **Minor:** in v3.19.0 (26 Aug 2026 per the GitHub releases list; newreleases.io gives no exact date), prose inside MDX JSX elements is linted as Markdown, with each component as a class scope and an opt-out (`IgnoredClasses = RawOutput`); v3.18.0 removed the mdx2vast dependency. The org was renamed errata-ai → vale-cli (date unverified), and the Action path moved.
- **Instructive failure** (GitLab, Nov–Dec 2022): demotion to suggestion was proposed for high-volume rules such as SentenceLength, HeadingDepth and Uppercase, along with splitting SentenceLength by audience (a warning at 30 words for contributors, a suggestion at 25 for writers). The outcome is only partly recorded.

## 9. Against Amos's problem list

Notable only on 9 (author-time and CI checks for terms and style) and the "Confirmation bias" row (caught within a file, not across files); nothing notable on the rest.

## 10. Distribution and standing

A profession standard in docs-as-code teams, plus embedding (Mintlify ships it as a CI check, per the README).

## 11. What users say

Datadog (Feb 2024) calls its rules repo the "single source of truth" for style, but found consuming styles from a separate repo hard.

## 12. Implications for SuperStructure (all Claude's leans)

**What the mechanism would look like in an ID tool.** Both approaches from one record:

```
Term { id, preferred: "confirmation bias", rejected: ["confirmatory bias"],
       case: exact | sentence-start-ok, kind, definition, policy }
  → value reference where the tool controls the text (P-06)
  → generated checks where it doesn't (free text, AI output, imported banks):
      substitution rejected→preferred, casing, consistency across course or bank
    each finding's fix: "replace with reference to Term {id}"
```

The fix action is the bridge: a finding on free text offers to turn the match into a term reference, so rules gradually convert text into values.

**Costs.** Terms as rules bring regex upkeep, alert fatigue, suppression bookkeeping, and a rename that still needs find-and-replace. Terms as values need authors to insert references; imports and AI output arrive as plain text; inflection needs locale variants (P-51). Having both adds a generator and a way to tell generic uses apart.

- **Pattern cards:** P-62; extends P-30, P-33, P-34; a counterpart to P-06.
- **Pitfalls:** per-file consistency scope; suppressions kept as content comments; launching rules at warning level across a large back catalogue.
- **Feature scope:**
  - Glossary-generated term checks over free text, AI output and imports · v1.
  - Fix that converts a match to a term reference · v1.
  - Severity mapped to channel, with promote-after-cleanup · v1.
  - Field-scoped rules for item records · v1.
- **ADR candidates:**
  - Term records carry rejected variants and a match policy · Armature.
  - Suppression as a record (rule, target, reason, author, revision) · Armature (Lint plugin).
- **Open questions:** new: values, rules or both for terms? New evidence for "How should alignment findings reach designers?" and "Who may create shared terms?"

## 13. Gaps

- No hands-on use. The per-file consistency scope comes from reading code, not from a test.
- The v3.0.0 year and the date of the org rename are unverified.
- Grafana's full dictionary schema and generator weren't read (the GitHub tree was blocked).
- No ID use of Vale was found.
- Vale CMS pricing is unknown.

## 14. Sources

All accessed 2026-11-27.
- [Vale docs home](https://docs.vale.sh/) · [docs index (llms.txt)](https://docs.vale.sh/llms.txt)
- [.vale.ini](https://docs.vale.sh/topics/.vale.ini.md) · [Styles](https://docs.vale.sh/topics/styles.md) · [Vocabularies](https://docs.vale.sh/keys/vocabularies.md) · [Scopes](https://docs.vale.sh/topics/scopes.md) · [Views](https://docs.vale.sh/topics/views.md) · [Packages](https://docs.vale.sh/keys/packages.md) · [Testing](https://docs.vale.sh/topics/testing.md) · [CLI](https://docs.vale.sh/topics/cli.md) · [Actions](https://docs.vale.sh/topics/actions.md)
- [substitution](https://docs.vale.sh/checks/substitution.md) · [consistency](https://docs.vale.sh/checks/consistency.md) · [conditional](https://docs.vale.sh/checks/conditional.md) · [Markdown format](https://docs.vale.sh/formats/markdown.md)
- [LSP](https://docs.vale.sh/guides/lsp.md) · [Agents](https://docs.vale.sh/guides/agents.md) · [MCP](https://docs.vale.sh/guides/mcp.md)
- [consistency.go](https://raw.githubusercontent.com/errata-ai/vale/v3/internal/check/consistency.go)
- [errata-ai/vale repo](https://github.com/errata-ai/vale) · [Releases](https://github.com/errata-ai/vale/releases) · [v3.0.0 release](https://github.com/vale-cli/vale/releases/tag/v3.0.0) · [v3.0.0 (newreleases.io)](https://newreleases.io/project/github/vale-cli/vale/release/v3.0.0) · [v3.19.0 (newreleases.io)](https://newreleases.io/project/github/vale-cli/vale/release/v3.19.0) · [pkg.go.dev v3.20.0](https://pkg.go.dev/github.com/vale-cli/vale/v3@v3.20.0)
- [vale.sh homepage](https://vale.sh/) · [vale-action](https://github.com/errata-ai/vale-action) · [vale-vscode (archived)](https://github.com/errata-ai/vale-vscode)
- [Grafana: Lint prose](https://grafana.com/docs/writers-toolkit/review/lint-prose.md) · [Grafana: Add words](https://grafana.com/docs/writers-toolkit/review/lint-prose/dictionary/add-words.md) · [Grafana: Rules](https://grafana.com/docs/writers-toolkit/review/lint-prose/rules.md) · [ProductPossessives.jsonnet](https://raw.githubusercontent.com/grafana/writers-toolkit/main/vale/ProductPossessives.jsonnet) · [dictionary.libsonnet](https://raw.githubusercontent.com/grafana/writers-toolkit/main/vale/dictionary.libsonnet)
- [GitLab: Vale documentation tests](https://docs.gitlab.com/development/documentation/testing/vale) · [GitLab word list](https://docs.gitlab.com/development/documentation/styleguide/word_list) · [GitLab issue 382360 (Vale warnings audit)](https://gitlab.com/gitlab-org/gitlab/-/issues/382360)
- [Datadog: How we use Vale (Feb 2024)](https://datadoghq.com/blog/engineering/how-we-use-vale-to-improve-our-documentation-editing-process) · [Vale issue 799](https://www.github.com/errata-ai/vale/issues/799)

Failed: vale.sh/docs (redirect, followed); docs.vale.sh via curl (proxy 403; WebFetch used instead); proxy.golang.org (robots); repos.ecosyste.ms (client error); releases page 5 (rate limited); github.com grafana/writers-toolkit tree (robots); sources.debian.org GitLab doc (JS challenge).
