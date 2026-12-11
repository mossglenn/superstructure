Snapshot as of 2026-11-26. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#d7904982-f59e

# Review: Articulate Rise 360

Articulate Rise 360 (Articulate) · as of 2026-11-26 · reviewer Claude · Full · tool type: 1. Block/rapid authoring · basis: desk research, hands-on no, Amos's notes no · backfilled to v2 on 2026-11-26 from the Nov 19 review · 14 pages opened (11 vendor or vendor-forum, 3 independent), plus facts carried from the Rustici and Storyline reviews · **evidence tier: C → B** (primary docs plus independent sources, one page short of A)

**Expected idea:** Rise's block model, speed and low floor are the bar to meet; its gaps (no find-and-replace, no variables) are the opening. · **Held?** Partly. The bar holds. Find-and-replace is narrowed by an AI course-wide edit, and re-upload is handled by Connected Packages (still a Labs experiment). Variables, term values and linked reuse are still missing. · **Matches queue description?** Yes.

## 1. What's different here

Rise adds almost no new mechanism. It is the bar, and evidence that the leader closes gaps with services and pull-updates, not persistent rules.

1. **Brands propagate by pull, with overwrite.** A Brand holds a logo, primary color, color presets and heading and body fonts. Editing a Brand doesn't change courses: their authors see a "Brand update available" banner and must click "Apply updates". Applying a Brand "overwrites any current logo, color, or font customization". A new default Brand affects new content only, and deleting a Brand leaves courses styled as they were (vendor, updated 23 Oct 2026). **Extends P-01 and P-07**: an upstream link with a notice but no diff and no override, for style only. Claude's inference: a middle position between presets and live rules, one that keeps authors in control but lets courses drift until someone clicks.
2. **AI course-wide edit as a locked, reviewable changeset.** Update Content with AI confirms scope first, then shows which blocks were updated or skipped. Changes can be confirmed all at once, reviewed per card inline, or rejected. Affected blocks stay locked until a decision. Suggestions are discarded on reload or when the chat closes, and there is no "find only" mode. It skips code, custom, scenario, Storyline, embed, media and survey blocks, plus alt text, captions, knowledge-check feedback, TTS scripts and transcripts (vendor, updated 6 Nov 2026). **Extends P-24** (block locking during review; no persistence).
3. **Instructive failure: identity changed by a driver swap.** On 2 Dec 2025 Articulate gave all LMS exports one folder structure and moved xAPI to a newer driver. A practitioner reported that statements then used parsed activity names with underscores instead of the IDs still listed in `tincan.xml`. Support reportedly promised to revert to IDs; that is unconfirmed, and the 12 Dec fix required republishing and re-uploading (forum thread, Dec 2025). **R-30**, alongside Storyline's R-18: identity must be carried end to end.
4. **Instructive failure: speed without memory.** No variables, term values, linked content reuse, co-editing or source export. Bulk change arrives as one-off services (AI edit, AI translation). **Confirms** the type 1 "usually missing" list.

*If Rise disappeared:* no idea would be lost; the bar would be: a responsive block stack with a near-zero learning curve.

## 2. Snapshot

Rise 360 is Articulate's browser-based, responsive course builder: authors stack prebuilt blocks into lessons. It ships inside Articulate 360 with Storyline, Review 360 and Reach 360, and is the default for workplace eLearning that doesn't need Storyline's interactivity.

## 3. Baseline check

Type 1, Block/rapid authoring.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Block library incl. knowledge checks | Present | Custom blocks Aug 2025, code blocks Oct 2025 |
| Theme plus brand kit | Present | Brands pull updates by banner (section 1) |
| SCORM, xAPI, link/embed | Present | Also cmi5, AICC, web, PDF |
| Review link with comments | Present | Review 360 comments inside Rise since Mar 2024 |
| Version list with restore | Present | Per Nov 19 review; not re-verified |
| AI draft, questions, translation | Present | AI Assistant Sep 2024; course drafts Sep 2025 |
| Languages as variants in one course | Present | Articulate Localization, Apr 2025 |
| Update without re-upload | Partial | Connected Packages, Labs only, SCORM only |
| Accessibility claim | Present | |
| *Usually missing:* term values, persistent rules | Missing | |
| *Usually missing:* linked reuse with override | Missing | Brands are linked, for style only, without override |
| *Usually missing:* objectives, checks, open export, triggers | Missing | |

Rise defines this baseline. No review lens exists for type 1.

## 4. Facts

- **Pricing (vendor, page modified 20 Nov 2026):** Articulate 360 AI at $1,749 per seat per year for L&D teams and $1,449 for a single instructional designer. Frontline starts at $500/year for unlimited seats but excludes Rise and LMS publishing. AI credits start at $250 for 50,000 (avatars, multi-format translation).
- **Market signals (independent):** Articulate 360 is rated 4.7 on Capterra (704 reviews) and 4.7 on G2 (1,032 reviews), both Nov 2026.
- **Output standards:** SCORM 1.2/2004, xAPI, cmi5, AICC, web, PDF. Since Dec 2025 all LMS exports share one folder structure and send usage data.
- **Source format and openness:** closed. Staff say Rise cannot import or edit a published course or its JSON. No source export exists; text leaves only as XLIFF for translation.

## 5. Data model

No official schema, API or source export exists. The model below is rebuilt from community reports about exported packages, and is partly inferred.

```
Export package (all LMS types, since 2 Dec 2025)          [documented: version history; support email]
  scormdriver/indexAPI.html   launch file (was index.html) [from community reports: support email]
  tincan.xml                  activity IDs, xAPI only      [from community reports]
  course content: one JS assignment, window.courseData     [from community reports]
    encoded; decode → JSON of course, lessons, blocks      [from community reports; hierarchy documented in UI]
    block and lesson IDs                                   [inferred; not seen]
  assets/                                                  [from community reports]
Learner state
  suspend_data: lzw-compressed JSON, short keys            [from community reports; staff confirm compression]
    "c" (completion?), "i", "p"                            [community guesses; unanswered]
  completion, score, question results via SCORM calls      [from community reports]
Variants: all languages in one project; one package with learner choice [documented]
Brand { logo, primaryColor, colorPresets, headingFont, bodyFont, isDefault } → course
    applied as a copy; "Brand update available" pulls     [documented]
```

- **Identity:** IDs exist in `tincan.xml`, but in Dec 2025 xAPI statements reportedly switched to activity names (section 1). Re-uploads that add or remove lessons break saved progress (practitioners, about 2023, via the Rustici review). Claude's inference: progress is keyed by position or by IDs that a re-export doesn't keep.
- **Versioning:** no version reaches the LMS, even with Connected Packages; there is no version tracking for audits (staff, Labs thread).
- **Brands** are the only typed upstream record found, and the link carries style, not content.
- **Design context:** nothing to attach to. The nearest hook is the audience field that the AI course outline uses.
- **What would reveal more:** decoding one public export's `courseData` (block types, ID format) and one suspend-data string.

## 6. How it works

- **Authoring model:** direct editing by stacking blocks; AI drafts from prompts or documents. Reuse is copy-only. Block templates stopped being shared with the team by default in Sep 2025.
- **Design context:** none. Knowledge checks are generated from content, not objectives.
- **Collaboration and review:** Review 360 comments; no co-editing. Update Content warns against simultaneous authors. The pricing page lists commenting as "Not included" in Articulate 360 AI; the exact scope is unclear.
- **QA and checks:** accessibility features only; no content, link, term or alignment checks.
- **AI features:** AI Assistant (on by default since Feb 2024): drafts, blocks, TTS and transcripts (Jul 2025), captions (Dec 2025), Update Content, translation into 70+ languages at launch (80+ now) with multiple glossaries (Aug 2025).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Content: copies. Style: Brand banner, then Apply updates (overwrites) |
| Updating a delivered course (and learner progress) | Connected Packages (Labs): "Update now", notify active learners, optional progress reset; otherwise re-export and re-upload |
| Localization and variants | One project, all languages; AI translation with glossaries; learner picks a language |
| Identity of items and records | IDs in `tincan.xml`; statements reportedly use names since Dec 2025; no version in records |
| How AI writes reach content | Scoped proposal, affected blocks locked, per-card accept; nothing persists |
| How review or sign-off binds to content | Comments on the current course; not pinned to a revision |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed by the block library | Near-zero floor; consistent responsive output | Course-wide intent has nowhere to live; the most common complaint is limited styling | G2, Capterra, Easygenerator blog |
| Author | Designer, moving to SME with AI | Wider buyer base | No design-context guardrails | Vendor positioning |
| Surface | Direct manipulation; code block as escape hatch | Fast first hour | No text form to diff, lint or generate against | Staff on JSON |
| Reuse | Copy; Brands linked by pull | Authors control when style changes land | Drift until someone clicks; overwrites local styling | Brands article |
| Change | One-off edit | Bulk edits with no new concepts | Skipped fields keep stale terms; requests must be repeated | Update Content article |
| Source / Delivery | Hosted source; package, optionally live | Live updates without re-upload | Lock-in; leaving Labs or deleting the course breaks live packages | Labs thread |
| Design context | Absent | — | Problems 3, 6, 8 untouched | Section 6 |
| AI role | Generates and proposes | Speed | Generated checks aren't tied to objectives | Vendor docs |

## 8. Reversals and removals

Checked the version history (entries Jan 2024–Dec 2025; the copy opened has no 2026 entries), vendor articles updated Oct–Nov 2026 and forum threads.

- **R-30: xAPI identity after the Dec 2025 export normalization** (section 1). Lesson (Claude's read): a delivery-layer refactor silently changed what learner records key on; IDs must be part of a tested contract, not a driver detail.
- **"Try again" removed from AI inline write/edit** (3 Oct 2024). Vendor says the experience was "refined". Minor.
- **Block templates no longer shared with the team by default** (11 Sep 2025). No reason given. Claude's read: shared reuse by default was walked back toward private copies, the same direction as Easygenerator's R-01, though far smaller.
- **Lato V2** (12 Feb 2025) affects only content published after that date. A style change that reaches old courses only on republish.
- **Connected Packages is still Labs** after about six months, with "no guarantee" it becomes a product (staff).
- **AI voices** removed and restored (R-17, Storyline review): Claude's inference is that Rise narration shares that dependency.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1b | Export after every change | Connected Packages for SCORM, still Labs; fixes still need re-export | Labs thread; version history |
| 1c | No CSS-like styling | Brands with pull updates; the top user complaint is limited styling | Brands article; G2 |
| 1f | Lock-in | Closed source; staff say published JSON can't be imported | JSON thread |

Nothing notable on: 1a, 1d, 1e, 1g, 2–10.

## 10. Distribution and standing

- **Channel:** suite bundle (with Storyline) and the E-Learning Heroes community. Adoption evidence is indirect; Claude's hypothesis is that the bundle hides Rise's price and services close visible gaps, leaving structural differences that are hard to demo.

## 11. What users say

- **Praise:** fast for responsive, text-heavy courses (Capterra, Aug 2026); ease; community.
- **Complaints:** limited look-and-feel control "especially in Rise", forcing a fall back to Storyline (G2 summary, Capterra Nov 2025; a competitor counted 23 such G2 complaints, Aug 2026); focus order in custom blocks (Jan 2026); limited real-time collaboration; translation cost; the find-and-replace thread (184 replies, Nov 19 count). Connected Packages beta users praise ending uploads but report publish errors (Labs thread).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** R-30 added. Extends P-01, P-07 (Brands) and P-24 (Update Content); confirms P-37.
- **Pitfalls to avoid:** AI edits that leave no rule; bulk edits that skip feedback, alt text and transcripts; driver changes that alter record identity; pull updates that overwrite local choices without a diff.
- **Feature scope candidates:**
  - AI course-wide change proposed as a persistent rule, then reviewed · v1 · Rise's edit leaves nothing behind.
  - Style kit updates offered with a diff and per-course override · v1 · Rise's Brand banner has neither (from Rise 360 backfill).
  - Live update without re-upload · v1 parity · Rise has it, in Labs.
  - Custom or code blocks as an escape hatch · Later.
- **ADR candidates:** AI edits recorded as rules or as one-off text changes · Tool (carried over). New evidence for "Stable IDs from design record into runtime data": the Dec 2025 xAPI change (R-30).
- **Open questions:** new evidence for "Does 'describe once' still read as different to Rise users?": live updating and brand propagation now exist, so the pitch is persistence and design context. New question (from Rise 360 backfill): should style propagation be live (rules), pulled (Brands), or both per property? Lean: live by default with a per-course pin.

## 13. Gaps

- No hands-on use; Update Content's accuracy and credit use are untested.
- The data model rests on community reports. Nobody here decoded `courseData`, so block types and ID formats are unverified.
- The R-30 identity change rests on one practitioner report, and the promised revert is unconfirmed. The converter repo was not opened.
- The version-history copy opened ends Dec 2025. The Nov 19 review's 2026 entries (theme color changes, version list) weren't re-verified.
- Connected Packages: plan requirements and behavior if a subscription lapses. The vendor blog post failed to load.
- No Rise-specific market share.

## 14. Sources

Opened 2026-11-26:
- [Rise 360 Version History](https://cdn.articulate.com/assets/kb/360/en-Rise-360-Version-History.html) (vendor)
- [Rise 360: Update Content with AI](https://www.articulatesupport.com/article/Rise-360-Update-Content-with-AI) (vendor; also opened Nov 19)
- [Articulate 360 pricing](https://articulate.com/360/pricing) (vendor)
- [Rise 360: Creating and Applying Brands](https://www.articulatesupport.com/article/Rise-360-Creating-and-Applying-Brands) (vendor)
- [New in Labs: Connected Packages](https://community.articulate.com/discussions/labs/new-in-labs-connected-packages/1261285) (vendor forum, staff)
- [Rise Course xAPI File Structure Change??](https://community.articulate.com/discussions/discuss/rise-course-xapi-file-structure-change/1244243) (vendor forum)
- [Decoding suspend data field](https://community.articulate.com/discussions/discuss/decoding-suspend-data-field-is-it-possible/1205079) (vendor forum)
- [Mad Hatter question about JSON files in Rise 360](https://community.articulate.com/discussions/discuss/mad-hatter-question-about-json-files-in-rise-360/500898) (vendor forum)
- [Rise source file: downloadable yet?](https://community.articulate.com/discussions/discuss/rise-source-file---downloadable-yet/1239959/replies/1240301) (vendor forum)
- [Extracting text from Rise 360](https://community.articulate.com/discussions/discuss/extracting-text-from-rise-360/914105/replies/914111) (vendor forum)
- [Capterra: Articulate 360 reviews](https://www.capterra.com/p/156978/Articulate-360/reviews) (independent)
- [G2: Articulate 360 reviews](https://www.g2.com/products/articulate-360/reviews) (independent)
- [Easygenerator: Articulate 360 review](https://www.easygenerator.com/en/blog/e-learning/articulate-360-review/) (competitor)
- [Rise 360 version history, articulatesupport.com](https://www.articulatesupport.com/article/Rise-Version-History) (vendor; opened Nov 19)

Carried from other reviews: Rustici Content Controller (Nov 22: [Learners' progress lost when re-uploading](https://community.articulate.com/discussions/discuss/learners-progress-lost-when-re-uploading-new-version-of-scorm-to-existing-course/912609)); Storyline 360 (Nov 26: [AI Assistant Version History](https://www.articulatesupport.com/article/AI-Assistant-Version-History)).

Failed: [Connected Packages blog post](https://community.articulate.com/blog/articles/say-goodbye-to-re-uploads-update-your-lms-content-directly-from-rise-360-with-co/1262708) and [What's new in Articulate 360 Q1 2026](https://community.articulate.com/blog/product-updates/what%E2%80%99s-new-in-articulate-360-q1-2026/1255672) (HTTP client error).
