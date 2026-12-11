# SuperStructure brief (updated 2026-11-18)

Full, living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881 (SuperStructure — Research Digest). This file is a snapshot for quick context.

## Purpose of this project (Amos, Nov 18 2026)
This project researches and collects. It builds nothing, and nothing here needs proving. What it gathers feeds the ID tool when development actually begins.

What accumulates here:
- Ideas and design leads
- Proposed ADRs (Armature schema changes, or decisions inside the tool)
- Reviews of existing tools
- Features sorted into v1 and later versions
- Open questions, which stay open. "What would a hybrid interface be like?" and "Could this be built solo?" are threads to investigate, not claims to test.

Claude's leans are recorded as leans. Nothing is decided unless Amos decides it.

## What it is
A tool or tool family for designing and building many kinds of learning experiences, running on Armature. Armature = design-data infrastructure ("not an authoring tool"); SuperStructure = the authoring product on top, with its own mark. In the New Business project it is candidate "A1: a declarative, design-aware authoring tool, Rise first." New Business owns whether it can be a business and signs off on its assumptions.

## Amos's vision (his words, Nov 17 2026)
- Describe what the tool should produce rather than producing each detail. Example: making "All of Us" italic everywhere took ~20 minutes; at minimum find-and-replace, ideally a value that stands for the name.
- Storyline has translation, not built-in localization.
- "Every designer I know has a problem with Storyline, but there really isn't a viable alternative." Rise does little more than stack blocks on a page.
- Add AI context. Rise users first (lighter-weight users), then add components until it rivals Storyline.
- Smaller competitors fail because they aren't differentiated from Storyline and Rise.

## Amos's problem list (condensed)
1. Authoring tools: no version control; export after every change; no CSS-like styling; buggy; slide-deck metaphor; not web-framework based; work locked in; expensive subscriptions.
2. No single editable format for a whole course.
3. SMEs/stakeholders can't see alignment.
4. Handoff isn't a standard process.
5. Collaboration means duplicating files.
6. Review means reverse-engineering the design thinking.
7. Exported assets aren't editable assets, so suggesting fixes is hard.
8. Objectives in spreadsheets sit unused.
9. QA is manual and restarts after every change.
10. Syllabus drifts from course activities.

## Digest sections that accumulate
- Feature scope: v1 and later (Claude's leans per feature; nothing scoped)
- Proposed ADRs (candidates only; none drafted)
- Tool reviews (coverage tracker; none complete)
- Open questions, grouped: Architecture, Interface, Output and integration, Feasibility, Market and users, Business (owned by New Business)

## Open question threads (none decided)
Where content lives; content vs. hub version histories; one app vs. a family; what a hybrid interface would be like; whether designers accept describing; editing surface; which feature best shows "describe, don't hand-build"; output targets; Rise XLF import fidelity; accessibility built in; solo buildability; switch vs. adopt alongside Rise; the competitive thesis (why dominKnow and Xyleme stayed niche); first users; public name; license; earn-soon tension.
