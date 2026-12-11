Snapshot as of 2026-12-10. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#695d60c7-40db

# Review: Amplifire

Amplifire (Knowledge Factor, Inc., Boulder, CO; authoring suite also marketed as "Cognix Author") · as of 2026-12-10 · reviewer Claude · depth Light · tool type 19, practice and retrieval (provisional) · basis: desk research; hands-on no; Amos's notes no · sources opened: 27 (2 gated, 1 redirect not followed) · evidence tier: A for the confidence capture, knowledge states and mastery rules (three patents, the vendor help center, Pearson's help for the licensed Dynamic Study Modules, one peer-reviewed paper); B for the data model, versioning and identity (vendor help only, partly contradictory); C for the selection algorithm and refresher timing as shipped.

**Expected idea:** Confidence × correctness as the core scoring model: how confidence is captured, on what scale, and which rules read it (tests P-153 where confidence is the product, not a side axis). · **Held?** yes, and sharper than expected: confidence is entered in the answer gesture itself, and five rules read it · **Matches queue description?** yes (healthcare systems and Pearson Dynamic Study Modules confirmed; "confidently held misinformation" is the vendor's trademarked core metric).

## 1. What's different here

1. **Confidence is entered with the answer, not after it, and the answer shape carries the uncertainty** (Extends P-153). One click half-fills a radio button ("I am unsure"), a second click fills it ("sure"), an unsure learner may half-select up to two options, and "I don't know yet" is a one-click answer of its own (patent US12087181, Pearson Mastering help, updated 8 Jan 2026). The origin patent (priority 2000, now expired) encoded the same three levels as answer shape: a single choice means sure, a pair of choices means partly sure, and the blank answer means don't know. Each attempt therefore yields a knowledge state per item, not a score: proficient or mastered (sure and correct), informed (unsure and correct), uninformed (unsure and wrong), misinformed (sure and wrong), not sure (don't know). Axonify's P-153 asks for a separate rating and leaves the scale undocumented; Amplifire documents the gesture and makes it the item's only input.
2. **Confidence gates every downstream rule, with a higher cost for errors than for doubt** (Extends P-153). Five consumers read the state. (a) Feedback: wrong, unsure and "I don't know yet" answers send the item into the "What You Need to Know" review after the set, delayed on purpose; reviewing sure-correct answers is optional (Pearson; the patent shows learning material only after "I don't know yet" or wrong answers). (b) Selection: in the abandoned 2012 adaptive application, a "confident+incorrect" response has "the highest likelihood" of reappearing next round. (c) Mastery (Pearson table): a first-try sure-correct answer retires the item; a partly right answer (two choices including the correct one) or "I don't know yet" needs one sure-correct answer next time; a wrong answer, with one or two choices, needs sure-correct twice in a row; the count restarts on a wrong answer after a correct one. The patent calls the two-in-a-row rule a "penalty" for sure-wrong or two-unsure answers. (d) Refreshers: Smart Refreshers are taken two to six weeks after initial learning and cover the questions a learner found difficult (vendor; the selection rule isn't published). (e) Reporting: misinformation, uncertainty and mastery per topic, plus a struggle class per item computed from the attempt sequence (knew it, learned it, low struggle, actionable intervention when the explanation was seen more than twice without a sure-correct answer). If Amplifire disappeared, the lost idea would be this full chain: a self-report captured in the answer gesture and read by feedback, selection, retirement, refreshers and coaching, under one published state table.
3. **A pair of variant items counts as one learning unit** (New, P-161). A "shadow question" is two items that share a topic, a learning objective and the same explanation. The algorithm picks which one comes first; a correct answer retires both; a wrong answer brings up the sibling, so the learner can't pass by recognizing the wording. Authors can generate the sibling with AI ("Generate shadow question"), and it is marked as AI-made and blocked from publishing until approved. The vendor advises shadows for about a third of a module, on high-value objectives. Unlike template families (P-48, P-121, P-131), where each instance is a separate item with its own state, here the pair is the unit that mastery is keyed to. Nearest uncarded priors: ASSISTments Skill Builder keys mastery to a whole problem set (N correct in a row; noted under P-44 and the type-11 baseline), and OATutor meta-lesson variants share one progress key (P-44), but neither binds a named sibling that replaces an item after a miss.
4. **Two edit paths with different learner impact, chosen by the author** (Extends P-42). "Push changes to learning" sends a question fix live at once, "not tracked"; structural edits (answer choices, question types, modules) require a republish, which creates a version that can be compared with earlier ones (strikethrough, plus icon, "(modified)"). Who sees the republished version is stated two ways on the same help page ("Updating Your Course"): learners "who have not yet started", and "will change content for all learners"; the Publishing page adds that current learners "are not seeing the new changes". Removed questions stay in reporting for learners who answered them. In Pearson's licensed modules, the instructor can only remove or restore questions; that resets the module for learners in progress and spares those who have mastered it.

**Most instructive failure:** topic tags are many-valued, but GapFinder "can only use the first topic in a question", taken in alphabetical order. The documented workaround is to delete the other topics or put a leading letter or number on the one you want read. Topics also join modules only by "consistent topic naming". A classification that several consumers read, but that is stored as an unordered, unkeyed list of names, silently makes alphabetical order part of the design (P-70 failure form).

## 2. Snapshot

Amplifire is a hosted adaptive practice platform. Short multiple-choice, multiple-correct or matching items are answered with a confidence gesture, repeated in rounds of about eight until every item is answered sure and correct, and refreshed weeks later. It is sold mainly to US health systems (through a co-development "Healthcare Alliance"; the 40+ member count is a vendor figure not re-verified) and, licensed as Pearson's Dynamic Study Modules, to higher-ed courses, and it now comes with an AI-assisted web authoring suite.

## 3. Baseline check (type 19)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Short retrieval items with an immediate explanation | partial | Items are short, but the explanation is deliberately delayed to a review after each round of 5–10 questions (patent; Pearson: about 8), and skipped for sure-correct answers. |
| Repetition by correctness until an end state | present, extended | Repeated by correctness × confidence until every item is mastered; the module ends at "100% confident and correct". |
| Per-item learner state and learner-facing progress | present | State per item; progress circles and estimated time left (patent); Pearson shows % progress. |
| Push or daily-queue delivery | missing | Delivery is a session of rounds within a module, plus Smart Refreshers 2–6 weeks later. No daily push was found. |
| Free tags or topics only; no objective records | partial | "Learning objectives" are one tag kind (beside topics, common mistakes, audience, labels), added at course level and applied per question. Shadow pairs require the same objective, and AI planning generates objectives. No rule is documented that reads an objective; topics drive reporting and GapFinder. |
| No SCORM, xAPI or LTI | counter-evidence | Delivered into LMSs through SCORM packages and "SCORM deep links" (Publishing and GapFinder help); adding or removing questions doesn't need new SCORM files, though adding or removing a module does, so the package is a launcher (Claude's inference). Pearson embeds modules in MyLab and Mastering with gradebook credit. xAPI and LTI unverified. |

Split items: *who sets the schedule*: a fourth position, a vendor algorithm with fixed published mastery rules, where the designer shapes items (shadows, chains of 2–5 questions in fixed order) rather than intervals; the 2012 application exposed author "switches" (once vs twice correct, round size, spacing), which current help doesn't document. *Items derived vs authored*: authored, with AI-generated paired variants (partial derivation). *Manager or cohort reporting*: present (3 of 3 ID-market tools), supporting the move to Baseline. *AI item generation*: present (3 of 3), supporting the move to Baseline.

Usually-missing items: typed item → objective links partial (untyped objective tag); content revision on learner state partial (course versions with compare, removed items still reported; untracked live pushes; the same help page says a republish reaches learners "who have not yet started" and "will change content for all learners"); localization not found; identity across export and re-import unverified (Excel import exists); mastery policy with the result missing (the rules are platform-wide, not recorded per result).

Lens: depth went to the confidence capture and its consumers, the mastery rules, what an edit does to learner state (versioning, push-live, Pearson's reset rule), and what reports key to (topics by name). Gamification is limited to "game-like" coaching features (vendor), channels are browser plus Pearson's mobile app, and an in-course AI learner assistant was reported (2026), but no page re-opened in verification mentions one (unverified).

## 4. Facts

- **Maturity:** founded 2000 as Knowledge Factor (2022 release), trading as Amplifire. Confidence-based assessment patents date from a 2000 priority (US 8,165,518, expired 2021, fee-related); reporting patents from 2017 to 2025 (US 10,803,765; 11,514,808; 12,087,181; 12,307,920). Polaris Growth Fund invested on 28 Jul 2022, with health-system customers co-investing; the vendor reported more than 3 billion learner interactions (2022). Authoring "Version 8.0, Powered by AI" (page modified 19 Jun 2026); two Brandon Hall bronze awards for AI authoring (announced 3 Feb 2026; unverified, no source page listed). The 2017–2025 reporting patents other than US12087181 were not re-opened.
- **Output standards:** SCORM launch into LMSs, with a passing threshold available only through SCORM deep links. Pearson delivery inside MyLab and Mastering. No content export standard found.
- **Source format and openness:** a closed hosted authoring tool. Excel import of courses, modules and questions; PDF download of a course summary for offline review. No API or export schema found.

## 5. Data model

```
Account
 ├─ Source {file: PDF|Word|PowerPoint}                         documented (AI Assistant help)
 ├─ Tag {kind: learning objective | topic | common mistake (CHM) | audience | label; name}
 │     created at course level, applied per question; reuse across courses undocumented   documented (Tags help)
 └─ Course {title, description, summary, sources[], tags[], sections[], status, published versions[]}
      │   version compare markers: removed / added / "(modified)"                          documented (Publishing help)
      └─ Module {type: Dynamic Learning | GapFinder | Informational; intro, conclusion}
           │   GapFinder: attempts, time limit, pass threshold (SCORM deep link only), question count,
           │              per-topic pool counts, score-range messages, topic messages (FIRST topic only)  documented
           │   [2012 application: goal scheme once|twice correct, round size, spacing and other "switches"]  from a paper (patent)
           ├─ Chain {questions[2..5] ordered}                                               documented
           │   [optional information page at start: not on the Shadow and Chain page; unverified]
           ├─ ShadowPair {q1, q2; same topic, objective, explanation; counted as one unit}  documented
           └─ Question {type: MC | multiple correct | matching; stem, correct, distractors,
                        "What You Need to Know", media; tags[] (topics in alphabetical order);
                        shared?: linked instance across courses ("Add and share") | copy ("Add as new");
                        AI: approved?, generation settings {source, Bloom level, objective, topic,
                            prompt template, web search}; version history (compare, revert, clone)}   documented
LearnerAttempt {question, selected options (1 or 2), confidence: sure | unsure | don't know yet, correct?, time, round}
   → KnowledgeState per question: proficient/mastered | informed | uninformed | misinformed | not sure
   → Struggle class: knew it | learned it | low struggle | actionable intervention          documented (Pearson); patent has knew it / learned it / struggle
   → MasteryCount (sure-correct answers still needed: 0 after first-try sure-correct, 1 after a partly
       right answer or "I don't know yet", 2 in a row after a wrong answer; restarts on a wrong answer)   documented (Pearson)
Reports: topic × learner heat maps of misinformation and struggle; per-question option shares   from a paper (patent) + documented (Pearson)
```

- **Enables:** a per-item state richer than correct or incorrect, computed from one gesture, which feeds both scheduling and coaching without a separate survey; reports that find misinformation in a cohort before training (the paper's use).
- **Objectives are labels, not records with policy.** They group and seed generation, but nothing documented reads them for mastery or coverage, apart from the v8.0 claim that "coverage analysis ensures your courses meet learning objectives" (vendor, unverified). Mastery is keyed to the item or shadow pair, and the module completes when all items are mastered.
- **Identity:** questions have account-level identity that sharing and version history depend on. Topic identity is the name: GapFinder reads the alphabetically first one, and modules join by matching names. Whether learner attempts point to a course version is unclear; the same help page says both that the new version reaches learners who haven't started and that republishing changes content "for all learners". Untracked live pushes change items under existing attempts.
- **Shared questions** are live links: an edit "will automatically update everywhere" (sharing help), but "you must republish all courses where that question lives" (Publishing help); no where-used list, override or unshare is documented (P-01 live-reference variant).
- **Variants:** none for language or audience were found; "Attribute-Based Learning" (serving topics by learner attribute) is behind a login and unverified.
- **Design context could attach** at the objective tag (policy, threshold, evidence) and at the shadow pair (the family is already a unit tied to one objective).

## 6. How it works (beyond baseline)

- **Scoring lineage.** The 2000 patent scored each response on a logarithmic scale: fully informed +30, partly informed +10, uninformed 0, misinformed −100, with reward-to-penalty ratios of "approximately 13.3% to 62.5%", plus a "confidence gap" (over- or under-confidence). Current Pearson help says there are "no scoring penalties" for "I don't know" or for a wrong answer; credit posts after each question set, and full credit needs the module mastered by the due date. The penalty survives as a time cost: any wrong answer needs two sure-correct answers in a row, doubt only one.
- **AI authoring.** Course planning generates course outlines, learning objectives and common learner mistakes from a topic or brief description (v8.0 post, vendor); sources can be uploaded as PDF, Word or PowerPoint (help). Whether planning also generates topics and a course summary wasn't confirmed on re-check. Refine with AI edits a question or a single field in chat. Every question the AI creates or revises "must be approved before you may publish", the generation settings (source, Bloom level, objective and topic if generated, prompt template, web search) are shown in the Refine panel, and each question keeps a version history with compare, revert and clone. That partly answers type 16's usually-missing "stored generation provenance" (no model or version recorded).
- **Evidence of learning.** A peer-reviewed QI study (Pediatric Quality & Safety, 2021; one Amplifire employee among the authors; the hospital shares in license revenue) used the tool to measure misinformation among clinicians (1,463 completed the module; median 9.5% confidently held misinformation among the 1,320 analysed) but had no pre- or post-test. Vendor case studies (sepsis, CLABSI) report 100% mastery among completers and a CLABSI rate drop with no control.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | "Add and share" links one question instance across courses; edits update everywhere but each course needs a republish; "Add as new" copies. Pearson copies are independent. |
| Updating a delivered course (and learner progress) | Untracked live push for small fixes; versioned republish with a compare view for structural changes, stated on one page both to reach new starters only and to change content for all learners; removed items stay in reports. Pearson: removing questions resets in-progress learners, spares those who mastered it. |
| Localization and variants | None found. |
| Identity of items and records | Account-level question identity with version history; topics keyed by name, read in alphabetical order. |
| How AI writes reach content | Generated or revised in place, marked, then blocked from publish until an author approves; revert per session or from version history. |
| How review or sign-off binds to content | AI approval per question gates publishing; SME comments and alerts (vendor). Not bound to a revision beyond the publish gate. |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure imposed / chosen | Imposed: course → module → question, with chains and shadows as the only structure an author adds | The algorithm can reorder freely; little to configure | No author control of spacing, thresholds or goal scheme in current docs | Help (modules, shadows, chains); patent switches no longer documented |
| Self-report: separate rating vs in the answer | In the answer gesture (one or two clicks; up to two half-selected options) | One action per item; confidence can't be skipped; the partial pair carries information | Couples confidence to multiple-choice shapes; no scale for open responses | US12087181; Pearson help |
| Reuse copy / link / link+override | Link (shared instance) or copy | One fix for every course | No override or where-used list; republish per course | Adding as new vs sharing; Publishing help |
| Change one-off / tracked | Both, chosen by the author: untracked live push vs versioned republish | Fast typo fixes without disrupting learners | Untracked edits change items under existing mastery records | Updating Your Course help |
| Design context absent / displayed / linked+checked | Displayed: objective and topic tags; AI coverage claim | Objectives seed generation and pair shadows | No rule reads objectives; topics by name drive reports | Tags, Learning objectives help |
| AI generates / proposes / checks | Generates in place, gated by approval at publish | Speed, with a hard human gate | Approval is per question, not tied to the source revision | AI Assistant, Shadow help |
| Delivery package / live | Live, behind a SCORM launcher or Pearson embed | Republish without new packages | Practice data stays in the vendor; LMS sees a rollup | Publishing help |

## 8. Reversals and removals

No reversal with dated evidence was found. Lineage notes: (1) the scoring model moved from logarithmic points with a heavy penalty for confident errors (patent, priority 2000) to knowledge states and mastery counts with "no scoring penalty" (Pearson help, 2026); the move is undated. (2) Author "switches" that dialled mastery and spacing up or down, described in the 2012 application (later abandoned), appear nowhere in current help. (3) Brand: the legal entity is still Knowledge Factor, Inc. (2022 and 2024 releases); the authoring suite is now also called "Cognix Author" (undated vendor page). Change-history sources checked: Google Patents (three patents), the vendor's v8.0 post, the help center (no release notes found), and Pearson help pages dated Sep 2025 to Jan 2026.

## 9. Against Amos's problem list

- **3 (SMEs can't see alignment):** objectives and common mistakes are visible tags on each question, and Pearson's question view shows each option's share of the class; nothing shows objective coverage except the claimed AI coverage analysis.
- **8 (objectives unused):** partial; objectives seed AI generation and constrain shadow pairs, but no rule reads them, and topics carry the reporting.
- **9 (QA restarts after every change):** a version compare on republish and a per-question version history; the AI approval gate blocks publish.
- **1f (lock-in):** closed format, delivered by launcher; practice data stays with the vendor.

Nothing notable on: 1a, 1b, 1c, 1d, 1e, 1g, 2, 4, 5, 6, 7, 10.

## 10. Distribution and standing

Two channels: direct sales to health systems through the co-development Healthcare Alliance (40+ organizations per vendor, not re-verified; the 2022 release says the alliance drove "much of" the company's growth), and Pearson's Dynamic Study Modules in MyLab and Mastering, which put the confidence gesture in front of large numbers of US college students. Why it stayed in these niches, as opposed to general corporate L&D, isn't established by the adoption data found.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-161 (variant pair as one learning unit); additions to P-153 (in-gesture capture, full rule chain, documented state table), P-42 (author-chosen push-live vs versioned republish) and P-70 (first-alphabetical topic failure).
- **Pitfalls:** (1) Storing classifications as unordered name lists and letting a consumer pick "the first" one. (2) An untracked edit path beside a versioned one: mastery recorded on an item can silently describe different content. (3) Help text that contradicts itself (one page, two statements) on whether a republish reaches learners in progress; the learner-impact rule must be one stated policy.
- **Feature scope candidates:**
  - Confidence as a typed self-report field on practice attempts (sure / unsure / don't know, with optional partial selection), read by declared rules · Later, designed for in v1 · the self-report data ADR theme already exists; the attempt schema should leave room for it.
  - Item families (variant sets) as a unit that mastery and retirement are keyed to, linked to one objective · Later, designed for in v1 · this gives shadows an Armature home: the family is a record that points to the objective.
  - Mastery rule as a declared policy (first-try retire; one more after doubt; two in a row after an error; restart on a wrong answer) recorded with results · Later · new evidence for "where the mastery criterion lives".
- **ADR candidates:** mastery policy (cite; Amplifire shows a policy that differs by first-attempt state and is never recorded on the result); self-report data (cite; capture in the answer gesture is a second design to record); a new topic, item family as a record (Armature): whether variant sets are records with their own identity and objective link, or tags.
- **Open questions:** new evidence for "where the mastery criterion lives" (here: platform-wide rules keyed to the item or variant pair, none on the objective); new evidence for "default learner impact of a shared change" (shared questions update everywhere, with publish per course; push-live untracked); new: should confidence-weighted states be computed in the practice tool or stored as raw attempts in Armature so other rules (alignment validity, coaching) can recompute them?

## 13. Gaps

- No account or hands-on use; the reporting dashboard and Attribute-Based Learning help pages are behind a login.
- The shipped selection algorithm (weights, interleaving, the "whether and how long to wait" rule) is known only from patents and vendor claims; refresher timing (2–6 weeks) is a vendor claim.
- Whether learner attempts are pinned to a course version is contradicted within one help page (Updating Your Course); not resolved.
- LTI, xAPI, an API and any export format weren't found; absence isn't proof.
- Localization and the "coverage analysis" in v8.0 weren't verified.
- No independent (non-vendor, non-partner) evaluation of learning outcomes was found; the one peer-reviewed paper has an Amplifire co-author and no pre/post design.
- User reviews (Software Advice 4.9 from 23, seen only in a search snippet) were not opened.

## 14. Sources

Accessed 2026-12-10 unless noted.
- Google Patents, US20120208166A1, System and Method for Adaptive Knowledge Assessment and Learning (Knowledge Factor; abandoned): https://patents.google.com/patent/US20120208166A1/en
- Google Patents, US8165518B2, Method and system for knowledge assessment using confidence-based measurement (priority 2000; expired): https://patents.google.com/patent/US8165518
- Google Patents, US12087181B2, Display and report generation platform for testing results: https://patents.google.com/patent/US12087181
- Amplifire help, Using Course Tags: https://help.amplifire.com/authoring/tags
- Amplifire help, Creating Meaningful Learning Objectives and Topics: https://help.amplifire.com/authoring/learning-objectives-and-topics
- Amplifire help, Authoring (index): https://help.amplifire.com/authoring
- Amplifire help, Authoring Platform (index): https://help.amplifire.com/authoring/authoring-platform
- Amplifire help, Creating a Dynamic Learning Module: https://help.amplifire.com/authoring/creating-modules
- Amplifire help, Confidently Held Misinformation: https://help.amplifire.com/authoring/chm
- Amplifire help, Updating Your Course: https://help.amplifire.com/authoring/course-iteration
- Amplifire help, Adding as New vs. Adding and Sharing: https://help.amplifire.com/authoring/adding-as-new-vs-sharing
- Amplifire help, Publishing Your Course: https://help.amplifire.com/authoring/publishing
- Amplifire help, Question Types: https://help.amplifire.com/authoring/question-types
- Amplifire help, Shadow and Chain Questions: https://help.amplifire.com/authoring/shadow-and-chain
- Amplifire help, Configuring a GapFinder Module: https://help.amplifire.com/authoring/gap-finder
- Amplifire help, AI Assistant: https://help.amplifire.com/authoring/ai-assistant
- Amplifire, Confidence-Based Learning Platform: https://amplifire.com/next-generation-learning-platform/
- Amplifire, Taking AI Authoring to the Next Level (Version 8.0; modified 19 Jun 2026): https://amplifire.com/resource/taking-ai-authoring-to-the-next-level-see-whats-new/
- Amplifire, AI-Powered Authoring Suite (Cognix Author): https://amplifire.com/ai-powered-course-creation/
- Amplifire, Science-Driven Design: https://amplifire.com/cognitive-science
- Pearson help, Dynamic Study Modules reporting (instructor): https://help.pearsoncmg.com/mastering/instructor/standalone/Topics/dsm_reports.htm
- Pearson help, Remove or restore questions from a Dynamic Study Module (updated 7 Jan 2026): https://help.pearsoncmg.com/mastering/instructor/standalone/Topics/dsm_modify.htm
- Pearson help, Dynamic Study Modules (student; updated 8 Jan 2026): https://help.pearsoncmg.com/mastering/student/mplus/TopicsStudent/dynamic_study_modules.htm
- Nathaniel et al., Confidence-weighted Testing as an Impactful Education Intervention within a Pediatric Sepsis QI Initiative, Pediatric Quality & Safety 2021: https://pmc.ncbi.nlm.nih.gov/articles/PMC8389944
- Training Industry, Amplifire Receives Strategic Investment from Polaris Growth Fund (28 Jul 2022): https://trainingindustry.com/press-release/content-development/amplifire-receives-strategic-investment-from-polaris-growth-fund/

Failed or gated: help.amplifire.com/authoring/attribute-based-learning and /reporting-dashboard (login required); help.pearsoncmg.com/xl/student/student_help/Content/do_dsm_work.htm (redirect to support.pearson.com, not followed).


## Verification

Verified 2026-12-10 by a separate agent: 34 claims checked; 7 corrected, 4 softened, 1 removed; no retags.
