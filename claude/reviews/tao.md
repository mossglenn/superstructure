Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#848abb70-3cd2

# Review: TAO

TAO (Open Assessment Technologies S.A., Luxembourg; owned by Uchida Yoko) · as of 2026-11-29 (originally reviewed 2026-11-21; backfilled to v2 2026-11-29) · reviewer Claude · Full · tool type: 5. Item and assessment · basis: desk research and source code, hands-on no, Amos's notes no · about 125 sources opened (29 from the Nov 21 review, 3 of them re-verified; about 96 new, about 47 of them code and ontology files) · **evidence tier: A** (vendor user guide and release notes, oat-sa and tao-ce source code, 1EdTech certification register, plus independent SourceForge reviews, community forum threads and the ACER award page)

**Expected idea:** Open-source, QTI-native item authoring, banking and test assembly, used for PISA: the open-standards benchmark for CoQui and Quiver, and for item portability. · **Held?** Partly. TAO is still the standards benchmark (QTI 2.2 certified 30 Jan 2026, QTI 3.0 export, CASE import Nov 2026), but it makes item content portable, not history or alignment, and its open line is narrowing to delivery. · **Matches queue description?** Yes.

## 1. What's different here

1. **Translated tests assemble themselves from per-language item records.** Behind a feature flag (code from 2024), a translation is a separate item cloned from the original. It points back through `TranslationOriginalResourceUri` and shares the original's "Equivalent Resource ID", which is written into its QTI identifier. Translation is allowed only once the original is "Ready for translation". Translating a test swaps each item reference for that language's translation, keeps the original where none exists, and marks the test "Missing translations" or "Translated". Claude's inference: every language reports the same QTI item ID, so results stay comparable, as PISA-style programs need. Undocumented in the user guide; no item-level stale flag found (from code). **New (P-90).**
2. **Standards are imported from CASE, and then they become tags.** Since Nov 2026, TAO Studio imports IMS CASE 1.0 JSON files. "Each imported framework creates a tag category, with standards arranged as tags within a hierarchy" (help). It is the first reviewed tool that consumes CASE, but whether CASE GUIDs survive as tag identity is undocumented. Alignment stays a tag on the item, not a typed link. **Extends P-70** (and the type-9 and type-12 CASE notes).
3. **AI judgments as editable criteria records, with per-tag human acceptance.** Studio's AI quality check runs editable criteria per content type, each a name, a status and a prompt. Results show per trait as green, yellow or red; no block on publishing is documented. AI-suggested tags are marked and "must be accepted or rejected by a person". Generated items carry an Origin Document relationship, partly filling the type-5 provenance gap: source recorded, model and prompt not. **New (P-91)** for the criteria; **Extends P-24** for the tags.
4. **Instructive failure: history and identity split across product lines.** Classic TAO has item history: `taoRevision` keeps whole-resource snapshots (triples plus cloned files), committed by hand with a message; restore creates a new revision (from code). But Item History is "TAO Core only", and "As of January 2026, TAO Core is a deprecated product". Studio stores a revision when a re-run yields an output with the same display name, though a re-run "will generate different questions", so one identifier can hold a different question (Claude's inference). Deliveries point to the test URI and compile time, not a revision. Status has "no binding implications for its use in tests". **R-71; Extends P-38** (limits).

*If TAO disappeared:* the clearest open-source model of an equivalence ID shared across language versions would be lost, along with the main open benchmark for QTI conformance.

## 2. Snapshot

TAO is a QTI-based platform for authoring, banking, assembling, delivering and scoring assessments, used by ministries, international programs (PISA 2025, MEXCBT) and publishers. In 2026 it split into hosted AI-led authoring (TAO Studio, Oct 2026), hosted delivery and scoring, and an AGPL Community Edition that replaces the deprecated TAO Core.

## 3. Baseline check

Type 5, Item and assessment.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| 10–20 interaction types | Present | QTI interactions plus PCIs; Video recording interaction Jul 2026 |
| Banks with random or rule-based selection | Present | QTI selection; blueprint matrices (taoBlueprints, 2016); MST path editors Jan 2026 |
| Item status workflow | Partial | Experimental, off by default, not binding at assembly |
| Metadata or taxonomy tags | Present | Class-inherited schemas (classic); tenant taxonomies and CASE tags (Studio) |
| QTI import and export | Present | QTI 2.2 certified 30 Jan 2026; QTI 3.0 export uncertified |
| *Usually missing:* typed links to objectives | Missing | CASE standards arrive as tags |
| *Usually missing:* review tied to a revision | Missing | Status and comments unbound; history is manual |
| *Usually missing:* accessibility catalog / PNP | Not found | |
| *Usually missing:* provenance for AI items | Partial (new) | Origin Document link and AI-tag marking; no model or prompt record |

Beyond baseline: per-language records sharing an equivalence ID (P-90); per-item QTI 3.0/2.2 conformance status (Valid, Pending, Invalid); editable AI criteria (P-91). No type-5 review lens.

## 4. Facts

- **Product lines (vendor, Nov 2026):** TAO Ignite (cloud), TAO CE ("a lightweight, open-source TAO delivery offering"; docs for "2026-11 rc3") and TAO Core ("deprecated").
- **Code:** CE is an AGPLv3 monorepo of about 35 submodules, but in Mar–Jun 2026 builds still needed private packages (forum). The classic GPL-2.0 PHP stack still ships: `tao-community` 2026.11 LTS (Packagist, 9 Nov 2026) bundles `extension-tao-revision` 11.0.4.
- **Pricing (re-checked 29 Nov 2026):** unchanged: Starter $0, Author from $149/mo, Ignite from $990/mo, Elevate and Enterprise custom; the page still contradicts itself on Starter credits and seat caps. Since Nov 2026 a cancelled paid plan falls back to Free, not read-only.
- **Standards:** 1EdTech register: QTI 2.2, Basic and Advanced, authoring, delivery, import and export, certified 30 Jan 2026. No QTI 3 certification listed. LTI 1.3.
- **Source format:** QTI XML per item and test, plus RDF triples for metadata.

## 5. Data model

Classic TAO and CE authoring rest on generis, an RDF triple store, with QTI files held as file-valued properties. Studio's model is documented only through its help pages.

```
statements {modelid, subject, predicate, object, l_language, author, epoch}   [from code: generis SmoothRdsModel]
Class (folder) = rdfs:Class; metadata properties declared on a class, inherited by items  [documented + from code]
Item {URI, label, ItemModel → QTI,
      ItemContent: File, is_language_dependent (a content dir per language)}  [from code: taoitem.rdf]
  QTI assessmentItem XML + assets; QTI identifier (regex-validated; optional
    9-digit non-editable via FEATURE_FLAG_UNIQUE_NUMERIC_QTI_IDENTIFIER)     [from code: README]
  metadata values (text | list | tree | date | file)                         [documented]
  status Draft | Ready for review | In Review | Revision required | Final |
    Rejected | Abandoned | Retired                     [documented; storage unrecovered]
  translation (FEATURE_FLAG_TRANSLATION_ENABLED; files ©2024)                [from code: tao.rdf, Translation/*]
    Language; TranslationType Original | Translation
    TranslationOriginalResourceUri → original
    UniqueIdentifier "Equivalent Resource ID" → copied into the translation's QTI identifier
    TranslationStatus NotReady | Ready (on original); TranslationProgress Pending | Translating | Translated
    TranslatedIntoLanguages* (derived)
ItemComment {ResourceUri, ResourceType, AuthorId, Body, CreatedAt, Edited, Resolved}
  "not part of content/QTI"; items, tests, assets          [from code; shipped Oct 2026]
Revision (taoRevision) {resource, version int, created, user, message}
  → revision_data {subject, predicate, object, language} + files cloned to a 'revisions' FS
  manual commit; restore = delete triples, re-add, commit a new revision   [from code]
Test {TestContent: File → QTI assessmentTest → testPart → section → assessmentItemRef href = item URI}
  TranslationCompletion MissingTranslations | Translated                     [from code]
Blueprint {identifier, content {property: item list/tree property, selection: value → count}}
  ← TestSectionLink {test, section, blueprint}             [from code: taoBlueprints 2016; use unverified]
AssembledDelivery {Origin → test URI, CompilationTime, CompilationDirectory, Runtime}  [from code]
DeliveryExecution {delivery, subject, start, end, Active | Paused | Finished | Abandoned}  [from code]
results_storage {result_id, test_taker, delivery} → variables_storage {call_id_item,
  call_id_test, test, item, identifier, value, class}      [from code: outcomerds]
TAO Studio Library file {identifier, revisions ("Active version"), status, quality}  [documented]
  Relationships: Origin Document | Related Documents | Derived Files | Project Usage
  Tags: confirmed | AI-suggested (accept/reject); Quality per criterion; Conformance QTI 3.0/2.2
  Taxonomy: category (list | hierarchical | open value) per file type;
    learning standard = CASE 1.0 JSON → tag category + hierarchy
  EvaluationCriterion {name, status, prompt} per content type
```

- **Relations:** test-to-item links are item URIs inside the QTI XML; translation-to-original and blueprint-to-section are typed properties; item-to-standard is a tag value. Studio's library has "no folders".
- **Identity:** URIs are stable; QTI identifiers are editable unless the numeric flag is on; the equivalence ID spans languages; Studio keys revisions on display name.
- **Versioning:** manual and per resource, only with `taoRevision`. The delivery snapshot is the real version boundary; results reach content only through it.
- **Variants:** legacy language-dependent content inside one item, plus flagged per-language records.
- **Design context:** class metadata, CASE tags and blueprint count matrices over a metadata property. No objective record, rationale or evidence link.

## 6. How it works

- **Authoring and design context:** Studio adds re-runnable conversion, generation and assembly projects. Generation takes study materials plus notes; the overview says "describe the learning objective", but the walkthrough shows no objective field.
- **Collaboration and QA:** comments with a resolved flag (Oct 2026), unbound to revisions; QTI conformance and AI criteria per file, neither documented as blocking.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | One item in many tests by URI; live until a delivery is compiled |
| Updating a delivered course (and learner progress) | Compile a new delivery; the old one stays fixed |
| Localization and variants | Linked per-language records with a shared ID (flagged); legacy per-language content |
| Identity of items and records | URIs; editable or numeric QTI identifiers; equivalence ID across languages |
| How AI writes reach content | Project executions write new library files or revisions; tags as suggestions to accept |
| How review or sign-off binds to content | Status and comments on the resource, not a revision |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Moving from architect-defined class schemas to tenant taxonomies per file type | Faster setup; folderless search | Metadata no longer inherited by position | Classification help; Library help |
| Reuse | Link by URI, freeze at delivery | Simple, safe for learners | No history between deliveries unless committed by hand | taoDelivery RDF; taoRevision |
| Variants | Linked records per language | Per-language workflow states; comparable IDs | No stale flag; test translation is a re-swap | Translation code |
| Design context | Tagged (CASE tags) | Standards import without retyping | Alignment can't be checked or carried as a link | Import help |
| AI role | Generates, then checks with editable criteria | Institutions set the bar | Unvalidated AI judge; results not shown to block | Evaluation help |
| Scope (added) | Open delivery, hosted authoring | Paid layer funds AI | History and authoring leave the open line | TAO versions page |

## 8. Reversals and removals

Checked: release notes Jan 2025–Nov 2026 (2025-11, 2025-12, 2026-01 to 2026-11), the forum release thread, the TAO versions page, the developer docs and Packagist.

- **R-71 · TAO Core deprecated for a "lightweight" CE.** Dec 2025: CE "will progressively replace TAO Core, which is being deprecated". From Jan 2026 the versions page says it is deprecated and "replaced by the updated TAO Community Edition", described as a delivery offering; its REST APIs are labelled deprecated. Item History is documented as "TAO Core only", yet `tao-community` 2026.11 LTS still ships `taoRevision`. No stated reason. Claude's read: openness now covers delivery, while authoring, AI and the history that went with classic authoring move to hosted tiers.
- **Shift, not a stated removal:** per-language item content inside one resource (`is_language_dependent`) is joined, behind a flag, by translations as linked resources (code ©2024). The legacy property remains; no migration was found.
- **Minor removals:** test-part submission mode (May 2026), the `mappingRules.csv` template (Jul 2026), redundant ACL roles (Nov 2025).

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Manual whole-item commits (classic only); name-keyed revisions (Studio) | taoRevision code; Library help |
| 1f | Lock-in | QTI 2.2 certified, QTI 3.0 export; tag export unclear | 1EdTech; export help |
| 3 | SMEs can't see alignment | CASE standards as tags; no alignment view | Import help |
| 8 | Objectives sit unused | Tags feed search and blueprint counts only | Blueprint code |
| 9 | Manual QA restarts | Per-file conformance and AI criteria, re-run per revision | File details help |

Nothing notable on: 1b–1e, 1g, 2, 4, 5, 6, 7, 10 (Nov 21 rows still hold).

## 10. Distribution and standing

- **Channel:** public mandate (PISA, MEXCBT), parent (Uchida Yoko), free tier since Oct 2026. The Nov 21 hypothesis holds: openness won procurement, not designers.

## 11. What users say

- SourceForge (independent, 2023): 3 reviews, 2.3/5; no results analysis in open source, few new open-source features, "open washing".
- Forum (Mar–Jun 2026): users asked why an AGPL project needs private repositories; staff promised public builds. G2 and Capterra not re-checked (zero on Nov 21).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** new P-90 and P-91. Extends P-70, P-24, P-38, P-50 (Retired state), P-33 (conformance status) and P-18 (comments without revisions). R-71.
- **Pitfalls to avoid:** revisions keyed on display names; status that doesn't bind assembly; standards imported as tags; history in an optional extension.
- **Feature scope candidates:**
  - Language versions as linked records with a shared equivalence ID carried into exports and results · Later, designed for in v1 · keeps cross-language results comparable
  - Locale-resolved assembly with a completeness status · Later · TAO's test swap
  - CASE import that keeps GUIDs as objective identity, not tags · v1 · TAO shows demand, and the loss
  - Institution-editable check criteria as records, with versioned results · Later, designed for in v1 · P-91
  - (kept) QTI 3.0 export; item lifecycle with retirement; read-only statistics
- **ADR candidates:**
  - Cross-variant equivalence identity (one logical item, many language records) · Armature · P-90
  - Revision identity for regenerated content (an AI re-run is a new item, not a revision) · Armature · Studio's name-keyed revisions
  - (kept) QTI 3.0 mapping, now with where CASE GUIDs go
- **Open questions (new evidence):** CASE ADR (a shipped consumer stores standards as tags); generation provenance (source recorded, model not); open core (the open line narrowed to delivery).

## 13. Gaps

- No hands-on access. Translation is from code only; whether anyone has it enabled, and whether a UI stale signal exists, is unknown.
- Undocumented: whether CASE GUIDs survive as tag IDs and whether QTI exports carry tags. Unrecovered: item status storage, Studio's internal model, where AI evaluation results live. taoBlueprints' current use is unverified.
- GitHub API and Packagist JSON were blocked, so feature dates rest on copyright headers.
- A Studio Starter export would settle tag export, revision semantics and provenance fields.

## 14. Sources

Opened 2026-11-29 (new), vendor documentation:
- [TAO versions](https://userguide.taotesting.com/user-documentation/latest/public/tao-versions)
- [Managing different versions of an item](https://userguide.taotesting.com/user-documentation/latest/public/managing-different-versions-of-an-item)
- [Item history (KB; body empty)](https://userguide.taotesting.com/knowledge-base/latest/public/item-history)
- [Item language](https://userguide.taotesting.com/user-documentation/latest/public/item-language)
- [How to author items in different languages](https://userguide.taotesting.com/knowledge-base/latest/public/how-to-author-items-in-different-languages)
- [Delivery (TAO Core)](https://userguide.taotesting.com/user-documentation/latest/public/delivering-tests)
- [What is TAO](https://userguide.taotesting.com/user-documentation/latest/public/what-is-tao)
- [User documentation index](https://userguide.taotesting.com/user-documentation/latest/public)
- [Studio Settings](https://userguide.taotesting.com/user-documentation/latest/public/studio-settings)
- [Content organization](https://userguide.taotesting.com/user-documentation/latest/public/content-organization)
- [Configuring content classification](https://userguide.taotesting.com/user-documentation/latest/public/configuring-content-classification)
- [How to import learning standards](https://userguide.taotesting.com/user-documentation/latest/public/how-to-import-learning-standards)
- [Quality and evaluation](https://userguide.taotesting.com/user-documentation/latest/public/quality-and-evaluation)
- [Customizing content evaluations and criteria](https://userguide.taotesting.com/user-documentation/latest/public/customizing-content-evaluations-and-criteria)
- [Creation pathways](https://userguide.taotesting.com/user-documentation/latest/public/creation-pathways)
- [Conversion from exam files](https://userguide.taotesting.com/user-documentation/latest/public/conversion-from-exam-files)
- [Generation from study materials](https://userguide.taotesting.com/user-documentation/latest/public/generation-from-study-materials)
- [The Library](https://userguide.taotesting.com/user-documentation/latest/public/the-library)
- [Viewing library content file details](https://userguide.taotesting.com/user-documentation/latest/public/viewing-library-content-file-details)
- [Exporting and downloading content](https://userguide.taotesting.com/user-documentation/latest/public/exporting-and-downloading-content)
- [Editing an existing item or test in the library](https://userguide.taotesting.com/user-documentation/latest/public/editing-an-existing-item-or-test-in-the-library)
- [Publishing tests created in TAO Studio](https://userguide.taotesting.com/user-documentation/latest/public/publishing-tests-created-in-tao-studio)
- [Assessment planning](https://userguide.taotesting.com/user-documentation/latest/public/assessment-planning)
- [TAO Core APIs (deprecated)](https://userguide.taotesting.com/developer-documentation/latest/public/deliveries-results-apis-tao-core-only)
- [Importing/exporting assessment content with API](https://userguide.taotesting.com/developer-documentation/latest/public/importing-exporting-assessment-content-with-api)
- [Results (TAO Core)](https://userguide.taotesting.com/developer-documentation/latest/public/results-tao-core)
- Release notes: [index](https://userguide.taotesting.com/release-notes/latest/public), [2026](https://userguide.taotesting.com/release-notes/latest/public/2026), [2026-01](https://userguide.taotesting.com/release-notes/latest/public/2026-01), [2026-02](https://userguide.taotesting.com/release-notes/latest/public/2026-02), [2026-03](https://userguide.taotesting.com/release-notes/latest/public/2026-03), [2026-04](https://userguide.taotesting.com/release-notes/latest/public/2026-04), [2026-05](https://userguide.taotesting.com/release-notes/latest/public/2026-05), [2026-06](https://userguide.taotesting.com/release-notes/latest/public/2026-06), [2026-07](https://userguide.taotesting.com/release-notes/latest/public/2026-07), [2026-09](https://userguide.taotesting.com/release-notes/latest/public/2026-09), [2026-10](https://userguide.taotesting.com/release-notes/latest/public/2026-10), [2026-11](https://userguide.taotesting.com/release-notes/latest/public/2026-11), [2025-11](https://userguide.taotesting.com/release-notes/latest/public/2025-11), [2025-12](https://userguide.taotesting.com/release-notes/latest/public/2025-12)
- [Exploring the evolution of TAO (blog, 6 Oct 2023)](https://www.taotesting.com/blog/the-evolution-of-tao-revolutionizing-digital-assessments/)
- [TAO Community Edition README and .gitmodules](https://raw.githubusercontent.com/tao-ce/tao-ce/main/README.md); [CE developer guide](https://raw.githubusercontent.com/tao-ce/tao-ce/main/docs/dev/index.md); [CE technical stack](https://raw.githubusercontent.com/tao-ce/tao-ce/main/docs/dev/environment.md); [CE docker-compose](https://raw.githubusercontent.com/tao-ce/tao-ce/main/docker-compose.yml)

Opened 2026-11-29 (new), source code (oat-sa, master branch, raw files):
- extension-tao-revision: [manifest](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/manifest.php), [README](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/README.md), [composer.json](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/composer.json), [Revision.php](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/model/Revision.php), [RepositoryService.php](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/model/RepositoryService.php), [RdsStorage.php](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/model/storage/RdsStorage.php), [TriplesManagerService.php](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/model/TriplesManagerService.php), [History controller](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/controller/History.php), [SetupRevisions.php](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/scripts/install/SetupRevisions.php), [tao-revision.rdf](https://raw.githubusercontent.com/oat-sa/extension-tao-revision/master/model/ontology/tao-revision.rdf)
- extension-tao-item: [manifest](https://raw.githubusercontent.com/oat-sa/extension-tao-item/master/manifest.php), [taoitem.rdf](https://raw.githubusercontent.com/oat-sa/extension-tao-item/master/models/ontology/taoitem.rdf), [category.rdf](https://raw.githubusercontent.com/oat-sa/extension-tao-item/master/models/ontology/category.rdf), [itemComment.rdf](https://raw.githubusercontent.com/oat-sa/extension-tao-item/master/models/ontology/itemComment.rdf)
- tao-core: [manifest](https://raw.githubusercontent.com/oat-sa/tao-core/master/manifest.php), [tao.rdf](https://raw.githubusercontent.com/oat-sa/tao-core/master/models/ontology/tao.rdf), [TranslationCreationService](https://raw.githubusercontent.com/oat-sa/tao-core/master/models/classes/Translation/Service/TranslationCreationService.php), [TranslationSyncService](https://raw.githubusercontent.com/oat-sa/tao-core/master/models/classes/Translation/Service/TranslationSyncService.php), [TranslationUpdateService](https://raw.githubusercontent.com/oat-sa/tao-core/master/models/classes/Translation/Service/TranslationUpdateService.php), [TranslationUniqueIdSetter](https://raw.githubusercontent.com/oat-sa/tao-core/master/models/classes/Translation/Service/TranslationUniqueIdSetter.php), [TranslationServiceProvider](https://raw.githubusercontent.com/oat-sa/tao-core/master/models/classes/Translation/ServiceProvider/TranslationServiceProvider.php)
- extension-tao-itemqti: [manifest](https://raw.githubusercontent.com/oat-sa/extension-tao-itemqti/master/manifest.php), [README](https://raw.githubusercontent.com/oat-sa/extension-tao-itemqti/master/README.md), [import README](https://raw.githubusercontent.com/oat-sa/extension-tao-itemqti/master/model/import/README.md), [TranslationServiceProvider](https://raw.githubusercontent.com/oat-sa/extension-tao-itemqti/master/model/Translation/ServiceProvider/TranslationServiceProvider.php), [Qti3Package Handler](https://raw.githubusercontent.com/oat-sa/extension-tao-itemqti/master/model/Export/Qti3Package/Handler.php), [MetadataExporter](https://raw.githubusercontent.com/oat-sa/extension-tao-itemqti/master/model/qti/metadata/exporter/MetadataExporter.php)
- extension-tao-test and extension-tao-testqti: [manifests](https://raw.githubusercontent.com/oat-sa/extension-tao-testqti/master/manifest.php), [taotest.rdf](https://raw.githubusercontent.com/oat-sa/extension-tao-test/master/models/ontology/taotest.rdf), [TestTranslator](https://raw.githubusercontent.com/oat-sa/extension-tao-testqti/master/models/classes/Translation/Service/TestTranslator.php), [TranslationServiceProvider](https://raw.githubusercontent.com/oat-sa/extension-tao-testqti/master/models/classes/Translation/ServiceProvider/TranslationServiceProvider.php)
- extension-tao-delivery-rdf: [manifest](https://raw.githubusercontent.com/oat-sa/extension-tao-delivery-rdf/master/manifest.php), [taodelivery.rdf](https://raw.githubusercontent.com/oat-sa/extension-tao-delivery-rdf/master/install/ontology/taodelivery.rdf); extension-tao-delivery, extension-tao-outcome and extension-tao-mediamanager manifests
- extension-tao-outcomerds: [AbstractRdsResultStorage](https://raw.githubusercontent.com/oat-sa/extension-tao-outcomerds/master/model/AbstractRdsResultStorage.php)
- generis: [manifest and README](https://raw.githubusercontent.com/oat-sa/generis/master/README.md), [SmoothRdsModel](https://raw.githubusercontent.com/oat-sa/generis/master/core/kernel/persistence/smoothsql/install/SmoothRdsModel.php)
- extension-tao-blueprints: [manifest](https://raw.githubusercontent.com/oat-sa/extension-tao-blueprints/master/manifest.php), [README](https://raw.githubusercontent.com/oat-sa/extension-tao-blueprints/master/README.md), [blueprints.rdf](https://raw.githubusercontent.com/oat-sa/extension-tao-blueprints/master/install/ontology/blueprints.rdf), [taotests.rdf](https://raw.githubusercontent.com/oat-sa/extension-tao-blueprints/master/install/ontology/taotests.rdf), [Service.php](https://raw.githubusercontent.com/oat-sa/extension-tao-blueprints/master/model/Service.php), [Blueprints controller](https://raw.githubusercontent.com/oat-sa/extension-tao-blueprints/master/controller/Blueprints.php)

Opened 2026-11-29 (new), registers and independent:
- [oat-sa/tao-community (Packagist)](https://packagist.org/packages/oat-sa/tao-community)
- [TAO certification (1EdTech register)](https://site.imsglobal.org/certifications/open-assessment-technologies-sa/tao)
- [When will TAO-CE have a complete OSS release? (forum, Mar–Jun 2026)](https://forum.community.taotesting.com/t/when-will-tao-ce-have-a-complete-oss-release/100)
- [TAO release notes thread (forum)](https://forum.community.taotesting.com/t/tao-release-notes/52)
- [TAO Platform (SourceForge reviews)](https://www.sourceforge.net/software/product/TAO-Platform) (independent)

Re-opened and re-verified 2026-11-29 (first opened 2026-11-21): [TAO products and pricing](https://www.taotesting.com/product/); [Item status](https://userguide.taotesting.com/user-documentation/latest/public/item-status); [TAO CE site](https://tao-ce.github.io/tao-ce).

Opened 2026-11-21 (Nov 21 review, kept): [TAO (e-Testing platform), Wikipedia](https://en.wikipedia.org/wiki/TAO_(e-Testing_platform)); [TAO CE gives institutions full control, OpenSourceForU](https://www.opensourceforu.com/2026/01/tao-ce-gives-institutions-full-control-over-digital-assessments/); [August 2026 release highlights](https://userguide.taotesting.com/release-notes/latest/public/2026-08); [Metadata: full workflow](https://userguide.taotesting.com/knowledge-base/latest/public/metadata-full-workflow-from-configuring-to-search); [Best practices for using metadata](https://userguide.taotesting.com/knowledge-base/latest/public/best-practices-for-using-metadata); [Classifying items with metadata](https://userguide.taotesting.com/user-documentation/latest/public/classifying-items-with-metadata); [Connecting learning and assessment through item metadata, blog](https://www.taotesting.com/?p=5086); [TAO full workflow overview](https://userguide.taotesting.com/knowledge-base/latest/public/tao-full-workflow-overview); [Creating a test](https://userguide.taotesting.com/user-documentation/latest/public/creating-a-test); [Importing statistical analysis results](https://userguide.taotesting.com/user-documentation/latest/public/how-to-import-statistical-analysis-results-in-the-); [What is TAO? (site)](https://www.taotesting.com/?p=1747); [TAO Advance datasheet](https://www.accelerate.taotesting.com/hubfs/TAO_Advance.pdf); [Acquisition by Uchida Yoko, Newswire](https://www.newswire.com/view/content/open-assessment-technologies-s-a-agrees-to-acquisition-by-uchida-yoko-22038867); [TAO Studio launch, EIN Presswire](https://www.einpresswire.com/article/947732003?promo=4400); [OAT and ACER PISA 2025 award, ACER](https://ausawards.acer.edu.au/au/news/article/oat-and-acer-win-best-international-implementation-award-for-pisa-2025-at-the-2026-e-assessment-awards); [OAT to partner with ACER for PISA 2025, blog](https://www.taotesting.com/blog/open-assessment-technologies-to-partner-with-acer-to-develop-a-state-of-the-art-assessment-platform-for-oecd-pisa-2025/); [Open source research projects](https://www.taotesting.com/community/open-source-research-projects/); [Accessibility standards in online assessment](https://www.taotesting.com/accessibility-standards-in-online-assessment/); [G2](https://www.g2.com/products/tao-testing/reviews); [Capterra](https://www.capterra.ca/software/145797/tao-platform); [GetApp](https://www.getapp.com/education-childcare-software/a/tao-platform/); [oat-sa/package-tao, GitHub](https://github.com/oat-sa/package-tao); [oat-sa/tao-community, ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2Foat-sa%2Ftao-community); [TAO Community Forum](https://forum.community.taotesting.com/); [Getting started after installing TAO CE, forum](https://forum.community.taotesting.com/t/getting-started-after-installing-tao-community-edition/75).

Failed: GitHub API (403, repository access not enabled for this session); repo.packagist.org JSON (proxy refused); raw-file 404s for guessed paths (tao-ce INSTALL.md, several taoRevision and taoBlueprints model paths); body text of the Item history KB page and the Studio Settings, Content organization and Quality and evaluation parent pages (navigation only).
