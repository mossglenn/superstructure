# SuperStructure tool review template (v2.1, 2026-11-25)

Use this whenever Amos asks for a review of an authoring tool, or a related tool, in the SuperStructure project.

**Purpose.** Reviews collect design input for new ID tools and systems. Each review answers two things: what is normal for this kind of tool (the baseline), and what is distinctive about it (ideas, data models, failures and reversals). Reviews do not score or rank tools. They are research only: no prototypes, no proofs, no buy or don't-buy verdicts.

**Companion docs** (read before every review, update after):
- `claude/tool-baselines.md`: what each tool type normally has, what is usually missing, and, for some types, a review lens.
- `claude/pattern-library.md`: reusable design ideas as pattern cards, plus failures and reversals.
- The digest (https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881): Tool reviews table, Feature scope, Proposed ADRs, Open questions.
- `claude/notes/<tool-slug>-amos.md`, if it exists: Amos's own notes on the tool.

*v2.1 changes:* type review lenses; Amos's notes as evidence.

## Workflow

1. **Read first.** Read the digest's Tool reviews table (don't redo covered ground) and its Open questions, Feature scope and Proposed ADRs. Then read the tool type's entry in the baselines doc, including its **Review lens** if it has one, and skim the pattern library. "New" is measured against these, not against memory. If an Amos notes file exists for the tool, read it too.
2. **Set the expectation.** From the queue's "Expected idea" (or "Why review it"), write down the idea you expect this tool to contribute. For repos and small tools, do a maturity check first: age, commits, last release, maintainers, users. Note whether the tool matches its queue description.
3. **Research in this order, from opened pages, not search snippets:**
   1. **Design artifacts:** data schemas, API references, export and file formats, decision records or ADRs, design and handoff docs, source code. For research tools, include the papers that describe the authoring model.
   2. **Change history:** changelogs, release notes, deprecation pages, migration guides, "classic" or "legacy" labels. These are where reversals turn up.
   3. **Docs:** vendor docs and help center, pricing.
   4. **Independent evidence:** reviews (G2, Capterra, eLearning Industry), academic or industry reports.
   5. **Practitioner talk:** E-Learning Heroes, r/instructionaldesign, LinkedIn, conference talks.

   Expect 8–20 searches for a Full review.

   **When `gh` or the GitHub API is blocked,** use the npm registry JSON or package tarball, PyPI JSON, raw files (README, CHANGELOG, package manifests), ecosyste.ms, or the docs site. Mark anything still unverifiable as "unverified (reason)."
4. **Write the review as a new tab in the digest** named `Review: <Tool>`, following the structure below. Follow the type's review lens for where to spend depth.
5. **Update the pattern library:**
   - Add a card for each genuinely new idea.
   - Add this tool to the "Seen in" line of existing cards it shows, with anything it adds about limits.
   - Add reversals and instructive failures to the Reversals section.
6. **Update the baselines** when the review shows that something has become common for the type, or that a "usually missing" item now exists. Date each change. If the tool fits no type, propose a new one in the baselines doc.
7. **Update the digest's main tab:**
   - Tool reviews table: set coverage to "Full review (<date>)" or "Light review (<date>)" and link the tab.
   - Feature scope, Proposed ADRs, Open questions: add only what the review newly surfaces. Mark each item as Claude's lean or candidate, with "from <Tool> review" as its source.
8. **Save a dated snapshot** to `claude/reviews/<tool-slug>.md` (lowercase, hyphenated).
   - First line: `Snapshot as of <YYYY-MM-DD>. Living version: <digest tab link>`. Tab link format: `https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#<tab id>`.
   - Then the full review in markdown.
   - The digest tab stays the living version. When it changes meaningfully, rewrite the snapshot from the tab with a new date. Never edit the snapshot on its own.
9. **Report back in chat** in 3–6 lines:
   - the most important difference;
   - new or updated pattern cards;
   - any reversals found;
   - whether the expected idea held;
   - the snapshot path;
   - the biggest gap.

   Send a push notification if Amos asked for one.

## Rules

- **Label provenance** with these phrases: "vendor says" or "project says" for claims, "independent" for third-party evidence, "Claude's inference" for Claude's reasoning, and "Amos said" only for his own statements.
- **Amos's notes count as evidence.** Firsthand knowledge from `claude/notes/<tool-slug>-amos.md`, or stated by Amos in conversation, is attributed as "Amos said." It can fill hands-on gaps. Where his notes and public sources disagree, report both.
- **Date everything.** Pricing, features and baselines change.
- **Novelty is relative.** Call something new only after checking the pattern library and baselines. Otherwise say which card it extends or confirms.
- **Reversals need dated evidence:** a changelog, deprecation notice, migration guide or vendor statement.
- **Data models carry a source label** on every part: documented, from export or API, from code, from a paper, or inferred from the UI.
- **Paraphrase.** Use short quotes only where exact wording matters.
- **No hands-on access** unless Amos provides it or approves a trial account. Say so in Gaps.
- **Keep questions open.** Implications are leads and leans, never decisions.
- **Write only beyond the baseline.** If a section would just restate the baseline, write one line and move on.
- **Follow the review lens.** When the type has one, spend depth where it says, and summarize what it marks as secondary in a line each.

## Depth and length

- **Full:** commercial or widely used tools. Every section. Usually 1,200–2,200 words.
- **Light:** open-source projects, small tools, and non-authoring tools. Sections 4, 11 and 12 are short or skipped (see below). Usually 700–1,400 words.
- Length excludes Sources and the data-model code block. Depth goes to sections 1, 5, 7, 8 and 13.

## Review structure

### Header
One line with:
- tool name and vendor or maintainer;
- as-of date and reviewer (Claude);
- depth (Full / Light);
- **tool type** (from the baselines doc);
- basis: desk research, hands-on yes/no, Amos's notes yes/no;
- sources opened;
- **evidence tier:** A = primary docs plus independent sources, 15+ pages opened; B = primary docs or code only; C = thin or mostly snippets.

A second line: **Expected idea:** <from step 2> · **Held?** yes / partly / no · **Matches queue description?** yes / partly / no.

### 1. What's different here
Two to four things this tool does that no reviewed tool does, or does clearly better, plus its most instructive failure. Tag each one:
- **New** (gets a new pattern card),
- **Extends <card>**, or
- **Confirms <card>**.

A forcing question: *if this tool disappeared, which idea would be lost?* This section leads the review and should hold up on its own.

### 2. Snapshot
Two sentences: what it is, who uses it, and where it sits.

### 3. Baseline check
Name the tool type, then fill one table against that type's baseline in `claude/tool-baselines.md`:

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|

Then list items **beyond the baseline**, and any "usually missing" items this tool actually has. Those also belong in section 1. If the type has a review lens, note in one line how this review applied it.

### 4. Facts
- **Maturity:** age, activity, maintainers, adoption signal.
- **Full reviews add:** vendor, HQ, founded; deployment; pricing model and published prices; target users and typical buyer; market signals.
- **Always add:** output standards, and source format and openness.

Skip any row that matches the baseline and isn't notable.

### 5. Data model (include whenever possible)
How the tool represents a course, item or design underneath. Build it from schemas, API references, export files, decision records, papers or code. Fall back to inference from the UI only when nothing better exists, and label it as inferred. Cover:
- **Entities and hierarchy:** for example course → section → page → block, or skill ↔ question ↔ misconception.
- **Relations:** which links are typed records, which are positional or implied, and their cardinalities.
- **Identity:** what has a stable ID, what is keyed by position or name, and what survives a rename, reorder or re-import.
- **Versioning:** per save, per publish, per entity; whether learner records point to a revision.
- **Variants:** how languages, audiences or editions are represented.
- **Where design context lives, or could attach:** the field or relation where objectives, evidence or rationale sit today, or the nearest hook.

Format: a compact pseudo-schema or Mermaid ER diagram, followed by 3–6 bullets on what the model enables and what it prevents. Put a source label on each part.

If no model can be recovered, say why (closed format, no API, no exports opened) and what would reveal it (an export file, an API key, a trial account).

### 6. How it works
Write only what goes beyond the baseline. Each subsection can be a single line.
- **Authoring model:** the workflow from blank to published, describing vs. direct editing, and reuse.
- **Design context:** objectives, alignment, rationale, evidence, and what reads them (nothing, humans, AI once, runtime, checks).
- **Collaboration, review and handoff.**
- **QA and checks:** at authoring time, at build time, after publishing.
- **Output and interoperability:** publishing targets, imports, source export, lock-in.
- **AI features:** what AI does, what context it uses, how its output is reviewed or gated.
- **Mechanisms**, one line each:

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | |
| Updating a delivered course (and learner progress) | |
| Localization and variants | |
| Identity of items and records | |
| How AI writes reach content | |
| How review or sign-off binds to content | |

### 7. Design tensions
The position this tool takes on recurring trade-offs, and what that position costs. Fill the rows that apply, and add others the tool makes visible.

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure: imposed by an architect ↔ chosen by the author ↔ inferred by the tool | | | | |
| Author: designer ↔ SME ↔ faculty ↔ AI agent | | | | |
| Surface: direct manipulation ↔ text or code ↔ both | | | | |
| Reuse: copy ↔ link ↔ link with override | | | | |
| Change: one-off edit ↔ persistent rule | | | | |
| Source: hosted ↔ files | | | | |
| Delivery: package ↔ live | | | | |
| Design context: absent ↔ displayed ↔ linked and checked | | | | |
| AI role: generates ↔ proposes ↔ checks | | | | |
| Scope: one job (add-on) ↔ platform | | | | |

### 8. Reversals and removals
Features the team removed, deprecated, rolled back or replaced, plus pivots in positioning. For each: what changed, when, the stated reason, and Claude's read of the lesson. Examples so far include Easygenerator removing linked sections and CourseMapper rolling back its UI. If none were found, say which change-history sources were checked.

### 9. Against Amos's problem list (notable rows only)
Include only rows where the tool does something notable, good or bad. Problem 1 is split into parts. List the rest in one line: "Nothing notable on: …".

| # | Problem | What this tool does | Evidence |
|---|---|---|---|

Reference list:
- 1a no version control
- 1b export after every change
- 1c no CSS-like styling
- 1d slide metaphor
- 1e not web-framework based
- 1f lock-in
- 1g cost
- 2 no single editable format for a whole course
- 3 SMEs can't see alignment
- 4 handoff isn't standard
- 5 collaboration means duplicating files
- 6 review means reverse-engineering design thinking
- 7 exported assets aren't editable assets
- 8 objectives sit unused in spreadsheets
- 9 QA is manual and restarts after every change
- 10 syllabus drifts from activities

### 10. Distribution and standing
- **Channel:** suite bundle · public mandate or funders · institution-hosted · parent or reseller · embedded in incumbents or other products · free tier · research or nonprofit network · profession standard · different buyer · none.
- **Why it won or stayed niche:** write this only when there is adoption data to explain. Evidence first, then hypotheses marked as Claude's. Otherwise write one line.

### 11. What users say (Full; Light only if found)
Recurring praise and complaints from practitioner sources, paraphrased, cited and dated.

### 12. Implications for SuperStructure (all Claude's leans)
- **Pattern cards:** new cards added and existing cards extended, by ID.
- **Pitfalls to avoid.**
- **Feature scope candidates:** feature · tier lean · why. Tiers: v1 / Later, designed for in v1 / Later / Open.
- **ADR candidates:** topic · Armature or tool · why.
- **Open questions:** new questions, or new evidence for existing ones (name which).

### 13. Gaps
What couldn't be verified, and what hands-on use, an export file, Amos's notes or an interview would show. Include data-model parts that remain inferred.

### 14. Sources
Every page actually opened, as linked titles with access dates. List failed fetches in one line.
