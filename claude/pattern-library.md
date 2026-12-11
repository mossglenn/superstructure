# Pattern library

Last consolidated: 2026-12-06

Index and entry point. The library itself lives in `claude/patterns/`, one file per section, so runs and readers can open and rewrite one part at a time. Split from a single file on 2026-12-11 at Amos's request; content was moved unchanged (verified line for line).

Each card is a reusable design idea seen in an existing tool. Cards are research leads, not decisions. Whether SuperStructure adopts any of them is Amos's call.

## Files

| File | Holds | Size at split |
|---|---|---|
| `claude/pattern-library.md` (this file) | Header line ("Last consolidated"), file map, routing rules, card format, history, card index | — |
| `claude/patterns/consolidation-log.md` | Weekly consolidation entries, newest first, last 8 kept | 13 KB |
| `claude/patterns/highlights.md` | Findings that met the highlight rubric, newest first | 82 KB |
| `claude/patterns/a-reuse-and-propagation.md` | Group A. Reuse and change propagation: 12 cards and stubs | 62 KB |
| `claude/patterns/b-describing-not-hand-building.md` | Group B. Describing instead of hand-building: 31 cards and stubs | 123 KB |
| `claude/patterns/c-design-context-and-alignment.md` | Group C. Design context and alignment: 31 cards and stubs | 118 KB |
| `claude/patterns/d-review-provenance-signoff.md` | Group D. Review, provenance and sign-off: 11 cards and stubs | 38 KB |
| `claude/patterns/e-ai-with-guardrails.md` | Group E. AI with guardrails: 24 cards and stubs | 73 KB |
| `claude/patterns/f-qa-and-checks.md` | Group F. QA and checks: 18 cards and stubs | 61 KB |
| `claude/patterns/g-delivery-identity-records.md` | Group G. Delivery, identity and records: 23 cards and stubs | 101 KB |
| `claude/patterns/h-change-validity-staleness.md` | Group H. Change validity and staleness (proposed 2026-11-29): 9 cards and stubs | 49 KB |
| `claude/patterns/i-source-formats-authoring-surfaces.md` | Group I. Source formats and authoring surfaces (proposed 2026-12-06): 6 cards and stubs | 21 KB |
| `claude/patterns/reversals.md` | Reversals and instructive failures table (R-01 to R-157) | 82 KB |
| `claude/patterns/data-models.md` | Data model references, one entry per tool | 57 KB |

## Where to write

Every run that adds to the library writes to the file named here, never into this index except where stated. Re-read a file immediately before writing it and merge into its current content; project docs are replaced whole on write.

- **New card:** append it to the group file whose heading fits, using the next free P-number (the highest number in the card index below, plus one). Then add its line to the card index in this file.
- **Tools, limits or notes on an existing card:** edit the card in its group file. Find the file from the card index.
- **Reversal:** add a row to `claude/patterns/reversals.md` with the next free R-number.
- **Data-model pointer:** add or extend the tool's entry in `claude/patterns/data-models.md`.
- **Highlight:** add a line at the top of the list in `claude/patterns/highlights.md`.
- **Run summary:** add one line under "Since the last consolidation" in this file, naming the P- and R-numbers added.
- **Weekly consolidation:** writes its entry to `claude/patterns/consolidation-log.md`, updates the header line and the card index here, and moves or merges cards between group files.

## Card format

ID and name · **Problem** it solves · **Mechanism**, how it works underneath · **Seen in**, with review files · **Limits**, when it breaks or what it costs · **Evidence**, added by the weekly consolidation: how many tools, whether shipped, spec-only or research, and the strongest example · **Contradiction**, when tools showing the card disagree.

## Maintaining it (template v2, step 5)

- IDs never change and never disappear. A merged card leaves a one-line stub ("P-xx: merged into P-yy (<date>)") in its group file.
- Group headings are for scanning. Nightly runs file a new card in the group that fits; the weekly consolidation may move a card to a better-fitting group file (ID unchanged), leaves a pointer line in the old file, and updates the card index.
- When a group file passes about 150 KB, the weekly consolidation may split it into two files by sub-theme (for example `b1-…` and `b2-…`), keeping IDs, and update the file table and card index here.

## Since the last consolidation

Nightly and backfill runs add one line each here; the weekly consolidation clears the list into its log entry.

Since the 2026-12-06 consolidation: nightly run 2026-12-07 added P-148 to P-152 and R-143 to R-148. Nightly run 2026-12-09 added P-153 to P-158 (P-156 and P-158 tentative) and R-149 to R-153. Nightly run 2026-12-10 added P-159 to P-161 and R-154 to R-157. Nightly run 2026-12-11 added P-162 to P-165 and no reversals.

## History

Previous consolidation 2026-11-29; nightly additions it did not cover, all covered by the 2026-12-06 consolidation: nightly run 2026-12-01 added P-108 to P-113 and R-95 to R-103; backfill run 2026-12-01 added P-114 to P-118 and R-104 to R-112; nightly run 2026-12-02 added P-119 to P-125 and R-113 to R-121; backfill run 2026-12-02 added P-126 and R-122 to R-123; nightly run 2026-12-03 added P-127 to P-130 and R-124 to R-126; backfill run 2026-12-03 added no cards or reversals; nightly run 2026-12-04 added P-131 to P-134 and R-127 to R-131; nightly run 2026-12-05 added P-135 to P-141 and R-132 to R-136; nightly run 2026-12-06 added P-142 to P-147 and R-137 to R-142.

Seeded 2026-11-25 by Claude from the 35 tools in `claude/reviews/`. Each card is a reusable design idea seen in an existing tool. Cards are research leads, not decisions. Whether SuperStructure adopts any of them is Amos's call, and many map to digest feature-scope rows or ADR candidates already. Updated 2026-11-26 with the Storyline 360, Canvas Outcomes + Blueprint, CTAT, Atlas and Project Fluent reviews (P-45 to P-52, R-13 to R-24), and with the v2 backfill of Rise 360, MadCap Flare, Xyleme, LiaScript and dominKnow ONE (P-53 to P-57, R-25 to R-30). Updated 2026-11-27 with the Mindsmith, OLI Torus, Whatfix, Jama Connect and Vale reviews (P-58 to P-63, R-31 to R-37), and with the v2 backfill of Coursetune, Oppia, Obojobo, Easygenerator and Open edX Studio (P-64 to P-70, R-38 to R-46). Updated 2026-11-28 with the Adobe Captivate, Docassemble, Moodle competencies, Kuali Curriculum Management and Docebo Creator reviews (P-71 to P-76, R-47 to R-53), and with the v2 backfill of Scenari / Opale, CourseMapper, OATutor, eXeLearning and nextcourse (P-77 to P-84, R-54 to R-62). Updated 2026-11-29 with the OpenSALT / CASE, WalkMe, articy:draft, Figma variables / Style Dictionary and DataShop reviews (P-85 to P-89, R-63 to R-70), and with the v2 backfill of TAO, 360Learning, Pressbooks, BranchTrack and Cognota (P-90 to P-95, R-71 to R-78). Updated 2026-11-30 with the Open Badges 3.0 / CLR 2.0, D2L Brightspace outcomes, Sanity Portable Text, Twine and Dozuki reviews (P-96 to P-101, R-79 to R-85). Later nightly additions (P-102 to P-147, R-86 to R-142) are listed under the header line; consolidated 2026-12-06.

## Card index

Generated 2026-12-11 from the group files; rebuilt by each weekly consolidation. One line per ID: ID · name · group. Stubs and moved cards are listed where their card or stub now sits.

- P-01 · Linked reuse with upstream preview and local overrides · A
- P-02 · Internal vs. external, chosen per item · A
- P-03 · "Where used" report · A
- P-04 · One layer mechanism for locale, local adaptation and edition · A
- P-05 · Licence-gated cloning with automatic attribution and diff · A
- P-06 · Term values · B
- P-07 · Styles and behavior as rules · B
- P-08 · Conditions and build targets · B
- P-09 · Closed recipe set before general logic · B
- P-10 · Typed pedagogical attributes that make the design computable · B
- P-11 · Alignment stored on the objective, with cardinality rules · C
- P-12 · Typed relations with allowed directions and per-edge provenance · C
- P-13 · Misconception records with must-address flags and N/A marks · C
- P-14 · Outcome record with success criterion and evidence fixed before modules exist · C
- P-15 · Placeholder objectives excluded from reports · C
- P-16 · Upstream need record above objectives · C
- P-17 · Alignment links frozen once evidence references them · C
- P-18 · Review pinned to revision; hash-bound decisions · D
- P-19 · Comments with status, from reviewers without accounts · D
- P-20 · Element-level flags routed to an owner's inbox · D
- P-21 · Field-level import evidence · D
- P-22 · "Quote found" kept separate from "claim supported" · D
- P-23 · Field-level audience classes, fail-closed for learners · D
- P-24 · AI request as a changeset · E
- P-25 · AI proposals bound to a base revision and a field allowlist · E
- P-26 · AI proposals anchored to verbatim text · E
- P-27 · Declared fidelity to the source · E
- P-28 · Gated backward-design AI phases · E
- P-29 · AI authoring guide shipped with the runtime · E
- P-30 · Validator errors written for AI repair · E
- P-31 · Evaluation tiers for generated content · E
- P-32 · Scoped, short-lived agent tokens · E
- P-33 · Blocking errors vs. advisory warnings at handoff · F
- P-34 · Build gates with policy as data and seeded negative tests · F
- P-35 · Per-component accessibility register · F
- P-36 · Post-publication monitoring · F
- P-37 · Delivery standard separated from content standard · G
- P-38 · Learner records pinned to a content revision · G
- P-39 · Self-describing export · G
- P-40 · Refreshable managed blocks in documents · G
- P-41 · Three equal views of one model, with the text form kept as written · I
- P-42 · Learner-impact labels on runtime updates · G
- P-43 · Privacy floor on aggregates; null over phantom zero · G
- P-44 · Experiment conditions over help pathways · G
- P-45 · Event-condition-action triggers over variables and object states · B
- P-46 · Alignment-keyed evidence with a declared mastery rule · C
- P-47 · Demonstrate in the delivery interface, then generalize · B
- P-48 · Structure template filled from a value table (mass production) · B
- P-49 · Alternative skill models scored by learner data · C
- P-50 · Obsolete, not deleted · C
- P-51 · Locale-owned grammatical facets on shared terms · B
- P-52 · Re-key on meaning change · H
- P-53 · Phrase-keyed answer units (micro content) · B
- P-54 · Identity on the placement, content by reference · G
- P-55 · Course text that drives an AI agent · E
- P-56 · Objective-titled content unit, read by the runtime (alignment by containment) · C
- P-57 · Review session locks the content under review · D
- P-58 · Use-detected anchor failures with reason codes, routed to the author · F
- P-59 · Repair overlay kept separate from the approved source · D
- P-60 · Suspect links scoped by field, cleared by a person · H
- P-61 · Link validity keyed to a version pair · H
- P-62 · Term records compiled into checks · B
- P-63 · Reviewer comments as agent input · E
- P-64 · Invariant design nucleus with delivery variants · A
- P-65 · Outcome crosswalk applied as a mapping shortcut · C
- P-66 · Frequent unhandled learner answers block publishing · F
- P-67 · Author-declared edit impact on dependent translations · H
- P-68 · Evidence reuse gated on the identical content revision · G
- P-69 · Side-effect records and publish intent instead of parent version bumps · G
- P-70 · Shared vocabulary identity by an agreed key, reconciled on import · C
- P-71 · Goal-driven question resolution (the output pulls in the questions) · B
- P-72 · Label contracts: template names bound to typed objects and vetted questions · B
- P-73 · Per-link evidence action (log, send for review, award) · C
- P-74 · Scoped ratings with a completion snapshot · C
- P-75 · Effective-dated versions, with editions computed as views · A
- P-76 · Parameterized logic templates reused across projects · B
- P-77 · Per-item derivation status in variant layers · H
- P-78 · Configuration tier between model author and content author (the scenarist) · B
- P-79 · Regenerate-and-merge for derived materials, keyed by item identity · A
- P-80 · Alignment closure as the acceptance contract for AI-authored content · E
- P-81 · Declared help-evidence policy, with a judged AI-reveal mode · C
- P-82 · Lesson-scoped AI tutor configuration in the content record · E
- P-83 · Evidence keyed by content-item ID, with per-item content-hash staleness on republish · G
- P-84 · Version-locked composition: exact pins, update plans accepted by ID · A
- P-85 · Context modes set on a container and inherited down the content tree · B
- P-86 · Learning-curve categories as design findings · F
- P-87 · Editable intent statement as the repair anchor · F
- P-88 · Vendor-maintained anchor library versioned to the target application's release · F
- P-89 · User-composed typed record schema (property definitions → features → templates), read by a constraint check · B
- P-90 · Language versions as linked records with a shared equivalence ID, resolved at assembly · A
- P-91 · AI evaluation criteria as editable records, judged per trait · E
- P-92 · Sectioned organization policy read by every AI generation, with a compliance refusal · E
- P-93 · Embedded component with a result event contract to its host · G
- P-94 · Consequence scores on the destination node, split into named dimensions · C
- P-95 · Evaluation-level objectives on the program record · C
- P-96 · Result scale and pass threshold declared on the outcome record, with awarded results keyed to it · C
- P-97 · Computed suggestion kept beside the human judgment · C
- P-98 · Two carriers for record links inside text: annotated copy vs. inline reference · B
- P-99 · Runtime-supplied editor extensions that report references · I
- P-100 · Proofing renderer: review as a swappable output over the same source · D
- P-101 · Training period: the approved release is served to training before it goes live · G
- P-102 · Design vocabulary mapped to build components by an editable table · B
- P-103 · Check findings bound to the fields the rule read, with judgments that expire on change · H
- P-104 · Per-standard loss accounting at build and runtime · F
- P-105 · Data-only course config enforced by parsing, with code in a hooks file keyed by the data's IDs · I
- P-106 · Learner-mode runtime tools for the authoring agent · F
- P-107 · Project stage derived from files, served to the agent as its next action · E
- P-108 · Objects inherited down the content tree, with per-container exclusion lists · B
- P-109 · AI-use disclosure inserted into generated content, with an org-level default · E
- P-110 · Alignment as a separately governed record · C
- P-111 · Per-fact source references generated and stored with the content, with display toggled separately · E
- P-112 · Composition-wins value binding (the outer definition overrides included components) · B
- P-113 · Crosswalk computed from a shared decomposition, with overlap counts on the edge · C
- P-114 · Check-verified fixes: a finding closes only when the check that raised it passes again · F
- P-115 · Trial-then-commit content-model migration that keeps entity IDs, with per-entity reports · G
- P-116 · AI shipped as a separate, opt-in release line · E
- P-117 · Standard-superset authoring source, composed into the standard at export · G
- P-118 · Cognitive-level comparison from a verb lexicon, reported with the matched verbs · C
- P-119 · Tool-minted IDs written into the source text, required before localization · I
- P-120 · Content selected by condition specificity (storylets / saliency) · B
- P-121 · Generator template with typed per-placement parameters, inputs frozen on each instance · B
- P-122 · Derived learner copy whose owner-controlled regions are re-imposed from the source on return · D
- P-123 · Governed fields embedded live in a document: locked, unpinned, refreshed from the system of record · G
- P-124 · Impact-assessment record per affected dependent, closed before the change can close · H
- P-125 · Competing contributed supports ranked by next-problem outcomes · F
- P-126 · Pre/post phase fixed by the item; gain only from paired learners · G
- P-127 · Rejoin-by-construction branching (weave), with addresses added only where needed · B
- P-128 · Authoring inside a ubiquitous host editor, with the host file as source and tool data in a sidecar · I
- P-129 · Accessible rendition generated from the same source, switchable by the learner, with a declared loss list · F
- P-130 · Upstream changes logged as cause-tagged versions of each downstream document, with republish as the gate · H
- P-131 · Practice items derived as record × template, existing only where the template's inputs are present · B
- P-132 · Tool-neutral content tree recovered from published packages by per-tool parsers · G
- P-133 · Controlled-English source compiled into a typed model, with contradictions checked across sentences · B
- P-134 · Precedence explained: a computed order with the deciding reason recorded per pair, changed only by declarations · B
- P-135 · Runtime AI step whose declared response fields land in scenario variables that authored logic routes on · E
- P-136 · Author variables as the reporting schema: per-change and final-value statements, charted without extra instrumentation · G
- P-137 · Word-aligned text track as the edit surface for time-based media, with typed edit kinds · B
- P-138 · Synthesized fill for an edited span, gated by speaker authorization and consent · E
- P-139 · Global misconception catalogue, linked to skills by the distribution of its item taggings · C
- P-140 · Reuse-first AI tag suggestion from similar tagged items, with validation rules for new vocabulary entries · E
- P-141 · Calibrated certainty on each AI proposal as the author's stop-teaching signal, validated against held-out completeness · E
- P-142 · Versioned component-type schemas with chained content upgrade functions · A
- P-143 · Interaction libraries distributed through a hub and run by any host that implements one framework interface · G
- P-144 · merged into P-54 (2026-12-06) · G
- P-145 · Linked companion-editor session: text edits replayed into the host timeline across all tracks, with a declared scope · A
- P-146 · Content tagged by instructional role, selected at run time by a separate pedagogy policy · B
- P-147 · Upstream training design package imported to seed assessment, with edits written back to it (tentative) · C
- P-148 · Edit-impact classes that decide rescoring of past attempts · H
- P-149 · Script-word anchors for on-screen cues, with a delay offset · B
- P-150 · One term record with per-consumer parts (translation, pronunciation, transcription) · B
- P-151 · Heading levels computed from the content hierarchy by relative rules · F
- P-152 · Practice dose declared as a course schedule, with retirement by mastery or by exhaustion · C
- P-153 · Learner confidence as a second scoring axis read by scheduling, mastery and coaching · C
- P-154 · Threshold-computed coaching insights with a shared snooze and complete lifecycle · F
- P-155 · Component-declared report vocabulary compiled into a checked registry · G
- P-156 · Learner-effort estimate computed from built content, rolled up and shape-scored per lesson (tentative) · F
- P-157 · Attainment as signed claims by named agents, computed per viewer · C
- P-158 · Runtime activities registered as alignment targets · C
- P-159 · Author/publisher dividing line: a written rule for where every setting lives · I
- P-160 · Correct answer split into expectation records, each scored for coverage across turns · C
- P-161 · Variant pair counted as one learning unit: a sibling replaces the item after a miss, and either one retires both · C
- P-162 · Approval that expires: a review-by date set at each publication, routing the item back to its approvers · D
- P-163 · Term-scoped review plans: one institutional check list stamped onto every course, with a deadline, mixed automated and attested tasks, and per-task override · F
- P-164 · Declared identifier kept separate from the URL that serves it · G
- P-165 · Grading real learner answers per expectation as the scorer's training set · E
