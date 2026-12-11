# SuperStructure

Research archive for **SuperStructure**, a planned instructional design authoring tool (or family of tools) built on [Armature](https://github.com/mossglenn/armature).

> **Status: research only.** This repo holds research notes, tool reviews and synthesis. There is no code here and nothing in it is a product decision unless it is explicitly marked as one.

## What SuperStructure is

The goal is for designers to describe what a learning experience should be and have the tool produce it, rather than building every detail by hand:

- **terms as values**: a term is defined once and referenced everywhere it appears
- **styles as rules**: presentation follows declared rules instead of per-element formatting
- **built-in localization**
- **AI with design context**: AI assistance works from the objectives, alignment and rationale held in Armature

The plan is to start with what Articulate Rise users need, then add components until it rivals Storyline.

**How it relates to Armature:** Armature is design-data infrastructure and is deliberately *not* an authoring tool. SuperStructure is the product designers would open. It is built on Armature but is a separate product with its own name. Any schema changes SuperStructure needs go through Armature's ADRs, not this repo.

## What this repo is

This repo is a **versioned mirror** of the SuperStructure claude.ai Project and its research digest. Those stay the source of truth, and the repo gives them a history you can diff, browse and cite.

- A scheduled task syncs the repo once a week, after the weekly pattern consolidation. Each sync is a single commit: `docs(weekly): sync consolidated docs <date>`.
- **Don't edit synced files here.** The next sync overwrites them. Make changes in the Project, or add files outside the synced paths.
- The sync never deletes files. A doc removed from the Project stays here until someone deletes it by hand.

## Layout

```
superstructure-brief.md        project brief
digest/
  research-digest.md           export of the living research digest (main tab):
                               tool reviews, feature scope, proposed ADRs, open questions
claude/
  tool-review-template.md      how a tool review is researched and written
  tool-baselines.md            what is baseline / usually missing, by tool type
  review-set-analysis.md       analysis of the review set
  pattern-library.md           index of the pattern library: file map, routing rules, card index
  patterns/
    a-… through i-….md         pattern cards (P-xx), grouped by theme
    reversals.md               features tools added and later removed or reversed (R-xx)
    data-models.md             pointers to recovered tool data models
    highlights.md              exceptional findings flagged by the nightly runs
    consolidation-log.md       weekly consolidation notes, newest first
  reviews/
    <tool>.md                  one snapshot per reviewed tool
    tool-review-queue.md       tools queued for review, with priorities
    backfill-log.md            older reviews brought up to template v2
```

## Reading the research

- **Provenance matters.** Most of `claude/` was written by Claude, in scheduled review runs and in working sessions. Anything not explicitly attributed to Amos is a lean, candidate or inference, not a decision. Open questions stay open until Amos decides them.
- **Stable IDs.** Pattern cards (`P-xx`) and reversals (`R-xx`) keep their numbers for good. When cards are merged, the old one stays as a stub pointing to the survivor, so references in reviews keep working.
- **Evidence tiers.** Each review records how its claims were sourced, such as opened documentation, exports or APIs, source code, or inference from the UI.
- **Backward design.** The research starts from objectives and evidence before content, and avoids tool-first reasoning.

## Where to start

1. `superstructure-brief.md` for the idea
2. `digest/research-digest.md` for the current state: feature scope, proposed ADRs and open questions
3. `claude/pattern-library.md`, then `claude/patterns/highlights.md`, for the strongest cross-tool patterns
4. `claude/reviews/` for evidence on individual tools
