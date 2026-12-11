Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#d01f3e39-b2d3

# Review: BranchTrack

BranchTrack (BranchTrack; Riga, Latvia per Gust; Seedcamp portfolio per API Evangelist) · as of 2026-11-29 (originally reviewed 2026-11-23; backfilled to v2 2026-11-29) · reviewer Claude · Full · tool type: 7. Branching and scenario authoring (provisional) · basis: desk research, hands-on no, Amos's notes no · 71 sources opened (43 from the Nov 23 review, 28 new; 27 old sources re-opened and re-verified) · **evidence tier: A** (vendor help center, vendor npm and GitHub code, plus independent sources: Capterra, Software Advice, G2, Learning Guild, API Evangelist, Klasio, E-Learning Heroes)

**Expected idea:** Browser-based, no-code branching scenarios and conversation simulations for corporate L&D. · **Held?** Yes; underneath sit immutable scene numbers and a host-page event stream as the main data exit. · **Matches queue description?** Yes (the bookmark, API Evangelist's profile, confirms no first-party API).

## 1. What's different here

1. **One simple identity carried end to end.** Vendor says scenes "are numbered in the order you create them. You can't change the number" (canvas help, 19 Oct 2026). That number labels scenes in Insights and its Excel export (S07), and it is `scene.index` and the path (`:1:3:7:`) in the host event stream. Choices are weaker: Insights labels them by position in the scene (S01E01), and events send choice text plus target scene, with no choice ID. **Extends R-18 (counter-case) and P-83.** Storyline stores stable IDs but reports positional ones; BranchTrack's one ID is crude but unchanged from editor to learner data, while its choices fail the Storyline way.
2. **A host-page event stream, plus an inbound progress protocol.** The player posts provider-tagged messages to its host page: `type` is `branchtrack:player:start`, `:scene`, `:choice`, `:attachment`, `:finish` or `:finish:success`, and `details` carries scene index, emotion, choice text and target, free text, total and named scores, and path (vendor bridge script, 22 Oct 2026). Inbound, Classes accepts `{type: 'branchtrack:progress', version: 1, data: {activity: {score, completed}, close}}` from any HTML activity, since Classes "don't use SCORM or xAPI tracking" (help, 20 Oct 2026). **New (P-93).** No card covers an embedded component's result contract; this one is one-way, documented only as sample scripts, and keyed by names.
3. **Destination-scored, named dimensions that delivery reads.** Points sit on the scene a choice leads to (signed adds, unsigned resets, −999 to +999). With multiple scoring, "each score gets its own ID and color automatically" and each scene carries a signed value per dimension. New since Nov 23: Classes leaderboards can set **score thresholds**, so a learner must reach a minimum on a specific dimension to move up (Points and grading help, 20 Oct 2026). **New (P-94).** The Nov 23 review flagged the idea but no card exists. Dimensions are still free labels, and SCORM still gets one number.
4. **Instructive failure: the scoring mode switch rewrites authored values.** Enabling multiple scoring converts unsigned (reset) scores to +N or removes them; turning it off merges all dimensions into one (Multiple Scoring help). **R-76.** Statelessness has now held 13 years (re-verified, section 3). **Confirms P-09's limit.**

*If BranchTrack disappeared:* the clearest shipped example of a component living inside other tools' courses and reporting through a page-level event stream would be lost.

## 2. Snapshot

A hosted, no-code editor and player for branching conversation simulations, with Classes (cohort delivery) and live group sessions. Corporate L&D teams use it mostly as a module embedded in Storyline, Rise or Lectora courses.

## 3. Baseline check

Type 7 (provisional; BranchTrack set the baseline, articy:draft was scored as an adjacent tool).

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Scene graph editor | Present | No multi-select, undo or find-replace |
| Choices with feedback | Present | Feedback is the scene Message |
| Consequence scoring | Present | Named dimensions |
| Embedding plus SCORM | Present | Plus an event stream to the host |
| *Usually missing:* state | Missing | Re-verified: absent from the Oct 2026 help; Klasio (14 Oct 2026) lists only "unlimited scenario depth" |
| *Usually missing:* objectives behind dimensions | Missing | Dimensions have IDs, linked to nothing |

**Beyond the baseline:** per-choice and drop-off analytics (aggregate); account-free reviewer links; an XLSX round trip with a file-level ID check; the event stream (P-93); cohort delivery with free-text grading and per-dimension thresholds; live group sessions. No review lens exists for type 7.

## 4. Facts

- **Maturity:** live since 2013. Help center on Zammad, articles dated Mar–Oct 2026. No public changelog, though the team published changelog tooling on npm (26 Oct 2026).
- **Pricing (re-verified 29 Nov 2026):** unchanged: Free (1 sim), Professional from $83/mo (10), Team from $299/mo (50), annual only; Enterprise on request. Capterra: $999/yr. PulseSignal: no change since 8 Aug 2026. Classes help says every plan includes 10 learners, more through support; the pricing page says "pay-per-learner" without prices.
- **Reviewer limits:** still contradictory (help: 10 Free, 50 paid per sim; pricing page: "Unlimited").
- **AI:** editor AI still "currently in testing", enabled by support, unpublished credits (21 Oct 2026). The homepage claims AI "translations"; no help article documents them.
- **VPAT:** player unchanged (16 Jan 2025); a Classes report (20 Jan 2025) lists 1.2.2 captions unsupported, though Class videos now take a .vtt file.
- **Output standards:** live link and iframe (Embedly oEmbed provider), SCORM 1.2 (two variants) and 2004, HTML5, Lectora .awo, xAPI "Beta" (already listed in Aug 2019). No cmi5 or LTI.
- **Source format:** closed. API Evangelist (independent, 17 Oct 2026): "no first-party developer API, SDK, or developer portal". The vendor's LMS page mentions undocumented "proprietary APIs".
- **Stack (from code):** a SCORM client rewritten from pipwerks (`@branchtrack/scorm-client` 1.0.1, 26 Oct 2026): status, score, location, suspend data; no interactions or objectives helpers.
- **Market signals:** Capterra 4.8 (9), Software Advice newest review Feb 2024, G2 5.0 (1). ELB's current Lectora page lists BranchTrack as a "built-in tool for digital sims".

## 5. Data model

No API, schema or export file is public. The model below comes from help articles, the vendor's bridge scripts and the translation, Insights and SCORM docs.

```
Account | Team {plan, Usage & Limits; shared characters, backgrounds, themes}   [documented]
Simulation {scenario ID (checked on XLSX upload), title, live link /p/…, embed,
   public | private | archived, theme, player settings, labels, ratings on/off}  [documented]
  ScoreDimension* {name, auto ID, auto colour}  (only if multiple scoring)   [documented]
  Scene {number: creation order, immutable                                  [documented]
         character, emotion, background, text, message, show-score-with-message,
         score: signed add | unsigned reset, −999..+999  — or per-dimension signed values,
         colour (author-only), attachments, video, voice-over,
         free-text flag (exactly one outgoing link); no choices = ending}  [documented]
    Choice {position in scene (S01E01), text, target scene number}         [documented: Insights labels]
  deleted scenes/choices: retained, not copied on duplicate                [inferred from duplicating help]
  Reviewer {email, personal link, active | removed}; Comment {scene, text,
     open | resolved, never editable or deletable}                         [documented]
Translation XLSX {Scenario sheet: scene, choice, message, title texts; original column +
   empty target column; Interface sheet: player strings}; file-level scenario ID  [documented]
   per-row element keys (needed for "Unknown text elements found!")       [inferred]
Outbound host events (postMessage) {provider:'branchtrack', type, details{
   project.display_title, scene{index, emotion}, choice{content, to_node_index (0 = end),
   custom_content}, results{score, scores[{name, total_score}], path_indexes ":1:3:7:"},
   started_at, finished_at}}                                               [from vendor script; types inferred]
SCORM: index.html config {version, status, min_score, max_score}; raw + scaled score;
   status completed | passed only; sent at an ending                       [documented]
xAPI (beta): "choices and scores", free-text answers; statement shape     [documented / undocumented]
Insights (aggregate only): scene S07 {visits, emotion, score, avg time}; choice
   "S01E01 Start → S07" {count, %}; drop-off; Excel sheets Scenes & Choices, Scores  [documented]
Classes: Class → Activity {sim | PDF | video+.vtt | image | link | HTML zip | Other;
   completion score 1..999} → learner attempts {time, attempts, score, completed at}
   → play log {scene, choice, scene points, running total, time}; free-text grades;
   leaderboard with per-dimension thresholds;
   inbound {type 'branchtrack:progress', version 1, activity{score int|null, completed}, close}  [documented]
```

- **Hierarchy and relations:** flat; choice → scene is the only typed link, with no sections, sub-flows or fragments. Characters, backgrounds and themes are shared account assets.
- **Identity:** scenario ID guards translation files; scene numbers survive edits; choices are positional or text; dimensions have IDs, but every channel sends names. "Proceed at my own risk" can apply the original's file to a duplicate, which suggests element keys survive duplication (Claude's inference).
- **Versioning:** none. Autosave after 5 seconds, no undo or history; the live link serves the latest save. No outbound record carries a version (inferred), so results can't be tied to the content played.
- **Variants:** a language is a whole duplicated sim with one language setting (VPAT 3.1.2 unsupported).
- **Where design context could attach:** dimensions are ID'd records that Classes thresholds already read; an objective reference there would reach delivery without new structure (Claude's inference).

## 6. How it works

- **Authoring:** direct graph editing; the XLSX is the only bulk text surface ("translate" English to English to reword).
- **Collaboration and review:** Teams enabled by support; a sim open in a teammate's editor can't be exported; learners can rate a sim (5 stars plus text, help 18 Mar 2026).
- **QA:** yellow canvas warnings; Insights filters for low-engagement and final scenes.
- **Output:** the SCORM score range is set by editing the package's `index.html`; every re-export resets it.
- **AI:** Co-pilot drafts scenes onto the canvas, unmarked; App Copilot does admin tasks and can't create sims.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Shared characters, backgrounds, themes; sims copied |
| Updating a delivered course (and learner progress) | Live link on reload; packages re-exported |
| Localization and variants | Duplicate sim per language; XLSX overwrite |
| Identity of items and records | Scenario ID; immutable scene numbers; positional choices |
| How AI writes reach content | Directly onto the canvas, unmarked |
| How review or sign-off binds to content | Scene comments with status; no revision |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Vendor-fixed scene/choice/message schema | No setup | No sub-flows, sections or reuse inside a sim | Canvas help |
| State (added) | Stateless; the path is the memory | Graph is the whole logic | Ceiling for 13 years | Help 2026; Ganci 2015 |
| Change | One-off edits; mode toggles | Simple | Toggling multiple scoring rewrites values | Multiple Scoring help |
| Delivery | Live link and packages | Instant fixes via embeds | Packages drift; SCORM edits lost on re-export | Publishing; SCORM min/max |
| Integration (added) | One-way events out; versioned progress in | Works in any host page | Host pastes JS; names, no IDs or version | Storyline and Classes scripts |
| Design context | Displayed labels | Learners see competencies | Nothing links them; SCORM gets one number | Scoring |
| Scope | Add-on growing a delivery layer | Own cohorts and data | Second tracking world beside SCORM/xAPI | Class activities |

## 8. Reversals and removals

Checked: the Zammad help center (all categories, Mar to Oct 2026), the vendor GitHub org and npm packages, ELB Learning pages (2015 to Nov 2026), Learning Guild reviews (2015, 2019), PulseSignal price history and the homepage. No public changelog exists; Wayback captures were unreachable.

| What changed | When | Stated reason | Claude's read |
|---|---|---|---|
| **R-76 (instructive failure):** enabling multiple scoring converts unsigned (reset) scene scores to +N or removes them; disabling it merges all dimensions into one total | Documented 20 Oct 2026; introduction undated | None | Scoring semantics should be stored on each value; a mode switch should be a reviewable migration, not a lossy toggle |

Not reversals, but changes worth dating:
- **ELB bundle continues:** "included" in Authoring Suites (ELB blog, 2020) and still built-in on the current Lectora page, correcting the Nov 23 implication that it was past.
- **Score range widened** from 1–100 to −999..+999 by Aug 2019 (Learning Guild).
- **xAPI in beta for 7+ years:** listed Aug 2019, still "Beta" Oct 2026.
- **SCORM client rewritten** (Apr–Oct 2026); its README allows a `['completed', 'failed']` status pair, while help says packages never send "failed". Use in packages unverified.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | No history or undo; results carry no version | Canvas help |
| 1b | Export after every change | Live link avoids it; packages don't, and the SCORM score edit repeats each export | SCORM min/max |
| 1f | Lock-in | No API; text exits by XLSX, data by events | API Evangelist |
| 8 | Objectives sit unused | Dimension IDs and Classes thresholds are the nearest hook | Classes help |

Nothing notable on: 1c–1e, 1g, 2–7, 9, 10 (Nov 23 rows hold).

## 10. Distribution and standing

- **Channel:** embedded in incumbents (Storyline, Rise, Lectora built-in), free tier, and its own delivery layer (Classes). Independent reviews remain few after 13 years. The Nov 23 hypotheses stand; Classes, tracking outside SCORM, pulls the add-on toward platform scope (Claude's read).

## 11. What users say

- **New:** fast complex scenarios and time-saving Lectora integration, but cost "prohibitive" (Software Advice, Feb 2024); a "Your browser is really old" warning inside a Rise embed (E-Learning Heroes, Jun 2022). Nov 23 findings still hold.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-93, P-94 (new). Extends R-18 (counter-case), P-83, P-25 (file-level vs row-level base check). Confirms P-09, P-19. Adds R-76.
- **Pitfalls to avoid:** choice identity by position or text; result channels keyed by names; scoring modes that rewrite values; package settings lost on re-export.
- **Feature scope candidates:**
  - NEW: Versioned, two-way event contract for embedded components, carrying stable scene, choice and dimension IDs and the content revision · Later, designed for in v1 · BranchTrack's is one-way and name-keyed.
  - Score dimensions bound to objectives, reported per dimension (kept) · Later, designed for in v1 · dimensions have IDs and gate Classes, yet channels send names or one total.
  - NEW: Scoring semantics (add vs set) stored per value; mode changes as reviewable migrations · Later, ships with branching · R-76.
- **ADR candidates:**
  - NEW: Embedded-component result contract (events, IDs, revision, direction, versioning) · Tool · P-93.
  - Decision-path records keyed to stable IDs (kept) · Armature · scene IDs are stable here, choices positional.
- **Open questions (new evidence):** *Build branching natively or integrate through embeds and a result channel?* The best-documented channel in this niche is a one-way sample script, with no API. *Competitive thesis:* ELB still bundles it; Classes grows a delivery layer.

## 13. Gaps

- No hands-on access, package unzip or LRS capture. Unverified: xAPI verbs and activity IDs; XLSX row keys; scene numbers in duplicates; comments after scene deletion; whether packages call BranchTrack servers.
- The event schema is inferred from the vendor's Storyline script, which reads three named scores; whether more are sent is unknown.
- AI translation, "proprietary APIs", AI credit and Classes prices are undocumented.
- Wayback was blocked, so pricing before Aug 2026 and removed help articles couldn't be checked.

## 14. Sources

Opened 2026-11-29 (new):
- [Adjust SCORM min & max scores (help, 20 Oct 2026)](https://branchtrack.zammad.com/help/en-us/8-branchtrack-advanced-code-and-advanced-reporting/26-adjust-scorm-min-max-scores)
- [How to begin using BranchTrack (category)](https://branchtrack.zammad.com/help/en-us/3-how-to-begin-using-branchtrack)
- [Before you begin (help, 16 Mar 2026)](https://branchtrack.zammad.com/help/en-us/3-how-to-begin-using-branchtrack/3-before-you-begin)
- [Profile, account and Teams (help, 19 Oct 2026)](https://branchtrack.zammad.com/help/en-us/3-how-to-begin-using-branchtrack/4-profile-account-and-teams)
- [Navigating the simulation canvas (help, 19 Oct 2026)](https://branchtrack.zammad.com/help/en-us/3-how-to-begin-using-branchtrack/5-navigating-the-simulation-canvas)
- [Ratings & Feedback (help, 18 Mar 2026)](https://branchtrack.zammad.com/help/en-us/7-going-beyond-the-basics/17-ratings-feedback)
- [BranchTrack Classes advanced (category)](https://branchtrack.zammad.com/help/en-us/10-branchtrack-classes-advanced)
- [How to add JavaScript to Storyline to send completion & score to Classes (help, 20 Oct 2026)](https://branchtrack.zammad.com/help/en-us/10-branchtrack-classes-advanced/29-how-to-add-javascript-to-articulate-storyline-to-send-completion-score-to-classes)
- [Class activities (help, 20 Oct 2026)](https://branchtrack.zammad.com/help/en-us/10-branchtrack-classes-advanced/30-class-activities)
- [Welcome to BranchTrack Classes (help, 20 Oct 2026)](https://branchtrack.zammad.com/help/en-us/9-branchtrack-classes-101/31-welcome-to-branchtrack-classes)
- [Points, grading and the Leaderboard (help, 20 Oct 2026)](https://branchtrack.zammad.com/help/en-us/9-branchtrack-classes-101/34-points-grading-and-the-leaderboard)
- [Accessibility Report (WCAG 2.2), Classes (20 Jan 2025)](https://branchtrack.zammad.com/help/en-us/8-branchtrack-advanced-code-and-advanced-reporting/24-branchtrack-accessibility-report-wcag-2-2-classes)
- [BranchTrack + your LMS (vendor)](https://www.branchtrack.com/platform/branchtrack-your-lms)
- [BranchTrack on GitHub (org)](https://github.com/branchtrack)
- [scorm-client README and package.json (raw)](https://raw.githubusercontent.com/branchtrack/scorm-client/master/README.md)
- [@branchtrack/scorm-client (npm registry)](https://registry.npmjs.org/@branchtrack%2fscorm-client)
- [changelog-tools README (raw)](https://raw.githubusercontent.com/branchtrack/changelog-tools/master/README.md) and [@branchtrack/changelog-tools (npm registry)](https://registry.npmjs.org/@branchtrack%2fchangelog-tools)
- [api-evangelist/branchtrack: independent third-party API profile (scored 17 Oct 2026)](https://github.com/api-evangelist/branchtrack)
- [BranchTrack Embed Provider (Embedly)](http://embed.ly/provider/branchtrack)
- [Lectora product page (ELB Learning)](https://products.elblearning.com/create-learning/lectora)
- [eLearning Brothers all-in-one authoring suites (BusinessWire, 2 Jun 2020)](https://businesswire.com/news/home/20200602005121/en/eLearning-Brothers-Disrupts-Industry-All-in-One-Authoring-Suites)
- [BranchTrack price change history (PulseSignal, checked 27 Nov 2026)](https://getpulsesignal.com/changes/branchtrack)
- [BranchTrack pricing (Capterra)](https://www.capterra.com/p/150849/BranchTrack/pricing/)
- [BranchTrack reviews (Software Advice UK)](https://www.softwareadvice.co.uk/software/32190/branchtrack)
- [Best scenario-based learning software in 2026 (Klasio, 14 Oct 2026)](https://klasio.com/blog/16144/scenario-based-learning-software)
- [Error message when embedding a site via iframe (E-Learning Heroes, Jun 2022)](https://community.articulate.com/discussions/rise-360/error-message-warning-when-embedding-a-site-via-iframe)
- [Limitations of the Rise scenario block (E-Learning Heroes)](https://community.articulate.com/discussions/discuss/limitations-of-the-rise-scenario-block-for-building-branching-scenarios/430628/replies/430640)

Re-opened and re-verified 2026-11-29 (first opened 2026-11-23): [Knowledge Base](https://branchtrack.zammad.com/help/en-us); [Building simulations (category)](https://branchtrack.zammad.com/help/en-us/1-building-simulations-in-branchtrack); [Going beyond the basics (category)](https://branchtrack.zammad.com/help/en-us/7-going-beyond-the-basics); [Code and advanced reporting (category)](https://branchtrack.zammad.com/help/en-us/8-branchtrack-advanced-code-and-advanced-reporting); [AI Copilot (category)](https://branchtrack.zammad.com/help/en-us/12-branchtrack-ai-copilot); [The Classes platform (category)](https://branchtrack.zammad.com/help/en-us/2-the-classes-platform); [Classes 101](https://branchtrack.zammad.com/help/en-us/9-branchtrack-classes-101); [Creating your first sim and the canvas](https://branchtrack.zammad.com/help/en-us/5-content-structure-and-visuals/6-creating-your-first-sim-and-getting-to-know-the-simulation-canvas); [Scene views and simulation texts](https://branchtrack.zammad.com/help/en-us/5-content-structure-and-visuals/7-scene-views-and-simulation-texts); [Insights](https://branchtrack.zammad.com/help/en-us/6-dashboard-interfaces-and-delivery/14-insights); [Publishing and exporting](https://branchtrack.zammad.com/help/en-us/6-dashboard-interfaces-and-delivery/15-publishing-and-exporting-a-simulation); [Duplicating a simulation](https://branchtrack.zammad.com/help/en-us/6-dashboard-interfaces-and-delivery/40-duplicating-a-simulation); [Translating your simulation](https://branchtrack.zammad.com/help/en-us/7-going-beyond-the-basics/18-translating-your-simulation); [Free text answers](https://branchtrack.zammad.com/help/en-us/7-going-beyond-the-basics/20-free-text-answers); [Review & Comment](https://branchtrack.zammad.com/help/en-us/7-going-beyond-the-basics/21-review-comment); [Scoring](https://branchtrack.zammad.com/help/en-us/7-going-beyond-the-basics/22-scoring); [Multiple scoring](https://branchtrack.zammad.com/help/en-us/7-going-beyond-the-basics/23-multiple-scoring); [Accessibility report, simulation player](https://branchtrack.zammad.com/help/en-us/8-branchtrack-advanced-code-and-advanced-reporting/25-branchtrack-accessibility-report-wcag-2-2-simulation-player); [Sending simulation results to Storyline variables](https://branchtrack.zammad.com/help/en-us/8-branchtrack-advanced-code-and-advanced-reporting/58-sending-simulation-results-to-storyline-variables); [Copilot capabilities](https://branchtrack.zammad.com/help/en-us/12-branchtrack-ai-copilot/43-copilot-capabilities); [AI features in the editor](https://branchtrack.zammad.com/help/en-us/12-branchtrack-ai-copilot/49-ai-features-in-the-branchtrack-editor); [Homepage](https://www.branchtrack.com); [Pricing](https://www.branchtrack.com/pricing); [G2](https://www.g2.com/products/BranchTrack/reviews); [Learning Guild, Aug 2019](https://www.learningguild.com/?p=6698); [ELB blog, Aug 2020](https://blog.elblearning.com/using-branchtrack-create-branching-scenarios); [ELB FAQs](https://knowledgebase.elblearning.com/branchtrack-faqs).

Opened 2026-11-23 (Nov 23 review, kept): [Content, structure and visuals (category)](https://branchtrack.zammad.com/help/en-us/5-content-structure-and-visuals); [Dashboard, interfaces and delivery (category)](https://branchtrack.zammad.com/help/en-us/6-dashboard-interfaces-and-delivery); [Brand your simulation](https://branchtrack.zammad.com/help/en-us/5-content-structure-and-visuals/10-brand-your-simulation); [Player settings](https://branchtrack.zammad.com/help/en-us/5-content-structure-and-visuals/51-player-settings-and-customization); [Make your Storyline better with BranchTrack](https://branchtrack.zammad.com/help/en-us/8-branchtrack-advanced-code-and-advanced-reporting/27-make-your-articulate-storyline-better-with-branchtrack); [Capterra](https://www.capterra.com/p/150849/BranchTrack/); [eLearning Industry](https://elearningindustry.com/reviews/branchtrack); [Gust](https://gust.com/companies/branchtrack); [CB Insights](https://www.cbinsights.com/company/branchtrack/people); [Learning Guild, Apr 2015](https://www.learningguild.com/articles/toolkit-branchtracksimple-and-very-effective); [How we built a customer simulation (ELH, Nov 2013)](https://community.articulate.com/discussions/how-we-built-a-customer-simulation); [BranchTrack in Storyline 360 web object (ELH)](https://community.articulate.com/discussions/discuss/end-of-slide-using-a-non-timed-webobject-using-branchtrack-in-storyline-360/463365); [BranchTrack total score (ELB community, Feb 2018)](https://community.elblearning.com/topics/branchtrack-total-score-165e45bf); [BranchTrack in Lectora Online (ELB)](https://knowledgebase.elblearning.com/branchtrack-lectora-online); [Twine makes branching scenarios easier (Christy Tucker, 2022)](https://www.christytuckerlearning.com/twine-makes-branching-scenarios-easier/); [Best scenario-based learning software (Docebo, Sep 2026)](https://www.docebo.com/learning-network/blog/best-scenario-based-learning-software/).

Failed: Wayback Machine (WebFetch "site blocked"; archive.org availability and CDX APIs returned nothing from the shell); github.com/branchtrack/scorm-client page (rate limited; raw files used); scorm-client `src/index.js` and `CHANGELOG.md` (404 at guessed paths); website-bw6.pages.dev (a search hit that turned out unrelated). No xAPI statement documentation found in any search.
