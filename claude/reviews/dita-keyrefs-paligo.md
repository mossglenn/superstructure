Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#e464f17f-07c1

# Review: DITA keyrefs and Paligo

DITA keys (OASIS DITA Technical Committee; DITA 1.3 standard and the DITA 2.0 drafts) and Paligo (Paligo AB, a DocBook-based CCMS) · as of 2026-12-01 · Reviewer: Claude · Depth: Light (adjacent field, one mechanism) · Tool type: Adjacent field: structured tech-doc authoring (Paligo also counts toward type 2, CCMS) · Basis: desk research, hands-on no, Amos's notes no · Sources opened: 27 pages (OASIS spec topics, DITA 2.0 drafts, DITA-OT docs, the OASIS mailing list, Paligo docs, API reference and release notes, two practitioner sources) · Evidence tier: B (primary specs and vendor docs; independent evidence on the mechanism is thin)

**Expected idea:** indirect references and profiling resolved per output · **Held?** partly. Per-output resolution held, and is already carded (P-06, P-08). What is new is *who wins*: DITA gives the value to the outermost map, the reverse of Figma modes and CSS. Paligo turns the idea into a variable × variant × language matrix and drops DITA's precedence and scopes. · **Matches queue description?** partly. In Paligo a "fork" is the publication's reference to a topic, not a copy. The copy is a "branch", which can be merged back.

## 1. What's different here

- **The outer map wins (New: P-112).** A DITA key can be defined in several places, but only one definition is effective. Definitions inherited from a parent scope come first. Otherwise the first one found in a breadth-first walk of the submaps wins, so the shallowest map wins. The spec says this exists so that "higher-level map authors [can] override keys defined in referenced submaps" (project says, DITA 1.3 core concepts and the 2.0 key-based addressing chunk). A key scope (`@keyscope`) can't override its parent's definition either. A parent definition beats same-named keys "in all descendant scopes". A child scope's keys show up in the parent only with a prefix (`scope.key`). So whoever assembles the content owns the value, not whoever wrote the component. That is the opposite of Figma modes (P-85), where an object set explicitly keeps its own mode, and of DTCG's resolver, where the later source wins. It also differs from Flare targets (P-08), which have two flat levels: a project value and a target override. *Answer to key question 1:* yes, it is distinct. Precedence follows the composition tree, nearest-to-root first, and works without a separate build-target object.
- **Filtering decides which value is effective (Extends P-08 and P-06).** Processors "SHOULD perform conditional processing before determining the effective key definitions" (project says). So a map can hold `<keydef keys="product" audience="admin">` next to a second definition for learners, and DITAVAL filtering picks the value for each output. The spec's own advice is to put a generic, unconditional definition last, because if every match is filtered out the key goes undefined. DITA 1.3 branch filtering (`<ditavalref>`) can filter one branch twice in the same publication. Each filtered copy then needs a minted name (`dvrResourcePrefix`, `dvrKeyscopePrefix`), because otherwise "there is no way for a processor to distinguish which filtered copy is the intended target" (project says). A variant copy needs its own identity, and DITA builds that identity out of string prefixes.
- **A value that carries phrase markup. The 1.3 limit was the reason for a 2.0 change (Extends P-06; R-100).** *Answer to key question 2:* in DITA 1.3 a keyword key can't carry italics. `<keyword>` allows only text, `<text>`, `<tm>` and two comment elements (1.3 content-model appendix). A Dec 2015 PTC forum answer confirms it: the asker was "trying to insert inline formatting in a <keyword> element, where it is not allowed" (independent). The DITA 2.0 drafts add `<keytext>`, which holds text plus `<ph>`, `<term>`, `<cite>`, `<tm>`, `<keyword>` and others. The langref example even uses `<i>` and `<sup>`, presumably through phrase specializations, though its listed content model omits them (Claude's inference). Paligo's "XML" variable type accepts inline tags, and "XML (translatable)" is described as similar to XML but sendable for translation (vendor says). Both put the formatting *inside the value*, as LiaScript does, and neither has a presentation rule attached to the term, as Flare has.
- **Paligo's variable is a matrix in one record (Extends P-06; counter-evidence to the type-2 Partial line).** A variable set holds variables. Each "variant" is a column of values for one scenario. "Text (translatable)" variables keep a value per language (documented); for "XML (translatable)" per-language values are implied by the type description, not stated, and the translation page says only text (translatable) variables can be exported for translation. The API schemas are named `Variant`, `VariableValue`, `VariableValueTranslation` and `VariableValueTranslationLanguage` (from API reference, schema names only). The variant is chosen per publication run in the publish dialog. This comes closer than any reviewed tool to "one typed record with value, locale variants and character-level styling". What's missing: a presentation *rule*, grammatical variants (P-51) and precedence.
- **Most instructive failure:** DITA identity is the key name alone. Rename a key and every reference silently falls back: to the element's own text, to `@href`, or to nothing. Precedence is invisible in the source. You see who won only after resolution.

*If this mechanism disappeared,* the lost idea is the outer-wins binding: a course that includes a shared module can set that module's terms without editing it.

## 2. Snapshot

DITA keys are the indirection layer of the OASIS DITA standard (1.2 in 2010; scopes and branch filtering in 1.3, 2015; DITA 2.0 is still a draft, with DITA-OT 4.4 supporting grammar drafts of 25 Jan 2026). Paligo is a hosted CCMS built on a "topic-based customization of the DocBook 5.1 XML standard" (vendor says). It imports DITA conkeyrefs as variables.

## 3. Baseline check

Adjacent field. Paligo is checked against type 2 (structured single-source):

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Reuse by reference, with where used | Present | Topics are reused in publications through forks; a "find where topics and publications are reused" view exists (vendor page title) |
| Several outputs from one source | Present | Publish settings are stored and listed in the API |
| Style separate from content | Present | XSLT and CSS (vendor says) |
| Lifecycle or review states; per-item history | Present | Release status runs not released → technical review → translation → release review → released (API) |
| Translation through XLIFF or derived layers | Present | Translation exports and imports in the API; Phrase integration |

**Beyond the baseline:** the variant × language variable matrix with inline-XML values (P-06), and branches that keep reused fragments linked and can be merged back. Lens: adjacent, one mechanism only.

## 4. Facts

- **Maturity:** DITA keys date from 1.2 (2010) and scopes from 1.3 (2015), and both are implemented in DITA-OT, oXygen, FrameMaker and Arbortext. Paligo has published release notes since 2022. Its API has managed variable sets fully since Jul 2022 (vendor release notes).
- **Source format and openness:** DITA is open XML. Paligo stores DocBook XML, and the API returns a document's XML `content`. Paligo says customers "are not locked into Paligo, thanks to the open DocBook content model" (vendor says). Whether variables and variant columns export in a standard form is unverified.

## 5. Data model

```
DITA (documented, DITA 1.3 / 2.0 drafts)
RootMap ─ key space (one per scope)
├─ keydef/topicref @keys="k1 k2" [@href | @keyref] [@audience @product @platform @props @deliveryTarget]
│    └─ topicmeta: keywords/keyword (1.3: text, tm only) | keytext (2.0: text + ph, term, cite, tm…) | linktext (removed in 2.0) | shortdesc
├─ submap / topicref @keyscope="s"   → child scope; keys addressable from parent only as "s.k"
│    └─ ditavalref (1.3 branch filtering) → dvrResourcePrefix/Suffix, dvrKeyscopePrefix/Suffix
└─ effective definition: parent-scope inherited > first in breadth-first order (shallowest map) > qualified child keys
Topic element @keyref="k" | @conkeyref="k/elementId"
   empty element → text from key (matching topicmeta child, else keyword/keytext, else link text)
   non-empty element → keeps its own content
   undefined key → processed as if no @keyref; @href is the fallback address; processor MAY report an error
   key defined with no href and no topicmeta → resolves, produces nothing (null binding)

Paligo (documented unless marked)
Document {id, uuid, content: DocBook XML, languages[], taxonomies[], release status}   [API]
Publication = DocBook article; Topic = section; Fork = link in the publication structure to a topic or topic branch   [documented, implied by branch page]
Branch = copy with new IDs for non-reused text; reused fragments and media stay shared; merge exists   [documented + release notes]
VariableSet ─ Variable {type: text | text-translatable | image | xml | xml-translatable}
            ─ Variant (one column of values per scenario)
            ─ VariableValue{Text|Image|Translation} ─ TranslationLanguage                 [API schema names only]
Filter attributes on elements (e.g. xinfo:product), set per publish                       [documented]
Variant chosen per variable set in the publish dialog                                     [documented]
```

- **Identity:** DITA keys are names, and from 2.0 `@keys` is typed NMTOKENS, so some 1.x names must change. Nothing renames references when a key is renamed (Claude's inference from the spec, which has no rename concept). Paligo documents have IDs and UUIDs; how variables are referenced from XML (ID or name) is unverified. *Answer to key question 5:* in DITA, yes, a rename breaks references, and it fails silently into fallback text.
- **Variants:** DITA expresses variants as conditional key definitions plus filtering, and as scoped submaps. Paligo uses named variant columns chosen at publish. Language is a separate axis in Paligo and a separate map per language in DITA practice.
- **Undefined vs. empty (key question 4):** DITA tells three states apart: undefined (falls back to inline content or `@href`), defined but empty (resolves to nothing, a deliberate suppression), and defined with text. Paligo's behaviour for an empty language cell is undocumented.
- **Where design context could attach:** a DITA `keydef` can carry any `topicmeta`, including `<data>` and `<shortdesc>`, so a term's definition or rationale could ride on the key (Claude's inference). Paligo has taxonomies on documents. Neither has anything for objectives.
- **Enables / prevents:** outer-wins binding lets a publication customize shared modules without forking them. Name keys and resolve-time precedence prevent any where-used or "effective value from where?" view unless the tool resolves the whole map.

## 6. How it works

- **Localization (key question 3):** the spec covers only `@xml:lang`. Conref'd content keeps the language of its source, and a map's `@xml:lang` doesn't apply to the resources it references (project says). In practice the key-definition map is translated like any file, and key values reach translators "in short chunks outside of the content itself", without their context (Scriptorium podcast, Dec 2017, independent practitioners). Paligo stores per-language values on translatable variables. Since late 2023, translation packages carry notes describing the variables in each unit (vendor release notes). Neither handles inflection, so P-51 remains the only answer to that.
- **Reuse:** Paligo forks are references. A branch copies non-reused text, keeps reused fragments and images linked, and can be merged back. Release notes fix "deleting branches on merge" (Sep 2023) and "missing text fragments after merging" (2025).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | DITA: by reference; the outer map can override a module's key values. Paligo: forks reference; branches copy partly and merge |
| Localization and variants | DITA: conditional keydefs plus DITAVAL, scopes, a map per language. Paligo: variant columns × language cells |
| Identity of items and records | DITA: key names, with scope prefixes and minted prefixes for filtered copies. Paligo: document IDs and UUIDs |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Who owns a value: the component or the composition | DITA: composition (outer wins); Paligo: the publish run | Reused modules adapt without edits | The effective value is invisible until resolved; a local author can't pin a value except with inline content | Spec core concepts |
| Change: one-off ↔ persistent rule | Persistent bindings | Edit once per output | Debugging needs the resolved map | Spec |
| Variants: conditions ↔ named columns | DITA conditions; Paligo columns | DITA composes axes; Paligo is legible | DITA is hard to see (P-08's limit); Paligo can't compose overlapping variants (Claude's inference) | Spec; Paligo docs |
| Presentation: in the value ↔ a rule on the term | Both put it in the value (`keytext`, XML variables) | Character-level styling | Every locale's value repeats the markup; no global restyle | Langref; Paligo types page |

## 8. Reversals and removals

- **R-100: DITA 2.0 moves variable text to `<keytext>`.** Scott Hudson's proposal of 10 Jul 2017 ("Improving variable content in 2.0") said that `keyword` "is not allowed in many content models" and that keydef "doesn't let you define variable content using ph or text elements" (OASIS list). The 2.0 drafts add `<keytext>` with phrase content and remove `<linktext>`. DITA-OT 4.4 resolves text from `<keytext>` in 2.0 maps and from `<keyword>` in 1.x maps, still emits `linktext` for compatibility, and says mixing versions in one publication "is not generally recommended". Claude's read: a term value's content model has to allow the markup its uses need, or authors work around it, and changing it later splits the corpus by version.
- **Smaller 2.0 removals (from the migration notes):** `@mapkeyref`, `@keyref` on `<navref>`, `@copy-to` (moved into `<resourceid>`), `@print` (replaced by `@deliveryTarget`), and `<topicset>` and `<anchor>`. The page has open draft comments dated May 2026, so 2.0 isn't final. No change to precedence or branch filtering was found.
- **Paligo:** the old Contributor Editor was removed (first release of 2024, likely Mar 2024), with nothing on variables. No variable or filter reversal was found in release notes covering 2022–2025.

## 9. Against Amos's problem list

One line: the mechanism bears on 1c (values and filters as persistent rules) and 2 (one source, many outputs). Nothing notable on the rest.

## 10. Distribution and standing

DITA is a profession standard in tech docs, kept going by tooling vendors and DITA-OT. Paligo sells to tech-doc teams.

## 12. Implications for SuperStructure (all Claude's leans)

**What would this mechanism look like in an ID tool?** A course (the "publication") holds a binding table: term ID → value, optionally conditioned on audience, client or locale. Library modules carry default bindings. When a module is included, the course's binding beats the module's, so a client's product name or a regional regulator applies to a reused compliance module without forking it. A module included twice under different settings (for example the same procedure for two product lines) gets a scope, and inside it the scope's bindings apply. Every term use has inline fallback text for attribute contexts.

**What it would cost there:**
- An "effective value, and where it was set" display at every use, because outer-wins is invisible in the source.
- Bindings keyed by term ID, not name, or renames fail silently.
- A resolved preview per output.
- Translator context per value.
- Grammatical variants (P-51), because DITA and Paligo assume a value fits every sentence.
- A choice per kind of value: outer-wins for publisher-owned terms (brand, client, regulator), inner-wins (P-85) for local presentation choices.

DITA's own users needed scopes, prefix-minted identities and a 2.0 content-model fix to get there, so the full mechanism is expert-only. A designer-facing version would show only the binding table and "overridden by course" badges.

- **Pattern cards:** P-112. Extends P-06, P-08, P-85 (contrast) and P-04 (Paligo branches).
- **Pitfalls:** name keys; silent fallback; variant copies distinguished by string prefixes; a value content model too narrow for its uses (R-100).
- **Feature scope:** a course-level term binding table that overrides module defaults, with an effective-value badge · Later, designed for in v1.
- **ADR candidate:** term binding precedence (composition-wins vs. nearest-wins, chosen per term kind) and bindings keyed by term ID · Armature.
- **Open questions:** new evidence for "one layer mechanism for locale/adaptation/edition", "terms as values vs rules vs both", "term locale variants vs per-document localization", and "shared-copy update merge vs replace".

## 13. Gaps

- No hands-on use of Paligo or DITA-OT. Paligo's variable reference syntax in XML, its variant defaults, its empty-language fallback, any where-used view for variables, and what happens on rename are all unverified.
- Paligo API field lists for the variable schemas weren't readable (schema names only). The docs disagree on whether XML (translatable) variables can be exported for translation.
- Whether DITA-OT warns on undefined keys by default was not checked.
- DITA 2.0's final state is unknown, since it is still a draft.
- How Paligo's DITA import treats keyword keydefs, scopes and precedence is undocumented (only conkeyref variable files are covered).

## 14. Sources

Opened 2026-12-01:
- OASIS DITA 1.3: [Core concepts for working with keys](https://docs.oasis-open.org/dita/dita/v1.3/os/part1-base/archSpec/base/keys-core-concepts.html); [Processing keyref for text (csprd01)](https://docs.oasis-open.org/dita/dita/v1.3/csprd01/part1-base/archSpec/base/processing-keyref-for-text.html); [keyword langref](https://docs.oasis-open.org/dita/dita/v1.3/os/part2-tech-content/langRef/base/keyword.html); [Content models, K elements (errata02)](https://docs.oasis-open.org/dita/dita/v1.3/errata02/os/complete/part1-base/contentmodels/cmbasek.html); [Branch filtering: impact on resource and key names](https://docs.oasis-open.org/dita/dita/v1.3/os/part1-base/archSpec/base/branch-filtering-resource-names.html)
- DITA 2.0 drafts: [Key-based addressing (dita-lang.org)](https://dita-lang.org/dita/chunk41686670); [keytext](https://dita-lang.org/dita/langref/base/keytext); [Information about migrating to DITA 2.0](https://dita-lang.org/2.0/dita/non-normative/information-about-migrating-to-dita-2-0); [Translation and localization](https://dita-lang.org/dita/chunk77092499)
- [DITA-OT: DITA 2.0 preview support](https://www.dita-ot.org/dev/reference/dita-v2-0-support)
- [OASIS DITA list, "Improving variable content in 2.0" (S. Hudson, 10 Jul 2017)](https://lists.oasis-open.org/archives/dita/201707/msg00008.html)
- [PTC Community: How do I get keydef to support italics? (Dec 2015)](https://community.ptc.com/t5/Arbortext/How-do-I-get-keydef-to-support-Italics/td-p/232524)
- [Scriptorium: best practices for localizing DITA content (Dec 2017)](https://www.scriptorium.com/?p=17012)
- Paligo docs: [Variables in Paligo](https://docs.paligo.net/en/use-variables.html); [Types of variables](https://docs.paligo.net/en/types-of-variables.html); [Translate variables](https://docs.paligo.net/en/translating-variables.html); [Choose variable sets for publishing](https://docs.paligo.net/en/choose-variable-sets-for-publishing.html); [Variables workflow](https://docs.paligo.net/en/variables-workflow.html); [Import conkeyrefs as variables](https://docs.paligo.net/en/import-conkeyrefs-as-variables.html); [About structured authoring](https://docs.paligo.net/en/about-structured-authoring.html); [Types of content reuse](https://docs.paligo.net/en/types-of-content-reuse.html); [What happens when you create a branch](https://docs.paligo.net/en/what-happens-when-you-create-a-branch-.html); [What's new in Paligo](https://docs.paligo.net/en/what-s-new-in-paligo-.html); [Paligo API reference](https://api.paligo.net/en/index-en.html); [Paligo and DocBook](https://paligo.net/docbook)
- [DocBook list, "Re: [docbook] Paligo?" (Dec 2022)](https://lists.oasis-open.org/archives/docbook/202212/msg00022.html)

Failed fetches: a raw download of api.paligo.net was refused by the proxy (WebFetch read it only in part); the variable-schema field lists were not reached.
