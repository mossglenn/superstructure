Snapshot as of 2026-12-02. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#8c555ad2-28c4

# Review: Veeva Vault QualityDocs + Vault Training (Veeva Training)

Veeva Vault QualityDocs with Veeva Training (Veeva Systems, Pleasanton, Calif.; Vault Quality suite; current help is quality.veevavault.help, General Release 26R2GR) · as of 2026-12-02 · reviewer: Claude · depth: Light · tool type: Regulated training and document control (not yet baselined; first review of the type) · basis: desk research (Vault Quality help, 21R3 release-impact assessment, 19R3 data model notes, QualityOne help, vendor briefs); hands-on: no; Amos's notes: no · 18 pages opened (plus 4 failed fetches) · evidence tier: B (primary help and data-model notes; no independent evidence on Veeva itself)

**Expected idea:** An SOP revision automatically works out who must retrain · **Held?** partly. *Who is in scope* is computed by the training matrix. *Whether they retrain* is a recorded decision per affected training requirement (the Training Requirement Impact Assessment, TRIA), made by a Training Admin, steered by a Yes/No "Training Impact" field on the new version, and under Document Change Control opened while documents are still Draft. Mandatory since 26R1. · **Matches queue description?** yes

## 1. What's different here

1. **One impact-assessment record per affected dependent, with structured verdicts (New, P-124).** When a training material reaches a configured state (or a Document Change Control reaches "Change Authorization Approved"), Vault creates a TRIA per affected Training Requirement, with the content set before and after (`training_content_set_reviewed__v`, `training_content_set_to_review__v`). The assessor picks a verdict (Update Training Requirement, Wait for additional Docs to be updated, Retire Training Requirement immediately) and sets "Re-Issue Training?", "Cancel Open Training Assignments?", "Require Updated Quiz?" (with a New Quiz Design) and a due date. A job applies it once the documents are trainable (vendor says; API names from 19R3 notes). The judgment is a record with a lifecycle, which Jama's suspect links lack (P-60); "Wait" holds one decision across several documents.
2. **The decision is coupled to change control, but doesn't gate the document (Extends P-18 / P-03).** Under TRIA for Document Change Control, Vault creates the TRIA "associated with the DCC documents in their Draft states". It moves to "In Training Admin Review" when the DCC is approved, and the DCC is prevented from closing "until the TRIA record is Completed" (vendor says). But TRIA can't be configured so that "a document is prevented from moving to the Ready for Training or Steady state if the TRIA task is not complete"; the feature "purposefully prioritizes document state changes over training tasks" (vendor says, Configuring TRIA). A DCC date field (e.g. Proposed Implementation Date) can set the due date.
3. **Training on the approved version before it takes effect (Extends P-101; second tool).** In the Draft-to-Effective lifecycle, assignments issue at "Issued" (Ready for Training) before "Effective" (Steady); open assignments on the old version stay open until the new one is Effective. The optional "Assign Additional Training Assignment?" adds "an additional assignment containing the Effective version" (vendor says). Dozuki's training period, reached through document state types rather than release dates.
4. **Assignments point to a versioned content set, not to a document (Confirms P-38; reversal R-117).** Since 19R3 a requirement's in-use Training Content Set holds version-bound (`document__v`) or floating (`document_unbound__v`) rows (19R3 notes); the requirement's own `document__v` is "no longer used" (vendor says).

**Most instructive failure:** the document's Training Impact field and the admin's "Re-Issue Training?" choice are two declarations of the same judgment; the layout shows an alert when the re-issue decision is "different from the Training Impact decision on the Library document". Veeva also added an assignment state, Resolved, for "when an incorrect TRIA verdict causes Vault to create Training Assignments Learners are not actually required to complete". Clearing one takes three manual edits (resolve the assignments, set Re-Issue Training? = No, set Do Not Re-Train = Yes), or the next job run reissues them (vendor says).

*If Veeva disappeared, the lost idea would be:* a judgment record per affected dependent, opened by the upstream change and closed before the change can close.

## 2. Snapshot

QualityDocs is Vault's GxP document control; Veeva Training assigns, tracks and e-signs role-based training on those documents (plus classroom, on-the-job, external). Sold to life-sciences and MedTech manufacturers.

## 3. Baseline check

No baseline yet; checked against the expected idea and type 14 items:

| Expected item | Present / partial / missing | Note |
|---|---|---|
| Role-based matrix computes who trains on what | Present | Scheduled job issues and cancels |
| Revision triggers retraining automatically | Partial | Trigger and audience are automatic; retraining is a TRIA verdict, steered by Training Impact |
| Minor-change exemption | Present (declared) | Training Impact = No, admin sets Re-Issue = No; new hires still assigned |
| Read-and-understood with e-signature | Present | Every assignment task requires an eSignature |
| Quiz tied to revision | Present | New Quiz Design per TRIA; quiz exclusion for revision training |
| Link to competencies/objectives | Partial | Free-text Learning Objectives; Veeva Competency (2026) is a separate program |

## 5. Data model

```
Person {training_eligibility} ─< LearnerRole-Person (optional lifecycle: pause) >─ LearnerRole   -- documented
LearnerRole ─< Curriculum (≤200 per role) ─< TrainingRequirement (≤1,000 per curriculum)         -- documented
TrainingRequirement {type: vault_document | classroom | evaluation | external | ...,             -- documented
   in_use_training_content_set__v, force_sequential_viewing__v, do_not_retrain,                  -- 19R3 notes / documented
   duration, recurrence, substitute?, prerequisites, allow_learner_exemption,
   assign_additional_training_assignment?, steady_state_content_set_contains,
   document__v (unused since 19R3)}
TrainingContentSet {related_training_requirement__v, in_use_by_rel_training_requirement__v}       -- 19R3 notes
  TrainingContentSet-Document {document__v (version-bound) | document_unbound__v} (≤10 materials) -- 19R3 notes
TrainingAssignment {training_content_set__v, is_additional?, additional_type: steady_state,       -- 19R3 notes / documented
   state ... Completed | Cancelled | Resolved} ─< AssignmentDetail (to curriculum/role, ≤2 per req) -- documented
TRIA {training_requirement__v, initiation_source: document | DCC, reissue_training_on_update__v,  -- 19R3 notes / documented
   cancel_open?, require_updated_quiz?, current_quiz_design__v, new_quiz_design__v,
   document_revision_training_due_date, impact_assessment_reason__v,
   training_content_set_reviewed__v (pre), training_content_set_to_review__v (post),
   state: In Review → (In Training Admin Review, DCC only) → {Pending System Updates To Training Req. |
          Waiting For Updates to Addtl Documents} → Completed} ─< TRIA Detail ; DCC ─ TRIA          -- documented
Document {version, lifecycle (Draft→…→Issued[Ready for Training]→Effective[Steady]→Obsolete),     -- documented
   training_impact Y/N (who sets it unverified)}
```

- **Identity and versioning:** record IDs; content-set rows bind or float (P-84); whether the e-signature manifest names the version is unverified.
- **Prevents:** impact finer than a requirement; nothing reads which sections changed.
- **Design context:** free-text "Learning Objectives" on evaluation requirements, read by nothing.

## 6. How it works

| Mechanism | This tool's answer |
|---|---|
| Updating delivered content | New document version reaches Issued; TRIA verdict decides reissue and cancel; job applies it |
| Identity | Record IDs; version-bound or unbound content-set rows |
| How sign-off binds | Learner e-signature per assignment, which points to a content set; document approval is separate |
| How AI writes reach content | Not researched (no AI found in the Training docs opened) |

Automation is a scheduled job, not a transaction: a material reaching its state after the requirement went Ready for Use is skipped until an admin toggles the requirement (vendor support article).

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Retraining trigger: computed ↔ declared | Audience computed; decision declared twice (Training Impact, TRIA verdict) | Auditable, reviewed judgment per requirement | Disagreement (alerted, not prevented); Resolved clean-up | Working with TRIA |
| Training gate: blocks release ↔ follows release | Follows; blocks only DCC closure | Procedures not held up | People may work to an untrained version | Configuring TRIA |

## 8. Reversals and removals

- **R-117 (19R3, 2019):** the Training Requirement's direct `document__v` link was retired in favour of Training Content Sets with version-bound or unbound rows, plus the TRIA object. No reason stated. Claude's read: one document field can't hold before and after, or several documents changing at different times.
- **R-118 (26R1 general release, 2026):** "As of the 26R1 general release, all Training Requirements must undergo the TRIA process"; the "Enable TRIA for All Training Requirements" setting "is now removed" (vendor says, Configuring TRIA). Before, simple requirements could skip TRIA, with the "Issue Training Assignment" entry action updating the content set directly for one-document requirements (21R3 RIA). (QualityOne still requires TRIA only for multi-document, quiz, classroom or substitution cases.) No reason stated. Claude's read: two paths for one judgment cost more than one path plus auto-close rules.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 9 | QA restarts after every change | Retraining scoped per requirement by recorded verdict, with "no impact" and "wait" exits | TRIA help |
| 8 | Objectives unused | Free-text Learning Objectives on evaluation requirements only | OJT config |

Nothing notable on: 1a–1g, 2–7, 10.

## 10. Distribution and standing

Suite bundle (Vault Quality). A vendor customer story (Madrigal) says SOP revisions auto-assign.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-124; extends P-101, P-18, P-60 (contrast), P-42 (contrast); confirms P-38.
- **Pitfalls:** two declarations of one judgment; a job that reissues a corrected mistake.
- **ADR candidate:** extend "Release record … read by training validity" with an impact-assessment record per dependent (Armature).
- **Open question:** one dependency-validity mechanism. Training validity here is a judgment record, not a flag or version pair.

## 13. Gaps

No hands-on use. Unverified: who sets Training Impact and when; whether the e-signature manifest names versions; Part 11 statements for Training; pre-26R1 behaviour beyond the 21R3 note; the REST API for TRIA. The 25R2/26R1 "What's New" pages didn't render.

## 14. Sources

All accessed 2026-12-02.
- [Working with Training Requirement Impact Assessments (TRIA)](https://quality.veevavault.help/en/gr/57229/index.md)
- [Configuring Training Requirement Impact Assessment (TRIA)](https://quality.veevavault.help/en/gr/572291/index.md)
- [TRIA for Document Change Control](https://quality.veevavault.help/en/gr/572292/index.md)
- [Configuring TRIA for Document Change Control](https://quality.veevavault.help/en/gr/5722921/index.md)
- [Configuring Vault Document Training Requirements](https://quality.veevavault.help/en/gr/60096/index.md)
- [Veeva Training Overview](https://quality.veevavault.help/en/gr/50953/index.md)
- [Configuring Veeva Training](https://quality.veevavault.help/en/gr/50960/)
- [Training Automation](https://quality.veevavault.help/en/gr/50967/index.md)
- [Completing Training Assignments](https://quality.veevavault.help/en/lr/54488/index.md)
- [Configuring On-the-Job Training](https://quality.veevavault.help/en/gr/72730/)
- [Training Impact Assessments (QualityOne Training Management)](https://qualityone.veevavault.help/en/lr/65458/index.md)
- [19R3 Data Model Changes: Quality](https://rn.veevavault.help/en/gr/archive/19r3/19r3-data-model-changes-quality/)
- [Vault Release Impact Assessment 21R3 (PDF)](https://platform.veevavault.help/assets/downloads/Vault-Release-Impact-Assessment-21R3.pdf)
- [Support: Why does the Update Training Assignments job not generate assignments…](https://support.veeva.com/hc/en-us/articles/12748991971611-Why-Does-the-Update-Training-Assignments-Job-Not-Generate-Training-Assignments-After-the-Training-Material-is-Moved-to-the-Appropriate-State-in-Vault)
- [Veeva Quality Reference Model whitepaper (NA, 2026)](https://www.veeva.com/wp-content/uploads/2026/08/Veeva-Quality-Reference-Model-Whitepaper-NA.pdf)
- [MedTech Veeva Training Feature Brief (2026)](https://www.veeva.com/medtech/wp-content/uploads/2026/01/MedTech_Veeva-Training_Feature-Brief.pdf)
- [Veeva Competency Features Brief (2026)](https://www.veeva.com/wp-content/uploads/2026/10/Veeva-Competency-Features-Brief.pdf)
- [Customer story: Madrigal](https://www.veeva.com/?p=125488)
- Contrast: [MasterControl revision management](https://www.mastercontrol.com/quality/document-control-software/revision-management-software/); [Aurea/NextDocs SOP Guide: Training Required Revision](https://help.aurea.com/acm/SOPGuide/NextDocs_SOPGuide/c_sop_guide-8_3_2-Training-Required-Re_acm.html)

Failed: What's New in 26R1 and 25R2 (JavaScript shell or truncated, no Training content); rn.veevavault.help markdown (proxy 403).
