> **SUPERSEDED (2026-11-25).** Amos clarified that the goal is not to compare or score tools. It is to bring out distinctive ideas and to set a baseline of functionality for each tool type, as input to designing new ID tools. That work now lives in:
> - `claude/tool-review-template.md` (v2, option C, with data models)
> - `claude/tool-baselines.md`
> - `claude/pattern-library.md`
>
> The mechanism tables in section 2.4 seeded the pattern library. The comparison card, the matrix and the options in sections 2.1, 3 and 4 were not adopted. The page is kept below for history only.

---

# Review set analysis: ways to compare tools, and template improvements

Draft, 2026-11-25. Written by Claude from the 34 snapshot files in `claude/reviews/`, which cover 35 tools (the two alignment repos share one review). I didn't re-read the digest tabs. dominKnow ONE has a review in the digest but no snapshot, so it's left out here. **Everything below is Claude's suggestion or lean. Amos hasn't decided any of it.**

## 1. Headline findings

1. **The reviews compare each tool against Amos's problem list, not against each other.** Each review re-argues the same two conclusions in prose: design context is missing, and distribution beats differentiation. About 30 of the 35 "Why it won or stayed niche" sections end on distribution. When the same conclusion keeps coming back, the finding is settled. It should become a coded field, so the words in each review go to what's new.
2. **The problem-list table (section 9) says very little.** Row 1 bundles seven problems into one, so the answers come out as "Mixed" or "Partly." Rows 3, 6, 8 and 10 read "Not addressed" for most tools. For non-authoring tools (Rustici, sextant, tracebook) most rows are "n/a."
3. **The thinnest evidence is where it matters most.** The Rise review is the baseline for a Rise-first strategy, yet it opened 2 pages and leaned on search excerpts, which breaks the template's own research rule. Xyleme opened 5 pages, Flare 4 and LiaScript 3. Later reviews opened 15 to 43. None of the 35 had hands-on use.
4. **The key comparator is missing.** Storyline, the ceiling nearly every review cites, has no review. dominKnow has no snapshot. The passing-mention rule skips Adapt, OLI Torus and Mindsmith.
5. **Comparing by mechanism is more useful for decisions than comparing by tool.** Spread across the reviews are 5 to 9 different answers to questions like "what happens when shared content changes?" Each of those questions maps to an existing digest ADR candidate. Section 2.4 pulls them together.

## 2. Ways to compare

### 2.1 Comparison card: a coded profile for every tool

A short block of fixed-vocabulary fields at the top of each review. Kept as YAML front matter in the snapshot, it lets a script or Claude build the cross-tool matrix without anyone re-reading 35 reviews.

| Field | Vocabulary |
|---|---|
| Category | authoring · courseware platform · design/mapping · runtime/framework · item/assessment · delivery · QA/evidence |
| Maturity | commercial product · established open project · early project · prototype |
| Evidence | tier A / B / C (see 2.6) · hands-on: none / Claude-browser / Amos |
| Primary author | designer · SME · faculty · developer or AI agent · researcher |
| Editing surface | blocks · free canvas · graph · structured form · text/markup · code · spreadsheet · outline/map · document |
| Source openness | closed · closed with partial exit (XLIFF text, read-only API) · standard exit (QTI, OLX, WXR) · open file |
| Objectives live as | none · text · tag/metadata · tracking target · linked record |
| Objectives read by | nothing · humans (display/report) · AI once · runtime · checks |
| Terms as values | none · partial · yes |
| Styles as rules | preset · rules |
| Reuse | copy · copy + diff · copy + wholesale sync · link · link + override |
| Delivered-course update | re-export · dynamic package · live link/LTI · dispatch proxy · immutable snapshot · learner-progress policy stated (y/n) |
| Localization | none · copy per language · in-course variants · derived layers |
| Review binding | none · comments · comments + status · lifecycle states · revision-bound |
| AI write path | none · generate-then-edit · reviewed proposals · revision-bound proposals |
| Author-time checks | none · structural · accessibility · alignment (list all that apply) |
| Identity | none · positional · names · author IDs · generated IDs |
| Distribution channel | see 2.5 |
| Problem coverage | 0–3 per atomic problem (1a–1g, 2–10); 0 none, 1 claimed, 2 partial, 3 solid |

### 2.2 Design context: where objectives live × what reads them

This is a draft placement of all 35 tools, taken from the snapshots.

| Objectives live as ↓ / read by → | Nothing | Humans (display, reports) | AI once | Runtime | Checks |
|---|---|---|---|---|---|
| **None** | Rise, Xyleme, Flare, LiaScript, Genially, BranchTrack, Rustici, quiqui, living-syllabus, tracebook, qti-components, 360Learning | | Coassemble, Xerte (generation input, then discarded) | | |
| **Text** | | Scenari, Pressbooks, Easygenerator, Learning Designer, Cognota, eXeLearning, deliberate-lesson-planning | | | |
| **Tag / metadata** | Obojobo | TAO, Open edX, DQ, sextant (names as report keys) | | | |
| **Tracking target** | | | | CourseCode, tessera, OATutor (KC mastery) | |
| **Linked record** | | Coursetune (visual orphans), CourseMapper (spec), slidewalk | | | nextcourse, alignment repos, Oppia (enforcement unconfirmed) |

*Read:* only three tools store objectives as linked records that a check actually reads, and all three are tiny or nonprofit. The closest commercial product (Coursetune) offers visual overlays only. This is the sharpest single picture of SuperStructure's opening, and it should be kept up to date rather than re-derived in prose every round.

### 2.3 "Describe, don't hand-build": who has which mechanism

| Mechanism | Strongest example | Others | Gap no tool closes |
|---|---|---|---|
| Terms as values | Flare variables (unformatted, alternate definitions per build) | Pressbooks glossary (definition single-sourced, but each use is tagged by hand); Scenari glossary references; Obojobo system variables only; Coursetune renamable layer labels | No tool binds a term's value to its presentation. The "All of Us in italics" case is open everywhere |
| Styles as rules | Flare CSS (even behavior, such as required questions); tessera CSS tokens | Pressbooks per-output CSS; Scenari model skins; Rise Brands (beta); eXe and Xerte themes | Genially, Coassemble and Easygenerator brand kits apply at creation only, as presets rather than rules |
| Variants / conditions | Flare conditions and build targets; Scenari derived layers | Coursetune course variations; in-course languages (Rise, Easygenerator, 360Learning); CourseMapper audience classes; OATutor experiment conditions | No tool uses one variant mechanism for locale, audience and edition, except Scenari, which has no term values |
| Bulk change | Easygenerator agent changesets (plan, approve, revert) | Rise "Update Content with AI" (one-off); 360Learning Action Mode (catalog only); BranchTrack XLSX "translate English to English" workaround | Every bulk change is a one-time edit and leaves no rule behind |

*Read:* only Flare has all three core mechanisms, and Flare is a tech-writing tool with thin eLearning. That makes it the closest existing evidence for the thesis, and the strongest candidate for a hands-on probe (section 3, item P2.4).

### 2.4 Mechanism catalog: comparing by design question

Each question maps to an existing digest ADR candidate or open question. This is the form most likely to feed decisions.

**Shared content changes upstream**

| Approach | Tools | Failure observed |
|---|---|---|
| Copy only | Learning Designer (copy keeps its origin), BranchTrack, Xerte | Fork-and-diverge; users asked for more |
| Copy + reader-visible diff | Pressbooks | Can compare but never pull |
| Copy + wholesale sync | Obojobo | Sync overwrites local edits |
| Link, no override | Easygenerator (removed 21 Sep 2026) | Surprise edits across courses; blocked versioning |
| Link + preview + overrides | Open edX (Ulmo, Verawood); CourseMapper three-way base (spec, not shipped) | Working version of the pattern |
| Internal/external per item | Scenari | Reference only, no rules |
| Component link + "Where used" | Xyleme | Structure imposed, not chosen |

**Updating a course that's already delivered**

| Approach | Tools | Failure observed |
|---|---|---|
| Re-export and re-upload | Rise (base), Xerte SCORM, BranchTrack packages, tessera on restructure | Suspend data breaks; progress resets on reorder |
| Dynamic package | Easygenerator, Genially, Coassemble, Cognota | Tied to a live subscription; some settings wipe learner data |
| Dispatch proxy | Rustici, Rise Connected Packages | Restart vs. maintain is a human call; version and locale dropped from the learner record |
| Live link / LTI | Scenari LTI-suite (new version on structural change), Obojobo (visit pinned to a revision), Pressbooks, OATutor | Needs a running server |
| Immutable snapshot | TAO deliveries | Every change means a new delivery |

**Localization**

| Approach | Tools | Failure observed |
|---|---|---|
| Copy per language | BranchTrack, Rustici Equivalents, OATutor, Pressbooks (inferred) | Structural edits repeated by hand in each copy |
| In-course variants, master holds structure | Easygenerator, Rise, 360Learning, Coassemble (`missingScreens`) | Retranslation overwrites human fixes; reordered answers break |
| Derived layers | Scenari (also used for local adaptation and editions) | Divergence display unknown |
| Segment staleness flags | Oppia `needs_update`; Xyleme master-language change tracking | — |

**How AI writes reach content**

| Approach | Tools |
|---|---|
| Generate, then edit, with no gate | 360Learning, Genially, Xerte, BranchTrack (AI text unmarked) |
| One-off proposals in a review panel | Rise (proposals vanish if the chat closes) |
| Changeset: plan, approve, compare, revert | Easygenerator |
| Approve/edit/decline + audit log, role-scoped | Cognota |
| Bound to a base revision or digest, field allowlist, stale writes rejected | DQ, CourseMapper |
| Anchored to verbatim text | tracebook |
| Gated design stages | nextcourse, CourseCode (outline before slides), Coassemble (brief confirmed first) |
| Declared fidelity to the source | Coassemble (verbatim, structured, adaptive) |
| Evaluation chain | OATutor (expert screen, then RCT, then IRT) |

**Review and sign-off**

| Approach | Tools |
|---|---|
| Comments only | Genially, Pressbooks, Coassemble |
| Comments with status, often with no account needed | Xyleme, BranchTrack, Easygenerator, Rise Review 360 |
| Lifecycle states | Scenari, TAO (experimental, off by default) |
| Revision- or hash-bound | CourseMapper (semantic edits reopen review), DQ (decision quotes a SHA-256) |
| Learner flags routed to the owner | 360Learning Feedback Inbox, OATutor learner reports written back to sheet rows |

**Identity**

| Approach | Tools | Failure observed |
|---|---|---|
| None | deliberate-lesson-planning, Coursetune push | Re-import or re-push duplicates |
| Positional | quiqui (file + index), tessera saved progress, nextcourse slides | Reorder breaks references and resets learners |
| Names | sextant | A rename breaks history |
| Author-assigned IDs | tessera questions, DQ | Collisions need helpers |
| Generated stable IDs | Obojobo, OATutor, eXe | — |

**Accessibility**

| Approach | Tools |
|---|---|
| Claim only | Genially (EAA), Coassemble, Xerte vendor page, CourseCode |
| VPAT or statement | BranchTrack, Easygenerator, Pressbooks, Xerte (an independent Nottingham statement lists failures) |
| Author-time checker | Pressbooks add-on, Genially heading check, Opale 26 report, TAO AI validation |
| Build gates with policy as data | tessera; slidewalk (HTML output only) |

### 2.5 Distribution channel (competitive thesis)

| Channel | Tools |
|---|---|
| Suite bundle | Rise (Articulate 360), 360Learning (authoring inside the LMS) |
| Public mandate or funders | eXeLearning, Scenari, Pressbooks, TAO (tenders, shareholders) |
| Institution-hosted | Xerte, Obojobo, Open edX (via hosting providers) |
| Parent or reseller | Coursetune (Risepoint), Cognota (Cornerstone), Xyleme (MadCap) |
| Embedded inside incumbents or other products | BranchTrack, Genially, Coassemble |
| Free tier, bottom-up | Genially |
| Research lab or nonprofit network | OATutor, LiaScript, Learning Designer, Oppia |
| Profession standard | Flare (tech writing) |
| Different buyer | Easygenerator (SME programs), Rustici (content businesses) |
| None | CourseCode, tessera, slidewalk, nextcourse, CourseMapper, tracebook, quiqui, living-syllabus, DQ, sextant, deliberate-lesson-planning, alignment repos, qti-components (Cito-internal) |

*Read:* the thesis is well supported. The next useful question is which channel is open to SuperStructure, not whether distribution matters. The plausible candidates are embedding alongside Rise, an institution or consortium, and a parent or reseller channel. This belongs with New Business.

### 2.6 Weight by evidence

- **Tier A:** vendor or project docs, plus independent or practitioner sources, with 15 or more pages opened.
- **Tier B:** primary docs or code only.
- **Tier C:** thin, or mostly search excerpts.

Rise, Xyleme, Flare and LiaScript are tier C. Every matrix view should show the tier, so a 3-commit library and a 2,300-customer platform don't carry equal weight.

## 3. Template improvements (prioritized)

**P1: change these first**

1. **Add the comparison card (2.1)** after the header, stored as YAML front matter in the snapshot. Required for Full and Light reviews alike.
2. **Split problem 1** into atoms (1a version control, 1b export after every change, 1c CSS-like styling, 1d slide metaphor, 1e not web-framework based, 1f lock-in, 1g cost). Collapse the rows with nothing to say into one line ("Not addressed: 3, 6, 8, 10"), and keep only rows with evidence.
3. **Add review profiles by category.** Each profile lists which sections apply: authoring tool, courseware platform, design/mapping, runtime/framework, item/assessment, delivery, QA/evidence. This formalizes what the Rustici, sextant and tracebook reviews improvised.
4. **Add a "Mechanisms" section:** one line each on reuse, delivered-course update, localization, identity, AI write path and review binding. These lines feed 2.4 directly.
5. **Make "Later, designed for in v1" an official tier.** It already appears in at least nine reviews.

**P2: quality and consistency**

1. **Header:** add "Matches queue description: yes / partly / no," a maturity line, and the evidence tier. Six bookmark entries turned out to be mis-described.
2. **Light facts table:** fix the fields (maintainer, licence, first and last release, activity, adoption signal) and list fallback sources for when `gh` is blocked: the npm registry or tarball, PyPI JSON, the raw CHANGELOG, ecosyste.ms. Reviewers have already used all of these successfully.
3. **Section 10:** for tools with no adoption, replace the prose with the channel code plus one line. Write the full argument only when there's adoption data to explain.
4. **Hands-on probe:** a standard task script run against a small reference course wherever a free tier or trial exists. Tasks:
   - Rename a recurring term and italicize it everywhere.
   - Link one objective to one question, then find "objective with no assessment."
   - Reuse one block in two courses, then edit the source.
   - Add a language, then change the structure in the master.
   - Send to a reviewer who has no account, and resolve a comment.
   - Export, re-import, and see what survives.
   - Update a published course with learners mid-way.
   - Insert an image with no alt text.

   Results go into the card as hands-on evidence. Creating accounts needs Amos's approval each time.
5. **Provenance phrases:** standardize on vendor says · project says · independent · Claude's inference · Amos said.

**P3: housekeeping**

1. Leave Sources out of the word count, and record failed fetches in one line.
2. Add a "Re-review by" date: 6 months for commercial tools, or at a major release. Rise changed substantially in 2025–26.
3. After each round, update the matrix and the mechanism catalog instead of writing prose round notes in the queue.

## 4. How far to go: three options

| Option | What changes | Trade-off | Lean |
|---|---|---|---|
| A. Light-touch | P1.2, P1.5, P2.1–P2.3 only | Cheap; comparison stays manual | — |
| B. Card + mechanisms | All of P1 and P2, plus a living comparison matrix (2.2–2.5) maintained as its own digest tab | One-time backfill of 35 cards; after that, comparisons come almost free | **Recommended** |
| C. Card-first | B, plus Light reviews shrink to card + mechanisms + implications (about 600 words) | Fastest reviews; loses the narrative that sometimes surfaces surprises (the CourseMapper architecture, the Easygenerator removal) | Consider for P3-priority tools only |

## 5. Coverage and process gaps

- **Re-review Rise at the current standard.** It's the most important baseline and has the thinnest evidence.
- **Review Storyline,** or decide explicitly that it won't be reviewed. Most "ceiling" claims in the reviews are secondhand.
- **Backfill a dominKnow snapshot** from its digest tab.
- **Decide on the passing-mention rule.** It now excludes the comparators that matter most (Storyline, Adapt, OLI Torus, Mindsmith). The queue raised this for Amos already.
- **Add the GitHub repos to the scheduled task.** Repo activity went unverified in about 15 reviews.

## 6. Decisions for Amos

1. Option A, B or C for the template?
2. Lift the passing-mention rule for Storyline, and possibly the other skipped P1s?
3. Approve hands-on probes on free tiers? Each one means creating a trial account.
4. Where should the comparison matrix live: a digest tab (lean) or a project file?
