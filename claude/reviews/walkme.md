Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#8220295b-8a14

# Review: WalkMe

WalkMe (WalkMe Ltd., an SAP company since 12 Sep 2024; Digital Adoption Platform, Builder Assistant, Learning Arc) · as of 2026-11-29 · reviewer: Claude · depth: Light · tool type: 14. Performance support and digital adoption (second review of the type, after Whatfix) · basis: desk research; hands-on: no; Amos's notes: no · 29 pages opened (19 web searches) · evidence tier: A (vendor help center, release notes and retirement list, plus Futurum, G2 and Vendr; independent evidence on the repair features is nil, since they shipped this month)

**Expected idea:** Confirm or refute use-detected failure telemetry and runtime repair (P-58, P-59) as a type baseline · **Held?** partly: use-detected failures routed to authors and ungated runtime repair both hold; author-time anchor grading, author-gated replay re-binding and DOM-captured simulations do not · **Matches queue description?** yes. The Whatfix review's reading that WalkMe's public material is "mostly manual troubleshooting" no longer holds as of Nov 2026.

## 1. What's different here

1. **An editable intent statement is the repair anchor.** Every Smart Walk-Thru step carries a "Step Intent": up to 250 characters describing the step's element, its purpose or both. WalkMe AI drafts it on save from the step text, the DeepUI element description and editor screenshots; the builder can rewrite it or restore the AI version. If the AI isn't confident, the field stays empty and a warning icon next to the walk-thru name lists the steps Self-Healing can't fix. A background "calibration" pass writes intents for all existing steps before Self-Healing can run, and builders can review and edit them before switching it on. Self-Healing then uses the intent: when a step's element is missing for 5 seconds, the AI looks for it on the same page; it doesn't click, open menus or change pages (vendor says, Self-Healing help, updated 24 Nov 2026; that the search is driven by the intent is the vendor's framing, the matching method isn't described). A per-step toggle turns intent off, and then "WalkMe AI features, like Self-Healing, won't work on the step" (vendor says). **New (P-87).** Whatfix's Auto-heal compares the authoring-time capture with the live screen (P-59); here, the repair reads a stated purpose the author can see and correct.
2. **Repair that never touches content and always leaves a fix task.** The vendor says Self-Healing "works around an issue, but it doesn't fix the step itself." Each healed step becomes a Builder Assistant recommendation with Cause, Last attempt, attempt counts split into healed, not healed and stopped by user, how each issue was handled, and a "Fix step" button that opens the step in the Editor. Insights gets a Self-Healing card and column. Whether a healed binding is reused by later sessions is undocumented; the docs describe a live search on each playback. Opt-in at account (AI Settings), walk-thru (shield toggle) and step (intent toggle) levels; same page only, web only, Chrome and Edge with the unique-user extension (Q4 '26 release post, 16 Nov 2026). **Extends P-59** (a third shape: ungated at runtime, but the permanent fix is author-gated and repair provenance is visible to authors, a type-14 "usually missing" item) and **extends P-58** (vendor says: recommendations have Open, Completed and Dismissed states, Completed once the item is republished to Production; outdated items are removed, after two days greyed out if someone had viewed them; dismissed ones can be restored for 30 days; weekly emails go to users with "Manage content" permission; Production content only).
3. **A vendor-maintained anchor library versioned to the target app's release.** The Element Library holds pre-captured elements of Salesforce, Workday, Oracle and Microsoft apps. Steps, conditions, launchers and SmartTips reference library elements; the library is a global setting, so publishing updates every item that uses it. Within the first week of a major release reaching most customer sandboxes, WalkMe tests the library and recaptures elements that changed; a version toggle lets a sandbox environment run the upcoming release's library while Production stays on the current one, and versions are "not designed to be backward or forward compatible" (vendor says; page undated, example releases Spring '21 to Winter '22, so current operation is unverified). **New (P-88).** The reuse half is P-01 (linked shared records; publishing updates every user; no preview or override); what's new is that anchors are maintained upstream by the vendor and keyed to the outside system's release, rather than captured per step.
4. **Instructive failure: training simulations are screenshots with no link to the live guidance.** Learning Arc's recorder "logs each interaction with a screenshot" (vendor says, product page); updating means reordering or hiding steps or swapping a slide image; no drift signal is documented, while live walk-thrus on the same platform now report their failures. **Confirms P-36's gap** (as Whatfix Mirror), and refutes DOM capture as the type's way of building simulations.

*If WalkMe disappeared, the lost idea would be:* the anchor carries a human-readable statement of purpose, and the machine repair is bound to that statement.

## 2. Snapshot

An enterprise digital adoption platform: Smart Walk-Thrus, SmartTips, Launchers and a menu over web, desktop and mobile apps, with Insights analytics. Under SAP it adds Learning Arc (AI courses and simulations) and replaces SAP Enable Now.

## 3. Baseline check

| Baseline item (type 14, provisional) | Present / partial / missing | Note |
|---|---|---|
| Guides created by recording a process | Partial | Walk-thru steps are captured element by element in the Editor; click-by-click recording is documented only for Learning Arc simulations; AI Authoring (GA 11 Oct 2026) builds and edits content from free text |
| Anchoring by captured properties plus selectors, optional vision AI | Present | Automatic recognition (default), identify-by-text, jQuery; DeepUI AI description per element; ignore ID, position or text options |
| Analytics plus a failure report | Present | Steps Analysis (drop-off, 30 days); Builder Assistant recommendations |
| Draft → Ready → Production stages | Different form | Test and Production environments per system (each its own snippet), plus custom environments; item status Draft, Published, Modified, Archived per environment |
| Version per save, restore creates a new version | Different form | A version per publish, per environment, with user and time; side-by-side comparison of two versions and per-item restore (only versions created after 10 Oct 2025 are shown; editor view and pre-publish comparison link 31 Aug 2026) |
| Machine translation with fallback | Not checked | |
| SCORM/xAPI export | Present (Learning Arc) | SCORM 1.2 export (May 2026), SCORM 2004 import and export (Aug 2026) |

**"Usually missing" items found:** version diff (item-level comparison, plus a pre-publish change log link, 31 Aug 2026; field-level detail unverified); repair provenance visible to authors; failure findings with a lifecycle (partial: states and restore, no assignee or recurrence). Still missing: approval bound to a revision (no approval workflow found), drift detection for simulations, links to objectives.

Lens applied: depth on anchoring and repair, versioning and environments, and the link to formal training; capture covered in a line.

## 4. Facts

- **Deployment and pricing:** SaaS (snippet or extension per environment; EU, US, SAP, Canada and FedRAMP data centers); quote-based. Vendr median $37,769 a year (range $14,000–$213,383, 49 purchases, undated); G2 rates perceived cost at the top tier.
- **Output:** live overlay; Learning Arc courses and simulations to SCORM, video, PDF, Word, PowerPoint or a link; one-click transfer to SAP SuccessFactors Learning promised for Q4 2026.

## 5. Data model

No API schema or export opened; built from help-center documentation.

```
System → Environment {Production, Test (fixed), custom...; snippet}     -- documented
Item {type: SmartWalkThru|SmartTip|Launcher|ShoutOut|..., status per env:  -- documented
      Draft|Published|Modified|Archived}
  SmartWalkThru {selfHealing: on|off} → Step {type, text, trigger,          -- documented
      selectedElement, conditions, intent (≤250 chars, AI|edited|off)}      -- documented (intent)
  SelectedElement {method: Automatic|ByText|jQuery, ignoreId?,              -- documented
      ignorePosition?, ignoreText?, deepUIDescription, screenshot?,
      libraryElementRef?}                                                   -- library ref inferred
ElementLibrary (global setting) {platform, platformReleaseVersion,          -- behaviour documented; fields inferred
      elements[]} ; env selects current|upcoming
PublishVersion {env, user, ts, items[], settings[]} ; compare(a,b), restore(item)  -- documented
Recommendation {type (incl. SelfHealing), item, step, cause, lastAttempt,   -- documented (fields); keying inferred
      attempts {healed, notHealed, stoppedByUser}, state Open|Completed|Dismissed, addedAt}
AssistTicket {item|step|condition, issueType, comments,                     -- documented
      state Open|ReadyForReview|Closed, routed to Assistant team|Support}
LearningArc: Course → Lesson → Elements ; Simulation {steps: screenshot +    -- documented (structure partly inferred)
      capturedElement hotspot + annotations; modes Demo|Practice|Test; versions}
```

- Intent is the only design-intent field on an anchored item; nothing links a walk-thru or simulation to an objective, competency or course.
- Repairs leave the step unchanged, so the version list stays accurate; what a healed session clicked survives only as recommendation counts (Claude's inference).
- Library references make anchors shared records with an outside version key.
- Simulations and walk-thrus share no element records, so fixing a walk-thru step doesn't flag the simulation of the same task (inferred).

## 6. How it works

- **Vendor-staffed repair:** Assist Me tickets on a step, SmartTip, launcher or condition go to WalkMe's Builder Assistant team, which fixes recognition issues and sets Ready for Review; the creator accepts or rejects (auto-close after 6 business days).
- **Release handling:** a WalkMe runtime version can be locked in a lower environment (18 May 2026), confirming P-42's staging pattern (R-37). Adaptive Flows add vendor-built logic for known UI variations in four apps.
- **Sign-off:** none; publishing is the gate. AI Authoring edits content from free text; Self-Healing writes nothing to content.

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Repair anchor: capture ↔ stated purpose | Stated purpose (intent), drafted by AI | Repair reads something an author can review and correct | Every step needs an intent; low-confidence steps can't heal; calibration needed first | Self-Healing help |
| Repair: overlay ↔ per-session workaround | Workaround plus fix task | Content and version list stay truthful | Maintenance deferred, not removed; a 5-second wait | Self-Healing help |
| Anchor ownership: customer ↔ vendor | Both | Upkeep moves off the customer | Major apps and releases only | Element Library help |

## 8. Reversals and removals

- **UI Change Tracking retired (R-65).** Announced 18 May 2026; "Desktop Monitored Apps and UI Change Tracking" reached EOL on 31 Aug 2026 (Q3 '26): "legacy settings that aren't relevant anymore for the current desktop offering" (vendor says, Feature Retirements; dates from the 2026 release notes). What it tracked wasn't documented in the pages opened. *Lesson (Claude's read):* a change-detection feature tied to a monitoring product was dropped while detection moved to playback failures and AI repair.
- **Rule engine retired (R-65)** for the condition builder (EOL 31 Aug 2026; "logic management moved to the modern builder"). Same move as Whatfix's Visibility Rules 2.0; migration of existing rules not documented.
- **SAP Enable Now transitions to WalkMe (R-66).** Companion hotspots and tiles can feed the WalkMe menu, but "migrating current Guided Tours to WalkMe Smart WalkThrus isn't a viable option" (Lighthouse program page, 10 Jun 2026); existing Enable Now cloud contracts are supported until 30 Nov 2030 at the latest, with no renewals after 30 Apr 2027 (independent: McCoy & Partners; no SAP page with these dates was opened). *Lesson:* guidance anchored by one engine doesn't port to another; it is rebuilt.
- Not reversals: DeepUI continues (it now feeds intents); Workstation's legacy versions ended in 2023 and it continues as WalkMe Menu for Desktop. Checked: Feature Retirements, Release Notes 2025 and 2026 (Jan–Mar 2026 truncated).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 9 | Manual QA | Failures and heals become recommendations with states and a weekly digest | Builder Assistant |
| 6 | Review reverse-engineers design thinking | Each step's purpose is a visible, editable field | Self-Healing help |

Nothing notable on: 1a–1g, 2–5, 7, 8, 10.

## 10. Distribution and standing

Direct enterprise sales, now through SAP (SAP-run data centers; Enable Now customers routed to WalkMe; Learning Arc tied to SuccessFactors Learning, announced 6 Oct 2026). G2: 4.6/5 from 587 reviews.

## 11. What users say

G2's summary (updated 1 Nov 2026) lists less upkeep when underlying apps change, and stronger version control, as common requests; support is praised but complex cases involve "repeated handoffs." No dated reviews were readable.

## 12. Implications for SuperStructure (all Claude's leans)

**In an ID tool:** externally anchored content (simulation steps, screenshots, cited policies) could carry a short intent statement ("shows where to approve a timesheet"), AI-drafted and designer-confirmed. Checks and AI repair read the intent, not just the fingerprint, and an unconfirmed repair becomes a finding on the item, not a silent change. The intent sits next to the objective the item serves, so repair gets design context. Cost: one more field per item, and intents drift unless versioned with it.

- **Cards:** P-87, P-88; extends P-58, P-59, P-42; confirms P-36's gap.
- **Pitfalls:** repair that hides failures from the people who own the content; anchors that can't move between engines (Enable Now).
- **Feature scope:** intent field on externally anchored items, read by checks and AI repair · Later, designed for in v1.
- **ADR candidates:** add evidence to "Machine-repair provenance" (WalkMe takes the third path: no content change, every heal recorded against the step as a fix task) and to "Finding lifecycle records" (Open, Completed, Dismissed with restore).
- **Open questions:** "check published courses against the outside world" gains a vendor-maintained anchor library keyed to the outside system's release (P-88); "should an open review freeze the content" gains a path where runtime repair never alters content.

## 13. Gaps

No hands-on use. Undocumented: whether a healed binding is cached for later sessions; whether intents are versioned with the step; field-level detail of version comparison; Element Library page date and current coverage; what UI Change Tracking did; translation and fallback. Self-Healing has no GA date or independent evidence (released Nov 2026; some data centers need extra licensing). The first part of the 2026 release notes wasn't read. Capterra failed. Data-model keys are inferred.

## 14. Sources

All accessed 2026-11-29.
- [Self-Healing for Smart Walk-Thrus](https://support.walkme.com/knowledge-base/self-healing-for-smart-walk-thrus)
- [WalkMe Builder Assistant: Recommendations](https://support.walkme.com/knowledge-base/assistant-recommendations/)
- [Builder Assistant tickets](https://support.walkme.com/knowledge-base/assistant-tickets/)
- [Q4 '26 Product Release: guidance that keeps up with change (blog, 16 Nov 2026)](https://www.walkme.com/blog/?p=86738)
- [DeepUI Element Recognition](https://support.walkme.com/knowledge-base/deepui-element-recognition/)
- [WalkMe Can't Find an Element on the Page](https://support.walkme.com/knowledge-base/walkme-cant-find-an-element-on-the-page/)
- [Find Element Basic Troubleshooting Tips](https://support.walkme.com/knowledge-base/find-element-basic-troubleshooting-tips)
- [Adaptive Flows](https://support.walkme.com/knowledge-base/adaptive-flows/)
- [Release Management with the Element Library](https://support.walkme.com/?p=19311)
- [Flow Tracker](https://support.walkme.com/knowledge-base/flow-tracker/)
- [Smart Walk-Thru Steps Analysis](https://support.walkme.com/knowledge-base/smart-walk-thru-steps-analysis/)
- [Condition Builder](https://support.walkme.com/knowledge-base/condition-builder/)
- [System Environments](https://support.walkme.com/knowledge-base/system-environments/)
- [Publishing](https://support.walkme.com/knowledge-base/publishing/)
- [Version History](https://support.walkme.com/knowledge-base/version-history)
- [Executing the Publishing Process (SAP Learning)](https://learning.sap.com/courses/getting-started-with-building-walkme-solutions/executing-the-publishing-process)
- [WalkMe Feature Retirements](https://support.walkme.com/knowledge-base/walkme-feature-retirements)
- [Release Notes – 2025](https://support.walkme.com/knowledge-base/walkme-technical-release-notes-2025/)
- [Release Notes – 2026](https://support.walkme.com/knowledge-base/walkme-technical-release-notes)
- [WalkMe Learning Arc (help)](https://support.walkme.com/?p=99288)
- [Simulation Editing in WalkMe Learning Arc](https://support.walkme.com/?p=110200)
- [Learning Arc Simulations (product page)](https://www.walkme.com/learning-arc/simulations/)
- [EnableNow Companion to WalkMe DAP Migration Options – SAP SEN EAB Lighthouse Program](https://support.walkme.com/knowledge-base/sap-enablenow-companion-to-walkme-dap-migration-options-sap-sen-eab-lighthouse-program/)
- [SAP Enable Now transitions to WalkMe (SAP)](https://www.sap.com/products/hcm/enable-now.html)
- [McCoy & Partners: SAP Enable Now is being phased out](https://mccoy-partners.com/en/updates/sap-enable-now-is-being-phased-out-what-does-this-mean-for-your-organization)
- [SAP Completes Acquisition of WalkMe (12 Sep 2024)](https://www.walkme.com/news-releases/sap-completes-acquisition-of-walkme/)
- [Futurum: SAP Expands Workforce Learning With WalkMe Learning Arc](https://futurumgroup.com/insights/sap-expands-workforce-learning-with-walkme-learning-arc/)
- [G2: WalkMe reviews](https://www.g2.com/products/walkme/reviews)
- [Vendr: WalkMe](https://www.vendr.com/marketplace/walkme)
- [Microsoft Learn: Self-healing for desktop flows (contrast, adjacent)](https://learn.microsoft.com/en-us/power-automate/desktop-flows/self-healing)

Failed: Capterra reviews (client error); Self-Healing page rate-limited twice before succeeding; curl to support.walkme.com blocked by the proxy.
