Snapshot as of 2026-12-09. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#b31f08d5-3bed

# Review: Confirm Authoring (Learning Pool Authoring, the Adapt-based editor; product name in its help articles "Authoring - Library Content")

Learning Pool Authoring (Learning Pool, now Confirm; formerly "The Adapt Builder") · as of 2026-12-09 · reviewer: Claude · **Light** · tool type: 1. Block/rapid authoring · basis: desk research only (vendor help center on both domains, Learning Pool and Confirm product pages, roadmap, three G-Cloud 15 documents, one trade article); hands-on no; Amos's notes no · 25 pages opened · **evidence tier: B** (primary vendor docs only; independent sources cover corporate events, not features; every help article is undated)

**Expected idea:** A commercial Adapt-based editor claiming several languages in one course file and "smart revision": whether it closed the language and identity gaps the open Adapt editor left. · **Held?** Partly. Languages: yes, the editor closes the open tool's gap ("Language Picker not yet compatible with the authoring tool"), but by copying a version and validating a JSON round trip, with no link or stale flag. Identity: no evidence either way. "Smart revision" is not change tracking or re-release: it is **assessment-first remediation routed by learning-objective codes** shared by questions and teaching components. That is the more useful finding, though not a new mechanism (GIFT and dominKnow have relatives; see item 1). · **Matches queue description?** Partly. No product called "Confirm Authoring" was found. The Adapt tool lives on as the editor bundled with Confirm's off-the-shelf library, still called "Learning Pool Authoring" in its product description. The "Learning Pool Authoring" name itself now also labels Elucidat in G-Cloud 15 (Jan 2026).

## 1. What's different here

1. **Objective codes shared by questions and teaching components, read by the runtime to route remediation (Extends P-56 as a shared-key variant, retagged from New in verification: GIFT already routes remediation by concept keys shared by assessment and content, P-146 and P-70, and dominKnow already does objective-scoped test-out, P-56; partly fills the type-1 "usually missing" objectives-as-records item).** The Learning Objectives extension holds objectives as course-level records: Code (required), Title (required), optional Description and Classes. Authors paste the same code into the extension settings of assessment questions *and* content components. In a Smart Revision course the learner starts on the assessment. A pass means "the course will mark as complete and will not require the learner to revise any content". A fail means "the course will direct them to the content within the course based on the questions they got incorrect". The Assisted Learning extension runs this routing; its settings (listed on the Smart Revision page) include "Display 'Code' in results", "Bypass results on retake" and "Reset assessment on retake". The Badges extension reads the same codes (Learning Objectives extension help), and the Learning Objectives extension can show an "achievement" toast when all content for an objective is complete (Smart Revision help) (vendor help, all undated). Against P-56 (dominKnow), where the unit that carries the objective *contains* its questions and pages, here the alignment is a **link by a shared code across any position in the course**. An item can sit anywhere, and Claude infers that a component could carry more than one code; the help doesn't say. The vendor's Content Library service definition says "Smart Revision applies to our Assessment-Based Compliance" collections (G-Cloud 15, 23 Jan 2026), so it ships in Learning Pool's own titles (scale not stated).
   - **Instructive limits (vendor says, plus Claude's inference):**
     - The code is a free string pasted by hand into each component. The setup help tips Windows clipboard history (Win+V), and the roadmap lists "Learning Objectives: Usability improvements" ("Create dynamic drop down lists for learning objectives") under "Considering". Nothing validates that a code exists, that every assessed code has content, or the reverse.
     - The routing depends on page order and view-completion. Content should follow question order, and the help warns that content "set to mark on view... can cause issues" (that it can silently complete another objective's content is Claude's reading). Authors are told not to set a lock type, to disable the menu, and not to include Bookmarking or the Page incomplete prompt.
     - Nothing documents per-objective reporting to SCORM or xAPI.
2. **Several languages in one course inside the editor, by cloned version plus a validated JSON round trip (Extends P-90; confirms the open Adapt gap closed).** Language → Add new language clones a chosen course version ("essentially duplicating the course"). Download gives a JSON file. Upload runs Validate, which checks the file's structure against the target version and flags each string with a tick or a warning, and Apply writes it. In non-default languages the theme and extensions are locked, and structural edits are allowed but should be "as minimal as possible". The Language Picker adds per-language text direction (LTR/RTL) and a "Restore course state on language change" toggle. With the toggle off, progress resets on a switch. With it on, the course "attempts to restore" progress, which may fail if structures differ. In the LXP the language follows the user's platform language (vendor help, undated). Claude's inference: this is the framework's model (structure-identical copies sharing `_id`s, reviewed in Adapt) put in the editor. Its integrity check runs at import against structure, as with Synthesia's XLIFF import (P-25). Nothing flags a translation when the master changes, and no link record ties the language versions together.
3. **Most instructive lineage: a general editor shrunk into a library-customisation tool, its name passed to the acquired product (lineage note, not a reversal).** The editor was Learning Pool's Adapt Builder. A free hosted "Learning Pool Authoring" was announced on 4 Feb 2016 ("From April this year... available online and completely free"; "a hosted version of Adapt"). The help articles now call the product "Authoring - Library Content" (Getting started: it "used to be called Adapt Builder" and "started its life as The Adapt Builder"); the help-center category itself is titled "Authoring", served from helpcenter.confirm.com as well as learningpool.zendesk.com. Learning Pool's own G-Cloud 15 authoring service (22 Jan 2026) is "Learning Pool Authoring (Elucidat) Public Sector Edition" and never mentions Adapt. Adapt appears only as one tool its custom-build service can work in. Confirm's release-notes category covers nine products, including Elucidat Author and Create, but not this editor. Its roadmap ("LP Authoring"; it names neither Adapt nor Elucidat) lists mostly maintenance as released or coming (error-message improvements, a vertical nav, ongoing infrastructure updates, asset antivirus scanning), with four usability items under "Considering". Confirm's library page (opened 9 Dec 2026) says the library "includes access to our authoring tool", which it doesn't name. No deprecation notice was found.

*If this tool disappeared:* we would lose the only reviewed type-1 tool whose runtime reads author-assigned objective codes on both questions and teaching content to decide what each learner must study.

## 2. Snapshot

A hosted, form-based editor over the Adapt framework (course → page → article → block → component, plus extensions). Today it is sold mainly as the editor for customising, rebranding and translating Learning Pool/Confirm library titles, with "100% editing access" to subscribed lessons (G-Cloud 15 Content Library).

## 3. Baseline check

Type 1, Block/rapid authoring.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Block or page-template library with knowledge checks | Present | Adapt components plus quick-start assessment wizard, randomised blocks, question banks |
| Theme plus brand kit | Present (preset) | Customisable course theme, "up to 10 menus" (vendor says) |
| SCORM, xAPI, link/embed | Present | SCORM 1.2/2004, xAPI; offline build without tracking; LXP delivery |
| AI draft, questions, translation | Missing (not found) | No AI feature in any page opened; machine translation offered as a library service, not an editor feature |
| Languages as variants in one course | Present | Cloned versions + JSON round trip (item 2) |
| Update without re-upload | Missing (not found) | Publishing builds a SCORM package; edits blocked until unpublish (unnamed publishing page, product inferred) |
| Accessibility claim | Present | Collections "AA WCAG 2.1", JAWS, NVDA, VoiceOver, TalkBack (vendor says) |
| *Split:* account-free review link with comments | Present | Review copy at "a unique URL... without the need for an account" (product description); previews shared for comment; resolving and new review copies not re-verified |
| *Split:* version list with restore | Unverified | "Clone from" a course version implies versions; no history or restore documented |
| *Split:* author-time checks | Partial | Translation import validation only |
| *Split:* real-time co-editing | Unverified | Shared courses within an organisation can be copied and edited |
| *Usually missing:* objectives as records linked to items | **Partial (found shipped)** | Code + title records linked by hand-entered code to questions and content, read at runtime by remediation routing, badges and a toast; no alignment view and no author-time check (item 1) |
| *Usually missing:* open source export | Unverified | "Download" exists; whether it yields Adapt source JSON is undocumented |
| *Usually missing:* term values, linked reuse, triggers, find-and-replace | Missing (not found) | |

**Beyond the baseline:** objective-coded remediation routing (P-56 extension); a per-objective achievement toast; Dyslexia Helper and single-submit assessment extensions. No type-1 lens exists. Depth went to languages, smart revision and lineage.

## 4. Facts

- **Maturity:** Adapt Builder (about 2014–15; trade item not opened) → free hosted Learning Pool Authoring (announced in a blog post of 4 Feb 2016, free from April 2016) → "Authoring - Library Content" as the product name in help articles on the Confirm help center (undated; seen 2026). Learning Pool was an Adapt founder with Kineo and Sponge (Adapt review). The brief's HT2 Labs lineage isn't supported by any page opened (the 2016 blog doesn't mention HT2).
- **Corporate:** Learning Pool acquired Elucidat (23 Oct 2025) and Confirm (19 May 2026) and rebranded as Confirm (10 Aug 2026) (Elucidat review, citing an eLearning Industry press release and a Training Industry press release). A Jan 2026 trade article on Learning Pool's authoring names only Elucidat Author and Create.
- **Pricing:** bundled with library subscriptions; no list price.
- **Output:** SCORM 1.2/2004, xAPI, offline HTML. **Source:** Adapt JSON underneath; translation files are JSON; source export undocumented.
- **Other Confirm authoring lines:** Elucidat Author, Create (formerly Elucidat), and "Adaptive Editing" (Poet) for adaptive compliance content, whose translation is an Excel round trip (locked "hash, location, and en" columns; the hash's role as row key is undocumented) with an "Approximate Match" under which formatting-only edits such as bolding don't clear existing translations (help, undated). That makes at least four editors under one vendor.

## 5. Data model

Inferred from vendor help, on top of the Adapt framework model in the Adapt review; nothing confirmed from an export.

```
Course (Adapt course; theme; extensions locked once languages exist)          [help]
  Language versions: cloned from a chosen course version; per-language
     {code, text direction, disabled, name, confirm texts}                    [help]
     translation file = JSON of language strings; Validate vs target structure [help]
  learning objectives[] {code (required), title (required), description?, classes (CSS)?} [help: Smart Revision; Adapt field name not documented]
  page → article → block → component                                          [help: key concepts]
     component._extensions.learningObjectives = "<code>" (hand-entered)        [help; field name inferred]
  Assessment {tracking SCORM|xAPI, pass mark, attempts, single submit, randomise} [help]
  AssistedLearning {enabled, show code in results, bypass results on retake,
     reset assessment on retake, pass message, prompt texts}                  [help: Smart Revision]
  Publish: build → SCORM zip | offline zip; content locked until unpublish     [help, product inferred]
Learner state / per-objective reporting: undocumented                          [—]
```

- **Enables:** one objective key read by assessment results, remediation routing, badges and toasts. Questions and teaching content can sit anywhere and still be joined.
- **Prevents:** checking alignment. The code is a typed string with no picker, no where-used list and no coverage view. The model also gives no way to tell a stale translation from a current one.
- **Identity:** objective codes are author-set and stable by construction. Whether component `_id`s or block tracking IDs survive copy, language cloning and republish is undocumented, so the R-18 question remains open for this editor.
- **Design context:** the objective record is the design-context slot, the only one in any Adapt-based tool reviewed. It holds a title and description, with no evidence or rationale fields.

## 6. How it works

- **Authoring model:** form editor, often starting from a purchased library title (copy, rebrand, translate).
- **Design context:** objective records read by the runtime (route, badge, toast); no human-facing alignment view.
- **Review:** account-free review URL (vendor says); comment workflow details not re-verified. "Comment and Review improvements: Tagging" is under "Considering" on the roadmap.
- **QA:** translation import validation; nothing on objectives.
- **AI:** none found.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copies (library titles, shared courses) |
| Updating a delivered course (and learner progress) | Unpublish, edit, republish, re-upload; progress effect undocumented |
| Localization and variants | Cloned language versions, JSON round trip validated against structure, learner switch with optional restore |
| Identity of items and records | Author-set objective codes; content IDs undocumented |
| How AI writes reach content | n/a |
| How review or sign-off binds to content | Comments on review copies; no sign-off |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Design context | Linked by code and read at runtime, not checked | Learners skip what they've shown they know | Silent failures: missing or mistyped codes, order-dependent completion | Smart Revision help; roadmap |
| Structure | Imposed by library titles; authors customise | Fast localisation of a catalogue | General authoring is secondary; the product is marketed as the library's tool | Help category; Confirm library page |
| Variants | Copies validated at import | Translator round trips are safe structurally | No staleness; structure frozen in practice across languages | Multi-language help |
| Scope | Bundled feature of a content library | Distribution through library sales | No independent roadmap or release notes; the name moved to Elucidat | G-Cloud 15; release-notes category |

## 8. Reversals and removals

- **Lineage note (no dated decision; not a reversal):** general authoring tool → library-content editor, with the "Learning Pool Authoring" name reused for Elucidat by 22 Jan 2026 (G-Cloud 15). Stated reason: none. Claude's read: after buying Elucidat, the vendor kept the Adapt editor where it pays, in customising its own Adapt-built catalogue, and put the new product under the old name. This matches Adapt R-148, where vendors keep the runtime and invest little in a general editor.
- Checked: Confirm release-notes category (2026), the authoring roadmap (undated), help categories on both domains, the 2016 blog, G-Cloud 15 documents. The Enterprise Times rebrand article failed.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 3 | SMEs can't see alignment | Alignment exists as codes but is visible only to the runtime; no view | Smart Revision help |
| 8 | Objectives sit unused | Objectives are records that drive what each learner studies | Learning Objectives help |
| 5 | Collaboration duplicates files | Languages live in one course; library titles are still copied | Multi-language help |

Nothing notable on: 1a–1g, 2, 4, 6, 7, 9, 10.

## 10. Distribution and standing

- **Channel:** a suite bundle. The editor comes with Confirm's off-the-shelf library and compliance titles. Evidence of independent standing: none (no reviews found, no release notes).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** extends P-56 (shared-key variant, retagged from NEW-1 in verification; prior in P-146), P-90; P-25 (contrast: structure check, no base check), P-46 (contrast: no evidence keyed to the alignment).
- **Pitfalls:** objective references typed as free strings; routing that depends on content order and view-completion; locking theme and extensions once languages exist.
- **Feature scope:** objective-scoped remediation routing generated from Armature alignment records (assessment items and teaching blocks linked to the same objective ID), with an author-time check that every assessed objective has teaching content · Later, designed for in v1.
- **Open questions:** new evidence for "Should paired pre- and post-assessment be a design-time feature…": a shipped vendor pattern uses one assessment as pre-test, gate and remediation router per objective. Also new evidence for "Should objective tags reach items, or stop at pages?": here they reach both items and teaching components, and the runtime reads them.

## 13. Gaps

- No hands-on use, export file or SCORM capture. Unverified: tracking-ID behaviour across publish, copy and language cloning (R-18); whether "download" yields Adapt source; whether objectives reach `cmi.objectives` or xAPI; whether a component can carry several codes; version history.
- All help articles are undated, so I can't date when Smart Revision or in-editor languages shipped. The publishing page doesn't name its product.
- I found no vendor statement on the editor's future under Confirm. "Confirm Authoring" isn't a product name I could find.

## 14. Sources

All accessed 2026-12-09.

- Vendor help (learningpool.zendesk.com): [Product Description: Authoring](https://learningpool.zendesk.com/hc/en-us/articles/17553979207837-Product-Description-Authoring); [Smart Revision](https://learningpool.zendesk.com/hc/en-us/articles/26318100680221-Smart-Revision); [Assisted learning](https://learningpool.zendesk.com/hc/en-us/articles/5444990778385-Assisted-learning); [Learning Objectives extension](https://learningpool.zendesk.com/hc/en-us/articles/5444478617105); [Setting up learning objectives](https://learningpool.zendesk.com/hc/en-us/articles/5444639861521); [Multi-language](https://learningpool.zendesk.com/hc/en-us/articles/6321527278737-Multi-language); [Language Picker](https://learningpool.zendesk.com/hc/en-us/articles/24998461442205-Language-Picker); [Translations and languages (LMS, not the editor)](https://learningpool.zendesk.com/hc/en-us/articles/6248720498065-Translations-and-languages); [Getting started](https://learningpool.zendesk.com/hc/en-us/articles/4558673394449-Getting-started); [Creating and managing courses](https://learningpool.zendesk.com/hc/en-us/articles/4559259724433-Creating-and-managing-courses); [Publishing](https://learningpool.zendesk.com/hc/en-us/articles/10595991183005-Publishing)
- Vendor help (helpcenter.confirm.com): [Product Description: Authoring](https://helpcenter.confirm.com/hc/en-us/articles/17553979207837-Product-Description-Authoring); [Authoring category](https://helpcenter.confirm.com/hc/en-us/categories/4557637433617-Authoring); [Getting started section](https://helpcenter.confirm.com/hc/en-us/sections/4557907389201-Getting-started); [The key concepts](https://helpcenter.confirm.com/hc/en-us/articles/4558142548625-The-key-concepts); [Release Notes category](https://helpcenter.confirm.com/hc/en-us/categories/38100493105693-Release-Notes); [Translating in Authoring - Adaptive Content (Poet)](https://helpcenter.confirm.com/hc/en-us/articles/15488771305373-Translating-in-Authoring-Adaptive-Content-Poet)
- Vendor pages: [Learning Pool: Taking Adapt Learning to the next level, free version for all (4 Feb 2016)](https://learningpool.com/blog/taking-adapt-learning-to-the-next-level-free-version-for-all); [Learning Pool Authoring roadmap](https://learningpool.com/roadmaps/authoring); [Confirm: Off The Shelf Workplace Learning Courses](https://www.confirm.com/scale-up/products/library)
- G-Cloud 15 (vendor-authored): [Learning Pool Authoring (Elucidat) Public Sector Edition, 22 Jan 2026](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/documents/92438/876193186116944-service-definition-document-2026-01-22-1832.pdf); [Learning Pool Custom Built E-learning Content, 21 Jan 2026](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/documents/92438/897401311451771-service-definition-document-2026-01-21-1553.pdf); [Learning Pool Content Library, 23 Jan 2026](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/documents/92438/704168272355460-service-definition-document-2026-01-23-1149.pdf); [Me Learning: Public Sector Authoring Tool Licenses (Adapt), screening only](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/services/630875006018803)
- Independent: [Training Industry: Learning Pool's acquisitions support vision for end-to-end learning ecosystem (Winter 2026, mod. 22 Jan 2026)](https://trainingindustry.com/magazine/winter-2026/learning-pools-acquisitions-support-vision-for-end-to-end-learning-ecosystem/)

Failed: Enterprise Times, "From Learning Pool to Confirm" (10 Aug 2026; client error).
