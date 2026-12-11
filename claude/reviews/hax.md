Snapshot as of 2026-12-09. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#26520304-071d

# Review: HAX (Headless Authoring eXperience) and HAXcms

HAX and HAXcms (haxtheweb org on GitHub; Penn State Office of Digital Learning; listed by Apereo; Apache-2.0) · as of 2026-12-09 · reviewer Claude · **Light** · tool type: 1. Block/rapid authoring (also scored briefly against 3. Courseware platforms) · basis: desk research plus code reading (shallow clones of webcomponents, haxcms-nodejs, haxcms-php, create and issues, all with commits from 30 Nov to 9 Dec 2026; npm registry JSON and tarballs), hands-on no, Amos's notes no · 22 sources opened (5 repos, 5 npm registry records or tarballs, 12 web pages) · **evidence tier: B** (code and project docs; the independent sources are a 2018 news story, a 2019 forum thread and a download count, and none tests the tool)

**Expected idea:** Content is stored as static files built from web components, so each block's definition travels with its component, not with the editor. Do blocks carry stable IDs, do component upgrades migrate existing content (P-142), does design context have a slot, and is "accessibility handled automatically" enforced in code (compare slidewalk)? · **Held?** Partly. The premise holds: a page is HTML of custom elements, and the project swapped Polymer for Lit underneath without touching stored markup. The four sub-questions mostly come back no or partial:
- Block IDs exist only after an edit saves one, with fallbacks down to a hash of the block's text.
- Upgrades are lazy: a component reads old attributes and writes the new form when the page is next saved. No step runs over existing content.
- Design context has no slot. Objectives are display text that a report mines.
- Accessibility is enforced at component level: axe assertions in tests for 252 of 260 element folders, run by CI on every PR. For authored content it is advisory.

**Matches queue description?** Yes. Two additions: HAXcms is a flat-file CMS with a git commit per operation. In the cloned window, 58–59% of commits in webcomponents, haxcms-nodejs and haxcms-php (47% in create) are authored as "Claude" with Claude Opus 5.5 co-author trailers. The rest come from the primary maintainer's accounts (from git logs; shallow clones of 30 Nov–9 Dec 2026, from 19 Oct 2026 for create).

## 1. What's different here

1. **Each component declares what it reports, and the declarations are compiled into a checked registry. (New, P-155.)**
   - Every learning element declares a static `xapiVocabulary`: event, verbs, xAPI object type, result fields, whether it counts toward completion, and a plain-language `done` rule. One example: "every quarter of the media actually watched (90% of its seconds)… seeking ahead does not count."
   - A script compiles 38 declarations into `xapi-vocabulary.json`. Its `--check` mode exits 1 when the registry is stale. That check runs in the pre-submission gate (`yarn precheck`, which the agent push hook runs); no GitHub workflow found runs it. CI's rule-checks workflow separately fails any file that sends xAPI without declaring `xapiVocabulary` (rule "tracking-declared").
   - Elements that send nothing must say why, as declared-silent entries (`page-break`: "marks where a page starts; there is nothing to do with it").
   - Each statement type is tested through an `xapi-validate` server command, and CI runs the xAPI conformance script tests.
   - The registry also feeds a "What's tracked" overlay on the page (marked PROTOTYPE in code) and the learner's My learning panel.
   - First shipped in `@haxtheweb/user-action` 26.11.0 (24 Nov 2026); absent in 26.8.0 (from npm tarballs and code).
   - A reviewer can read what "complete" means for every block type without opening the runtime.
   - Limits: the declaration is per component type, not per placement, and it has no slot for objectives.
2. **Upgrades as "read old, write new" with no version anywhere. (Extends P-142, a counter-model.)**
   - Stored content is tag plus attributes. `multiple-choice` still reads the legacy bare `correct` attribute but writes only `data-correct` on save (#3113, pinned by tests). `bullet-check-list` hands ticks saved under the old key to the new learner profile once.
   - The 2020 Polymer-to-Lit move worked the same way. The maintainer wrote that endpoints "didn't change, just how they got fed the definition" (dev.to, 10 Nov 2020).
   - Cost: compatibility code stays in each component indefinitely. Content migrates only page by page as pages are re-saved. No record shows which form a page holds, and haxProperties' `"api": "1"` is marked "for future use".
3. **Identity for learner data comes from a cascade that falls back to content. (Extends P-52 and P-54.)**
   - An xAPI activity ID is the page URL + `#` + one of three keys, in order: the author-set element `id`, the `resource` attribute HAX saved, or the tag plus a hash of the authored text plus position among twins.
   - Before its first save, an element's `resource` is regenerated on every page load, so the code ignores it.
   - Targets inside an activity are `c-` + 8 hex of their normalized text: reordering keeps answers, rewording invalidates that target.
   - Every key includes the page URL, so a slug rename changes every activity ID on the page (Claude's inference from code).
4. **Course-shape reports computed from built content, with the rules held as data. (The Bloom report extends P-118; the Cadence effort and shape scoring is New, P-156, tentative.)**
   - `insights-spec.json` (version 1, "pure data so a server-side insights provider can load the same file later") drives the Reports dashboard and an in-editor "Page check" chip (#3437).
   - Accessibility rules: alt-text verdicts with placeholder words, link text, captions and media titles.
   - Instructional rules: objectives mined from `instruction-card` and `learning-component type="objectives"`, Bloom level guessed from the first verb, and a lower-order share. A suggestions table proposes components, such as `self-check` after videos with no checks.
   - The Cadence view weighs each page in minutes of effort (words ÷ 200, 0.4 per image, 2 per video, 0.6 per check) and scores each lesson on five named shape parts. Its own README says the thresholds are "a starting point for research."
   - Findings aren't stored: the spec lists saved history as unavailable ("Needs scan results stored on the server").

**Most instructive failure: component testing is real, but the wording reaches authored content that nothing gates.**
- What the project says:
  - The pledge: "Ensure that, within reason, HAX enforces and automatically eliminates considerations of writing web code that could lead to web accessibility errors". That promises to remove the need for authors to write code. It doesn't promise to eliminate errors.
  - The Apereo page: "The best time to make content accessible is the moment it is created; HAX automates that invisibly."
  - The accessibility statement (Oct 2026): "All elements tested automatically on every PR".
- What the code does:
  - The component claim largely holds. 438 test files call axe's `to.be.accessible()`, covering 252 of 260 element folders. The 8 without are non-visual utilities such as `utils` and `es-global-bridge`. CI runs `yarn test:all` on every pull request (build.yml).
  - `hax audit` lints component CSS for design tokens. It doesn't check authored pages.
  - Author-facing checks (Page check, Reports) are advisory, and no publish gate was found. An author can still place an image with weak alt text or link text the checks flag.
  - Alt text is `required` in the media-image settings form, but whether that blocks a save is unverified.
- The statement also contradicts itself: "Legacy components: Not applicable — all 250+ components follow current accessibility standards" sits directly above "Some older components may not fully meet WCAG 2.1 AA requirements". As in slidewalk, the claim covers more than any gate computes, but here the gap is narrower: it is in authored content, not in components. **Extends P-33.**

*If HAX disappeared:* we would lose the only reviewed block editor whose blocks are standard custom elements that render outside it, and its component-declared report vocabulary.

## 2. Snapshot

A WYSIWYG block editor (HAX) over a flat-file site manager (HAXcms, PHP and Node backends kept in step). Penn State says its Office of Digital Learning (College of Arts and Architecture) uses it for 47 online courses (more than 250 sections, 100 faculty and graduate instructors) reaching "more than 12,000 World Campus and University Park students" a year. That figure is from Penn State News, 6 Nov 2024, the institution's own outlet, so it is not independent and is two years old. It is also used for entrepreneurship programs, student services and library projects. Sites move between hosts as folders or zips.

## 3. Baseline check

Type 1.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Block library with knowledge checks | Present | 712 catalog entries; about 10 question elements (`multiple-choice`, `true-false`, `fill-in-the-blanks`, `matching`, `sorting`, `tagging`, `self-check`…) |
| Theme plus brand kit | Present | Themes are code, so a theme change applies to every page; DDD tokens with a DTCG export |
| SCORM, xAPI, hosted link | Partial | Hosted or static site; xAPI from elements; SCORM 1.2 as one SCO wrapping the site, with a manifest copied from Rustici's golf sample |
| AI draft, questions, translation | Missing | An Anthropic API-key slot only; the "Agent" (Merlin) is a rule-based command palette; agent skills target coding agents |
| Languages as variants | Missing | UI strings in about 100 locales; content is one language per site |
| Update without re-upload | Present | A live site; the SCORM path is unverified |
| VPAT | Partial | Self-scored accessibility statement (HEOSAT, Oct 2026); no VPAT found |
| *Split:* account-free review link with comments | Partial | The published site is public; `page-flag` notes are for authors |
| *Split:* version list with restore | Partial | A git commit per operation, "View revisions", outline history from site.json diffs; restore unverified |
| *Split:* author-time checks | Partial | Page check plus Reports (alt text, links, captions, freshness), advisory; no alignment check |
| *Split:* real-time co-editing | Missing | Per-page lock |
| *Usually missing:* term values | Missing | `vocab-term` and `lrn-vocab` show definitions per instance |
| *Usually missing:* linked reuse | Missing | Skeletons are copies; `haxsiteToSkeleton` remaps UUID references |
| *Usually missing:* objectives as records | Missing | Display containers only, mined by Reports |
| *Usually missing:* open editable source | **Present** | The site folder is both source and output; importers for docx, Jekyll, Hugo, Grav, Astro, IMS Common Cartridge and ELMS:LN |
| *Usually missing:* triggers and variables | Partial | `branching-scenario` (experimental) |
| *Usually missing:* course-wide find-and-replace | Partial | Bulk URL replace and bulk alt-text save from Reports, up to 20 pages per save |

**Type 3, briefly:**
- Present: hosted delivery and an open source format.
- Partial: analytics, through xAPI to a learner profile.
- Missing: a fixed hierarchy (the outline is a free-depth tree), question banks, and LTI grade passback (`lti-launch` is outbound and experimental).
- Attempts carry no revision.

The fit is type 1, with a "web components as blocks" note.

## 4. Facts

- **Maturity:**
  - History:
    - ELMS:LN has been "developed and in use since 2012" (ELMS:LN docs). HAX was "dreamed in a coffee shop" in 2015, and HAXcms was announced in 2019 (project history page).
    - The first npm release of `@lrnwebcomponents/hax-body` was on 15 Oct 2018; that namespace ended at 8.0.2 (29 Feb 2024, 147 versions).
    - `@haxtheweb` started on 23 May 2024 (9.0.0-alpha.0).
    - Version numbers moved to calendar form at 25.0.0 (9 Jan 2026); the latest release is 26.12.0 (4 Dec 2026).
  - Distribution: about 100 npm packages with low npm counts (`create` 313 and `hax-body` 91 a month, undated ecosyste.ms cache), probably because sites load from a CDN (Claude's inference).
  - People:
    - One primary maintainer, Bryan Ollendyke (Penn State), plus a backup owner (GOVERNANCE.md). Students at Penn State and Georgia Tech contribute (Apereo page).
    - In the cloned window (30 Nov–8 Dec 2026), 208 of the 361 webcomponents commits (58%) are authored as "Claude". The share is 94 of 162 in haxcms-nodejs, 98 of 167 in haxcms-php, and 115 of 247 in create (from 19 Oct). Most of the rest are the maintainer's accounts (Bryan Ollendyke, btopro). From git logs.
  - Funding: Penn State employment, plus Reclaim Hosting as a hosting partner (SUSTAINABILITY.md; project says).
- **Output:** static site, PWA, RSS and llms.txt, SCORM 1.2 wrapper, xAPI. **Source:** `site.json` plus one HTML file per page plus `files/`, in git.

## 5. Data model

```
site.json  (JSON Outline Schema)                                            [from code]
  {id, title, author, description, license, metadata{site{name, theme, settings, homePageId,
   updated}, author{…}}, items[]}
  item {id "item-"+uuidv4, title, slug (unique), location "pages/<slug>/index.html",
        parent (item id | null), order, indent, description,
        metadata{published, hideInMenu, locked, tags, pageType, created, updated, …}}
pages/<slug>/index.html = HTML of custom elements, e.g.
  <page-break item-id title parent published …></page-break><h2>…</h2>
  <multiple-choice resource="#…" question="…"><input data-correct="true" value="…"></multiple-choice>
files/files.json {uuid, path, name, mimetype, …}                            [from code]
Element contract (per component, shipped with it):                          [from code]
  haxProperties {api "1", type element|grid, editingElement, canEditSource, contentEditable,
    gizmo{title, icon, groups, handles[{type, url}], tags, meta{author, lifecycle
      experimental|deprecated}, shortcut[]}, settings{configure|advanced|developer
      [{property|slot, inputMethod, required…}]}, saveOptions{wipeSlot, unsetAttributes},
    demoSchema[]}  + haxHooks (preProcessNodeToContent, siteToSkeleton, …)
  xapiVocabulary {event, verbs[], objectType, result[], countsTowardCompletion, done (prose)}
Activity ID = pageURL#(author id | saved resource | tag-hash(text)[-n])      [from code]
Target ID   = "c-" + 8 hex of normalized text                               [from code, skill doc]
Versioning  = git commit per operation; outline history from site.json at ≤300 commits [from code]
```

- **Identity:**
  - Page IDs are stable UUIDs. The PHP and Node backends mint them with `uuidv4`. The client fallback uses `Math.random`.
  - Docx import, skeletons and copies mint new item IDs. Skeletons remap references by UUID map.
  - Block identity is optional and partly derived from text.
- **Versioning:** per operation in git. Learner records carry no revision.
- **Design context:** no field in haxProperties or site.json. Nearest hooks: item `metadata`, a settings property, or a field on `xapiVocabulary` (Claude's inference).
- **Enables:** blocks that render in any page or LMS without the editor; diffable sites. **Prevents:** typed links from blocks to objectives; per-placement report contracts.

## 6. How it works

- **Authoring:**
  - Blocks are edited in WYSIWYG, with a source view wherever `canEditSource` is set.
  - Import splits a docx into pages by heading (mammoth).
- **Design context:** objectives are display blocks; Reports reads them for Bloom counts only.
- **QA:** advisory Page check and Reports; `hax audit` is for component developers.
- **AI:**
  - None generates content in core.
  - Agent skills (a11y audit, instructional-element contract, i18n) guide coding agents, and agent sessions authored most commits in the cloned window (§4).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Component definitions update everywhere; content is copied |
| Updating a delivered course | Live site; learner keys survive edits only if the ID, resource or text holds |
| Localization and variants | None for content |
| Identity of items and records | Page UUID; block cascade (§1.3) |
| How AI writes reach content | Not in the product |
| How review or sign-off binds to content | None; git history only |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Surface | Both: WYSIWYG over HTML that is the source | One format for the block view and the text view | Authors can write invalid or unlabelled markup | haxProperties `canEditSource` |
| Schema evolution | Tolerant reader in each component | No migration runs; implementations swap freely | Legacy reads forever; no record of a page's form | #3113 tests; dev.to 2020 |
| Identity | Optional, cascading to a text hash | Works on unsaved and imported markup | Rewording or a slug change re-keys learner data | xapi.js |
| Design context | Displayed and mined | Bloom report with no new data entry | No link from objective to evidence | insights-analyzer.js |
| Scope | Platform for sites, not only courses | Portfolios and department sites | No banks or LTI passback | §3 |

## 8. Reversals and removals

- **R-151: Polymer to LitElement or vanilla HTMLElement.**
  - When: announced 10 Nov 2020, after Polymer 1.x to 3.x.
  - Stated reason: "progressive decoupling".
  - Effect: stored markup didn't change.
  - Claude's read: a stored format of tag plus attributes made a full framework swap free for content. The price is compatibility code in each component.
- **R-152: ELMS:LN (Drupal course network) to legacy, replaced by HAXcms.**
  - When: "In 2020 HAXcms matured to the point that it began to replace ELMS:LN's design layer", and "By 2022 all direct development on ELMS:LN effectively stopped" (ELMS:LN docs). The history page dates the theme-layer replacement to 2021. Both pages are undated, but the text in them is dated.
  - Stated reason: none beyond succession. The project calls ELMS:LN "effectively in legacy" and "feature and version complete", calls HAX and HAXcms its successors, and says new work is back-ported by script.
  - Claude's read: a database LMS-like network gave way to flat-file sites.
- **Lineage notes:**
  - The npm namespace moved from `@lrnwebcomponents` to `@haxtheweb` (Feb to May 2024; the old repo is not archived).
  - Version numbers moved from semver to calendar form (Jan 2026).
  - Activity keys gained the saved `resource`, with a one-time hand-off of saved progress.
  - `correct` became `data-correct`.
  - Gizmo `lifecycle` badges exist, but no element is marked deprecated.
- **Sources checked:** CHANGELOGs (empty stubs), npm times, project history pages, shallow git logs.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Git commit per operation, page revisions, outline history | HAXCMS.js, structureHistory.js |
| 1e | Not web-framework based | Blocks are standard custom elements (Lit) | webcomponents |
| 1f | Lock-in | Folder or zip; blocks render without the editor | Apereo; code |
| 6 | Review means reverse-engineering | Each block type's reported verbs, results and completion rule can be read in one registry, without running the content (per type, not per placement) | xapi-vocabulary.json |
| 7 | Exported assets not editable | Output is the source | site layout |
| 8 | Objectives unused | Mined from display cards for Bloom counts only | insights spec |

Nothing notable on: 1b, 1c, 1d, 1g, 2, 3, 4, 5, 9, 10.

## 10. Distribution and standing

**Channel:** institution-hosted (Penn State), research or nonprofit network (Apereo), and a hosting partner (Reclaim). Adoption outside Penn State is undocumented.

## 11. What users say

- 2019 ClassicPress thread: praise for the accessibility focus, and a request that the WordPress integration be "more streamlined" (6–9 May 2019).
- The Apereo page quotes Annie Hughes (Invent Penn State LaunchBox, which built its program on HAX): "our program has received overwhelmingly positive reviews from our users." The page is project-curated.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-155, P-156; extends P-142, P-52, P-54, P-118, P-151, P-50, P-33.
- **Pitfalls:**
  - Page URLs inside activity IDs.
  - Hash-of-text fallback keys.
  - Accessibility claims about authored content that no gate computes.
  - Compatibility code with no content version.
- **Feature scope:**
  - Component-declared report contract (verbs, results, completion rule in prose, checked registry) plus an objective reference per placement · Later, designed for in v1.
  - Report rules held as versioned data shared by editor chip and dashboard · v1.
- **ADR candidates:** a content-format version stamp per block, so lazy read-old/write-new migration is visible and can be bulk-run · Armature.
- **Open questions:**
  - "What is the editing surface?": HAX shows that a WYSIWYG view over HTML that is itself the source keeps block and text views in sync for free, at the cost of an unvalidated text form.
  - "Could accessibility be built in?": a fourth case where the claim outruns the gate, though a milder one. HAX does gate its components (axe tests on 252 of 260 element folders, run in CI on every PR). The ungated part is authored content, and that is the part SuperStructure would own.

## 13. Gaps

- No hands-on use. Not verified:
  - SCORM wrapper behaviour.
  - Whether a required alt field blocks a save.
  - Revision restore.
  - Docx split rules.
- Shallow clones, so the history before 30 Nov 2026 is from npm and project pages only.
- Download counts come from an undated cache.
- Use outside Penn State is unknown.
- No maintainer statement on agent-written code review practice.

## 14. Sources

All accessed 2026-12-09.

- Code: [haxtheweb/webcomponents](https://github.com/haxtheweb/webcomponents) (`HAXWiring.js`, `hax-gizmo-browser.js`, `user-action/lib/xapi.js`, `xapi-vocabulary.json`, `insights-spec.json`, `insights-analyzer.js`, `haxcms-page-audit.js`, `instructional-cadence`, `multiple-choice` tests, `bullet-check-list.js`, `page-break`, `ACCESSIBILITY-STATEMENT.md`, `.well-known/agent-skills/hax-instructional-element/SKILL.md`); [haxtheweb/haxcms-nodejs](https://github.com/haxtheweb/haxcms-nodejs) (`HAXCMS.js`, `JSONOutlineSchemaItem.js`, `structureHistory.js`, `entities.yaml`, `importDocx.js`, `boilerplate/site`); [haxtheweb/haxcms-php](https://github.com/haxtheweb/haxcms-php) (commit log); [haxtheweb/create](https://github.com/haxtheweb/create) (`audit.js`); [haxtheweb/issues](https://github.com/haxtheweb/issues) (`GOVERNANCE.md`, `SUSTAINABILITY.md`)
- npm registry: [@haxtheweb/hax-body](https://registry.npmjs.org/@haxtheweb%2fhax-body); [@lrnwebcomponents/hax-body](https://registry.npmjs.org/@lrnwebcomponents%2fhax-body); [@haxtheweb/haxcms-nodejs](https://registry.npmjs.org/@haxtheweb%2fhaxcms-nodejs); [@haxtheweb/create](https://registry.npmjs.org/@haxtheweb%2fcreate); [@haxtheweb/user-action](https://registry.npmjs.org/@haxtheweb%2fuser-action) (26.8.0, 26.11.0 and 26.12.0 tarballs)
- Project pages: [Apereo: HAX](https://www.apereo.org/programs/software/HAX); [HAX history](https://oer.hax.psu.edu/bto108/sites/haxcellence/welcome/community/history); [ELMS:LN documentation](https://lab.hax.psu.edu/documentation/elmsln); [Accessibility empowerment pledge](https://lab.hax.psu.edu/pledges/accessibility-empowerment); [hax.psu.edu llms.txt](https://hax.psu.edu/llms.txt); [Penn State news, 6 Nov 2024](https://www.psu.edu/news/arts-and-architecture/story/office-digital-learning-creates-platform-simplify-website-content); [elmsln/lrnwebcomponents](https://www.github.com/elmsln/lrnwebcomponents); [Death to Polymer (dev.to, 10 Nov 2020)](https://dev.to/btopro/death-to-polymer-long-live-litelement-and-htmlelement-36j7)
- Independent: [Higher Ed Dive, 5 Jul 2018](https://www.highereddive.com/news/online-course-development-made-easy/527081/); [ClassicPress forum, May 2019](https://forums.classicpress.net/t/accesibility-and-ux-in-hax/1179); [ecosyste.ms haxtheweb namespace](https://packages.ecosyste.ms/registries/npmjs.org/namespaces/haxtheweb); [pkgstats haxcms-nodejs](https://pkgstats.com/pkg:@haxtheweb/haxcms-nodejs)

Failed: api.npmjs.org download counts (connection refused through proxy); pkgstats showed no counts.
