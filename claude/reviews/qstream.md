Snapshot as of 2026-12-07. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#2ada3480-6119

# Review: Qstream

Qstream (Qstream, Inc., Burlington MA and Dublin; CEO Dan Whelan) · as of 2026-12-07 · reviewer: Claude · depth: Light · tool type: Practice and retrieval (unbaselined; first ID-market review of the type, with Anki as the adjacent precedent) · basis: desk research (the vendor's Zendesk help center, read through its public article API; vendor site and press; the Kerfoot papers). Hands-on: no. Amos's notes: no · 37 pages opened, 11 searches · evidence tier: A for the spacing and retirement rules and the proficiency definitions (vendor help plus papers plus independent trials and reviews); B/C for the data model (help articles only, no export file, API or trial opened)

**Expected idea:** Practice as a scheduled campaign: each question comes back on a spacing schedule until it is mastered (for example, correct twice in a row), and proficiency per topic is computed for coaching · **Held?** Yes, with two corrections. The schedule is not adaptive per learner. It is a course-type preset (fixed intervals, set by correctness). And a question can retire *without* mastery once its attempts run out · **Matches queue description?** Mostly. Spacing, retirement and per-topic proficiency shown to managers all match. Questions link to free-form *topics*, not to competencies or objectives. The 2016 product had competency frameworks; the 2026 docs don't mention them.

## 1. What's different here

1. **The practice dose is a declared course setting, and a question has two ways to end (New, P-152).** Each course picks a delivery type. Reinforcement (formerly "Classic") sends 2–3 activities every 2 days. A correct answer comes back 13 days later and a wrong one 7 days later. An activity retires after 2 consecutive correct answers, with at most 3 attempts. Turbo repeats only wrong answers (7 days, 2 attempts, 1 correct retires it). Lightning never repeats. Custom courses can change the consecutive-correct count and the daily load (help: Reinforcement Course Type and Turbo Course Type, edited 8 Jan 2026; Glossary, edited 14 Apr 2026; Lightning's "No repeat activities" from Activity Delivery Rules). Retirement has two outcomes: "Retired and Mastered" (the consecutive-correct rule is met) and "Retired Not Mastered" (all attempts used up). Course completion counts both. Scheduling is deterministic. First presentations are fixed when the course launches. Each repeat gets a fixed date when it is generated. The daily queue takes correct repeats first, then incorrect repeats, then new activities, oldest first. Video Response, Comms and Survey activities never repeat. Activities added after launch are slotted retroactively into the schedule (help: Activity Delivery Rules, edited Nov 2025). Unlike Anki's FSRS, which fits parameters to each learner, here the designer chooses the dose and can read it back. *If Qstream disappeared, this is the idea that would be lost:* spacing and the mastery criterion as authored, inspectable course design, with retirement status as a first-class result.
2. **The first presentation is the pretest (Extends P-126, P-86).** Proficiency is correctness per attempt: 0 for incorrect, 100% for correct; multiple-correct-answer activities can be scored "Partially Correct" (how that maps to a percentage is not stated). Each activity has Initial (first answer), Current (latest), Final (the retiring answer) and Average values. Proficiency Change is ((current − initial) / initial) × 100 per learner (or (current − initial) × 100 when initial is 0), and the course figure is "an average of each individual learners proficiency increase". Heatmaps show initial and current proficiency by topic or activity × a selected grouping; the End of Course report groups by country, manager or one of the customer groupings (up to six custom groups per roster) and exports each section to Excel or CSV (help: Glossary; End of Course Report Tab; Proficiency Heatmaps Tab; Roster Formatting). P-126 needed separate pre and post items paired by ID. Here the same item serves as both, separated by attempt ordinal, so gain needs no pairing. The cost (Claude's inference) is that the "gain" partly measures recall of the item's own explanation, not transfer. Courses that don't repeat content (Lightning; Custom or Turbo in some cases) show only current proficiency, which the vendor documents (help: Direct Reports – Proficiency).
3. **Topics are the only design join, and only AI generation takes richer context (Extends P-28; confirms the type-5 "typed links to objectives" gap).** Authors "assign topics to activities for robust learning analytics" (help: User Roles), and every topic heatmap reads them. The AI Author Assistant also accepts audience, skill level, language, topics, "learning outcomes and goals" and "behavioral outcomes", and generates up to 50 activities per run, marked "[AI]" (help article). Only topics are shown persisting on the activity. Nothing documented reads the outcomes after generation, the same limit as iSpring's stored brief (P-28).
4. **Most instructive failure: the competency layer receded as the product moved markets (lineage, not a dated reversal).** At Dreamforce 2016 the Coaching Hub managed "sales competency frameworks" with observed competencies, confidence ratings, and coaching actions triggered by Salesforce events (PR Newswire, 4 Oct 2016). In 2015 the product ran inside Salesforce (DestinationCRM, 30 Jul 2015). The 2026 help center returns 0 results for "Salesforce". Its Integration Services page lists Data-In, Data-Out, SSO, SCIM and Teams. Coaching survives as coaching prompts, a "Last Coached" column and an action log, with no competency or confidence fields found. No deprecation notice was found, so this stays a lineage note.

## 2. Snapshot

Qstream is a hosted microlearning service that pushes scenario-style questions by email, SMS, Teams and app on a spaced schedule, with manager dashboards. Its buyers are L&D, sales enablement and medical affairs teams in life sciences (it claims 19 of the top 20 pharma companies), financial services and healthcare. It sits beside the LMS rather than inside it.

## 3. Baseline check

There is no baseline for this type yet; section B proposes one. Against the type-5 (item and assessment) neighbours: question types are few (multiple choice, fill-in-the-blanks including matching and ordering, survey, video response, Comms; timed variants). There is no QTI, and items aren't text files. Export goes to Word (round-trippable); PDF only by saving the Word file (help: Structured Content Import). Lens applied (Claude's draft, below): depth went to the schedule model, retirement and mastery, what proficiency is keyed to, and item identity under edits. Delivery channels and gamification get a line each (leaderboard, points with first-attempt and engagement bonuses, timed bonuses).

## 4. Facts

- **Maturity:** Spaced Education took an exclusive Harvard licence for Kerfoot's method in Jul 2009 (Campus Technology). The company "officially launched in 2011" (Fora, Jun 2016) and dates itself to 2008 ("planted the flag in 2008", 2018 release); the date of the rename from Spaced Education wasn't found in the sources opened. Funding: just under $3M (Sep 2013) and $4M (early 2015) (Fora, Jun 2016). Investors include Polaris, Frontline and Enterprise Ireland (team page). The help center is active: articles edited 4 Dec 2026, and Structured Content Import is new (Dec 2026). The site claims 3.8M+ enrollments over five years. No acquisition was found; ownership looks unchanged (team page, Dec 2026). Kerfoot isn't listed among current leadership.
- **Pricing:** not published. Per-rep annual licence in 2015 ($216 per rep per year plus a one-time Salesforce setup fee; DestinationCRM). G2 shows the top perceived-cost band and 4.5/5 from 149 reviews (Nov 2026).
- **Output standards:** no SCORM, xAPI or LTI documented. Delivery is hosted only. Data goes out through Data-Out and CSV/Excel exports. Editable source is the Word export template only.

## 5. Data model (from help articles; no API or export file opened)

```
Organisation
 ├─ Topic (org-wide list; created freely, also by AI)                 -- documented
 ├─ Activity (library item)                                            -- documented
 │    type ∈ {MultipleChoice, FillInTheBlanks(+matching/order), Survey, Comms, VideoResponse}
 │    title, question blocks, choices(+correct, images, alt), explanation, links, video,
 │    topics[*], timed?, hideCorrectCount?, ai_created flag, author, created/updated
 ├─ Set (ordered group of Activities; "for use in one or multiple courses") -- documented
 └─ Course (Sets[*], delivery type ∈ {Reinforcement|Turbo|Lightning|Custom},
            params: per-delivery count, cadence, repeat-after-correct, repeat-after-incorrect,
            max attempts, consecutive-correct-to-master; leaderboard, timed bonus per course,
            groupings[≤6 reported], status Pending|Active|Closed|Suspended) -- documented
Enrollment (learner × course): language (UI only), manager, groupings          -- documented
Attempt (learner × activity × course): ordinal First|Subsequent|Final|First&Final,
            correctness 0–100, scheduled date, answered date                   -- documented terms; storage inferred
ActivityState: scheduled | retired-mastered | retired-not-mastered             -- documented terms
Proficiency(initial, current, final, average) per learner × activity → topic → course -- documented formulas
CoachingAction (manager → learner, type, date); VideoReview(rating, feedback)  -- documented
```

- **Identity:** activities live in a library and are grouped into sets that several courses can use (help: User Roles; AI Assistant). Whether a set in two courses is shared or copied is undocumented. Import always creates a *new* set, all or nothing, with no ID in the Word template, so a round trip forks the content (help: Structured Content Import, Dec 2026; P-70 contrast).
- **Versioning:** none documented. Editing timing on a live course shows the Program Manager a warning. What an edited activity does to scheduled repeats, retirement or Initial proficiency is undocumented (P-38 gap). Learners can review retired activities but not their own past answers.
- **Variants:** none for content. Language is a per-learner UI setting (17 languages), and help searches for "translate" return 0 results. AI generation takes a target language, so each language is presumably a separate activity (Claude's inference).
- **Design context:** topics only. Outcomes given to AI aren't shown persisting. The schedule parameters are design context in practice, a declared practice dose, and they sit on the course, not on the activity or objective.
- **Enables:** a mastery-and-dose report per topic with no extra authoring. **Prevents:** reporting by objective or competency, comparing the same activity across courses or revisions, and per-language variants of one item.

## 6. How it works (beyond the baseline)

- **Authoring:** library → set → course. Manual creation, the AI Author Assistant (prompt plus up to 5 files, 108k tokens, output as a draft set), a Word import, and a vendor library of ready content (the home page links a "Course Library" and "Content library"; the name "Content Hub" is unverified). Qortex, the AI agent on the 2026 site, helps "manage all the steps needed to launch training" (vendor says).
- **Mechanisms:**

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Sets reusable across courses; shared vs copied undocumented; import forks |
| Updating a delivered course (and learner progress) | Additions slot retroactively into live schedules; edit effects undocumented apart from a warning on timing changes |
| Localization and variants | UI language per learner; no content variants found |
| Identity of items and records | Library activity; no ID in the exchange format |
| How AI writes reach content | Draft activities or set, edited before use, flagged AI-created |
| How review or sign-off binds to content | None found |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Spacing: fitted per learner ↔ declared by designer | Declared preset, conditional only on correctness | Predictable load; dose is legible and reportable | No per-learner optimisation; 2009 "adaptive" claim now means correct vs wrong intervals | Help; Campus Technology 2009 |
| End state: mastery only ↔ mastery or exhaustion | Both, labelled | Courses end; non-mastery is visible | Completion % blends the two | Glossary |
| Gain: separate pre/post ↔ same item | Same item, first vs latest | Free pre/post for every item | Item-specific recall inflates gain | Glossary formulas; Claude's inference |
| Design join: competency records ↔ free topics | Topics (2026) | Low setup | Lost the 2016 competency layer | PR 2016; help 2026 |
| Scope: add-on ↔ platform | Add-on beside the LMS, no packaging standard | Push delivery, manager loop | Data stays in Qstream (CSV, Data-Out) | Integration Services |

## 8. Reversals and removals

Checked: the help center's full article list (99 articles, API), the terminology post (modified 24 Nov 2025), product press 2015, 2016, 2018 and 2022, and the site. No changelog exists publicly.

- **Terminology rename (vendor statement; post last modified 24 Nov 2025, no publication date shown):** "participants" → "learner", "Classic" delivery → "Reinforcement", the "Classic" activity format → "Multiple Choice", with "activities / set / course" as the standard learning-object terms. Stated reason: clearer, more natural terms. It is a rename, not a removal.
- **Lineage, not a dated reversal:** the market and the competency layer moved. Life sciences was the focus "for the past three to four years" as of Jun 2016, with expansion into financial services and tech (Fora). Sales readiness inside Salesforce from 2015, with the Coaching Hub and competency frameworks in 2016. Then "Qstream Next-Gen" with self-service content and a reusable repository (14 Jun 2022). In 2026 it is AI microlearning for regulated L&D, with no Salesforce in the help docs. Claude's read: the coaching and competency layer followed the CRM buyer and went with it, so objective-like structure lived in an integration, not in the content model.
- **Algorithm drift (lineage):** the papers' game used 3-week (wrong) and 6-week (correct) intervals with retirement at 2 consecutive correct answers (Kerfoot et al. 2012). The product's default is 7 and 13 days. The 2009 licence described individually customised spacing. The documented rule is a preset per course type.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives sit unused in spreadsheets | Outcomes are accepted as AI inputs only; topics are the sole persisted join, but they *are* read by every proficiency report | AI Assistant help; heatmap help |
| 1f | Lock-in | Hosted delivery only; no SCORM or xAPI; Word round trip creates new sets | Integration and import help |

Nothing notable on: 1a–1e, 1g, 2–7, 9, 10.

## 10. Distribution and standing

Channel: different buyer (sales enablement and medical affairs in pharma), with research credibility as the wedge ("20+ randomized trials", 2018 release). Why it stayed niche: there are no adoption figures beyond vendor claims. Claude's hypothesis is that hosted-only delivery outside the LMS fits field-force reinforcement but not course authoring.

## 11. What users say

G2 (4.5, 149 reviews, Nov 2026): responsive support and a strong pharma and med-device fit. The recurring complaint asks for "more flexibility" in creating content and managing activities. Independent trial evidence is mixed. The Kerfoot RCTs (author is a co-founder) show durable behaviour change: inappropriate PSA screening 7.8% vs 13.1% over weeks 37–108, and 10.5% vs 14.2% during weeks 1–36 (Am J Prev Med 2010, PMC2994103; Kerfoot discloses equity in Spaced Education Inc.). The adaptive version answered significantly fewer items with comparable end-of-course scores, a 38% efficiency gain (J Urol 2010). An independent Australian GP study of an email-based spaced-education program (platform not named) with the same completion rule (all questions correct twice consecutively) found no evidence of impact on patient management against expert recommendations; completers vs non-completers did not differ (OR 0.88 for non-completers, 95% CI 0.50–1.56, P=.66), and informal feedback called the program "unpopular even among those who persevered with it" (Jiwa et al., JMIR 2014).

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-152. Extends P-126, P-86, P-28, P-131 (contrast), P-38 (gap).
- **Pitfalls:** an exchange format without IDs that forks on import; completion that blends mastered and exhausted; gain computed on the same item; design structure that lives in a CRM integration.
- **Feature scope:** practice schedules as declared parameters on a practice set (dose, intervals, mastery rule, max attempts), stored as design records and reported back · Later, designed for in v1. Retirement status (mastered vs exhausted) as a learner-record field · Later.
- **ADR candidate:** "Practice policy as a typed record (schedule, mastery criterion, exhaustion rule) attached to an objective or practice set, with results keyed to the policy revision" · Armature · without it, reported mastery can't be interpreted after the dose changes.
- **Open questions:** new evidence for terms as values and practice (P-131's second consumer). Should the mastery criterion live on the objective (P-96) or on the practice set (Qstream)?

## 13. Gaps

No trial, export file or API (Data-Out schema unseen). Undocumented: shared vs copied sets, the effect of editing a live activity on repeats and proficiency, how Custom parameters are set, and whether outcomes given to the AI persist. Truncated API pages hid about 70 article titles; the key ones were reached by search. No Qstream-era (post-2011) Kerfoot paper with exact product intervals was opened. Salesforce removal is inferred from absence. Axonify only screened.

## 14. Sources

All accessed 2026-12-07.
- Qstream help (support.qstream.com, via `/api/v2/help_center/`): article list; Editable Content Export and Structured Content Import (56276956784020); Reinforcement Course Type (19904578112916); search results "retire" (Turbo Course Type 24502492012308; Why Do Activities Repeat? 210494707; Activity Tracking Tab 27708136348820); Activity Delivery Rules (20396609267220); Glossary of Terms (19900189890068); How Will Activities be Delivered? (360015922253); How Do I Use the AI Author Assistant? (25030677515284); Integration Services (37558316427156); Managing Language Settings for Participants (31859613055508); searches "tag", "edit activity", "sets library", "heatmap" (End of Course Report Tab 27634130379668; Proficiency Heatmaps Tab 20782026179988), "coaching", "Salesforce" (0), "translate" (0); Creating a Question section page.
- [Qstream home](https://www.qstream.com); [The Qstream team](https://qstream.com/the-qstream-team); [Terminology update](https://qstream.com/blog/qstream-update-new-terminology/); [10th anniversary release (16 Oct 2018)](https://qstream.com/best-practice-microlearning-pioneer-qstream-marks-10th-anniversary-a-decade-of-driving-proficiency-and-business-outcomes/).
- [Training Industry: product enhancements (14 Jun 2022)](https://trainingindustry.com/press-release/content-development/qstream-rolls-out-product-enhancements-to-boost-the-employee-learning-experience/); [PR Newswire: Coaching Hub at Dreamforce '16](https://prnewswire.com/news-releases/qstream-expands-award-winning-sales-capabilities-platform-unveils-new-data-driven-coaching-hub-at-dreamforce-16-300338453.html); [DestinationCRM (30 Jul 2015)](https://www.destinationcrm.com/Articles/CRM-News/CRM-Featured-Articles/Qstream-Introduces-Predictive-Sales-Tools-for-Salesforce.com--105493.aspx); [Campus Technology (22 Jul 2009)](https://campustechnology.com/articles/2009/07/22/harvard-online-learning-technology-licensed-by-spaced-education.aspx); [Fora (Jun 2016)](https://fora.ie/qstream-duncan-lennox-ireland-2851136-Jun2016/).
- [Kerfoot 2010, J Urol (PubMed 20022032)](https://pubmed.ncbi.nlm.nih.gov/20022032/); [Kerfoot et al. 2012, Acad Med (PDF)](https://www.evl.uic.edu/datsoupi/420/docs/An-Online-Spaced-Education-Game-to-Teach-and-Assess-Medical-Students.pdf); [Kerfoot et al. 2010, PSA screening RCT (PMC2994103)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2994103); [Jiwa et al. 2014, JMIR (PMC3961707)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3961707).
- [G2 Qstream reviews](https://www.g2.com/products/qstream/reviews); [TrustRadius Qstream](https://www.trustradius.com/products/qstream/details); [Axonify home](https://www.axonify.com); [Globe and Mail: Luminate buys control of Axonify](https://www.theglobeandmail.com/business/article-us-private-equity-firm-buys-control-of-axonify-valuing-waterloo/).
- Failed: yespress.io/qstream (client error); direct curl to the help API (proxy 403; read through WebFetch instead).

---

