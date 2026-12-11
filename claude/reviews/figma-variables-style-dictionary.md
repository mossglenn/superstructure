Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#68c6aa29-db43

# Review: Figma variables and modes / Style Dictionary (design tokens)

Figma variables (Figma), Style Dictionary (open source, formerly amzn) and the W3C Design Tokens Community Group (DTCG) format 2025.10, with Tokens Studio as contrast · as of 2026-11-29 · reviewer: Claude · depth: Light · tool type: Adjacent: design tokens and systems · basis: desk research; hands-on: no; Amos's notes: no · 23 sources opened (11 web searches; changelog and npm registry fetched directly) · evidence tier: A, low edge (primary docs, spec, changelog, practitioner forums; no independent study)

**Expected idea:** Modes that switch a whole token set at once; tokens as the single source of style · **Held?** yes, sharper than expected (modes are contexts set on a container and inherited); "single source" holds only inside one file, since across files changes are pulled updates · **Matches queue description?** yes

## 1. What's different here

1. **Context modes chosen on a container and inherited down the tree.** A collection is a table of variables × modes. Layers, groups, frames, components and component sets, sections and pages can be set to a mode; objects default to "Auto", taking the parent container's mode, else the collection's default; an object set explicitly to a mode keeps it even after the default changes (Modes for variables, vendor says). Each collection is an independent axis (theme, density, brand, language), so a page can be dark, compact and Spanish while one nested frame switches only its contrast (Claude's illustration). DTCG's Resolver Module (2025.10) is the file-level form: *modifiers* with *contexts*, picked by an *input* such as `{"theme": "dark"}` and applied in a declared `resolutionOrder` (later wins); the spec warns against "non-orthogonal" modifiers that set the same token. Tokens Studio maps theme groups to collections and options to modes. **New (P-85).** P-08 picks variants per build target, P-04 overlays whole layers and P-77 tracks per-item status inside those layers; none scopes a context to part of the content with inheritance. Single-value inheritance down a tree is already in the library (LiaScript section headers overriding macros, P-06; eXeLearning's project pass mark inherited by iDevices, P-07; Canvas calculation methods inherited from account or course, P-46; CSS custom properties in tessera, P-07), but none switches a whole named set of values, along several independent axes, per container.
2. **Brand extension that may override values only.** An extended collection inherits its parent's mode and variable names, settings and order and may override values only (no new variables or modes, and descriptions and scopes can't be changed there). Parent edits flow to every value not overridden; overrides show in blue and can be reset (Extend a variable collection). The API's `rootVariableCollectionId` and `variableOverrides` (variable → mode → value) allow chains. Colour and opacity override as one unit, so overriding opacity silently stops parent colour changes. Enterprise, Education (K-12) and Government only. **Extends P-01** (override applied to style values, with a narrower surface than Open edX's field list).
3. **Pulled updates across files, compared visually.** Inside a file, variables are live rules. Across files, a library change waits for publish and then for each consuming file to accept it, through a side-by-side or overlay visual comparison, per item or "Update all"; no decline and no property diff are described, and changes to hidden layers can't be compared visually (Review and accept library updates, vendor says). An unaccepted file stays on the old version, an implicit pin (Claude's inference); objects using different versions of one variable show a mode conflict, fixed only by publishing and accepting in order along the chain of files (Modes for variables). Practitioners say designers waved the old dismissable prompt away by reflex and its replacement, a blue indicator (by 28 Mar 2024; the help now calls it a blue badge on the Libraries icon), is "ignorable to the point of being invisible" (forum). **Extends P-01**; evidence for the open question on how style changes reach existing courses.
4. **One token source compiled per platform, with references kept or resolved.** Style Dictionary merges token files, then per platform transforms, resolves references and writes formats (CSS, iOS, Android, JS); `outputReferences` keeps an alias as a reference such as `var(--color-brand)` instead of baking the value (pipeline: Architecture docs; `outputReferences`: CHANGELOG, project says; the `var()` example is Claude's). **Extends P-07**: the rule survives into delivered output.

*Instructive failure:* Figma markets string variables for "switching languages", but one replaces a text layer's whole content: it can't sit inside a sentence (request, 1 Jul 2026, no staff reply) and has no markup or parameters (request, 30 Aug 2024); plural handling isn't documented either (not found; unverified). DTCG 2025.10 has no string type, and its resolver never mentions locale. **Confirms P-06's limit.**

*Lost idea if these disappeared:* one switch on a container that changes every value inside it, along independent axes.

## 2. Snapshot

Figma variables (Config 2023; out of beta by 19 Apr 2024, per Joey Banks) store colour, number, string, boolean, timing and easing values in collections with modes. Style Dictionary is the main open-source build system turning token files into platform code, and a DTCG reference implementation with Tokens Studio and Terrazzo.

## 3. Baseline check

There is no type baseline. Against the Adjacent fields map row "Design tokens and systems":

| Expectation (map row) | Present / partial / missing | Note |
|---|---|---|
| Modes switch a whole token set | Present | Per container, inherited |
| Tokens as single source of style | Partial | Across files, pulled per file |
| Component docs from the source | Not reviewed | Out of lens |

Lens applied: token model, modes, extension, library updates and compile pipeline only; prototyping, Dev Mode and pricing skipped.

## 4. Facts

- **Maturity:** Style Dictionary 4.0.0 (28 Jun 2024), 5.0.0 (16 May 2025), latest 5.8.0 (3 Nov 2026), with about 30 releases since 5.0 (npm registry). DTCG 2025.10 was announced stable on 28 Oct 2025, with three modules (Format, Color, Resolver) and 10+ implementing tools, Figma and Penpot among them. Figma announced native DTCG import/export and extended collections at Schema 2025 for "November" (2025, per forum dates); a Dec 2025 thread calls the import "half baked".
- **Source format:** DTCG is JSON (`.tokens.json`, `application/design-tokens+json`); resolver files are `.resolver.json`. Figma is hosted; its Variables REST API is Enterprise-only (writes need a full seat) and API writes reach other files only after publishing.

## 5. Data model

```
Figma (REST API types; documented)
VariableCollection { id, key, name, modes{modeId: name, parentModeId?}, defaultModeId,
   hiddenFromPublishing, variableIds,
   isExtension, parentVariableCollectionId?, rootVariableCollectionId?,
   inheritedVariableIds?, localVariableIds?, variableOverrides?{varId:{modeId: value}} }
Variable { id, key, name ("group/sub/name"), variableCollectionId,
   resolvedType BOOLEAN|FLOAT|STRING|COLOR,
   valuesByMode{modeId: value | VariableAlias{type, id}}, description,
   scopes[] (e.g. TEXT_CONTENT, FONT_FAMILY, CORNER_RADIUS, TEXT_FILL; ALL_SCOPES exclusive),
   codeSyntax{WEB?, ANDROID?, iOS?}, hiddenFromPublishing, remote, deletedButReferenced }
Node binding: layer property -> Variable id; container -> {collection: modeId | Auto}  -- inferred from help (shape not in the REST types)
Style (text, effect, gradient) = composite that may bind variables; styles can't nest in styles or variables -- documented (help)
Limits: 5,000 variables per collection -- documented (help); modes per collection by plan
   (10 Professional, 20 Organization, up from 4) -- vendor blog (Schema 2025); help gives no numbers

DTCG 2025.10 (spec; documented)
Group { $type? (default for children), $extends? (group only, deep merge), $root?, $description?, $deprecated?, $extensions? }
Token { $value (required), $type?, $description?, $deprecated? (bool | reason), $extensions? (vendor keys, preserved) }
   types: color, dimension, fontFamily, fontWeight, duration, cubicBezier, number;
   composites: strokeStyle, border, transition, shadow, gradient, typography   -- no string type
   alias "{group.token}" (whole token) | {"$ref": JSON Pointer} (any sub-value); no cycles
Resolver { version "2025.10", sets{sources[]}, modifiers{contexts{name: sources[]}, default?},
   resolutionOrder[] }  + input {modifier: context}  -> one flat token set

Style Dictionary (docs, code changelog)
config{include[], source[], platforms{name: {transforms[], buildPath, files[{destination, format, filter, options.outputReferences}]}}}
   pipeline: parse -> deep merge -> preprocess -> per platform: transform -> resolve -> format -> actions
```

- **Identity:** Figma bindings point to variable IDs, so renames are safe; DTCG and Style Dictionary key by path, so a rename breaks every `{alias}` (Claude's inference).
- **Typing and scope:** types are declared, never guessed (spec: "MUST NOT … guess"); Figma scopes limit which pickers offer a variable.
- **Retirement:** `$deprecated` with a reason (DTCG) keeps retired tokens resolvable and flagged (close to P-50); Figma's `deletedButReferenced` only marks a deleted variable that bindings or aliases may still reference, with no reason or replacement (documented).
- **Variants:** modes vary values only, never structure (Claude's inference from the docs).
- **Design context:** only `description` and `$extensions` (vendor-keyed, preserved); nothing records why a token or mode exists.

## 6. How it works

Beyond section 1, one line: Figma's "Check designs" linter (Schema 2025, early access) flags raw values that should use a variable and suggests the match, an author-time check that turns one-off formatting into a rule.

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Change: one-off ↔ persistent rule | Rule | One edit restyles all bound | Raw values creep back; needs a linter | Schema 2025 |
| Reuse: link ↔ link with override | Values-only override | Brands can't fork structure | Opacity override silently blocks colour updates | Extend a collection |
| Change delivery: live ↔ pulled | Live in file, pulled across | No surprise breakage | Drift; ignored notice; mode conflicts | Library updates; forum |

## 8. Reversals and removals

Checked: Style Dictionary CHANGELOG (v4.0–5.8) and v4 migration guide, DTCG announcements, Figma help, Schema 2025 recap, forums.
- **Style Dictionary gives up path-inferred typing and custom reference syntax for the DTCG model (R-63).** v4 (28 Jun 2024) dropped CTI path-based type detection for a declared `type` ("aligns more with" DTCG) and went async ESM; v5 (16 May 2025) removed configurable `{ref}` syntax and references to non-token nodes. Claude's read: conventions inferred from names gave way to declared fields to join a shared format. (pairs with R-14, R-24).
- **Figma's library update prompt became a blue indicator (R-64)** (thread opened 28 Mar 2024; no vendor change note found; a Community Support moderator acknowledged the complaints the same day and asked for alternatives "aside from reverting"; no reversal by the last reply, 2 Apr 2024; current help describes a blue badge on the Libraries icon). Users say designers dismissed the old prompt by reflex and the new one "guarantees that nobody notices". Dated practitioner evidence plus current help; the change date itself is an upper bound.
- Minor: accepting a migration to extended collections removes modes set in consuming designs (help); Style Dictionary 5.8.0 (3 Nov 2026) made `source` overrides replace rather than merge `include` tokens.

## 9. Against Amos's problem list

Notable on 1c only: this is the reference model for CSS-like styling that non-coders operate. Nothing notable on the rest.

## 10. Distribution and standing

Channel: profession standard (DTCG) plus embedding in incumbents (Figma, Penpot, Sketch, Framer). Variables are tiered by plan: modes, extensions and the API sit on higher tiers.

## 12. Implications for SuperStructure (all Claude's leans)

**What it would look like in an ID tool:** course styles as DTCG token files: brand primitives, then semantic tokens (`callout.background`, `feedback.correct.text`) aliased to them. Collections become context axes set on a course, module or block (contrast, density, client brand), inherited by nested blocks. A client edition is a values-only extension. Output keeps CSS custom properties, so a delivered package can be re-themed.

**What it would cost:**
- A block's effective mode and its source must be visible (Figma tags layers).
- Cross-course updates need pin, accept and an explicit diff; a passive notice leaves courses drifting.
- Language as a mode suits labels and short terms, not prose; terms in sentences need typed term records (P-06, P-51).
- Path-keyed aliases break on rename; tokens need stable IDs beside paths.
- **Pattern cards:** P-85; extends P-01, P-07, P-50; confirms P-06's limit; R-63, R-64.
- **Feature scope:** DTCG 2025.10 theme tokens with context axes · v1 · "styles as rules" in a standard format; values-only client extensions · Later, designed for in v1 · agencies; raw-value linter · Later · keeps rules honest.
- **ADR candidates:** course themes as DTCG 2025.10 (ID data in `$extensions`) · Tool · free interchange with design tools; context modes on containers, inherited · Tool · settles how modes relate to variant layers (P-04).
- **Open questions:** style changes reaching existing courses (Figma is (a) in a file, (b) across files, with an implicit pin, visual-only compare and an ignored notice; supports (c) if the diff is explicit); authoring- vs delivery-side locale (modes carry languages only as whole values).

## 13. Gaps

- No hands-on use; mode inheritance across instances and libraries is documented, not tested.
- Library-update handling of instance overrides and variable-only updates is undocumented; the native Figma DTCG export shape wasn't seen.
- Resolver Module support in Style Dictionary: not mentioned in the CHANGELOG through 5.8.0 (checked; 5.7.0 and 5.8.0 add Format-module items such as `duration` and `$root`); docs not checked.
- No independent data on token adoption or update acceptance rates.

## 14. Sources

All accessed 2026-11-29.
- [Modes for variables (Figma Help)](https://help.figma.com/hc/en-us/articles/15343816063383)
- [Extend a variable collection (Figma Help)](https://help.figma.com/hc/en-us/articles/36346281624471)
- [Overview of variables, collections and modes (Figma Help)](https://help.figma.com/hc/en-us/articles/14506821864087)
- [Review and accept library updates (Figma Help)](https://help.figma.com/hc/en-us/articles/360039234193)
- [Variables types (Figma REST API)](https://developers.figma.com/docs/rest-api/variables-types)
- [Variables, getting started (Figma REST API)](https://developers.figma.com/docs/rest-api/variables)
- [Schema 2025: Design systems for a new era (Figma blog)](https://www.figma.com/blog/schema-2025-design-systems-recap/)
- [Config 2023 recap (Figma blog)](https://www.figma.com/blog/config-2023-recap/)
- [Design Tokens specification reaches first stable version (W3C DTCG, 28 Oct 2025)](https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/)
- [Design Tokens Technical Reports 2025.10](https://www.designtokens.org/tr/2025.10/)
- [Design Tokens Format Module 2025.10](https://www.designtokens.org/tr/2025.10/format/)
- [Design Tokens Resolver Module 2025.10](https://www.designtokens.org/tr/2025.10/resolver/)
- [Style Dictionary CHANGELOG (raw)](https://raw.githubusercontent.com/style-dictionary/style-dictionary/main/CHANGELOG.md)
- [npm registry: style-dictionary](https://registry.npmjs.org/style-dictionary)
- [Style Dictionary v4 migration guide](https://styledictionary.com/versions/v4/migration/)
- [Style Dictionary architecture](https://styledictionary.com/info/architecture/)
- [Tokens Studio: theme groups and theme options](https://documentation.tokens.studio/platform/themes/theme-groups-and-theme-options)
- [Forum: please revert decision to remove library update notifications (Mar 2024)](https://forum.figma.com/t/please-revert-decision-to-remove-library-update-notifications/68095)
- [Forum: importing existing variables via the new import feature (Dec 2025)](https://forum.figma.com/ask-the-community-7/how-to-import-your-existing-variables-css-json-into-figma-via-new-import-feature-48528)
- [Forum: enhancing Figma's string variables (Aug 2024)](https://forum.figma.com/ask-the-community-7/enhancing-figma-s-string-variables-vision-current-workflow-and-future-requests-21914)
- [Forum: allow string variables inside larger text strings (Jul 2026)](https://forum.figma.com/suggest-a-feature-11/allow-string-variables-to-be-embedded-inside-larger-text-strings-e-g-hello-name-55529)
- [Joey Banks, Typography variables in Figma are here (19 Apr 2024)](https://medium.com/@joeyabanks/typography-variables-in-figma-are-here-50eb8993274e)

Failed: figma.com/developers/api#variables (redirected to developers.figma.com, followed); the W3C CG-FINAL format URL (302 to w3c.github.io, used the designtokens.org copy instead); Design Systems Collective "Extended collections are here and you can't have them" (client error).
