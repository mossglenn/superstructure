Snapshot as of 2026-12-11. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#bdff5e5a-e9ba

# Review: Achievement Standards Network (ASN)

Achievement Standards Network (built by JES & Co. with the University of Washington iSchool under NSF awards; owned and run by D2L since 2014; acquisition announced 4 Mar 2014) · as of 2026-12-11 · reviewer Claude · depth Light · tool type 9, QA, evidence, standards and analytics (standards and credentials sub-area; sixth standards review) · basis: desk research, resolver tests by WebFetch on 2026-12-11, a third party's measurement code read from a clone; hands-on no; Amos's notes no · sources opened: 24 pages plus 1 repository (11 more fetches failed); re-checked in verification (2026-12-11): 17 pages re-fetched · evidence tier: A for identity and resolution (ASN's own docs, live records, D2L's API reference, an independent measurement, 1EdTech's registry entry); B for versioning and the vocabulary (2008 DCMI paper and 2015 briefings only; the ASN profile site could not be fetched).

**Expected idea:** URI-keyed standards statements as an alternative to CASE UUIDs: how ASN identity, versions and crosswalks compare, why LMSs (D2L) consume it instead of CASE, and whether ASN states and enforces a re-key rule (a new URI for a substantive change). · **Held?** partly. Identity is a URI per statement, and D2L still keys ASN outcomes by it. ASN states no re-key rule: versioning is per document, and the 2008 paper lists statement versioning as future work. The more instructive finding is about the URI itself: the declared persistent form no longer resolves, while the same statement number does under D2L's host. · **Matches queue description?** yes. (Correction made in verification: the queue row carries no 404 claim. The "all 67,141 return 404" claim comes from an independent census found during research, and it holds only for the legacy JES host that the PURLs still point to.)

## 1. What's different here

1. **The persistent identifier went through three host forms, and the declared one is the broken one** (New, P-164; most instructive failure). ASN minted statement URIs under a PURL namespace, `http://purl.org/ASN/resources/S…`, so that hosting could move (2008 paper, which gives the PURL form but no reason for choosing PURLs; 1EdTech GUID-provider entry, which still gives a PURL example and lists `asn.jesandco.org` as the website). Hosting did move: D2L serves records at `asn.desire2learn.com`. Live JSON for S1143480 (fetched 2026-12-11) uses the D2L URL as the RDF subject, while a separate `asn:identifier` property still declares the PURL. An independent census (Tesseract Semantics, 16 Aug 2026) found that the PURL redirects to `asn.jesandco.org`, which returns 404. The census also reports that the schema and vocabulary PURLs were re-pointed and still return 200: `/ASN/schema/core/` to an S3 bucket named `jestaticd2l`, and `/ASN/scheme/ASNEducationLevel/` via `elastic1.asn.desire2learn.com` (independent; not re-checked first-hand, since every purl.org fetch failed). So the redirect layer was kept up for the vocabulary but not for the resource identifiers. One statement now has three URI strings that RDF and string matching treat as three different resources, and the declared one (the census calls it canonical) doesn't resolve (Claude's inference on the RDF point). No D2L notice or date for the host change was found (lineage note).
2. **The 404 census is right about the host it tested and wrong about the data** (independent claim, checked). The census code dereferences every identifier only at `https://asn.jesandco.org/resources/{id}` (from code, `pipeline/asn_census.py`), so its 44,084 + 3,057 + 20,000 404s measure the dead legacy host. Its build report also says D2L's `/resources/{id}` returns 404. On 2026-12-11, five of seven IDs tried resolved there as full records (S2725466, S21500617, S1143480, and S113AA2C and S113AA2D, two of the nine "dead" IDs in 1EdTech's QTI 3 example package; all five re-confirmed in verification). Two failed with a client error and no status (S1143FA1, S21370147, the census's two showcase IDs), so whether they are absent or the fetch was refused is unknown. The `jesandco` and `purl.org` forms failed for every ID I tried, but the fetcher's failures don't separate 404 from rate limiting (the census itself got 50 HTTP 429s in 60 PURL requests). In practice: citing code that stored the PURL or JES form breaks, and the data survives under a different string.
3. **No re-key rule; revision is per document, and the old one is marked Deprecated** (Extends P-52, P-50). ASN-DL defines `asn:publicationStatus` (Draft, Published, Deprecated) on the standards document, `asn:repositoryDate`, and `asn:derivedFrom` for third-party refinements. The ASN-US profile adds `dcterms:isVersionOf` and `dcterms:valid` with no usage rule (briefing 2). The 2008 paper treats versions as whole documents ("each version superseding the previous one") and says the authors are "currently exploring mechanisms of statement versioning" (future work). Live example: BC Social Studies D2725130 (`dcterms:valid` 2015, repository date 2016-01-14) is marked Deprecated, and its statements still resolve, with no successor link (live JSON, re-checked). Compared with the earlier reviews: CASE states the rule (P-52) and adds `replacedBy`; CTDL has the vocabulary but contradicts itself. ASN has neither the rule nor a successor edge. A substantive change arrives as a new document with new statement URIs (Claude's inference from the model; no revised pair was traced).
4. **Mappings to the publisher's own IDs travel on the record, and third-party refinements are labelled non-canonical** (Extends P-70, P-12). S1143480 carries `skos:exactMatch` to the CCSSO URL (`corestandards.org/Math/Content/3/NBT/A/1`) and to a `urn:guid` (live JSON). Every statement has `asn:authorityStatus` Original or Derived, and derived statements get their own URIs plus `derivedFrom` (briefing 2; the 2008 paper describes derived statements but not these property names). That is the copy-with-pointer shape CASE later moved away from (R-69). Crosswalks can be drawn through an intermediary used as a "switching language" (many-to-one) rather than state-to-state (2008 paper; briefing 1; How ASN Works), the hub pattern Learning Commons later computed (P-113). The strength-graded properties (`exactAlignment`, `major`, `minor`, `broad`, `narrow`, `prerequisite`) match CTDL-ASN's bare-property alignments by name, which is consistent with descent (the CTDL schema is titled "CTDL Profile of Achievement Standards Network Description Language"; descent of these properties is Claude's inference).

*Forcing question:* if ASN disappeared, the lost idea would be the **atomized, dereferenceable statement**, each line of a government standards document as its own URI with a taxon path. Its failure shows what that idea needs to last: the identifier and its resolution must be maintained as separate commitments.

## 2. Snapshot

ASN is a free, D2L-hosted repository of K-12 and other standards from the US, Australia, Canada and elsewhere. It atomizes each official document into statements with URIs, served as HTML or RDF. Since the 2014 acquisition it has been the standards source behind Brightspace's Learning Outcomes import, and it is cited in LRMI-era metadata, learning registries and some 1EdTech examples.

## 3. Baseline check (type 9, standards sub-area)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Deterministic checks with reason codes | missing | No validator or conformance program found. |
| Typed, directional relations as records | partial | Hierarchy (`isChildOf`, `isPartOf`) and alignments (`exact`/`major`/`minor`/`broad`/`narrow`/`prerequisite`) are typed properties with no edge record, date or author, like CTDL-ASN (documented). Proposed count: 4 full, 2 partial of 6. |

Usually missing: **stable IDs to key results on: partial**. Statement numbers have survived about 12 years at D2L, but the declared canonical URI and the JES host form are dead (section 1). **Semantic conformance: missing.** **Persistent finding history:** not applicable. Lens applied: depth went to the identity scheme and what a consumer must store. Governance in a line: a single vendor runs it, with no external standards body. The 2014 release says D2L "is committed to maintaining ASN as an open service".

## 4. Facts

- **Maturity:** NSF funding (the 2008 paper names DUE-0121717; a second award, DUE-0840740, is unverified); Gates Foundation and NSF grants named in the press release (years not given); D2L acquisition announced 4 Mar 2014, with ASN "offered for free to everyone" (press release). Export version 3.1.0 (technical documentation, stored copy).
- **Output:** RDF/XML, N-Triples, JSON (RDF/JSON), Turtle, by file extension or Accept header with 303 redirects. Modifiers: `_full` for a whole document, `_taxon` for a statement's path, `_manifest.json`. The page notes that Accept-header requests are currently broken by caching.
- **Openness:** free to read. No licence is named on the FAQ, and individual records carry the publisher's copyright (for example "© 2015 Province of British Columbia").

## 5. Data model

```
StandardDocument  D…  {@id http://asn.desire2learn.com/resources/D… (served) ;
   asn:publicationStatus → ASNPublicationStatus/{Draft|Published|Deprecated};
   dcterms:valid, dateCopyrighted, rights, source (official PDF); asn:repositoryDate;
   asn:exportVersion (briefing 2; not seen on D2725130); jurisdiction; subject; educationLevel}  -- live JSON + briefing 2
   [ASN-US profile adds dcterms:isVersionOf, dcterms:valid; no rule]      -- briefing 2 editor's note
Statement  S…  {@id http://asn.desire2learn.com/resources/S… (served);
   asn:identifier http://purl.org/ASN/resources/S… (declared; 404 via jesandco per census);
   dcterms:description; statementNotation, altStatementNotation, statementLabel, listID;
   dcterms:isPartOf → Document; gemq:isChildOf → Statement|Document;
   asn:authorityStatus {Original|Derived}; asn:indexingStatus {Yes|No};
   asn:derivedFrom → Statement (derived statements only);
   skos:exactMatch → publisher URI, urn:guid                               -- live JSON (S1143480)
   asn:exact|major|minor|broad|narrowAlignment, prerequisiteAlignment,
     alignTo/alignFrom → Statement (bare properties)                       -- briefing 2
}
LearningResource —asn:exact|major|minor|broad|narrowCorrelation→ Statement  -- briefing 2 (each "Refines" dcterms:conformsTo)
D2L Outcome {OutcomeId GUID; SourceType asn|lores; SourceId = "the ASN URI"; ShortCode;
   Import {Source "asn", Uri}}                                             -- Valence LE API 1.92+
```

- **Enables:** citing one line of a standard from anywhere without copying it. Any URI-aware consumer can recover the taxon path and the publisher's own code or URL.
- **Prevents:** telling which string is the identity. Subject URI and `asn:identifier` disagree, so a consumer matching URIs as strings forks one statement into three.
- **Prevents:** following a revision. Documents are deprecated with no successor link, and statements have no version or status of their own.
- **Design context:** strength-graded correlations from resources to statements are the nearest hook; they carry no author or date.

## 6. How it works (beyond baseline)

- **Consumption in D2L:** Brightspace imports ASN outcomes by Jurisdiction, Subject, Framework and Education Level filters. In a course package exported to another Brightspace instance, ASN outcomes travel with their alignments (unaligned ones are not imported); course-created outcomes are "Pas encore pris en charge" (not yet supported) for export, and program-level outcomes export but must be re-added by hand (D2L KB, French edition, stored copy, undated). The API stores the URI in `SourceId` but doesn't say which host form (Valence, outcome routes 1.92+, LMS 20.26.2). Why D2L consumes ASN instead of CASE: D2L owns it (Claude's inference; no CASE import found in the earlier D2L review).
- **LRMI use:** ASN URIs appear as a lookup for Common Core nodes in the LRMI list (Oct 2012, `asn.jesandco.org/resources/S1143480`), and an NSDL LRMI export recipe resolved `purl.org/ASN/resources/…` IDs through an NSDL service (search pointer only). Brandt Redd (19 Oct 2012) argued that the CoreStandards, ASN and AcademicBenchmarks URLs shouldn't be separate identifiers and that identifiers should come from the standard's publisher; whether the group agreed wasn't checked. Those stored forms are the ones that now fail.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Reference by URI; document-level Deprecated, no successor |
| Identity of items and records | Repository-minted D/S numbers under three host prefixes; `asn:identifier` declares the PURL |
| How review or sign-off binds to content | None |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Identity: URI with host ↔ opaque ID + resolver | Host-bearing URI, with PURL indirection declared | Self-describing, dereferenceable | Identity breaks when the redirect isn't maintained; three strings for one statement | Live JSON; census code |
| Change: per statement ↔ per document | Per document (Deprecated) | Mirrors how agencies publish | No statement-level history or successor | 2008 paper; D2725130 |
| Relations: records ↔ properties | Properties | Simple RDF | No provenance on alignments | Briefing 2 |
| Trust: hosted ↔ snapshot | Hosted, live | Always current | Consumers depend on one vendor host (contrast R-79) | Resolver overview |

## 8. Reversals and removals

No reversal with a stated reason. Lineage notes: (1) the served URI moved from `purl.org/ASN/resources` (2008) via `asn.jesandco.org` (2012 list posts) to `asn.desire2learn.com`. The resource PURLs still point to the dead JES host, while the schema and scheme PURLs were re-pointed (census verified-facts list, Aug 2026). No date or notice was found, and Wayback lookups were blocked. (2) The Accept-header path is broken "by cache configurations" (resolver page, undated). Change-history sources checked: ASN content pages, DCMI papers and briefings, the D2L press release, 1EdTech's GUID registry, and Wayback availability (CDX blocked).

## 9. Against Amos's problem list

- **4 (handoff isn't standard):** ASN outcomes are the only outcomes Brightspace carries across instances with their alignments (program outcomes export but must be re-added; course outcomes not supported). A design tool that wants objectives to survive a D2L package round trip would have to emit ASN URIs, in the host form D2L stores.
- **8 (objectives unused):** statements become addressable records, with strength-graded correlations from resources.

Nothing notable on: 1a–1g, 2, 3, 5, 6, 7, 9, 10.

## 10. Distribution and standing

Channel: parent or reseller (D2L, embedded in Brightspace), plus a research and nonprofit network legacy (NSF, NSDL, LRMI). Standing now rests on Brightspace. The 1EdTech QTI 3 example package (per the census) and the GUID-provider entry still cite the dead forms.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-164. Extends P-52, P-50, P-70, P-12, P-113; contrast for R-69, R-79, R-101.
- **Pitfalls:** (1) Storing an external standard's ID as one URI string; store the opaque local part, a declared canonical form and the last resolving URL separately, and normalize known aliases on import. (2) Minting Armature IDs that embed a host Armature may not keep. (3) Trusting a single "all dead" census without checking the host it tested.
- **Feature scope:** standards-ID normalization on import (ASN PURL, JES and D2L forms → one key; CASE UUIDs; publisher URIs from `skos:exactMatch`) · Later, designed for in v1 · ASN is the format D2L exports. ASN URI export for objectives aligned to state standards · Later.
- **ADR candidates:** "Export identity for external registries" (tool; cite: ASN shows a host-bearing ID failing). New: "Canonical ID vs resolution URL" (Armature): opaque IDs plus a resolver Armature controls (w3id or PURL) vs host URIs.
- **Open questions:** see the updates file.

## 13. Gaps

- The ASN profile site (`standards.asn.desire2learn.com`) failed (robots), so property definitions come from the 2015 briefings and a stored technical-docs copy.
- No date or reason for the JES-to-D2L host change; Wayback CDX blocked; no D2L notice found.
- The PURL redirect target wasn't confirmed first-hand (fetches failed without a status code). The census's verified-facts list is the source.
- Which URI form Brightspace stores in `SourceId`, and how it handles a Deprecated ASN document, is unverified.
- No revised document pair traced, so "new document, new statement URIs" is inferred.
- The census's 433 "collisions" come from the Common Standards Project aggregator, not ASN itself, and weren't checked.
- Verification (2026-12-11) could not independently re-test S1143FA1 or S21370147 at D2L, or any `asn.jesandco.org` or `purl.org` form: all failed with a client error and no status, as in the draft run.

## 14. Sources

Accessed 2026-12-11.
- [ASN Resolution Service Overview](https://asn.desire2learn.com/content/asn-resolution-service-overview)
- [ASN FAQs](https://asn.desire2learn.com/content/asn-faqs)
- [ASN Technical Documentation](https://asn.desire2learn.com/content/technical-documentation) (stored copy, 2026-11-24)
- [How ASN Works](https://asn.desire2learn.com/content/how-asn-works) (stored copy, 2026-11-24)
- Live records: [S2725466](https://asn.desire2learn.com/resources/S2725466) and [.json](https://asn.desire2learn.com/resources/S2725466.json); [S1143480](https://asn.desire2learn.com/resources/S1143480) and [.json](https://asn.desire2learn.com/resources/S1143480.json); [S21500617](https://asn.desire2learn.com/resources/S21500617); [S113AA2C](https://asn.desire2learn.com/resources/S113AA2C); [S113AA2D](https://asn.desire2learn.com/resources/S113AA2D)
- [Sutton and Golder, ASN application profile, DC-2008 (PDF)](https://dcpapers-data.dublincore.org/articles/dc-2008/952109190/files/dcmi-952109190.pdf)
- [ASN Briefing #1 (LD4PE, updated 2015-07-01)](https://ld4pe.dublincore.org/theory/briefing-papers/asn-briefing-1/)
- [ASN Briefing #2: ASN Ontology](https://ld4pe.dublincore.org/theory/briefing-papers/asn-briefing-2/) (read in two parts)
- [D2L Valence: Learning Outcomes API](https://docs.valence.desire2learn.com/res/outcomes.html)
- [D2L KB, importer et gérer les normes (fr-CA)](https://community.d2l.com/brightspace-fr-CA/kb/articles/6926-importer-et-gerer-les-normes-et-les-resultats-dapprentissage) (stored copy, undated)
- [Desire2Learn acquires ASN (GlobeNewswire, 4 Mar 2014)](https://www.globenewswire.com/news-release/2014/03/04/1485019/0/en/Desire2Learn-Acquires-The-Achievement-Standards-Network-From-JES-CO.html)
- [1EdTech GUID provider: Achievement Standards Network](https://www.imsglobal.org/node/131306)
- [Tesseract Semantics, Learning Standards Ontology (Aug 2026)](https://tesseractsemantics.com/research/learning-standards-ontology) (redirected from gov.tesseract.academy) and [repository](https://github.com/fabio-rovai/learning-standards-ontology) (clone: README, BUILD_REPORT, docs/METHOD.md, reports/GOVERNANCE_REPORT.md, pipeline/asn_census.py; 4 commits, 16–17 Aug 2026)
- [LRMI list, "Adding tags from another ontology" (Oct 2012)](https://groups.google.com/g/lrmi/c/EOXGW7d-MLU)
- [purl.archive.org help](https://purl.archive.org/help) (stored copy, 2026-10-26)
- Wayback availability API (4 queries; jesandco root captured with status 200 on 2025-04-26, content unread)

Failed: asn.jesandco.org/resources/S2725466; purl.org/ASN/resources/S1024B7C, /S2725466 and /ASN/schema/core/ (client errors, status unknown); asn.desire2learn.com/resources/S1143FA1 and S21370147 (client error); standards.asn.desire2learn.com (robots); purl.archive.org/domain/ASN and /purl/ASN; two English D2L KB articles (empty shells); web.archive.org snapshot and CDX (blocked); curl to all ASN hosts (proxy refused).
