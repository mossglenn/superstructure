Snapshot as of 2026-12-10. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#87619919-eab4

# Review: Credential Engine CTDL and the Credential Registry

Credential Engine (US nonprofit) · as of 2026-12-10 · reviewer Claude · Light · 9. QA, evidence, standards and analytics (standards and credentials lens) · basis: desk research and code reading; hands-on no; Amos's notes no · sources opened: 12 pages + 2 repositories · evidence tier B (primary docs plus code; no independent sources)

**Expected idea:** "Credential and competency definitions published with registry IDs (CTIDs) and a definition lifecycle, the definition-side registry Open Badges lacks (P-50, P-96)." · **Held?** partly. CTIDs and lifecycle vocabularies exist, but the rule for when an edit needs a new CTID is the publisher's call, and the project's own docs disagree on it. · **Matches queue description?** yes

## 1. What's different here

- **Three kinds of change are named, but their boundary is contested (Extends P-52).** CTDL separates (a) an update under the same CTID, (b) a new version, linked by `latestVersion` / `previousVersion` / `nextVersion` plus `versionIdentifier`, with `ceasn:isVersionOf` for competencies ("Changes in version imply substantive changes in content"), and (c) outright replacement, `supersedes` / `supersededBy`, where the replaced resource "is not simply an older version" and the two have different CTIDs (schema, Dec 2026 release). The sources disagree on (a) versus (b). The schema's CTID definition says the CTID "is the equivalent of a version identifier… each [version] must be assigned its own CTID". The Registry handbook (updated 7 Jun 2023) says "the CTID stays with your data as it evolves through updates and new versions", "a CTID is not the same as a version number", and a new CTID is needed only for "a new entity… that cannot be substituted for the previous one". CASE has one rule (a new ID on substantive change, P-52). CTDL has the vocabulary for that rule, but its two governing documents contradict each other, and no code checks either reading.
- **Third-party crosswalks as owned, versioned records with explicit "no match" rows (Extends P-110; new element: NoMatch rows; also contrasts P-65).** P-110 already carries the core, alignment as a separately governed record editable without touching either endpoint (CourseLeaf CIM, tier C). CTDL adds three things: cross-party ownership, version and supersession links, and a judged-absence value. `ceterms:AlignmentMap` holds `AlignmentObject`s (sourceNode, targetNode, alignmentType from {ExactMatch, CloseMatch, BroadMatch, NarrowMatch, RelatedMatch, NoMatch}, alignmentDate, weight, plus copied sourceNodeName / targetNodeName). It is a top-level resource with its own CTID, owner, required `lifeCycleStatusType` and `publicationStatusType`, approvedBy, versions and supersession. Its purpose is to let parties "assert sets of alignments between already existing entities created by themselves or other parties" (profile, Dec 2026). It came from the Qualifications Frameworks task group (2024–2025), and the SCQF→EQF example records `NoMatch` for levels 1–2 as a stated judgement, not a gap. The `NoMatch` concept itself is marked "unstable". A framework owner's own competency-to-competency alignments, by contrast, are bare properties (`ceasn:exactAlignment`, `major`, `minor`, `narrow`, `broad`, `prerequisiteAlignment`) with no date, author or identity.
- **Dated membership in bottom-up collections (Extends P-75).** A framework is built "top-down as a whole". A `ceterms:Collection` is "bottom-up" (handbook), for example a skills library of rich skill descriptors (RSDs) drawn from many frameworks (the RSD example comes from the schema repo's Contextualized-Competency-Statements readme, not the handbook), and must carry a lifecycle status (profile). `CollectionMember {proxyFor, startDate, endDate}` dates the membership itself, so an item can leave a collection without being retired. The handbook says to use it only when dates are needed.
- **Most instructive failure (dated removal; lineage note, since no reason is stated): signatures removed, so authenticity rests on accounts.** Envelopes once carried a JWT-signed resource plus a `resource_public_key` (RS256, still documented in the walkthrough). Two signing paths existed. The publish API signed "on behalf of" an organization with a per-organization key pair the registry held (encrypted private key in `key_pairs`). The legacy envelope API accepted JWTs the publisher signed with its own key. The registry removed signing from the publish API and the key-pair model on 6 Jul 2025 (commit "(#809) Remove resource encoding from self-publish API", #811, which also made both columns nullable). It removed the signed-envelope endpoints and validators and dropped both columns on 12 Sep 2025 ("(#859) Remove encoded resources", #898; migration dated 29 Aug 2025). It dropped the `key_pairs` table on 19 Mar 2026 as "Remove obsolete FKs" (#1008; migration dated 10 Mar 2026). The publish endpoint's description still says it "signs the resource on behalf of an organization" (from code). Open Badges went the other way and dropped hosted, mutable definitions for signed awards (R-79).

*Forcing question:* if CTDL disappeared, the lost idea would be the **owned crosswalk record**: a third party's alignment judgements, including "no match", published as a versioned, lifecycle-bearing record separate from both frameworks.

## 2. Snapshot

CTDL is an RDF/JSON-LD vocabulary family (CTDL for credentials, organizations, learning opportunities and assessments; CTDL-ASN for competency frameworks and rubrics; QData for outcomes) with about 1,000 terms in the merged CTDL schema alone. The Credential Registry is an open Rails service that stores each published `@graph` in an envelope keyed by the main resource's CTID, keeps server-side revisions and serves resources, graphs and envelopes by CTID.

## 3. Baseline check (type 9, standards sub-area)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Deterministic checks with reason codes | partial | Publish validates against JSON schemas and the Minimum Data Policy (HTTP 422 with errors, from code); SHACL shapes and per-class profiles (required / recommended / optional) ship in the schema repo (Dec 2026). Errors are about structure, not design. |
| Typed, directional relations between objectives as records | partial | CTDL-ASN alignments are typed and directional but are **properties, not records** (no ID, date or provenance). AlignmentMap / AlignmentObject are records. This partly counters the "4 of 4" line: 4 full, 1 partial of 5. |

**Usually missing items checked**
- Stable IDs to key results on: **partial**. Each competency, framework, rubric and credential has a publisher-minted `ce-` + UUID v4 CTID, and the publisher must store it ("You will not be able to update or remove records in the Registry without the CTID!", handbook). The CTID URI resolves to the *latest* data, alignments (`targetNode`) point to that floating URI, and the re-key rule is contested (section 1). Registry revisions exist (`/revisions/:id`, paper_trail) but have no ID that data can cite.
- Semantic conformance: **missing**. Validation checks presence and shape. Nothing checks version links, supersession, or whether a substantive edit got a new CTID. No certification program for publishers was found.
- Persistent finding history: not applicable (no finding model).

**Beyond baseline:** the owned crosswalk record (section 1); dated collection membership; three status vocabularies (below).

**Lens applied:** depth went to identity, versioning, lifecycle, alignment and the registry envelope. Governance in one line: CTDL changes follow a published "significant update" policy, with 8–12-week task groups, Advisory Group review, a comment period, then term changes with per-term change history and Stable / Unstable / Pending / Deprecated status (project says). There is no external standards body and no conformance certification.

## 4. Facts

- **Maturity:** CTDL since 2016 (the earliest vocabulary files are dated 2016-09-07); registry in production since Dec 2017. Schema repo active (last commit 8 Dec 2026, which added registry profiles); registry repo active (8 Dec 2026).
- **Output standards:** JSON-LD (`@graph`), RDF (Turtle in older files), SHACL; CTDL is a named Open Badges 3.0 alignment target type (prior review). Mappings to schema.org and LRMI `alignmentType` (owl:equivalentProperty).
- **Source format and openness:** CTDL under CC BY 4.0; the registry is open source (Apache-licensed Rails, GitHub `CredentialEngine/CredentialRegistry`); publishing needs an approved account and API key; reading is open.

## 5. Data model

```
Envelope {envelope_id (UUID), envelope_ceterms_ctid, envelope_ctdl_type,
          organization (owner), publishing_organization (third party), publisher,
          resource_publish_type primary|secondary, secondary_publisher,
          publication_status full|provisional (from adms:status),
          processed_resource: JSON-LD {@id .../graph/<ctid>, @graph[...]},
          deleted_at (soft delete), versions[] (paper_trail)}            -- from code
  resource_public_key, resource (signed JWT)  -- signing removed from publish API 2025-07-06; columns
     dropped 2025-09-12; registry-held key_pairs table dropped 2026-03-19 (from code)

CompetencyFramework {ctid*, name*, description*, inLanguage*, publisher*,
   hasTopChild[], publicationStatusType (Draft|Published|Deprecated),
   isVersionOf, latestVersion/previousVersion/nextVersion, versionIdentifier,
   dateValidFrom/Until, derivedFrom, alignTo}                          -- documented (profile)
Competency {ctid*, competencyText*, isPartOf* -> Framework, isChildOf/hasChild,
   isTopChildOf, codedNotation, listID, weight,
   exact|major|minor|narrow|broad|prerequisiteAlignment -> Competency (bare properties),
   isVersionOf, latest/previous/nextVersion, publicationStatusType}   -- documented
   (published inside the framework's @graph; resolvable by its own CTID) -- from code + example
Collection {ctid*, lifeCycleStatusType*, ownedBy*, hasMember[] | CollectionMember
   {proxyFor, startDate, endDate}}                                     -- documented
AlignmentMap {ctid*, ownedBy*, publisher*, publicationStatusType*, lifeCycleStatusType*,
   compares[], hasPart[] -> AlignmentObject {sourceNode, targetNode, sourceNodeName,
   targetNodeName (copied text), alignmentType (ExactMatch|CloseMatch|BroadMatch|NarrowMatch|
   RelatedMatch|NoMatch; NoMatch "unstable"), alignmentDate, weight},
   approvedBy, supersedes/supersededBy, versions}                       -- documented (profile, class files)
Course | LearningOpportunity | AssessmentProfile | Credential
   teaches / assesses / targetCompetency -> Competency | CredentialAlignmentObject
     {targetNode (URI), targetNodeName (copied text), framework, frameworkName,
      alignmentDate, weight}
   requires -> ConditionProfile {targetCompetency, ...} (same array = AND;
     alternativeCondition = OR)                                          -- documented
Rubric {ctid*, publicationStatusType*, lifeCycleStatusType, hasRubricCriterion,
   hasRubricLevel, versions}                                             -- documented
Status vocabularies: ceasn publicationStatus (frameworks, competencies, rubrics);
   credentialStatusType ⊂ lifeCycleStatusType (Active, Ceasing, Deprecated,
   Probationary, Suspended, TeachOut) for credentials; lifeCycleStatusType
   (Active, Ceased, Ceasing, Developing, Suspended, TeachOut; "unstable") elsewhere -- documented
```

- **Identity:** a publisher-minted CTID survives renames and re-publishing; the registry updates an existing envelope when the same organization republishes the same `@id` (from code). Bulk upload instead matches rows by the publisher's **External Identifier**, and "a later upload replaces what's there, including any changes made by hand in between" (guidance, Oct 2026).
- **Versioning:** the registry keeps every envelope revision, but data can't cite one, and CTID URIs float to the latest. A credential or course aligned to a competency therefore points to whatever that competency says today, unless the publisher minted a new CTID (P-38 gap).
- **Lifecycle:** competencies get `Deprecated` ("superseded or its use otherwise disfavored"), not an end date. Credentials get six states, including TeachOut. Most lifeCycle concepts are marked "unstable". A 2016 draft status scheme had a "Superceded" concept; supersession is now a relation (lineage note, not a dated reversal).
- **Granularity:** competencies are separate resources but are republished as one framework graph, so editing one competency means reapproving and republishing the framework (inferred from the envelope model and the guidance line "Every time a published record is edited, it has to be approved and published again").
- **Design context:** learning opportunities and assessments link to competencies by `teaches` / `assesses` / `targetCompetency`, optionally through an alignment object that copies the target's name. That copy is a drift point (P-98, Claude's inference).

## 6. How it works (beyond baseline)

Three publishing routes (handbook): manual entry in the Publisher (the competency editor offers "copy competency" or "link competency" when reusing a found competency; the guide doesn't define either), spreadsheet bulk upload (CSV per type, "start with the records other records point to"), and the Registry Assistant API. Third-party publishing goes through account delegation (`published_by`, primary or secondary publish type, a Secondary-Token header), not shared keys. Delete is a soft delete with `include_deleted` queries, and ownership can be transferred per CTID (from code).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Links by CTID URI always see the latest; "copy" is the alternative in the editor (semantics undocumented). No notice to dependents. |
| Updating a delivered course (and learner progress) | Not applicable; definitions only. Republishing overwrites the visible record, and revisions stay server-side. |
| Localization and variants | Language maps on text fields (`{"en-us": …}`); no variant records. |
| Identity of items and records | Publisher-minted CTID; External Identifier for bulk matching; envelope_id per record. |
| How AI writes reach content | Not applicable in the registry. Credential Engine has an AI policy for publishing (draft v1.0, 6 Sep 2024; not opened). |
| How review or sign-off binds to content | The publisher "approves" a framework, which publishes it and notifies Credential Engine; the approval isn't recorded against a revision. AlignmentMap can carry `approvedBy` (an agent, not a revision). |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Change: one-off vs persistent rule | Publisher decides per change: update, version or supersede | Fits messy real-world credentials | Contradictory guidance; consumers can't tell a meaning change from a typo fix | Schema CTID definition vs 2023 handbook |
| Reuse: copy vs link | Both offered; links float to the latest | Live reuse across publishers | No pin, so meaning drifts under alignments | Competency editor guide; CTID URI resolution |
| Design context: drawn vs computed alignments | Drawn, two tiers: inline properties (owner) and owned AlignmentMap records (anyone) | Third-party judgements carry ownership and lifecycle | Owner-side alignments carry no provenance; two models to consume | Profiles, QF example |
| Trust: signed vs hosted | Hosted, account-authenticated (since Jul 2025) | Simpler publishing; no key management | No verifiable proof of publisher in exported data | Commits 2025-07-06 (#811), 2025-09-12 (#898), 2026-03-19 (#1008) |
| Bulk import policy | Match on External Identifier, last upload wins | Simple re-sync from source systems | Silently erases hand edits made in the Publisher | Bulk upload guidance, Oct 2026 |

## 8. Reversals and removals

- **Lineage note (dated removal, no stated reason; demoted from a proposed reversal at verification): signed envelopes removed.** Three dated steps, from code. (1) 6 Jul 2025: "(#809) Remove resource encoding from self-publish API" (#811) stopped the publish API signing with the organization's registry-held key, removed the `KeyPair` model and made `resource` and `resource_public_key` nullable. The migration file is dated 11 May 2025 but was merged in July. (2) 12 Sep 2025: "(#859) Remove encoded resources" (#898) removed the signed-envelope API paths (`RsaDecodedToken`, `OriginalUserValidator`) and dropped both columns (migration dated 29 Aug 2025). (3) 19 Mar 2026: "Remove obsolete FKs from organizations table" (#1008) dropped `key_pairs` (migration dated 10 Mar 2026). The commits carry no message body and issues #809 and #859 weren't readable, so no reason is stated, which keeps this a lineage note under the review rules. Claude's read: for the publish API, the registry signed with keys it held, so that signature proved nothing the account system didn't. The legacy envelope path did carry publisher-held signatures, and those are gone too. Keycloak token authorization landed a week after step 1 (13 Jul 2025, "(#775) Authorization with Keycloak access tokens", #835), consistent with trust moving to accounts (Claude's inference). The cost is that exported records carry no proof of origin, the opposite of Open Badges' R-79. The walkthrough doc still describes RS256 signing.
- **Lineage note:** a "Superceded" status concept in the 2016 draft scheme was replaced by `supersedes` / `supersededBy` relations (undated).
- **Change-history sources checked:** registry git log (100 commits, Dec 2026 back to 2025) and db/migrate; schema repo git log (50 commits) and its `deprecated/` folder. credreg.net term-history pages and the releases page could not be fetched (see Gaps).

## 9. Against Amos's problem list

- **3 / 6 (SMEs can't see alignment; review means reverse-engineering design thinking):** AlignmentMap shows the record shape for publishing a reviewable judgement set, NoMatch rows included. Owner-side CTDL-ASN alignments don't.
- **8 (objectives unused in spreadsheets):** CTDL is a ready export target for objectives as linked records, with `teaches` / `assesses` from activities and assessments.
- **4 (handoff isn't standard):** CTDL-ASN plus CTIDs is the US workforce handoff format for competencies; CaSS already exports it (P-70).
- **1f / 7 (lock-in; exported assets aren't editable):** open schema and open data; the bulk path overwrites edits made elsewhere.

Nothing notable on: 1a–1e, 1g, 2, 5, 9, 10.

## 10. Distribution and standing

Distribution runs through state and regional partnerships and federal programs, not tools. A state roster page lists registry counts by state, for example Georgia "over 7,000 credentials", Florida over 10,000 and Tennessee "more than 1,000 Competency Frameworks" (credentialengine.org, read Dec 2026). No national total of published records was found; the 1.85 million figure in Counting Credentials 2025 counts US credentials, not registry records. Its standing comes from state policy mandates and Workforce Pell guidance (a Model Workforce Pell Data Framework with bulk templates), not from schema quality (Claude's inference).

## 11. What users say

Not researched (Light).

## 12. Implications for SuperStructure (all Claude's leans)

**Pattern cards:** none new after verification. The owned crosswalk record is retagged as an addition to P-110 (cross-party, versioned form plus explicit NoMatch rows). Additions to P-110, P-52, P-70, P-75, P-50, P-12 and P-38.

**Pitfalls**
- Shipping a vocabulary for versions without one rule for when to re-key. CTDL has `latestVersion`, `isVersionOf` and `supersededBy`, and its documents still disagree. Armature should pick one rule and check it.
- Floating references in alignments. If Armature exports objectives with CTIDs, a reworded objective under the same CTID silently changes what every aligned credential claims.
- Last-upload-wins bulk sync erasing edits made in a UI.

**Feature scope candidates**
- Mint `ce-` + UUID v4 CTIDs on objective and competency records at creation, stored as a field · tier lean: Later, designed for in v1 · avoids CaSS's per-framework derivation (P-70), and the handbook says CTIDs must be stored by the publisher.
- CTDL-ASN export (framework, competencies, `teaches` / `assesses` from activities and assessments) · Later · a standard handoff for problem 4; depends on the identity rule.
- An edit classifier on objectives: in place / new version (new ID plus `previousVersion`) / supersede · Later, designed for in v1 · maps directly onto CTDL's three terms and CASE's rule.
- Alignment maps as owned records with NoMatch · Open · lets reviewers record "checked, no match" separately from "not yet mapped".

**ADR candidates:** cite the existing "Objective identity and editions" (Armature): new evidence that a version vocabulary without an enforced re-key rule fails. Cite "CASE import" (now CASE / CTDL import-export, Armature). New: "Export identity for external registries" (tool): whether CTIDs equal Armature IDs or are a mapped column.

**Open questions (new evidence)**
- "ONE validity mechanism…": CTDL implements option (c), re-key on meaning change, only as guidance, and contradicts itself; option (b) has no counterpart.
- "Approval of alignment links themselves": AlignmentMap gives approval and lifecycle to an alignment *set*, not to each link.
- "Evidence as signed claims vs results keyed to alignments": a production registry dropped signatures in favour of account trust (lineage note, dated 2025–26, no stated reason).
- "Computed vs drawn alignments": all drawn, with explicit NoMatch.

## 13. Gaps

- credreg.net term pages, term-history JSON, the releases page and the CTDL-ASN handbook and terms failed to fetch (the proxy refused credreg.net from the shell, and WebFetch got client errors). Three credreg pages were read from stored copies (registry handbook, CTID page, CTDL handbook). Term dates (when AlignmentMap, CollectionMember and lifeCycleStatusType were added, and any deprecations) are therefore unverified; AlignmentMap is dated only from the QF folder (Oct 2024) and the Jul 2025 QF announcement.
- Whether the schema's CTID definition or the 2023 handbook reflects current practice is unverified; no example of a re-keyed competency was checked in live data.
- No live registry queries (credentialengineregistry.org and apps.credentialengine.org were refused), so there are no counts of published competencies or frameworks and no check of revision endpoints in use.
- What "copy competency" vs "link competency" does is undocumented.
- The reason for the signature removal is not stated (issues #809 and #859 not opened; GitHub API refused; commit messages have no body).
- No accounts, no hands-on use; no independent practitioner sources.

## 14. Sources (accessed 2026-12-10)

- Registry handbook, credreg.net/registry/handbook (stored copy, updated 7 Jun 2023): https://credreg.net/registry/handbook
- CTID page (stored copy, updated 20 Jul 2021): https://credreg.net/ctdl/ctid
- CTDL handbook (stored copy, three segments): https://credreg.net/ctdl/handbook
- Credential Engine blog, CTIDs (2 Aug 2023): https://credentialengine.org/2023/08/02/simplifying-credential-data-management-using-credential-transparency-identifiers-ctids/
- Guidance, Competency Frameworks / Collections tag: https://guidance.credentialengine.org/tag/competency-frameworks-collections
- Competency Editor Instructions PDF (Oct 2023): https://guidance.credentialengine.org/wp-content/uploads/2023/11/Competency-Editor-Instructions.pdf
- Guidance, Get started with bulk upload (modified 30 Oct 2026): https://guidance.credentialengine.org/get-started-bulk-upload/
- Counting Credentials 2025 news release with state roster (9 Dec 2025): https://credentialengine.org/2025/12/09/new-report-finds-1-85-million-credentials-and-opportunities/
- Schema repository (git clone of CredentialEngine/vocabularies → Schema-Development; merged CTDL schema, CTDL-ASN split properties, Profiles, QualificationsFramework example, Contextualized-Competency-Statements readme, deprecated/ folder): https://github.com/CredentialEngine/Schema-Development
- Registry repository (git clone; envelope model, publish interactor and API, revisions and graph endpoints, migrations 20250511, 20250829, 20260310, walkthrough doc): https://github.com/CredentialEngine/CredentialRegistry
- Search-result pointers used only to find pages (not cited as evidence): CTDL Advisory Group and significant-update-policy pages; Task Group archive.
- Failed: credreg.net/ctdlasn/terms, /ctdl/terms/ctid, /ctdl/releases, /ctdlasn/handbook (client error); credentialfinder.org (client error); credentialengineregistry.org and apps.credentialengine.org (proxy refused); ecosyste.ms (proxy refused).


## Verification

Verified 2026-12-10 by a separate agent: 30 claims checked; 4 corrected, 1 softened; 2 retags (the crosswalk card folded into P-110; signature removal demoted to a lineage note for lack of a stated reason).
