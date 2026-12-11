Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#d0f43743-a10d

# Review: Jama Connect

Jama Connect (Jama Software) · as of 2026-11-27 · reviewer: Claude · depth: Light · tool type: Adjacent: requirements traceability · basis: desk research; hands-on: no; Amos's notes: no · 28 sources opened (2 failed) · evidence tier: B (vendor docs, API, IBM docs for contrast; little independent evidence on Jama)

**Expected idea:** Suspect links flagged when an upstream requirement changes; coverage matrices · **Held?** yes (suspect is field-scoped per item type; coverage = actual ÷ expected links) · **Matches queue description?** yes

## 1. What's different here

1. **Suspect links scoped by field, cleared by a person.** Each relationship record has a `suspect` boolean. Per item type, an admin marks which fields "Use to Trigger Suspect". Changing one of them on an upstream item flags every link to its downstream items: the downstream item shows "Suspect Item", the upstream one "Causing Suspect". People clear flags per link ("Clear") or all visible ones ("Clear All"); a Swagger-generated third-party client lists `DELETE /relationships/{relationshipId}/suspect` (independent: systelab/jama-api, spec origin unconfirmed). Nothing clears itself. (Vendor says: help pages; the `suspect` Boolean on relationships is in Jama's own Velocity API javadoc, `RelationshipDTO.getSuspect()`.) **New (P-60)**, proposed card P-60. It is the general case that P-50's Limits line points to (Atlas flags only on retirement).
2. **Coverage as established links over expected links, with the expected links declared as rules.** Rule sets (the "Traceability Information Model") pair an upstream item type, a downstream item type and a relationship type. Rules marked "For coverage" define the links a project expects. Live Trace Explorer (new in 9.28.1, 19 Nov 2025, off by default; GA status not stated) shows coverage % from the project's rules (per-tile display unverified), an overall trace score, and shows suspect links separately as a quality measure. The 2022 benchmark defines its Traceability Score as established relationships divided by expected ones; the help page doesn't give Live Trace Explorer's formula. (Vendor says.) **Extends P-11 / P-46**: expectations are data on type pairs, and completeness is kept apart from validity.
3. **Validity keyed to a version pair (IBM DOORS Next, the contrast case).** In IBM's "link validity" (Valid, Invalid or Suspect), which from 7.0.0 replaces suspicion profiles even in DOORS Next projects without configuration management, status belongs to the two artifact versions at a link's ends plus the link type. Since 7.0.3, only attributes marked "Affects Link Validity" change it. If the content returns to a known state, the earlier status comes back, and configurations holding the same version pair share the status. (Vendor says: IBM docs.) **New (P-61)**, proposed card P-61.
4. **Instructive failure: the review's own approval makes the review look stale.** Jama versions an item on every status change by default. Finalizing a review sets items to Approved, which creates new versions, which the review reports as "Pending Updates". The workaround turns off versioning on status change and gives up status diffs and status-at-baseline (vendor KB, 26 Sep 2025). **Extends P-18** as a limit: binding must tell content fields from workflow fields.

*If Jama disappeared, the lost idea would be field-scoped suspect links:* a change to the meaning of an upstream record keeps each downstream link flagged until a person decides.

## 2. Snapshot

Jama Connect is a cloud and self-hosted requirements and traceability platform for regulated product development (medical, automotive, aerospace). Standards there demand bidirectional traces to verification that are kept current when requirements change (for example NASA SWE-052).

## 3. Baseline check

There is no baseline for this adjacent type yet. Against the row in the Adjacent fields map:

| Expectation (map row) | Present / partial / missing | Note |
|---|---|---|
| Suspect links when an upstream item changes | Present | Per-type trigger fields; flags downstream only; cleared by hand |
| Coverage matrices | Present | Trace View; Live Trace Explorer coverage % and Trace Score |
| Review pinned to revision (P-18) | Partial | Feedback belongs to a review revision; each revision makes a baseline automatically; signatures bind to the review or baseline |

Lens: only links, suspect, rules, coverage, versions and review binding were reviewed. Test, risk and integrations were skipped.

## 5. Data model

```
ItemType { fields: Field[] }                                         -- documented (admin help)
Field { name, type, readOnly, isRequired, allowApiOverwrite,
        useToTriggerSuspect: bool,                                    -- documented; default unstated
        synchronize: bool }                                           -- documented: change flags synced copies "out of sync"
Item { id, itemType, fields{}, version: int }                         -- from API (/items, /abstractitems/{id}/versions)
ItemVersion { item, versionNum, changeDetails, comment, date, user }  -- documented; new version per field change
                                                                      --   (and per status change, by default)
Relationship { id, fromItem (upstream), toItem (downstream),          -- from API (Velocity RelationshipDTO)
               relationshipType: id, suspect: bool }                  -- suspect from vendor API javadoc; clear endpoint from 3rd-party client
RelationshipType { id, name }                                         -- from API (ids only seen); names org-defined
RuleSet (TIM) { name, projects[1 rule set per project],               -- documented
                allowUnlistedTypes: bool,
                rules: Rule[] }
Rule { upstreamItemType, downstreamItemType, relationshipType,
       forCoverage: bool }                                            -- documented; no cardinality field found
ItemStatusIndicator (computed) { upCount, downCount,                  -- documented
       flags: Orphan | MissingDownstream | Suspect | CausingSuspect }
Baseline { id, name, signed, items: VersionedItem[],                  -- from API (/baselines,
           relationships: VersionedRelationship[] }                   --   /versioneditems/{id}/versionedrelationships)
Review { revisions: ReviewRevision[], moderator, reviewers, approvers }-- documented
ReviewRevision { baseline (auto), feedback[] }                        -- documented: "all feedback is associated with a revision"
Signature { user, role, meaning: "I approve the content of this review",
            reason?, timestamp, target: Review | Baseline }           -- documented
```

- **Suspect lives on the edge.** Item badges are computed from edges, so clearing one link leaves an item's other suspect links in place (inferred from per-link Clear).
- **What counts as meaningful is item-type policy, not decided per edit.** Authors can't mark an edit as cosmetic.
- **Rules alert; they don't block, and they aren't retroactive.** Existing violating links stay; in cross-project links the source project's rules apply.
- **The flag is mutable, with no recorded judgment.** No page says whether baselines keep suspect state (contrast IBM's version pairs).
- **The UI caps the list.** The suspect list is "hard-coded" to 100 results; anything beyond needs a custom filter (vendor KB, Feb 2025).

## 6. How it works (beyond baseline only)

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Synced items: a per-field "Synchronize" property flags copies out of sync (separate from suspect) |
| How review or sign-off binds to content | Review revision → automatic baseline; signature on the review or baseline; reopening revokes the approver's signature; a baseline created from a signed review can't be deleted |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Staleness: flag on edge ↔ re-key ↔ version-pair validity | Flag on edge (IBM moved to version pairs in 7.0) | Simple, visible | Flags pile up; "Clear All" wipes the signal; reverts aren't remembered | Jama help; IBM docs |
| Meaning vs cosmetic: author decides ↔ field policy | Field policy | Predictable | A typo fix in a triggering field flags every downstream link | Field properties |
| Review: lock ↔ detected updates | "Pending updates", new revision by hand | Authors keep working | False positives from status versioning | KB, Sep 2025 |

## 8. Reversals and removals

- **IBM DOORS Next: suspicion replaced by link validity** (contrast tool). IBM docs: "Starting from 7.0.0 release suspicion profiles are no longer supported" for DOORS Next projects without configuration management. IBM staff on jazz.net (16 Nov 2021) say validity "depends on the content of its source and target artifacts" and is stored in a global table. The 7.0.0 release date is unconfirmed. *Lesson (Claude's read):* once variants exist, a mutable per-link flag stops working, and status has to attach to the versions it judged.
- **Jama: no removal of suspect or trace features found.** Checked release notes 9.28.1 (19 Nov 2025: Live Trace Explorer new, off by default; self-hosted) and 9.39 (28 Aug 2026: a setting that blocks finalizing a review until all approvers finish; Jama MCP). 9.28.x (self-hosted) also limited REST API access to named creators.

## 9. Against Amos's problem list

Notable on 3, 6, 9 and 10 only through the mechanism itself: change triggers targeted re-checks, not a full restart. Nothing notable on the rest.

## 10. Distribution and standing

A profession standard in regulated engineering, where adoption is driven by compliance (DO-178C, ISO 26262, FDA, NASA NPR 7150.2).

## 12. Implications for SuperStructure (all Claude's leans)

**What the mechanism would look like in an ID tool.** Objectives are upstream; assessment items, activities and pages are downstream.

```
Objective { id, statement*, condition*, criterion*, bloomLevel*, notes, tags }   -- * = affectsAlignment (type policy)
Alignment { id, from: Objective, to: Item|Activity, type: assesses|practises|teaches,
            validity: { status: valid|suspect|invalid,
                        judgedAt: { fromRev, toRev },                            -- IBM-style version pair
                        by, at, note } }
AlignmentRuleSet { rules: [{ from: Objective, to: AssessmentItem, type: assesses, forCoverage: true }, …] }
Coverage(view)  = established forCoverage links / expected (per objective, module, course)
Validity(view)  = share of coverage links with status valid at current revisions
```

Rewording an objective's statement or criterion flags every `assesses` link until someone confirms "still measures this" or re-points the link; retagging doesn't. Reverting restores earlier judgments. A review sign-off becomes validity judged at a revision pair, one record for both ADR candidates.

**Costs:** *flag fatigue* (objectives are reworded far more often than safety requirements, so designers will reach for Clear All and the signal dies; field scoping and version-pair memory reduce this but don't remove it); *judgment lands on the downstream owner*, often an SME who needs the upstream diff shown inline; *policy design* (who decides which objective fields carry meaning); *versioned records everywhere*, across two histories (the open question on content vs hub history); the *status-change trap* (1.4).

- **Pattern cards:** P-60, P-61; extends P-11, P-46, P-18, P-50. Contrast P-52: Fluent changes identity; Jama keeps identity and flags the edge.
- **Pitfalls:** bulk clearing with no record of who judged; rules that only alert; a UI that silently caps the list.
- **Feature scope candidates:** suspect alignment links on meaning-bearing objective edits · v1 · problems 3 and 10. Coverage and validity as separate figures · v1. Version-pair validity with restore on revert · Later, designed for in v1.
- **ADR candidates:** alignment relations carry a validity record (status, judged-at revision pair, by, note) · Armature · merges the sign-off-tied-to-revision and archive-only candidates. Type policy marks fields that affect alignment validity; workflow fields never make content revisions · Armature. Alignment rule sets (type pair, relation type, forCoverage) as data · Armature.
- **Open questions:** new evidence for "freeze or snapshot an open review": Jama is option (c), with automatic baselines and a documented false positive. New: does a suspect flag still apply to alignment frozen under P-17? Lean: yes, since freezing protects history and suspect asks for a forward judgment.

## 13. Gaps

- No hands-on use. The API reference page was truncated before its relationships section, so the clear endpoint comes from a third-party Swagger-generated client (whether its spec is Jama's is unconfirmed); the `suspect` field is confirmed in Jama's Velocity javadoc.
- Unknown: the trigger's default and supported field types; whether relationship or status edits trigger suspect; who may clear; whether clears are audited; whether baselines keep suspect state; the per-tile coverage formula; cardinality rules (none found).
- Unconfirmed: IBM's 7.0.0 date and Polarion's trigger rules (only its "Auto Suspect" default was found). No Jama practitioner evidence on flag fatigue.

## 14. Sources

All accessed 2026-11-27.
- [Clear suspect links (Jama help)](https://help.jamasoftware.com/en/manage-content/coverage-and-traceability/relationships/clear-suspect-links.html)
- [Not All Suspect Links are Displayed (Jama KB, Feb 2025, updated Sep 2025)](https://support.jamasoftware.com/hc/en-us/articles/34383432239373-Not-All-Suspect-Links-are-Displayed)
- [Add, edit, or delete fields (Jama admin help)](https://help.jamasoftware.com/en/administration/organization-administrator/managing-process/fields/add,-edit,-or-delete-fields.html)
- [Relationships (Jama help)](https://help.jamasoftware.com/en/manage-content/coverage-and-traceability/relationships.html)
- [Set up relationship rules (Jama admin help)](https://help.jamasoftware.com/ah/en/administration/organization-administrator/managing-relationships/set-up-relationship-rules.html)
- [Relationship status indicator (Jama help)](https://help.jamasoftware.com/en/manage-content/coverage-and-traceability/relationships/relationship-status-indicator.html)
- [Jama REST API reference](https://rest.jamasoftware.com)
- [Retrieving Baseline Items and Relationships via the Jama API (KB)](https://support.jamasoftware.com/hc/en-us/articles/41820804985101-Retrieving-Baseline-Items-and-Relationships-via-the-Jama-API)
- [systelab/jama-api (third-party client generated with Swagger Codegen)](https://github.com/systelab/jama-api)
- [RelationshipDTO (Jama Velocity API javadoc)](https://velocity.jamasoftware.com/latest/ProxiedVelocity-9-5/com/jamasoftware/velocity/api/RelationshipDTO.html)
- [Live Trace Explorer (Jama help)](https://help.jamasoftware.com/ah/en/manage-content/coverage-and-traceability/live-trace-explorer.html)
- [Jama Connect Features in Five: Live Trace Explorer (blog)](https://www.jamasoftware.com/blog/jama-connect-features-in-five-live-trace-explorer/)
- [Version 9.28.1 Self-hosted release notes (19 Nov 2025)](https://support.jamasoftware.com/hc/en-us/articles/40157598709005-Version-9-28-1-Self-hosted)
- [Version 9.39 Cloud release notes (28 Aug 2026)](https://support.jamasoftware.com/hc/en-us/articles/47709895842189-Version-9-39-Cloud)
- [Electronic signatures (Jama help)](https://help.jamasoftware.com/ah/en/collaborating-with-your-team/electronic-signatures.html)
- ['Pending Updates' banner appears in a review after finalizing it (KB, 26 Sep 2025)](https://support.jamasoftware.com/hc/en-us/articles/39880368615053--Pending-Updates-banner-appears-in-a-review-after-finalizing-it)
- [Publish a revised review (Jama help)](https://help.jamasoftware.com/en/reviews-in-jama-connect/moderator-tasks/publish-a-revised-review.html)
- [How reviews work (Jama help)](https://help.jamasoftware.com/ah/en/getting-to-know-jama-connect-features/how-reviews-work.html)
- [Find review baselines (Jama help)](https://help.jamasoftware.com/en/manage-content/baselines/find-review-baselines.html)
- [Item versions (Jama help)](https://help.jamasoftware.com/ah/en/manage-content/item-versions.html)
- [Requirements Traceability Measured & Benchmarked (press release, 24 Mar 2022)](https://www.jamasoftware.com/company/press/requirements-traceability-measured-benchmarked-for-the-first-time)
- [Requirements Traceability Benchmark (PDF)](https://www.jamasoftware.com/media/2024/01/requirements-traceability-benchmark.pdf)
- [Link validity (IBM ELM 7.2 docs)](https://www.ibm.com/docs/SSYMRC_7.2/com.ibm.jazz.vvc.doc/topics/c_linkval.html)
- [Suspect links for DOORS 7 (jazz.net forum, Nov 2021)](https://jazz.net/forum/questions/277872/suspect-links-for-doors-7)
- [Configure Work Item linking (Polarion 20 admin guide)](https://docs.plm.automation.siemens.com/content/polarion/20/help/en_US/user_and_administration_help/administrators_guide/configure_work_items/configure_work_item_linking.html)
- [SWE-052 Bidirectional Traceability (NASA Software Engineering Handbook)](https://swehb.nasa.gov/x/AwIfBg)
- [DO-254 and DO-178C Traceability Requirements (Altium, Feb 2025, updated Feb 2026)](https://resources.altium.com/p/do-254-and-do-178c-traceability-requirements-defense-electronics)
- [When Traceability Goes Awry: an Industrial Experience Report (Fucci et al., arXiv 2206.04462)](https://ar5iv.labs.arxiv.org/html/2206.04462)

Failed: Jama community thread "Relationship Status: it's complicated" (client error); IBM ELM 7.0.3 link validity page (client error; the 7.2 page was used).
