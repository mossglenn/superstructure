Snapshot as of 2026-12-09. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#37004f8d-af77

# Review: Grafana Writers' Toolkit dictionary

Grafana Writers' Toolkit dictionary and generated Vale rules (Grafana Labs docs team; repo grafana/writers-toolkit, `vale/`) · as of 2026-12-09 · reviewer: Claude · depth: Light · tool type: Adjacent: prose linting (Adjacent fields map, prose-linting row) · basis: desk research plus a read of the source at commit 9e54e39 (8 Dec 2026) and its full git history; hands-on: no; Amos's notes: no · 5 web pages and about 25 repository files opened · evidence tier: B (code, git history and project docs; no independent evidence)

**Expected idea:** Typed term records (stem, part of speech, product flag) that generate the spelling dictionary and lint rules · **Held?** yes, with corrections: records fan out into 9 outputs, but 2 of the 14 fields in use (13 in the prototype plus an ad hoc `elaboration`) feed nothing, and the record has no identity, no locale and no consistency check across its own outputs · **Matches queue description?** yes

## 1. What's different here

1. **One record drives nine generated outputs, each selected by a flag.** Each of the 442 records (`word.new(stem, affixes, po) { ...flags }`) is read by Jsonnet generators that each select records by a flag (from code):
   - all records become the Hunspell `.dic` used by `Grafana.Spelling` (error level);
   - `product` becomes `ProductPossessives`, which flags "Mimir's";
   - `abbreviation` plus `established_abbreviation` become the exception list in `Acronyms` ("spell out on first use");
   - `product` plus one vendor flag (`Amazon`, `Google`, `Apache` or `Palantir`) becomes four "use the full name in the first instance" rules;
   - `product`, `abbreviation` and capitalized `elaboration` become exceptions in `Headings`;
   - `swaps` becomes the `WordList` substitution rule, which carries a replace fix.

   So one record can be checked in up to five ways. **Extends P-62** with the full field-to-rule map. P-62's text lists `description` among the record's fields in a sentence about what the record feeds. That is accurate as a field list, but `description` is not a rule input: no generator reads `description` or `Azure` (from code). This clarifies P-62 rather than correcting an error in it.
2. **Rejected variants moved from the rule onto the record.** Until 8 Aug 2024, `WordList.yml` was a hand-written substitution rule with about 105 swaps. Commit #806 replaced it with a generator that folds each record's `swaps` map (observed regex → preferred form) into the rule. It kept only 13 static swaps for phrases that have no dictionary word ("in order to" → "to") (from code; git history). 81 records now carry swaps. This is the shipped shape of the digest's ADR candidate "Term records carry rejected variants and a match policy" (from the Vale review). The match policy is still regex text inside the key. **Extends P-62** (R-150).
3. **Inflection is a source-language morphology flag, not a variant.** `affixes` is a string of Hunspell flag letters (for example `S` plural, `D` past, `G` gerund, `M` possessive, `d`/`u`/`m`/`p` prefixes). The 51-line `.aff` file expands those letters into the accepted forms. Grammar sits on the record as English rules applied by the spell-checker. That is the opposite of Fluent, where each locale owns its grammar (P-51). It is also only an acceptance test: no rule or output produces the inflected forms. **Extends P-51** (contrast) and **confirms P-06's limits**.
4. **Instructive failure: one record's checks can contradict each other.** `Mimir`, `Phlare` and `Firehose` carry both the `M` (possessive) affix and `product: true`. The spell-checker therefore accepts "Mimir's" while `ProductPossessives` flags it (from code). Nothing checks a record against itself. Other limits are maintenance problems: one boolean per vendor (`Azure` added Jan 2025 with no reader), and docs that lag the code (the field table lists 10 fields and omits `swaps`, `elaboration`, `Google` and `Azure`). The generated rules don't say which record produced a finding. **Extends P-62 limits.**

*If this disappeared, the lost idea would be the field-to-rule map: a typed term record whose classification flags select which generated checks apply to it.*

## 2. Snapshot

The Writers' Toolkit is Grafana Labs' public style guide plus tooling. Its `vale/` folder holds the Jsonnet dictionary, the generators, and a Vale style that extends Google's. The style runs in CI for grafana/grafana, grafana/website, grafana/beyla and others, through a container image and a reusable workflow.

## 3. Baseline check

There is no prose-linting baseline. Against the Adjacent fields map row (rules as data, run while authoring and in CI; P-62):

| Expectation | Present / partial / missing | Note |
|---|---|---|
| Typed term records generate rules | Present | 9 outputs from 14 fields in use (13 prototype fields plus `elaboration`), 8 of them generated rules |
| Rules run in CI | Present | Reusable `docs-ci.yml` runs `grafana/vale:latest` via vale-action |
| Fix travels with the rule | Partial | Only `WordList` (substitution `replace`) carries an action |
| Stable term IDs; where-used | Missing | The stem plus part of speech is the key (14 stems have two records) |
| Locale variants | Missing | en_US only |

Lens applied: only the dictionary, its generators, its tests and how the rules are distributed were reviewed. The rest of the style (79 rule files in all, so about 70 other rules) was skipped.

## 4. Facts

- **Maturity:** a public Vale config since 8 Aug 2023. The dictionary has 442 records and 123 commits by 31 authors; the platform maintainer wrote 49 and writers most of the rest (Claude's inference from commit subjects). 28 commits since Dec 2025, the latest on 30 Nov 2026. Vale package tags: `vale/v0.0.1` (30 Jan 2024) and `vale/v1.0.0` (11 Mar 2026).
- **Record mix (from code):** 379 nouns, 33 verbs, 28 adjectives, 2 prepositions. Flags set: 136 `product`, 101 `abbreviation`, 72 `established_abbreviation`, 84 `elaboration`, 132 `description`, 81 `swaps`.
- **Source format:** Jsonnet (Apache-2.0 repo), split into 26 files by first letter. The generated YAML and `.dic` are committed.

## 5. Data model

```
word.jsonnet                                                   -- from code
  _prototype { word: '', affixes: [], po: '', description: null,
               abbreviation: false, established_abbreviation: false,
               product: false, Amazon|Apache|Google|Azure|Palantir: false,
               swaps: {} }
  new(word, affixes, po) :: _prototype { word, affixes, po }     -- 3 required, positional
Record (as written)  word.new('Mimir', 'M', 'noun') { product: true }
  + elaboration: string   -- used by Headings; not in prototype or docs (from code)
  swaps: { <regex observed>: '<preferred>|<alt>' }               -- merged by '+', later keys win
dictionary.libsonnet  words = a.jsonnet + … + z.jsonnet        -- flat array, no IDs
en_US-grafana.aff     PFX d,u,m,p; SFX A,D,G,M,N,R,S…          -- 51 lines, hand-kept
Generators (each `defs` filter → Vale rule YAML)                 -- from code
  en_US-grafana.jsonnet  all          → "<word>/<affixes> po:<po>" (.dic)
  ProductPossessives     product      → existence tokens word+"'s"      (warning)
  Acronyms               abbrev∧established → conditional exceptions (suggestion)
  Amazon|Google|Apache|PalantirProductNames  product∧vendor
                                      → conditional first:'\b(X)\b' second:'Vendor (X)'
  Headings               product, Amazon+word, abbrev, capitalized elaboration
                                      → capitalization exceptions (+61 static)
  WordList               swaps        → substitution, action replace (+13 static)
  (no reader)            description, Azure, po (written to .dic only)
Tests: fixtures/Grafana/<Rule>/{testvalid,testinvalid}.{md,golden}, filter.expr
  (33 rules; regenerated by `make fixtures/Grafana`; no CI job found)
```

- **Identity is the stem string.** A rename regenerates every rule. Nothing records that "Agent" became "Alloy", and nothing lists which docs use a term.
- **Classification is a set of booleans.** Each new vendor needs a field, a generator file and a fixture: Palantir took all three on 24 Mar 2026.
- **Presentation is bound only as casing:** heading exceptions and exact-case swaps. There is no style or formatting slot (P-06 limit holds).
- **Inflection is an English morphology code.** Authors pick letters from a table, and the forms it implies are not checked against the flags.

## 6. How it works

- **Authoring:** writers edit one line in a letter file and open a PR. Anyone unsure can raise a "Grafana.Spelling: WORD" issue that a maintainer handles. The Spelling finding message links to that issue route.
- **Build:** a Makefile runs Jsonnet then Prettier. A `/regenerate-dictionaries` PR comment from a user with write access (workflow since 13 Feb 2024) rebuilds and commits the generated files. No check was found that they match the sources.
- **Distribution:** three channels.
  - `grafana/vale:latest`, rebuilt on every push to main and deliberately unpinned. This is how consumers get updates.
  - A manually released `Grafana.zip` Vale package.
  - Clone plus `vale sync`, per the Lint prose page.
- **Review context:** the generated rules reference page doesn't say which rules come from the dictionary. Findings from `ProductPossessives` or the vendor rules don't name the record that caused them.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Record edit → regenerate → new image on merge; all consumers get it at once |
| Localization and variants | None (en_US) |
| Identity of items and records | Stem string, disambiguated by part of speech |
| How review binds | PR review of the Jsonnet line; the generated diff is committed alongside |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Term classification: booleans ↔ typed kind/owner | Booleans per vendor | One-line edits; readable filters | Field sprawl; `Azure` unread; docs lag | `word.jsonnet` history |
| Rejected variants: on the rule ↔ on the term | On the term (since Aug 2024), plus a static residue | Variants travel with the term | Regex in keys; silent key collisions on merge | `WordList.jsonnet` |
| Generated artifacts: committed ↔ built | Committed, regenerated on command | Consumers need no Jsonnet | Drift possible between source and output | `dictionaries.yml` |
| Update: pinned ↔ latest | Latest image | Instant propagation | No consumer can hold a dictionary version | `docs-ci.yml` |

## 8. Reversals and removals

- **R-149: flat word list replaced by typed records (12 Apr 2024, #614).** The Aug 2023 dictionary was a 29-line Hunspell word list (`API/S po:noun`), 138 lines by Apr 2024. #614 deleted it for `dictionary.jsonnet` records, in the same commit that added the first generated rule, ProductPossessives. Stated purpose (commit title): "Add Vale rule for avoiding product possessives". *Lesson (Claude's read):* the record became typed when a second consumer needed a classification the spell-checker didn't.
- **R-150: hand-written substitution rule replaced by per-term swaps (8 Aug 2024, #806).** Covered in section 1, item 2. The rule's link also moved from Google's word list to Grafana's. No reason is stated (empty commit body).
- **Lineage:** fields grew: a `newWord(word, affixes, po)` constructor with `acronym` and `established_acronym` arrived on 16 Apr 2024 (#618, which also generated the Acronyms exceptions); `description` (25 Apr 2024, #640); Amazon (14 May 2024, #647); `acronym`/`established_acronym` renamed to `abbreviation`/`established_abbreviation` (11 Jun 2024, #719); `elaboration` (21 Jun 2024, #747); Apache (17 Jul 2024, #790); Google (22 Jul 2024, #793); `swaps` and the `_prototype`/`word.new` form (8 Aug 2024, #806); Azure (20 Jan 2025, #978); Palantir (24 Mar 2026, #1335) (from git history). No field was removed; two were renamed.

## 9. Against Amos's problem list

Notable on 9 (term checks regenerate automatically, but QA of the records themselves is manual) and on the "Confirmation bias / Confirmatory bias" row (swaps on the record). Nothing notable on the rest.

## 10. Distribution and standing

Used inside Grafana's own repos through the image and reusable workflow (embedded in other products). The Vale package is public but no outside consumer was found.

## 12. Implications for SuperStructure (all Claude's leans)

**What it would look like in an ID tool.** A term record whose `kind` selects check families:

```
Term { id, value: "All of Us", kind: program-name | product | abbreviation | concept,
       owner?: org-ref, expansion?, established_for?: [audience-ids],
       rejected: [{match, policy}], forms?: per-locale (P-51) }
  program-name → no possessive; full name at first use per lesson; heading-case exception
  abbreviation → expand at first use unless established for this course's audience
  rejected     → substitution with fix "replace with reference to Term {id}"
  every finding carries term id + rule family, so review shows *why*
```

**Costs:**
- A generator per kind, plus fixtures.
- A consistency check on the record itself (the Mimir case).
- First-use scope is the hard part in courseware. Vale's `conditional` is per file, and a course's "first instance" depends on path, ordering and audience.
- "Established" belongs to the audience, not the term.

- **Pattern cards:** extends P-62, P-51 and P-06. No new card.
- **Pitfalls:**
  - one boolean per owner;
  - fields with no reader;
  - flags on one record that contradict each other;
  - findings that don't name their source record;
  - unpinned rule distribution.
- **Feature scope:**
  - Term kind selects generated check families, with findings citing the term ID · v1.
  - A record self-consistency check (forms vs. kind rules) · Later, designed for in v1.
- **ADR candidates:** a term `kind` plus `owner` reference instead of per-owner flags, and `established` scoped to audience · Armature.
- **Open questions:** new evidence for "Should terms be enforced as values, as rules, or both?" (option c is shipped for the rule half; rejected variants live on the record). New evidence for "Who may create shared terms and values?" (any writer by PR, with a maintainer issue route).

## 13. Gaps

- No hands-on use: no generators were run, and no Vale behaviour was tested. Whether Hunspell multi-word stems (24 records such as "AI Observability") ever match in spell-checking is unverified; they work as heading and possessive inputs.
- Whether a CI job runs the fixtures, or checks that generated files are fresh, rests on absence in the workflows.
- Swap-key collisions are inferred from `+` merge semantics, not observed.
- No independent or practitioner evidence was found.
- Outside consumers of the Vale package are unknown.

## 14. Sources

All accessed 2026-12-09.
- [Add words to the Grafana Labs dictionary](https://grafana.com/docs/writers-toolkit/review/lint-prose/dictionary/add-words/) (last reviewed 4 Jun 2024)
- [Grafana Labs' dictionary (word metadata)](https://grafana.com/docs/writers-toolkit/review/lint-prose/dictionary.md)
- [Vale rules reference](https://grafana.com/docs/writers-toolkit/review/lint-prose/rules.md)
- [Lint prose](https://grafana.com/docs/writers-toolkit/review/lint-prose.md)
- [Word list](https://grafana.com/docs/writers-toolkit/write/style-guide/word-list.md)
- [grafana/writers-toolkit repository](https://github.com/grafana/writers-toolkit) (git clone, HEAD 9e54e39, full history): `vale/dictionary/word.jsonnet`, `vale/dictionary/a.jsonnet`, `vale/dictionary/d.jsonnet`, `vale/dictionary/g.jsonnet`, `vale/dictionary.libsonnet`, `vale/ProductPossessives.jsonnet`, `vale/Acronyms.jsonnet`, `vale/AmazonProductNames.jsonnet`, `vale/GoogleProductNames.jsonnet`, `vale/ApacheProjectNames.jsonnet`, `vale/PalantirProductNames.jsonnet`, `vale/Headings.jsonnet`, `vale/WordList.jsonnet`, `vale/Makefile`, `vale/.vale.jsonnet`, `vale/README.md`, `vale/Grafana/styles/config/dictionaries/{Makefile, en_US-grafana.jsonnet, en_US-grafana.aff, en_US-grafana.dic}`, `vale/Grafana/styles/Grafana/{Spelling, WordList, DropDown}.yml`, `vale/fixtures/Grafana/`, `.github/workflows/{dictionaries, image, docs-ci}.yml`, `RELEASE.md`, `.gitignore`, `docs/sources/review/lint-prose/dictionary/*.md`; commits b7b5bbf (8 Aug 2023), 4ea25e4 (13 Feb 2024), ece0a64 (12 Apr 2024), 89e0064 (16 Apr 2024), 66ec3bc (25 Apr 2024), 2c8586b (11 Jun 2024), fee5f05 (21 Jun 2024), 6071d71 (8 Aug 2024), 856d54a (20 Jan 2025), cd525af (24 Mar 2026).

Failed: none. Two searches returned only the pages above; one connection to api.npmjs.org was refused by the proxy during a git command and was not needed.
