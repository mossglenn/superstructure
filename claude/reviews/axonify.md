Snapshot as of 2026-12-09. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#b670764f-66a3

# Review: Axonify

Axonify (Axonify Inc., Waterloo, Ontario; controlling stake sold to Luminate Capital, announced Apr 2021) · as of 2026-12-09 · reviewer: Claude · depth: Light · tool type: 19, Practice and retrieval (provisional) · basis: desk research. Hands-on: no. Amos's notes: no. The help center (support.axonify.com) and community (learn.axonify.com) could not be reached: WebFetch got client errors and the proxy refused curl. The mechanics therefore come from the vendor's own admin-training course pages on its Content Marketplace, a customer's learner FAQ (Recipe Unlimited, ©2020), vendor blogs and product pages, two Learning Guild toolkits (2016, 2019), and G2 and Capterra · 28 pages opened, 14 searches · evidence tier: B overall (primary vendor pages only for the mechanics; independent sources cover funding, ratings and the 2016/2019 toolkits, not the rules): B for program settings, topic statuses and manager tiles (vendor training pages, corroborated by the customer FAQ); C for the selection algorithm, confidence capture and data model. Verified 2026-12-09 by a second pass (see proposals file).

**Expected idea:** Daily adaptive reinforcement keyed to per-topic knowledge and confidence scores, feeding manager coaching and task execution; who sets the schedule and what mastery is keyed to · **Held?** Partly. Per-topic knowledge and confidence do drive the daily queue, the mastery statuses and the manager coaching tiles. No documented path takes the knowledge data into tasks. The schedule answer is a third position: an admin declares a policy envelope and the engine selects within it from each learner's answers, with the timing rule unpublished. That is neither a designer preset of intervals (Qstream) nor a fitted per-learner model (Anki FSRS), as far as public sources show · **Matches queue description?** Mostly. Mastery is keyed to topic × difficulty level, not to item or objective.

## 1. What's different here

1. **Self-rated confidence is a second scoring axis that the schedule, mastery and coaching all read (New, P-153).** The vendor says learners rate confidence "every time an employee answers a question or works through a scenario". Its framing is a correctness × confidence grid: Masters, Doubters, Misinformed, Uninformed (blog, posted 28 Feb 2014, updated 8 Aug 2025). Three consumers read the rating. (a) Scheduling: a question answered wrong *or without confidence* comes back in Daily Questions (customer FAQ). (b) Mastery: the top status, Expert, needs 2 iterations averaging above 90% *and* high confidence. Graduated needs only at least 2 iterations above 80%, plus the topic's course or video completed (customer FAQ). (c) Coaching: the manager's Overconfident tile lists learners with "a current average lower than 40%, but have high confidence" in a topic, framed as misinformation to correct. The Knowledge Profile plots each learner's confidence against their current average (LeaderZone training page). No reviewed tool stores learner confidence *beside* correctness: P-12 and P-141 carry confidence on relations or AI proposals, not on learner answers. The nearest learner self-report in the library is Anki's per-review self-grade (Again/Hard/Good/Easy, stored as revlog `ease` and read by the scheduler; reviews/anki.md data model), but it is given after seeing the answer and stands in for correctness rather than sitting beside it. The nearest non-correctness input to mastery is OATutor's help-use policy (P-81). The 2019 Learning Guild toolkit also lists "confidence-based assessment" among Axonify's techniques. The scale and the confidence threshold are not documented anywhere opened (the 2014 blog recommends "low, medium, high" in general, not as Axonify's scale). *If Axonify disappeared, this is the idea that would be lost:* calibration (knowing vs. believing you know) as a stored, policy-relevant learner signal.
2. **The schedule is an admin-declared policy envelope, filled per learner from answer history (Extends P-152; counter-evidence to type 19's Split).** A Reinforcement program "delivers questions based on individual user knowledge gaps for the defined topics." The admin declares which topics are in the program and which difficulty levels each topic gets (1–3, default Level 1 only). The admin also sets topic priority (learners "graduate all topics assigned a higher priority before moving to lower priority topics"), delivery per day, week or month, a Day Backlog and a Question Daily Limit. Two optional gates sit on top. Introductory training makes a learner pass a topic at a threshold (default 80%), after which its questions join Reinforcement; Introductory training for the next level comes only after the learner graduates the current level. Refresher training fires when a learner scores below a threshold (default 50) "in any difficulty level after three iterations" (admin Programs training page). The customer FAQ names the levels Recall (Learning Path), Reinforcement and Application; the last two arrive only through Daily Questions. Repeat intervals are published nowhere. The 2016 toolkit says interval reinforcement "repeats it over predefined intervals", while 2026 marketing says "intelligent algorithms and AI". So the designer owns the dose's bounds and gates, and the timing is not exposed to the designer: whether it is fixed intervals (2016) or a per-learner model (2026 claim) is unverified (Claude's inference).
3. **Mastery and gain are keyed to topic × level iterations, with a fixed status ladder (Extends P-126; confirms the P-152 limit).** Baseline is "the average percentage achieved by users from the first iteration of answering questions per Topic per level". Current uses the last two iterations. Knowledge Growth = Current − Baseline (Reports training page). The statuses run Not Started → Beginner → Intermediate (all questions once, above 80%) → Graduated (2 iterations, above 80%) → Expert (2 iterations, above 90%, high confidence). "Complete" in reports means Intermediate or higher (customer FAQ; Reports page). This is the same same-item pre/post as Qstream, but at topic-level granularity. The program's thresholds can be configured. Nothing found records them on the result, and the ladder looks fixed platform-wide (Claude's inference).
4. **Coaching insights are computed findings with a shared lifecycle (New, P-154; tier B/C).** LeaderZone tiles fire on stated rules: Needs Coaching at a topic average of 50% or below, Overconfident as above, Non-Participants after no login for 7 days, and Overdue or Due Certifications. Most are computed over a rolling 30 days. Each insight carries "suggested actions". A manager can Snooze it for 7 days, which also dismisses it for every other leader with reporting access and asks for a reason. Or the manager can mark it Complete, which clears it for all those leaders (it sits in a "Completed Today" tab until local midnight, and can't be undone), and it reappears after about 24 hours if the condition persists (LeaderZone training page). The threshold-computed finding with a suggested action is already P-86 (DataShop), whose limit is "no first-seen or resolved state"; what is new here is the lifecycle. This is a finding lifecycle (deferred, done, recurs), the item usually missing in types 9 and 14, applied to learner gaps routed to people rather than content defects routed to authors.

**Most instructive failure:** the confidence signal is undocumented where it matters. Pages from 2026 promise "confidence scores", but no page opened says how confidence is captured now, on what scale, or what "high" means. A Capterra reviewer in HR (2 Feb 2022) reports that it "requires a LOT of maintenance to the tune of a few hours" (the period is cut off in the fetched text), dealing with question problems and duplicate trainings. Claude's read: a scoring rule that admins can't inspect is hard to trust or debug, which is the inverse of Qstream's legible dose.

## 2. Snapshot

Axonify is a hosted, gamified microlearning and frontline-enablement platform. Its sessions of 3–5 questions a day sit beside or in place of an LMS, sold to retail, grocery, hospitality and other frontline employers (home-page logos include Walmart, Kroger, Lowe's, Marriott and AT&T). In May 2026 it was repositioned as three pillars: Adaptive Learning, Guided Execution (tasks, checklists, Rollout) and Insights & Actions.

## 3. Baseline check (type 19)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Short retrieval items with immediate answer | Present | Daily Questions; explanation format unverified |
| Repetition by correctness until an end state | Present, extended | Correctness *or confidence*; Graduated and Expert statuses |
| Per-item state and learner progress | Partial | State documented per topic × level iteration; per-question state inferred; learner hub |
| Push or daily-queue delivery | Present | Daily session, 3–5 questions |
| Free topics as only grouping; no objective records | Present | Topics with levels; "skills" appear in the MCP server's data list, unverified |
| No SCORM, xAPI or LTI output | Partial | Accepted SCORM and xAPI *content* (2016); no output standard found; open APIs and HCM/LMS sync |

Split items: **who sets the schedule** is a third position, an admin envelope plus per-learner selection with unpublished timing (item 2). Items are authored, not derived (AI Co-Creator from SOPs, by difficulty level, Jun 2025). Manager reporting is present and the strongest seen. AI item generation is present. Usually missing: objective links missing; content revision on learner state, localization variants and item identity unverified (vendor claims "70+ languages", model unknown); the policy is not recorded with the result. Lens applied: depth went to the schedule envelope, confidence, what mastery is keyed to and the coaching rules. Gamification (points, leaderboards, games, rewards), channels (mobile, web, Teams) and mobile apps get this line only.

## 4. Facts

- **Maturity:** founded 2011 (BetaKit). Luminate Capital's purchase of a controlling stake for CA$313M, valuing the company at CA$438M, was announced on 20 Apr 2021, expected to close in Q2 2021 (BetaKit). The vendor reports 1B questions answered in 2022, 3.4M a day, and 200+ customers (press release, 16 Nov 2022). The marketplace advertises 900+ pre-built topics.
- **Pricing:** not published. G2 shows the top cost band.
- **Output and openness:** hosted only. Open APIs, Data Connect, connectors (Workday, UKG, SuccessFactors, Teams, OpenSesame) and an MCP server (page updated 24 Nov 2026) that reads knowledge scores, confidence and tasks, and can assign training and draft content for review. No source export was found.

## 5. Data model (inferred from vendor training pages and FAQ; no API, export or help article opened)

```
Topic (library or marketplace; questions × difficulty level 1|2|3, video, module)   -- documented (FAQ, marketplace)
Question (topic, level; AI-generated or authored)                                     -- documented terms; fields unknown
Program type ∈ {Reinforcement[+Introductory], ScheduledExam, DistributedExam,
               Training, Survey, Certification}                                        -- documented
  Reinforcement: groups[topics[*] × levels[*] × priority], frequency day|week|month,
                 dayBacklog, questionDailyLimit, introThreshold(80), refresherThreshold(50, after 3 iterations),
                 guidedLearning(level 1 only)                                          -- documented
  Certification: topic × level, recurrence date, pass 80%                              -- documented
Answer (learner × question): correct, confidence(scale unknown), date                  -- inferred from blog + FAQ
Iteration (learner × topic × level): average %                                         -- documented term
TopicStatus ∈ NotStarted|Beginner|Intermediate|Graduated|Expert                         -- documented (FAQ)
KnowledgeGrowth = Current(avg last 2 iterations) − Baseline(first iteration)           -- documented
Insight (manager × learner × rule ∈ NeedsCoaching|Overconfident|NonParticipant|Overdue…),
        state open|snoozed(7d, reason)|complete(recurs ~24h), shared across leaders     -- documented
BehaviorForm (observation, items with level, Needs Improvement)                         -- documented
Checkpoint (walkthrough; admin-attached topic → training sent to affected staff on fail, Nov 2026) -- vendor says
```

- **Enables:** a single answer stream yields scheduling, a mastery ladder, gain and coaching triggers with no extra authoring; calibration is visible to managers.
- **Prevents (as far as found):** reporting by objective; reading a status against the thresholds in force when it was earned; knowing what an edited or re-levelled question does to iterations.
- **Design context:** topics and difficulty levels only. The levels (recall, reinforcement, application) are a built-in, coarse cognitive taxonomy on each question, the nearest hook for an objective's level.

## 6. How it works (beyond the baseline)

- **Authoring:** topics from the marketplace, professional services, or Co-Creator. Co-Creator extracts "key learning points" from SOPs, then generates questions by chosen type, difficulty level and count, with edit or regenerate before use. It reads internal documents only; objectives are not an input (blog, 25 Jun 2025).
- **Tasks:** tasks carry attached SOPs and training links. Since Nov 2026, Checkpoint Corrective Training lets an admin attach a learning topic to a Checkpoint (released Feb 2026); when the Checkpoint fails, that training goes automatically to the affected employees, and reporting shows who completed it (What's New). Operational evidence reaches training this way. Knowledge data reaching tasks is undocumented.

| Mechanism | This tool's answer |
|---|---|
| Updating delivered practice (learner state) | Topics added to a higher priority in a live program can pull questions from all priorities; edit effects undocumented |
| Identity of items and records | Unknown; no export format found |
| How AI writes reach content | Draft questions edited or regenerated in the interface; MCP drafts "for you to review and publish" |
| How review or sign-off binds to content | None found |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Schedule: preset ↔ envelope ↔ fitted | Admin envelope (topics, levels, priority, gates, load); timing unpublished | Designer controls scope and gates; per-learner pacing | Intervals invisible; dose not reportable | Programs page; 2016 toolkit |
| Mastery evidence: correctness ↔ correctness + calibration | Both; Expert needs high confidence | Flags confident errors | Depends on an undocumented self-rating | FAQ; LeaderZone |
| Mastery key: item ↔ topic level ↔ objective | Topic × level | Simple rollups | No objective join; fixed ladder | Reports page |
| Gap routing: author ↔ manager | Manager, with shared snooze or complete | Action at the frontline | Content defects not routed to authors | LeaderZone |

## 8. Reversals and removals

Checked: What's New (entries Sep–Nov 2026, plus Checkpoint's Feb 2026 release date), the May 2026 relaunch release, the 2012/2016 next-generation release, the Learning Guild toolkits (2016, 2019) and blog update dates. No dated removal or deprecation was found, so there are no REV items. **Lineage notes:** (a) In May 2026 the positioning moved from learning platform to "frontline enablement" in three pillars (vendor release, 18 May 2026), and the menu's "Max Assistant & Coach" doesn't match the release's "Max Frontline Assistant". (b) SCORM and xAPI were listed as supported content types in 2016. The 2026 integrations page doesn't name them, and Max now reads "legacy SCORM training modules" as a knowledge source. (c) The confidence-per-answer claim dates from 2014 (updated Aug 2025), but current capture is undocumented.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives sit unused | No objectives; difficulty levels and topics stand in, and every report reads them | Programs, Reports pages |
| 6 | Review means reverse-engineering | Thresholds are visible to admins; the selection and timing logic is not | Programs page; Capterra 2022 |

Nothing notable on: 1a–1g, 2–5, 7, 9, 10.

## 10. Distribution and standing

Channel: different buyer (frontline operations and HR in large retail and logistics), sold as an LMS complement or replacement. No adoption data beyond vendor figures.

## 11. What users say

G2 4.7 (163 reviews, Nov 2026) and Capterra 4.7 (80): engagement through games and daily questions, and strong support. Complaints cover hard-to-filter reports, cumbersome admin of groups and paths, question problems and duplicate trainings (Capterra, Feb 2022), and a learning curve for configuration (2025–2026).

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-153 (learner confidence as a scored axis), P-154 (threshold-computed coaching insights with a shared lifecycle). Extends P-152, P-126.
- **Pitfalls:** a calibration rule nobody can inspect; mastery statuses whose thresholds aren't carried on the result; gaps routed only to managers, never back to the content's author.
- **Feature scope:** optional confidence capture on practice items, stored per answer and readable by mastery rules · Later. The practice policy as an envelope (scope, levels, gates, load) rather than fixed intervals · Later, designed for in v1.
- **Open questions:** new evidence for "Where does the mastery criterion live?". Axonify splits it three ways: gates on the program, a status ladder platform-wide, and timing in the engine. None of the three travels with the result.

## 13. Gaps

The help center and community were unreachable (proxy refusal), so no help articles, API or Data Connect schema were read. Everything on the admin-training pages came through a summarizing fetch of course descriptions, not full transcripts. Not verified: the confidence scale and its "high" threshold; whether the status ladder can be configured; repeat intervals; per-question state; edit and reorder effects; item identity; the localization model; whether "skills" in the MCP data list are records linked to questions. The customer FAQ is ©2020 and may predate changes. No trial.

## 14. Sources

All accessed 2026-12-09.
- Vendor: [Axonify home](https://www.axonify.com); [How Axonify works](https://axonify.com/why-axonify/our-method/); [Reinforce](https://axonify.com/product/reinforce/); [Adaptive Learning](https://axonify.com/platform/adaptive-learning/); [What's new](https://axonify.com/platform/whats-new/); [MCP Server](https://axonify.com/platform/mcp-server/); [Max Assistant & Coach](https://axonify.com/platform/max-ai-assistant-coach/); [Content](https://axonify.com/product/content/); [Integrations](https://axonify.com/product/integrations/); [Task management](https://axonify.com/product/task-management/); [llms.txt](https://axonify.com/llms.txt); [Adaptive learning guide](https://axonify.com/resources/adaptive-learning/).
- Vendor training pages: [Admin Training – Programs Section](https://marketplace.axonify.com/content-marketplace/p/axonify-admin-training-programs-section); [Reports Training](https://marketplace.axonify.com/content-marketplace/p/axonify-reports-training); [LeaderZone](https://marketplace.axonify.com/content-marketplace/p/axonify-leaderzone).
- Vendor blogs and news: [The Importance of Confidence Based Learning (2014, upd. 2025)](https://axonify.com/blog/the-importance-of-confidence-based-learning/); [Identify knowledge gaps (2022, upd. 2026)](https://axonify.com/blog/how-to-identify-knowledge-gaps/); [Co-Creator (25 Jun 2025)](https://axonify.com/blog/co-creator-ai-partner-in-content-creation/); [Redefines frontline enablement (18 May 2026)](https://axonify.com/news/axonify-redefines-frontline-enablement-with-ai/); [Next generation eLearning solution](https://axonify.com/news/axonify-unveils-next-generation-elearning-solution-3/); [One billion questions (16 Nov 2022)](https://www.newswire.ca/news-releases/axonify-celebrates-one-billion-questions-answered-in-2022-858339556.html).
- Customer: [Recipe Unlimited learner FAQs (©2020)](https://sites.google.com/recipeunlimited.com/rugame/faqs).
- Independent: [Learning Guild: Toolkit: Axonify Revealed (30 Aug 2016)](https://www.learningguild.com/articles/2043/toolkit-axonify-revealed/?rd=1); [Learning Guild: Toolkit: Axonify Update (26 Mar 2019)](https://www.learningguild.com/articles/toolkit-axonify-update); [BetaKit (20 Apr 2021)](https://betakit.com/us-private-equity-firm-to-acquire-controlling-stake-in-axonify-for-313-million-cad/); [G2 reviews](https://www.g2.com/products/axonify/reviews); [G2 discussion: after daily training](https://g2.com/discussions/what-happens-when-a-learner-finishes-their-daily-training); [Capterra reviews](https://www.capterra.com/p/130669/Axonify/reviews/).
- Failed: support.axonify.com help center and its article API (WebFetch client error; curl proxy 403); learn.axonify.com community (client error).
