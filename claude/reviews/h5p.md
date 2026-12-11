Snapshot as of 2026-12-06. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#20e62db6-dcec

# Review: H5P

H5P (H5P Group AS, Norway; open source core with H5P.com SaaS; owned by D2L since Jul 2024) · as of 2026-12-06 · reviewer Claude · **Full** · tool type: 3. Courseware platforms (as queued; really a packaged interaction format embedded across hosts); Interactive Video also scored against the unbaselined "Interactive video and immersive" type, Branching Scenario against type 7 · basis: desk research plus source code (six H5P repos cloned at HEAD, Dec 2026; Moodle `mod_h5pactivity` schema), hands-on no, Amos's notes no · 49 sources opened (42 web pages, 6 repos, 1 raw schema file) · **evidence tier: A** (code and spec; vendor release notes; Capterra, G2, university and LMS-admin notices)

**Expected idea:** packaged interaction types embedded across LMSs: reach without a course model. · **Held?** Yes, and the stronger finding sits underneath it: each interaction type is a semantically versioned library whose content migrates forward through chained upgrade functions. · **Matches queue description?** Partly. It is not a courseware platform: there is no course, section or unit. The nearest thing is a compound type (Interactive Book, Course Presentation, Question Set) that nests other types.

## 1. What's different here

1. **Versioned content-type schemas with chained content upgrades.** Every content type is a library with major.minor.patch versions. Upgrade scripts may not be introduced in a patch release; they ship in patch 0 of a new minor or major (developer docs, "Content upgrade"). A minor or major release ships `upgrades.js`: functions keyed by major and minor that rewrite stored parameters (and optionally metadata, as IV's 1.20 step does) into the new shape. Core chains them, then recurses into every nested `library` field (from code: `h5p-content-upgrade-process.js`). They run as an admin bulk job, or the editor runs them on save (`h5peditor-editor.js`). Interactive Video has 12 steps from 1.1 to 1.28, for example splitting `preventSkipping` into a three-way mode and renaming an l10n key while keeping the translated value. **New (P-142).** The library has deprecation without migration (P-50, Xerte), one-off model migrations (P-115), an adapting import from older model versions (R-54, Scenari) and a single schema 1.0→1.1 migration (R-88), but no card for per-type schema versions with chained upgrade functions.
2. **Identity is minted during migration, at random.** `subContentId`, a UUID on each nested library instance, was added by the IV 1.5, Course Presentation and Question Set upgrades using `Math.random()` (from code). So the same old package upgraded on two sites gets different sub-item IDs (Claude's inference). Paste and library swap delete the ID and the editor re-mints it; upload keeps it. **Extends P-83 / R-18.**
3. **Reach through a host framework interface, not a package standard.** Each PHP host (Drupal, WordPress, Moodle core; H5P.com, delivered over LTI) implements one integration interface, `H5PFrameworkInterface`, for storage, library registry and user data (from code); Lumi's Node library reimplements the same contract. Hosts install types from a shared Hub. **New (P-143)**, close to P-93 and P-37. The cost: each host shapes results and state its own way (Claude's inference, from the Moodle schema).
4. **Instructive failure: every save wipes learner state.** When content parameters are re-filtered after a save, core calls `resetContentUserData`, which resets user data flagged to invalidate on change (including the resume `state`), and returning learners see "This content has changed since you last used it. You'll be starting over" (from code). Installing or updating a library clears the filtered cache for all content using it, so by the same path a library update likely resets state too (Claude's inference from code). State is keyed to content ID plus `subContentId`, not to a revision, so a blanket reset is the only safe rule (Claude's inference). **Extends P-38** (counter-model, like tessera).

*If H5P disappeared:* we would lose the one widely deployed example of per-component schema versioning with content-transforming upgrade functions run across nested content.

## 2. Snapshot

An open-source HTML5 interaction format with 50+ content types and a forms editor, built into Moodle (since 3.9), plugged into Drupal and WordPress, and sold as H5P.com over LTI. Teachers in higher education and K-12 use it to add single activities to LMS pages, Pressbooks and websites, not to build whole courses.

## 3. Baseline check

Type 3, courseware platforms.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Fixed content hierarchy | Missing (course level) | No course model. Nesting goes one compound type deep through `library` fields |
| Hosted delivery or LTI with grade passback | Present | H5P.com LTI with gradebook entry; Moodle core activity grades |
| Open or exportable source | Present | `.h5p` zip: `h5p.json` + `content/content.json` + libraries (MIT core libraries) |
| Question banks with selection; attempt policies | Partial | Question Set `randomQuestions` + `poolSize`; attempt policies belong to the host (Moodle `grademethod`) |
| Learner analytics | Partial | H5P.com reports (drill-down a paid add-on); otherwise whatever the host keeps |
| *Usually missing:* designer-friendly editing | **Present** | Forms editor; Capterra ease 4.6 (15 reviews) |
| *Usually missing:* SCORM | Missing | xAPI events to the host only |
| *Usually missing:* rationale | Partial | Free-text `authorComments` ("for the editor of the content") and a `changes[]` log {date, author, log} on content and every sub-item |
| *Watch:* attempts carry content revision | Missing | State reset on save; Moodle results keyed by `subcontent` with no revision |

**Beyond the baseline:** P-142, P-143; host-set theme tokens (82 distinct `--h5p-theme-*` variables, Feb 2026; P-07); `common: true` fields shared by all instances of a library within one content (spec).

**Interactive video and immersive (against Claude's CenarioVR prior):** timeline interactions with pause, 18 card and question types and per-interaction xAPI are present. Captions are present (`textTracks` with kind and `srcLang`), contrary to the prior. 360° is a separate type (Virtual Tour). Localization and objectives are missing, as predicted. Beyond the prior: per-interaction adaptivity (`correct`/`wrong` → `seekTo`, opt-out, message; `requireCompletion`), skip prevention modes, time-keyed bookmarks and end screens. With CenarioVR, Claude proposes the type (section "For the main session").

**Type 7 (Branching Scenario):** graph editor and choices with feedback present. Scoring is partial: three modes on one dimension, with max score computed by enumerating every path (`scoring.js`). Embedding is present and SCORM missing. **No state** (no variables). Node identity is positional: `nextContentId` is an array index, and -1 means end.

*Lens:* type 3 has none. Depth went to the content model, identity and change history.

## 4. Facts

- **Maturity:** first release 25 Jan 2013 (Wikipedia); H5P.com launched 1 Aug 2018; D2L bought H5P Group (about 30 staff) on 9 Jul 2024 for US$25.6M plus up to US$7.4M earnout (D2L release). Core commits 4 Dec 2026; IV 1.28.39 on 2 Dec 2026.
- **Pricing (h5p.com, Dec 2026):** Pro, Premium (Smart Import, Layout Builder), two Enterprise tiers (API access); no published prices.
- **Adoption (vendor):** "millions" in 50+ countries (Jul 2024); WordPress plugin 40,000+ installs.
- **Output:** `.h5p`, iframe/div embed, xAPI events; no SCORM or cmi5.

## 5. Data model

From code (h5p-php-library, h5p-editor-php-library, IV, BS, CP and QS repos at HEAD, Dec 2026), the semantics spec (h5p.org) and the Moodle 5.x schema.

```
Library {machineName, major.minor.patch, runnable, coreApi, preloadedDependencies[],
         editorDependencies[], semantics.json, upgrades.js, language/xx.json}   [from code]
  rule: no upgrade script in a patch; minor/major may ship upgrade hooks        [documented]
.h5p package = h5p.json {title, language, mainLibrary, embedTypes,
               preloadedDependencies[], metadata…} + content/content.json + libraries/ [from code]
Content (host row) {id: host-local integer, library M.m, params JSON, filtered,
                    slug, metadata}                                              [from code]
  Metadata {title, a11yTitle, authors[], source, license, licenseVersion,
            licenseExtras, yearFrom/To, changes[{date, author, log}],
            authorComments, defaultLanguage}  — on content AND each sub-item     [from code]
  params: tree typed by semantics: text|number|boolean|select|group|list|
          image|video|audio|file|library                                         [documented]
    library field instance {library "H5P.X M.m", params, subContentId UUID?, metadata} [from code]
  l10n group: UI strings copied into params from language/xx.json at authoring [from code]
Interactive Video params:
  video{files, startScreenOptions, textTracks{videoTrack[{label, kind, srcLang, track}]}}
  assets{interactions[{duration{from,to}, pause, displayType, x,y,w,h,
           action: library(18 types) + subContentId,
           adaptivity{correct{seekTo, allowOptOut, message}, wrong{…}, requireCompletion},
           goto{timecode|url}}],
         bookmarks[{time,label}], endscreens[{time,label}]}
  summary{task: H5P.Summary, displayAt}; override{preventSkippingMode none|forward|both…} [from code]
Branching Scenario params:
  content[{type: library(7 types), nextContentId: array index | -1, feedback{endScreenScore},
           forceContentFinished, contentBehaviour}]; endScreens[]; 
  scoringOptionGroup{static-end-score|dynamic-score|no-score, includeInteractionsScores}; no variables [from code]
User data {contentId, subContentId|0, dataId "state", data, invalidate-on-change}
  invalidate-flagged rows reset for all learners when params are re-filtered
  (after a save; likely also after a library update)                            [from code; inferred]
xAPI statement: object.id = host content URL [+ "?subContentId=" UUID];
  extensions h5p-local-content-id, h5p-subContentId; context.parent = parent URL;
  context.category = "http://h5p.org/libraries/H5P.X-M.m"                        [from code]
Moodle mod_h5pactivity: attempts{attempt, rawscore, maxscore, scaled, duration,
  completion, success} → attempts_results{subcontent, interactiontype, description,
  correctpattern, response, additionals, rawscore, maxscore}                     [from code, Moodle main]
OER Hub item {content_hub_id, publisher, level, disciplines, keywords, licence;
              H5P-reviewed before listing}                                       [from code; documented]
```

- **Identity:** the top level is host-local (row ID and URL), so a re-upload or another host is a new xAPI activity. Sub-item UUIDs survive upload but not paste or swap. Interactions are list positions, bookmarks time-keyed, branching nodes array indexes.
- **Versioning:** only the library is versioned (it travels in each statement's `category`); content has no revision and no record of upgrades run.
- **Variants:** none; a language is a copy (forum, 2017, 2023). Library language files translate editor labels and default UI strings, which are frozen into each content's `l10n` params.
- **Design context hook:** per-sub-item metadata; an objective reference could sit beside the licence, and xAPI already names each sub-item (Claude's inference).
- **Enables** schema evolution and nesting; **prevents** cross-host identity, course structure, and results tied to what a learner saw.

## 6. How it works

- **Authoring:** forms generated from semantics, plus widgets (IV timeline, BS graph, a Question Set textual editor). Reuse is by same-site clipboard (IDs stripped), `.h5p` download, or the OER Hub (copy with attribution, H5P-reviewed; "available to everyone" on H5P.com and the Moodle plugin, WordPress "coming soon", apparently since Jan 2026). Moodle's "Link to the file" aliases content-bank items live, with no pin (Monash guide; MDL-68873).
- **Design context:** licence and attribution, free-text author comments, a manual changelog. **Collaboration and review:** none in core.
- **QA:** a semantics validator on save. A per-type accessibility table (WCAG 2.2 AA for new-look types, 2.1 AA for others, whose reviews predate a 2026 ACR audit; undated page) marks 15 types "Not recommended" ("not actively fixing problems").
- **AI:** Smart Import (H5P.com Premium, Jun 2023): source → editable transcript → extracted concepts the author unticks → chosen types → editable drafts (PCC guide, Jun 2026). It got "improved … underlying AI infrastructure" in Jul 2026 and a two-step flow in Aug 2026. No model named, no provenance, and the unticked concepts aren't kept as objectives.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copies don't change. A Moodle content-bank alias updates live with no version |
| Updating a delivered course (and learner progress) | Edit in place; every learner's saved state resets; attempts are kept, keyed by sub-item |
| Localization and variants | Library UI strings per language; content language is a copy |
| Identity of items and records | Host-local content ID + URL; random sub-item UUIDs re-minted on paste; positional nodes |
| How AI writes reach content | Smart Import creates new content drafts; no edits to existing content |
| How review or sign-off binds to content | None; OER Hub moderation only |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Scope | One activity per package | Embeds anywhere | No course or objective model | Spec |
| Schema change | Semver per type, forward-only hooks | Old content still runs | Irreversible; random IDs; no upgrade record | `upgrades.js` |
| Delivery | Host interface over package standard | Many hosts, no SCORM | Results differ by host; integrations decay | Moodle schema; forum |
| Reuse | Copy; live link only in Moodle | Licence-safe | Drift, or aliases with no pin | Code; Monash |
| Change | Theme as host rules; edits one-off | Branding without touching content | Any edit resets every learner | `h5p.js` |

## 8. Reversals and removals

- **R-137, h5p.org hosting narrowed:** embed limited from Dec 2019; Timeline gone by May 2020; content-loss warnings by Mar 2021; 3 creatable types by Dec 2023. Stated reason: server load, and "not able to provide free hosting, only free software" (staff, 2021, 2023). Claude's read: free hosting of an embeddable format drew production traffic, so hosting became H5P.com.
- **R-138, Moodle moves from the vendor plugin to core:** core since 3.9; `mod_hvp` 1.27.3 (28 Jan 2026) lists Moodle up to 4.5, and a Moodle 5 breakage thread (Apr 2025 to Apr 2026) has no team reply. Universities block new plugin activities (TUNI 16 Jun 2026; DigiCampus Dec 2025) and expect old ones to fail (2026–2027). Moodle HQ's migration tool copies results but drops unfinished attempts. Stated reasons: uncertain plugin future, gradebook integration, reuse. Claude's read: P-143's reach lasts only as long as each integration is maintained.
- **Lineage:** Column renamed Pages (Jul 2025); old Hub API frozen (Feb 2026); "Not recommended" types stay selectable (IV still offers Questionnaire).
- Checked: h5p.org and help.h5p.com release notes (2023–2026), forum threads, repo HEADs (shallow, so upgrade steps are undated), Moodle plugin directory.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1f | Lock-in | Open format, but it needs an H5P host to run; no SCORM | Code; Articulate forum |
| 1c | No CSS-like styling | Host-set theme tokens and density, live at render | Theme CSS; Feb 2026 post |
| 2 | No single editable format for a whole course | Single format per activity, none for the course | Spec |
| 7 | Exported assets not editable | `.h5p` re-imports fully editable | Code |
| 9 | QA manual | Per-type accessibility table; no checks in the editor | help.h5p.com |

Nothing notable on: 1a, 1b, 1d, 1e, 1g, 3, 4, 5, 6, 8, 10.

## 10. Distribution and standing

- **Channel:** embedded in incumbents (Moodle core, Pressbooks; D2L-owned), free tier, SaaS over LTI. Claude's hypothesis: free, built into Moodle, single activities in minutes; reach now depends on integrations (R-138) and an LMS vendor's stewardship.

## 11. What users say

Praise: ease, variety, free Moodle embedding (Capterra 4.8 from 15, Apr 2022 to Mar 2026). Complaints: weak tracking (Oct 2024), host dependence and hard-to-diagnose integration failures (2022–2023), no PowerPoint import, too little control over settings and grading (G2, 45 reviews). WordPress reviewers report regressions since 1.17 (Mar 2026).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-142, P-143; extends P-38, P-83, P-07, P-50, P-01, P-94, P-05; R-137, R-138.
- **Pitfalls:** random IDs minted in migration; host-local identity; resetting every learner on any edit; translation by copy; lifecycle status only on a help page.
- **Feature scope:** component schema version plus deterministic, logged upgrade functions · v1. Sub-item IDs that survive copy (with lineage) · v1. Content language as a variant · Later, designed for in v1.
- **ADR candidates:** component schema versioning and migration records · Armature. Host-independent content identity for xAPI · Armature.
- **Open questions:** evidence for *build interactions natively or integrate?*: H5P gives a stable xAPI shape at scale, but no objectives or revision, and its integrations decay.

## 13. Gaps

- No hands-on use, no `.h5p` file opened (structure from validator code), no LRS capture. Upgrade steps undated (shallow clones).
- Smart Import's models and "multilingual content generation" are undocumented; OER Hub update propagation unverified; content-bank linking seen only in an institution guide and a tracker issue (docs.moodle.org failed).

## 14. Sources

All accessed 2026-12-06 unless noted.
- Code: [h5p-php-library](https://github.com/h5p/h5p-php-library) (`h5p.classes.php`, `h5p-metadata.class.php`, `js/h5p.js`, `js/h5p-x-api-event.js`, `js/h5p-content-upgrade-process.js`, `styles/h5p-theme-variables.css`); [h5p-editor-php-library](https://github.com/h5p/h5p-editor-php-library); [h5p-interactive-video](https://github.com/h5p/h5p-interactive-video); [h5p-branching-scenario](https://github.com/h5p/h5p-branching-scenario); [h5p-course-presentation](https://github.com/h5p/h5p-course-presentation); [h5p-question-set](https://github.com/h5p/h5p-question-set); [Moodle mod_h5pactivity install.xml](https://raw.githubusercontent.com/moodle/moodle/main/public/mod/h5pactivity/db/install.xml)
- [Semantics Definition (h5p.org)](https://h5p.org/semantics); [Content upgrade (h5p.org developer docs)](https://h5p.org/documentation/developers/content-upgrade) (added by verifier)
- [H5P.org Embed Option to be Limited (Dec 2019)](https://h5p.org/node/674300); [Timeline missing (May 2020)](https://h5p.org/node/869506); [Warnings for h5p.org content (Mar 2021)](https://h5p.org/node/1121087); [Limited Content Options (Dec 2023)](https://h5p.org/node/1467182); [h5p.org forum](https://h5p.org/forum)
- [Deprecated Content Types do NOT upgrade automatically (Aug 2021)](https://h5p.org/node/1207175); [Moodle 5 mod_hvp Plugin (2025–2026)](https://h5p.org/node/1528682); [mod_hvp versions](https://moodle.org/plugins/mod_hvp/versions?lang=it); [tool_migratehvp2h5p](https://moodle.org/plugins/tool_migratehvp2h5p); [H5P migration tool (Moodle docs)](https://docs.moodle.org/en/H5P_migration_tool); [TUNI notice (2 Jun 2026)](https://moodle.tuni.fi/mod/forum/discuss.php?d=1429763); [DigiCampus notice (4 Jul 2025)](https://digicampus.fi/mod/forum/discuss.php?d=149970); [Yet another "what tool" question (Dec 2023)](https://h5p.org/node/1467936)
- [How to translate content (Jan 2023)](https://h5p.org/node/1345598); [Maintaining translated content (2017–2018)](https://h5p.org/node/45911); [H5PTranslator](https://github.com/michaelmunz/H5PTranslator); [Lumi H5P-Nodejs localization](https://lumieducation.github.io/H5P-Nodejs-library/documents/Advanced_usage.Localization.html)
- [June 2023 Release Note](https://h5p.org/node/1401449); [PCC Smart Import guide (Jun 2026)](https://www.pcc.edu/instructional-support/tools/h5p/h5p-smart-import-guide/); [Northampton Smart Import trial (Nov 2023)](https://blogs.northampton.ac.uk/learntech/?p=8441); [Release Note Jul 2025](https://help.h5p.com/hc/en-us/articles/28590179757597-Release-Note-July-2025); [Release Note Jul 2026](https://help.h5p.com/hc/en-us/articles/37276060186781-Release-Note-July-2026); [Release Note Aug 2026](https://help.h5p.com/hc/en-us/articles/38478563354781); [New Layout Experience Coming Soon (3 Jul 2025)](https://h5p.org/node/1536286); [Say Hello to H5P's New Layout Experience (4 Jul 2025)](https://h5p.org/node/1536477); [A Fresh Look for Open Source H5P (18 Feb 2026)](https://h5p.org/node/1555998)
- [H5P.com](https://h5p.com); [The H5P OER Hub](https://h5p.org/content-hub); [Reuse content](https://h5p.org/node/442225); [Monash: embed from content bank](https://www.monash.edu/learning-teaching/TeachHQ/moodle/h5p/how-to/embed-an-h5p-activity-from-your-content-bank); [MDL-68873](https://tracker-old.moodle.org/browse/MDL-68873)
- [D2L all in on H5P (9 Jul 2024)](https://h5p.org/status-update-july-2024); [D2L acquires H5P Group (newswire, 9 Jul 2024)](https://newswire.ca/news-releases/d2l-acquires-global-saas-learning-solution-h5p-group-837005041.html); [H5P (Wikipedia)](https://en.wikipedia.org/wiki/H5P)
- [H5P content type accessibility (help.h5p.com)](https://help.h5p.com/hc/en-us/articles/7505649072797); [Penn State H5P accessibility (Jan 2024)](https://accessibility.psu.edu/multimedia/h5p)
- [Capterra H5P reviews](https://www.capterra.com/p/235235/H5P/reviews); [G2 H5P reviews](https://www.g2.com/products/H5P/reviews); [WordPress plugin page](https://wordpress.org/plugins/h5p/); [Articulate forum: Storyline export to H5P](https://community.articulate.com/discussions/articulate-storyline/storyline-export-to-h5p-h5p-replacing-scorm); [LessonKit H5P capability map](https://lessonkit.readthedocs.io/en/latest/project/h5p-capability-map.html); [NC State: WeVideo PlayPosit](https://teaching-resources.delta.ncsu.edu/playposit)

Failed: docs.moodle.org/500/en/H5P and docs.moodle.org/503/en/Content_bank (client errors).
