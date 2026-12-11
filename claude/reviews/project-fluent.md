Snapshot as of 2026-11-26. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#7e5c4696-5c72

# Review: Project Fluent

Project Fluent (Mozilla; Fluent Syntax 1.0, FTL files, fluent.js / fluent-rs / python-fluent) · as of 2026-11-26 · reviewer: Claude · depth: Light · tool type: Adjacent: software localization · basis: desk research; hands-on: no; Amos's notes: no · 25 sources opened (2 added in verification) · evidence tier: B (spec, code and Mozilla docs; little independent evidence)

**Expected idea:** Terms as named values with grammatical variants, referenced everywhere · **Held?** partly (values and grammatical variants held; nothing binds a term to presentation) · **Matches queue description?** yes

## 1. What's different here

1. **Asymmetric localization: each locale adds its own grammar to a shared term.** A term (`-brand-name = Firefox`) is a private value that only other messages can reference; code can't fetch it. Each locale may add attributes the source lacks (`.gender = masculine`, animacy, starts-with-vowel) and turn the value into a select expression with case variants. The *calling message in that locale* picks the variant (`{ -brand-name(case: "genitive") }`) or selects on the attribute. English never declares case (project says: Hacks 1.0 post, "keeps the source language as simple as it can be"; Guide: Terms, "The runtime cannot retrieve terms directly," term attributes "can only be used as selectors"), and compare-locales does not flag locale-only attributes as obsolete (project says: localizer docs, brand names page). **New**, proposed card: *Locale-owned grammatical facets on shared terms*.
2. **Staleness carried by identity: a new ID when meaning changes.** FTL has no fuzzy or stale flag. Mozilla's rule is to give a message a new ID when its meaning changes, or when attributes are added or removed. The changed string then shows up as missing in every locale; typo fixes keep the ID (project says: Firefox Fluent guidelines). **New**, proposed card: *Re-key on meaning change*. It contrasts with Oppia's per-segment `needs_update` flag, and shares P-18's split between semantic and cosmetic edits (CourseMapper's semantic edits reopen review), but applies it through identity rather than a revision binding.
3. **Term values with grammatical variants, referenced everywhere.** **Extends P-06.** Flare variables add alternates per build target; Fluent adds variants per grammatical context, chosen at the point of use.
4. **Instructive failure: presentation stays with the host.** No mechanism binds a term to formatting. Markup in translations is sanitized text-level HTML that only the DOM overlay layer interprets. MF2 markup is likewise "not interpreted" by the formatter. **Confirms P-06's limit**, now across a second field. Mozilla also constrains its own brand terms: they are kept in English, undeclined, with sentences adapted around them; the current `brand.ftl` header says Firefox "cannot be: Declined to adapt to grammatical case" (section 8).

*If Fluent disappeared, the lost idea would be asymmetric localization:* the source stays simple, and each language adds only the grammar it needs.

## 2. Snapshot

Fluent is Mozilla's localization system: a file syntax (FTL), a spec frozen at 1.0 in April 2019, and runtimes in JavaScript, Rust and Python. It drives Firefox's UI and Mozilla sites such as Common Voice, translated through Pontoon. It sits below authoring tools as a message-resolution layer, not something designers open.

## 3. Baseline check

No baseline exists for the adjacent-field type. Against the Adjacent fields map expectation:

| Expectation (map row) | Present / partial / missing | Note |
|---|---|---|
| Terms: named values with grammatical variants, referenced everywhere | Present | Private terms, parameterized, attributes as private selectors |
| Segment-level staleness flags | Missing | Staleness is handled by changing the ID |

Usually-missing item checked: "term values bound to presentation" is **still missing**. Lens applied: only terms, their data model, identity and staleness were reviewed; runtime APIs, Pontoon features and bidi handling were skipped.

## 4. Facts

- **Maturity:** syntax 1.0 released 17 Apr 2019. Library releases: @fluent/bundle 0.19.1 (2 Apr 2025); crate fluent-bundle 0.16.0 (22 May 2025), about 26M total downloads, 9.7M recent. python-fluent release dates unverified (PyPI blocked). The repo wiki labels its roadmap "Outdated."
- **Source format:** plain-text FTL, Apache-2.0 spec with an EBNF grammar; the AST is published in `@fluent/syntax`.

## 5. Data model

```
Resource { body: Entry[] }                                   -- documented (EBNF); from code (ast.ts)
Entry = Message | Term | Comment | GroupComment | ResourceComment | Junk
Message { id: Identifier, value: Pattern | null,             -- value optional (attribute-only allowed)
          attributes: Attribute[], comment: Comment | null }  -- from code
Term    { id: Identifier (written "-id"), value: Pattern,     -- value REQUIRED
          attributes: Attribute[], comment: Comment | null }  -- from code; EBNF
Attribute { id: Identifier, value: Pattern }                  -- on terms: private, selector-only (documented)
Pattern { elements: (TextElement | Placeable)[] }             -- TextElement{value:string}; markup is just text
Placeable { expression: InlineExpression | SelectExpression | Placeable }
SelectExpression { selector: InlineExpression, variants: Variant[] }  -- exactly one default (*) required
Variant { key: Identifier | NumberLiteral, value: Pattern, default: bool }  -- keys: literals or CLDR plural categories
InlineExpression = StringLiteral | NumberLiteral | VariableReference{id}
                 | MessageReference{id, attribute?}
                 | TermReference{id, attribute?, arguments?: CallArguments}
                 | FunctionReference{id, arguments}           -- NUMBER(), DATETIME(), custom
CallArguments { positional: InlineExpression[], named: NamedArgument[] }
NamedArgument { name: Identifier, value: StringLiteral | NumberLiteral }  -- only literals: "case: 'genitive'"
Comment/GroupComment/ResourceComment { content: string }      -- #, ##, ###; # binds to the next entry
```

- **Identity is the string ID, per file and per locale.** A message or term has no ID other than its name. Renaming it breaks every translation, which is exactly how Mozilla signals a meaning change.
- **Term parameters are literals passed by the calling message**, never app data. So variant choice is a grammatical decision made inside each translation, not by authors or code.
- **No presentation slot.** A term's value is a Pattern of text and placeables. Any `<em>` is literal text that the DOM overlay sanitizes and renders, and outside the DOM nothing interprets it (Claude's inference from the overlay docs and AST).
- **No provenance or revision fields.** A comment is the only metadata. Translator context, staleness and who translated what live in Pontoon or VCS, not in the format.
- **Variants are per locale, not per audience or edition.** There is no build-target or condition concept (contrast Flare, P-08).

## 6. How it works

- **Authoring model:** developers write en-US FTL; localizers write each locale's FTL in Pontoon. Complex selectors need Pontoon's "Advanced FTL mode," and some plural changes can't be made through its standard UI (Mozilla L10n blog, May 2020).
- **Design context:** none beyond comments. Firefox guidelines say a message with variables "should always" have a comment explaining each variable, with `# Variables:` as the suggested format.
- **QA:** compare-locales lints missing or obsolete strings and term use; DOM overlays sanitize markup.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Term or message references resolve at runtime; a term change appears everywhere at once |
| Updating a delivered course | n/a (runtime fallback to en-US for missing strings) |
| Localization and variants | One FTL file per locale; asymmetric grammar; CLDR plurals |
| Identity of items and records | String IDs; a new ID on meaning change |
| How AI writes reach content | n/a |
| How review or sign-off binds | Outside the format (Pontoon approval) |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Who carries grammar: source author ↔ each locale | Each locale | English authors never model case; languages add only what they need | Translators must learn selectors and term parameters; tooling has to expose them | Hacks 1.0 post; L10n blog 2020 |
| Term inflection: free ↔ constrained | Brand terms constrained (English, undeclined; attributes allowed) | Brand consistency, safe rebranding | Awkward sentences in case-heavy languages | Localizer docs; bug 1654528 |
| Staleness: flag ↔ re-key | Re-key | Simple format; no stale state to manage | Developers must judge "meaning"; a missed re-key ships stale translations silently | Firefox guidelines |
| Presentation: in the value ↔ in the host | Host | Safe, sanitized output; no styling in translations | Formatting a term everywhere needs host code around each reference | DOM overlays docs |

## 8. Reversals and removals

- **Tags replaced by term attributes** (Syntax 0.5, 31 Jan 2018): the spec changelog reads "Removed tags. (#67)"; the python fluent 0.6.0 release note adds "use attribute[s] defined on terms instead." Grammatical facts moved from message labels onto the term itself. *Lesson (Claude's read):* grammatical metadata belongs on the term record, not on each use.
- **Variant lists deprecated (Syntax 0.8, 13 Dec 2018; announced on Discourse 27 Dec 2018) and removed (Syntax 0.9, 26 Mar 2019; spec changelog: "Remove `VariantLists`. (#204)") for parameterized terms.** Reason: variant lists were "underspecified." Named parameters allow nesting, several selectors and self-documenting names. *Lesson:* term variants should be keyed by named dimensions (case, capitalization), not a flat list.
- **Sections dropped** (Syntax 0.5, 31 Jan 2018; spec changelog: "Removed sections and introduced group and resource comments. (#58)"). Parsers kept reading 0.4 sections for compatibility.
- **Brand-name declension: change noted, not a confirmed reversal.** The April 2019 1.0 announcement used Polish declined forms of `-sync-brand-name` as a syntax demo; it doesn't say this was Mozilla brand policy. Bug 1654528 (fixed for Firefox 80, last updated 23 Jul 2020) updated brand comments that pointed to a deleted styleguide page and "still prohibit declensions"; the new wording isn't shown on the bug, and its direction is ambiguous. Today both sources prohibit declension: localizer docs (undated) say brand names "need to be kept in English, and sentences adapted as needed to fit the undeclined name," while allowing gender-type attributes, and the `brand.ftl` header says Firefox "cannot be: Declined to adapt to grammatical case." *Lesson (Claude's read):* even the system built for inflection limits it for proper names. This bears directly on "All of Us." The policy is firm; the claim that it changed is not.
- **MF2:** Unicode MessageFormat 2.0 became Stable in CLDR 47 (13 Mar 2025). Mozilla (L10n blog, 18 Jan 2024) says MF2 corresponds to a single Fluent message pattern, not FTL files. Mozilla is refactoring Pontoon around MF2's data model. It does not call MF2 Fluent's successor and announces no Firefox migration.

## 9. Against Amos's problem list

Nothing notable on 1a–10, beyond the term mechanism itself (Amos's "terms as values" and "localization built in").

## 10. Distribution and standing

Distribution is Mozilla's own products (a profession standard inside Mozilla) plus Rust and JS ecosystem use (crate downloads); the standards effort has moved to MF2.

## 11. What users say

None gathered (Light).

## 12. Implications for SuperStructure (all Claude's leans)

**What the mechanism would look like in an ID tool.** A term record (sketch):

```
Term { id: stable UUID, key: "all-of-us", kind: program-name | glossary | brand,
  source: { locale: en, value: "All of Us", attributes: {} },
  policy: { translatable: false, inflectable: false },        -- Mozilla's brand rule as data
  presentation: { role: "program-name" } → style rule (italic) applied by the renderer
                 around every resolved reference; plain-text fallback for alt text, aria, titles,
  locales: { pl: { value: select(case){nom…, *gen…}, attributes: {gender: masc},
                   provenance: human|machine, basedOnSourceRev: r12 } },
  note: translator comment }
```

The presentation rule attaches to the term (or its kind), not to its text, so translators can't drop it.

**Costs:**
- Translator tooling: Pontoon still sends power users to raw FTL.
- An authoring UI for variants that English-centric authors never need. Fluent's answer is to hide it from them and keep it in the locale layer.
- A renderer that knows each output context (HTML, alt text, PDF, SCORM titles) and how the rule degrades in each.
- A meaning-change judgment, if staleness is keyed on identity.

- **Pattern cards:** new P-51 *Locale-owned grammatical facets on shared terms* and P-52 *Re-key on meaning change*; reversals R-23 and R-24; extends P-06.
- **Pitfalls:** keeping formatting in term text (in Fluent only the DOM overlay interprets markup; other hosts would show or strip literal tags, and translators can drop them); staleness that depends on someone remembering to re-key.
- **Feature scope candidates:**
  - Term records with locale-owned grammatical variants and attributes · Later, designed for in v1 · Fluent shows authors never need to see case.
  - Term policy flags (translatable, inflectable) · v1 · the "All of Us" case looks like a brand name.
- **ADR candidates:**
  - Typed term and glossary records gain `kind`, `policy` and per-locale `attributes` and `variants` keyed by named dimensions · Armature · Fluent's 0.8 reversal.
  - Term records include a presentation rule, with a role resolved by the renderer and plain-text fallbacks · Armature · Fluent and MF2 both leave this to the host.
  - Translation segment provenance should record the source revision, not rely on re-keying · Tool · Fluent's re-key rule fails silently when missed.
- **Open questions:** evidence for "Which feature best shows describe, don't hand-build" and for the Variant records layer question. Variant records should not use Fluent's per-locale-file model for audiences, since Fluent has no editions.

## 13. Gaps

- No hands-on use.
- Whether Mozilla's brand policy ever allowed declension (the 2019 demo vs. the 2020 comment update) is undocumented.
- Whether a term containing `<em>` renders through fluent-dom wasn't tested (inferred).
- PyPI release dates for python-fluent are unverified.
- The current Firefox string count wasn't found (3,000+ in Apr 2019; DTD migration completed per bug 1786543, about 2022).
- Whether MF2 lacks message or term references wasn't confirmed on an opened page.
- How Pontoon shows a re-keyed string to translators (any link to the old translation) is unknown.

## 14. Sources

All accessed 2026-11-26.
- [Fluent Syntax Guide](https://projectfluent.org/fluent/guide/)
- [Guide: Terms](https://projectfluent.org/fluent/guide/terms.html)
- [Guide: Selectors](https://projectfluent.org/fluent/guide/selectors.html)
- [spec/fluent.ebnf](https://raw.githubusercontent.com/projectfluent/fluent/master/spec/fluent.ebnf)
- [@fluent/syntax ast.ts](https://raw.githubusercontent.com/projectfluent/fluent.js/main/fluent-syntax/src/ast.ts)
- [DOM Overlays](https://projectfluent.org/dom-l10n-documentation/dom-overlays.html)
- [Guidelines for Working with Fluent Files (Firefox)](https://firefox-source-docs.mozilla.org/l10n/fluent/review.html)
- [Fluent for Firefox Developers](https://firefox-source-docs.mozilla.org/l10n/fluent/tutorial.html)
- [Brand names (Mozilla localizer docs)](https://mozilla-l10n.github.io/localizer-documentation/tools/fluent/brand_names.html)
- [Bug 1654528: Update comments for branding in Firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=1654528)
- [Bug 1501881: Migrate startup path from DTD to Fluent](https://bugzilla.mozilla.org/show_bug.cgi?id=1501881)
- [Fluent releases (ecosyste.ms)](https://science.ecosyste.ms/projects/63078/releases)
- [Fluent Syntax 0.8 (Mozilla Discourse, Dec 2018)](https://discourse.mozilla.org/t/fluent-syntax-0-8/34604)
- [Fluent 1.0 (Mozilla Hacks, Apr 2019)](https://hacks.mozilla.org/2019/04/fluent-1-0-a-localization-system-for-natural-sounding-translations/)
- [Migrate to Fluent (Axel Hecht, May 2019)](https://blog.mozilla.org/axel/2019/05/02/migrate-to-fluent/)
- [How to unleash the full power of Fluent as a localizer (May 2020)](https://blog.mozilla.org/l10n/2020/05/26/how-to-unleash-the-full-power-of-fluent-as-a-localizer/)
- [Advancing Mozilla's mission through localization standards (Jan 2024)](https://blog.mozilla.org/l10n/2024/01/18/advancing-mozillas-mission-through-our-work-on-localization-standards/)
- [Fluent and Standards (wiki)](https://github.com/projectfluent/fluent/wiki/Fluent-and-Standards)
- [Solving the world's (localization) problems (FOSDEM 2025)](https://fosdem.org/schedule/event/fosdem-2025-5561-solving-the-world-s-localization-problems)
- [MF2 markup reference](https://messageformat.unicode.org/docs/reference/markup)
- [Unicode CLDR 47: MessageFormat 2.0 Stable (Mar 2025)](https://blog.unicode.org/2025/03/unicode-cldr-47-release-messageformat-2.html)
- [npm: @fluent/bundle](https://registry.npmjs.org/@fluent/bundle)
- [crates.io: fluent-bundle](https://crates.io/api/v1/crates/fluent-bundle)
- [Fluent spec CHANGELOG](https://raw.githubusercontent.com/projectfluent/fluent/master/spec/CHANGELOG.md) (added in verification)
- [brand.ftl, Firefox for Android beta (Searchfox)](https://searchfox.org/firefox-main/source/mobile/android/branding/beta/locales/en-US/brand.ftl) (added in verification)

Failed: root-level fluent CHANGELOG.md (github.com blob and raw; client errors; the changelog lives at `spec/CHANGELOG.md`); PyPI fluent.syntax JSON (robots).
