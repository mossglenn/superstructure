Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#de393421-1438

# Review: OpenSALT and CASE 1.0/1.1


OpenSALT (Public Consulting Group, MIT licence) with the 1EdTech CASE 1.0/1.1 specification it implements · as of 2026-11-29 · reviewer: Claude · depth: Light · tool type: 9. QA, evidence, standards and analytics (standards lens) · basis: desk research, spec and implementation guide plus OpenSALT source code; hands-on: no; Amos's notes: no · 24 web pages and 14 source files opened (10 searches) · evidence tier: A for CASE (spec, guide, certification guide, third-party LMS pages), B for OpenSALT (code only; its docs site redirect-loops)

**Expected idea:** CASE items carry stable UUIDs and typed associations (isChildOf, exactMatchOf, precedes) published as a framework package: what a design tool must emit to conform. · **Held?** yes, and more: the spec's best-practice guide draws an explicit line between editorial edits (same GUID) and substantive change (new GUID, old item end-dated, `replacedBy` edge), and now tells derived frameworks to alias original GUIDs rather than copy. The certification guide describes tests of required fields and endpoints and says nothing about these semantics · **Matches queue description?** partly. OpenSALT now describes itself as a "Learning and Employment Record (LER) registry platform", not a framework editor (README, develop branch)

## 1. What's different here

1. **Meaning change mints a new ID; the old item is end-dated and linked by `replacedBy` (Extends P-52, with P-50).** The CASE 1.1 guide says "Current best practice is to never change an entity's identifier once it is established"; for deprecation "DON'T delete the CFItem, set statusEndDate"; for a substantive change create a new CFItem with a new GUID, deprecate the old one and "Ideally include a replacedBy association" from old to new. Editorial fixes keep the GUID and update `lastChangeDateTime`, and the guide asks for the CFDocument's `lastChangeDateTime` to be updated whenever anything in the framework changes (documented); that consumers use it to detect changes is Claude's inference. The core rule (re-key on meaning change, keep the ID for cosmetic fixes) is P-52's; keeping the retired item is P-50's. What CASE adds to P-52 is the missing link: the old item survives, end-dated, with supersession as a typed edge (`replacedBy`, inverse `replaces` in OpenSALT, from code), which answers P-52's limit "the link to the previous translation is lost" and P-50's "no crosswalk". It is guidance, not enforced: nothing checks that a substantive edit got a new GUID.
2. **Hierarchy is association records, so a derived framework can alias nodes by their original IDs (Extends P-02, related P-70; reversal R-69).** `isChildOf` rows with `sequenceNumber` carry the tree; items have no parent field (documented; from code). For a framework built from another, the guide says "The new best practice for this use case is to *not* create a new CFItem at all": framework B should "alias" A's items "(with their original GUIDs)" via `isChildOf` associations, and each such association should carry `extensions.sourceDocumentIdentifier` and `extensions.sourceDocumentURI`. Within one framework, a reswizzled duplicate gets a new GUID with `extensions.sourceItemIdentifier` pointing to the original. Reference-instead-of-copy is P-02's mechanism (and P-70's "referenced, never duplicated" across instances); CASE applies it to objective frameworks across publishers, with the source document recorded on the edge. OpenSALT's `copyToLsDoc` clones each item with a fresh UUID v1 and, by default, an `exactMatchOf` edge back (from code; whether the UI also offers a no-copy alias path was not traced), and the OpenSALT-based CASE Network manual (Summer 2021) tells users to remove the Exact Match Of associations that are "artifacts of the copying process", one at a time.
3. **Mirroring another CASE server is whole-package replace, read-only, with an identifier-conflict refusal (Extends P-70).** A mirrored framework is polled, its CFPackage compared with the last successful fetch, and on change re-imported in full; mirrored documents fail `canEdit()`; if a local framework already has the same identifier, the mirror stops with `identifier_conflict` (from code, `MirrorFramework.php`). Lineage across servers rests on the publisher's GUIDs, not an agreed human key.

**Most instructive failure (R-70; `develop` branch as read 2026-11-29, introduction date not traced):** OpenSALT's spreadsheet round trip contradicts the spec's lifecycle. The workbook has three sheets (CF Doc, CF Item, CF Association); hierarchy comes from a dotted `smartLevel` column; item rows match only by UUID within the document, and a blank UUID (with a full statement) or an edited UUID creates a new item, while the original is then treated as omitted. After import, every existing item and association **not in the sheet is deleted, children first** (`checkRemovedItems` → `removeItemAndChildren`, which removes the item's associations and calls Doctrine `remove`; no soft-delete found). The CF Doc sheet carries status dates, but the CF Item sheet has no `statusStartDate`/`statusEndDate` columns, so a spreadsheet editor cannot deprecate an item; dropping a row deletes it (from code). Open edX refuses destructive imports (P-70); the CASE guide says don't delete.

## 2. Snapshot
CASE (1EdTech; 1.0 July 2017, 1.1 public 2 Apr 2025) is the standard for publishing standards and competency frameworks as JSON; OpenSALT was its first certified provider and consumer and ran CASE Network 1 (2019). State agencies (Georgia first, North Dakota's case.nd.gov on 3.2.3) and publishers are the users; CASE Network 2 moved to Common Good Learning Tools' Standards Satchel in Nov 2023.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Deterministic checks with reason codes | Partial | Mirror error types (`general`, `identifier_conflict`); 1EdTech conformance test suite for transport |

Beyond baseline: stable UUID identity with network-resolvable URIs; typed, inverse-named relations as records; dated item status. Usually missing, found: **stable IDs to key results on: shipped** (UUID per document, item, association, rubric; never changed by rule). **Persistent finding history: missing.** Lens applied: depth on identity, association types and revision rules; governance in a line (section 10).

## 4. Facts
- **Maturity:** 5,013 commits on `develop`, 44 stars; last tagged release 3.2.0 (19 Sep, year not shown; PHP 8.2/Symfony 6.3 implies 2023); `develop` has moved to PHP 8.4, FrankenPHP and an unreleased 3.3 upgrade note, so work continues untagged.
- **Output:** CASE 1.0/1.1 JSON, CASE JSON-LD binding (3.1), Excel; mirrors other CASE servers over OAuth client credentials.

## 5. Data model

```
CFPackage [documented]  exactly 1 CFDocument + CFItems + CFAssociations + CFDefinitions + CFRubrics
CFDocument / LsDoc [documented; code]  identifier (UUID), uri (network-resolvable; OpenSALT stores "local:<uuid>"),
  creator, title, version (free text), adoptionStatus (OpenSALT: Private Draft|Draft|Adopted|Deprecated;
  1.1 guide: Implemented replaces Adopted, Retired replaces Deprecated), statusStartDate, statusEndDate,
  lastChangeDateTime, frameworkType (1.1; open field, CourseCodes the only value the guide defines), caseVersion "1.1", extensions (1.1)
  OpenSALT: canEdit() only in draft statuses and only if not mirrored; mirroredFramework -> Mirror\Framework
CFItem / LsItem [documented; code]  identifier (UUID v1 minted), uri, fullStatement (Markdown/LaTeX in 1.1),
  humanCodingScheme (mutable human code), listEnumeration, CFItemType (+ hierarchyCode), educationLevel,
  conceptKeywords, subject/subjectURI (1.1), language, statusStartDate, statusEndDate, lastChangeDateTime, extensions
  OpenSALT-only: discriminator kind default|job|course|assessment|credential|organization|identifier|public_key
  OpenSALT DB: unique (identifier, documentIdentifier), not global [code]
CFAssociation [documented; code]  identifier, associationType in {isChildOf, isPeerOf, isPartOf, exactMatchOf,
  precedes, isRelatedTo (default), replacedBy, exemplar, hasSkillLevel, isTranslationOf (1.1), ext:* (treat as isRelatedTo)},
  originNodeURI/identifier, destinationNodeURI/identifier, targetType (1.1; non-CASE targets allowed),
  sequenceNumber, CFAssociationGroupingURI, notes (1.1)
CFRubric -> CFRubricCriterion -> CFRubricCriterionLevel (distinct performance values); rubric 1:1 to a CFItem [documented]
OpenSALT ChangeEntry (user, doc, changed_at, description, changed JSON) [code]
```

- **Enables:** caching by URI with refresh by `lastChangeDateTime`; crosswalks as ordinary associations across documents, even to non-CASE targets (1.1 `targetType`); reuse of another framework's items without copies.
- **Prevents:** knowing whether a revision was editorial or substantive from data alone; the line is guidance, and `version` has "no established best practice".
- **Prevents:** stating which edges a framework revision invalidated; associations carry no validity or judged-at revision (contrast P-60, P-61).

## 6. How it works
- **Authoring model:** tree editor plus a drag-across association builder between two frameworks (CASE Network manual, 2021); spreadsheet and CASE JSON import. No rules or checks read associations.
- **Localization:** `isTranslationOf` (1.1) with no usage guidance; `language` per item.

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Identity: publisher GUID ↔ agreed human key | GUID; human code mutable | Merges across servers without negotiation | Independently digitized copies of one standard never match (the problem P-70 avoids) | Guide; mirror code |
| Reuse: copy ↔ alias | Spec moved to alias; OpenSALT copies | Fewer duplicate items | Aliases depend on the source server staying up | Guide; `LsItem.php` |
| Conformance: transport ↔ semantics | Fields and endpoints | Low bar to certify | The guide describes no tests of `replacedBy`, status dates or association types, and says certification doesn't guarantee interoperability for all features | Cert guide |

## 8. Reversals and removals
- **adoptionStatus vocabulary renamed (R-68).** The CASE 1.1 guide says "Implemented" replaces "Adopted" and "Retired" replaces "Deprecated", with legacy values treated as equivalent; the same guide's K-12 versioning table still uses Draft/Adopted/Deprecated, and OpenSALT's code still enumerates Private Draft/Draft/Adopted/Deprecated. The guide notes that "the CASE spec does not delineate a fixed vocabulary for the CFDocument.adoptionStatus property". Lesson (Claude's read): a lifecycle state left as free text drifts between spec, guide and implementations (pairs with R-14).
- **Copy-with-exactMatch gave way to aliasing (R-69).** OpenSALT and CASE Network 1 practice (2021 manual) versus the 1.1 guide's "new best practice" (guide final with 1.1, Apr 2025; exact date of the change unverified). Lesson: copies that point back still duplicate identity; reference the original ID.
- **Position change:** CASE Network moved off OpenSALT to Standards Satchel (9 Nov 2023; stated: ELA/math only, dated interface). OpenSALT's README now calls it an LER registry, with item kinds for credentials, jobs and public keys in code; date unverified.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives sit unused in spreadsheets | Turns standards into addressable records with URIs; the spreadsheet path is destructive | Code; guide |
| 10 | Syllabus drifts from activities | 1.1 `frameworkType` course codes let course catalogs be CASE frameworks | 1EdTech, 2 Apr 2025 |

Nothing notable on: 1a–1g, 2–7, 9.

## 10. Distribution and standing
- **Channel:** public mandate and consortium. Official conformance needs CASE Service Alliance membership (cert guide); consumers need only getCFPackage or getCFItem; providers 11 GET endpoints under `/ims/case/v1p1`.
- **LMS consumption (independent):** Canvas gets state standards from Academic Benchmarks, no CASE mention (undated); Schoology holds no CASE certification (directory, Nov 2026); Moodle's MDL-74008 is unresolved and unassigned (13 votes); D2L's import help shows nothing on CASE.

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** no new cards after verification; extends P-52 (supersession edge), P-02 (cross-framework aliasing), P-70, P-50, P-65; reversals R-68 to R-70.
- **Pitfalls:** import that deletes what the file omits; minting new IDs on copy; status as free text.
- **Feature scope:** CASE consumer import (CFPackage → objective records keeping identifier, URI, lastChangeDateTime; `replacedBy` and end dates surfaced as findings) · Later, designed for in v1 · the identifiers must be kept from the first import. CASE provider export of a course's objectives · Later.
- **ADR candidates:** evidence for the existing CASE, framework-identity and lifecycle-state candidates (added to the main tab).

## 13. Gaps
- No hands-on use. OpenSALT's user manual (opensalt.readthedocs.io → docs.opensalt.org) redirect-loops, and GitHub tree, commits and API were blocked, so UI behaviour, association-edit permissions on adopted documents and commit dates are unverified.
- The CASE information model pages truncated before the data-class tables; required/optional multiplicities and the association-type definitions come from the guide and OpenSALT code, not the IM.
- Not traced or verified: whether OpenSALT's UI shows `replacedBy` or end dates, whether its change log is user-visible, PowerSchool's CASE certification, D2L's CASE import.

## 14. Sources
All accessed 2026-11-29.
- [CASE v1.1 specification overview](https://www.imsglobal.org/spec/case/v1p1)
- [CASE Service v1.1 Information Model (imsglobal)](https://www.imsglobal.org/sites/default/files/spec/case/v1p1/information_model/caseservicev1p1_infomodelv1p0.html) (truncated)
- [CASE v1.1 Information Model (standards.1edtech.org)](https://standards.1edtech.org/case/specifications/standards/v1p1/im) (truncated)
- [CASE 1.0 Information Model](https://www.imsglobal.org/case-10-specification-information-model) (truncated)
- [CASE 1.1 Best Practice and Implementation Guide](https://standards.1edtech.org/case/guides/standards/v1p1/impl)
- [CASE 1.1 Conformance and Certification Guide](https://standards.1edtech.org/case/specifications/standards/v1p1/cert)
- [New CASE 1.1 standard (1EdTech, 2 Apr 2025)](https://www.1edtech.org/1edtech-article/new-case-11-standard-empowers-educators-to-connect-learning-standards-with-courses)
- [CASE Network launch (1EdTech, 21 May 2019)](https://www.1edtech.org/article/1edtech-consortium-announces-case-network-collaboration-and-no-cost-access-authenticated)
- [CASE Network 2 launch (1EdTech, 9 Nov 2023)](https://www.1edtech.org/1edtech-article/1edtech-and-common-good-learning-tools-launch-major-upgrade-to-database-of-state)
- [CASE Network 2 for institutions (PDF)](https://www.1edtech.org/sites/default/files/media/docs/2024/WBR_CASE%20Network%202%20_Institutions.pdf)
- [CASE Network Documentation: Creating Associations (Summer 2021)](https://www.imsglobal.org/sites/default/files/CASE/CASE%20Network%20Documentation%20-%20Creating%20Associations.docx.pdf)
- [Standards Satchel certification](https://site.imsglobal.org/certifications/common-good-learning-tools/standards-satchel)
- [Schoology certifications](https://site.imsglobal.org/certifications/powerschool-group-llc/schoology)
- [OpenSALT on GitHub](https://github.com/opensalt/opensalt) and [releases](https://github.com/opensalt/opensalt/releases)
- [About OpenSALT, case.nd.gov](https://case.nd.gov/about)
- [PCG: support for the new CASE specification (2017)](https://publicconsultinggroup.com/news-perspectives/support-for-the-new-case-specification-announced)
- [Instructure: Powering Outcomes and Standards, Academic Benchmarks](https://community.instructure.com/en/instructure/discussion/463981/powering-outcomes-and-standards-introducing-academic-benchmarks)
- [D2L: Create, manage and import learning outcomes](https://community.d2l.com/brightspace/kb/articles/4832-import-and-manage-standards)
- [Infinite Campus: Import Standards](https://kb.infinitecampus.com/help/import-standards)
- [MDL-74008 CASE Network integration](https://tracker-old.moodle.org/browse/MDL-74008)
- [Learning Commons Knowledge Graph: academic standards](https://docs.learningcommons.org/knowledge-graph/graph-reference/academic-standards.md)
- OpenSALT source (raw.githubusercontent.com/opensalt/opensalt/develop/…): README.md, UPGRADE_3.2.md, UPGRADE_3.3.md, core/composer.json, core/src/Entity/Framework/LsAssociation.php, LsItem.php, LsDoc.php, LsItemKind.php, IdentifiableTrait.php, ChangedAtTrait.php, CfRubric.php, LsDefItemType.php, Mirror/Framework.php; core/src/Entity/ChangeEntry.php; core/src/Service/MirrorFramework.php, MirrorServer.php, ExcelImport.php, ExcelExport.php; core/src/Repository/Framework/LsItemRepository.php

Failed fetches: opensalt.readthedocs.io and docs.opensalt.org (redirect loop); github.com tree and commits pages (robots); GitHub API (not enabled for this run; repository opensalt/opensalt); imsglobal.org, ecosyste.ms and Packagist via curl (proxy refused); CaseImport.php and Mirror/FrameworkUpdater.php paths (404 or empty).
