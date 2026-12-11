Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#097cb94b-f0b4

# Review: Rustici Content Controller

Rustici Content Controller, with SCORM Cloud Dispatch, Rustici Dispatch and Rustici Cross Domain (Rustici Software, LTG) · as of 2026-12-01 (reviewed 2026-11-22; v2 backfill 2026-12-01) · reviewer Claude · Light · tool type: 8. Delivery and infrastructure (provisional) · basis: desk research, hands-on no, Amos's notes no · 51 sources opened (31 new; 20 carried, 8 re-verified) · **evidence tier: A** (vendor docs, API client code, release notes; independent evidence is comparator and practitioner pages only)

**Expected idea:** Dispatch ships a proxy package to any LMS while the real course stays hosted, so versions update without reimporting, one package can carry several languages, and usage reports come back: the standard answer to the re-upload problem. · **Held?** Yes; the underlying Engine has a richer update model than the product exposes. · **Matches queue description?** Yes.

## 1. What's different here

1. **Restart policy as a standing rule over learner status.** Beneath CC's per-publish Restart / Maintain Progress choice, Engine's course setting `WhenToRestartRegistration` is checked at every launch: never; restart on a newer version when the registration is incomplete, complete, failed or satisfied; or always (SCORM Cloud guide; Engine 24 docs). A restart opens a numbered instance on the newest version and keeps the old one. A third answer, neither a per-version human call nor a computed change class. **Extends P-37, P-42.**
2. **Version on the host's record, not the client's.** SCORM Cloud registrations carry `instance`, `course.version` and `dispatchId` (API client 4.0.0); CC registration webhooks carry `version_id`. The client LMS gets only the rollup. This corrects the old review's "hides version": the type-8 gap is partly shipped, host-side. **Extends P-38.**
3. **Languages as separate courses, resolved at launch.** An Equivalent maps languages to courses; browser language picks one, within an account's permitted list (4.2.604, Feb 2026). Versions live on each member course (user guide), so languages can drift unflagged (Claude's inference). **Extends P-90**; counter-model to P-04.
4. **A crude computed check.** A SCORM Cloud UI overwrite prompts a reset only if the manifest changed; asset edits apply in place without versioning (Engine 24). **Extends P-37.**

**Instructive failure:** the documented defaults disagree (SCORM Cloud: `NEVER`; Engine 24: restart when complete), so the setting that decides progress loss has no single default.

*If Rustici disappeared:* the clearest model of registration instances pinned to course versions would be lost.

## 2. Snapshot

A hosted delivery hub: owners upload a standard package once and send each client LMS a stub that streams it, with licensing and cross-LMS reporting. Buyers are content providers and enterprises; it sits atop Rustici's Engine and SCORM Cloud.

## 3. Baseline check

Type 8 (provisional; this review set it).

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Upload once; proxy to many LMSs | Present | |
| New version per change; restart vs keep | Present | Six-value rule in Engine |
| Licence limits; cross-LMS reporting | Present | Dispatch caps, expiry, on/off, reset date (2026) |
| *Usually missing:* computed change class | Partial | Manifest-changed prompt only |
| *Usually missing:* version and locale in records | Partial | Version host-side; locale only via course ID |

**Beyond the baseline:** items 1–4; optional in-browser SHA-256 hashing of learner ID and name. No lens.

## 4. Facts

- **Maturity:** CC 5.0.82 (28 Aug 2026) is latest; 5.0 (28 Jul 2026) added Zoom and video import.
- **Pricing (re-verified 16 Nov 2026 page):** CC quote only; SCORM Cloud $99/mo (75 registrations) to $5,500/mo (50,000); each dispatch instance bills as a registration.
- **Output:** CC dispatches SCORM 1.2/2004, cmi5, AICC, LTI 1.1/1.3; SCORM Cloud dispatch zips are `SCORM_12` only.

## 5. Data model

From the SCORM Cloud v2 JS client (npm 4.0.0), CC's API resource list and webhook docs, and Engine 24 guides.

```
Content Controller                                                     [documented: automation API resource list]
 Account {id, display ID ≤500 (4.2.604)} → License* (one active; limits) ; StatementForwarding* ; config/language
 Content pool: Course {id, display ID} → Version {versionId, notes, /active} (each a whole zip, same standard)
             Equivalent {id, name} → language → Course (remappable)   [documented: user guide]
             Bundle {courses, equivalents}
 Webhook REGISTRATION_* {account{id}, content.course{id, version_id, learning_standard},
             registration{registration_id, course_id, learner_id, completion, success, score, duration}}
             — no language field                                        [documented: webhook docs]
SCORM Cloud / Engine                                                    [from API client code; documented]
 Course {id (caller-set), version (0,1,2…), courseLearningStandard, xapiActivityId}
   import(courseId, mayCreateNewVersion) ; asset updates in place (no new version)
   setting WhenToRestartRegistration: NEVER | …INCOMPLETE… | …COMPLETE… | …FAILED… | …SATISFIED… | WHEN_NEWER_PACKAGE_VERSION_EXISTS
 Destination {id, name, hashUserInfo, instancing on/off} → Dispatch {id (caller-set), courseId, enabled,
   allowNewRegistrations, instanced, registrationCap, registrationCount, expirationDate, registrationResetDate, tags}
   → zip(type SCORM_12, cssUrl)  [stub contents: unverified]
 Registration {id, instance, dispatchId?, course{id, title, version}, learner{id, first, last} (hashed if set),
   xapiRegistrationId, completion, success, score, globalObjectives, suspendedActivityId} ; instances retrievable
 LTI 1.3: new instance on new deployment (24.13.208) or resource link (24.33.508)
```

- **Identity:** caller-set course and dispatch IDs. The learner is the client LMS's ID, scoped to the destination and optionally hashed, so one person in two LMSs is two learners (Claude's inference).
- **Versioning:** whole package per version; restarts add instances. **Variants:** language = course.
- **Design context:** none; nearest hooks are tags, `customLaunchData` and `globalObjectives` (Claude's inference).

## 6. How it works

- **Authoring:** none; finished packages arrive from other tools.
- **Output:** CC forwards xAPI statements per account (`statementForwarding`; fix 4.2.541, Oct 2025).
- **AI:** none in CC. Separately, Rustici Generator parses packages from eight authoring tools into JSON, with MCP since 2.0 (8 Oct 2026; vendor pages).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | One hosted course behind many dispatches |
| Updating a delivered course (and learner progress) | New version; per-publish choice (CC) or status rule (Engine) |
| Localization and variants | One course per language, chosen at launch |
| Identity of items and records | Registration + instance + course version |
| How AI writes reach content | n/a |
| How review or sign-off binds to content | Sandbox launch per version |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Delivery | Live behind a stub | One update reaches every LMS | Always online; host dependency | Proxy blog |
| Change | Standing rule (Engine) vs per-publish choice (CC) | Applies at every launch | Neither reads what changed | Versioning guides |
| System of record (added) | Host, not client LMS | Version and detail | Audits need the host | Dispatch overview |
| Learner identity (added) | Per destination, optionally hashed | Privacy | No cross-LMS person | Privacy article |

## 8. Reversals and removals

Checked: CC 4.2 and 5.0 notes, Engine 24 notes, SCORM Cloud changelog, V1 migration pages.

| What changed | When | Stated reason | Claude's read |
|---|---|---|---|
| **R-107:** display IDs (custom IDs, 4.1) capped 1,000 → 500 characters; about 18 endpoints retyped IDs integer → string | CC 4.2.604, 23 Feb 2026 | "stability and prevent URL overflow" | Fix an ID layer's type and length at first release |
| **R-108:** Tin Can content API off by default, then its default activity profile document removed | Engine 24.11.192, 10 Dec 2025; 24.23.340, 14 Apr 2026 | Used only by "very outdated content" | A hosted runtime can retire a legacy interface in stages |

Also: Engine 22 removed the V1 API and v1 postback format (date unverified; SCORM Cloud extension form, 2023). No reversal of Equivalents, AICC or LTI 1.1 found; LTI 1.1 still changed in 24.36.633 (9 Nov 2026).

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1b | Export after every change | Ends re-upload, not export; in-place asset edits bypass versioning | Engine 24 |
| 1f, 1g | Lock-in, cost | Second paid host; each instance billed | Pricing |
| 7 | Exported assets aren't editable | Worse; Generator parses packages for reading only | Generator page |

Nothing notable on: 1a, 1c–1e, 2–6, 8–10.

## 10. Distribution and standing

- **Channel:** embedded in incumbents (Engine in LMSs); parent LTG. JCA Solutions joined 3 Nov 2020 (no product merge documented). Articulate Connected Packages reached general availability (staff reply, about mid-Nov 2026).

## 11. What users say

Articulate staff advise against Connected Packages for "strict audit trails" (Nov 2026).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** extends P-37, P-38, P-42, P-90; counter-model to P-04; a note on P-39 (Rustici Generator, tier C); R-107, R-108.
- **Pitfalls:** an ambiguous progress default; locale absent from records.
- **Feature scope (new):** update policy as a matrix of computed change class × learner status, stored on the course and shown at publish · Later, designed for in v1 · Engine keys to status, Dozuki and Torus to change class; none does both.
- **ADR (new evidence):** "Runtime records carry delivered-version and locale identifiers": Engine ships the version half host-side.
- **Open question (evidence):** "hosted layer or integrate": a SCORM Cloud adapter could set `mayCreateNewVersion` and the restart rule, but dispatches only SCORM 1.2.

## 13. Gaps

- No account: stub package contents (manifest, dispatch ID, launch URL, hashing code) unverified.
- CC API field schemas aren't public; whether CC exposes more than the binary choice is unknown.
- Dates unverified: SCORM Cloud dispatch instancing ("June 22nd"), Engine 22, Connected Packages GA (relative).
- Locale on records is inferred from the member course ID.

## 14. Sources

Opened 2026-12-01 (new):
- [CC automation API resources](https://docs.contentcontroller.com/automation-api/v1/resources.html)
- [CC webhooks](https://docs.contentcontroller.com/integration/features/webhooks/)
- [CC user guide: Adding Content](https://docs.contentcontroller.com/user-guide/Content.html)
- [CC Dispatch Data Flow](https://docs.contentcontroller.com/integration/dispatch) (navigation stub only)
- [CC guide: Using version control (new platform)](https://guide.contentcontroller.com/content-1/using-version-control)
- [CC v4.2 all release notes](https://support.scorm.com/hc/en-us/articles/42777769975579-Content-Controller-v4-2-All-Release-Notes)
- [Things changed or removed in CC v4.2](https://support.scorm.com/hc/en-us/articles/42777987450011-Breaking-Changes-in-Content-Controller-v4-2)
- [Engine and Engine Dispatch 24 release notes](https://support.scorm.com/hc/en-us/articles/36454705999643-Engine-and-Engine-Dispatch-24-All-Release-Notes)
- [Engine 24: Updating Courses](https://docs.rusticisoftware.com/engine/24.x/GettingStarted/UpdatingCourses.html)
- [Engine Dispatch 24: Dispatch Overview](https://docs.rusticisoftware.com/dispatch/24.x/Dispatch/Dispatch-Overview.html)
- [SCORM Cloud: Course Versioning and Overwriting](https://cloud.scorm.com/docs/v2/guides/versioning)
- [SCORM Cloud: Tutorial, Create a Dispatch](https://cloud.scorm.com/docs/v2/tutorials/dispatch/dispatch)
- [SCORM Cloud V2 API changelog](https://cloud.scorm.com/docs/v2/reference/changelog/)
- [SCORM Cloud: Dispatch Instancing](https://support.scorm.com/hc/en-us/articles/206162586-Dispatch-Instancing)
- [Dispatch and Destination User Privacy](https://support.scorm.com/hc/en-us/articles/360005202254-Dispatch-and-Destination-User-Privacy)
- [Dispatch: Incorrect Names in Reporting](https://support.scorm.com/hc/en-us/articles/360002587213-Dispatch-Incorrect-Names-In-Reporting)
- [Migrating from the V1 to V2 REST API](https://support.scorm.com/hc/en-us/articles/11763603892251-Migrating-from-the-V1-to-V2-REST-API)
- [SCORM Cloud V1 extension request form](https://go.rusticisoftware.com/v1extension)
- [npm registry: @rusticisoftware/scormcloud-api-v2-client-javascript](https://registry.npmjs.org/@rusticisoftware%2fscormcloud-api-v2-client-javascript), and its [4.0.0 tarball](https://registry.npmjs.org/@rusticisoftware/scormcloud-api-v2-client-javascript/-/scormcloud-api-v2-client-javascript-4.0.0.tgz), with these files inside it: `DispatchApi.js`, `CourseApi.js`, `RegistrationApi.js`, `DispatchSchema.js`, `RegistrationSchema.js`, `CourseSchema.js`, `CourseReferenceSchema.js`, `CreateRegistrationSchema.js`, `LearnerSchema.js`
- [Rustici blog index](https://rusticisoftware.com/blog/)
- [Rustici Generator blog category (Generator 2.0 MCP post)](https://rusticisoftware.com/blog/category/rustici-generator/)
- [Rustici Generator: content parsing](https://rusticisoftware.com/products/rustici-generator/content-parsing/)
- [Rustici welcomes JCA Solutions](https://rusticisoftware.com/blog/rustici-welcomes-jca-solutions-into-the-fold/)
- [Training Industry: Content Controller 5.0 release](https://trainingindustry.com/press-release/learning-technologies/rustici-software-announces-milestone-content-controller-5-0-release/)
- [E-Learning Heroes: Connected Packages GA reply](https://community.articulate.com/discussions/labs/new-in-labs-connected-packages/1261285/replies/1274082)
- [E-Learning Heroes: staff reply on audit trails](https://community.articulate.com/discussions/labs/new-in-labs-connected-packages/1261285/replies/1270313)
- [E-Learning Heroes: user question on progress and languages](https://community.articulate.com/discussions/labs/new-in-labs-connected-packages/1261285/replies/1266312)
- [E-Learning Heroes: "You asked, we built it"](https://community.articulate.com/blog/articles/you-asked-we-built-it-/1274295)
- [Articulate: Articuland 2026 announcement](https://www.articulate.com/blog/articulate-announces-major-platform-evolution-at-articuland-2026/)
- [Articulate 360: What's New](https://www.articulate.com/360/whats-new)

Re-opened and re-verified 2026-12-01 (first opened 2026-11-22): [CC v5.0 all release notes](https://support.scorm.com/hc/en-us/articles/53457480676123-Content-Controller-v5-0-All-Release-Notes); [CC: New and notable features](https://rusticisoftware.com/products/content-controller/evolution/); [Using Version Control (old guide)](https://guide.contentcontroller.com/content/using-version-control/); [CC: Deciding Which Learners Launch a New Version](https://support.scorm.com/hc/en-us/articles/214117346-Content-Controller-Deciding-Which-Learners-Launch-a-New-Version); [Add Multi-language Support with Equivalents](https://guide.contentcontroller.com/content/add-multi-language-support-with-equivalents/); [Unpacking the proxy file](https://rusticisoftware.com/blog/unpacking-the-proxy-file-answering-questions-about-dispatching-content/); [What is course and content dispatch?](https://rusticisoftware.com/what-is-content-and-course-dispatching/); [How SCORM Cloud pricing works](https://rusticisoftware.com/products/scorm-cloud/pricing/).

Opened 2026-11-22 (kept): [CC product page](https://rusticisoftware.com/products/content-controller/); [How Licenses and License Limits Work](https://guide.contentcontroller.com/accounts/licenses-and-license-limits/); [CC vs SCORM Cloud](https://rusticisoftware.com/?p=22680); [Rustici Dispatch product page](https://rusticisoftware.com/products/rustici-dispatch/); [Rustici Cross Domain 3.x docs](https://docs.rusticisoftware.com/crossdomain/3.x/index.html); [G2: Content Controller pricing](https://www.g2.com/products/content-controller/pricing); [LTG: History of LTG](https://www.ltgplc.com/about/history-of-ltg/); [E-Learning Heroes: New in Labs: Connected Packages](https://community.articulate.com/discussions/labs/new-in-labs-connected-packages/1261285); [E-Learning Heroes: CC purchase for versioning](https://community.articulate.com/discussions/labs/new-in-labs-connected-packages/1261285/replies/1264868); [E-Learning Heroes: Connected packages and progress](https://community.articulate.com/discussions/discuss/how-do-connected-packages-handle-progress-after-course-updates/1270657); [E-Learning Heroes: progress lost on re-upload](https://community.articulate.com/discussions/discuss/learners-progress-lost-when-re-uploading-new-version-of-scorm-to-existing-course/912609); [Elucidat: re-release](https://support.elucidat.com/hc/en-us/articles/4419812065809).

Failed: the E-Learning Heroes "Say goodbye to re-uploads" article (client error). Searches found no public dispatch stub contents.
