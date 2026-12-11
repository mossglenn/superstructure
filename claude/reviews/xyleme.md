Snapshot as of 2026-11-26. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#900189b0-9611

# Review: Xyleme (now MadCap Create and MadCap Syndicate)

Xyleme, MadCap Software (acquired Dec 2023) · as of 2026-11-26 (backfilled to v2 from the Nov 19 review) · Reviewer: Claude · Depth: Full · Tool type: 2. Structured single-source and content management · Basis: desk research; hands-on no; Amos's notes no · Sources opened: 14 distinct pages (4 on Nov 19, 11 on Nov 26, the Create FAQ in both) · **Evidence tier: C → B** (primary vendor docs and release notes; independent text limited to one 2016 trade review, one partner-style blog and rating counts)

**Expected idea** (queue "Why review it"): a structured XML LCMS that keeps authors "on rails" at a cost to creativity, the structure-vs.-freedom trade-off behind the hybrid question · **Held?** partly: the rails are documented (no XML editing, architect-defined objects), but the cost to creativity rests on a competitor's account and 2016–19 reviews; current G2 ratings are high and textless · **Matches queue description?** yes

## 1. What's different here

*If Xyleme disappeared, which idea would be lost?* The clearest case in the series of **structure the author never sees but always feels**, plus a review step that freezes the content under review.

- **Review that locks the content while it is open.** A third-party account says Xyleme's review engine sends each reviewer a separate instance and locks the content until the review is complete; comments are then flagged implement, rejected or completed (InfoPro blog, undated; Create FAQ). Every other reviewed tool lets authors keep editing under open review, or catches staleness afterwards with a hash (DQ). **New → P-57.** Single source for the lock; mechanism details undocumented.
- **Hidden XML with an immutable, rollback-able history and a raw export.** Components are "recombined like building blocks" into topics and lessons; there is "no way" to edit the XML in the system; every check-in and every publish to Syndicate is tracked in a "full and immutable history" with rollback; raw XML plus media can be exported (Create FAQ, Nov 26). **Confirms** the type-2 baseline; the hidden-but-exportable combination is a variant, not a card.
- **Translation scoped by master-language diff.** The vendor says Create gives "visibility into the changes between versions in the master language," so XLIFF rounds carry only what changed (Create FAQ). **Extends P-52**: a third answer to stale translations beside Fluent's re-keying and Oppia's per-segment flags (vendor claim; segment matching undocumented).
- **Structured content served to AI agents over MCP.** Syndicate's Fall 2026 release lets agents query its semantic retrieval through an authenticated MCP URL, adds AI content maps and batch AI classification, and ingests Flare, Create and IXIA content (press release, 8 Oct 2026; MadCap blog, 5 Aug 2026, which calls the first MCP release "AI Search and RAG tools"). Classification is human-in-the-loop: users review, accept, reject or modify every recommendation. **Extends P-32** (a second shipped MCP read surface, scope rules unknown) and **confirms P-24**. It serves content, not design context.
- **Most instructive failure: opaque imports.** Storyline and Captivate content imports only in its original format, so it sits as a black box inside the single source (Create FAQ, Nov 19). Single-sourcing stops at the first imported interaction.

## 2. Snapshot

Xyleme was a Boulder, Colorado XML LCMS for enterprise learning content, bought by MadCap Software (maker of Flare) in December 2023. It is now sold as MadCap Create (authoring) and MadCap Syndicate (delivery, search and analytics; the moved page still says "SyndicateAI"), aimed at enterprise content operations rather than individual designers.

## 3. Baseline check

Type 2, structured single-source and content management.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Reuse by reference, with "where used" | Present | Linked components; built-in Where Used reporting |
| Several outputs from one source | Present | HTML5, SCORM, AICC; Word, PDF and PowerPoint |
| Style separate from content | Present | Responsive output templates |
| Lifecycle or review states; per-item history | Present | Component check-in/out; immutable history with rollback; review lock |
| Translation through XLIFF or derived layers | Present | Master-language change view |

Usually-missing items: design context missing (no objectives fields anywhere; "unlimited metadata" and custom fields are the only hook); term values bound to presentation not found; approachable onboarding missing ("requires a period of adjustment," Learning Guild 2016). Beyond baseline: a built-in xAPI LRS in Create, and MCP retrieval in Syndicate. No review lens for type 2.

## 4. Facts

- **Maturity:** founded 2004; Bow River Capital owner from 2021; MadCap closed the acquisition 15 Dec 2023 (announced 11 Jan 2024).
- **Deployment:** SaaS only, US and EU regions, plus a Create Desktop app (Create FAQ).
- **Pricing:** Create and Syndicate licensed separately, "based on the number of editors and learners" (Create FAQ). G2's listing shows a vendor-supplied "Basic $48,000 per user per year" (Nov 26; unverified, likely a contract floor); GetApp listed about USD 48,000 to start (Nov 19).
- **Target users:** enterprise content operations; vendor-named customers include 3M, Cisco, Christus Health, T-Mobile and VMware (2024).
- **Market signals:** G2's former Xyleme profile now redirects to "MadCap Syndicate": 4.6 from 21 reviews (page modified 11 Nov 2026; no review text retrieved). MadCap Create on G2: 5.0 from one review. GetApp: 2.2/5 from 5 reviews (2018–19).
- **Output standards:** HTML5, SCORM 1.2/2004, AICC, xAPI; a thin SCORM package served from the platform (Learning Guild, 2016).
- **Source format:** proprietary "flexible XML," not editable in the system; raw XML export.

## 5. Data model

No schema, API reference or export file was opened. The model is assembled from vendor documentation and labelled.

```
Course / deliverable          -- documented: rendered through output templates (eLearning, Word, PDF, PowerPoint)
 └─ Lesson / Topic            -- documented (names only; "larger content objects")
     └─ Component*            -- documented: text | image | table | video; "building blocks"
          linked, not copied; Where Used report             -- documented
          check-in / check-out per component                -- documented
          history: every check-in and publish, immutable, rollback -- documented
          metadata: unlimited fields, global vocabularies, custom fields -- documented
Variant = publish filtered by metadata (role, region, language, product, user profile) -- documented (features page; InfoPro)
Translation = XLIFF per language (29) + diff against previous master version -- documented (vendor claim)
Review = per-reviewer instance; content locked while open; comment {status: implement | rejected | completed} -- third-party (InfoPro) + documented (FAQ)
Imported Storyline/Captivate = opaque package node            -- documented
Learner records = built-in xAPI LRS (Create); analytics back from Syndicate channels -- documented
Syndicate index = semantic index → content maps, AI classification, MCP retrieval -- documented (2026 releases)
Objective / outcome           -- not found in any source
Stable IDs, branching, rename and re-import behaviour -- unknown
```

- **Enables:** component reuse with impact visibility; audience variants from metadata rather than copies; review that cannot drift from what was reviewed (if the lock works as described).
- **Prevents:** authors changing the structure; templates are configured by architects (Claude's inference from the no-XML-editing rule and the configuration-heavy accounts).
- **Identity:** linking, Where Used and rollback require stable component IDs (Claude's inference); how IDs behave in export or re-import is unknown.
- **Versioning:** per component, per check-in and per publish; whether learner xAPI records name the published version is unknown.
- **Design context:** the "unlimited metadata" and global vocabularies on any object are the nearest hook for objectives; no source shows them used that way.
- **What would reveal more:** a raw XML export, or two public repos that process Xyleme XML exports (Ben408/XylemeXPath-XSLT; thefonso/xml_to_coursera_converter), which this run was not given access to.

## 6. How it works

- **Authoring model:** structured, non-WYSIWYG editor; Word, PowerPoint, Excel, PDF and HTML import; Storyline and Captivate stay opaque.
- **Design context:** none; structure is document structure.
- **Collaboration, review and handoff:** component check-in/out; per-reviewer review instances with a content lock; internal and external reviewers; comment status.
- **QA and checks:** Section 508 output claimed; no authoring-time checks documented in the FAQ.
- **Output and interoperability:** multi-format publishing; Syndicate pushes to LMSs, portals, chatbots and apps and pulls analytics back; raw XML export.
- **AI features:** optional, switchable AI; Sidekick "Kicks" (custom AI actions); never trains on customer data (Create FAQ). In Syndicate (2026): semantic search, duplication analysis, content maps, batch classification with human review, MCP retrieval.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Linked components update everywhere; Where Used shows impact |
| Updating a delivered course (and learner progress) | Thin SCORM package or Syndicate push; progress handling unknown |
| Localization and variants | XLIFF per language with master-language diff; audience variants from metadata filters |
| Identity of items and records | Component identity implied by linking and history; IDs undocumented |
| How AI writes reach content | Sidekick actions in Create; Syndicate classification proposals accepted or rejected by users |
| How review or sign-off binds to content | Content locked while a review is open (third-party); approval workflow |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure: architect ↔ author ↔ inferred | Imposed by architect templates | Consistency and reuse at scale | Authors feel the rails; setup needs specialists | dominKnow comparison (partisan); Learning Guild 2016 |
| Surface: direct ↔ text/code ↔ both | Form-like editor; XML hidden | Structure can't be broken | No hand-editing of source; adjustment period | Create FAQ; Learning Guild |
| Reuse: copy ↔ link ↔ link with override | Link | One update everywhere | No override documented | Create FAQ |
| Change: one-off edit ↔ persistent rule | Metadata filters as persistent variant rules | Variants without copies | Rules live in metadata, not visible in content | Features page; InfoPro |
| Review: edit freely ↔ lock while reviewed | Lock | Comments always match the reviewed text | Authors wait on slow reviewers | InfoPro |
| Source: hosted ↔ files | Hosted, raw XML export | Governance plus exit path | Export isn't a working source | Create FAQ |
| Delivery: package ↔ live | Live (thin package, Syndicate) | Updates without re-upload, since 2016 at least | Separate licence | Learning Guild; Create FAQ |
| Design context: absent ↔ linked | Absent | — | Alignment lives elsewhere | All sources |
| AI role: generates ↔ proposes ↔ checks | Proposes (classification) and serves (MCP) | Human gate on tagging | AI never sees design intent | MadCap blog, Aug 2026 |

## 8. Reversals and removals

- **Brand absorption and repositioning (extends R-09).** xyleme.com/faq now 302-redirects to the MadCap Create FAQ; madcapsoftware.com has a "Xyleme has moved" page listing Create and SyndicateAI; G2's Xyleme profile redirects to "MadCap Syndicate" (all Nov 26). The 2026 Syndicate releases center on semantic search, Flare and IXIA tech-docs ingestion, classification and MCP (Gilbane, 2 Apr 2026; press release, 8 Oct 2026). Stated reason: none beyond "AI enablement" for corporate content. Claude's read: the durable asset was the structured repository plus delivery channel; the learning-authoring identity is fading into a cross-docs content platform.
- **Naming drift:** "SyndicateAI" on the moved page and Create FAQ, "MadCap Syndicate" in 2026 releases; no dated rename notice found.
- **MCP date ambiguity:** the MadCap blog (5 Aug 2026) describes an initial MCP release; the press release (8 Oct 2026) announces MCP support in the Fall release.
- Checked: Create FAQ and features, moved page, 2026 release coverage, MadCap blog. No Create changelog or deprecation page exists publicly, so features dropped from legacy Xyleme or Bravo are unknown.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1b | Export after every change | Thin package and Syndicate push | Learning Guild; Create FAQ |
| 1a | No version control | Immutable per-component history with rollback, no branching | Create FAQ |
| 2 | No single editable format | One XML source for courses, handouts and slides | Create FAQ |
| 5 | Collaboration duplicates files | Check-in/out on shared components | Create FAQ |
| 6 | Review means reverse-engineering design | Review is locked to content, but carries no design rationale | InfoPro |

Nothing notable on: 1c–1g, 3, 4, 7, 8, 9, 10.

## 10. Distribution and standing

- **Channel:** parent (MadCap) and a different buyer (content operations, tech-docs teams via Flare and IXIA).
- **Standing:** evidence is mixed: harsh 2018–19 GetApp reviews of the editor, but 4.6 from 21 G2 reviews on the renamed Syndicate profile, with no text retrieved. Claude's hypothesis: value lands with content operations, so the product follows the docs buyer.

## 11. What users say

- **Praise:** the single-sourcing concept, reusable objects, analytics, support (2018–19); high G2 scores now, unreadable.
- **Complaints:** non-WYSIWYG editor needs adjustment (2016); slow, unintuitive editor and drafting elsewhere (2018–19).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** new P-57 (review locks content); extends P-52, P-32, P-08 (metadata-driven audience variants); confirms P-03, P-19, P-24, P-37; R-09 extended.
- **Pitfalls:** hidden but rigid structure; opaque imports that break single-sourcing; review locks that stall authors.
- **Feature scope candidates:** master-language change view for translators · Later, designed for in v1 · needs segment identity; review bound to a frozen revision (lock or snapshot) · Open · compare P-18 and P-57.
- **ADR candidates:** translation staleness strategy (diff vs. re-key vs. flags) · Armature · from Xyleme backfill.
- **Open questions:** new: should imported third-party interactions enter the single source, or stay declared external assets with their own identity? New: should review freeze content (lock) or snapshot it and flag later edits (hash)? More evidence for "who defines structure."

## 13. Gaps

- The review lock rests on one undated third-party blog describing pre-MadCap Xyleme; whether Create keeps it is unverified.
- XML schema, IDs, branching and metadata defaults remain unrecovered; a raw export or the two public Xyleme-XML repos would show them.
- G2 review text and the basis of the USD 48,000 figure; what Syndicate's MCP scopes and authenticates; whether xAPI records name a version.
- No hands-on use; no Amos notes file.

## 14. Sources

Opened Nov 26 2026:
- [MadCap Create FAQ](https://www.madcapsoftware.com/products/create/faq/) (vendor; also opened Nov 19; xyleme.com/faq redirects here)
- [MadCap Create features](https://www.madcapsoftware.com/products/create/features/) (vendor)
- [Xyleme has moved](https://www.madcapsoftware.com/xyleme-has-moved/) (vendor)
- [MadCap Syndicate Fall 2026 release adds AI and MCP support](https://techintelpro.com/news/ai/agentic-ai/madcap-syndicate-fall-2026-release-adds-ai-and-mcp-support) (press release, 8 Oct 2026)
- [MadCap updates MadCap Syndicate platform](https://gilbane.com/2026/04/madcap-updates-madcap-syndicate-platform/) (Gilbane, 2 Apr 2026)
- [Syndicate AI enablement](https://www.madcapsoftware.com/blog/syndicate-ai-enablement/) (MadCap blog, 5 Aug 2026)
- [MadCap Syndicate reviews (former Xyleme profile)](https://www.g2.com/products/xyleme/reviews) (G2)
- [MadCap Create reviews](https://www.g2.com/products/madcap-create/reviews) (G2)
- [Toolkit: Xyleme: a different approach to authoring](https://learningguild.com/articles/1989/toolkit-xyleme-a-different-approach-to-authoring) (independent, Learning Guild, 28 Jun 2016)
- [Learning content development the agile way with Xyleme](https://www.infoprolearning.com/blog/learning-content-development-the-agile-way-with-xyleme/) (InfoPro Learning; says unaffiliated; undated)

Opened Nov 19 2026:
- [MadCap SyndicateAI features](https://www.madcapsoftware.com/products/syndicate/features/) (vendor)
- [Authoring tool comparison: dominKnow ONE vs Xyleme](https://dominknow.com/blog/authoring-tool-comparison-dominknow-one-vs-xyleme) (competitor, Nov 2025)
- [Xyleme reviews](https://www.getapp.com.au/software/2044911/xyleme-lcms) (GetApp)

Not accessible: [Ben408/XylemeXPath-XSLT](https://github.com/Ben408/XylemeXPath-XSLT) and [thefonso/xml_to_coursera_converter](https://github.com/thefonso/xml_to_coursera_converter) (GitHub repos not enabled for this run); the Bravo webinar deck on SlideShare (not fetched).
