Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#9541cf80-5d51

# Review: Pressbooks

Pressbooks (Book Oven Inc., Montreal) · as of 2026-11-29 (originally reviewed 2026-11-22; backfilled to v2 2026-11-29) · reviewer Claude · depth: Light, with pricing and market rows kept because it is also a hosted service · tool type: 2. Structured single-source and content management · basis: desk research and source code; hands-on no; Amos's notes no · 66 sources opened (22 from Nov 22, 8 of them re-opened; 44 new, 29 of them source files) · evidence tier: A (code, vendor docs, institutional guides; the independent side is thin).

**Expected idea:** WordPress-based open textbook and OER platform with built-in H5P and Canvas integration, widely adopted by higher-ed systems and consortia: shows how higher-ed authors actually publish. · **Held?** yes. In this model, remix *is* publishing: every section carries its own licence and lineage. · **Matches queue description?** partly. H5P is built in. LMS integration is generic (Common Cartridge plus a paid LTI 1.3 layer), not Canvas-specific.

## 1. What's different here

- **Licence and lineage travel with each section and gate remix across instances — Extends P-05.** From code (`Cloner`):
    - Cloning runs over the source book's public REST API, so it works between networks.
    - Each section is checked against its own licence (`pb_section_license`), falling back to the book licence.
    - "No derivatives" and all-rights-reserved sections are skipped silently, so a clone can be partial.
    - Each cloned section stores `pb_is_based_on` (source permalink), exposed as schema.org `isBasedOn`; the theme walks the chain over HTTP.
    - The gate is a three-URL deny-list, so custom network licences (`…/no-license/#slug`) appear to pass. Claude's reading; not tested.
- **A live two-way diff with no stored base — Extends P-05 (limits).** Source comparison sets each section beside "the current version of the original" (Galway guide); the theme runs `wp_text_diff` on two texts the browser posts (from code). Without a base, upstream edits and local adaptations look alike (Claude's inference). Nothing pulls.
- **Glossary occurrences carry a term ID, but only on the web — Extends P-06.**
    - Occurrences are written as `[pb_glossary id="<term post ID>"]free text[/pb_glossary]`.
    - In every export the shortcode becomes a plain `<span>`, so PDF and EPUB lose the link to the definition.
    - List anchors key on the title, not the ID. "Show in glossary list" is just publish versus private status (from code).
    - The Google Docs importer (6.44.0, Aug 2026) turns `[GT]term[/GT]` markers plus a `term: definition` section into term records, matched by normalised title; existing definitions are left unchanged (from code; also **extends P-72**).
- **Pedagogical callouts as theme-styled classes — Extends P-07.** Learning Objectives, Key Takeaways, Exercises and Examples are `<div class="textbox textbox--…">` blocks that themes style consistently. The header text is written into the content in the editor's interface language, and the body is free HTML (`textboxes.js`), so nothing can read them as data.
- **Instructive failure — Confirms the type-2 baseline (no design context).** The schema.org mapping leaves `educationalAlignment, educationalUse, timeRequired, typicalAgeRange, learningResourceType` as a code `TODO` (`inc/metadata/namespace.php`). No fetched PHP file mentions "objective".

*If Pressbooks disappeared,* the idea lost would be a remix network: licence-checked, attributed copies with public provenance on every section.

## 2. Snapshot
Pressbooks is a WordPress Multisite book platform that outputs a webbook, PDF, EPUB and Common Cartridge from one source. Faculty and library publishing programs use it, often on consortium networks (vendor: 500+ institutions, 20,000+ books, 29 Nov 2026).

## 3. Baseline check
Type 2.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Reuse by reference, where-used | Missing | Copy only (clone, import); IDs referenced only within a book |
| Several outputs | Present | |
| Style separate from content | Present | One revisioned CSS each for web, ebook and PDF |
| Lifecycle states; per-item history | Partial | Revisions on every section (API `version-history`); statuses pick outputs, not review stages |
| Translation via XLIFF or layers | Missing | A translation is another book |
| Partial: term values bound to presentation | Missing | |
| Usually missing: design context | Missing | schema.org TODO |
| Usually missing: approachable onboarding | **Present** | "Easy to learn" (2025 case study, CEO co-author); bought with a flat model |

**Beyond the baseline:** cross-instance remix with per-section licence and lineage; publication status as an output filter (private = exports only, web-only, publish = both; Extends P-08).

## 4. Facts
- **Maturity:** GPL-3.0 since 2011. Latest release 6.46.1 (18 Nov 2026), after about 70 releases since Jul 2024. Requires PHP 8.3 and WordPress 7.1.5. Star and contributor counts unverified.
- **Pricing (re-checked 29 Nov 2026, unchanged):** Institutional from $5,999/yr; Shared from $15,999/yr (Results included in both). Self-Publisher $12 or $40/mo. Accessibility add-on $299 or $499/yr.
- **Market:** the 2025 case study gives about 200 enterprise subscribers serving about 600 institutions.
- **Outputs:** PDF (Prince 16 default since Jun 2026), EPUB 3, XHTML, Pressbooks XML (WXR), Common Cartridge 1.1–1.3. No SCORM, xAPI or cmi5.
- **AI:** none shipped; an anti-AI-indexing setting (2025) and robots rules blocking crawlers from `/wp-json/` (Aug 2026).

## 5. Data model

```
Network (WordPress multisite)                                             [from code]
  licence taxonomy: 8 built-in CC/PD/ARR terms + network custom terms
  Book = one site; public URL is its identity
    metadata post (one per book): pb_* fields → schema.org Book at /pressbooks/v2/metadata
      {name, inLanguage, license, isBasedOn = pb_is_based_on (source book URL),
       audience (free text), about (BISAC), author|editor|translator → contributor terms}
      // TODO: educationalAlignment, educationalUse, timeRequired, typicalAgeRange, learningResourceType
    front-matter | back-matter {type term from a book-trade list: dedication, colophon, glossary…}
    part (hierarchical) ─< chapter {post_parent, menu_order, chapter-type standard|numberless}
      every section: post ID, slug, status draft|private(exports)|web-only|publish(both),
        WP revisions; meta {pb_show_title, pb_short_title, pb_subtitle, pb_authors[],
        pb_section_license (else book licence), pb_is_based_on (source section permalink)}
      content = HTML + shortcodes: [pb_glossary id=<term ID>]free text[/pb_glossary],
        [h5p id=<H5P ID>], attachment IDs; textbox = <div class="textbox textbox--<type>">
    glossary term {post ID, title (display + list anchor), definition (limited HTML),
      glossary-type terms, status publish=listed | private=tooltip only, revisions}
    custom-style posts web | epub | prince (CSS, revisions); theme options
Clone (over public REST API, any network)                                 [from code]
  per section: licence (section else book) vs deny-list {by-nd 4.0, by-nc-nd 4.0, no-license}
  Transition {type, oldId, newId} → rewrite [pb_glossary id], [h5p id], attachments
  pb_is_based_on set to the immediate source only; theme walks isBasedOn chain by HTTP, cached
Source comparison: wp_text_diff(source text, clone text) posted by the browser   [from code; fetch inferred]
Results (proprietary): per section, graded H5P list, scheme best|avg|first|last, date window,
  max score captured from an author's own attempt                         [vendor docs]
```

- **Identity:** integer post IDs, local to a book, remapped inside shortcodes on clone and import. Across books, identity is a URL, so a slug rename orphans downstream `isBasedOn` (inferred).
- **Lineage:** one hop is stored and overwritten on re-clone. The chain holds only while every intermediate book stays public.
- **Versioning:** per-save revisions; no edition object. Practitioners keep a hand-written version page and archive PDFs (Pub101 2025; CUNY guide).
- **Variants:** none; languages and adaptations are separate books.
- **Design-context hooks:** schema.org `educationalAlignment`, the objectives textbox, and the per-section graded-H5P list.

## 6. How it works
Classic editor only: Gutenberg is still hidden in 6.46.1, per the 6 Nov 2018 decision (stability, custom statuses, accessibility). QA covers the Editoria11y add-on and the link checker; nothing checks alignment.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copies; a drift display, no pull |
| Updating a delivered course | Webbook and LTI pages live; PDF and EPUB re-export |
| Localization and variants | Separate books |
| Identity | Book-local IDs; cross-book URLs |
| How AI writes reach content | No AI |
| Review binding | None |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Reuse | Copy with public lineage | Adaptation without coupling | No propagation; two-way diff only | Cloner; theme handler |
| Structure | Fixed book hierarchy, book-trade types | Fast faculty onboarding | No pedagogical types | Taxonomy; textboxes.js |
| Licence | Per section, deny-list | Partial remix of mixed works | Unknown licences pass | Licensing; Cloner |
| Delivery | Live pages, LMS by link | No re-upload | Learner data in a paid layer | NM guide; LTI notice |
| Openness | Open core and API | Exit, self-hosting | Grading and comparison are paid; API closed to crawlers | Case study; PR #4531 |

## 8. Reversals and removals

| What changed | When | Stated reason | Claude's read |
|---|---|---|---|
| **R-75** Open-source LTI 1.1 provider deprecated and archived; grading moved to the proprietary Results for LMS (LTI 1.3, AGS), first an add-on and now included in Enterprise plans; core dropped its LTI references | Notice keyed to 30 Jun 2021 and 30 Jun 2022 IMS dates; core 6.22.0, 6 Jan 2025 | "This specification being retired" | A standards change moved learner-data delivery out of the open core; self-hosters lost grade passback |

Smaller changes:
- My Catalog deprecated (Jun 2026; Q4 2026 target; still in code at 6.46.1).
- Google Docs importer went from "security audit" (Jun 2026) to shipped with the narrow `drive.file` scope (Aug 2026).

Not reversals: Gutenberg stance (unchanged since 2018); a theme rename (Mar 2026). Checked: CHANGELOG (Jul 2024–Nov 2026), 2025–2026 release notes (none after June 2026), pressbooks.org blog.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Section revisions; editions by hand | API; Pub101 |
| 4 | Handoff isn't standard | Clone with public `isBasedOn` is the de facto OER handoff | Cloner |
| 3, 8 | Alignment unseen; objectives unused | Free-HTML box; alignment is a TODO | textboxes.js; metadata |

Nothing notable on: 1b–1g, 2, 5, 6, 7, 9, 10 (Nov 22 rows hold).

## 10. Distribution and standing
Public mandate and funders, plus institution-hosted networks; Nov 22 hypotheses stand. The 2025 case study notes little community development on the open core.

## 11. What users say
Praise: easy to learn, good-looking output (case study 2025). Workarounds: hand-kept version pages, PDF snapshots in repositories, "cursory" analytics (Pub101, Apr 2025).

## 12. Implications for SuperStructure (all Claude's leans)
- **Pattern cards:** no new card; extends P-05, P-06, P-07 (callouts as theme-styled classes), P-08, P-72. Adds R-75.
- **Pitfalls:** one overwritable URL hop as lineage; deny-list licence gates; baseless diffs; term identity lost in some outputs.
- **Feature scope (new):**
    - Per-section licence and derived-from records that gate remix and write attribution · Later, designed for in v1 · mixed-licence works need section granularity.
    - Three-way "upstream changed / we changed" view from a stored base · Later · the two-way diff can't separate them.
    - Term occurrences that keep the term ID in every output · v1 · terms as values fail if one output drops identity.
- **ADR candidates:**
    - Multi-hop derived-from records with the base revision, never overwritten · Armature.
    - Licence as a typed record with allow-list semantics · Armature.
    - Emit schema.org/LRMI `educationalAlignment` from objective links · Tool · cheap OER discoverability that Pressbooks left as a TODO.
- **Open questions (new evidence):** *Divergence display* (two-way diff, no base); *What does it output?* (still no SCORM; grading in a paid LTI 1.3 layer).

## 13. Gaps
- No hands-on use. Results / LTI 1.3 code isn't public, so grade records are vendor-described only.
- The comparison script wasn't found (handler only). The custom-licence gate behaviour is untested.
- H5P attempt storage, and what scores do after an activity edit, are undocumented.
- GitHub API not enabled for `pressbooks/pressbooks` (stars, contributors, blame dates); raw files used instead.
- Word-import glossary handling unchecked.

## 14. Sources
New, accessed 2026-11-29 (source files from `raw.githubusercontent.com`, `dev` branch):
- [CHANGELOG.md](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/CHANGELOG.md)
- [inc/posttype/namespace.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/posttype/namespace.php)
- [inc/class-taxonomy.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/class-taxonomy.php)
- [inc/shortcodes/glossary/class-glossary.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/shortcodes/glossary/class-glossary.php)
- [inc/cloner/class-cloner.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/cloner/class-cloner.php)
- [inc/entities/cloner/class-transition.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/entities/cloner/class-transition.php)
- [inc/metadata/namespace.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/metadata/namespace.php)
- [inc/class-metadata.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/class-metadata.php)
- [Metadata endpoint controller](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/api/endpoints/controller/class-metadata.php)
- [Section metadata endpoint controller](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/api/endpoints/controller/class-sectionmetadata.php)
- [inc/api/namespace.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/api/namespace.php)
- [inc/class-licensing.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/class-licensing.php)
- [inc/editor/namespace.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/editor/namespace.php)
- [assets/src/scripts/textboxes.js](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/assets/src/scripts/textboxes.js)
- [assets/src/scripts/glossary.js](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/assets/src/scripts/glossary.js)
- [inc/modules/export/namespace.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/modules/export/namespace.php)
- [WXR export class](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/modules/export/wordpress/class-wxr.php)
- [WXR import class](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/modules/import/wordpress/class-wxr.php)
- [Google Docs importer class](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/modules/import/googledocs/class-googledocs.php)
- [inc/class-styles.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/class-styles.php)
- [composer.json](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/composer.json)
- [pressbooks.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/pressbooks.php)
- [hooks-admin.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/hooks-admin.php)
- [inc/class-catalog.php](https://raw.githubusercontent.com/pressbooks/pressbooks/dev/inc/class-catalog.php) (existence only)
- [pressbooks-book theme: inc/actions/namespace.php](https://raw.githubusercontent.com/pressbooks/pressbooks-book/dev/inc/actions/namespace.php)
- [pressbooks-book theme: functions.php](https://raw.githubusercontent.com/pressbooks/pressbooks-book/dev/functions.php)
- [pressbooks-book theme: inc/helpers/namespace.php](https://raw.githubusercontent.com/pressbooks/pressbooks-book/dev/inc/helpers/namespace.php)
- [pressbooks-lti-provider README (archived)](https://raw.githubusercontent.com/pressbooks/pressbooks-lti-provider/main/README.md)
- [pressbooks-network-catalog CHANGELOG](https://raw.githubusercontent.com/pressbooks/pressbooks-network-catalog/main/CHANGELOG.md)
- [PR #4531: bot crawling endpoints](https://github.com/pressbooks/pressbooks/pull/4531)
- [PR #4432: Google Docs import](https://github.com/pressbooks/pressbooks/pull/4432)
- [Release notes category page](https://pressbooks.com/category/news/release-notes/)
- [Pressbooks Product Updates: March 2026](https://pressbooks.com/news/release-notes/pressbooks-product-updates-march-2026/)
- [Release notes: Pressbooks Results (Jan–Mar 2025)](https://pressbooks.com/news/release-notes/pressbooks-results/)
- [Clone a Book (Pressbooks guide)](https://pressbooks.pub/guide/chapter/clone-a-book)
- [Can you 'clone' a Pressbooks book? You can now (31 Aug 2017)](https://docs.pressbooks.org/blog/2017/08/31/can-you-clone-a-pressbooks-book-you-can-now/)
- [Pressbooks and Gutenberg (6 Nov 2018)](https://docs.pressbooks.org/blog/2018/11/06/pressbooks-and-gutenberg/)
- [pressbooks.org blog index](https://pressbooks.org/blog/page/1/)
- [Planned deprecation notice: Pressbooks LTI Provider plugin](https://pressbooks.community/t/planned-deprecation-notice-pressbooks-lti-provider-plugin/1715)
- [Three Models for Sustaining Open Source Software: Pressbooks (McGuire, Brailey, Gray, 2025)](https://opentextbc.ca/sertcasestudies/chapter/pressbooks/) (partly vendor-authored)
- [Pub101: Develop a textbook (Open Education Network, 11 Apr 2025)](https://open.umn.edu/oen/blog/pub101-develop-a-textbook-2025) (independent)
- [Versioning History (CUNY Pressbooks Guide)](https://pressbooks.cuny.edu/cunypressbooksguide/back-matter/versioning-history/)
- [Appendix C: Tracking Updates (JMU guidelines)](https://pressbooks.lib.jmu.edu/guidelines/back-matter/appendix-c-tracking-updates/) (not relevant: guideline changelog)
- [Live chapter via REST API (Palomar guide, chapter 90)](https://pressbooks.palomar.edu/guide/wp-json/pressbooks/v2/chapters/90) (from API)

Also fetched and only searched (no findings cited): class-contributors, class-book, admin metaboxes, XHTML export, interactive content and H5P classes, attachments and complex shortcodes, TOC and posts controllers, import base class, vanilla WXR export, cloner downloads, container; theme content-single.php and book.js.

Re-opened 2026-11-29 (first opened 2026-11-22): [Pressbooks home](https://pressbooks.com); [Enterprise plans](https://pressbooks.com/enterprise-plans/); [Self-Publisher plans](https://pressbooks.com/self-publisher-plans/); [Product Updates: June 2026](https://pressbooks.com/news/release-notes/pressbooks-product-updates-june-2026/); [Product updates 2025](https://pressbooks.com/news/release-notes/pressbooks-product-updates-2025/); [Accessibility Authoring Tool](https://pressbooks.com/?p=42050); [Source Comparison (Galway)](https://openpress.universityofgalway.ie/guide/chapter/source-comparison-for-cloned-books/); [Configure Chapters as Graded Activities](https://networkmanagerguide.pressbooks.com/?p=174).

Kept from the Nov 22 review, accessed 2026-11-22: [pressbooks/pressbooks on GitHub](https://github.com/pressbooks/pressbooks); [Product Updates: April 2026](https://pressbooks.com/news/release-notes/pressbooks-product-updates-april-2026/); [Book Cloning (Nebraska)](https://pressbooks.nebraska.edu/guide/chapter/book-cloning/); [Glossaries (Nebraska)](https://pressbooks.nebraska.edu/guide/chapter/glossaries/); [Users & Collaborators (Nebraska)](https://pressbooks.nebraska.edu/guide/chapter/users/); [Standard Textboxes (eCampusOntario)](https://ecampusontario.pressbooks.pub/oerdevelopmentguide/chapter/standard-textboxes/); [Use the Editor](https://pressbooks.pub/guide/?p=272); [Custom Styles](https://pressbooks.pub/guide/chapter/apply-custom-styles); [Common Cartridge Export](https://pressbooks.pub/networkmanagerguide/?p=546); [Import Options (Oklahoma State)](https://open.library.okstate.edu/pressbooks/chapter/pressbooks-import-options/); [UVU case study](https://pressbooks.com/success-stories/empowering-faculty-to-create-interactive-learning-materials-without-publisher-dependency/); [Support Role: Instructional Designer (Open Oregon)](https://openoregon.pressbooks.pub/opencurriculum/part/chapter-22/); [Pressbooks (Wikipedia)](https://en.wikipedia.org/wiki/Pressbooks); [AACE interview with Hugh McGuire (2022)](https://aace.org/review/pressbooks-gamechanger-in-open-access-publishing-an-interview-with-founder-and-ceo-hugh-mcguire/).

Failed: GitHub API tree (not enabled for this run); Maricopa source-comparison guide and pressbooks.pub Results guide (client error); Palomar section metadata endpoint (robots disallowed); shell curl to the Palomar site (proxy 403); about 20 guessed raw paths (404), including any public Results or LTI 1.3 repo.
