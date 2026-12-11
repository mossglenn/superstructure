Snapshot as of 2026-12-05. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#f55b54da-3922

# Review: CenarioVR

CenarioVR (ELB Learning; formerly eLearning Brothers / Trivantis) · as of 2026-12-05 · reviewer Claude · Light · tool type: 7. Branching and scenario authoring (provisional); also the unbaselined "Interactive video and immersive" type · basis: desk research, hands-on no, Amos's notes no · 29 pages opened · **evidence tier: B** (vendor knowledge base, getting-started guide, dated update posts and community threads; independent evidence is only Capterra and G2, both thin)

**Expected idea:** immersive 360° scenarios with variables, actions and conditions in an ID-market tool. · **Held?** Mostly. Variables, AND/OR conditions and variable-change triggers shipped (2019, 2024), but no page opened shows a condition that tests a variable's value. The stronger finding is that author variables are also the reporting schema. · **Matches queue description?** Yes.

## 1. What's different here

1. **State in an ID-market branching tool, with a gap.** One of two ID-market branching tools reviewed tonight with state (VTS Editor's is older and fuller). Variables and a Modify Variable action arrived on 15 Apr 2019, OR conditions on 7 May 2019 (community-compiled release list; forum post, 16 Apr 2019), and variable-change triggers on 9 Jan 2024 (vendor post). Conditions test tracked predicates (selected, answered, correct, visited, played) and the score, which can serve as a counter (vendor says); the condition list names no variable (KB, Feb 2023), so branching on a variable's value is undocumented. **Extends P-45**; counter-evidence to type 7's "State: usually missing in ID-market tools".
2. **Author variables double as the analytics schema.** Vendor says each variable change records an xAPI "Updated" statement and a Completed action sends every final value, charted in the course's Analytics section (KB, undated); a community reply (Oct 2021) says final values ride as extensions on "completed". The pitch: no "writing custom xAPI statements" (29 Oct 2021). **New (P-136).** Nothing ties a variable to an objective, every key is a name, and SCORM drops all of it.
3. **A two-way host contract.** Embedded in another tool's page, the player posts JSON messages per interaction, variable change and finish (section 5). Inbound, `cenariovr:setvar` sets a variable and `cenariovr:runevent` runs a named timeline event, which "gives you the ability to perform any action within a scenario" (KB, reviewed Oct 2024). **Extends P-93**: BranchTrack's channel is one-way.
4. **Instructive failure: the language is the whole scenario.** There is no translation feature. Community answers (Sep 2023, Jan 2024) say to copy the scenario per language or hand-edit the JSON in the exported zip ("error prone"); one author reported the JSON edit didn't work. **Confirms** BranchTrack's per-language duplicates (P-90 contrast).

*If CenarioVR disappeared:* we would lose the only ID-market example where authored variables are also the analytics definition, sent per change and in full at completion.

## 2. Snapshot

A hosted browser editor for 360°/180° scenarios (hotspots, question and info cards, 3D models, logic), published to web, apps, VR headsets and LMS packages, for corporate, healthcare, public-safety and military trainers. It sits beside Lectora in ELB's suite.

## 3. Baseline check

Type 7 (provisional).

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Scene graph editor | Partial | Scenes linked by Link to Scene actions; no graph view found |
| Choices with feedback | Present | Lettered question-card choices with feedback; choices can branch |
| Consequence scoring | Partial | One score: automatic (correct ÷ total) unless Add/Set Score overrides it; no dimensions (P-94 contrast) |
| Embedding plus SCORM | Present | HTML5 embed, SCORM 1.2/2004, xAPI, cmi5, Hybrid SCORM (Apr 2022), Windows offline |
| *Usually missing:* state | **Found shipped (partly)** | Variables set, reported and triggered on; AND/OR conditions over tracked object states and score; variable-value conditions undocumented |
| *Usually missing:* objectives behind scores | Missing | No objective field found |

**Beyond the baseline:** variables reported as analytics (P-136); a two-way host channel (P-93); a cross-device bookmark preserving "scene, variables, and object states" (Feb 2024); a pre-publish "Scenario Inspector" (Sep 2025, contents undocumented).

**Interactive video and immersive (unbaselined):** Claude's one-tool prior is in proposals.md.

## 4. Facts

- **Maturity:** 33 vendor update posts, 12 Dec 2018 to 3 Mar 2026, with a gap from Sep 2024 to Sep 2025 that a staff reply put down to backend work (community, Aug 2025).
- **Pricing (Capterra, Dec 2026):** VR Authoring $1,999/yr; Authoring + Hosting $4,788/yr (1 author, 100 learners).
- **Output:** SCORM "only tracks score and completion status"; xAPI and cmi5 track "all navigation, scores, and completion status" (guide V6).
- **Source:** closed. Source export is a .zip that re-imports (guide); community threads describe JSON files inside, schema undocumented.

## 5. Data model

Assembled from KB articles, guide V6, update posts and community replies. No export file was opened.

```
Organization {users, roles, groups, SSO, MDM}                                  [documented]
Scenario {name; Scored|Unscored; passing score; variables[]; publish type;
          LRS info; shared authors; folder}                                    [documented]
  Variable {name, value}; types unstated                                       [documented / types unknown]
  Scene {name, 360°|180° image or video, mono|stereo, initial view, timeline}  [documented]
    Object {name; hotspot | question card | info card | image | audio | video | GLB |
            chroma video | timer | web window | drop zone; layer, group, lock} [documented]
      Question {name, text, choices A..n, correct}                             [documented / name inferred from messages]
    Event {name, time} on timeline; externally runnable                        [documented]
    Action {trigger: click | hover | drop | choice | timed event | variable change;
            kind (24); target; conditions[] AND|OR}                            [documented]
      Condition {subject: hotspot | question | scene | media | image/card | score; predicate} [documented, KB Feb 2023]
      variable as condition subject                                            [not documented; a 2019 user post implies it]
Score: automatic (correct ÷ total), or overridden by Add/Set Score            [documented]
Host messages (JSON string, postMessage "*" in the sample):
  out attempted | experienced{scene,duration} | clicked|dragged|spun{scene,object} |
      dropped{+dropzone} | answered{questname,questtext,choicetext,iscorrect,duration} |
      updated{scene,variable,value} | finish{score,result,duration,variables[{name,value}]}
  in  setvar{variable,value} | runevent{event}                                 [documented, KB Oct 2024]
xAPI/cmi5: "Updated" per variable change; final variable values on completion  [documented, KB undated]
      final values as extensions on "completed"; scene, click, answer statements [community reply, Oct 2021]
      verb IRIs, activity IDs, extension keys                                  [undocumented]
Bookmark {scene, variables, object states}, browser ↔ headset                  [documented, Feb 2024]
```

- **Identity:** every outbound key is a name, so a rename breaks host listeners and splits analytics series (Claude's inference). Copying objects to a new scene loses "the targets of all actions" (community, Jun 2020), suggesting internal target IDs that a copy re-mints (inferred).
- **Versioning and variants:** none; nightly backups only (FAQ); no message carries a content version; a language is a copied scenario.
- **Design context hook:** a variable declaration already defines a reported measure, so an objective reference there would reach LRS data without new structure (Claude's inference).
- **Prevents:** logic review; no logic listing or export found.

## 6. How it works

- **Authoring:** direct manipulation. Reuse is by copy; single-action copy and linked master clips were requested (2019–2020) without a staff reply.
- **Collaboration:** one editor at a time behind a lock (KB, Mar 2021), with read-only opening since Jan 2024 (P-57 contrast, as in Lectora Online).
- **AI:** the AI Wizard generates a 360° scene from a description and a style (Apr 2023). No model is named, there's no AI marking, and AI doesn't touch logic or text.
- **Updates:** live through hosting or Hybrid SCORM, otherwise re-export. No review binding found.

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Logic surface | Closed action vocabulary; JS only from outside, through two commands | Same logic on web, apps and headsets | Workarounds such as score-as-counter | Wishlist 2019; KB 2023, 2024 |
| Measurement | Variables are the measures | No separate instrumentation | Name keys, no objective, lost in SCORM | Custom Analytics KB |
| Delivery | Hosted plus packages | Live analytics, bookmarks | Two tracking worlds (built-in LRS vs LMS) | Guide V6 |

## 8. Reversals and removals

Checked: the vendor updates page (33 posts, 2018–2026), the community-compiled release list (2018–19), KB articles, and community wishlist and roadmap threads. No feature removals were found.

- **R-133 (partial reversal):** on 8 Jan 2019 a staff reply said "There won't be support for a JavaScript console", citing non-web runtimes. On 9 Jan 2024 the vendor announced "Control your CenarioVR project externally with JavaScript", delivered as two message commands rather than in-scenario code. Claude's read: the cross-runtime constraint held, and a small declarative command set met the demand.
- **Lineage notes:** in Oct 2018 a staff reply stressed keeping the app "simple and accessible" when asked for variables and OR conditions; variables shipped in Apr 2019 and OR in May 2019, replacing an AND-only model. The Resources tab moved into the Media Library (Aug 2021).

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | No history; backups only | FAQ |
| 1f | Lock-in | Closed zip/JSON source; host contract and xAPI are the exits | Guide; KB |
| 5 | Collaboration duplicates files | One shared copy, an edit lock and a read-only view; languages still duplicate | KB 2021; update Jan 2024 |
| 8 | Objectives unused | Variables are reported measures with no objective link | Custom Analytics KB |

Nothing notable on: 1b–1e, 1g, 2, 3, 4, 6, 7, 9, 10.

## 10. Distribution and standing

- **Channel:** suite bundle (Authoring Suites; Lectora included in the Capterra plan) plus direct subscriptions. Independent reviews are few (Capterra 4.8 from 12, nearly all 2020; G2 4.3 from 3), too little to explain its standing.

## 11. What users say

Praise: ease of use, multi-device publishing, support (Capterra, 2020–Feb 2026). Complaints: single-answer questions only, device-specific video failures (Capterra 2020). Requests for global settings and a live variable panel went unanswered (wishlist, 2020).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-136 (new). Extends P-45 and P-93. Contrast P-94 and P-57. Adds R-133.
- **Pitfalls:** name-keyed result channels; measures with no objective; per-language copies; SCORM silently dropping variables.
- **Feature scope:** variables declared as reported measures, with a stable ID and an optional objective link · Later, designed for in v1. An ID-keyed, versioned host command vocabulary (set state, run a named event) · Later (ships with branching).
- **ADR candidate:** measure records (variable ID, objective ref, xAPI extension IRI) · Armature.
- **Open questions:** new evidence for *Build branching scenarios natively, or reach them through integration?*: a bridge could set and read CenarioVR's state, but only by name.

## 13. Gaps

- No hands-on use, export zip or LRS capture; see proposals.md "Unverified".
- Core KB articles date from 2019–2023, Variables Support is a video only, and the 2019 release list was compiled by a community member, not ELB.

## 14. Sources

All accessed 2026-12-05.
- [CenarioVR features (ELB)](https://products.elblearning.com/create-learning/cenariovr-features)
- [Variables Support (KB, reviewed Jun 2019)](https://knowledgebase.elblearning.com/variables-support)
- [Actions & Conditions Highlight (KB, reviewed Feb 2023)](https://knowledgebase.elblearning.com/cenariovr-actions-conditions-highlight)
- [CenarioVR Getting Started Guide V6 (PDF)](https://knowledgebase.elblearning.com/hubfs/Downloadables/CenarioVRGettingStartedGuide_v1_3.pdf)
- [Variables and conditions (community, 2018–2019)](https://community.elblearning.com/topics/variables-and-conditions-8c0bf4f0)
- [Release Notes (community-compiled, 2018–2019)](https://community.elblearning.com/topics/release-notes-98f0abe9)
- [CenarioVR knowledge base index](https://knowledgebase.elblearning.com/cenariovr)
- [Custom Analytics in CenarioVR (KB)](https://knowledgebase.elblearning.com/cenariovr-custom-analytics)
- [Communicating between CenarioVR and other content (KB, reviewed Oct 2024)](https://knowledgebase.elblearning.com/communicating-between-cenariovr-and-other-content)
- [Publishing to the web and to LMS (KB, reviewed Jun 2019)](https://knowledgebase.elblearning.com/cenariovr-publishing-your-content-to-the-web-and-to-lms)
- [Sharing Scenarios (KB, reviewed Mar 2021)](https://knowledgebase.elblearning.com/sharing-scenarios-in-cenariovr)
- [Local content retention and data persistence (KB)](https://knowledgebase.elblearning.com/cenariovr-local-content-retention-and-data-persistence)
- [CenarioVR translations (community, Sep–Oct 2023)](https://community.elblearning.com/topics/cenariovr-translations-lm98d8cg)
- [Best way to translate CenarioVR experiences (community, Jan 2024)](https://community.elblearning.com/topics/best-way-to-translate-cenariovr-experiences-lrexc960)
- [CenarioVR updates (vendor, Dec 2018–Mar 2026)](https://products.elblearning.com/create-learning/cenariovr-updates)
- [CenarioVR updates? (community, Aug–Sep 2025)](https://community.elblearning.com/topics/cenariovr-updates-me2p9o7v)
- [Script your scenario (update, 9 Jan 2024)](https://products.elblearning.com/create-learning/cenariovr-updates/script-your-scenario-improve-visibility-of-shared-scenarios)
- [Experience sound like never before (update, 5 Sep 2025)](https://products.elblearning.com/create-learning/cenariovr-updates/experience-sound-like-never-before-in-cenariovr)
- [Measure performance like a rockstar (update, 29 Oct 2021)](https://products.elblearning.com/create-learning/cenariovr-updates/measure-performance-like-a-rockstar)
- [Bookmark your training (update, 1 Feb 2024)](https://products.elblearning.com/create-learning/cenariovr-updates/bookmark-your-training)
- [Instant scene generation with AI (update, 20 Apr 2023)](https://products.elblearning.com/create-learning/cenariovr-updates/instant-scene-generation-with-ai)
- [New Interactivity Features (update, 17 Apr 2019; verifier)](https://products.elblearning.com/create-learning/cenariovr-updates/new-interactivity-features)
- [CenarioVR (Capterra)](https://www.capterra.com/p/199408/CenarioVR/)
- [CenarioVR reviews (G2)](https://www.g2.com/products/CenarioVR/reviews)
- [Powering next-gen learning with VR + xAPI (DevLearn 2018 deck, SlideShare)](https://www.slideshare.net/slideshow/powering-nextgen-learning-with-vr-and-xapi-devlearn-2018/121099492)
- [Tracking Metrics & LMS (community, Oct 2021)](https://community.elblearning.com/topics/tracking-metrics-ampamp-lms-d1d0e364)
- [FAQs About CenarioVR (ELB)](https://elblearning.com/create-learning/cenariovr-faq)
- [CenarioVR Questions (KB, reviewed Nov 2020)](https://knowledgebase.elblearning.com/cenariovr-questions)
- [Cenario VR wishlist (community, 2019–2020)](https://community.elblearning.com/topics/cenario-vr-wishlist-b9a9abff)
- [How do I pass CenarioVR variables to Lectora Online? (community, May 2023)](https://community.elblearning.com/topics/how-do-i-pass-cenariovr-variables-to-lectoraonline-28d1be7c)

Failed: elblearning.com features URL (302 to products.elblearning.com, fetched there); pt.slideshare.net (redirected, fetched at slideshare.net); IconLogic CenarioVR workbook sample PDF (client error).
