Snapshot as of 2026-12-10. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#757709dc-86a1

# Review: PTC Codebeamer suspect propagation

PTC Codebeamer (formerly Intland Software) suspect propagation on reference fields and associations · as of 2026-12-10 · reviewer Claude · depth Light · tool type Adjacent: requirements traceability · basis desk research; hands-on no; Amos's notes no · sources opened 14 (4 more failed) · evidence tier B (primary help pages for r2.2–r3.3 plus PTC community threads; no independent review)

**Expected idea:** "Multi-level suspect propagation rules declared per reference field." · **Held?** partly (the per-field rules hold; multi-level propagation doesn't) · **Matches queue description?** partly

## 1. What's different here

The forcing question: if Codebeamer disappeared, the lost idea would be **reviewing a suspect link as a field-level merge**. The reviewer sees the upstream changes that triggered the flag, beside a per-field diff, and can copy chosen fields across in either direction. The suspect flag works both as a staleness signal and as a sync channel between a source and its derived copy.

1. **The suspect review is a directional, field-level merge, with the upstream change shown beside the flag. Extends P-60 (with P-01 and P-79 as the diff/merge priors); it is a "usually missing" item for the field, found shipped.** Opening a suspected reference shows a Changes tab ("the changes in the referred item which triggered the SUSPECTED badge"), a Derived Item Changes tab (changes on the holder's side) and a Merge tab listing every differing field, not only the triggering ones. The merge can run "from the referred item to the work item or the other way round", per field or all at once from the top row. "Clear Suspected" closes the flag without merging. Merge works only between items of the same type, so for requirement → test case links the review reduces to the diff plus Clear (documented, r3.0). Codebeamer 10.1 added a "suspected changes history": a summary of all changes made on an item since it was first marked as having a suspected link (10.1 release page text seen only as a search-result extract; the page didn't render). Per P-60/P-61, Jama and IBM show no change beside the status; IBM says link validity is not a configuration comparison tool. Upstream diff previews and per-field sync already exist for reuse links (P-01: Open edX, Figma; P-79: CourseMapper three-way merge); what Codebeamer adds is that pairing on a validity flag between separately owned items, runnable in either direction.
2. **Direction is declared per relation, and every field triggers suspicion unless it opts out. Extends P-60.** Each reference field (as a default), each individual reference and each association carries Propagate suspects plus either Reverse direction (flag when the *holder* changes) or Bi-directional (flag when either end changes). The two options exclude each other (documented, r3.0–r3.3). On the trigger side, every tracker field has two separate opt-outs: **Omit Suspected when changing** (edits don't raise the flag) and **Omit Merge** (edits are listed but can't be merged) (documented, r3.2). Jama has the reverse default: an admin opts fields *in* ("Use to Trigger Suspect"). In a PTC community thread, a user found suspicion raised only by description edits, and the accepted answer says to check that the custom field doesn't have "Omit Suspected when changing" set (undated; the fix isn't confirmed by the poster).
3. **Suspect state is readable by rules, so it can block. Extends P-60, and it is a "usually missing" item (blocking rules), found documented.** `hasSuspectedLink`, `hasUpstreamSuspectedLink` and `hasDownstreamSuspectedLink` exist as computed-field expression functions, "Codebeamer 9.4.0 and newer" (documented, Codebeamer X guide r3.2). The State Transitions page lists "suspected reference guards" (Has Suspected Link, Has Upstream Suspected Link, Has Downstream Suspected Link) for transitions (documented, Codebeamer X guide r3.1/r3.3), so a state change can be refused while suspects remain; the 9.4.0 date for the guards comes from a codebeamer.com wiki snippet only. The suspect also reaches documents, wiki pages and dashboards through associations (documented, r3.1).
4. **The policy is moving from per-link to per-field. Lineage note (stated intent, no date or reason).** Per-reference overrides of the field's propagation setting now need a "suspect propagation override" feature flag, and the r3.3 help says the flag "is intended to be removed in a future version". The 3.1 release post lists "Enforce Suspect Link Configuration" (undated post, no description). Taken together, PTC is retreating from per-instance propagation choices towards one declared policy per relation kind (Claude's read).

**Most instructive failure: there is no multi-hop propagation and no record of the judgment.** Every help version opened describes suspicion between one holder and one referred item only. The Traceability Report shows a badge per link (gray = propagation configured, red = suspected) and computes no indirect suspicion. A cascade happens only when a person *merges* a change into the middle item, because that edit raises the middle item's own downstream flags (Claude's inference from merge = edit; not documented). Clear stops the cascade and records nothing: no reason field or clear history was found, and a bulk "Clear all suspected links in all pages" checkbox in the Inspect All Changes dialog exists (community answer, 19 Mar 2025, by a community member, not confirmed as PTC staff). Codebeamer also had a second propagation mechanism, "Propagate Unresolved Item Dependencies", which raised a UID badge while associated items were unresolved (Codebeamer X associations help, r3.1). It was deprecated with 3.0 for "low adoption rates" and maintenance complexity from upcoming architecture updates (PTC community announcement, 19 Dec 2024; the announcement itself doesn't describe the feature).

## 2. Snapshot

Codebeamer is a commercial ALM suite (PTC since 2022) in which typed reference fields and ad hoc associations between tracker items can each propagate a suspect flag in a declared direction when the other end changes, with per-field opt-outs on the trigger side. The flag is cleared by a person, either directly or through a merge dialog that diffs the two items and can copy fields across.

## 3. Baseline check (Adjacent fields map, requirements-traceability row)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Suspect flag raised when an upstream item changes | Present | Per reference field (default), per reference and per association; a direction option on each |
| Trigger scoped by field | Present (inverted) | Opt-out per field (Omit Suspected), where Jama is opt-in |
| Cleared by a person, per link or in bulk | Present | Clear icon, Clear Suspected checkbox in the merge dialog, mass Inspect All Changes, bulk clear across pages |
| Coverage matrix | Present (not reviewed) | Traceability Browser and Report; levels configurable, capped by `maxNumberOfLevels` |
| Downstream-only flags (one hop) | Partly | One hop, but direction is selectable (forward, reverse, both) |

Usually-missing items checked: **upstream change shown beside the Suspect status: found shipped** (Changes tab; 10.1 suspected changes history, snippet only). **Blocking rules: found** (functions and suspected-reference transition guards documented in the Codebeamer X guide; introduction date from a snippet). **Judgment record when a flag is cleared: missing** (no reason or clear history found). Beyond baseline: field-level merge in both directions; suspicion on associations to documents, wiki pages and dashboards. Lens applied: only the suspect mechanism and its data model were reviewed, plus the ID mapping in section 6. Reviews, baselines, branching and Codebeamer AI were skipped.

## 4. Facts

- **Maturity:** Reference settings since codeBeamer 8.0.0, and Reverse direction, Bi-directional and Unresolved Dependencies since 9.3.0 (Intland wiki, search snippets only). Suspected-link functions since 9.4.0 (documented). Mass inspection of suspected changes since 9.5 (release page snippet), suspected changes history since 10.1 (snippet), "Mass Suspect" performance work in 21.x (PTC blog snippet). Versions renamed to 2.x/3.x under PTC; help is current to r3.3. A 22.10 bug fixed parallel mass-suspected merge requests (release notes snippet).
- **Output standards:** "standards-based traceability with IBM ETM, including Linking, Suspects" and a Windchill service principal "to identify Suspected relationships with Parts" (3.1 release post, bullet titles only; OSLC is named for the Windchill connection, not for suspects); REST (Swagger v3).
- **Source format and openness:** proprietary server database; the REST association model exposes `propagatingSuspects`, `biDirectionalPropagation` and `propagatingDependencies` booleans; the working-set mapping API uses `referenceData.suspectPropagation` with the value `DO_NOT_PROPAGATE` (other enum values unverified). No endpoint for clearing or reading the suspected state was found.

## 5. Data model

```
Tracker (item type)
  Field {name, omitSuspectedWhenChanging: bool, omitMerge: bool}          documented (r3.2)
  ReferenceField {datasource: Work/Config items,
                  defaultPropagation: {propagateSuspects, reverse | biDirectional},   documented (r3.2/r3.3)
                  defaultVersion: none(latest) | currentHEAD}             documented (r3.2)

TrackerItem (versioned; history per item)
  Reference (value of a ReferenceField, held by the downstream "original work item")
    {target: TrackerItem, baseline | version pin?,                         documented (r3.0)
     propagateSuspects, reverse | biDirectional,                           documented; per-reference override behind a feature flag (r3.3)
     suspected: bool}                                                      inferred from the UI (badge); not in the API pages opened
  Association {type: depends|derived|copied-from|related|... (one per type per pair),
               from, to (item, document, wiki page, dashboard, URL),
               propagatingSuspects, biDirectionalPropagation,              from API docs (Swagger r3.2)
               reverseDirection                                            documented (CBX help r3.1); not in the API request body
               propagatingDependencies (deprecated 3.0),                   from API docs + announcement
               baseline: latest | currentHEAD,
               suspected: bool}                                            inferred from the UI
  SuspectReview (computed, not stored)
    changesTab = referred-item changes that triggered the badge                        documented (r3.0)
                 (10.1+ "suspected changes history": all changes since first suspected) snippet only
    derivedItemChangesTab, mergeTab = all differing fields (same item type only)     documented
    actions: apply field L→R | R→L, apply all, Clear Suspected                         documented
    clear reason / clearer / time                                                      not found
Rule functions: hasSuspectedLink, hasUpstreamSuspectedLink, hasDownstreamSuspectedLink (9.4+)   documented (computed fields)
Transition guards: Has Suspected / Upstream / Downstream Suspected Link                       documented (CBX State Transitions)
```

- **Relations are typed records** (reference fields typed by tracker; associations by association type). Direction and propagation sit on each relation. The field default is now the policy, and per-relation overrides are being phased out.
- **The trigger scope is a property of the upstream schema** (Omit flags per field), and the propagation policy belongs to the relation kind. These are two independent declarations, similar to the per-kind trigger policy in the digest's option (b).
- **Status is a mutable boolean on the edge** (P-60 form), not a content-keyed assertion (P-61). It therefore can't be shared across baselines, and revert doesn't restore an earlier judgment (Claude's inference; baseline behaviour not documented).
- **Version pinning is per relation** (baseline, version or Current HEAD), so a pinned reference is a different reading of "valid" (pinned to what was judged). Whether pinned references still go suspect is undocumented.
- **No judgment record and no transitive state.** An item's suspect status is the disjunction of its links (`hasSuspectedLink`) and doesn't inherit anything from two hops away.

## 6. How it works (beyond baseline)

**What it would look like in an ID tool (Claude's inference).** The chain is objective → alignment → assessment item → feedback and translations. In Codebeamer's model each arrow is its own relation kind with a declared direction and trigger fields:
- *Objective → alignment.* Forward propagation; trigger on the objective's statement, condition and criterion; omit on tags and owner.
- *Alignment → item.* The alignment record itself (P-110) propagates forward to the item; reverse propagation from the item back to the alignment is useful when an item's cognitive demand is edited.
- *Item → feedback.* Forward; trigger on the stem, key and distractors.
- *Item → translation.* Forward, with Omit Merge on fields translators must not overwrite. The field-level merge becomes "copy source change into this language's draft for the fields that aren't language text" (media, scoring, IDs), and the Changes tab becomes the translator's "what changed since you last checked" view.

A multi-hop cascade appears only when each owner acts. An objective edit flags alignments. An alignment owner who updates the alignment raises suspicion on items. An item author who edits raises it on feedback and translations. A "no change needed" judgment stops the cascade at that hop, which is arguably correct, but it leaves no record that the downstream hops were considered.

**What it would cost in an ID tool (Claude's inference).**
- (a) Schema work. Someone has to set trigger fields per item type and direction per relation kind, which designers won't do, so the tool has to ship defaults.
- (b) Flag floods. The opt-out default floods the queue (every unmarked field triggers) unless shipped defaults omit cosmetic fields.
- (c) No audit. With no judgment record, an accreditation or QA reviewer can't see why a translation or item was kept after an objective changed.
- (d) Lost signal. Bulk clear erases the signal; Codebeamer users ask for exactly this (Mar 2025).
- (e) Narrow merge. Merge works only between same-type items, which in ID covers language variants, editions and copied items but not objective → item.
- (f) Silent hops. Without computed multi-hop status, a translation can sit two hops below a changed objective with no badge until the item author acts.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copies linked by `was copied from` / `is derived from` associations or references can propagate suspicion and take field-level merges in either direction; Omit Merge protects fields |
| Updating a delivered course (and learner progress) | n/a |
| Localization and variants | Not a feature; same-type merge plus suspicion could carry language variants (Claude's inference) |
| Identity of items and records | Tracker item IDs with versions; references can pin a baseline or version |
| How AI writes reach content | Not reviewed (Codebeamer AI out of scope) |
| How review or sign-off binds to content | Not reviewed; suspected-reference transition guards can refuse a state change while suspects remain (documented, CBX guide) |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Trigger scope: opt-in vs opt-out per field | Opt-out (Omit Suspected) | New and custom fields are covered by default | Noise unless cosmetic fields are marked; a typo still flags | r3.2 help; community thread |
| Policy: per relation instance vs per relation kind | Moving to per kind (override behind a flag "intended to be removed"; "Enforce Suspect Link Configuration", 3.1) | Consistent, auditable behaviour; less config drift | Loses legitimate exceptions per link | r3.3 help; 3.1 post |
| Direction | Declared per relation: forward, reverse, both | Models holder-side changes (e.g. test edits that may break the requirement link) | Bi-directional doubles flags; reverse and bi-directional are exclusive | r3.0–r3.3 help |
| Clearing: judgment vs sync | Clear and merge in one dialog | Fixing and clearing happen in one place, with the change visible | Clear records no reason; same-type limit | r3.0 help; r3.3 mass processing |
| Hop depth | One hop; cascade only through human edits | No flood across deep graphs | Distant dependents stay silent; no "considered and kept" trace | all help versions opened (absence) |
| Second mechanism (status dependency) | Removed in 3.0 | Less maintenance | Status-based propagation now needs workflow configuration | PTC announcement, 19 Dec 2024 |

## 8. Reversals and removals

- **R-154: Propagate Unresolved Item Dependencies deprecated** (announced 19 Dec 2024, effective with Codebeamer 3.0). The option raised a UID badge while associated items were unresolved, could not combine with Reverse direction or with a baseline/version pin, and excluded test runs, reviews and SCM items (feature description from the Codebeamer X associations help r3.1, not from the announcement). **Stated reason:** "low adoption rates" and maintenance complexity from coming architecture changes. **Replacement:** workflows that reopen dependent items and refuse resolution while dependencies are open. **Claude's read:** a second, status-keyed propagation channel beside the content-keyed suspect didn't earn its keep. Users got blocking from workflow guards instead. That is evidence for one validity mechanism with pluggable trigger policy (open question, option b) over several parallel per-kind mechanisms (option a).
- **Lineage note, not a reversal: per-reference propagation overrides slated for removal** (r3.3 help: override feature "intended to be removed in a future version", so tracker-level options "can no longer be overriden at the reference level"; the 3.1 release post lists "Enforce Suspect Link Configuration"). The removal date isn't stated and the post is undated on the page. **Stated reason:** none found. **Claude's read:** propagation policy is moving onto the relation kind, which again supports a per-kind trigger policy. Kept as a lineage note: the evidence is a versioned help statement of intent with no date and no stated reason, not a shipped removal.
- Change history sources checked: help r2.1, r2.2, r3.0–r3.3, the 3.3 fixed-SPR list (search snippet), the 22.10-LTS release notes (snippet), the community 3.1 release post, and the 9.4, 9.5 and 10.1 release pages (snippets only; codebeamer.com wiki pages didn't render).

## 9. Against Amos's problem list

Problem 9 (QA restarts after every change): per-field opt-outs plus per-relation direction narrow what goes stale, and the Changes tab shows only what changed. Nothing notable on: 1a–1g, 2, 3, 4, 5, 6, 7, 8, 10.

## 10. Distribution and standing

An enterprise ALM suite sold to regulated engineering (automotive, medical, aerospace), acquired by PTC in 2022. No adoption data was gathered for this mechanism.

## 12. Implications for SuperStructure (all Claude's leans)

**Pattern cards:** the draft proposed one new card (*suspect review as a directional field-level merge with the upstream change shown*); verification demoted it to an extension of P-60 with a contrast line on P-01, because upstream diff previews and per-field sync already sit in P-01 and P-79 (see "For the main session"). Extend P-60 (opt-out trigger fields, declared direction per relation, rule-readable state, policy moving to per kind, no multi-hop); add a contrast note to P-67 (cascade by owner action without a save-time choice).

**Pitfalls:**
- Bulk clear with no reason recorded wipes the signal. Require a reason or at least a "kept: no change needed" record per hop.
- One-hop flags leave distant dependents (translations two hops below an objective) silent. Compute a derived "upstream changed N hops away" status for display even if flags stay one hop.
- An opt-out trigger default floods the queue. Ship per-kind trigger defaults that already omit cosmetic fields.

**Feature scope candidates:**
- Per-relation-kind propagation policy (direction plus trigger fields), declared in the schema, not per link · designed for in v1 · Codebeamer is retreating from per-link overrides.
- Suspect review showing the upstream change beside a field diff, with copy-across for same-kind dependents (language variants, editions, copies) · v1 for translations · this closes the field's "usually missing" gap and doubles as variant sync.
- Rule-readable validity state (blocking publish or approval while dependents are suspect) · Later, designed for in v1.
- Computed transitive "affected" view (not flags) over objective → alignment → item → feedback and translation · Open · Codebeamer and Jama both lack it.

**ADR candidates:** this adds to the existing "alignment validity record" and "derived-from relation" ADRs rather than creating new ones. Evidence to cite: the trigger policy belongs to the relation kind and the trigger scope to the upstream schema; these are separate declarations (Armature).

**Open questions:**
- New evidence for **"ONE validity mechanism for every kind of dependent"**. Codebeamer runs one mechanism for references and associations across item types, documents, wiki pages and dashboards, with direction and trigger fields as per-kind policy, and it removed its second, status-based mechanism for low adoption. That supports option (b). It adds no multi-hop case.
- New question: **does a "no change needed" judgment at one hop count as a judgment for the hops below it?** Options: (i) stop the cascade (Codebeamer, by default), (ii) carry an "upstream changed, kept at hop k" note downward, (iii) compute transitive suspicion regardless of clears. Lean: (ii).

## 13. Gaps

- **Multi-hop propagation:** not found in any help version opened. This rests on absence plus the Traceability Report's per-link badges; a Codebeamer admin could confirm it. Whether a merge-induced edit cascades is Claude's inference.
- **Clear audit:** no clearer, time or reason documented. The item history may log clears (unverified).
- **The 10.1 suspected changes history and the 9.4.0 date for suspect guards:** known only from search-result extracts of codebeamer.com pages, which rendered as a landing page in WebFetch and were refused by the proxy for curl. (Guard use itself is now documented in the Codebeamer X State Transitions page.)
- **Baselines and branches:** whether pinned references go suspect, and how suspects behave across branches or Delta Merge, wasn't checked.
- **Review hub / sign-off interaction:** not checked.
- **REST:** no read or clear endpoint for `suspected` found; the full Swagger schema wasn't opened (support.ptc.com was blocked for curl).
- **Release dates:** dates for 3.0 and 3.1 weren't found on the pages opened.
- No hands-on use or account.

## 14. Sources (accessed 2026-12-10)

- [Propagate Suspects – Reference (r3.0)](https://support.ptc.com/help/codebeamer/r3.0/en/codebeamer/user_guide/ug_propogate_suspects_reference.html)
- [Tracker Item Reference Settings (r3.0)](https://support.ptc.com/help/codebeamer/r3.0/en/codebeamer/user_guide/ug_tracker_item_ref_settings.html)
- [Setting Default Reference Settings Per Field (r3.2)](https://support.ptc.com/help/codebeamer/r3.2/en/codebeamer/user_guide/ug_set_default_ref_settings.html)
- [Configuring Reference Fields for Trackers and Work/Config Items (r3.3)](https://support.ptc.com/help/codebeamer/r3.3/en/codebeamer/user_guide/ug_tracker_ref_fields.html)
- [Managing Associations (r3.2)](https://support.ptc.com/help/codebeamer/r3.2/en/codebeamer/user_guide/ug_associations.html)
- [Codebeamer X Managing Associations (r3.1)](https://support.ptc.com/help/codebeamer/r3.1/en/codebeamer/cbx_user_guide/cbx_trackers/cbx_ug_associations_2.html)
- [Mass Processing Suspected Changes (r3.3)](https://support.ptc.com/help/codebeamer/r3.3/en/codebeamer/user_guide/ug_mass_process_suspected_changes.html)
- [Suspected Reference Functions (r3.2, Codebeamer X guide)](https://support.ptc.com/help/codebeamer/r3.2/en/codebeamer/cbx_user_guide/cbx_trackers/cbx_ug_suspectedref_funcs.html)
- [Traceability Report (r2.2)](https://support.ptc.com/help/codebeamer/r2.2/en/codebeamer/user_guide/1822415.html)
- [Association operations, Swagger (r3.2, zh_CN)](https://support.ptc.com/help/codebeamer/r3.2/zh_CN/codebeamer/developers_guide/swagger/16950169.html)
- [Codebeamer 3.3 Help Center index](https://support.ptc.com/help/codebeamer/r3.3/en/codebeamer.html)
- [PTC Community: Deprecation of "Propagate Unresolved Item Dependencies" (19 Dec 2024)](https://community.ptc.com/codebeamer-445/deprecation-of-the-propagate-unresolved-item-dependencies-feature-161125)
- [PTC Community: Codebeamer 3.1 has released](https://community.ptc.com/t5/Codebeamer/Codebeamer-3-1-has-released/m-p/1029791)
- [PTC Community: Automate creation of suspected link when updating custom fields](https://community.ptc.com/t5/Codebeamer/Automate-Creation-of-Suspected-Link-when-updating-Custom-Fields/m-p/993012)
- [PTC Community: Bulk edit suspected flags in codebeamer (19 Mar 2025)](https://community.ptc.com/codebeamer-445/bulk-edit-suspected-flags-in-codebeamer-163738) (opened in verification)
- [Codebeamer X State Transitions (r3.1/r3.3)](https://support.ptc.com/help/codebeamer/r3.1/en/codebeamer/cbx_user_guide/cbx_trackers/cbx_11108.html) (opened in verification)
- Search snippets only (cited as such): codebeamer.com wiki 31276 (Tracker Relations), 5980697 (9.4), 7372225 (9.5), 10600228 (10.1), 24899618 (22.10-LTS release notes); PTC blog on Codebeamer 21.
- Failed fetches: codebeamer.com/cb/wiki/31276, /10600228, /5980697 and /84812?version=35 (WebFetch returned the landing page; curl refused by the proxy); curl to support.ptc.com was refused by the proxy.


## Verification

Verified 2026-12-10 by a separate agent: 22 claims checked; 4 corrected, 2 softened, 1 upgraded (blocking guards documented); 2 retags (proposed card folded into P-60; the per-reference override removal demoted to a lineage note).
