Snapshot as of 2026-12-02. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#95207b56-b0e9

# Review: ASSISTments (Builder and teacher-authored content)

ASSISTments, The ASSISTments Foundation (501(c)(3) sponsored by Worcester Polytechnic Institute; Neil and Cristina Heffernan) · as of 2026-12-02 · reviewer: Claude · Full · tool type: 11. Intelligent tutoring and adaptive tutor authoring · basis: desk research, hands-on no, Amos's notes no · 40 sources opened · evidence tier A (vendor help and release notes, data dictionaries, project-authored papers, plus independent evaluations; practitioner talk thin)

**Expected idea:** Teacher-authored problem sets with hints and skill tags at scale. · **Held?** partly. Teacher authoring at scale held (76% of sampled teachers had made content, 2014). Skill tags did not: they are now standards codes that don't drive mastery. The stronger idea is that several teachers write competing supports for the same problem, and learner outcomes pick between them. · **Matches queue description?** yes

## 1. What's different here

1. **Several contributed supports per problem, chosen by learner outcomes (New; proposed card P-125, "Competing contributed supports ranked by next-problem outcomes").** Teachers write hints or an explanation for any library problem, seen at first only by their own students. Regular contributors could be "starred" and, with consent, their supports went to all students on that problem (Patikorn & Heffernan 2020, project-authored). By 2020, 146 teachers had written 40,292 supports for 25,957 problems. When a problem has more than one support, each student gets one at random and "will not see both" (E-TRIALS building guide). The 2022 Automatic Personalized Learning Service treats each support as an arm of a multi-armed bandit. Its reward is a correct first try on the next problem, and models update nightly. The paper says the service "is currently used by ASSISTments" (Prihar et al. 2022, project-authored). E-TRIALS studies use "best-so-far" as the default control, defined as "the highest-performing student support currently in ASSISTments for that problem" (Siedahmed et al. 2025, project-authored). The paper doesn't say how performance is measured, so linking it to the bandit is Claude's inference. Effects are small (2019, problem level: 0.63 vs 0.62 correct first tries, 0.19 vs 0.20 help requests; not significant at student level). Live, Thompson sampling barely beat random (0.334 vs 0.331). Some teachers' content was reliably better than others' (Prihar et al. 2021, abstract). No reviewed tool lets learner outcomes rank alternative versions of the same feedback. P-44 tests declared conditions, and P-66 and P-86 flag gaps; this ranks content.
2. **Common wrong answers surfaced from data as a moderated authoring task (Extends P-66).** The CWAF tool shows teachers the top three wrong answers per problem, with counts and shares (common = more than 20 students in a year and more than 10 giving the same answer; a table caption says two consecutive years). 24 teachers wrote feedback for 1,660 problems; domain experts approved it before release. Wrong answers recurred across years. A 90:10 randomized test found a small within-skill effect (OR 1.07, p = 0.028), none within assignment (Gurung et al. 2023, project-authored). Where P-66 blocks publishing, ASSISTments makes the answer a moderated, tested writing task for a crowd.
3. **Generated problems appear to keep a template ID, and copied sets keep a link to their source (a type-11 "Usually missing" item, partly found: legacy, data level only; Extends P-48).** Legacy variabilized templates (`***var***`, functions, value sets, checked at authoring time) generated separate ASSISTments (Razzaq et al. 2008, silent on any link back). The public 2009–10 logs carry `template_id` on every row, but the project's guide defines it only as "ASSISTments with the same template ID have similar questions" and lists it under "Column Headings Not Currently Used". In sample rows three ASSISTments share one template ID (EduData, independent). That it marks generation is Claude's inference. `base_sequence_id` "will point to the original copy" of a copied problem set (data dictionaries). Whether template edits reach instances is undocumented.
4. **Instructive failure: the teacher-facing Builder kept hints and dropped the tutor structure (R-119).** The original model was an "original question" with ordered scaffolding questions, each with hints, buggy messages and skills auto-mapped to the main problem (2008). The 2.0 Builder offers hints *or* one explanation, never both (switching deletes the other), and its 1.0 import doesn't support scaffolding (Aug 2024); both documented. No Builder help or release note mentions scaffolding or variables, so their absence is inferred. E-TRIALS pages disagree on whether experiments still need the legacy builder. TeacherASSIST left out scaffolding because "creating scaffolding problems was complicated and time consuming" (Patikorn & Heffernan 2020).

*If ASSISTments disappeared,* the idea lost would be a working, tested loop in which many authors write alternative feedback for one item and learner outcomes decide which one learners see.

## 2. Snapshot

A free, nonprofit K-12 math homework platform serving open curricula plus its own Skill Builders, where teachers modify or write problems. It doubles as a research testbed for RCTs (E-TRIALS), between ITS authoring and a teacher assignment builder.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Problems broken into steps with expected answers | Partial | Legacy: main problem plus scaffolding questions. 2.0: multi-part problems; no scaffolding documented in the teacher Builder |
| Hints and feedback on steps | Present | Ordered hints ending in the answer, or one explanation; drag to reorder (Nov 2022) |
| Skills tagged, driving mastery or selection | Partial | Tags exist, but "skill information does not directly drive problem selection" (2014); mastery is 3 in a row |
| Wrong-answer or misconception branches | Present | Buggy messages and CWAF, keyed by answer, with no misconception records |
| Research-grade logs | Present | Public datasets; E-TRIALS ships eight files after OSF pre-registration |
| LMS delivery | Partial | Google Classroom, Canvas, Edlink; LTI not named |

Beyond the baseline: section 1 items; experiment sections in the authoring tool; ARRS reassessment. Usually-missing items found: template link (partly found: legacy `template_id` in logs, generation link inferred); designer-friendly authoring (partial: teachers author, 79 then 55 min per ASSISTment excluding planning, 2008). Lens applied: depth on authoring, data model and data loop.

## 4. Facts

- **Maturity:** in use since 2004; Builder papers c. 2005 and 2008 (IEEE TLT 2(2), 157–166).
- **Adoption (vendor says):** "1M+ students served since 2019" (homepage); "over 500,000 students and 30,000 teachers annually" (2025 paper); 115,000 students "this year" (MIT Solve, Jul 2026). These don't reconcile.
- **Pricing:** Teacher tier free; Plus $8 per student per year, $1,500 minimum.
- **Evidence:** independent RCT, 2,850 seventh graders in 43 Maine schools, raised scores, most for low-prior students (SRI, 2016).
- **Content:** "over 200,000 problems"; in 2014 about 100,000 teacher-built vs 25,000 vetted questions.
- **Output:** hosted only; no export standard found.

## 5. Data model

```
Legacy (1.0)                                   [from data dictionaries; Razzaq 2005, 2008 papers]
ASSISTment (assistment_id, assistment_type_id: 1 normal | 2 variabilized template
            [data guide; not in 2009-10 file],
            template_id: "same ID = similar questions"; listed "not currently used"
            [data guide]; "-> generating template" [Claude's inference])
  Problem* (problem_id, original: 1 main | 0 scaffold, answer_type:
            choose_1 | algebra | fill_in | open_response)
    hints[] (ordered; last = bottom-out)        [paper]
    buggy message per anticipated wrong answer  [paper]
    skill tags -> Skill (skill_id, skill_name); main problem inherits
                  its scaffolds' skills         [paper 2008; data dictionary]
  Variables: name, values (numeric | text), functions of other vars,
             value sets picked together; ***name***      [paper 2008]
TransferModel (WPI-1, WPI-5, WPI-78/106 ...; >20 models, up to 300 KCs;
               coarse models nest the fine ones)          [papers 2006, 2008]
Sequence = "Problem Set" (sequence_id, base_sequence_id -> original if copied,
           type: Linear | Random | Mastery)               [data dictionary]
  Section* (recursive; Linear | Random | Experiment [paper 2008];
            Choose Condition | If-Then-Else; Skill Builder: N in a row (3),
            Test Out Count, Day Limit 10)                 [E-TRIALS guide]
Assignment (class x sequence) -> ProblemLog (user, problem, correct,
           hint_count, bottom_hint, attempt_count, opportunity ...) [data dictionary]

2.0 Builder                                     [vendor help; inferred where marked]
Folder -> ProblemSet (Problem Set ID; Work In Progress | Published)
  Problem (single | multi-part; parts as tabs, reorderable)
    type: MC single | MC multi | Drag & Drop | Fill-in (text|dropdown) | Ordering
          | Ungraded Open Response
    answer type (fill-in): Exact | Algebraic | Exact Fraction | Numeric | Numeric Expr
    supports: Hint[] XOR Explanation; Response Feedback; CWAF
    standards[] (Common Core or state codes)
  Teacher supports: visible to own classes only; "override any existing
    Student Supports" (vendor help); several supports -> random one per student
    (E-TRIALS guide); starred teachers' supports shown to all (2020 paper)
Support selection (APLS): arm = support; reward = next problem correct
    on first try; nightly batch update (2022 paper); live status in 2026
    unverified
```

- **Enables:** identity across copies (`base_sequence_id`) and, probably, template families (`template_id`; inferred), so results can pool across morphs; supports act as swappable arms, testable without code.
- **Prevents:** reasoning about objectives: standards and skills are flat labels, and wrong answers are strings with no misconception record (contrast P-13).
- **Identity:** numeric IDs per ASSISTment, problem, sequence and skill. "No one can change a teacher's questions, except that teacher" (2014), so reuse is copy-to-edit plus lineage; 2.0's "Replace a Problem with a Copy" is undocumented beyond its name.
- **Versioning:** none documented; the publish check blocks assignment until it passes; logs carry no content revision.
- **Variants:** teacher supports override existing ones for that teacher's classes (P-04), promoted to all by starring (2020). No language variants.
- **Design-context hook:** each problem's standards list and the support record.

## 6. How it works

- **Authoring model:** find a library problem → assign it, edit its supports, or copy and modify it, or write new problems → Publish (checks the set) → Assign.
- **Design context:** standards tags, read by search and reports; nothing reads rationale. Student comments led to 85 revised ASSISTments (2008; P-20).
- **Collaboration:** folder sharing (Nov 2026); copy, not co-edit.
- **AI features:** QUICK Comments (Feb 2023) suggests three feedback messages and a score for open responses, which the teacher keeps or edits; AI report summaries (Jul 2026, Sep 2026). AI hints are "planned". No AI authoring found.
- **One line each:** no BKT; streak mastery with ARRS reassessment; teacher reports; hosted delivery.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copies with `base_sequence_id` lineage; no propagation documented |
| Updating a delivered course | Live hosted content; revision pinning undocumented |
| Localization and variants | None for language; teacher-support overlay per class |
| Identity of items and records | Numeric IDs; template and copy lineage in logs |
| How AI writes reach content | Suggested comments chosen by the teacher; no AI writes to content |
| How review or sign-off binds to content | Expert approval of CWAF before release; publish check; neither bound to a revision |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Author | Teachers and researchers | Scale (100,000 questions, 40,292 supports) | Quality handled after the fact: starring, moderation, ranking | 2014, 2020, 2021 |
| Structure | Problem plus hints, no step model | Low authoring cost | Scaffolding absent from the teacher Builder (import documented, Builder inferred) | Support guide; import page |
| Change | Alternatives tested live | Feedback judged by outcomes | Small effects; next-problem correctness is a proxy | 2020, 2022, 2023 |
| Design context | Standards displayed and reported | Simple for teachers | No objective, misconception or rationale records | Release notes |
| AI role | Proposes comments, summarizes | Teacher in control | No authoring help | AI methods page |

## 8. Reversals and removals

| What changed | When (evidence) | Stated reason | Claude's read |
|---|---|---|---|
| R-119 (instructive failure, partly inferred): teacher Builder has no documented scaffolding or variabilized templates, and keeps hints XOR explanation | Documented: 1.0 import doesn't support scaffolding (Aug 2024); hints XOR explanation (support guide, undated). Inferred: no scaffolding or variables in 2.0 (absent from Builder help and release notes; Builder for teachers Mar 2025). E-TRIALS pages disagree on whether experiments still need legacy | None for the Builder; TeacherASSIST: scaffolding "complicated and time consuming" (2020) | Teacher-scale authoring settles on the cheapest support; structure must be generated or dropped |
| R-120: authored transfer models (20+, up to 300 KCs, scored against state tests) gave way to standards codes | 2006, 2008 papers vs Common Core codes (Oct 2022), state standards (Jul 2025) | Not stated; skills never drove selection (2014) | A KC model nothing reads decays into a label (inferred; no announcement) |

Checked: release notes (2021–Nov 2026), product-update blog, E-TRIALS pages, the 1.0 retirement post.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1g | Cost | Free teacher tier, funded as a research nonprofit | Content page |
| 6 | Review means reverse-engineering | CWAF approved by experts; supports judged by outcomes rather than by reading them | 2023, 2022 |
| 9 | Manual QA | A publish check blocks assignment; learner outcomes act as ongoing QA on feedback | Builder help; 2022 |

Nothing notable on: 1a–1f, 2–5, 7, 8, 10.

## 10. Distribution and standing

- **Channel:** research or nonprofit network plus free tier; OER curriculum partners; IES research funding.
- **Why it stayed:** Claude's hypothesis: research funding pays for the platform and teachers get it free with OER content, unlike CTAT's research-only payoff.

## 11. What users say

Common Sense: "functional, if not flashy", student side "text-heavy". Teacher reviews (2015): custom content "not all that time consuming". No practitioner talk on the 2.0 Builder found.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** New P-125. Extends P-66 (CWA surfacing), P-48 (legacy template ID in logs; generation link inferred), P-44 (experiment sections in the authoring tool, with bracketed condition labels as the analysis key), P-04 (per-class support overlay with promotion), P-20 (student comments drive revisions). Confirms P-49 (WPI-1/5/78 compared against data, 2006).
- **Pitfalls:** ranking feedback on next-problem correctness alone; supports as one slot an override replaces; skill models nothing reads.
- **Feature scope:** feedback records with IDs and contributors, several per item · Later, designed for in v1. Wrong-answer surfacing as tasks · Later. Template and copy lineage · v1.
- **ADR candidates:** feedback record separate from the item, many per item, with contributor and status · Armature; supports as arms are new evidence for "Variant records".
- **Open questions:** new: who picks among competing feedback? (a) author picks (untested); (b) bandit picks (unreviewed, small gains, needs scale); (c) data proposes, author confirms. Lean: (c), as P-97. New evidence for three existing questions (see updates file).

## 13. Gaps

No hands-on use. Whether APLS and star-teacher sharing are live in 2026 is unverified (the support guide says teacher supports reach own classes only). The APLS paper's abstract says DTTS "is now being deployed at scale", while its conclusion calls integration "the next step". What "best-so-far" is measured on is unstated. QUICK Comments' method, the Builder's launch date, later dataset schemas, any export format and the full 2021 paper were not verified.

## 14. Sources

All accessed 2026-12-02.

- [Introducing The Builder (ASSISTments blog)](https://www.assistments.org/blog-posts/introducing-the-builder-create-customize-and-elevate-your-math-assignments)
- [New Features (release notes)](https://www.assistments.org/release-notes)
- [Getting to Know the Builder](https://www.assistments.org/individual-resource/getting-to-know-the-builder)
- [Building New Problems in the Problem Editor](https://www.assistments.org/individual-resource/building-new-problems-in-the-problem-editor)
- [Creating student supports](https://new.assistments.org/individual-resource/creating-student-supports)
- [What are Skill Builders](https://www.assistments.org/individual-resource/what-are-skill-builders-and-how-are-they-different-from-the-other-content-within-assistments)
- [NEW FEATURE: Add Your Own Custom Hints and Explanations](https://www.assistments.org/blog-posts/new-feature-add-your-own-custom-hints-and-explanations)
- [Access to assign legacy content (1.0 import)](https://new.assistments.org/individual-resource/access-to-assign-my-legacy-content-in-the-newest-version-of-assistments)
- [Retiring ASSISTments 1.0 with Google Classroom](https://www.assistments.org/blog-posts/retiring-the-assistments-1-0-with-google-classroom-integration)
- [Content and curriculum](https://www.assistments.org/content-and-curriculum)
- [How do I look up a specific problem set](https://www.assistments.org/individual-resource/how-do-i-look-up-a-specific-problem-set-in-assistments)
- [ASSISTments homepage](https://assistments.org/)
- [ASSISTments Plus](https://www.assistments.org/assistments-plus)
- [Our Commitments to Responsible AI Practices](https://www.assistments.org/ai-methods-and-approaches)
- [The Future of Mathematics Education: AI feedback (QUICK Comments)](https://www.assistments.org/blog-posts/the-future-of-mathematics-education-using-artificial-intelligence-to-provide-efficient-feedback)
- [MIT Solve: ASSISTments Open Response Feedback (updated 10 Jul 2026)](https://solve.mit.edu/challenges/ai-education-assessments/solutions/90386)
- [E-TRIALS: The Builder (2.0)](https://etrialstestbed.org/run-a-study/develop/problem-varied-study/2-0-builder)
- [E-TRIALS: The Basics of Building](https://www.etrialstestbed.org/run-a-study/Develop/basic-building)
- [E-TRIALS: Legacy Builder](https://etrialstestbed.org/run-a-study/develop/problem-varied-study/legacy-builder)
- [Siedahmed et al. 2025, E-TRIALS (arXiv 2502.10545v2; project-authored)](https://arxiv.org/html/2502.10545v2)
- [Heffernan & Heffernan 2014, The ASSISTments Ecosystem (IJAIED 24; project-authored)](https://link.springer.com/content/pdf/10.1007/s40593-014-0024-x.pdf)
- [Razzaq et al. 2008, The ASSISTment Builder (WPI-CS-TR-08-06; project-authored)](https://ftp.cs.wpi.edu/pub/techreports/pdf/08-06.pdf)
- [SRI record: The ASSISTment Builder, IEEE TLT 2(2)](https://www.sri.com/publication/education-learning-pubs/the-assistment-builder-supporting-the-life-cycle-of-its-content-creation/)
- [Razzaq et al. c. 2005, A Web-based Authoring Tool for Intelligent Tutors (project-authored)](https://web.cs.wpi.edu/~mfeng/pub/razzaq-book-chapter.pdf)
- [Feng, Heffernan, Mani & Heffernan 2006, Comparing Different Grain-Sized Skill Models (AAAI workshop; project-authored)](https://cdn.aaai.org/Workshops/2006/WS-06-05/WS06-05-008.pdf)
- [Patikorn & Heffernan 2020, Effectiveness of Crowd-Sourcing On-Demand Assistance from Teachers (L@S; project-authored)](https://par.nsf.gov/servlets/purl/10191145)
- [TeacherASSIST project page (neilheffernan.net)](https://www.neilheffernan.net/projects/funded-projects/teacher-assist)
- [Prihar et al. 2021, Toward Personalizing Students' Education with Crowdsourced Tutoring (abstract; project-authored)](https://ecrhub.org/publications/toward-personalizing-students-education-crowdsourced-tutoring)
- [Prihar et al. 2022, Automatic Interpretable Personalized Learning (L@S; project-authored)](https://par.nsf.gov/servlets/purl/10354692)
- [Gurung et al. 2023, How Common are Common Wrong Answers? (L@S; project-authored)](https://par.nsf.gov//servlets/purl/10417271)
- [Gurung et al. 2023, second NSF PAR copy](https://par.nsf.gov/servlets/purl/10448515)
- [Can LLMs Generate Middle School Math Explanations Better than Teachers? (NSF PAR manuscript; project-affiliated, authors not shown)](https://par.nsf.gov//servlets/purl/10470445)
- [Schmucker et al., Learning to Optimize Feedback for One Million Students (arXiv 2508.00270; independent)](https://arxiv.org/html/2508.00270v1)
- [Roschelle, Feng & Murphy 2016, Online mathematics homework increases student achievement (SRI; independent)](https://www.sri.com/publication/education-learning-pubs/online-mathematics-homework-increases-student-achievement/)
- [ASSISTments data: Skill Builder data 2009–2010](https://sites.google.com/site/assistmentsdata/home/2009-2010-assistment-data/skill-builder-data-2009-2010)
- [ASSISTments data: Combined dataset 2009–10](https://sites.google.com/site/assistmentsdata/home/2009-2010-assistment-data/combined-dataset-2009-10)
- [ASSISTments data: How to interpret our data sets](https://sites.google.com/site/assistmentsdata/an-explanation-on-how-to-interpret-our-data-sets)
- [EduData: ASSISTments 2009–2010 column table (independent)](https://edudata.readthedocs.io/en/doc/build/blitz/ASSISTments/ASSISTments2009-2010.html)
- [Common Sense Education review (independent)](https://www.commonsense.org/education/reviews/assistments)
- [Common Sense Education teacher reviews (2015)](https://www.commonsense.org/education/reviews/4033956/teacher-reviews)

Failed fetches: Springer s40593-025-00505-6 (client error); dblp TLT record (bot block). Also opened but off-topic: Whitehill & Seltzer, arXiv 1606.09610 (not about ASSISTments).
