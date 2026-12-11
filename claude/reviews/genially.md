Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#3ece97f0-ea64

# Review: Genially

Genially (Genially Web S.L., Córdoba, Spain) · as of 2026-11-30 · reviewer Claude · Light · tool type: 1. Block/rapid authoring (fits poorly: Genially is a free canvas; type 15, Storyline class, used as contrast) · basis: desk research, hands-on no, Amos's notes no · 48 sources opened (21 from the Nov 24 review, 27 new; 5 old sources re-opened and re-verified) · **evidence tier: A** (vendor pages, the vendor's plugin repo and wiki, plus independent sources: Capterra, G2, EuropeanStack, a public HTML export, the 2023 VPAT and practitioner threads) · backfilled to v2 2026-11-30 from the 2026-11-24 review

**Expected idea:** A design-led, no-code take on interactivity (presentations, games, interactive images) that Rise users also reach for. · **Held?** Partly. It is a closed trigger-action set over positioned items. Underneath, a 2023 plugin alpha exposes an item model with opaque IDs, and learner data leaves through SCORM, CSV and a webhook API on the top tier only. · **Matches queue description?** Yes.

## 1. What's different here

1. **A component SDK whose configuration form binds canvas items by ID.** In the plugin alpha (Aug–Dec 2023, invite only), a developer ships JavaScript plus a `manifest.json`. Its `configSchema` declares fields of eight types (`action`, `dropdown`, `itemRef`, `list`, `numberInput`, `switch`, `textInput`, `timeInput`), each labelled in six languages. Designers fill in the form in the editor:
   - an `itemRef` field picks a canvas item of an allowed type and stores `{$type:'itemRef', itemId}`;
   - an `action` field holds an interaction built in the normal recipe editor, which the code fires.

   Published plugins run sandboxed (project wiki and examples, from code). **Extends P-76** (developer-declared, type-filtered parameters) **and P-9** (a tier between recipes and code; contrast P-78). No publish path ever shipped: the FAQ says plugins can't be published until the alpha ends, and the last commit is dated 21 Dec 2023.
2. **One publish gate for every channel.** Edits stay in draft until "Publish changes". Then the link, every embed and every dynamic SCORM package update, with no re-upload, and tracking continues. SCORM export adds tracking presets (access, progress, scores, questions), scored slides with a pass mark, and "activities": ordered slide groups with prerequisites (vendor, 2026). **Extends P-37.** No version reaches learner records (P-38's limit; Claude's inference).
3. **Learner events pushed to customers' systems.** The Developer Center offers an API (stats, the list of creations) and webhooks for a question answered, a slide viewed, and a creation opened or closed. It is sold on Enterprise and Campus only, with no public payloads. **Extends P-93.**
4. **Instructive failure: brand-kit styles are presets.** The kit holds four text styles (Title 1, Title 2, Subtitle, Content). Vendor says edits to them "will not be applied to the text boxes you previously customized" (support article, undated). A Styles-menu command re-applies branding once; it is not a rule. **Confirms P-7**, now documented rather than inferred.

*If Genially disappeared:* we would lose the plainest shipped example of a closed, designer-sized interaction vocabulary on a free canvas.

## 2. Snapshot

A browser-based, freemium tool for interactive presentations, images, games, quizzes and short courses on a free canvas. It has 46M+ users (vendor), mostly teachers, plus an L&D tier with SCORM, xAPI, LTI and a brand kit. ID teams mostly use it to build one interaction and embed it in Rise or Storyline.

## 3. Baseline check

Type 1, Block/rapid authoring.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Templates and knowledge checks | Present | Templates and widgets, not blocks |
| Theme plus brand kit as a preset | Present | Documented (section 1) |
| SCORM, xAPI, link or embed | Present | Plus LTI 1.3 and Google Classroom |
| Account-free review link with comments | Partial | Guest editors and comments; no account-free link documented |
| Version list with restore | Present | Author and Edu360 only |
| AI draft, questions, translation | Present | Translation now "200 languages" (100+ on 24 Nov) |
| Languages as variants | Missing (unverified) | |
| Update without re-upload | Present | Dynamic SCORM |
| Accessibility claim or VPAT | Present | 2026 claim; VPAT from May 2023 |
| *Usually missing:* triggers, variables, conditions | Partial | Closed trigger-action set; no variables |
| *Usually missing:* author-time checks | Partial | Heading check only |
| *Usually missing:* open source export, terms, linked reuse, objectives | Missing | |

**Beyond the baseline:** the plugin SDK (alpha); webhooks and an API; per-learner tracking. **Fit:** poor. The canvas primitives (positioned items, depth, groups, show and hide) belong to type 15, without its timeline, variables or logic export.

## 4. Facts

- **Pricing** (re-verified 30 Nov 2026; vendor, EUR, billed annually):
  - Business: Pro €6, Master €20 per member, Author €40 per member, Enterprise custom.
  - Education: EduPro €4.99, Expert €9.99, Genius €12.50, Edu360 €25 per teacher, Campus custom.
  - A 40–60% sale was running. The Nov 24 mismatch is resolved: the comparison page quotes USD, and Capterra (21 Oct 2026) mixes education and business plans.
  - The Developer Center API is on Enterprise and Campus only.
- **Users:** unchanged (46M+, vendor). EuropeanStack (independent, Jul 2026): 201–500 staff, AWS Ireland, SOC 2 Type 2.
- **Market signals:** Capterra 4.3 (99 reviews); G2 category scores 8.5–9.0.
- **Source:** closed, on a Mongoose (MongoDB) backend per vendor npm packages. IDs are 24-hex ObjectId-style strings or UUIDs (Claude's inference).

## 5. Data model

No content schema, export format or API reference is public. The developer site refused automated access, help bodies render client-side, and the HTML export is an app shell. The model below comes from the 2023 plugin API (from code), feature pages, the old support site and a public export.

```
Workspace {plan; admins; AI access restriction ("in some plans"); ≤5 LTI connections;
   Developer Center connection {name, team token}}            [documented; token fields inferred from help keywords]
  BrandKit {≤2 logos, animated loader, link; 4 text styles Title 1 | Title 2 | Subtitle |
     Content {font, bold, italic, underline, uppercase, colour}; palettes; asset library;
     team templates; custom domain}                                               [documented]
Genially {id 24-hex; title; draft | published ("Publish changes"); versions (restore:
   Author, Edu360); access public | invited | password | domain-restricted; analytics
   on/off; access screen alias | email | number}            [documented; ID from a public export]
  Slide {events entering | entered | exiting | exited}                    [from plugin API, 2023]
    Item {itemId (24-hex or UUID); type rich-content | widget-video | widget-audio | chart |
          area | group | image | pin | svg | text | activity; x, y, rotation, opacity, shown;
          parentSlide; parentItem (group); depth}              [from plugin API; depth from help title]
      Text {text, color, fontSize, fontFamily} · Image {source} · Svg {colors, sourceSvg} ·
      ChartTable {data[][]} · Iframe {postMessage ↔ 'message' event}         [from plugin API]
      Interactivity* {trigger, action}; several per item since Jan 2023
         (runtime type named InteractivityActionSnapshotOut)     [documented UI; name from plugin API]
      item events click | visible | hidden | drag* | drop | change | message | focus | blur  [plugin API]
    Question {type (~11), scored?, feedback, conditional actions, bank}   [documented UI; schema unrecovered]
  ScormSettings {1.2 | 2004 | xAPI; dynamic on/off; tracking access | progress | scores |
     questions; scored slides; pass mark; activities = ordered slide groups + prerequisites}  [documented]
  PluginScript (alpha) {manifest: scriptId '@dev/name', main, version (unused), scope 'slide',
     configSchema.fields[] {name, label{en,es,fr,de,it,pt-br}, type, canBeNull,
     defaultValue{$type,…}, accept[ItemType], itemFields[], canCreate, defaultItems[]};
     storage scopes instance | script | genially | global (browser localStorage)}  [from code and wiki, Aug–Dec 2023]
LearnerRecord {alias | email | number, first access, visits, duration, pages viewed n/%,
   questions right/wrong, open responses} → CSV                                   [documented]
Developer Center {API: stats, creations list; webhooks: question answered, slide viewed,
   creation opened/closed}                              [existence documented; payloads unrecovered]
SCORM interaction IDs; xAPI verbs and activity IDs                                [unrecovered]
```

- **Hierarchy:** shallow. A creation holds slides, which hold items; groups are the only nesting. SCORM activities are the only grouping above the slide, so a course is one creation or several embedded ones.
- **Identity:** plugin configuration binds items by opaque ID, so a binding should survive a move or restyle (from code). Unverified: IDs after duplication or translation, and IDs in SCORM or xAPI.
- **Versioning:** draft, published and restorable versions; every channel serves the latest publish. Nothing puts a version in learner records (inferred).
- **Variants:** none found. Plugin labels are localized; content is not.
- **Design context could attach** to SCORM activities, or through an ID-bound reference field like `itemRef` (Claude's inference).

## 6. How it works

- **Authoring:** a template or an AI Builder prompt leads to canvas editing. Whether widgets are copied or linked is undocumented.
- **AI:** vendor says admins can restrict members' AI access "in some plans", with granularity undocumented. This corrects the Nov 24 "each user".

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Team templates; copy semantics (inferred) |
| Updating a delivered course | One publish gate; tracking continues |
| Localization and variants | AI translation; variant model unknown |
| Identity of items and records | Opaque IDs; reported IDs unknown |
| How AI writes reach content | Directly onto the canvas |
| How review binds to content | Comments only; no approval |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Change | Presets plus a one-off re-apply | Simple | Brand edits miss customized text | Support article |
| Extensibility (added) | Recipes plus an SDK held in alpha | Safety | Nothing beyond recipes reaches designers | Plugin wiki |
| Delivery | Live, through one publish gate | No re-upload | No version in learner data | LMS page |
| Data exit (added) | Webhooks on the top tier only | Revenue | Others get CSV; no public schema | Plans pages |

## 8. Reversals and removals

Checked: What's new (undated), the old support site's "Updates January 2023", the plugin repo and wiki history, the plans pages and the SCORM blog post (updated May 2023). No dated removal was found. Changes worth dating:

- **Plugin alpha:** planned for late August 2023; last commit 21 Dec 2023. It is absent from the 2026 feature list, but there is no deprecation notice.
- **January 2023:** several interactions per element, user tracking, questions with CSV export, and screen reader and alt-text support.
- **SCORM tracking:** grew from three presets (May 2023) to four plus activities (2026).

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1b | Export after every change | Publish gate removes it | LMS page |
| 1c | No CSS-like styling | Brand-kit styles are presets | Support article |
| 1f | Lock-in | API exposes stats and creations, not content; top tier only | Developer Center |

Nothing notable on: 1a, 1d, 1e, 1g, 2–10 (the Nov 24 rows hold).

## 10. Distribution and standing

Free tier and education sharing. The Nov 24 hypotheses stand.

## 11. What users say

New: interactions are hard to find (Capterra, Feb 2026); the support chatbot invented features (Capterra, Jun 2025); a refund complaint (G2, about Mar 2026).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** none new. Extends P-76, P-9, P-37 and P-93. Confirms P-7 and P-38's limit.
- **Pitfalls to avoid:** an SDK with no publish path; data APIs with no public schema; presets named like styles.
- **Feature scope candidates:**
  - NEW (from Genially backfill): a component configuration contract. Each component declares typed fields (content references by stable ID, recipe actions, values) with localized labels, and designers fill them in · Later, designed for in v1 · Genially's form makes code configurable without code.
  - Kept: the Nov 24 rows.
- **ADR candidates:** positioned content (kept). New evidence: items are x, y, depth and group records.
- **Open questions:**
  - New evidence for "Should Storyline-level interactivity start as a closed set…", "How should style changes reach existing courses?", "Should learner answer data flow back…" and "Build a hosted delivery layer…".
  - New (from Genially backfill): should third parties extend components through a declared configuration schema?

## 13. Gaps

- No hands-on use, package or LRS capture. SCORM IDs and xAPI statements remain unrecovered.
- Developer Center payloads and authentication are unknown, because the site refused automated access.
- help.genially.com still returns only metadata.
- Unknown: the plugin feature's status after 2023; AI translation output; where dynamic SCORM is hosted; the brand-kit article's date.
- The interactivity and question schemas are inferred from the UI.

## 14. Sources

Opened 2026-11-30 (new):
- [Genially pricing and plans](https://genially.com/plans/)
- [Genially for teachers and schools: plans](https://genially.com/plans/education/)
- [All features](https://genially.com/features/)
- [Developer Center (feature page)](https://genially.com/features/developer-center/)
- [Brand Kit (feature page)](https://genially.com/features/brand-kit/)
- [Analytics and assessment](https://genially.com/features/analytics-and-assessment/)
- [Components](https://genially.com/features/components/)
- [Sharing and publishing](https://genially.com/features/sharing-and-publishing/)
- [Genially AI](https://genially.com/features/ai/)
- [Help: Download your genially as a dynamic SCORM package (metadata only)](https://help.genially.com/en_us/download-your-genially-as-a-dynamic-scorm-package-SkxAkk8SC)
- [Help: How to download a Genially (metadata only)](https://help.genially.com/en_us/how-to-download-a-genially-SJS85wB3s)
- [Help: Arrange and change the depth of elements (metadata only; lastmod 27 Nov 2026)](https://help.genially.com/en_us/how-to-arrange-and-change-the-depth-of-elements-in-genially-HkmzcvH2o)
- [Help: Connect Genially to your tools from the Developer Center (metadata only)](https://help.genially.com/en_us/how-to-connect-genially-to-your-tools-from-the-developer-center-SJpW8jd0zx)
- [Help center sitemap](https://help.genially.com/sitemap.xml) and [articles sitemap 1](https://help.genially.com/sitemap-articles-1.xml)
- [SCORM + Genially (blog, Feb 2022, updated May 2023)](https://blog.genially.com/en/scorm/)
- [Add text styles to your Brand Kit (old support site)](https://support.genial.ly/en/support/solutions/articles/80001049105-add-text-styles-to-your-brand-kit-in-genially)
- [Updates January 2023 (old support site)](https://support.genial.ly/en/support/solutions/articles/80001058762-updates-january-2023)
- [Genially and accessibility (old support site)](https://support.genial.ly/en/support/solutions/articles/80001056961-genially-and-accessibility)
- [Genially on GitHub (org)](https://github.com/genially)
- [Genially/plugins repo: README, manifests and example code (git clone; commits 8 Aug–21 Dec 2023)](https://github.com/Genially/plugins)
- [Genially/plugins wiki: Home, API, Manifest, Limitations, FAQ, Examples (git clone; edits Aug–Nov 2023)](https://github.com/Genially/plugins/wiki)
- [npm registry search: genially](https://registry.npmjs.org/-/v1/search?text=genially)
- [API Tracker: Genially (no API data)](https://apitracker.io/a/genially)
- [Capterra: Genially (21 Oct 2026)](https://www.capterra.com/p/146861/Genially/)
- [EuropeanStack: Genially review 2026 (Jul 2026)](https://europeanstack.com/software/genially)
- [G2: Genially vs ThingLink](https://www.g2.com/compare/genially-vs-thinglink)
- [Public Genially HTML export, Poder Judicial de Costa Rica: USE INSTRUCTIONS.PDF](https://controlinterno.poder-judicial.go.cr/Cursos/ControlInterno/Modulo1/animations/5de4944a73922e0fa8f59f81/USE%20INSTRUCTIONS.PDF) and [genially.html](https://controlinterno.poder-judicial.go.cr/Cursos/ControlInterno/Modulo1/animations/5de4944a73922e0fa8f59f81/genially.html)

Re-opened and re-verified 2026-11-30 (first opened 2026-11-24): [Homepage](https://genially.com); [What's new](https://genially.com/features/whats-new); [eLearning authoring tool](https://genially.com/solutions/elearning-authoring-tool/); [LMS integration](https://genially.com/features/lms-integration/); [Genially vs Articulate 360](https://genially.com/compare/genially-vs-articulate/).

Opened 2026-11-24 (Nov 24 review, kept):
- [Genially interactions](https://genially.com/features/interactions), accessed 2026-11-24
- [Genially accessibility](https://genially.com/features/accessibility), accessed 2026-11-24
- [Genially AI Builder](https://genially.com/features/ai-builder/), accessed 2026-11-24
- [Genially help: interactive questions (metadata only)](https://help.genially.com/en_us/interactive-questions-on-genially-H1_tCj1en), accessed 2026-11-24
- [ACR/VPAT Genially View page, May 2023 (Kennesaw State)](https://accessibility.kennesaw.edu/advanced_accessibility_solutions/docs/ACR_-_VPAT_Genially_View_page_May__2023%201.pdf), accessed 2026-11-24
- [EU-Startups: Genially raises €17M (Sep 2021)](https://www.eu-startups.com/2021/09/cordoba-based-genially-raises-e17-million-to-make-interactive-content-a-global-standard/), accessed 2026-11-24
- [Xataka: Genially past 15 million users (Sep 2021)](https://www.xataka.com/empresas-y-economia/alternativa-cordobesa-al-powerpoint-se-expande-mundo-asi-ha-pasado-genially-side-project-a-superar-15-millones-usuarios), accessed 2026-11-24
- [The Objective: Genially (Aug 2023)](https://theobjective.com/economia/2023-08-04/genially-plataforma-creativa-telefonica-onu/), accessed 2026-11-24
- [Capterra: Genially reviews, page 2](https://www.capterra.com/p/146861/Genially/reviews/?page=2), accessed 2026-11-24
- [TrustRadius: Articulate 360 vs Genially](https://www.trustradius.com/compare-products/articulate-360-vs-genially), accessed 2026-11-24
- [G2: Genially features (no Genially data returned)](https://www.g2.com/products/genially/features), accessed 2026-11-24
- [Atomi Systems: Genially review 2026 (competitor)](https://atomisystems.com/elearning/genially-review-2026-features-pricing-and-elearning-alternatives/), accessed 2026-11-24
- [360Learning: Genially integration](https://360learning.com/integrations/genially/), accessed 2026-11-24
- [E-Learning Heroes: Embedding Genially interactions in Rise](https://community.articulate.com/discussions/discuss/embedding-genially-interactions-in-rise/849009), accessed 2026-11-24
- [E-Learning Heroes: Incorporar Genially en Rise 360 (Jan 2022)](https://community.articulate.com/discussions/rise-360/incorporar-genially-en-contenido-de-rise-360), accessed 2026-11-24
- [E-Learning Heroes: Genially embed in Rise (example)](https://community.articulate.com/discussions/share-examples/genially-embed-in-rise/1245586), accessed 2026-11-24

Failed or not relevant:
- developers.genially.com: WebFetch "robots.txt unreachable" (2 tries); a Wayback copy was blocked and a reader proxy rejected the URL.
- support.genial.ly Releases folder, "Releases" article and "Brand Kit in Genially" article: robots unreachable.
- The shell proxy blocked genially.com and the export host, the GitHub API returned 403, and the WordPress plugin API was blocked.
- Opened but not about Genially: a Smartcat integrations page and a glama.ai MCP server page.
