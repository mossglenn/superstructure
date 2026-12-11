Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#90a2016f-9905

# Review: Whatfix

Whatfix (Whatfix Inc.; DAP, Mirror, Product Analytics) · as of 2026-11-27 · reviewer: Claude · depth: Light · tool type: 14. Performance support and digital adoption (first review of the type) · basis: desk research; hands-on: no; Amos's notes: no · 37 pages opened · evidence tier: A (vendor help center plus G2 and Capterra; no schema or code)

**Expected idea:** Guidance anchored to interface elements, with detection when the interface changes · **Held?** yes, for live guidance; not for Mirror simulation copies · **Matches queue description?** yes

## 1. What's different here

1. **Delivery as the sensor.** When a production user's session can't find a step's element, it logs a failure event. A daily email lists each Production Flow that failed the previous day, with its step, failure count, **author**, reason, a possible fix and the URL (recipients opt in; who receives it isn't stated). An optional variant uses fixed noise thresholds: at least 2 failures from at least 2 users, with a failure rate above 50% that day; the thresholds are fixed and support must enable it. Diagnostics, opened in Preview Mode, gives reason codes per step, such as PROP_001 (captured properties changed) and ETO_001 (timeout) (vendor says). **New (P-58)** (P-58). P-36 depends on a scheduled job and P-20 on a learner's manual flag; here detection is a side effect of use.
2. **Two repair paths, and only one goes through the author.** *Auto reselect* (Beta) replays a Flow after an app update, rebinds each step (by selector matching, or by vision AI with consent), then waits for the author to review and save. *ScreenSense Auto-heal* (Beta) runs unattended. A vision model compares the authoring-time capture with the live screen, and a confident match is stored "in a separate runtime layer" for all later users. The docs say it "does not modify published content" and that review, approval and publishing workflows are unchanged (vendor says); the first user to hit the failure may still see it. In Mirror, post-capture edits likewise leave the original captured DOM unchanged (vendor says; the docs don't call this a layer). **New (P-59)** (P-59). Claude's inference: learners then see a binding that nobody reviewed, the opposite of P-18. Whether authors are notified isn't documented.
3. **Anchors graded when they are made.** A green or yellow reliability indicator shows whether a selected element has stable, unique identifiers (GA, Q4 2025 release), (rule validation while authoring is unverified: not on the indicator page). **Extends P-33**: the advisory check tests how robust a link is, not just whether it exists.
4. **Instructive failure: the training copy is never checked.** Mirror captures app screens as DOM for simulations, assessments and SCORM exports. Updating them means recapturing screens and relinking elements by hand, and no outdated-screen signal is documented, although live guidance on the same platform reports its failures. **Confirms P-36's gap** for software-simulation training.

*If Whatfix disappeared, the lost idea would be:* content bound to a moving target, where delivery reports when the binding breaks, why, and to whom.

## 2. Snapshot

An enterprise digital adoption platform: in-app guidance (Flows, Smart Tips, Beacons, Pop-ups, Self Help) laid over web, desktop and mobile apps, plus Mirror simulations and product analytics. Buyers are IT, enablement and L&D teams rolling out enterprise software.

## 3. Baseline check

| Expected baseline item | Present / partial / missing | Note |
|---|---|---|
| Guides created by recording a process | Present | Quick Capture turns each click into a step; AI writes step text from element labels (English, web, add-on) |
| Guidance anchored to interface elements | Present | Captured element properties plus CSS selectors; opt-in vision AI |
| Analytics on guide use and completion | Present | Guidance analytics; Flow Failure Report |

**Proposed provisional baseline additions** (Claude's, one review): Draft → Ready → Production stages; a version per save with restore; machine translation with fallback to the primary language; SCORM/xAPI export of guides; AI-written step text. **To confirm with WalkMe, Scribe and Dozuki:** failure detection with reasons; anchor reliability grading; replay re-binding; DOM-captured simulations.

**Proposed "usually missing":** links to objectives, competencies or courses; approval bound to a revision (Ready has no approver); version diff; drift detection for simulation copies; failure findings with a lifecycle (only email and a report); repair provenance visible to authors.

## 4. Facts

- **Deployment and pricing:** SaaS (on-premise authoring is an add-on; Auto-heal is cloud only); quote-based, a flat fee plus users (all users for employee apps, monthly active users for customer apps). Auto-translation comes with Premium and Enterprise (Standard is manual only); Auto Testing is in every tier. Vendr reports a median of about $23,750 a year (3 purchases, undated).
- **Output:** Flows as SCORM 1.2 or xAPI 1.0; Mirror as SCORM 1.2/2004, exported from Production only. Translation through XLIFF, Excel or property files.

## 5. Data model

No schema, API or export opened; built from help-center documentation, identities inferred.

```
Account → Stage {Draft | Ready | Production}                       -- documented
Content {type: Flow|SmartTip|Beacon|Launcher|PopUp|..., author,    -- documented
         primaryLanguage, versions[]}
  Version {n, status: Draft|Ready|Production|Archived, updatedBy,   -- documented (restore = new version n+1)
           updatedAt}
  Flow → Step {order, text, elementBinding, visibilityRules,        -- documented (fields); structure inferred
               elementPrecisionRules (CSS selectors, OR-able)}
  ElementBinding {uniqueProperties (captured at authoring),          -- documented in Diagnostics codes
                  autoCssSelector, manualCssSelector?, autoTag?,     -- PROP_*, CSS_*, ATAG_* codes
                  reliability: green|yellow,                          -- documented (author-time)
                  aiSelectors? (async, ScreenSense opt-in)}           -- documented
  HealOverlay {contentId, step, newBinding, confidence?}             -- documented as "separate runtime layer"; fields inferred
FailureEvent {flow, step, user, device, url, reason, ts}              -- documented (report columns)
Translation {contentId, language, field, value, status: translated|out-of-sync}  -- documented (field highlight); keying inferred
Mirror: Workflow → Screen {capturedDOM (unchanged by edits), edits,  -- documented; edit storage inferred
                           links → Screen} ; Simulation → Workflow[] ; Assessment {passCriteria}
```

- Failures are keyed to Flow and step number; whether step identity survives a reorder is unverified.
- Healed bindings sit outside the version panel, so what runs live can match no listed version (Claude's inference).
- Translations carry a per-field out-of-sync state: a stale flag, not re-keying (contrast P-52).
- No field holds objectives, competencies or course links. The nearest hooks are the SCORM package and role or segment targeting.

## 6. How it works

- **Review:** stages plus notices; "Edit in draft" keeps Production live; versions preview as PDF; restoring creates a new version; no diff, no approver.
- **QA:** reliability indicators while authoring; Diagnostics in preview; Auto Testing suites (docs behind a login); failure emails after publishing.
- **AI:** step text and rules are drafted for the author to edit; Auto-heal bindings bypass authoring.

| Mechanism | This tool's answer |
|---|---|
| Updating delivered content | Live on publish; SCORM exports are snapshots (unverified) |
| Localization | Microsoft machine translation of Draft/Ready content; out-of-sync fields highlighted; ScreenSense matches element text by meaning across app languages |
| Identity | Content ID with version numbers; steps by number |
| How sign-off binds | A stage move only |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Repair: author-gated ↔ automatic | Both | Uptime without author work | Live behaviour nobody reviewed; the first user still fails | Auto-heal, Auto reselect docs |
| Detection: probe ↔ real use | Real use, plus optional test suites | Real failures, no set-up | False positives from roles and permissions | False-failure FAQ |
| Simulation: live overlay ↔ captured copy | Both products | Safe practice | The copy drifts silently | Mirror recapture doc |

## 8. Reversals and removals

- **Display Rules replaced by Visibility Rules 2.0** (undated). The vendor lists the old rules' shortcomings: "complex terminology," limited triggers, and custom code for advanced cases. Existing widgets must be upgraded (apparently one by one; the upgrade guide wasn't opened), and Role Tags, Page Tags, Step Display Rules and Branching Rules stay on the old engine. *Lesson (Claude's read):* rebuilt rule engines migrate in parts and leave two systems running.
- **Runtime updates put behind a test stage** (Software Release Management, Oct 2025): updates used to go live with any content published; now they go to a test environment first, and the vendor recommends publishing each to Production within 15 days. *Lesson:* delivery-layer changes need staging (compare P-42, R-30).
- **Queue hypothesis corrected:** ScreenSense element detection "does not replace" standard detection; it falls back to it and applies only to content created after it is enabled.
- Checked: Deprecated Functionality (an empty stub), the Q4 2025 release notes, Software Updates.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 9 | Manual QA | Use-detected failures with reasons; replay re-binding; test suites | Failure email; Auto reselect |

Nothing notable on: 1a–1g, 2–8, 10.

## 10. Distribution and standing

Direct enterprise sales. ScreenSense (press release, 27 Feb 2025) is presented as the AI layer under DAP, Mirror and Analytics.

## 11. What users say

The recurring complaint is maintenance: UI changes "completely break existing flows" (G2, 6 Oct 2026); upkeep needs dedicated staff (G2, 17 Aug 2026); flows still "need manual re-selection," although ScreenSense and Auto Testing now flag broken steps (G2, updated 25 Nov 2026). Mirror with AI roleplay is praised for onboarding (G2, Oct–Nov 2026). All independent.

## 12. Implications for SuperStructure (all Claude's leans)

**In an ID tool:** software-simulation lessons, screenshots and cited policies are content anchored to things that change. The ID version of the mechanism is an **external-reference record**: target, fingerprint (DOM properties, screenshot hash, quote), captured and last-verified dates, and how it is checked (runtime or probe). Failures become finding records (first seen, learners affected, reason code, owner), not emails. Repairs are revision-bound proposals (P-25), or a flagged overlay that shows in history and reopens review (P-18). Retired targets go Obsolete (P-50). Cost: a runtime or probe has to see the target, which packaged SCORM can't do.

- **Cards:** P-58, P-59; extends P-33, P-36.
- **Pitfalls:** silent auto-repair after sign-off; fixed thresholds that hide rare paths.
- **Feature scope:** external-reference records with staleness checks · Later, designed for in v1.
- **ADR candidates:** external reference/anchor record · Armature · generalizes P-36 and claim records (`.68036`). Machine-repair provenance · Tool · Auto-heal bypasses review.
- **Open questions:** "Check published courses against changes in the outside world" gains option (e): failure telemetry from delivery. "Should an open review freeze the content" meets a third path, an auto-repair overlay that neither locks nor fails closed.

## 13. Gaps

No hands-on use. Auto Testing docs need a login. Whether Auto-heal repairs are visible to authors or can be reverted is undocumented. Unverified: step identity, email recipients, live updates to SCORM exports, and feature dates for Auto-heal, AI element detection and Auto reselect (all Beta). No Reddit threads found. Data-model keys are inferred.

## 14. Sources

All accessed 2026-11-27.
- [ScreenSense: Auto-heal Content Failures](https://support.whatfix.com/docs/screensense-auto-heal)
- [Understand ScreenSense](https://support.whatfix.com/docs/screensense)
- [ScreenSense: AI powered Element Detection](https://support.whatfix.com/docs/screensense-ai-powered-ed)
- [Auto reselect: Automate element reselection after application updates](https://support.whatfix.com/docs/element-reselection-automation)
- [Understand Flow Failure Notification Email](https://support.whatfix.com/docs/understand-flow-failure-report-1)
- [Threshold-Based Flow Failure Notification Email](https://support.whatfix.com/docs/understand-flow-failure-report)
- [Why do I get a Flow Failure email when the Flow is running properly?](https://support.whatfix.com/docs/why-do-i-get-flow-failure-email-even-when-the-flow-is-running-properly)
- [Flow Failure Reason: Original element missing](https://support.whatfix.com/docs/flow-failure-reason-original-element-missing)
- [How do I see flow failure information on the dashboard](https://support.whatfix.com/docs/how-do-i-see-flow-failure-information-on-the-dashboard)
- [Troubleshoot Flows using Diagnostics](https://support.whatfix.com/studio/docs/troubleshoot-flows-using-diagnostics)
- [Reselect Elements to manage UI changes](https://support.whatfix.com/docs/reselecting-elements-to-manage-ui-changes)
- [Auto fix CSS selector issues in Studio](https://support.whatfix.com/docs/auto-fix-css-selector-issues-in-studio)
- [Element Reliability indicators (new)](https://support.whatfix.com/docs/improve-element-selection-using-element-reliability-indicators-for-steps)
- [Element Reliability indicators in the old Display Rules experience](https://support.whatfix.com/docs/improve-element-selection-using-element-reliability-indicators)
- [What has changed in Visibility Rules 2.0](https://support.whatfix.com/docs/what-has-changed-in-visibility-rules-20)
- [Understanding Whatfix Stages](https://support.whatfix.com/docs/understanding-whatfix-stages)
- [Content Versioning](https://support.whatfix.com/docs/content-versioning)
- [Translating Whatfix Content](https://support.whatfix.com/docs/translating-whatfix-content-1)
- [Translate Whatfix content as a translator](https://support.whatfix.com/docs/translate-whatifx-content-as-a-translator)
- [Whatfix Authoring Agents](https://support.whatfix.com/docs/whatfix-authoring-agents)
- [What are Quick Capture Flows](https://support.whatfix.com/docs/what-are-quick-capture-flows)
- [LMS Integration](https://support.whatfix.com/docs/lms-integration)
- [What is Whatfix Mirror](https://support.whatfix.com/mirror/docs/what-is-whatfix-mirror)
- [Create Whatfix Mirror](https://support.whatfix.com/mirror/docs/create-whatfix-mirror-1)
- [Create simulations and add workflows](https://support.whatfix.com/mirror/docs/create-simulations-and-add-workflows)
- [Recapture a Mirror Screen](https://support.whatfix.com/mirror/docs/recapture-a-mirror-screen)
- [Export a Mirror Workflow as a SCORM Package](https://support.whatfix.com/mirror/docs/export-a-mirror-workflow-as-a-scorm-package)
- [Data Privacy and PII Handling in Mirror](https://support.whatfix.com/mirror/docs/data-privacy-and-pii-handling-in-mirror)
- [Whatfix Software Updates](https://support.whatfix.com/docs/whatfix-software-updates)
- [Q4 2025 Release (German page, updated 6 Jan 2026)](https://support.whatfix.com/docs/de/q4-2025-release)
- [Deprecated Functionality](https://support.whatfix.com/docs/deprecated-functionality)
- [Support documentation index (llms.txt)](https://support.whatfix.com/llms.txt)
- [Whatfix Unveils ScreenSense (press release, 27 Feb 2025)](https://website.whatfix.com/newsroom/press-releases/whatfix-unveils-screensense-an-ai-technology-to-shape-the-next-frontier-of-digital-adoption/)
- [Products & Plans (pricing)](https://website.whatfix.com/pricing/)
- [Vendr: Whatfix](https://vendr.com/marketplace/whatfix)
- [G2: Whatfix reviews, page 3](https://g2.com/products/whatfix/reviews?page=3)
- [Capterra: Whatfix reviews](https://capterra.com/p/143008/Whatfix/reviews/)

Failed (login redirect): Testing Whatfix Content, Auto Testing Reports, What is a test case, Schedule a test suite.
