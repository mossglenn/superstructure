Snapshot as of 2026-12-09. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#da7f84d4-e190

# Review: CaSS (Competency and Skills System)

CaSS, Eduworks Corporation under ADL Initiative (DoD) sponsorship, Apache 2.0 · as of 2026-12-09 · reviewer: Claude · Light · tool type: 9. QA, evidence, standards and analytics (standards and credentials lens) · basis: desk research plus source code (cassproject/CASS server 1.7.16 on master, last commit 7 Dec 2026; cassproject/cass-npm 5.0.23; cassproject 4.0.2 npm tarball), hands-on no, Amos's notes no · 14 web pages and about 20 source files opened (5 searches) · evidence tier B (project docs and code; the only outside evaluation is a sponsor-commissioned DAU sandbox report)

**Expected idea:** Competency frameworks as linked records with evidence assertions that tutors and LMSs consume. · **Held?** partly. Frameworks, competencies, relations and assertions are all separate linked-data records with URL identity, and an xAPI adapter turns statements into assertions. But the documented reasoning over relations and roll-up rules is mostly gone from the code, and the named consumers are thin: GIFT imports frameworks only (no assertions), the TLA use is demonstrations, and the documented Moodle adapter isn't in the current server. · **Matches queue description?** yes

## 1. What's different here

1. **Attainment as signed, encrypted claims by named agents, computed per viewer (New: P-157).** An Assertion is a claim by an `agent` about a `subject` (both public keys), with `negative`, `confidence`, `evidence[]`, `assertionDate`, `expirationDate` and `decayFunction`. Subject, agent, evidence, dates and the negative flag are each an `EncryptedValue` readable only by listed reader keys; competency, framework, level and confidence stay plaintext (schema 0.4, from code). Records with `@owner` can be changed only by holders of those keys, and unreadable records are silently dropped from results (DESIGN.md rules 10–12, Jun 2026). The profile is computed with the requester's identity (changelog, 1.5.38: "profile generation to use identity of requestor"), so two viewers can get different answers to "does this person hold C?" from the same store (Claude's inference from that rule and reader filtering). Conflicts are kept, not resolved: per competency the engine records positive and negative evidence, distinct positive and negative signers and whether the latest evidence is positive, and a competency can demand `requiredSignatureCount` signers (from code, `default.js`). P-46 keys results to alignments, P-73 logs evidence rows and P-97 keeps a judgment beside a computation; none treats evidence as attributable, multi-party claims whose holder status is a query. If CaSS disappeared, this is the idea we'd lose.
2. **Every save mints a versioned URL; references choose pinned or floating (Extends P-84, P-38).** IDs are `<server>/data/<dotted type>/<uuid>/<timestamp>`; `shortId()` strips the timestamp and means "latest"; every version goes to an append-only `permanent` index, and deletes leave it (cass-npm `EcRemoteLinkedData`; DATABASE.md). A consumer can cite a competency by version or by short ID. The xAPI adapter trims to the short ID when the activity (or its `moreInfo`) is itself a competency; otherwise it copies the aligning CreativeWork's `targetUrl` as authored, and nothing in it pins a version (from code, `xapi.js`). The Credential Engine alignment tutorial uses a registry CTID URL, neither form (project docs). Where evidence cites a short ID it floats, and a reworded competency silently re-scopes earlier assertions (consequence is Claude's inference). The dotted type, with its schema version, sits inside the ID.
3. **Runtime activities register themselves as alignment targets (New, tentative: P-158).** When an xAPI statement names an activity no CreativeWork knows, the adapter creates a CreativeWork keyed by MD5 of the activity URL, with name and description from the statement and no alignments, so it appears for someone to align later (from code, `xapi.js`, `findAlignedCompetencies`). Aligned activities map through schema.org `educationalAlignment[].targetUrl`; the alignment lookup is cached per activity and dropped when a CreativeWork or Competency changes. Assertion IDs are MD5(statement ID + competency), so replays are idempotent. Whether earlier statements are re-read once an activity is aligned wasn't traced.

**Most instructive failure (R-153): the reasoning was removed and the docs never caught up.** The docs (v1.6 site, page last updated 13 Dec 2018) describe a four-valued algorithm (true, false, indeterminate, unknown) that propagates through `requires`, `narrows` and equivalence and evaluates roll-up rules with confidence thresholds. cassproject 0.5.1 (npm, 27 Apr 2021) "Removed all assertion processing methods except for EcFrameworkGraph" (the 4.0.2 package, 10 Apr 2021, still has Optimistic and Pessimistic Quadnary, Combinator and Predictive processors) and "Removed rollup rule parsed language" (an ANTLR grammar of AND/OR and comparisons). In cass-npm git the processors were deleted in a "WIP" commit of 10 Apr 2021 and the grammar in "Removed junk before publish" on 26 Apr 2021; the 0.5.1 tarball has neither. The profile engine in the CASS server repo reads only `narrows` and `isEquivalentTo`; `requires`, `desires`, `isEnabledBy` and `implies` are ignored (a code comment: "Found so far: isRelatedTo, requires, ..."). It ignores `confidence`, `decayFunction` and RollupRule records (it does drop expired assertions), and outputs percentages of child competencies with positive evidence. The JSONPath "conditions" and the explainer coprocessors ship disabled (from code, `coprocessors/*.js`). When a statement has a score but no success flag, the xAPI adapter treats scaled > 0.7 as positive, and writes the scaled score into `confidence`, which the engine then ignores. A code comment names "vision/search and bayes" consumers of assertions that are not in this repo, so other engines may read more (not traced).

## 2. Snapshot

An open-source server, SDK and editor (since 2015) for publishing competency frameworks as JSON-LD and storing evidence about people against them, funded by ADL and maintained by Eduworks. It is used in DoD training pilots (TLA, a DAU sandbox, a Navy IL5 deployment) and by Credential Engine, whose CaSS instance hosts the project docs.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Deterministic checks with reason codes | Partial | An explainer coprocessor can write a narrative of each status, but ships disabled; no check codes |
| Typed relations as records (standards sub-area) | Present | 7 relation types; Relation records carry `validFrom`/`validThrough` |
| Usually missing: stable IDs to key results on | Partial | Stable short ID, versioned full ID; CTIDs derived per framework for non-UUID GUIDs (below) |
| Usually missing: persistent finding history | Missing | Profiles cached, recomputed |
| Usually missing: semantic conformance | Missing | "No Schema Validation": any JSON-LD is stored (DESIGN.md rule 25) |

Beyond baseline: dated validity on relation edges (seen elsewhere only as CASE item status); field-level encryption of evidence. Lens: depth on identity and what a tool must emit; governance in a line (§10).

## 4. Facts

- **Maturity:** server tag 1.7.17 (commit of 18 Nov 2026; its package.json still reads 1.7.16); 213 git tags (GitHub release count not re-checked); weekly dependency workflow; cassproject npm 5.0.23 (14 Nov 2026), 178 versions since Jan 2017. The design doc (auto-generated 13 Jun 2026, reviewed by the lead architect 14 Jun 2026) names six developers, one of them lead architect.
- **Output:** CASE 1.0 read API and harvest, CTDL-ASN, ASN, Open Badges 2.0, CSV, MCP tools generated from OpenAPI; local-LLM framework drafting (Ollama adapter, proof of concept).

## 5. Data model

```
Framework [code; schema 0.3 site]  name, description, competency[] (URL), relation[] (URL), level[], rollupRule[]
Competency [code]  name, description, scope; requiredSignatureCount, validCondition (Concept) [code: profile]
Relation [code]  source URL, target URL, relationType in {narrows, requires, desires, isEnabledBy,
   implies, isRelatedTo, isEquivalentTo} | URL, validFrom, validThrough
Level [code]  competency URL, title, performance (text)
RollupRule [code]  competency URL, rule (text "understandable to the assertion processor"; parser removed 2021)
Assertion [code]  competency URL, framework URL, level URL|null, confidence [0,1] (plain);
   subject, agent, evidence[], assertionDate, expirationDate, decayFunction, negative (EncryptedValue);
   xAPI adds registration [code: xapi.js]
CreativeWork (alignment carrier) [docs; code]  url = activity ID, educationalAlignment[{alignmentType, targetUrl}]
Every object: @id = <server>/data/<dotted type>/<guid>/<ms timestamp>; @owner[], @reader[] (PEM keys);
   signature[]; permanent index key {id}.{version} plus base entry [DATABASE.md]
```

- **Identity mapping (from code):** CASE ingest maps only `exactMatchOf` → `isEquivalentTo` and `isChildOf` → `narrows`; every other association type, `replacedBy` included, is saved as a Relation with an undefined `relationType`. The CASE provider side emits only those two types back. CTDL-ASN export sets `ceterms:ctid` to "ce-" + GUID when the GUID is a UUID; otherwise it derives a v3 UUID from the version-trimmed URL, prefixed with the framework URL when one is given, so a non-UUID competency could get a different CTID per framework (Claude's inference).
- **Enables:** a tool emits a CreativeWork with `educationalAlignment.targetUrl` = competency short ID, and xAPI with that activity ID; CaSS does the rest.
- **Prevents:** knowing which competency revision an assertion judged, wherever evidence cites a short ID (nothing in the adapter pins one); round-tripping CASE supersession.

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Evidence: result ↔ claim | Signed claim by an agent | Many assessors, privacy, negative claims | No one answer to "held?"; status depends on viewer | Schema; KBAC rules |
| Reasoning: declared rules ↔ fixed engine | Fixed engine, rules removed | Simpler, faster | Most relation types and all roll-up rules are inert data | npm 0.5.1; `default.js` |
| Reference: pinned ↔ floating | Floating where the adapter trims; otherwise as authored | Edits reach all evidence | Evidence re-scoped silently | `xapi.js` |
| Storage: schema ↔ any JSON-LD | Any JSON-LD | Extensible | No conformance | Rule 25 |

## 8. Reversals and removals

- **R-153: client-side assertion processors and the roll-up rule language removed** (cassproject 0.5.1, 27 Apr 2021, changelog migration section "4.x.x to 0.5.1"; cass-npm commits of 10 and 26 Apr 2021; no reason stated; the same release made every call asynchronous). Profile computation moved server-side (server changelog). Lesson (Claude's read): declared reasoning that no shipped engine evaluates becomes decorative schema; the 2018 docs still promise it.
- **Lineage notes (undated):** the Java/LEVR server was re-architected in Node in the 1.5 series (design doc); a Moodle framework-sync adapter documented on the Credential Engine docs site is absent from the current adapter folder; ADL's project page lists CaSS as "Closed" (FY19–FY20) while Eduworks ships monthly.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives unused | Competencies become URL records that xAPI evidence updates automatically | xapi.js; TLA guide |
| 3 | SMEs can't see alignment | Unaligned activities auto-registered as stubs (no report found); explainer coprocessor exists but ships disabled | Code |

Nothing notable on: 1a–1g, 2, 4–7, 9, 10.

## 10. Distribution and standing

Public mandate (ADL/DoD funding) plus Credential Engine. ADL says CaSS is "being evaluated and refined in multiple demonstrations" in the TLA; a Navy IL5 deployment was announced 26 Apr 2021. The DAU sandbox (Mar 2021) used CaSS 1.39 with course completion as evidence and two business rules, and called a "up to 10-minute" assertion delay "a hard built-in limitation". Governance: no certification; it implements others' standards.

## 12. Implications for SuperStructure (Claude's leans)

- **Cards:** P-157, P-158 (tentative); extends P-84, P-38, P-46, P-70, P-12, P-142; R-153.
- **Pitfalls:** relation types no engine reads; importing CASE through a two-type map that drops `replacedBy`; floating evidence references.
- **Feature scope:** emit CaSS-ready alignment (CreativeWork + `educationalAlignment` by objective URL) beside xAPI · Later. Show designers which relation types any consumer actually evaluates · Open.
- **ADR:** evidence references objective by short or versioned ID (Armature).

## 13. Gaps

No hands-on use. GitHub API was unavailable to the verifier, so the release count wasn't re-checked. Not traced: the "vision/search and bayes" assertion consumers named in an `xapi.js` comment; whether aligning a stub CreativeWork re-reads past statements; the editor's handling of RollupRule and Level; `assignId` use in CASE ingest (one-argument call looks odd); release dates before 2021 except via npm; field deployments beyond ADL and DAU reports. The 2018 docs may describe a Java-era engine whose server-side code wasn't inspected.

## 14. Sources

All accessed 2026-12-09.
- [ADL: CaSS project page](https://adlnet.gov/projects/cass)
- [ADL: New Features and Security Controls for CaSS (26 Apr 2021)](https://adlnet.gov/news/2021/04/26/New-Features-and-Security-Controls-for-the-Competency-and-Skills-System)
- [ADL TLA guide: Enabling Competency-Based Learning (CMM Level 3)](https://adlnet.gov/guides/tla/service-definitions/Enabling-Competency-Based-Learning-TLA-CMM-Level-3.html)
- [DAU Sandbox Final Report (Mar 2021)](https://www.adlnet.gov/assets/uploads/DAU%20Sandbox%20Final%20Report%20March%202021.pdf) (first 100k characters)
- [CaSS docs home](https://docs.cassproject.org), [v1.6](https://docs.cassproject.org/v1.6), [Assertion Processing](https://docs.cassproject.org/v1.6/guide/assertion-processing/), [Overview](https://docs.cassproject.org/v1.6/guide/overview/)
- [Credential Engine CaSS docs: Overview](https://cass.credentialengine.org/docs/guide/overview), [Align Assessments to Competencies](https://cass.credentialengine.org/docs/dev/tutorials/align-assessments-to-competencies), [Moodle adapter](https://cass.credentialengine.org/docs/dev/extending-cass/adapters/moodle)
- [CaSS schema site (0.3)](https://schema.cassproject.org/)
- [cassproject/CASS releases](https://github.com/cassproject/CASS/releases)
- [GIFT Release Notes 2021-1](https://gifttutoring.org/projects/gift/wiki/Release_Notes_2021-1)
- [npm registry: cassproject](https://registry.npmjs.org/cassproject); cassproject-4.0.2 tarball (`lib/antlr4/Rollup.g4`, `index.js`)
- Source (git clone, depth 50): CASS `CHANGELOG.md`, `DESIGN.md`, `DATABASE.md`, `package.json`, `src/main/server/profile/coprocessors/{default,conditions,timeBounding}.js`, `cartridge/adapter/{xapi,caseIngest,caseAdapter,ceasn}.js`; cass-npm `CHANGELOG.md`, `src/org/cassproject/schema/cass/{profile/Assertion,competency/Relation,Level,RollupRule,Framework,Competency}.js`, `schema/general/EcRemoteLinkedData.js`

Failed fetches: none outright; DAU report truncated before lessons learned.
