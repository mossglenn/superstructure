Snapshot as of 2026-12-11. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#eed5a889-2d0c

# Review: REDCap

REDCap (Vanderbilt University; consortium software) · as of 2026-12-11 · reviewer Claude · depth Light · tool type: adjacent field, research data capture (new row proposed for the Adjacent fields map) · basis: desk research; hands-on no; Amos's notes no · sources opened: 19 (1 returned no content) · evidence tier: A for the draft-mode rules, the five auto-approval options and the critical-change examples (the setting's own help text on a live install, release-note mirrors, seven guides from six institutions that agree); B for how classification reads stored data and for MLM changed-item flags (institution guides plus a third-party knowledge base that says it was checked against source; one institution page contradicts it); the source code is licensed to consortium partners and not public, so nothing here is from code.

**Expected idea:** Edits to an instrument already collecting data are held in Draft Mode and compared against collected data; edits that would delete or invalidate responses are flagged critical and routed to an administrator, safe edits auto-approve, and a data-dictionary snapshot is logged before and after. · **Held?** yes, with two corrections: the computed check is coarse (does the project, or the field, hold any data?), while per-value counts are shown to the human reviewer, not used by the rule; and the auto-approval threshold is a five-step policy dial set by each institution. · **Matches queue description?** yes.

## 1. What's different here

1. **A computed change class × stored-data presence that decides an approval route, not a version** (Extends P-37, P-42; proposed as a new card in the draft, retagged at verification). In production, instrument edits go into a draft overlay while the live project keeps collecting data. On submit, REDCap compares the draft with the live metadata and classifies it. The setting's help text names critical issues by example: "fields deleted, multiple choice options deleted, field type changed" (vendor says; live install, v14.9.1). A later release added a kind: deleting or moving an e-Consent anchor field "now gets listed as a critical issue" (vendor says; 14.5.15 LTS notes, 6 Nov 2024); that the list is vendor-maintained and grows is Claude's inference from that one addition. The class is combined with whether data exist: the most permissive option auto-approves unless the project has records *and* critical issues exist, and an admin must review whenever both hold (help text). At field level, removing a choice "will trigger a review, even if" that option was never selected in any record (KU guide). Safe drafts commit at once; critical ones go to an administrator, with a Compare table that "shows a summary of all data counts for values in that field" (KU example: a removed code 999 that "will affect 6 records"). The combination itself is not new: P-37 already holds Scenari, which cuts a new version only when the structure changed *and* participants have used the resource, and Torus computes major/minor. What REDCap adds is the outcome (auto-commit vs a second person, like Dozuki's class-to-approval mapping in P-42, but computed rather than declared) and per-value counts shown to that person. P-17's guards block instead; WeVideo's classes (P-148) decide rescoring and ignore whether data exist. The P-37/P-42 limit line "no tool combines change class with learner status" was already contradicted by Scenari in P-37; REDCap is a second, coarse instance (presence, not per-learner status). If REDCap disappeared, the lost idea would be the institution-set dial over a computed class (item 2), not the class × data check.
2. **An institution-set approval ladder** (Extends P-42; Claude found no card where the threshold is set by the institution rather than the author or vendor). Admins pick one of five options: never auto-approve; auto-approve only if no existing field was modified (additions and reorders); the same, or any change when the project has no records; auto-approve unless critical issues exist; or unless both records and critical issues exist. An optional extra condition holds new fields whose label or variable name matches keywords from the "Check For Identifiers" page (help text; KB RC-CC-04 says it is optional). The rule sits with the institution, not the author or the vendor.
3. **Variable names are the identity, and data outlive their definition** (Extends P-52, counter-model). Variable names can't be changed once in production (Wisconsin). A rename is treated as deleting one field and adding a new, empty one (DU: REDCap "sees that as deleting an existing question/variable and adding a new one"; KB FD-08). Data in a removed field are hidden, not purged, and "can reappear" if a field with the same name is created later (KB FD-08 and API-08, which say they were checked against source; independent). Name reuse could re-attach old responses to a different question (Claude's inference from that). Choice codes are separate from choice labels (`code, label | code, label`). Yale and UConn class a recode as "Possible label mismatch" because codes are "not automatically remapped"; whether REDCap's rule computes a recode as a critical option deletion is unverified (Claude's inference that it would).
4. **Translation staleness is a second, separate mechanism** (Extends P-77, P-67). Multi-Language Management (MLM, since 12.0.0, Nov 2021) lists items whose default text changed after translation in a "Review Changed Items" pop-up with old and new source text beside the translation; the user accepts one, edits it, or uses "Accept all translations as still valid" (KB RC-MLM-01 v1.6, Nov 2026; a 2022 manual excerpt). This flag is not part of the critical-change classification: an OHSU guide says that editing a field in draft gives no prompt to update its Spanish text, and the draft summary only says that translations were or weren't modified. MLM edits in production also require Draft Mode and are approved with the draft (12.0.0 notes, released 22 Nov 2021). The KB (independent; says checked against source) does not say whether a draft edit prompts translators; the OHSU guide says there is none, so the two do not actually conflict.

**Most instructive failure:** the check is all-or-nothing at the draft and coarse at the field. An admin can't accept some drafted changes and reject others (Wisconsin), and the automatic rule flags a choice removal whether or not anyone chose it, so admins must open Compare, the Codebook and exports to judge. Institutions fill the gap with long tables of "possible data loss" vs "label mismatch" kinds (Yale 2020, UConn 2023) and 1–2 business day reviews. Field-label rewording, which can change the meaning of every stored answer, is not among the help text's critical examples; it is caught only where institution policy asks an admin to look.

## 2. Snapshot

REDCap is a metadata-driven web application for building research surveys and case report forms and collecting data in them, distributed free to non-profit consortium partners who host it themselves (8,589 institutions in 167 countries per the vendor's undated counters). It sits in clinical and academic research data management, where instruments must change mid-study without corrupting data already collected.

## 3. Baseline check

No type applies; reviewed under the adjacent-field lens (mechanism plus data model; sections 9 and 10 one line each). Beyond the expected idea: Draft Preview Mode (15.0, early 2025, from release-note search snippets not opened) lets users enter throwaway data against drafted forms before submitting; form-level CSS came under Draft Mode with a side-by-side compare in 15.5.0 (Pitt notes); new instruments added in production get a default access level set by the institution once the draft is approved (help text).

## 4. Facts

- **Maturity:** created 2004, consortium since 2006; standard releases plus an LTS branch (release-note mirrors). Major: 12.0 added MLM (Nov 2021).
- **Source format and openness:** the data dictionary is an 18-column CSV and the same 18 keys in the API's Export Metadata (documented). Metadata import by API is "Development status only", so production changes by machine must go through the GUI (KB API-08). Source code licensed to partners, not public.

## 5. Data model

```
Project {status: development | production | analysis/cleanup; draft overlay while production}   documented
  Metadata = ordered FieldRow[]                                                                   documented (dictionary, API)
    FieldRow {field_name (identity; unique per project), form_name, section_header, field_type,
              field_label, select_choices_or_calculations ("code, label | ..."), field_note,
              text_validation_type_or_show_slider_number, text_validation_min/max, identifier,
              branching_logic, required_field, custom_alignment, question_number,
              matrix_group_name, matrix_ranking, field_annotation (action tags: @HIDDEN, @HIDECHOICE ...)}
  DraftMetadata = second copy of FieldRow[], committed whole on approval        documented behaviour; storage inferred
  Revision history: data-dictionary snapshot per approved production revision; manual
       snapshots; compare any two revisions or snapshots (11.3.2)                                documented (12.0.x notes)
       snapshot before every upload; comment and file on snapshots (17.5.0)                     unverified (no source opened)
  Data: value keyed by (record, event, repeat instance, field_name); checkbox per choice code
       exported as field___code; values survive field removal, hidden                               documented (KB) / storage inferred
  MLM Language {id, display name; translations keyed by item: field label, choice, note, survey
       text, alerts ...}; changed-item flag per translated item; translation snapshots            documented (KB, notes)
  e-Consent: consent-form version shown on each completed response (14.5.15)                     documented (release notes)
```

- **Enables:** a classification that can ask whether existing data are touched, because definitions and data share one key (the variable name and choice code).
- **Prevents:** rename with history. Identity is the name, so a rename is a delete plus an add, and a reused name revives old values (KB; consequence for meaning is Claude's inference).
- **Versioning:** per approved revision of the whole dictionary; responses carry no metadata revision, except consent forms, whose version is shown on the response (P-38 instance in one corner).
- **Where design context could attach:** `field_annotation` already carries machine-read action tags; there is no rationale or objective field.

## 6. How it works (mechanisms only)

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Instruments are copied between projects (dictionary or XML); no live link. |
| Updating a delivered instrument (and stored data) | Draft overlay; computed critical class × data presence; institution-set auto-approval dial; admin route with per-value counts; whole-draft commit; snapshots before and after. |
| Localization and variants | MLM: per-item translations in one project; changed-item review with accept-as-valid; edits ride the draft. |
| Identity of items and records | Variable name and choice code; rename = delete + add. |
| How review or sign-off binds to content | Admin approval of the whole draft; reviewers reply by email (Yale). Whether edits after submission reset the review is unverified. |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Change: author decides ↔ computed ↔ reviewer | Computed class routes to a reviewer; institution sets the threshold | Most drafts commit instantly; risky ones get a second person | Reviewer bottleneck; class is coarse; label rewording unflagged by the system | Help text; KU; Yale |
| Gate: block ↔ route ↔ warn | Route | Legitimate destructive changes still possible, with a witness | All-or-nothing approval | Wisconsin |
| Identity: name ↔ opaque ID | Name | Readable exports and logic | Renames lose data; reused names revive it | DU; KB FD-08 |
| Retire: delete ↔ hide | Recommended hide (@HIDDEN, @HIDECHOICE) | Data stay valid | Dead fields pile up | Yale; KU |

## 8. Reversals and removals

No reversal with a stated reason found. Lineage notes: clearer confirmation-email wording on the Project Modification Module page and new instruments in production defaulting to "No Access (Hidden)" (11.3.0; now an institution setting per the v14.9.1 help text) and revision compare (11.3.2); the critical list grew to e-Consent anchors (14.5.15 LTS, Nov 2024); Draft Preview Mode (15.0, early 2025; snippet only); form CSS brought under Draft Mode (15.5.0, 2025). Change-history sources checked: release-note mirrors at Harvard (12.0.x), UChicago (14.5.15), Pitt (15.5); UBC and Fred Hutch changelogs seen in search snippets only.

## 9. Against Amos's problem list

9 (QA restarts after every change): the data-impact check reruns automatically on every submit. 1a: snapshots per revision with compare. Nothing notable on the rest.

## 10. Distribution and standing

Free to non-profit partners who self-host (research or nonprofit network); adoption figures are vendor counters.

## 12. Implications for SuperStructure (all Claude's leans)

**What this would look like in an ID tool, and what it would cost.** A delivered course edited in a draft; on publish, each edit classified against stored learner attempts (item deleted with attempts, choice removed or recoded with responses, item type or key changed); safe edits publish, critical ones need a named second person who sees response counts per option; course-definition snapshots before and after. Costs: stable item and choice identities and an attempt store the authoring tool can query (REDCap gets this free by hosting both); a reviewer role and turnaround; and a decision on label rewording, which REDCap leaves to people. An ID tool on Armature could do better on granularity (per-edit approval, value-level counts in the rule) because the source can be files with history.

- **Pattern cards:** no new card (P-NEW-redcap-1 retagged at verification); extends P-37 (second class × usage instance after Scenari, deciding approval rather than versioning), P-42 (computed class to approval route; institution-set threshold), P-148, P-17, P-52, P-77, P-67, P-50, P-38.
- **Pitfalls:** name-as-identity with data surviving the definition; whole-draft approval; translation staleness flagged outside the change review.
- **Feature scope:** data-conditioned publish gate for delivered courses · Later, designed for in v1 · needs stable item and choice IDs now. Choice code separate from label · v1. Definition snapshot on every publish · v1.
- **ADR candidates:** edit-impact classification over stored learner data, with the threshold as an institution-level policy record · Armature (policy) + tool (classifier). Choice identity separate from display text · Armature.
- **Open questions:** new evidence for "When a shared item changes, what is the default learner impact and who must justify it?" (a fourth option: a computed class × data presence routes to a second role; the institution sets the threshold); for "One validity mechanism" (REDCap runs two unrelated ones, critical-change review and MLM changed items, so a translation can go stale through an auto-approved draft; supports b); for "Should a block's ID, display label ... be separate fields?" (codes vs labels; names as IDs fail on rename).

## 13. Gaps

No hands-on use; Vanderbilt's own help and community site need login, so vendor wording comes from one live install's settings page and release-note mirrors. The full critical-issue list and whether label or validation edits are computed flags are unverified. Whether the rule ever reads value-level counts is inferred from one guide's example. MLM changed-item detection method (hash or text compare) is undocumented. Snapshot-before-upload and the 17.5.0 snapshot comment and file are unsourced. Draft Preview Mode (15.0) rests on snippets only. Draft storage and the data table schema are inferred; code not public.

## 14. Sources

Accessed 2026-12-11.
- KU Life Span Institute, REDCap Project Modifications in Production Status: https://lifespan.ku.edu/redcap-project-modifications-production-status
- UW SMPH, REDCap: Making Changes in Production (updated 30 Jun 2026): https://kb.wisc.edu/smph/informatics/118374
- UW SMPH, REDCap: Project Statuses and Project Life Cycle (updated 29 Jun 2026): https://kb.wisc.edu/smph/informatics/96797
- University of Denver, REDCap project changes (updated 1 Apr 2026): https://libguides.du.edu/redcap/project-changes
- UConn Health, Making Changes to a Project in Production (Dec 2023): https://health.uconn.edu/clinical-research-center/wp-content/uploads/sites/50/2023/12/Making-Changes-to-a-Project-in-Production.pdf
- Yale, FAQ: Design Changes v1.0 (15 Nov 2020): https://redcapportal.yale.edu/sites/default/files/files/FAQs/DesignChanges_v1_0.pdf
- REDCap v14.9.1 Control Center User Settings (live install, Texas DSHS): https://chi-redcap.dshs.texas.gov/redcap/redcap_v14.9.1/ControlCenter/user_settings.php
- OHSU, MLM Step 6, Making Production Changes (undated): https://wiki.ohsu.edu/display/REDHelp/MLM%3A+Step+6+-+Making+Production+Changes
- REDCap KB (Bas de Veer), RC-MLM-01 Multi-Language Management (v1.6, Nov 2026): https://bdeveer.github.io/REDCap_KB_RAG/RC-MLM-01_Multi-Language-Management/
- REDCap KB, RC-CC-20 Control Center: MLM: https://bdeveer.github.io/REDCap_KB_RAG/RC-CC-20_Multi-Language-Management/
- REDCap KB, RC-AI-03 AI Translations: https://bdeveer.github.io/REDCap_KB_RAG/RC-AI-03_AI-Translations/
- REDCap KB, RC-CC-04 Control Center User Settings: https://bdeveer.github.io/REDCap_KB_RAG/RC-CC-04_Control-Center-User-Settings/
- REDCap KB, RC-FD-08 Data Dictionary Column Reference (v1.9): https://bdeveer.github.io/REDCap_KB_RAG/RC-FD-08_Data-Dictionary-Column-Reference-and-Advanced-Techniques/
- REDCap KB, RC-API-08 Import Metadata: https://bdeveer.github.io/REDCap_KB_RAG/RC-API-08_Import-Metadata/
- Harvard SPH mirror, REDCap 12.0.x New Features and Improvements: https://content.sph.harvard.edu/wwwhsph/sites/2352/2022/07/HSPH-REDCap-Version-12.0.30-New-Features-and-Improvements.docx
- UChicago CRI, REDCap 14.5.15 New Features and Improvements (Nov 2024): https://cri.uchicago.edu/wp-content/uploads/2024/11/REDCap-14.5.15-New-Features-Improvements.pdf
- Pitt, REDCap release notes 7-27-2025: https://redcap-std.hs.pitt.edu/redcap/redcap_release_notes_7-27-2025.docx
- Project REDCap, About: https://projectredcap.org/about/

Failed: Scribd "MLM Manual" (2022) landing page had no text; its wording is known from a search snippet only.
