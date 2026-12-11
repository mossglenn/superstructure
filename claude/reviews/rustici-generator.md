Snapshot as of 2026-12-04. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#0128afd1-7cd7

# Review: Rustici Generator (content parsing)

Rustici Generator, content parsing plus metadata, question generation, search and MCP (Rustici Software, LTG) · as of 2026-12-04 · reviewer Claude · Light · tool type: 8. Delivery and infrastructure (provisional), proposed sub-variant "package intelligence" (see section 3) · basis: desk research, hands-on no, Amos's notes no · 22 sources opened · **evidence tier: B** (public 2.x developer docs and full release notes 1.0.0–1.20.0; no API spec, sample package output or independent evaluation)

**Expected idea:** per-tool parsers recover a common content model from published packages of eight authoring tools, and what they lose; the industrial version of the digest's "read published output" bridge, served over MCP. · **Held?** Yes, and the loss is larger than expected: the common model keeps text, questions and media references, and drops all logic, layers, states and source IDs. · **Matches queue description?** Partly: ten tools are now listed (RoboHelp and Letter AI added). Lectora is not on the supported list; it is named only in a 1.17.2 note (15 May 2026) on "improved recognition" of content from Go1, OpenSesame, Lectora, Brainshark and iSpring Suite, and whether recognized Lectora packages are rejected or sent to the fallback parser is unstated.

## 1. What's different here

1. **One tool-neutral tree recovered from ten tools' published packages.** Generator fingerprints the authoring tool, routes the package to a publisher-specific parser, falls back to a generic parser for unknown tools, and rejects dispatch stubs by vendor strings plus an uncompressed-size threshold (100 KB default). Every parser emits the same tree: Content → Section* → Text | Interaction | File | VTT/Transcription → Cue, each node a UUID, with text held as locale-tagged TextElements (documented, 2.x docs). The parsers are the product: parser fixes and additions are the most frequent kind of release-note line (Feb 2025–2026; Claude's count was not rechecked). This is the first shipped, documented read-only recovery layer in the reviewed set. **New (P-132)**; it promotes the tier-C P-39 contrast note to a card.
2. **Honest unknowns in the recovered data.** `is_correct` is null when the parser cannot tell; `authoring_tool_version` distinguishes `null` (the tool does not expose versions: Rise, Gomo) from `"undetected"` (the parser failed); and `length` counts only what learners see, so a 10-question bank drawing 5 reports 5 (documented). **Confirms P-43** (null over phantom zero), applied to import.
3. **Two token audiences for one store.** MCP tokens are minted from the same login with `resource=MCP`, are rejected by the REST API (and vice versa), are read-only, and can carry an access-control policy that narrows them to a subset of a tenant's content (for example, sales courses only) (documented). **Extends P-32.**
4. **Normalized shape, unnormalized vocabulary.** Interaction `type` stays per tool: Storyline `multiple_choice`, Evolve `mcq`, Captivate `choice`, Letter AI `question_multiple_choice` (documented). A consumer still needs a per-tool mapping table. **Part of P-132's limits.**

**Instructive failure:** the version a consumer reads is not the parse it reads. Content is versioned by caller-set `content_id` plus a version number, but 1.10.0 (16 Dec 2025) changed text reuse so that recognized content imported after a version upgrade is reparsed rather than served from earlier parsed text. There is no parser revision on the output, and node-ID stability across parses is undocumented. So re-importing the same package after an upgrade can yield different text, nodes and UUIDs, and a consumer can't tell which parser produced what it holds (Claude's inference). **Extends P-38** (derived data unpinned from its producer).

*If Generator disappeared:* the only documented, maintained map of where ten authoring tools hide course text and questions in their published output would be lost.

## 2. Snapshot

An API service (Rustici-hosted or self-hosted) that ingests SCORM, cmi5 and other packages, media and web pages, extracts text and interactions, and adds AI metadata, multiple-choice question drafts, lexical and semantic search, and since 2.0 (announced 8 Oct 2026, blog; no release date documented) a read-only MCP server. Buyers are LMS vendors, content marketplaces and Rustici Engine customers; launched 30 Jan 2025.

## 3. Baseline check

Type 8's baseline describes delivery hubs (dispatch, versions with restart policy, licences). Generator shares the vendor, Engine integration and versioning model but none of the delivery job. Type 9 fits worse: Generator raises no findings, reason codes or checks. Claude proposes keeping it under type 8 as a second sub-variant, "package intelligence", rather than a new type, until a second such tool is reviewed.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Upload once; proxy to many LMSs | Missing (n/a) | Rejects dispatch stubs |
| New version per change; restart vs keep | Partial | Versions by `content_id`, one active; no learners |
| Licence limits; cross-LMS reporting | Missing (n/a) | Tenants and access policies instead |
| *Usually missing:* computed change class | Missing | Docs advise a new `content_id` for "major changes"; no diff |
| *Usually missing:* version and locale in records | Partial | Version in every path; locale per text string, not per content |

**Beyond the baseline:** items 1–4; S3 text-object store at `{tenant}/{content_id}/{version}/text.json`. No lens for type 8.

## 4. Facts

- **Maturity:** 1.0.0 Jan 2025; about 30 releases to 1.20.0; 2.0 announced 8 Oct 2026 (blog). No named customers; no public SDK on npm, PyPI or GitHub (checked 2026-12-04).
- **Pricing:** not published; quote only, sold standalone or as an Engine add-on (product page, Dec 2026); a partner profile cites a Rustici-wide first-year minimum of $25K–50K (Talented Learning, modified 16 Oct 2026).
- **Output:** REST JSON (formats `text`, `markdown`, `vtt`, `tree`, `nodes`, legacy `json`), questions as JSON, CSV or Aiken; MCP over streamable HTTP. **Source format:** derived only; packages are downloaded, parsed and deleted (cached 7 days on managed hosting).

## 5. Data model

From the 2.x developer docs (Import, Content Details, Text Extraction, Content Structure, Interactions Extraction, Metadata, Taxonomy, Text Storage, MCP) and release notes. No OpenAPI file could be retrieved (Swagger UI shell only).

```
Tenant                                                                 [documented]
 Content {content_id (caller-set, unique per tenant)}                  [documented: Import]
  Version {version int, is_active (one per content), tags, targets}    [documented: Import, MCP]
   content_details {content_type STORYLINE|RISE|CAPTIVATE|…,
     existing_metadata {authoring_tool_version: str|null|"undetected",
       length: slides|lessons|pages|topics (learner-visible only)},
     interactions[]}                                                   [documented: Content Details]
   tree / nodes (format=tree|nodes)                                    [documented: Content Structure]
    Node {id UUID, node_type, source_type course_data|AWS_TRANSCRIBE,
          title?/body?/description? TextElement, node_metadata (undocumented),
          token_estimation, children[] ; nodes form adds parents[]}
     content (root) → section* → text | interaction | file | vtt_file | transcription
     interaction {location str, interaction {type (per-tool vocabulary),
        question TE, choices[{choice_text TE, is_correct bool|null, category TE|null}],
        range {min,max}|null, feedback TE[] (flat, not keyed to choices)}}
     file {file_type video|audio|image|pdf|vtt|other, file_path (in package or URL), media_resolved}
     vtt_cue {identifier, location, start_time, end_time, body}
    TextElement {locales[{text, source_declared_locale?, detected_locale?,
                 text_direction ltr|rtl}]} — entries not unique by locale
   legacy json {locations{<location name>: {text, interactions?, token_estimation}}}  [documented; "legacy compatibility"]
   fields/{TITLE|SUMMARY|BLURB|PLUG|KEYWORDS|SKILLS|QUESTIONS}
     [{content_id, field_type, value, create_dt, update_dt}]; include_previous_values  [documented: Metadata]
     QUESTIONS value [{question, choices[{text, correct}], location?}] — MC only, one correct
 Taxonomy {taxonomy_id, type SKILLS|KEYWORDS, terms = one CSV column of names}  [documented]
NOT in the model: variables, triggers/actions, layers, object states, branching,
  slide/scene/question IDs from the source, LMS interaction IDs, points, pass marks,
  draw rules (only the visible count), styling, images (alt text only)   [documented exclusions + absence; Claude's inference for logic]
```

- **Enables:** one reader for ten tools; per-version text addressable by ID or location; locale and direction kept per string, so mixed-language packages survive.
- **Identity:** node UUIDs exist only in `tree`/`nodes`; whether they persist across versions or reparses is undocumented, and no source ID (Storyline slide `id`, iSpring question GUID) is carried, so two versions can't be diffed by item (Claude's inference). The legacy format keyed text by location name, so same-named slides could collide (Claude's inference).
- **Link to source:** `content_id` + version + `content_type` + `authoring_tool_version`, and `file_path` for media; no package hash, URL or retained copy.
- **Design context:** none. Nearest hooks: SKILLS mapped to taxonomy term names (no term IDs, P-70 contrast) and the optional `location` on generated questions.

**Against the type-15 reviews' published-output findings:** Storyline's `data.js` carries variables, scenes and slides with stable random IDs and `lmsId`s, quizzes with pass percent, and per-slide layers and event-action-condition triggers (reviews/articulate-storyline-360.md). Generator surfaces only text, interactions and media from it. A 1.15.0 fix for Storyline "variable type comparison" suggests the parser evaluates variables internally, perhaps to resolve visible text, without exposing them (Claude's inference). iSpring's compressed quiz JSON with GUID-keyed questions (reviews/ispring-suite.md) is parsed since 1.18.0, but iSpring is absent from the documented interaction-type list. Lectora is not on the supported list (named only in a 1.17.2 recognition note; outcome unstated).

## 6. How it works

- **Authoring:** none; read-only. Nothing writes back to packages.
- **Design context:** none read or stored.
- **QA:** import fails when "no meaningful text" is found (1.17.0); no per-package loss report.
- **AI:** Claude 4.5 Haiku on Bedrock (other models retired; the FAQ still names Jurassic and Titan). Generated fields record dates but no model; `force_regenerate` replaces values and tries to make them differ; output English only (en-US, en-GB). No translation. Question drafts are positioned as "ideation" (product page).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | n/a |
| Updating a delivered course (and learner progress) | New version under the same `content_id`; one active |
| Localization and variants | Locale per text string; no variant model |
| Identity of items and records | Minted node UUIDs; stability undocumented; source IDs dropped |
| How AI writes reach content | Into generated fields only; PUT overrides with prompt-injection filtering |
| How review or sign-off binds to content | None |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure (inferred by the tool) | Recovered per tool into one neutral tree | One reader for ten tools | Logic, layers, IDs dropped; per-tool type names kept | Content Structure; Interactions |
| Fidelity (added) | Learner-visible text, order kept where possible | Clean RAG input | Not a migration source; no loss report | Text Extraction |
| Source (added) | Derived copy, package deleted | Small footprint | No hash or path back to bytes | FAQ |
| AI role | Generates metadata and drafts | Catalog tagging at scale | No provenance; English only | Metadata |
| Scope | Add-on to Engine or standalone API | Sits under existing LMSs | Developer-only; no UI for designers | Product page |

## 8. Reversals and removals

Checked: all release notes 1.0.0–1.20.0 (Feb 2025–2026), 1.18.0 and 1.20.0 pages, 2.0 blog (8 Oct 2026), 2.x docs. No reversal with a stated reason found. Lineage notes:

- Location-keyed `json` output, the 1.x shape, is kept "primarily ... for legacy compatibility reasons" in the 2.x docs, which recommend new integrations "favor one of the other output formats", namely UUID-node `tree`/`nodes` (date and reason not stated; a move from name keys to IDs).
- Renames: `fields_to_generate` → `field_generation` (1.6.0, 5 Sep 2025); `csv_skill_col_name` → `csv_col_name` (1.9.0, 14 Nov 2025). Breaking move of formatted QUESTIONS to `/formatted` (1.0.4, 20 May 2025). Claude Instant removed (1.0.2, 10 Mar 2025) and retired models dropped on migration.
- Dispatch packages: "not supported yet" (FAQ); detection tightened in 1.17.2 (15 May 2026), so stubs are rejected rather than parsed as empty.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1f | Lock-in | Reads ten tools' outputs into one tree, but text and questions only; not a migration path | Docs |
| 7 | Exported assets aren't editable assets | Partial recovery of text, questions and media paths; no logic | Content Structure |
| 8 | Objectives sit unused | SKILLS inferred from content against a name list; the reverse of designed objectives | Taxonomy |

Nothing notable on: 1a–1e, 1g, 2–6, 9, 10.

## 10. Distribution and standing

- **Channel:** embedded in incumbents (Engine add-on; planned Content Controller catalog features, launch post Jan 2025). No adoption data; one line.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-132 (tool-neutral tree recovered by per-tool parsers, new); extends P-32, P-38, P-39; confirms P-43; P-70 contrast.
- **Pitfalls:** derived output with no parser revision; minted IDs with no source-ID carry-through; a normalized shape that leaves vocabularies per tool.
- **Feature scope:** published-output importer that keeps source IDs and logic and emits a per-package loss list · Later, designed for in v1 · Generator shows the text-only floor and what it costs.
- **ADR candidate:** importer output carries parser name and revision plus source package hash · Armature · makes recovered records reproducible.
- **Open question (new evidence):** "Storyline bridge: read published `data.js`?" An industrial reader exists but stops at text and questions, so the logic half Amos needs would still be custom (lean unchanged: (a) first, keeping source IDs).

## 13. Gaps

- No account or API key: no sample `tree` output, no `node_metadata` contents, no OpenAPI spec (Swagger page renders client-side; direct fetch blocked).
- Node-ID stability across versions and reparses, and per-tool recovery detail (hidden layers, branching order, matching pairs via `category`), are undocumented.
- 1.18.0 and 1.20.0 notes carry no dates; no 2.0 release-note page found, so 2.0's date is the blog's announcement date. Whether 1.10.0's reparse also applied to stored content (not only new imports) and what happens to recognized Lectora packages are unstated. Whether iSpring, dominKnow and Easygenerator interactions follow the documented schema is unverified.
- No independent or practitioner evidence found.

## 14. Sources

All opened 2026-12-04.
- [Rustici Generator: content parsing](https://rusticisoftware.com/products/rustici-generator/content-parsing/)
- [What is Rustici Generator?](https://rusticisoftware.com/products/rustici-generator/)
- [Metadata and question generation](https://www.rusticisoftware.com/products/rustici-generator/metadata-and-question-generation/)
- [Docs: Content Import](https://docs.generator.rusticisoftware.com/getting_started/import/)
- [Docs: Content Details](https://docs.generator.rusticisoftware.com/getting_started/content_details/)
- [Docs: Text Extraction](https://docs.generator.rusticisoftware.com/features/text_extraction/)
- [Docs 2.x: Supported Content](https://docs.generator.rusticisoftware.com/2.x/supported_content/)
- [Docs 2.x: Interactions Extraction](https://docs.generator.rusticisoftware.com/2.x/features/interactions_extraction/)
- [Docs 2.x: Content Structure](https://docs.generator.rusticisoftware.com/2.x/features/content_structure/)
- [Docs 2.x: MCP](https://docs.generator.rusticisoftware.com/2.x/integrations/mcp/)
- [Docs 2.x: Metadata Generation](https://docs.generator.rusticisoftware.com/2.x/features/metadata/)
- [Docs 2.x: Taxonomy Support](https://docs.generator.rusticisoftware.com/2.x/features/taxonomy/)
- [Docs 2.x: Text Storage](https://docs.generator.rusticisoftware.com/2.x/features/text_storage/)
- [Docs 2.x: Rustici Engine integration](https://docs.generator.rusticisoftware.com/2.x/integrations/engine/)
- [Docs 2.x: FAQ](https://docs.generator.rusticisoftware.com/2.x/additional_references/faq/)
- [Docs 2.x: Schema Migrations](https://docs.generator.rusticisoftware.com/2.x/self_hosting/schema_migrations/)
- [Docs 2.x: API (Swagger UI shell only)](https://docs.generator.rusticisoftware.com/2.x/api/)
- [Generator Release: All Release Notes](https://support.scorm.com/hc/en-us/articles/42775488849179-Generator-Release-All-Release-Notes); [1.18.0](https://support.scorm.com/hc/en-us/articles/51634547699739-Generator-Release-1-18-0); [v1.20.0](https://support.scorm.com/hc/en-us/articles/53982957059099-Generator-Release-v1-20-0)
- Blog: [Introducing Rustici Generator](https://rusticisoftware.com/blog/introducing-officially-our-latest-product-rustici-generator/) (30 Jan 2025); [Going beyond the eLearning standards](https://rusticisoftware.com/blog/going-beyond-the-elearning-standards-with-rustici-generator/) (7 Jan 2025); [How do I extract accurate data from SCORM courses for AI?](https://rusticisoftware.com/blog/how-do-i-extract-accurate-data-from-scorm-courses-for-ai/) (6 Aug 2025); [Serving up the full feast](https://rusticisoftware.com/blog/serving-up-the-full-feast-rustici-generator-delivers-a-richer-plate-of-content-details/) (18 Nov 2025); [MCP support in Generator 2.0](https://rusticisoftware.com/blog/mcp-support-in-rustici-generator-2-0-to-fuel-rag-ai-workflows/) (8 Oct 2026); [Generator blog category](https://rusticisoftware.com/blog/category/rustici-generator/)
- [Talented Learning: Rustici Software profile](https://talentedlearning.com/lms/rustici-software/) (partner content)

Failed: `docs.generator.rusticisoftware.com/2.x/api/openapi.json` (client error); curl to the docs host (proxy 403); no Generator SDK on npm, PyPI or a guessable GitHub repo (git ls-remote needs auth).
