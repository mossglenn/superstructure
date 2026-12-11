Snapshot as of 2026-12-11. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#015db649-cc77

# Review: SwipeGuide

SwipeGuide (SwipeGuide B.V., Amsterdam; acquired by L2L (Leading2Lean, Salt Lake City) on 4 Sep 2024; now "SwipeGuide powered by L2L") · as of 2026-12-11 · reviewer: Claude · depth: Light · tool type: 14. Performance support and digital adoption, sub-variant 14b frontline work instructions (second 14b review, after Dozuki) · basis: desk research (L2L knowledge base for SwipeGuide Guides and Smart Skills, L2L product changelog, Data API article, acquisition release); hands-on: no; Amos's notes: no · 28 pages opened · evidence tier: B (primary help docs only; independent evidence limited to a republished vendor press release; swipeguide.com now redirects to l2l.com, so the vendor's own changelog could only be seen in a search snippet)

**Expected idea:** Versioned guides with sequential approval that locks the version under review, plus sign-off checklists and a skills matrix: whether a new guide version changes anyone's skill or training status, and whether guides link to skills or objectives as records. · **Held?** partly. The lock held, in a clearer form than Dozuki documents: the submitted version is frozen while a separate draft stays editable, and draft edits never reach approvers unless the request is cancelled and resubmitted. The training half did not hold: nothing documented connects a guide version to skill status, and guides reach skills only as pasted URLs in "learning activities". · **Matches queue description?** yes (the L2L relationship is an acquisition, dated 4 Sep 2024)

## 1. What's different here

1. **Locked submitted version plus a parallel draft, with cancel-and-resubmit as the only way to fold new edits in (Extends P-57; also P-18).** Requesting approval locks "the guide version" (vendor says, Requesting Guide Approval help). Authors keep editing in Draft, but draft changes are not reviewed by approvers unless the author cancels the request, updates and resubmits (vendor says; paraphrase, verifier 2026-12-11). Rejection returns the guide to draft with feedback logged in the Activity Log; final approval and publish are one action ("APPROVE & PUBLISH"), followed by choosing target workspaces (Reviewing an Approval Request help). Three approval modes per team: any one approver (stated reason in the help: absences such as sickness shouldn't block approval; added 25 Aug 2026 per the L2L changelog), all approvers, or all approvers in a set order, each notified only on their turn (Setting up Approval Workflow help). P-57 has two thinly evidenced locks (Xyleme, Cognota) that block authoring; SwipeGuide shows the variant that blocks only the reviewed snapshot, which answers the type-14 and P-18 gap Dozuki left open ("Head edits during a pending release" undocumented). Weaker than Dozuki in what the reviewer gets: no per-change "mark reviewed", no password re-entry, no release notes or class; reviewers read the Activity Log instead (vendor help; Claude's comparison).
2. **Approval that expires: each publication sets a review-by date (New, P-162).** Reminder cycles require an approval workflow. A team default (example: one year) sets each guide's expiry date at every publication; approvers can override the cycle per guide at publish; on expiry, approvers are asked to re-approve or send improvement feedback (Setting up Reminder Cycles help). Dozuki has a similar Periodic Review (one staff answer, not researched), and Scilife documents carry a periodic-review period whose next review is the document's expiration, with signed extensions that create no new version (reviews/scilife.md data model and section 6; not on any card). Periodic review is likely routine in eQMS products (Claude's inference), but no card holds the mechanism: a validity window on the approval, reset by republishing (verifier grep of the pattern library for periodic, expiry, review-by: no match beyond P-103's change-triggered expiry and CaSS assertion expiry in P-157). Undocumented: overdue states, dashboards, and whether an expired guide stays live (Claude's inference: it does; nothing says it is withdrawn).
3. **The training link is time-based, not version-based (counter-model to P-42 and to Dozuki's Major/Minor class).** In Smart Skills a skill carries an "Assessment Frequency" whose counter starts once the required level is reached; expiry alerts arrive 30 and 7 days ahead (changelog, 8 Jul 2026). Learning activities are "in-person training or a link to a SwipeGuide work instruction", entered by pasting a URL, and completion is a manual "Mark Learning as Completed" with no quiz and no effect on skill level (Create a Learning Activity; Completing Learning Activities help). So a new guide version changes nobody's skill or training status; retraining happens on a calendar, not on a change (Claude's reading of the absence across 12 skills and guides articles). Compare Dozuki (declared class voids course-stage completions) and type 17 (declared retraining per version or requirement).
4. **Result-collection forms freeze on activation (Extends P-17).** A Sign-off (one question plus an optional follow-up, attached to at most one per instruction) "can't be edited" once activated, because it needs a fixed format on the shop floor (Creating Sign-off help). The form is frozen before any evidence exists, rather than guarded after results arrive as in Canvas or Moodle.

**Most instructive failure:** sign-off is listed for "Training records" and "Skill level assessment", but the end user answers one question, then confirms an auto-filled name or types one, can skip at any point, and nothing documented records which guide version was signed (Sign-off and Submitting Sign-off help; the export columns aren't listed). A sign-off can't tell you what the person signed for once the guide has been republished (Claude's inference).

*If SwipeGuide disappeared, the lost idea would be:* an approval with an expiry date that sends a live guide back to its approvers, and a review lock on the snapshot that leaves the draft open.

## 2. Snapshot

A mobile-first visual work-instruction platform (guides → topics → instructions → steps, plus checklists and sign-offs) with a separate Smart Skills app (skills matrix, assessments, learning journeys). L2L reports 300,000+ factory users in 93 countries at acquisition; it is now positioned inside L2L's shop-floor execution suite.

## 3. Baseline check

| Baseline item (type 14) | Present / partial / missing | Note |
|---|---|---|
| Guides created by recording a process | Partial | AI Video to Guide (12 Aug 2026) and PDF-to-guide (AI-labelled until publish); no click capture (physical work) |
| Anchoring to interface elements; failure report; repair; runtime staging | n/a | 14b |
| A step before Production; version per save | Present | Draft / Live / previous versions; version per publish; restore by "Publish old version" or "Set as draft" |
| Machine translation with fallback | Present | Auto-translate add-on (engine unnamed), manual entry, Excel round trip; browser-language default |
| SCORM/xAPI export | Not found | PDF export, iframe embed, share links and QR codes |
| Simulations | n/a | |

**Split item:** version diff: partial (Activity Log expands each content change and links to the changed element; no side-by-side compare documented). **Usually missing found:** approval bound to a revision: present (locked submitted version; 2 of 4 type-14 tools, both 14b); links to competencies: partial (skills link guides by URL). Lens: depth on versioning, review, sign-off and the training link.

## 4. Facts

- **Maturity:** founded 2015–16 (sources differ; snippets only); acquired by L2L 4 Sep 2024. Help now lives on L2L's knowledge base; swipeguide.com redirects to l2l.com (observed 2026-12-11), and one AI article already says "L2L Guides".
- **Output and openness:** web and native apps (offline), PDF export, iframe; a read-only-looking Data API (CSV/JSON) over eight logical tables. No content import/export format beyond PDF and the translation spreadsheet.

## 5. Data model

Built from help articles and the Data API article; no export or API response seen.

```
Team {approvers[], approvalMode: any|all|ordered, reminderCycle}          -- documented
  Guide {owner, tags[], workspaces[] (one guide → many), expiryDate}       -- documented
    versions: Draft (1) | Live (1) | Previous[]                            -- documented; no numbers or notes
    ApprovalRequest {comment, lockedVersion, approver turn, state,         -- documented
                     rejectFeedback}                                       -- password/e-sig not documented
    Topic → Instruction {signOff? (≤1), checklist?} → Step {stepNotes, media}   -- documented (step_id in API)
  ActivityLog {content change | approval update | published version;       -- documented
               who, when, element link}; "version ID tracking" added Dec 2024 -- vendor changelog, snippet only
SignOff {question, followUp?, answerType, frequency; frozen on ACTIVATE}   -- documented
  SignOffResult {name, answer, instruction, time?}                         -- inferred; columns undocumented
Translation per language, default-language fallback                       -- documented; per-block storage inferred from the Excel round trip
Skill {name, description, assessmentFrequency, tags≤10,                    -- documented
       criteria per level, learningActivities[]}
  LearningActivity {title, type: in-person | URL to instruction}           -- documented
SkillProfile → Team | JobTitle ; Assessment {assessor, level, evidence?}   -- documented
Data API tables: content, events, checklist_results, signoff_results,      -- documented
       feedback, tags, users_and_teams, smart_skills (no version field documented)
```

- **Enables:** "who approved what was published" from the Activity Log; periodic re-approval per guide.
- **Prevents:** any computed link from a guide change to skill or training status: the guide is a URL inside an activity, not a record a skill points to.
- **Identity:** guide, step and user IDs exist in the API; links between guides are copied viewer URLs; reuse is by copy (instructions duplicated, guides copied to other teams), so copies carry no lineage.
- **Design context:** none. Nearest hooks: assessment criteria per skill level, and the learning activity's link.

## 6. How it works (beyond baseline)

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copy ("Copy to"), or ask the owning team to publish the guide to your workspace (Knowledge Sharing, available since 24 Sep 2020); final approval confirms the target workspaces |
| Updating delivered content | Approve & publish replaces Live; offline app fetches the latest |
| Localization | Stored per-language text; staleness on source change undocumented |
| How AI writes reach content | PDF import: draft labelled AI until publish, publish counts as review; video import described as producing a "published guide" |
| How review binds to content | Locked submitted version; expiry date set at each publish |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Review: freeze content ↔ snapshot | Snapshot locked, draft open; new edits need cancel and resubmit | Authors keep working; approvers see a fixed object | Two copies to reconcile; a resubmit restarts the order | Requesting Approval help |
| Retraining trigger: change ↔ calendar | Calendar (assessment frequency) | Simple, predictable | A changed procedure doesn't reach skill status | Create a Skill help |
| Approval validity: permanent ↔ expiring | Expiring (team default, per-guide override) | Forces review of stale guides | Reminder load on approvers | Reminder Cycles help |

## 8. Reversals and removals

None with a stated reason. Lineage notes: (1) brand absorption: SwipeGuide acquired 4 Sep 2024; by 2026-12-11 swipeguide.com redirects to l2l.com and an AI help title says "L2L Guides" (no stated reason). (2) The vendor's release page (seen only as a search snippet) lists "Added version ID tracking to guide events" and "Fixed issues with guide approval and restoration" (12 Dec 2024) and "Updated the skill status calculation" (18 Feb 2025), undescribed. (3) Approval modes grew from all/ordered to include single-approver (25 Aug 2026). Checked: L2L changelog (Confluence), knowledge-base article dates, release page (redirected).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Versions per publish with restore; no numbers, notes or diff | Versioning help |
| 6 | Review reverse-engineers thinking | Approval request comment plus Activity Log of changes | Approval help |
| 8 | Objectives unused | Skills with per-level criteria; guides attach only as URLs | Smart Skills help |

Nothing notable on: 1b–1g, 2–5, 7, 9, 10.

## 10. Distribution and standing

Direct enterprise sales (Heineken, ABB named in snippets); now an L2L suite component. One line.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-162 (approval expiry); extends P-57, P-18, P-17; contrast on P-42.
- **Pitfalls:** sign-offs that record a name but no content revision; training linked to content by URL; an AI path that describes its output as published.
- **Feature scope:** review-by date on approved units · Later, designed for in v1.
- **Open questions:** new evidence for "Should an open review freeze content, or snapshot and flag later edits?" (a third shipped form) and "When a shared item changes, what is the default learner impact" (a fourth answer: none; time-based expiry).

## 13. Gaps

No hands-on use. Unverified: e-signature or password on approval; whether expiry withdraws a guide; sign-off and Data API field lists (Data Glossary not opened); translation staleness and whether translations go through approval; the AI video path's draft or approval state; the vendor release page (redirects to l2l.com). No independent reviews opened (G2 product URLs returned category pages).

## 14. Sources

All accessed 2026-12-11. L2L knowledge base (l2l-knowledge-base.help.usepylon.com unless noted):
- [Swipeguide Guides collection](https://l2l-knowledge-base.help.usepylon.com/collections/2495551163-swipeguide-guides); [Swipeguide Smart Skills collection](https://l2l-knowledge-base.help.usepylon.com/collections/6993036676-swipeguide-smart-skills)
- [Setting up Approval Workflow (support.leading2lean.com)](https://support.leading2lean.com/articles/4482098851-swipeguide-setting-up-approval-workflow); [Requesting Guide Approval](https://l2l-knowledge-base.help.usepylon.com/articles/3524917552-swipeguide-requesting-guide-approval); [Reviewing a Guide Approval Request](https://l2l-knowledge-base.help.usepylon.com/articles/2272482118-swipeguide-reviewing-a-guide-approval-request)
- [Using Guide Versioning](https://l2l-knowledge-base.help.usepylon.com/articles/9829713628-swipeguide-using-guide-versioning); [Checking the Activity Log](https://l2l-knowledge-base.help.usepylon.com/articles/7156637891-swipeguide-checking-the-activity-log); [Setting up Reminder Cycles](https://l2l-knowledge-base.help.usepylon.com/articles/1347128857-swipeguide-setting-up-reminder-cycles)
- [Sign-off](https://l2l-knowledge-base.help.usepylon.com/articles/7295092554-swipeguide-sign-off); [Creating Sign-off](https://l2l-knowledge-base.help.usepylon.com/articles/7975053583-swipeguide-creating-sign-off); [Submitting Sign-off as an End-User](https://l2l-knowledge-base.help.usepylon.com/articles/2126403593-swipeguide-submitting-sign-off-as-an-end-user); [Analyzing, Viewing and Exporting Sign-off](https://l2l-knowledge-base.help.usepylon.com/articles/8409259202-swipeguide-analyzing-viewing-and-exporting-sign-off)
- [Translating your Guide](https://l2l-knowledge-base.help.usepylon.com/articles/9294427256-swipeguide-translating-your-guide); [Reusing your Existing Content](https://l2l-knowledge-base.help.usepylon.com/articles/8895725548-swipeguide-reusing-your-existing-content); [Knowledge Sharing](https://l2l-knowledge-base.help.usepylon.com/articles/2301974156-swipeguide-making-your-content-visible-to-other-teams-to-use-with-knowledge-sharing); [Using linking](https://l2l-knowledge-base.help.usepylon.com/articles/3708915439-swipeguide-using-linking-to-refer-to-a-different-guide-or-add-external-source); [Publishing & Sharing Content](https://l2l-knowledge-base.help.usepylon.com/articles/9968236250-swipeguide-publishing-sharing-content)
- [AI-Powered Video-to-Guide Creation](https://l2l-knowledge-base.help.usepylon.com/articles/4693091345-ai-powered-video-to-guide-creation); [AI Powered Guide Creation Tool](https://l2l-knowledge-base.help.usepylon.com/articles/2286820711-ai-powered-guide-creation-tool)
- [Create or Edit a Skill](https://l2l-knowledge-base.help.usepylon.com/articles/1287370269-swipeguide-create-or-edit-a-skill); [Create or Edit a Learning Activity](https://l2l-knowledge-base.help.usepylon.com/articles/4417523469-swipeguide-create-or-edit-a-learning-activity); [Completing Learning Activities](https://l2l-knowledge-base.help.usepylon.com/articles/5916497397-swipeguide-completing-learning-activities); [Assessment Criteria for Skills](https://l2l-knowledge-base.help.usepylon.com/articles/7945296507-assessment-criteria-for-skills); [Smart Skills: Assessment Updates 5.21.25](https://l2l-knowledge-base.help.usepylon.com/articles/5044222710-smart-skills-assessment-updates-5-21-25); [History of Skills Development](https://l2l-knowledge-base.help.usepylon.com/articles/5812689434-history-of-skills-development)
- [Using Data API (support.leading2lean.com; page says "Last updated 5 months ago", exact date unverified)](https://support.leading2lean.com/articles/3843499208-swipeguide-using-data-api)
- [L2L product changelog (Confluence)](https://leading2lean.atlassian.net/wiki/spaces/LCL/overview)
- [L2L Acquires SwipeGuide (Training Industry, 4 Sep 2024)](https://trainingindustry.com/press-release/workforce-development/l2l-acquires-swipeguide-the-future-of-the-connected-workforce-is-here/)
- [L2L platform page](https://www.l2l.com/platform)

Failed or redirected: swipeguide.com/deployment-updates, /about-us and /platform/skills-matrix (302 to l2l.com); Wayback Machine (blocked); G2 SwipeGuide product URLs (returned the category page).
