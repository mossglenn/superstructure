Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#51d86fb9-4f2a

# Review: Sanity Portable Text

Portable Text (open spec, Sanity) with Sanity's `reference` type and i18n plugins · as of 2026-11-30 · reviewer: Claude · depth: Light · tool type: adjacent field (headless CMS; nearest type 2) · basis: desk research (spec, Sanity docs, serializer source, editor CHANGELOG); hands-on: no; Amos's notes: no · 24 pages opened (8 searches) · evidence tier: B (primary docs and code; no independent evaluation)

**Expected idea:** Inline references to records, rendered by rules at output (presentation lives with a rule keyed on `_type`, not with each instance). · **Held?** partly. The rule is keyed on type, but there are two carriers with opposite failure modes, locale handling is left to plugins, and span keys aren't stable identity. · **Matches queue description?** yes

## 1. What's different here

1. **Two typed carriers for a record inside text, with opposite failure modes (New, P-98).** An *annotation* is a typed object in the block's `markDefs`, which can hold a `reference`; spans point to it by `_key` and keep the visible text (spec; block-type docs). An *inline object* is a typed child next to spans and has no text of its own. Both render through a component keyed on `_type`, so a term's look is one rule per type, not per instance (React and to-html READMEs). In code they diverge:
   - With no renderer registered, an unknown mark still prints its text with a class. An unknown inline object renders `display:none`, so the term vanishes (`DefaultUnknownType`, to-html 6.0.0).
   - `toPlainText()` skips each inline object, adding at most one space between the spans on either side (toolkit 6.1.1, from code), and GROQ `pt::text()` "only works on text spans in the root children" (GROQ doc, 12 Aug 2026; inline objects aren't mentioned). Search snippets and alt or aria strings built this way lose the term.
   - An annotation's text is a copy, so renaming the target changes the link but not the words.

   The choice is value-in-record (invisible to plain-text tools) versus a copy in the text (drifts). For a term system this is the central decision, and P-06 doesn't name it. Contentful has the same split as two fixed node types (`entry-hyperlink` keeps link text; `embedded-entry-inline` holds only the reference), so the two carriers aren't Sanity-specific; Sanity makes both typed and user-defined (Contentful docs).
2. **Referential integrity is set per reference field (Extends P-50, P-06 limits).** A reference is `{_type:"reference", _ref:<document ID>}`, so renaming the target breaks nothing. A strong reference (the default) blocks deleting the target, and blocks publishing while the target is unpublished. `weak: true` allows deletion, and a missing target dereferences to `null` (reference-type doc, 13 Oct 2026). Drafts that point at unpublished documents get `_weak: true` plus `_strengthenOnPublish`, so the reference can be made strong at publish (Sanity blog, 16 Dec 2021). Where-used comes from GROQ `references(id)`, which "recursively checks" the document (whether it reaches `markDefs` is not stated). This addresses P-06's limits on renames and where-used. What it lacks is P-50's retire state: strong only blocks, and weak fails silently.
3. **Keys address things for collaboration; they aren't identity (Extends P-52; R-83).** A `_key` is "immutable throughout the lifetime of the object" (form-paths doc, 23 Nov 2026) but unique only among siblings (the form-paths doc doesn't state the scope; the editor CHANGELOG treats duplicates per sibling group). The editor merges same-mark spans, splits spans when a mark is toggled, and renames colliding keys when blocks merge (editor CHANGELOG 8.0.2–8.2.16, Aug–Nov 2026). A Sep 2026 fix keeps annotation keys through pastes "so anything tracking the annotation (comments, decorations) keeps following it" (8.1.1). Sanity's own inline comments skip span keys: an anchor is a block `_key` plus character offsets with a `contentSnapshot`, and it falls back to a field-level comment if the words are deleted (anchor-comments docs, 17 Nov 2026). Separately, Sanity reversed a plugin that stored the language code in `_key` (section 8).

**Most instructive failure:** localizing a referenced term. Document-level i18n duplicates each document per language, linked by a `translation.metadata` record (plugin README 6.2.26). The copied body still points at the source-language term until references are patched, which a third-party connector does (General Translation docs; Sanity's own behaviour unverified). Field-level i18n keeps the languages in one record but "requires you to publish content in all languages simultaneously" (localization doc, 25 Nov 2026). Locale handling for a term isn't in the format.

## 2. Snapshot
Portable Text is Sanity's JSON rich-text format (typed blocks, spans, marks, inline objects), rendered by serializers in about eight languages. It underlies Sanity's hosted Content Lake and Studio; the editor also works standalone.

## 3. Baseline check (adjacent; scored against the type-2 items it touches)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Reuse by reference, with where-used | Present | `reference` plus GROQ `references()` |
| Style kept separate from content | Present | Serializer per `_type`, style and mark |
| Translation via XLIFF or layers | Partial | Plugins only; nothing in the spec |
| Partial item: term values bound to presentation | Partial, closer | See section 5 |

Lens applied: mechanism plus data model only. Studio, hosting and pricing are skipped.

## 4. Facts
- **Maturity:** spec "v0.0.1, WORKING DRAFT" with no changelog; @portabletext/editor has 580 versions since Jun 2024 (8.2.17, 26 Nov 2026); to-html 6.0.0, toolkit 6.1.1 (npm). Open JSON; MIT libraries.
- **Contrast:** Contentful Rich Text has fixed `embedded-entry-inline` and `entry-hyperlink` nodes pointing to a `Link {linkType: Entry, id}`, and bans custom nodes and marks ("Custom node types and marks are not allowed"). It has both carriers (the hyperlink keeps its text; the inline embed holds only the reference), but no user-defined annotation that could carry design context.

## 5. Data model

```
Portable Text value = Array<Block | BlockObject>                          [from spec]
Block {_type:"block", _key, style, listItem?, level?,
       markDefs: [{_key, _type, ...fields}],          // annotations      [from spec; Sanity block docs]
       children: [Span | InlineObject]}
  Span {_type:"span", _key, text, marks: [decoratorName | markDefKey]}    [from spec]
  InlineObject {_type:<custom>, _key, ...fields}  (no text)               [Sanity block docs; toolkit code]
Reference {_type:"reference", _ref:<doc _id>, _weak?, _strengthenOnPublish?{type, weak}}  [documented]
Key rule: unique among siblings; immutable per object; editor re-keys collisions  [documented; CHANGELOG]
Container block objects declare a text sub-schema (allowed styles/decorators) [@portabletext/schema README]
i18n (plugins):
  document-level: doc{language} ×N ← translation.metadata{translations:[{_key, language, value:ref}]}  [plugin README; item shape partly inferred]
  field-level: field: [{_key(random), language, value}]   (v5; was _key=language) [Sanity changelog]
Comment anchor {type:"portable-text", start/end: {block _key, offset}, contentSnapshot}  [documented]
Rendering: components.types[_type] | marks[_type] | block[style]; unknown* fallbacks  [README; code]
```

- **A term in an ID tool would look like this (Claude's inference):** an inline `{_type:"termRef", term: ref→term}`. The `term` document holds `value` as one-line Portable Text, so subscript or italics fit inside the value, plus a field-level locale array. Output resolves it with `children[]{..., _type=="termRef" => {"t": term->{...}}}` and renders it through one component. This puts value, styling inside the value and locale variants in one typed record, which is closer to the type-2 Partial item than any reviewed tool. But the presentation rule stays as front-end code, not a record field designers can edit, and the composition is undocumented.
- **Design-context hook:** `markDefs` entries are user-defined objects, so a text run could carry an objective ID, rationale reference or status (documented generality; no such example found).
- **Prevents:** span `_key`s as anchors for translation or review; inline terms in plain-text output without custom code.

## 6. How it works (mechanisms)

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Live at query time by reference; annotation text is a copy |
| Identity of items and records | Document `_id`; `_key` among siblings; spans churn |
| How review binds | Comments anchor to block key, offsets and snapshot; no revision binding found |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Term in text: copy ↔ reference | Both (annotation, inline object) | Choice per type | Copies drift; references vanish | to-html, toolkit code |
| Presentation: data ↔ code | Code per type | One rule across outputs | Designers need developers | READMEs |
| Locale: document ↔ field | Both, via plugins | Fits the schema | Duplicated bodies and references, or publishing in lockstep | Localization doc |

## 8. Reversals and removals
- **Language moved out of `_key` (sanity-plugin-internationalized-array v5.0.0, 11 Mar 2026).** v4 used the language code as the item's `_key`; v5 uses a random key plus a `language` field, with a migration guide. Sanity's stated reason: `_key` tracks identity, diffing and reordering, and semantic keys broke reordering, Portable Text operations and copy-paste between documents, where keys collided (Sanity changelog). Lesson (Claude's read): identity keys should be opaque, with meaning held in fields. This is the opposite of Docassemble's move to text-keyed translations (R-47).
- Also checked: the editor CHANGELOG (to 8.2.17) and npm histories. They show many key-handling fixes in 2026 and no removed features. The 2022 replacement of block-content-to-react was a rename.

## 9. Against Amos's problem list
Problem 2: one open JSON format for rich text with typed records inside it. Nothing notable on the rest. Core idea: terms as values come close; styles as rules are developer-owned; localization is left to plugins.

## 10. Distribution and standing
Bundled with Sanity, plus an open spec and community serializers. Adoption outside Sanity isn't measured.

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** P-98; extends P-06, P-50, P-52; confirms P-07.
- **What it would cost in an ID tool:** a renderer per term type for every output (SCORM HTML, LMS pages, PDF, captions), a plain-text fallback for every attribute context, a choice of locale strategy, and developer-owned style rules unless rules become records. Feature scope and ADRs: see FOR MAIN SESSION.

## 13. Gaps
No hands-on use. Not verified: whether `references()` reaches `markDefs`; whether Sanity's own translation tools patch inline references; how the React serializer handles unknown inline objects; and whether anyone ships term records with nested Portable Text (inferred). No independent evaluation was found.

## 14. Sources
All accessed 2026-11-30.
- [Portable Text spec README (raw)](https://raw.githubusercontent.com/portabletext/portabletext/master/README.md); [portabletext.org](https://www.portabletext.org)
- [Sanity: Presenting Portable Text](https://www.sanity.io/docs/presenting-block-text)
- [Sanity: Block type](https://www.sanity.io/docs/block-type); [Reference type](https://www.sanity.io/docs/reference-type); [How form paths work](https://www.sanity.io/docs/studio/how-form-paths-work); [GROQ functions](https://www.sanity.io/docs/specifications/groq-functions); [Localization](https://www.sanity.io/docs/localization)
- [Sanity guide: internal and external links (2019)](https://www.sanity.io/guides/portable-text-internal-and-external-links); [Adding things to Portable Text](https://www.sanity.io/docs/developer-guides/ultimate-guide-for-customising-portable-text-from-schema-to-react-component)
- [Sanity blog: Obvious features aren't obviously made (16 Dec 2021)](https://www.sanity.io/blog/obvious-features-aren-t-obviously-made)
- [Sanity changelog: internationalized-array v5](https://www.sanity.io/docs/changelog/b5da7bbe-6b53-4d35-8c0b-f031764e12fa)
- [Anchor inline comments](https://www.sanity.io/docs/collaboration/sdk-anchor-inline-comments); [Comment on Portable Text](https://www.sanity.io/docs/collaboration/comment-on-portable-text)
- [@sanity/document-internationalization README 6.2.26](https://cdn.jsdelivr.net/npm/@sanity/document-internationalization@6.2.26/README.md)
- [@portabletext/react README (raw)](https://raw.githubusercontent.com/portabletext/react-portabletext/main/README.md); npm registry JSON and tarballs for @portabletext/editor, toolkit, react, to-html, types, block-tools, schema; [editor CHANGELOG (raw)](https://raw.githubusercontent.com/portabletext/editor/main/packages/editor/CHANGELOG.md)
- [Sanity answers: querying references inside Portable Text](https://www.sanity.io/answers/querying-references-inside-a-portable-text-field-in-sanity)
- [General Translation: querying translations (third party)](https://generaltranslation.com/en-US/docs/integrations/sanity/guides/querying-translations)
- [Contentful: Rich text concepts](https://www.contentful.com/developers/docs/concepts/rich-text/)

Failed fetches: @portabletext/react registry JSON carried no README (used the raw README instead); the editor and toolkit tarballs ship no CHANGELOG (used raw GitHub).

