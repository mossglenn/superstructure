Snapshot as of 2026-12-06. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#02e8421c-7c12

# Review: lti-tool (LTI 1.3 library), read for the LTI Advantage data model

lti-tool, `@lti-tool/*` TypeScript packages (maintainer James Joplin, with contributor Sam Ottenhoff) · as of 2026-12-06 · reviewer Claude · Light · tool type: 8. Delivery and infrastructure (provisional), proposed third sub-variant **8c LMS integration libraries** (see section 3) · basis: desk research plus full source read (git clone, 372 commits), hands-on no, Amos's notes no · 21 pages opened plus the repo · **evidence tier: A** for the LTI data model (1EdTech specs, Canvas and Moodle docs, independent practitioner sources); B for the library itself (code only, no users named)

**Expected idea:** what an LTI 1.3 tool must carry, and which IDs launch, deep linking and grade passback are keyed to. · **Held?** Yes, more sharply than expected. The platform-minted placement ID must change on copy, while the tool's content key on line items must be kept. No slot exists for a revision or an objective. · **Matches queue description?** Yes.

## 1. What's different here

1. **Two identities per placement, with opposite copy rules (in the standard).** `resource_link.id` is platform-minted, "stable and locally unique to the deployment_id", and "MUST change if the link is copied or exported" (Core 1.3 §5.3.5). Tool-set line item `resourceId` and `tag` are the reverse. The platform "MUST NOT modify" them, and when line items are copied "all their attributes MUST be preserved, with the exception of the 'resource_link_id'" (AGS 2.0 §3.2.5, §3.2.15). Deep Linking `custom` parameters are tool-authored and "MUST be included" in every launch; DL 2.0 says nothing about their copy behaviour. So a tool can carry its own content key in `custom` and in `resourceId`/`tag`. Canvas repeats the split in its own API: `resource_link_uuid` changes on copy, while `lookup_uuid` "remains the same across content migration". **New (P-144).** *(See P-54: P-144 was merged into P-54 by the weekly consolidation, 2026-12-06.)*
2. **Copy lineage as a launch variable, unevenly delivered.** `$Context.id.history` (Core 1.3 App. B) lists previous context IDs, most recent first. Canvas supports it. A developer reports it empty in D2L LTI 1.3 launches. Moodle's support (MDL-66934) covers same-site copies only. `ResourceLink.id.history` is named by Hypothesis, but its spec row wasn't retrieved. Canvas's `Activity.id.history` updates on copy only when an asset processor is attached. **Extends P-05.**
3. **No design-context slot in the grade channel.** Score carries userId, scoreGiven/Maximum, comment, timestamp, activityProgress, gradingProgress and `submission` times. AGS never mentions objectives; "outcomes" appears only as the name of the Basic Outcomes service it replaces. The only opening is §3.1.2: properties keyed by a fully qualified URL. Whether LMSs keep third-party extensions is unverified. **Extends P-38** (retagged at verification from New the draft card (retagged): an unshipped carrier for P-38's revision pin, seen in no tool).
4. **The library stores only plumbing:** clients, deployments, launch configs, nonces, expiring sessions and dynamic-registration sessions. It has no table for placements, line items or delivered content (from code). **Confirms P-38's gap.**

**Instructive failure:** lti-tool validates launches with Zod `z.object` schemas, which strip unknown keys. So the `lti1p1` migration claim and vendor claims never reach `session.jwtPayload` (from code; the stripping is Claude's inference from Zod's default). `submitScore` posts only to the launch's line item and drops `submission` and extensions. The convenient path loses exactly the fields a copy-aware tool needs.

*If lti-tool disappeared:* nothing unique would be lost. The idea is the standard's identity split.

## 2. Snapshot

A serverless-first LTI 1.3 tool library for Node.js, with Hono middleware and five storage adapters. Its users are developers.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Upload once; dispatch to many LMSs | Missing (n/a) | One registration per platform: client + deployments |
| New version per change; restart vs keep | Missing (n/a) | No content model |
| Licence limits; cross-LMS reporting | Missing (n/a) | |
| *Usually missing:* computed change class | Missing | |
| *Usually missing:* version and locale in records | Missing | `launch_presentation.locale` is parsed but not mapped to the session; no revision slot exists in AGS |
| *Usually missing:* producer revision on derived data | n/a | |

Neither 8a nor 8b fits. Claude proposes **8c LMS integration libraries**, with a lens on: which platform IDs are exposed, what is persisted, and which spec fields the convenience paths drop.

## 4. Facts

- **Maturity:** TypeScript, MIT. First commit 2 Oct 2025; 372 commits; core 1.3.4 (30 Nov 2026), its 34th version. Active monthly. 9 stars, 8 forks. 37,821 npm downloads of core in the month to 5 Dec 2026, possibly CI-driven (Claude's inference). No named adopters.
- **Standards:** Core 1.3, DL 2.0, AGS 2.0, NRPS 2.0, Dynamic Registration (Canvas and Sakai profiles). Only resource-link and deep-linking messages, so no Submission Review, notices or Asset Processor.

## 5. Data model

From code (`packages/core/src/schemas`, `interfaces`, `services`; postgres schema) and specs (Core 1.3, DL 2.0, AGS 2.0, migration guide).

```
Platform registration                                                   [from code]
 Client {iss, clientId, authUrl, tokenUrl, jwksUrl}  unique(iss, clientId)
  Deployment {deploymentId}  unique(client, deploymentId)  — platform-minted, immutable [Core §3.1.3]
Nonce {nonce, expiresAt, usedAt} (stored at login, consumed at launch, since 2.0.0)  [from code]
Session {jwtPayload (validated, unknown claims stripped), user.id=sub, roles,
         context{id,label,title}, platform{issuer,clientId,deploymentId},
         resourceLink{id,title}?, services{ags{lineitem?,lineitems?,scopes},
         nrps, deepLinking{returnUrl,acceptTypes,data?}}, customParameters}, expiresAt  [from code]
NOT stored: placements, line items, scores, delivered content or revision            [from code]

LTI identity rules                                                     [documented: specs]
 resource_link.id  platform-minted; stable per deployment; MUST change on copy/import
 context.id        unique per deployment_id; copy lineage only via $Context.id.history
 custom{}          tool-authored at deep linking; MUST be in every launch (copy behaviour
                   unspecified in DL 2.0; assumed to travel with the link, untested)  [DL 2.0]
 lti1p1{user_id, context_id, tool_consumer_instance_guid, resource_link_id,
        oauth_consumer_key, oauth_consumer_key_sign?}
                   1.1→1.3 ID remap; "MUST NOT change the mapping once advertised"  [migration guide]
DL ltiResourceLink {url?, custom?, lineItem{scoreMaximum, label?, resourceId?, tag?,
                    gradesReleased?}, available, submission, iframe, window}       [DL 2.0]
AGS LineItem {id=endpoint URL, scoreMaximum>0, label, resourceId?, tag?,
              resourceLinkId? (immutable), start/endDateTime, gradesReleased?, <URL-keyed ext>}
   copy: all attributes preserved except resourceLinkId; resourceId/tag not unique   [AGS 2.0 §3.2.5, 3.2.10-11, 3.2.15]
 Score {userId, scoreGiven?, scoreMaximum, comment?, timestamp (strictly increasing),
        activityProgress, gradingProgress (only FullyGraded is final),
        submission{startedAt, submittedAt}?, <URL-keyed ext>}                       [AGS 2.0]
 lti-tool's submitScore sends no `submission` and no extensions                     [from code]
LtiContextCopyNotice {context, origin_contexts[1]} — no link mapping   [Canvas docs; PNS CF 2024 leaves the
                   payload to a separate notice document and shows origin_contexts only in an example]
```

- **Enables:** a tool-owned key that survives copy, plus line-item lookup by `resource_id`/`tag`.
- **Prevents:** a revision or objective on the grade; LMS outcome alignment from the tool.
- **Identity:** placements are platform-owned and change on copy. Content identity is the tool's job.

## 6. How it works

Updates are live: the tool serves current content at each launch, and LTI has no version. Identity is covered in section 5.

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Identity owner (added) | Platform mints placements; tool keys content | Consistent gradebooks | Copies break tool mappings unless content is tool-keyed | Core §5.3.5; AGS §3.2.5, §3.2.15 |
| Delivery | Live | No re-upload | A backend with keys, nonces, sessions | README; R-93 |
| Library strictness (added) | Strict, loosened per platform | Safe defaults | Launches failed until loosened; claims stripped | CHANGELOG 1.3.0, 1.3.2 |

## 8. Reversals and removals

Checked: all package CHANGELOGs (Oct 2025 – 30 Nov 2026), git history, the 1EdTech deprecation page, the migration guide and AGS revision history.

- **LTI 1.1 / OAuth 1.0a sunset (1EdTech):** last 1.1 certification 31 Dec 2019; all support ended 30 Jun 2022. Reason: OAuth 1.0a was replaced by the OAuth 2 / OIDC Security Framework. Basic Outcomes deprecated (AGS succeeds it). The migration guide (7 May 2019) adds an `lti1p1` remap claim because "some ids may have shifted"; a mapping can't change once advertised. **R-139.**
- **lti-tool nonces (committed 4 Jun 2026; released 30 Jun 2026 in storage adapters 2.0.0 and core 1.1.5):** "accepted on first sight" replaced by store-then-consume, with old rows backfilled as consumed (replay protection). **lineage note (demoted from a reversal by the main session: library-internal security fix).**
- **lti-tool loosened validation** for Canvas (optional privacy claims, core 1.3.0: changeset 5 Oct, released 9 Oct 2026) and Moodle 5.3 (optional `messages` in dynamic registration, 1.3.2: committed 20 Oct, released 21 Oct 2026). AGS `gradesReleased` was added 24 Jan 2023, as a hint only.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What LTI does | Evidence |
|---|---|---|---|
| 1b | Export after every change | Live delivery removes re-export | Core 1.3 |
| 8 | Objectives sit unused | No objective slot in launch, DL or AGS; LMS outcomes are aligned inside the LMS | AGS 2.0; type-12 reviews |

Nothing notable on: 1a, 1c–1g, 2–7, 9, 10.

## 10. Distribution and standing

- **Channel:** profession standard (1EdTech). The library has no channel beyond npm.

## 12. Implications for SuperStructure (all Claude's leans)

**The adjacent/infra question: what a SuperStructure LTI tool would emit and store to keep Armature objective IDs and content revisions attached to grades across course copies.**

- **Emit at deep linking:** `custom` = {Armature activity ID, plus an optional revision pin if copies should stay pinned}. `lineItem.resourceId` = the activity ID; `tag` = the objective ID when a line item stands for one objective. Several line items per link (line item service, `resourceLinkId`) is the only route to per-objective columns, and it clutters gradebooks.
- **Store tool-side** (none of this is in lti-tool):
  - placements: (iss, deployment_id, context.id, resource_link.id) → activity, first seen, origin;
  - context lineage, from history variables and PNS notices;
  - line items: URL → resourceId, tag, objective;
  - attempts keyed to the revision served (P-38).
- **Resolve a new resource_link.id** in this order: `custom`, then a `resource_id` line-item lookup, then history plus title, flagged for review.
- **Cost:** a hosted backend (the library covers keys and nonces), about four tables plus resolution logic (Claude's estimate), and per-LMS testing. The library drops `submission`, extensions and `lti1p1`, so expect to bypass or patch it.
- **Hard limit:** per-objective mastery stays in Armature. The LMS sees one number per line item and can't align it to its outcomes over LTI.
- **Feature scope, ADRs and open questions:** see "For the main session".

## 13. Gaps

- `ResourceLink.id.history`'s spec row was not retrieved (truncated page; curl blocked).
- Untested: whether LMSs keep URL-keyed extensions, or `custom` on copied links.
- Asset Processor and Dynamic Registration dates unverified. PNS is Candidate Final (29 Oct 2024).
- No hands-on use; no lti-tool adopters found.

## 14. Sources

All opened 2026-12-06 unless noted.
- [lti-tool GitHub repo](https://github.com/lti-tool/lti-tool) (cloned, full history; CHANGELOGs, `packages/core/src`, postgres schema)
- [npm downloads API, @lti-tool/core](https://api.npmjs.org/downloads/point/last-month/@lti-tool/core)
- [1EdTech LTI Core 1.3](https://www.imsglobal.org/spec/lti/v1p3) (three reads; truncated) and [standards.1edtech.org LTI spec](https://standards.1edtech.org/lti/specifications/core/lti-spec) (three reads; Context variables retrieved)
- [LTI Assignment and Grade Services 2.0](https://www.imsglobal.org/spec/lti-ags/v2p0)
- [LTI Deep Linking 2.0](https://www.imsglobal.org/spec/lti-dl/v2p0)
- [LTI 1.3 Migration Guide](https://www.imsglobal.org/spec/lti/v1p3/migr)
- [1EdTech LTI security announcement and deprecation schedule](https://www.1edtech.org/lti-security-announcement-and-deprecation-schedule)
- [LTI Platform Notification Service 1.0 (Candidate Final)](https://www.imsglobal.org/node/224010)
- [1EdTech LTI standards index](https://standards.1edtech.org/lti/)
- [Canvas: Variable Substitutions](https://developerdocs.instructure.com/services/canvas/external-tools/lti/file.tools_variable_substitutions)
- [Canvas: Platform Notification Service](https://developerdocs.instructure.com/services/canvas/external-tools/lti/file.pns)
- [Canvas: LTI Resource Links API](https://canvas.wisc.edu/doc/api/lti_resource_links.html)
- [Canvas: Line Items](https://developerdocs.instructure.com/services/canvas/resources/line_items)
- [Moodle MDL-66934](https://tracker-old.moodle.org/browse/MDL-66934); [MDL-69502](https://tracker-old.moodle.org/browse/MDL-69502)
- [D2L community: $Context.id.history empty in LTI 1.3](https://community.d2l.com/brightspace/discussion/comment/15247); [D2L KB 1087: Course copy and LTI FAQs](https://community.d2l.com/brightspace/kb/articles/1087-course-copy-and-lti-faqs) (2014 answers)
- [Hypothesis: LTI 1.3 parameters required](https://github.com/hypothesis/lms/wiki/LTI-1.3-Parameters-Required-for-Hypothesis-LMS-App-Integration)
- [Atomic Jolt: Solving LTI resource link course copy problems](https://www.atomicjolt.com/post/solving-lti-resource-link-course-copy-problems) (4 Jun 2024)
- [Canvas community: history of previous resource_link_id](https://community.canvaslms.com/t5/Archived-Questions/how-to-get-history-of-previous-resource-link-id-based-on-the/td-p/390087)
- [FeedbackFruits: copying activities with LTI 1.3](https://help.feedbackfruits.com/hc/en-us/articles/23527085608338-Copying-of-activities-with-LTI-1-3)

Failed: curl to imsglobal.org (proxy 403); GitHub API (403); spec Appendix B ResourceLink rows (WebFetch truncation).
