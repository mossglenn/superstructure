Snapshot as of 2026-12-07. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#00d73365-df38

# Review: Adapt (Adapt Learning: adapt_framework and the Adapt authoring tool)

Adapt (Adapt Learning open-source project; founded by Kineo, with Learning Pool and Sponge; maintained mostly by Kineo staff) · as of 2026-12-07 · reviewer: Claude · **Full** · tool type: queued as 3. Courseware platforms; fits type 1 (block/rapid authoring) better, see section 3 · basis: desk research plus source code (adapt_framework with full commit history; legacy adapt_authoring and the modular adapt-authoring with full histories; eight plugin repos and adapt-migrations; three adapt-authoring-* npm tarballs), hands-on no, Amos's notes no · 43 sources opened (29 web pages and PDFs, 13 repos, 1 npm registry set) · **evidence tier: A** for the data model, migrations and activity (code and git history); B–C for governance and users (project pages, 2014–2017 trade press, thin independent reviews)

**Expected idea:** An open JSON course model (course, content objects, articles, blocks, components) and why a volunteer open-source model stalled. · **Held?** Partly. The JSON model is real, open and still maintained (last core commit 4 Dec 2026; latest core release 6.85.2, 2 Nov 2026). "Volunteer" is wrong: governance trades vendors' staff time for brand and leads, and Kineo staff wrote most recent commits. What stalled is the **authoring tool**, not the framework. The modular rewrite ran from 2018, never reached 1.0, and was archived on 30 Sep 2026. · **Matches queue description?** Partly. It is not a courseware platform: no hosting, no LTI, no analytics. It is a course runtime plus build tool that outputs SCORM packages, plus a web editor.

## 1. What's different here

1. **Content migrations as tested, journaled transactions over the whole course (Extends P-142; retagged from New by verification, since P-142 already covers per-component, version-keyed content upgrade steps chained forward).** Since framework 5.43.0 (17 Mar 2025), each plugin ships `migrations/vN.js` files written in a small DSL (adapt-migrations, written at Kineo, first commit 8 Jun 2023). Each `describe` task has:
   - **where** steps: semver predicates over the plugins installed before and after (`whereFromPlugin`, `whereToPlugin`), plus a content predicate (`whereContent`);
   - **mutate** steps;
   - **check** steps, which run on frozen data and throw if the change didn't land;
   - **plugin steps** (`updatePlugin`, `addPlugin`, `removePlugin`), which advance the recorded plugin set;
   - **fixtures** in the same file (`testSuccessWhere`, `testStopWhere`, `testErrorWhere`), run by `grunt migration:test`.

   The flow is `migration:capture` (plugin versions plus all content, per language), then a plugin update, then `migration:migrate`. Passes repeat until no pending task applies or a pass changes nothing; each task runs at most once. Every write goes through a Proxy journal: a failing task is undone to its own start, and the whole pass it ran in is then rolled back; the journal is printed (from code, `lib/Task.js`). The eight cloned plugins carry 31 files with 99 tasks. The modular authoring tool ran the same scripts in memory on course import by default (`migrateCourseData`, `migrateContent = true`, skipped on dry runs; from code). Against H5P's chained `upgrades.js` (P-142), this adds three things: rollback on error, tests shipped with each step, and steps keyed to the installed plugin set rather than one type's version chain, which allows migrations across plugins (the README's quickNav → pageNav example). Limits: forward only; the journal is a log, not a record kept on the content; plugins default to `"*"` in `adapt.json`, so the "from" set is whatever was installed.
2. **Heading levels computed from the hierarchy by relative rules (New, P-151).** `config.json` holds `_ariaLevels` such as `_article: "@page+1"` and `_component: "@block+1"`. Core `a11y.ariaLevel` walks up the ancestors and adds one only where an ancestor has a `displayTitle` or an explicit `_ariaLevel`. So untitled articles and blocks don't open gaps in the heading outline, and any item can override its level (from code; `_ariaLevels` added Feb 2018 with absolute numbers per type; the relative rules and the title-aware ancestor walk arrived in Jul 2022: core "Automated aria levels" #146, 4 Jul 2022, and framework config switched to relative strings, #3319, 28 Jul 2022). This is a behaviour rule for accessibility semantics, not a style. Authors never set heading levels, yet the outline stays valid when they add or remove titles. It extends the "behaviour as rules" half of P-07.
3. **One course JSON that is both the editable source and part of the published package (Confirms P-39; Extends P-90).** `src/course/<lang>/*.json` is copied into the build, so a published package carries an editable course that the authoring tools re-import. Languages are whole folders. `grunt translate:import` copies the master folder and overwrites only fields whose plugin schema says `"translatable": true`, so `_id`s are shared across languages (from code). The Language Picker can switch language mid-course. `_restoreStateOnLanguageChange` defaults to false, in which case "all tracking data will be cleared" on a switch; authors are advised to set it true only "if all course languages have exactly the same structure", otherwise "some loss of tracking data will occur" (plugin README). Equivalence by a copied `_id` is P-90's shared-ID idea without a link record or a staleness flag.
4. **Most instructive failure: tracking identity minted at publish, and an editor that outlived its funding.**
   - **Tracking identity.** Saved state is keyed by `[block _trackingId, component index within block]` (spoor `ComponentSerializer`). The legacy authoring tool sets `blockJson[i]._trackingId = i + 1` on **every** publish (`outputmanager.js`, present since a 2015 Learning Pool merge). So inserting or deleting a block in a published course renumbers every later block, and returning learners' suspend data points at the wrong blocks (Claude's inference from code). The framework's own `tracking-insert` mints from a course high-water mark (`_latestTrackingId`) and never renumbers. The modular tool assigned IDs at insert time but regenerates them on import. Extends R-18 and P-38.
   - **The editor.** The legacy tool's commits fell from 510 (2019) to 78 (2020) once the rewrite began. The rewrite was about 95% one developer's commits (649 of 682, under a kineo.com address and a personal one), went alpha in Jul 2021 and rc.1 in Oct 2022; the last tag is rc.6 (May 2025), and package.json reads rc.7 from Apr 2026 (untagged). It shipped 81 npm versions of one module between Aug 2025 and Jul 2026, then was archived on 30 Sep 2026 with "no longer maintained" and no stated reason (R-148).

*If Adapt disappeared:* we would lose the only reviewed case of content migrations that ship their own tests and undo themselves on failure, and the clearest record of an open course runtime whose shared editor died while the runtime lived on.

## 2. Snapshot

Adapt is a GPL-3.0 framework (Backbone, Handlebars, LESS, Grunt) that builds a scrolling, responsive single-page course from JSON and plugins and delivers it as SCORM (spoor) or xAPI/cmi5. A web authoring tool sits on top. Its users are UK-centred e-learning vendors (Kineo, Learning Pool/Confirm, Can Studios, DeltaNet, LearnChamp) and in-house teams, who mostly reach it through vendor-branded or vendor-hosted editors.

## 3. Baseline check

Type 3, courseware platforms (as queued).

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Fixed content hierarchy | Present | course → contentObject (menu or page, menus nest) → article → block → component, by `_parentId`; sibling order is array position in each file |
| Hosted delivery or LTI with grade passback | Missing | Static package; SCORM 1.2/2004 via spoor; xAPI and cmi5 via adapt-contrib-xapi; no LTI, no host |
| Open or exportable source format | Present | Plain JSON per type, validated by plugin JSON Schemas |
| Question banks with selection; attempt policies | Present | Assessment article: blocks tagged `_quizBankID`, `_split` counts per bank, randomisation, `_attempts`, `_scoreToPass` |
| Learner analytics | Missing | Left to the LMS or LRS |
| *Split:* attempts carry content revision | Missing | State keyed by tracking ID + component index; no revision anywhere |
| *Usually missing:* designer-friendly editing | Partial | Forms editor generated from schemas; install widely called hard (AlternativeTo, 2021); Language Picker "not yet compatible" with the authoring tool |
| *Usually missing:* SCORM output | **Present** | SCORM is the main channel; the type-3 exception, with LiaScript |
| *Usually missing:* content languages as variants | Partial | Language folders in one package with a learner switch; copies; framework only, not in either authoring tool |
| *Usually missing:* rationale | Missing | |

**Fit.** Adapt lacks two of five type-3 baseline items (hosting/LTI, analytics) and is not a platform at all, and its buyer and delivery model match type 1: an editor that outputs SCORM packages, like Rise or Evolve. Evolve, on type 1's "not yet reviewed" list, is a proprietary editor that "works with the Adapt Framework" (Upside Learning, Jul 2016). On the framework side, Adapt resembles type 6 (content as files, CLI build). Claude proposes scoring Adapt as type 1 with an "open runtime underneath" note, recording in type 3 that it was scored here and fits poorly (section B). Scored against type 1 lightly: block library, theme, SCORM/xAPI and a VPAT-like claim are present; no review link, version list, AI or live update; languages in one package are present in the framework; open editable source export is **present** (a type-1 "usually missing" item).

**Beyond the baseline:** tested, journaled migrations (extends P-142), P-151; plugin schemas that patch other types' schemas (`$merge` and `$patch` on `course`, `contentobject` and others), with `translatable` and `editorOnly` flags read by translation export and the editor; build-time integrity checks (duplicate, orphaned and missing `_parentId`s fail `check-json`); a theme schema exposing 182 typed theme settings to the editor.

## 4. Facts

- **Maturity:**
  - Kineo started Adapt in 2012 and donated it in Sep 2013. v1.0 came out Jan 2014, then v2.0 (3 Aug 2015: WCAG 2.0 AA claimed, RTL), v3.0 (Mar 2018), v4.0 (Jan 2019) and v5.0 (21 Nov 2019). There has been no framework major since; the framework is at 5.56.3 (30 Sep 2026) and adapt-contrib-core at 6.85.2 (last commit 4 Dec 2026).
  - Framework commits by year: 725 (2015), 292 (2019), 105 (2022), 123 (2025), 48 (2026). Human author emails per year: 25–28 (2014–2017), 7–10 (2022–2025), 4 (2026). Core had 6 human committers in 2026, the most active at kineo.com.
  - Legacy authoring tool: 0.10.0 (Aug 2019) → 0.11.0 (Oct 2022) → 0.11.5 (15 Jan 2025); one commit in 2026 (Node parity, 4 Aug).
  - Modular authoring tool (`adapt-security/adapt-authoring`): created 26 Aug 2018; rc.6 tagged (23 May 2025), package.json at rc.7 (16 Apr 2026, untagged); archived 30 Sep 2026; 16 stars.
  - The community forum closed after a 12 Nov 2024 notice ("this style of forum is very 2010"); discussion moved to Gitter and GitHub.
- **Governance (project says, 2016 PDFs):**
  - An Apache-style meritocracy with a Steering Group (the PDF names no chair and says leadership roles were under review; Sven Laux was "Project Lead and Steering Group Chair" in a 19 Sep 2014 forum post and is Project Lead on the homepage; the current chair is unverified).
  - "Collaborators" give "resource (mostly people's time)" and get marketing, lead generation, logo use and influence; status lapses if time drops.
  - Collaborators listed: Kineo, Learning Pool and Sponge (founders); LearnChamp, DeltaNet, Can Studios (joined about 2021), NewGen, Vyassys, FKC. No funding body or foundation was found.
- **Vendor products on Adapt:**
  - Kineo hosts and maintains the authoring tool as a G-Cloud 14 service (May 2024).
  - Learning Pool Authoring (now Confirm) is "Built on the Adapt open-source framework" with "multiple language versions in one course file" (vendor help, undated); the FAQ names its earlier Adapt Builder.
  - Evolve is proprietary and works with Adapt (Upside, 2016).
  - The plugin registry (`adapt-bower-repository.herokuapp.com`, still in `.bowerrc`) was unreachable from here (unverified).
- **Output:** SCORM 1.2/2004, xAPI, cmi5; static HTML. **Source:** open JSON plus plugin JSON Schemas (draft 2020-12; legacy `properties.schema` draft-04 still shipped beside them).
- **Pricing:** free (GPL-3.0); vendor-hosted editors priced on request.

## 5. Data model

From code (adapt_framework 5.56.3, adapt-contrib-core 6.85.2, spoor, xapi, languagePicker, assessment, mcq, vanilla, adapt-migrations 1.4.5, legacy adapt_authoring 0.11.5, adapt-authoring-* npm 2026) unless marked.

```
src/course/config.json {_defaultLanguage, _theme, _menu, _accessibility{_ariaLevels{_page:1,
     _article:"@page+1", _block:"@article+1", _component:"@block+1"…}, _options…},
     _completionCriteria, _spoor{_tracking{_shouldRecordObjectives…}}, build{strictMode}}   [from code]
src/course/<lang>/                       -- one folder per language, full copy           [from code]
  course.json {_id:"course", _type, title, displayTitle, body, _globals{_learnerInfo,
     _accessibility{_ariaLabels}, _components{_mcq{ariaRegion…}}, _extensions…},
     _latestTrackingId (high-water mark), _start, plugin settings …}
  contentObjects.json [{_id, _parentId, _type: menu|page, title, displayTitle, body,
     _graphic, duration, _classes, _ariaLevel?, _recordObjective?, plugin keys…}]
  articles.json   [{_id, _parentId, _type:"article", _assessment?{_id, _banks{_split}, _attempts, _scoreToPass}}]
  blocks.json     [{_id, _parentId, _type:"block", _trackingId:int, _quizBankID?, _onScreen…}]
  components.json [{_id, _parentId, _type:"component", _component:"mcq", _layout, _items[…],
     _feedback, _isOptional, _isTrackable…}]
  -- order of siblings = array position; text fields are Handlebars, compiled at runtime
     with course data in scope ("{{_globals._learnerInfo.firstname}}")                   [from code; changelog v3]
Plugin {package.json name, version, framework range, component|targetAttribute;
        schema/*.schema.json: $anchor, $merge|$patch over core types,
        field flags _adapt{translatable, editorOnly}; migrations/vN.js}                  [from code]
Migration task {where: fromPlugin semver | toPlugin | content predicate;
        mutate*; check* (frozen); add|update|removePlugin; test fixtures}
        run: capture(content + fromPlugins per language) → migrate to fixed point,
        Proxy journal, undo on error                                                   [from code]
Learner state (SCORM suspend_data): [[block _trackingId, component index], [state…]]   [from code]
cmi.objectives: one per contentObject, id=_id, description=title, status=completion   [from code]
cmi.interactions: id=_id (or n-_id), objectiveIds = ancestor _ids                       [from code]
xAPI activity: <activityId>#/id/<_id>; assessments #/assessment/<_id>                   [from code]
Authoring tools: _id = MongoDB ObjectId (optional _friendlyId written into _id at build,
        modular tool); legacy publish sets _trackingId = position+1 every time;
        modular tool assigns _trackingId at insert; both drop _id/_trackingId on import  [from code]
```

- **Identity:** `_id` is the only cross-system key. It names xAPI activities, SCORM objectives and interactions, and translation rows. In hand-built JSON it is author-chosen (`c-100`). In the authoring tools it is a database ID that is re-minted on import, so an imported or copied course gets new xAPI activity IDs (Claude's inference). Learner state uses a second, integer key on blocks plus a component's position in its block, so reordering components inside a block misaligns state (inference from code).
- **Versioning:** none for content. Only plugins carry semver, and the capture file is the only record of which versions a course was built with. No revision reaches learner records.
- **Variants:** languages as structure-identical copies sharing `_id`s; tracking IDs are inserted per language folder, so they can diverge once a language's structure changes (inference from code). No audience variants beyond `_isOptional`, `_isAvailable` and device-size classes.
- **Design context:** none. The words "objective" appear twice, and both are tracking constructs: SCORM objectives are page-completion records, and interaction `objectiveIds` are ancestor IDs. The nearest hooks are plugin-patched fields on any content type (a plugin could add `_objectives` to blocks through `$patch`) and the `translatable` and `editorOnly` flags, which show the schema can mark a field's role (Claude's inference).
- **Enables:** a whole course in diffable files; schema-driven editors, translation export and migrations; plugins that extend every content type. **Prevents:** stable learner keys across edits made in the authoring tools, content lineage across import, and any link from content to objectives.

## 6. How it works

- **Authoring model:** developers edit JSON and run `grunt dev` or `grunt build`; non-developers use a schema-generated forms editor (legacy: Backbone; modular: React). Reuse is copy-paste of JSON or course copy, with no linked reuse.
- **Design context:** absent (section 5).
- **Collaboration and review:** none in core; vendor editors add review tools (Learning Pool Authoring: "review and comment tools", vendor says).
- **QA:** `check-json` (JSON lint, duplicate, orphaned and missing parents), schema validation and defaults at build (`strictMode`), a multiple-theme guard (5.56.0), runtime accessibility warnings (`_accessibility._options._warn`), and migration fixtures.
- **Output:** SCORM via spoor (suspend data, interactions, page-level objectives), xAPI/cmi5, static web. The framework's translate task exports CSV, JSON or XLIFF 1.2 of translatable fields only.
- **AI features:** none found in the framework, the plugins or either authoring tool.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copies; no links |
| Updating a delivered course (and learner progress) | Re-publish the package; state survives only if block tracking IDs and component order hold; the legacy tool renumbers on every publish |
| Localization and variants | Whole-folder copies sharing `_id`s, schema-flagged field export/import, learner switch with optional state carry-over |
| Identity of items and records | Author or database `_id`; integer `_trackingId` on blocks plus component position for state |
| How AI writes reach content | n/a |
| How review or sign-off binds to content | None in core |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed four-level hierarchy with a fixed scrolling page | One responsive layout model; components render anywhere | "Linear, text- and image-based" courses (zipBoard, 2017); no slides or timelines | Schemas; zipBoard |
| Surface | Files for developers, forms for authors | Developers keep full control | Two audiences, and the authors' editor is the part nobody funded | Commit history |
| Change | Persistent rules for headings (`_ariaLevels`) and theme variables; edits are one-off | Accessible outline with no author effort | No term values or bulk content rules | a11y.js; theme.schema.json |
| Schema evolution | Plugin semver plus tested, journaled migrations | Old courses upgrade without hand edits | Forward only; no record on the content | adapt-migrations |
| Source | Files (framework) vs database (tools) | Open, diffable source | IDs differ by path; the database path re-mints them | Import code |
| Scope | Runtime commons, editors left to vendors | Vendors build branded editors on a shared runtime | The shared editor competes with collaborators' products (Claude's inference) | Collaborators page; G-Cloud; Confirm help |
| Design context | Absent | Low floor | SCORM "objectives" are page completions, which invites confusion with learning objectives | spoor code |

## 8. Reversals and removals

- **R-148, modular authoring tool archived before 1.0.**
  - What changed: alpha from 27 Jul 2021, rc.1 24 Oct 2022 … rc.6 23 May 2025 (last tag), package.json rc.7 16 Apr 2026 (untagged); README marked "no longer maintained" on 30 Sep 2026 and the repo was archived the same day, with every `adapt-authoring-*` module repo.
  - Stated reason: none. The README says only that the code stays available under GPL, and open issues from Aug–Sep 2026 went unanswered.
  - Claude's read: the rewrite was carried by one maintainer for eight years (committing mostly from a kineo.com address, so probably partly on Kineo time; the archive commits are also from that address). Collaborators contribute staff time where it serves their own products, and several sell or host their own editors. So the commons kept the runtime and lost the editor. Building on someone else's editor is riskier than building on their runtime.
- **Legacy tool put into maintenance (lineage, not a dated decision).** Commits fell from 510 (2019) to 78 (2020) and 25 (2021). 0.11.0 shipped in Oct 2022 after a three-year gap; 0.11.5 is the last release (Jan 2025).
- **Forums closed** (12 Nov 2024; stated reason: "this style of forum is very 2010"). Lineage note; it narrowed a once-public community to Gitter and GitHub issues.
- **Tracking IDs: renumber on publish → assign at insert** (lineage; code only, never shipped in a 1.0). The legacy `i + 1` renumbering dates to at least a 2015 merge; the modular tool's content module "delegate[s] _trackingId assignment to preInsertHook", with import still regenerating IDs. Extends R-18.
- **Schema format:** draft-04 `properties.schema` alongside draft 2020-12 `schema/*.schema.json` with `$merge`/`$patch`; both still ship. Lineage.
- **Framework majors** (from CHANGELOG): v3 dropped IE 8–10 and moved completion logic from spoor into core "in preparation for … xAPI"; v5 adopted BEM, SMACSS and rem units, which required a conversion when upgrading the authoring tool. No removals of authored fields found.
- Checked: framework CHANGELOG (to 5.20.2, Jul 2022) and git log to Sep 2026; legacy and modular tool git histories and tags; adapt-migrations history; npm publish times; plugin READMEs.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1c | No CSS-like styling | LESS variables plus a 182-setting theme schema exposed to the editor; `_classes` per item; heading levels as rules | vanilla theme.schema.json; config.json |
| 1e | Not web-framework based | Built on Backbone, Handlebars, LESS, Grunt; plugins are npm/bower packages | Repo |
| 1f | Lock-in | Open JSON and GPL runtime; the risk moved to editor survival (R-148) | Archive notice |
| 2 | No single editable format for a whole course | One JSON set per language holds the whole course | src/course |
| 7 | Exported assets aren't editable | The published package carries the course JSON, which authoring tools re-import (IDs re-minted) | Import code |
| 9 | QA manual | Build-time structure and schema checks; migration fixtures; runtime accessibility warnings | grunt tasks |

Nothing notable on: 1a, 1b, 1d, 1g, 3, 4, 5, 6, 8, 10.

## 10. Distribution and standing

- **Channel:** a vendor consortium (parent or reseller): vendors build branded or hosted editors on the shared runtime (Kineo hosted AAT; Learning Pool/Confirm Authoring; Evolve; Can Studios). Public mandate: none.
- **Why it stayed niche and the editor stalled.** Evidence: governance pays in visibility, not money; Kineo dominates commits (about 1,190 of the framework's commits by email domain, and most commits since 2022); two of the three founders sell their own Adapt-based editors. Hypotheses (Claude's): the runtime is in every collaborator's interest, so it is maintained; a free, polished editor competes with their products, so it was left to one person (a Kineo address by commit email, so one vendor's part-time stake rather than no funding). Compare eXeLearning, whose public funding paid for the editor itself.

## 11. What users say

Thin and dated. Praise: output quality relative to other open-source tools (AlternativeTo, Jul 2019); "the most configurable authoring tool" (Adapt Tips podcast with Tom McDowall, undated); screen-reader quality (Kineo testimonial on the homepage). Complaints: "No program should be this complicated to install" (AlternativeTo, Sep 2021); hidden technical needs, a steep curve, and linear text-heavy courses (zipBoard, 2017, updated 2024). eLearning Industry shows no Adapt reviews (listing last updated Sep 2022).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-151; extends P-142, P-07, P-39, P-90, P-38, P-54 (tracking key vs content key), P-104 (contrast: none); R-18; R-148.
- **Pitfalls:** minting learner-state keys at publish; keying state to position inside a container; re-minting `_id`s on import when xAPI activity IDs depend on them; using SCORM "objectives" for page completion; depending on an open editor carried by one person's (partly one vendor's) time.
- **Feature scope:**
  - Component migrations with where/mutate/check steps, inline fixtures and journaled undo · v1, designed into component schema versioning · fixes P-142's no-test, no-rollback limits.
  - Heading levels computed from structure (relative rules, skip untitled levels, per-item override) · v1 · accessibility as a rule, no author effort.
  - Tracking keys minted at creation from a high-water mark and never renumbered · v1.
  - Mid-course language switch with state carried by shared IDs · Later, designed for in v1.
- **ADR candidates:**
  - Content migrations as tested, reversible transactions, with the applied steps recorded on the content · Armature · Adapt logs but doesn't keep the record.
  - Learner-state and xAPI identity from creation-time IDs that survive publish and import (import keeps the ID when the project matches, else records `derivedFrom`) · Armature · Adapt's three ID paths disagree.
- **Open questions:**
  - Evidence for *adopt or extend an existing open format*: Adapt JSON is a maintained, plugin-extensible output target with SCORM, xAPI and cmi5 runtimes. Emitting it is cheaper than writing a runtime, but it carries positional state keys and no objective fields (Claude's lean: a possible output target, not the source model).
  - New evidence for New Business (A1): an open-source ID editor carried by one maintainer (on one vendor's address) stalled and was archived even inside a vendor consortium.

## 13. Gaps

- No hands-on use. The legacy tool's renumbering effect on live learners is inferred from code, not tested (a two-publish SCORM Cloud test would settle it). Whether `blockJson` order follows the course tree is unverified.
- No statement from maintainers on why the rewrite was archived (Gitter not read; no blog found). Archive date from GitHub's banner via a stored copy.
- Plugin registry unreachable; plugin counts and third-party plugin activity unverified. Forum content gone.
- Can Studios' join date is inferred from image timestamps. Learning Pool Authoring's multi-language file format is vendor claim only. The v2 accessibility matrix is self-assessed and undated.
- Shallow plugin clones: migration file dates unknown.

## 14. Sources

All accessed 2026-12-07.

- Code and history:
  - [adaptlearning/adapt_framework](https://github.com/adaptlearning/adapt_framework) (full history; `src/course/*`, `grunt/helpers/data/Language.js`, `grunt/helpers/Translate.js`, `grunt/tasks/migration.js`, `tracking-insert.js`, `check-json.js`, `CHANGELOG.md`, `.bowerrc`)
  - [adapt-contrib-core](https://github.com/adaptlearning/adapt-contrib-core) (full history; `js/a11y.js`, `schema/*`, `migrations/*`)
  - Plugins: [adapt-contrib-spoor](https://github.com/adaptlearning/adapt-contrib-spoor) (`adapt-stateful-session.js`, `ComponentSerializer.js`); [adapt-contrib-xapi](https://github.com/adaptlearning/adapt-contrib-xapi) (`XAPI.js`, `CMI5.js`); [adapt-contrib-mcq](https://github.com/adaptlearning/adapt-contrib-mcq) (`schema/*`, `properties.schema`, `migrations/v7.js`); [adapt-contrib-languagePicker](https://github.com/adaptlearning/adapt-contrib-languagePicker) (README, model); [adapt-contrib-assessment](https://github.com/adaptlearning/adapt-contrib-assessment); [adapt-contrib-vanilla](https://github.com/adaptlearning/adapt-contrib-vanilla) (`schema/theme.schema.json`, `less/_defaults`)
  - [adapt-migrations](https://github.com/adaptlearning/adapt-migrations) (README, `lib/Task.js`, `lib/Journal.js`; full history)
  - Authoring tools: [adaptlearning/adapt_authoring](https://github.com/adaptlearning/adapt_authoring) (full history; `lib/outputmanager.js`, `plugins/output/adapt/importsource.js`); [adapt-security/adapt-authoring](https://github.com/adapt-security/adapt-authoring) (full history, README); [adapt-authoring issues](https://github.com/adapt-security/adapt-authoring/issues)
  - npm registry JSON and tarballs: adapt-authoring-adaptframework 3.8.0 (`AdaptFrameworkImport.js`, `AdaptFrameworkBuild.js`), adapt-authoring-content 3.10.1, adapt-authoring-migrations 2.1.0 (`docs/migrations.md`), adapt-authoring-ui, adapt-authoring-core, adapt-cli
- Project pages: [Adapt Learning home](https://www.adaptlearning.org/); [About](https://www.adaptlearning.org/index.php/about/); [Get started](https://www.adaptlearning.org/index.php/get-started/); [Forums page](https://www.adaptlearning.org/index.php/forums/); [Collaborators](https://www.adaptlearning.org/index.php/collaborators/); [Governance structure (PDF)](https://www.adaptlearning.org/wp-content/uploads/2016/01/Adapt_governance_structure.pdf); [Becoming an Adapt Learning Collaborator (PDF)](https://www.adaptlearning.org/wp-content/uploads/2016/01/Becoming-an-Adapt-Learning-Collaborator.pdf); [Framework v2 accessibility matrix (PDF)](https://www.adaptlearning.org/wp-content/uploads/2016/01/Adapt-Framework-v2-accessibility-matrix.pdf); [Course Localisation wiki](https://github.com/adaptlearning/adapt_framework/wiki/Course-Localisation); [Authoring tool FAQ wiki](https://github.com/adaptlearning/adapt_authoring/wiki/FAQ)
- Community: [Adapt Learning Community (closure notice)](https://community.adaptlearning.org/); [Forums are closing! (12 Nov 2024)](https://community.adaptlearning.org/mod/forum/discuss.php?d=4238); [Changes to the Adapt Steering Group (19 Sep 2014)](https://community.adaptlearning.org/mod/forum/discuss.php?d=423)
- Ecosystem and press: [Adapt framework launched by City & Guilds Kineo (Learning News, 31 Jan 2014)](https://learningnews.com/news/kineo/2014/adapt-open-source-framework-for-multi-device-elearning-launched-by-city-guilds-kineo-and-community); [Can Studios joins as collaborator](https://www.canstudios.com/adapt-learning-project-welcomes-can-studios-as-official-collaborators); [Kineo AAT G-Cloud 14 service definition (May 2024)](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-14/documents/587217/827543574392995-service-definition-document-2024-05-03-1327.pdf); [Learning Pool Authoring product description](https://learningpool.zendesk.com/hc/en-us/articles/17553979207837-Product-Description-Authoring); [Upside Learning: Evolve (Jul 2016)](https://blog.upsidelearning.com/?p=7342)
- Independent and practitioner: [zipBoard Adapt review (2017, mod. 2024)](https://zipboard.co/blog/elearning/adapt-authoring-tool-review-f1edc1644a77/); [AlternativeTo: Adapt Learning](https://alternativeto.net/software/adapt-learning/about); [eLearning Industry listing](https://elearningindustry.com/directory/elearning-software/adapt-authoring-tool/compare); [Adapt Tips podcast: Adapt's place in the market](https://www.buzzsprout.com/1804553/10987048-adapt-s-place-in-the-market-ft-tom-mcdowall); [E-Learning Heroes: editing content created in Adapt](https://community.articulate.com/discussions/building-better-courses/editing-content-originally-created-in-adapt); [ecosyste.ms: adapt-security/adapt-authoring](https://awesome.ecosyste.ms/projects/github.com%2Fadapt-security%2Fadapt-authoring) and [adaptlearning/adapt_authoring](https://awesome.ecosyste.ms/projects/github.com%2Fadaptlearning%2Fadapt_authoring) (stale caches)

Failed: Learning News Adapt Builder (2015) and Evolve company pages (404); learningpool.com Adapt history blog (redirected to confirm.com, not followed); adapt-bower-repository.herokuapp.com (no response); adapt-security/adapt-authoring-core (initial clone needed auth; repo exists under adapt-security).

---

