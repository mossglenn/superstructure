Snapshot as of 2026-12-03. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#e8a2c0f8-5bab

# Review: IBM DOORS Next link validity (with Polarion suspect links)

IBM Engineering Lifecycle Management (DOORS Next, ETM; IBM) with Siemens Polarion as contrast · as of 2026-12-03 · reviewer: Claude · depth: Light · tool type: Adjacent: requirements traceability · basis: desk research; hands-on: no; Amos's notes: no · 28 sources opened (5 failed) · evidence tier: B (IBM docs, jazz.net vocabulary, IBM support alerts and staff forum answers, Polarion API docs; little independent evidence)

**Expected idea:** Link validity keyed to the pair of artifact versions, restored on revert and shared across configurations · **Held?** yes, with a correction: the key is a pair of *content hashes*, not version IDs, and that is why revert and sharing work · **Matches queue description?** yes

## 1. What's different here

1. **Judgments stored as assertions over a content-hash pair, in a service that sits outside both artifacts and every configuration.** IBM's Jazz validity vocabulary defines `LinkValidity` with `validateSourceHash`, `validateTargetHash`, `status` (Valid | Invalid) and `profile`, plus `contentHash` ("the hash of the contents of a resource") (jazz.net vocabulary). The JTS keeps these "in a separate global table" (IBM staff, Nov 2021), backed by a `CONTENT_HASH_TO_VERSION_MAPPING` table (IBM alert, Jul 2020) and reached through a "Shared Validity Provider URL". A link's status is a lookup: is there an assertion for (link type, hash of source, hash of target)? If not, it's Suspect. So a revert restores the old status because the old hash comes back; a stream, baseline or global configuration holding the same content finds the same assertion; and a merge that changes content goes Suspect. **Extends P-61** (corrects "version pair" to "content-hash pair"; the version-to-hash mapping is a separate table). The user docs never mention hashes; they say "contents of artifact version X + link type + contents of artifact version Y". The hash reading rests on the 2015 vocabulary plus the 2020 alert's table name (documented in parts; the join is Claude's inference).
2. **Reversal inside the mechanism: hashing everything, then scoping it again.** Link validity shipped in CLM 6.0.1 (blog, Nov 2015), pitched as content-based and "Configuration Management safe" where the older suspect links relied on modification time. It compared "the actual contents of the artifacts" with no per-attribute control (the 2015 blog says "insignificant changes" don't make a link suspect but doesn't define them), unlike suspicion profiles, which let an admin pick link types and, apparently, attributes (one forum thread, 2016–17). A request for per-attribute control was filed in Sep 2017, gathered 66 votes and was delivered in 7.0.3 (Oct 2023) as an "Affects Link Validity" checkbox on custom attributes, on by default (ideas portal; What's new 7.0.3). Artifacts "created in earlier versions might become suspect the first time they are modified" (IBM docs). **R-125.**
3. **Status is symmetric, the roll-up is directional and worst-case.** Every link carries its own status. The per-artifact Validity Summary is Invalid if any relevant link is Invalid, Suspect if any is Suspect, and Valid only if all are Valid. On asymmetric links only the downstream artifact's summary moves, and some link types (Validated By) are left out of summaries by design (IBM docs; IBM reply on ideas portal, Nov 2021). **Extends P-61, P-60.**
4. **Instructive failure: judgment storage that lives outside the content has to migrate with it.** Upgrading 6.x→7.0/7.0.1 broke Report Builder and LQE queries on validity (defect 136625, alert Jul 2020). Moving DOORS Next's own data store from Jena to a relational database (7.0) left "link validity status might not be correct for some links" in 7.0.0–7.0.2 (alert, Jan 2022); the alert doesn't say whether the validity table itself moved. Not a reversal: recorded as an instructive failure and a P-61 limit.

**Polarion, the contrast.** A Polarion link is a record `{role, suspect: boolean, revision?}` whose identity is source + role + target (REST API schema, read from a third-party apis.io copy that names Siemens as contact), so suspect is a mutable flag on the edge, as in Jama (P-60). There are two documented ways to set it. An author can choose "Save and Suspect" when saving an item, which since 2304 (Apr 2023) also works from table edits; this is an author-declared impact, close to P-67. Or the Auto-Suspect setting, global and overridable per project, sets the flag on new links. Owners of the affected items get an email, and a person unticks the flag. A link can also pin a target revision (`getRevision()`: "string identifier of pinned revision, or null if link is not pinned"), but nothing found ties suspect status to that pin. **Confirms P-60; extends P-67, P-01.**

*If DOORS Next disappeared, the lost idea would be judgment memory keyed to a content fingerprint:* a person's "these two still match" outlives reverts, branches and editions.

## 2. Snapshot

DOORS Next is IBM's requirements tool in the ELM suite, used in regulated systems engineering (aerospace, automotive, defence). Link validity is the suite-wide mechanism that DOORS Next, ETM (tests), Rhapsody Model Manager and EWM (source files) share.

## 3. Baseline check

No baseline exists for this adjacent type yet. Against the Adjacent fields map row:

| Expectation | Present / partial / missing | Note |
|---|---|---|
| Suspect links when an upstream item changes | Present | Hash change → Suspect; a status with no assertion is implicitly Suspect |
| Coverage matrices | Out of lens | Not examined (validity explicitly "doesn't check whether a link should exist") |
| Review pinned to revision (P-18) | Partial | ETM can set links to requirements Valid automatically when a test case is approved |

Lens: one mechanism and its data model. Modules, reuse and reporting were skipped beyond validity.

## 5. Data model

```
LinkValidity {                                  -- documented (jazz.net validity vocabulary)
  validateSourceHash, validateTargetHash,       -- documented: "source/target hash of the link to be validated"
  status: Valid | Invalid,                      -- documented; Suspect = no assertion (forum, IBM staff 2016/2021)
  profile: ValidityProfile,                     -- documented class; contents not documented
  linkType                                      -- documented in docs ("versions plus link type"); vocabulary term not found
  by, at, comment                               -- 2015 blog says who/when/comment are recorded; comment documented in 7.0.2 docs
}
ContentHashToVersionMapping { versionResource -> contentHash }   -- from support alert (DB table name; column roles inferred)
Artifact.contentHash = hash(attributes where affectsLinkValidity)-- inferred: vocabulary's contentHash + 7.0.3 attribute scope (docs never mention hashes); hash function undocumented
AttributeDefinition { affectsLinkValidity: bool = true }         -- documented 7.0.3 (custom attributes; default on per ideas portal)
Link { source, target, type }                   -- OSLC link; status computed, not stored on the link
DisplayStatus = Valid | Invalid | Suspect | Unknown(service unreachable / artifact deleted)  -- documented
ValiditySummary(artifact) = worst(relevant links; downstream only for asymmetric types)       -- documented
ProjectArea.linkValidityEnabled; Component.showLinkValidity      -- documented (admin settings)

Polarion LinkedWorkItem {                       -- from API (REST OpenAPI via apis.io copy; scripting SDK)
  id = project/workItem/role/targetProject/target,
  role, suspect: bool, revision?: string (pinned) }
LinkRole { id, name, oppositeName, rules[{fromTypes, toTypes, sameType}] }   -- documented (admin guide 20)
Project.autoSuspect: bool (inherits global)                  -- documented
```

- **No "Suspect" row exists.** Suspect is the absence of a judgment, so new links, edited content and unknown pairs all fall into it without being written.
- **Judgments are reusable by construction.** Two editions, a branch or a restored baseline whose content matches share one assertion, and nothing has to be copied.
- **It can't say what changed.** IBM says validity "is not a … configuration comparison tool". Statements are reused across configurations, so the comparison tool has to supply the diff.
- **The hash definition is schema.** Any change to what gets hashed (the 7.0.3 scoping, a storage migration) re-suspects or orphans earlier judgments (Claude's inference from the 7.0.3 note and the two alerts).
- **Containers and unversioned things are left out.** Modules, collections, test plans and EWM work items can't carry validity, because they aren't versioned.

## 6. How it works (beyond baseline only)

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Shared validity follows content: any configuration holding the same hash pair sees the same status |
| How review or sign-off binds to content | People set Valid or Invalid with a comment, if they have permission; ETM test-case approval can assert Valid automatically; a change-set status applies on delivery unless a merge changed the content |
| Identity of items and records | IBM keys validity to a content-hash pair, not to an ID; Polarion keys its links to source + role + target (one link per role per pair) |

Reporting: a Validity Summary column in views, statuses on hover, Report Builder or LQE queries. Statuses don't appear in PDF or Excel exports (7.0.2 docs).

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Staleness: flag on edge ↔ version pair ↔ content-hash pair | Content-hash pair (Polarion and Jama: flag) | Revert and branch reuse, no copying | Hash scope becomes schema; no "what changed"; migrations are fragile | Vocabulary; alerts 2020, 2022 |
| Meaning vs cosmetic: policy ↔ author per edit | Attribute policy (7.0.3); Polarion offers author-chosen Save and Suspect | Predictable | 2015–2023: no per-attribute control; a user reported workflow-state changes altering validity | Ideas portal; blog comment 2019 |
| Restore on match ↔ always re-judge | Restore | No duplicate review work | A user asked for "always default to Suspect" (forum, 2016) | Forum 216738 |
| Where judgment lives: on the link ↔ separate service | Separate global service | Spans tools and configurations | "Unknown" when the service is down; a separate migration path | Docs; alerts |

## 8. Reversals and removals

- **R-125: per-attribute scoping absent from link validity, then added (partial reversal).** Suspicion profiles (6.x, coexisting with link validity for non-configuration-managed projects until R-35) selected link types and, per one forum thread, attributes. Link validity (6.0.1, Nov 2015) compared all content, with no per-attribute control. Users asked for attribute scoping from Sep 2017 (66 votes), and a 2019 blog comment asked to keep workflow-state changes from altering validity. IBM delivered it in 7.0.3 (GA blog dated 31 Oct 2023), on by default. *Lesson (Claude's read):* content-hash staleness has to choose its field scope from day one, or the mechanism's false positives will push people to work around it.
- **R-35 dated:** suspicion profiles "no longer supported" from 7.0.0 for projects without configuration management. ELM 7.0 GA was announced on jazz.net on 20 Mar 2020. No reason quoted; the 2015 blog's argument is that modification-time suspicion "does not work in a configuration-managed world".
- **Instructive failure (demoted from a draft reversal; not a reversal):** validity data needed its own export and import (`rmExportLinkValidity` / `rmImportLinkValidity`, or `rm_upgrade -migrateLinkValidity`) for 6.x→7.x upgrades, and validity reporting or status broke in two upgrade alerts (Jul 2020: defect 136625, fixed 7.0.2; Jan 2022: three defects during the Jena-to-relational move). IBM advised waiting to upgrade both times.
- Polarion: the "Advanced Suspect" workflow extension (Jan 2014, finer rules by type, project and state) is marked "No Longer Available". The change history of built-in suspect behaviour wasn't checked beyond the 2304 notes.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 3 | SMEs can't see alignment | Per-artifact worst-case summary column; green, red and grey per link | IBM docs |
| 9 | QA manual and restarts | Only links whose hash pair changed need re-judging; matching content anywhere keeps its judgment | IBM docs, blog 2015 |
| 10 | Syllabus drifts from activities | Drift becomes a computed state of the pair, not a remembered flag | Claude's inference |

Nothing notable on: 1a–1g, 2, 4–8.

## 10. Distribution and standing

A profession standard in regulated systems engineering, sold as a suite bundle. Polarion is a competing suite (Siemens).

## 12. Implications for SuperStructure (all Claude's leans)

**What it would look like in an ID tool.**
```
Objective.alignHash   = hash(canonical(statement, condition, criterion, level))   -- fields flagged affectsAlignment
Item.alignHash        = hash(canonical(stem, key, options, rubric))
ValidityAssertion { relType: assesses|practises|teaches|translates|signedOff,
                    sourceHash, targetHash, status: valid|invalid, by, at, note }
status(link) = lookup(relType, src.alignHash, tgt.alignHash) ?? suspect
```
Next year's edition, a branch for a client variant and a reverted objective all reuse the judgments whose content still matches, so nobody re-reviews 200 unchanged items. One assertion type could hold alignment checks, SME sign-off and translation review: the open question on one validity mechanism, option (b), with a hash key in place of a revision key.

**Costs in ID.** *Translations break the hash.* A French item never hashes like the English one, so judgments are per language unless the hash covers language-neutral fields, and that is a design decision. *Canonicalisation is forever.* A change to the field list or serialiser re-suspects the whole course (R-125; the 2020 and 2022 upgrade failures). *There is no diff.* An SME shown "suspect" needs the upstream change rendered next to it, which IBM leaves to a separate compare tool. *Surprise restores.* A reverted objective silently brings back an old "valid", so the record needs who judged and when, shown on hover. *Two histories.* Git blobs already hash files, but field-scoped hashes need canonical JSON over hub records (Claude's inference; bears on the content and hub history question).

- **Pattern cards:** extends P-61 (correction, roll-up, limits), P-60, P-67, P-18, P-103 (contrast), P-01 (Polarion pinning).
- **Pitfalls:** hashing all fields at launch; a validity store that migrates separately from content; statuses missing from exports.
- **Feature scope candidates:** validity assertions keyed to field-scoped content hashes, with Suspect as absence · Later, designed for in v1 (upgrades the existing version-pair candidate). Field list that affects alignment fixed and versioned from v1 · v1. Upstream diff shown inline with every Suspect · v1.
- **ADR candidates:** alignment validity as assertions over (relation type, source hash, target hash), stored in the hub, with a versioned canonicalisation spec · Armature · refines the existing "alignment relations carry a validity record" candidate.
- **Open questions:** new evidence for "one validity mechanism for all dependents": IBM uses one service across four tools and many link types, which supports (b). New: should translations share validity with their source (a language-neutral hash) or be judged per language?

## 13. Gaps

- No hands-on use. The hash function, canonicalisation, which system attributes always count, and the contents of `ValidityProfile` are undocumented in the pages opened. The validity REST or OSLC endpoint wasn't found (a 2019 forum question went unanswered). Whether assertion history (who and when) is shown in the UI isn't confirmed for 7.x.
- Polarion: the help pages on suspect links failed (robots or login), so the exact trigger (which fields; whether Auto-Suspect also flags on change) and the clear permissions are unverified. Whether a pinned revision affects suspect is unknown.
- Suspicion profiles' exact scope is known only from a 2016–17 forum thread. The 7.0 GA date comes from a blog URL, not a release note.

## 14. Sources

All accessed 2026-12-03.
- [Link validity (IBM ELM 7.2 docs)](https://www.ibm.com/docs/SSYMRC_7.2/com.ibm.jazz.vvc.doc/topics/c_linkval.html)
- [Jazz Link Validity Vocabulary (jazz.net)](https://jazz.net/wiki/pub/LinkedData/JazzLinkValidityVocabulary/LinkValidityVocabulary.html)
- [Migrating the RM link validity data (jazz.net wiki, r50, Aug 2022)](https://jazz.net/wiki/bin/view/Deployment/MigratingTheRequirementsManagementLinkValidityData?rev=50)
- [IBM alert: DOORS Next 6.x→7.x link validity reporting defect (Jul 2020)](https://www.ibm.com/support/pages/node/6243870)
- [IBM alert: upgrade issues incl. link validity status (Jan 2022)](https://www.ibm.com/support/pages/node/6540698)
- [Suspect links for DOORS 7 (jazz.net forum, Nov 2021)](https://jazz.net/forum/questions/277872/suspect-links-for-doors-7)
- [Rules for link validity when the artifact is modified (jazz.net forum, Feb 2016)](https://jazz.net/forum/questions/216738/what-are-the-rules-for-link-validity-when-the-associated-artifact-is-modified)
- [Link Validity — Coming in CLM 6.0.1 (Jazz blog, Nov 2015, with comments to 2019)](https://jazz.net/blog/index.php/2015/11/12/link-validity-coming-in-clm-version-6-0-1/comment-page-1/)
- [Using Link Validity with Versioned Artifacts in Configurations (IBM practice guidance)](https://jazz.net/strategic-reuse/practice.tech.syseng.ple.base-ibm/guidances/supportingmaterials/link_validity_gc_E8600BE8.html)
- [What's new in DOORS Next 7.0.3 (IBM docs)](https://www.ibm.com/docs/SSUVLZ_7.0.3/doorsnext/com.ibm.rational.rrm.help.doc/topics/c_whats_new.html)
- [ENGRMDN-I-2 Link Validity configurable per attribute (IBM ideas, Sep 2017, delivered 7.0.3)](https://ibm-ai-apps.ideas.ibm.com/ideas/ENGRMDN-I-2)
- [ENGRMDN-I-424 Validity Summary incl. OSLC links (IBM ideas, Nov 2021)](https://ibm-ai-apps.ideas.ibm.com/ideas/ENGRMDN-I-424)
- [Showing suspicion within modules (jazz.net forum, 2016–2019)](https://jazz.net/forum/questions/227532/showing-suspicion-within-modules-with-link-types-parent-of-and-child-of)
- [Suspect traceability in QM artifacts (IBM 7.0.2 docs)](https://www.ibm.com/support/knowledgecenter/SSYMRC_7.0.2/com.ibm.rational.test.qm.doc/topics/c_suspecttrace_tcs.html)
- [Viewing and changing link validity status (IBM 7.0.2 docs)](https://www.ibm.com/support/knowledgecenter/SSYMRC_7.0.2/com.ibm.jazz.vvc.doc/topics/t_linkval_viewchng.html)
- [Fetch link details via DNG OSLC API with link validity (jazz.net forum, Dec 2019, unanswered)](https://jazz.net/forum/questions/267077/fetch-link-details-using-dng-oslc-api-when-suspect-tracebility-or-link-validity-is-enabled)
- [ELM v7.0 is here (Jazz blog, 20 Mar 2020)](https://jazz.net/blog/index.php/2020/03/20/ibm-engineering-lifecycle-management-v7-0-is-here/)
- [ELM v7.0.3 is available today (Jazz blog, 31 Oct 2023)](https://jazz.net/blog/index.php/2023/10/31/ibm-engineering-lifecycle-management-v7-0-3-is-available-today-sign-up-for-the-launch-webinar-on-november-7/)
- [Configure Work Item linking (Polarion 20 admin guide)](https://docs.plm.automation.siemens.com/content/polarion/20/help/en_US/user_and_administration_help/administrators_guide/configure_work_items/configure_work_item_linking.html)
- [Polarion glossary (Polarion 20)](https://docs.plm.automation.siemens.com/content/polarion/20/help/en_US/user_and_administration_help/glossary.html)
- [ILinkedWorkItemStruct (Polarion scripting SDK)](https://testdrive.polarion.com/polarion/sdk/doc/scripting-api/pages/com_polarion_alm_tracker_model_ilinkedworkitemstruct.html)
- [Siemens PLM Linked Work Items API (apis.io) and its OpenAPI file](https://artifacts.apis.io/siemens-plm/openapi/siemens-plm-linked-work-items-api-openapi.yml)
- [Polarion Benefits Guide (2012, PDF)](https://support.industrysoftware.automation.siemens.com/docs_general/polarion/manuals/polarion_qa_benefit_guide.pdf)
- [Polarion ALM 2304 What's New (Siemens blog, 18 Apr 2023)](https://blogs.sw.siemens.com/polarion/polarion-alm-2304-whats-new-and-noteworthy/)
- [Workflow extension: Advanced Suspect (Polarion extensions, 2014, withdrawn)](https://extensions.polarion.com/extensions/51-workflow-extension-advanced-suspect)
- [Use case: a customer requirement changes (polarion.code.blog, Jun 2020; independent)](https://polarion.code.blog/2020/06/28/use-case-a-customer-requirement-changes-impact-analysis-and-staying-consistent/)
- [Links between work items and their intended meaning (Siemens blog, May 2007)](https://blogs.sw.siemens.com/polarion/links-between-work-items-and-their-intended-meaning/)

Failed: Polarion help "Suspect links" on three hosted instances (login redirect, robots disallowed); qademo.polarion.com linking guide (robots unreachable); direct curl of the apis.io OpenAPI file (proxy 403; read via WebFetch instead).
