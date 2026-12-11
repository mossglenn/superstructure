Snapshot as of 2026-12-04. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#5dee909d-ef4e

# Review: Scilife (training on document update)

Scilife Smart Quality Platform, Documents + Trainings + Change Control modules (Scilife N.V., Antwerp, Belgium; formerly QbD Software / QualityKick) · as of 2026-12-04 · reviewer: Claude · depth: Light · tool type: 17. Regulated training and document control (provisional; third review of the type, after Veeva and MasterControl) · basis: desk research (Scilife Zendesk help center, read as pages and through its public Help Center API for article dates and section listings; "What's New" release-note articles; vendor product, pricing and validation pages; Capterra and G2 listings; a 2021 rebrand notice and a 2024 investment release); hands-on: no; Amos's notes: no · 30 pages opened, 3 failed fetches · evidence tier: A on the mechanism (primary help articles, each dated by API `created_at`/`edited_at`), with independent sources covering maturity and reception only, not the retraining mechanism.

**Expected idea:** "Retraining as a QA-set, default-Yes flag at sign-off that resets every prior completion, with progress on multi-document trainings dropping by the document's weight." · **Held?** partly. Default Yes, the reset and the 1/N progress drop all hold. "QA-set" is the older wording (2020 article, last edited 16 Feb 2023); the newer article (created 2 Jan 2024, edited 21 Mar 2024) gives the choice to whoever moves the document to Approved, Not Published, and requires a reason, recorded in the audit trail, to answer No. Both articles are live in the same section. · **Matches queue description?** yes

## 1. What's different here

1. **Retraining by default, with a reasoned opt-out at the releasing signature (Extends P-42; contrast P-124).** At the signature that moves a new full version to Approved, Not Published (AnP), the signer is asked whether all assigned users should retrain. The answer defaults to Yes. Answering No needs a reason, and the reason goes into the audit trail (help, edited 21 Mar 2024). Veeva records a verdict for each requirement (TRIA). MasterControl's decision seems to live in which workflow was chosen (inferred). Dozuki uses a declared class plus a policy per course stage. Scilife puts one decision on the document version, the default is the conservative answer, and only the exception has to be justified. That gives an auditor a reason for every "no retraining" and nothing to read for a "retrain". The asymmetry has a near precedent at person grain: MasterControl's grandfathering takes a supervisor e-signature and a recommended comment on why the person is exempt (P-124 line, 2026-12-03). Scilife moves it to the version, so this extends P-42 rather than founding a card. The cost: one answer covers every training that contains the document. There's no per-training or per-role verdict.
2. **Completion keyed to user × document version, shared across trainings (Extends P-38).** A trainee who has the same document in several trainings signs Read & Understood once, ticking "Sign off on all relevant trainings" (help, created and edited 17 Apr 2024). Each user's record in a training lists the latest version they trained on with its completion date, and expands to earlier versions with version number and date (help, 2020/2024). When retraining is required, the reset hits that document's sign-off everywhere it appears. Progress is an equal share per document: a 10-document training drops from 100% to 90% (help, 2020/2023). The unit of evidence is the document version, not the requirement.
3. **Training issued at approval, publication scheduled separately (Extends P-101).** The vendor FAQ and the help both say training and retraining begin at AnP. Users can't open a sub-1.0 document until it reaches AnP, and the newest AnP or Published version is what gets signed (help, 2024). Publishing is a separate step with a "Now" or future publish date, done by any user with a role on the document, or by an Administrator or Manager (help, edited 13 Mar 2026). So there's a training window between approval and the publish date, as in Dozuki and Veeva. Nothing found makes publication wait for training, so the MasterControl-style gate is absent.
4. **The change-control chain closes on document state, not training (contrast with P-124).** An "Update Documents" task on a Change Request sends each linked document back to Draft when the request reaches Implementing. The task closes itself on document state: at AnP in one article (edited 17 Mar 2023), after "a full approval Cycle (from Draft to Published)" in another (edited 29 Mar 2024); the help disagrees. QA doesn't sign it off even when "QA must sign off on all Tasks" is on (help, created Jan 2021, edited 22 Jan 2024). Change Control has only Update Documents and Custom task types, none for training. The retraining answer given at AnP is the only link from the change to the training, and the change can close before anyone has retrained.

**Most instructive failure (Claude's inference from the docs):** the default-Yes reset is document-wide and coarse. Updating any material restarts the training period, and so the due date, "for all users in it" (help, 2024/2025). A typo fix answered Yes sends every trainee in every training that holds the document back to that document, and the only way to avoid this is a justified No. Nothing in between exists: no "new joiners only", no per-role scope, no "minor" class.

*If Scilife disappeared, the lost idea would be:* retraining as the default, with the burden of proof on the person who skips it, recorded as a reason.

## 2. Snapshot

A mid-market, Europe-based eQMS for small and mid-size life-science firms, sold in bundled tiers (Essential: documents, training, competences, records; Core adds CAPA, change control and events). Training is tied to document versions and assigned through groups, user functions and individual exceptions.

## 3. Baseline check (type 17, provisional)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Controlled lifecycles, major/minor, steady state | Present | Draft → Under Review → Under Signing by Author / Approver / QA → AnP → Published → Obsolete; sub-1.0 vs "full" versions; Reviewer, Approver and QA steps each optional |
| Role-based matrix issues and cancels assignments | Partial | Groups and User Functions assign trainings; Training Plans only group and order trainings (help, 2022). No position → curriculum → requirement chain found |
| Read-and-understood by e-signature, quizzes, OJT | Present | Read & Understood, tests with pass %, classroom, tasks with Task Supervisor, offline users |
| Revision triggers a declared retraining decision | Present | Default-Yes answer at AnP, reason on No (section 1) |
| New learners always train on the current version | Present | Not-yet-trained users complete on the current full version from AnP |
| Audit trail | Present | Reason for No in the audit trail; workflow audit detail improved Sep 2025 |

**"Usually missing" check:** impact computed from what changed: missing. Objectives as records: missing (a Competences / Qualifications module exists; no link to trainings documented). Training blocks go-live: missing. Single source for the judgment: present in a narrow sense, one answer per version, with no second flag to disagree with. Lens applied: depth on the version link, the revision effects, who decides and where, and the change-control chain. LMS features, validation and pricing are summarized in section 4.

## 4. Facts

- **Maturity:** founded 2017 (investment release); QualityKick and the company QbD Software renamed Scilife on 7 Jun 2021, functionality unchanged; growth investment from Five Elms Capital, Jun 2024; "hundreds" of customers, Novartis among those named (vendor says). Help center has 109 sections; release notes run per module from Dec 2023.
- **Validation, pricing, LMS (one line):** a vendor-executed GAMP 5 package in every tier, with releases classed minor, medium or major and customer change control for medium and major (vendor says); no published prices; per-user, with read-only users limited to signing their own trainings; the trainings module adds plans, linear or random closure, retraining periods in months and reports.
- **API:** none public found (searches matched SciLifeLab, an unrelated Swedish institute).

## 5. Data model (inferred from help articles and UI descriptions; no API or export opened)

```
Document {id, version (0.x draft → full N.0 on approval), status:          -- documented (workflow help)
   Draft | Under Review | Under Signing by Author | ..Approver | ..QA |
   Approved Not Published | Published | Obsolete,
   publish_date ("Now" | scheduled), periodic_review (months, ≤60 cumulative;
   next_review = expiration), roles {Author, Reviewer?, Approver?, QA?} (locked for current published version)}
  retrain_decision @AnP signature {required: Yes (default) | No, reason (required if No) → Audit Trail}   -- documented (2024 article)
Training {title, materials[ document fields (one or many docs per field) |                 -- documented
   classroom | external | link | task | test (pass %) ],
   closure_scheme: Linear | Random, training_period (days), retraining_period (months)?,
   supervisors {Training Supervisor, Task Supervisor}, assignees via Groups | User Functions | Training Users}
TrainingPlan {category, groups, ordered trainings[]}                                       -- documented (grouping only)
UserTrainingRecord {user, training, first_assigned_date, training_start_date (resets on       -- documented
   any material change), due_date = start + period, retraining_date}
  └ DocumentSignOff {document, version, completion_date} history per version               -- documented (version + date shown)
     shared across trainings containing the same document ("sign off on all relevant")     -- documented
ManualRetrain {user, whole training | selected materials, reason (required), signature}    -- documented
SetToTrained {user, whole | selected, completion date, attachments, signature; TC or Supervisor only}  -- documented
ChangeRequest ─< UpdateDocumentsTask {documents} ; closes when each doc reaches AnP          -- documented
   (2023 article) or completes Draft→Published (2024 article); help disagrees
   (no training task type found)
```

- **Enables:** a per-user, per-version training history for each document; one signature that satisfies every training containing the document; a reason on every "no retrain".
- **Prevents:** verdicts per training or role; scoping retraining to the affected audience; retraining tied to a specific change request.
- **Identity:** document ID plus version. Whether the trainee's signature record names the version, or the version is only inferred from the sign-off date, is unverified. The history view shows a version number per completion.
- **Design context:** none on trainings. The nearest hooks are the training materials and test pass %.

## 6. How it works

| Mechanism | This tool's answer |
|---|---|
| Updating delivered content | New full version at AnP: default retrain resets that document's sign-offs, progress drops by 1/N, training start date and due date restart for all users; open assignees finish on the new version |
| How sign-off binds | Read & Understood per document version; reviewer and author re-sign if the version rises during review (Under Signing by Author, 2023) |
| Periodic review | Extension with credentials, reason and signature; no new version, no retraining. Force Review starts a new version |
| How AI writes reach content | Two AI beta features, "Compare Document Versions" and "Generate Assessment from a Document", put into production (Nov 2025 release notes); no link to the retrain decision or to training design context documented |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Retrain default: opt-in ↔ opt-out | Opt-out (default Yes, reason on No) | Every skip is justified on record | Retraining noise; the "Yes" carries no recorded reason | 2024 article |
| Decision grain: document ↔ requirement ↔ person | Document version, all trainings at once | One click, one record | No per-training or per-role scope | 2020/2024 articles |
| Training vs go-live | Training from AnP; publication on a chosen date, no gate | Training can lead publication | Nothing stops publishing before people are trained | Publish help; vendor FAQ |
| Change control ↔ training | Task closes on document state | Simple chain | Change can close with retraining outstanding | CR task help |

## 8. Reversals and removals

- **Lineage note (dated by help-article edits, not release notes):** who decides retraining moved from "Only QA", at Under Signing by QA (article created Sep 2020, last edited 16 Feb 2023), to "the user moving the document to AnP" with a mandatory reason for No (article created 2 Jan 2024, edited 21 Mar 2024). Both are still published. QA became an optional workflow step (approval-cycle help), which probably forced the generalisation (Claude's inference). The mandatory reason looks like an addition, but no release note dates it, so this isn't logged as a reversal.
- **Removal (release notes, Dec 2023):** a remark is no longer required when setting a document to Published.
- **Rename:** QualityKick / QbD Software → Scilife (7 Jun 2021), stated reason brand confusion with QbD Group. Lineage only.
- Checked: the What's New articles for Document Control (to Feb 2026), Trainings (Jun 2024 only) and Change Control (to Feb 2026). No legacy or new training module was found.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 6 | Review reverse-engineers thinking | Skipped retraining carries a written reason; required retraining carries none | 2024 article |
| 9 | QA restarts after every change | Retraining is scoped to the changed document (1/N), but restarts everyone's period | Training periods help |

Nothing notable on: 1a–1g, 2–5, 7, 8, 10.

## 10. Distribution and standing

Direct sales to SME life-science firms in bundled tiers. Capterra 4.4 (14 reviews, Oct 2018 to Nov 2026); G2 4.3 (78 reviews, Nov 2026).

## 11. What users say

Older Capterra reviews (Dec 2020) call the training module the weakest part ("furthest from needs", organization could improve) and praise the automatic versioning and audit trails (Apr 2021). No review mentions retraining.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** no new card; extends P-42 (conservative default with a reasoned opt-out at the releasing signature, replacing its undated 2026-12-03 Scilife line), P-101 and P-38; contrast line on P-124.
- **Pitfalls:** a single document-wide retrain switch that restarts every learner's clock; a change that closes before its training consequence is met.
- **Feature scope:** a learner-impact choice on each release, defaulting to the conservative answer, with the reason required only to skip · v1 lean; scope by audience (new learners only, roles) · Later, designed for in v1.
- **Open question:** should a release's learner-impact default be conservative (retrain) with a justified opt-out, or neutral with a reason required either way?

## 13. Gaps

No hands-on use and no export or API. Unverified: whether the trainee's signature manifest names the version; whether "all users" in the training-period restart includes users unaffected by the change; whether No can be scoped; whether the retrain decision is visible on the document beyond the audit trail; who may move a version to AnP when QA is absent; whether competences link to trainings; whether Update Documents tasks close at AnP or at Published (two help articles disagree). The QA-to-signer change is dated only by article edit timestamps. No practitioner discussion was found.

## 14. Sources

All accessed 2026-12-04. Help-article dates are Zendesk `created_at` / `edited_at` from the public Help Center API.
- [What happens when Training Documents are updated?](https://support.scilife.io/hc/en-us/articles/360016263480-What-happens-when-Training-Documents-are-updated) (created 6 Sep 2020, edited 16 Feb 2023) and its [API record](https://support.scilife.io/api/v2/help_center/en-us/articles/360016263480.json)
- [Updating and adding documents to existing trainings](https://support.scilife.io/hc/en-us/articles/11994742584604-Updating-and-adding-documents-to-existing-trainings) (created 2 Jan 2024, edited 21 Mar 2024); [API record](https://support.scilife.io/api/v2/help_center/en-us/articles/11994742584604.json)
- [When is retraining triggered?](https://support.scilife.io/hc/en-us/articles/11996735564444-When-is-retraining-triggered) (edited 20 Nov 2026)
- [Training Periods in Scilife](https://support.scilife.io/hc/en-us/articles/14762661669916-Training-Periods-in-Scilife) (edited 8 Apr 2025)
- [Where can I see all the versions of a Document that a User was trained in?](https://support.scilife.io/hc/en-us/articles/360016520239-Where-can-I-see-all-the-versions-of-a-Document-that-a-User-was-trained-in)
- [What happens to a Training when I update the Training Materials?](https://support.scilife.io/hc/en-us/articles/12011739069596-What-happens-to-a-Training-when-I-update-the-Training-Materials)
- [General concepts of the Trainings Module](https://support.scilife.io/hc/en-us/articles/360014422760-General-concepts-of-the-Trainings-Module)
- [Setting Users to retrain](https://support.scilife.io/hc/en-us/articles/4410185934226-Setting-Users-to-retrain); [Setting users to trained](https://support.scilife.io/hc/en-us/articles/4409767677202-Setting-users-to-trained); [How do I track when a re training was completed?](https://support.scilife.io/hc/en-us/articles/10226110469276-How-do-I-track-when-a-re-training-was-completed)
- [Best Practices for Training Creation](https://support.scilife.io/hc/en-us/articles/4410314067986-Best-Practices-for-Training-Creation); [Adding one Document in a field vs multiple](https://support.scilife.io/hc/en-us/articles/14031559744284-What-is-the-difference-in-adding-one-Document-in-a-field-vs-multiple-Documents); [Training notifications](https://support.scilife.io/hc/en-us/articles/360022017420-When-will-I-receive-an-email-notification-in-relation-to-the-Trainings-Module)
- Section listings (API): [Trainings as Administrator](https://support.scilife.io/api/v2/help_center/en-us/sections/18342175648924/articles.json?per_page=100); [Documents in Trainings](https://support.scilife.io/api/v2/help_center/en-us/sections/14780825773852/articles.json?per_page=100); [Training as a trainee](https://support.scilife.io/api/v2/help_center/en-us/sections/14780741822108/articles.json?per_page=100); [Training Plans](https://support.scilife.io/api/v2/help_center/en-us/sections/18342592763292/articles.json?per_page=100); [Document Workflow](https://support.scilife.io/api/v2/help_center/en-us/sections/18341915208732/articles.json?per_page=100); [Change Request Tasks](https://support.scilife.io/api/v2/help_center/en-us/sections/14773152796444/articles.json?per_page=100); [Periodic Review](https://support.scilife.io/api/v2/help_center/en-us/sections/14780189840668/articles.json?per_page=100); [All sections](https://support.scilife.io/api/v2/help_center/en-us/sections.json?per_page=100)
- [Do I need to sign off on the same document if I have been assigned it in multiple trainings?](https://support.scilife.io/hc/en-us/articles/13583116290588) (created 17 Apr 2024); Change Request task articles via the section listing: How to add an Update Documents Task to a Change Request (360018676999, edited 22 Jan 2024), Why is the Update Document Task not closed (360018604080, edited 17 Mar 2023), Closing Change Request Tasks (360018597980, edited 29 Mar 2024)
- [Setting a Document to Published](https://support.scilife.io/hc/en-us/articles/11307408357916-Setting-a-Document-to-Published) (edited 13 Mar 2026); [Under Signing by Author status](https://support.scilife.io/hc/en-us/articles/8174969315996-Under-Signing-by-Author-status); [Preconfigure the Approval Cycle](https://support.scilife.io/hc/en-us/articles/360015790379-Where-can-I-preconfigure-the-Approval-Cycle-for-Documents); [Force Review: a definition](https://support.scilife.io/hc/en-us/articles/14608317940508-Force-Review-a-definition)
- What's New (API listings): [Document Control release notes](https://support.scilife.io/api/v2/help_center/en-us/sections/10894513741084/articles.json?per_page=100); [Trainings release notes](https://support.scilife.io/api/v2/help_center/en-us/sections/14447250307740/articles.json?per_page=100); [Change Control release notes](https://support.scilife.io/api/v2/help_center/en-us/sections/23803946948636/articles.json?per_page=100)
- Vendor: [Training management](https://www.scilife.io/training-management); [Pricing](https://www.scilife.io/pricing); [Validation](https://www.scilife.io/solution/validation)
- [QbD Group: Introducing Scilife (7 Jun 2021)](https://info.qbdgroup.com/en/news/introducing-scilife-qbd-softwares-major-rebranding-initiative); [Five Elms investment release (7 Jun 2024)](https://prnewswire.com/news-releases/scilife-secures-growth-investment-from-five-elms-capital-to-propel-smart-quality-innovation-302167145.html)
- Independent: [Capterra: Scilife reviews](https://www.capterra.com/p/179853/QualityKick/reviews/); [G2: Scilife reviews](https://www.g2.com/products/scilife/reviews)

Failed: the start URL without its slug (client error); the Help Center search API (client error); the `curl` route to support.scilife.io (proxy 403; WebFetch worked).
