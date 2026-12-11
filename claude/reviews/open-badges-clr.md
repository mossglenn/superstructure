Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#877ddb8a-0b4a

# Review: Open Badges 3.0 and CLR 2.0 (1EdTech)

Open Badges 3.0 and Comprehensive Learner Record 2.0, 1EdTech Consortium (specifications, JSON-LD context, JSON schemas, implementation and certification guides) · as of 2026-11-30 · reviewer: Claude · depth: Light · tool type: 9. QA, evidence, standards and analytics (standards and credentials lens) · basis: desk research (specs, schemas, context, guides, OB 2.0 spec); hands-on: no; Amos's notes: no · 31 pages and 10 source files opened (8 searches) · evidence tier: B (primary specs, schemas, context and guides; the only independent source is one 2021 study of OB 2.0-era badges, so the A threshold of primary plus independent evidence isn't met; the data model itself is from spec)

**Expected idea:** An Achievement record with criteria and an alignment list (targetFramework, targetCode) as the credential-side end of objective identity. · **Held?** partly. The shape is there: a required URI `id`, `criteria`, and alignments that point at a CASE `CFItem` by URL and GUID. But an Achievement may keep its `id` while its content changes (the reverse of CASE's rule), and alignments are untyped, unversioned copies. The stronger idea is result descriptions declared on the Achievement, with awarded results keyed to them · **Matches queue description?** yes

## 1. What's different here

1. **Result slots declared on the definition, with awarded results pointing back by ID (New, P-96).** An Achievement can declare `resultDescription[]`, each with a required `id`, `name` and `resultType` (12 values, such as RubricCriterionLevel, Percent, LetterGrade, Status, plus `ext:`). It can also have ordered `allowedValue`s or `valueMin`/`valueMax`, an ordered `rubricCriterionLevel[]` (name, level, points, own `alignment`) and a pass rule: `requiredValue`, or `requiredLevel` naming a level ID. In the credential, each `Result` names its `resultDescription` by ID, which "must belong to the asserted achievement", and `achievedLevel` names a level ID (spec vocabulary; JSON schema). Rubric levels can align to CASE `CFRubricCriterionLevel`. The definition fixes scale and threshold before anyone is assessed (backward design's evidence step as data); P-14 holds criteria as text and P-46 keys results to alignments. Limits: JSON Schema can't check the cross-reference, certification doesn't test it, and how often issuers fill these fields is unknown.
2. **One ID across versions, with each award carrying a signed copy of the definition (Extends P-38; counter-evidence to P-52 from the same standards body).** The 3.0 implementation guide (§3.1.3, doc v2.1, 15 Jun 2026) says awards issued at different times may reference the same `Achievement.id` with "slightly different representations of the Achievement metadata". Each embedded copy is the issuer's version at the time, labelled by the optional `version`. Verifiers are told to trust the embedded data "even if the verifier encounters a different representation of that data elsewhere" (spec overview). OB pins by value (a signed snapshot) where P-38 tools pin by revision ID. CASE 1.1 says never change meaning under an ID; OB 3.0 allows content changes under one ID with a label.
3. **CLR reuses CASE's association vocabulary between achievements (Extends P-12, P-52).** A `ClrSubject` holds `verifiableCredential[]` (required; many issuers, one learner), `achievement[]` and `association[]`. An Association requires `associationType`, `sourceId` and `targetId` (Achievement IDs). The type is one of `exactMatchOf`, `isChildOf`, `isParentOf`, `isPartOf`, `isPeerOf`, `isRelatedTo`, `precedes` or `replacedBy` (CLR 2.0 JSON schema). Compared with CASE 1.1's set, this drops `exemplar`, `hasSkillLevel` and `isTranslationOf` and adds `isParentOf`, which CASE lacks (CASE list as recorded in the OpenSALT / CASE review). Course → program structure and supersession become typed edges, with no provenance or date (contrast P-12).

**Most instructive failure:** a definition can't be retired. The spec's own use case 3.13 says revoking every assertion is "impractical (and arguably inaccurate)" and asks to mark the badge class itself invalid. But the 3.0.3 context gives Achievement no status or end date. Status exists only per credential (`credentialStatus`; Bitstring Status List recommended, with no reason field). Contrast P-50 and CASE `statusEndDate` (from the context file; that the use case is unmet is Claude's reading).

## 2. Snapshot
Open Badges 3.0 (final May 2024; doc 1.4.5, 29 Jun 2026) and CLR 2.0 (public 4 Mar 2025) recast badges and learner records as W3C Verifiable Credentials on one shared model; CLR adds bundling and associations. Badge platforms, LMSs and credential vendors issue them; 74.8M badges from 26,285 issuers were counted in Feb 2023 (pre-3.0).

## 3. Baseline check

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Deterministic checks with reason codes | Partial | Certification: a badge is valid if it passes JSON-LD safe-mode validation; Displayer tests require verification; Issuer tests submit a badge plus a retrieval video (no explicit proof-check step for Issuers) |
| Usually missing: stable IDs to key results on | Partial | Required URI `id` on Achievement, ResultDescription and rubric level; but content can change under the same Achievement ID |
| Usually missing: semantic conformance | Missing | Certification doesn't test alignment, results or versioning (cert guide v1.5, 15 Jun 2026) |

Beyond the baseline: result scales and thresholds on the definition (P-96). Lens: depth on identity and what a design tool would emit; governance in a line.

## 4. Facts
- **Maturity and openness:** OB errata v1.6 (29 Jun 2026), context 3.0.3; CLR errata to 12 Jun 2026. Schemas and context are open; the model source in the public repo is git-crypt encrypted. Output: JSON-LD with Data Integrity proofs or VC-JWT; baked images; REST API.

## 5. Data model

```
OpenBadgeCredential / AchievementCredential [spec; schema]
  req: @context, id (URI), type, issuer: Profile, validFrom, credentialSubject
  opt: credentialStatus, refreshService, termsOfUse, evidence[], endorsement[], awardedDate, proof
  equality [spec source]: same issuer.id + same credential id = same credential; newer validFrom replaces
AchievementSubject [schema; context]  req: type, achievement;  id (often DID) or identifier[]
  result[], source (assessor), role, term, creditsEarned, licenseNumber, activityStart/EndDate
  Result [schema]  req: type; resultDescription -> ResultDescription.id (must belong to the achievement)
     achievedLevel -> RubricCriterionLevel.id; value; status {Completed, Enrolled, Failed, InProgress,
     OnHold, Provisional, Withdrew}; alignment[]
Achievement (was BadgeClass) [schema; context]  req: id ("Unique URI"), type, name, description, criteria
  creator: Profile (absent = issuer), achievementType (31 values + ext:), version (string),
  related[] {id req, version, inLanguage}, otherIdentifier[] {identifier, identifierType: 19 values + ext:},
  humanCode, fieldOfStudy, specialization, tag[], creditsAvailable, inLanguage, image
  NO status / validity / end date [context 3.0.3]
  resultDescription[] {id, name, resultType req; allowedValue (ordered list), valueMin/Max,
     requiredValue | requiredLevel -> level id; rubricCriterionLevel[] {id, name, level, points, alignment[]};
     alignment[]}
  alignment[] Alignment {type, targetName, targetUrl req; targetCode, targetFramework, targetDescription,
     targetType: ceasn:Competency | ceterms:Credential | CFItem | CFRubric | CFRubricCriterion |
     CFRubricCriterionLevel | CTDL | ext:}   (no relation type, no target version)
EndorsementCredential [vocab]  credentialSubject = the endorsed Achievement, Profile or credential + comment
ClrCredential [CLR schema]  req: @context, type, id, name, credentialSubject, issuer, validFrom; partial
  ClrSubject req: type, verifiableCredential[]; achievement[]; association[]
  Association req: type, associationType {exactMatchOf, isChildOf, isParentOf, isPartOf, isPeerOf,
     isRelatedTo, precedes, replacedBy}, sourceId, targetId (Achievement ids)
```

- **Enables:** a CASE objective ID carried into every award; results on a scale the designer fixed; program structure as typed edges.
- **Prevents:** telling editions apart except by comparing copies; seeing that an aligned CASE item was replaced (Claude's inference).
- **What a design tool would emit (Claude's inference):** Achievement JSON-LD with a stable URI `id`, `criteria`, `alignment` (targetName and targetUrl required) and result descriptions with IDs. Certification covers only Issuer, Displayer and Host, so an Achievement publisher has no conformance target.

## 6. How it works
- **Design context:** `criteria.narrative`, `alignment` and `resultDescription`, shown by wallets; nothing checks them. Identity: a creator-minted URI that need not resolve. Localization: `inLanguage` plus `related` editions.

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Definition: live reference ↔ signed snapshot | Snapshot in every award, same ID | Tamper evidence; shared achievements stay matchable | Awards of "one" achievement can disagree; contradicts CASE | Overview; impl §3.1.3 |
| Alignment: typed reference ↔ copied pointer | Copied name + URL, untyped | Low effort for issuers | No "how aligned", no staleness | Schema |

## 8. Reversals and removals
- **Hosted verification dropped (R-79).** In OB 2.0 (final 12 Apr 2018) a hosted URI was "the source of truth for the badge"; 410 Gone revoked it. OB 3.0 (final 29 May 2024) requires VC proofs. Stated reasons: hosted data is "not tamper-evident" and "easy to change without any historic reference or preservation", and it exposes recipients to correlation. Lesson (Claude's read): a live, mutable definition URL was rejected as the record of what was awarded.
- **Version semantics loosened (R-80, partial).** The OB 2.0 spec's `version` property is for updating a BadgeClass "without changing the meaning of previously awarded Assertions by duplicating and linking to the previous version" (spec text; the 2.0 change list records versioning as item #53, and 2.0 was published 31 Dec 2016, IMS Final 12 Apr 2018); the 3.0 implementation guide (§3.1.3, doc v2.1, 15 Jun 2026) treats same-ID awards with changed metadata as versions. The 3.0 vocabulary keeps `related` for earlier versions, so both readings coexist. Stated reason: integrity now sits in the credential proof.
- Also in 3.0: issuer split from `creator` (community request; enables shared skill achievements); endorsement became its own credential; proof formats moved to the certification guide (the errata say the list was extracted but give no version or date; doc 1.2, 23 Dec 2024, "Clarified proof mechanism and algorithm selection" is the nearest entry). The issuer/creator split's "community request" origin is unverified in this pass (not in the errata).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives sit unused | Objective IDs can travel into awards; yet none of one university's 320 badges stated learning outcomes | Schema; Trepulė et al. 2021 |
| 10 | Syllabus drifts | CLR `isChildOf`/`isPartOf` edges can express course → program structure in the record | CLR schema |

Nothing notable on: 1a–1g, 2–7, 9.

## 10. Distribution and standing
Channel: consortium and profession standard; certification needs 1EdTech membership. 1EdTech's release (29 May 2024) named early adopters (MarkAny Chainverse, UAC, SWEMPIRE, NetLearning Holdings, Sparkplus Technologies) and quoted Italian Quality Company, Territorium and eLumen; no count of 3.0 products or badges was found.

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** P-96; extends P-38, P-12, P-52 (contradiction), P-50. **Pitfalls:** silent content change under one ID; alignment text copied without the target's version.
- **Feature scope:** objectives exported as OB 3.0 Achievements · Later, designed for in v1. **ADR:** objective edition vs. identity (Armature).

## 13. Gaps
No hands-on use and no real issued credentials inspected, so field use of `alignment`, `resultDescription` and `version` is unknown. Rendered spec appendices truncated; the model comes from schemas, vocab and context. Not read: CLR's verification rule for embedded credentials (the schema doesn't require their proofs) and the body of the 3.0 guide's migration section (§6, "Migrating from OB 2.0, OB 2.1, and CLR 1.0"; only its table of contents rendered). GitHub API access to 1EdTech/openbadges-specification and 1EdTech/ComprehensiveLearnerRecord was not enabled; the model source is encrypted.

## 14. Sources
All accessed 2026-11-30.
- [Open Badges 3.0 specification](https://www.imsglobal.org/spec/ob/v3p0) (three reads; appendices truncated)
- [OB vocabulary](https://purl.imsglobal.org/spec/ob/vocab.html)
- [OB 3.0 AchievementCredential JSON schema](https://purl.imsglobal.org/spec/ob/v3p0/schema/json/ob_v3p0_achievementcredential_schema.json)
- [OB 3.0 Implementation Guide](https://www.imsglobal.org/spec/ob/v3p0/impl) (three reads)
- [OB 3.0 Errata](https://www.imsglobal.org/spec/ob/v3p0/errata/)
- [OB 3.0 Certification Guide](https://www.imsglobal.org/node/208026)
- Spec source (raw.githubusercontent.com/1EdTech/openbadges-specification/main/…): README.md, ob_v3p0/context-3.0.3.json, ob_v3p0.html, datamodel.html, overview.md, equality-and-comparison.md, verification.md, examples/achievementAlignmentCase.html, examples/skillAssertionCase.html, mps-config.js (encrypted)
- [CLR 2.0 specification](https://imsglobal.org/spec/clr/v2p0) (three reads), [CLR on standards.1edtech.org](https://standards.1edtech.org/clr/specifications/standards/v2p0), [CLR on 1edtech.github.io](https://1edtech.github.io/ComprehensiveLearnerRecord/docs/clr_v2p0.html)
- [CLR vocabulary](https://purl.imsglobal.org/spec/vc/clr/vocab.html)
- [CLR 2.0 ClrCredential JSON schema](https://purl.imsglobal.org/spec/clr/v2p0/schema/json/clr_v2p0_clrcredential_schema.json)
- [CLR 2.0 Errata](https://www.imsglobal.org/spec/clr/v2p0/errata/)
- [CLR 1.0 Information Model (2021)](https://www.imsglobal.org/sites/default/files/spec/clr/v1p0/InfoModel/clr_InfoModel.html) (two reads), [CLR 1.0 JSON schema index](https://purl.imsglobal.org/spec/clr/v1p0/schema/json/)
- [Open Badges 2.0 specification](https://w3id.org/openbadges) (two reads), [OB 2.0 changes](https://www.imsglobal.org/sites/default/files/Badges/OBv2p0/history/2.0.html)
- [1EdTech: OB 3.0 public release (29 May 2024)](https://www.1edtech.org/1edtech-article/new-open-badges-30-standard-provides-enhanced-security-and-mobility/411060)
- [1EdTech: CLR 2.0 public release (4 Mar 2025)](https://www.1edtech.org/1edtech-article/latest-comprehensive-learner-record-standard-improves-security-portability-and)
- [1EdTech/Credential Engine badge count (16 Feb 2023)](https://www.1edtech.org/article/report-findings-show-open-badges-issued-tops-74-million-globally), [Badge Count 2022 findings](https://content.1edtech.org/badge-count-2022/findings)
- [Digital Promise: Transparent Credentials (27 Feb 2025)](https://digitalpromise.org/2025/02/27/transparent-credentials-how-metadata-shares-the-learners-journey/)
- [Trepulė et al., Informatics in Education 20(1), 2021](https://infedu.vu.lt/journal/INFEDU/article/677/file/pdf) (independent)

Failed fetches: CLR 2.0 implementation guide (redirects to the OB guide); 1edtech.github.io OB page (redirect stub); purl.imsglobal.org via curl (proxy refused; WebFetch worked); GitHub API and gh (repository access not enabled for this run); raw spec schema paths (404).

