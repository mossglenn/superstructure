Snapshot as of 2026-12-10. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#7af38f97-b589

# Review: AutoTutor authoring tools (ASAT, AutoTutor Lite, ACE and successors)

AutoTutor authoring tools, Institute for Intelligent Systems, University of Memphis (Graesser, Hu, Cai et al.) · as of 2026-12-10 · reviewer Claude · Light · type 11, Intelligent tutoring and adaptive tutor authoring · basis: desk research (papers); hands-on no; Amos's notes no · sources opened: 15 · evidence tier B (papers, mostly project-authored; one fully independent paper (ETH 2024) and one from a former AutoTutor researcher's USC lab (OpenTutor 2021); no schema, code or tool seen)

**Expected idea:** Dialogue tutoring authored as expectations and misconceptions · **Held?** yes, with a correction: the expectation is a scored coverage target with author-tuned thresholds, and misconceptions are meant to be added later from learner answers, not designed up front · **Matches queue description?** partly (ASAT and ACE confirmed. The queue URL is a 2018 book chapter whose full text wasn't reachable; autotutor.org is gone, and there is no live product site.)

## 1. What's different here

- **The correct answer is split into expectation records, each scored for coverage over a whole conversation (New, P-160).** The author writes an ideal answer and splits it into 2–10 expectations, the sentence-sized parts a good answer must contain, plus 0–5 misconceptions. Each learner turn is scored against every expectation; the most common matcher "combines LSA, regular expressions, and frequency weighted content word overlap" (Nye 2014), and in ElectronixTutor a response matches if either the regex or the LSA threshold is met (Carmon 2020). Coverage builds up across turns. For each expectation that isn't yet covered, the engine runs a fixed ladder: pump, hint, prompt, assertion. Prompts aim at one missing word (Nye 2014 glossary); hints are leading questions, and Nye says both were written "to fill in the missing content words in the expectation" (the sharper hint-vs-prompt split is from Cai, Hu & Graesser 2019, which the verifier couldn't re-open). The score thresholds are per-project settings, not fixed by the engine. A thesis on ElectronixTutor evaluated regex and LSA cutoffs at stringent, intermediate and lenient levels (Methods: regex ≥ .75/.5/.33, LSA ≥ .892/.769/.494; the Results section uses different LSA cutoffs, .495/.423/.362, unexplained; Carmon 2020); these are study settings, not shown to be what authors set. AutoTutor Lite authors set four semantic-space parameters and write feedback rules over score bands in 0.1 steps (Wolfe et al. 2013). No reviewed tool treats "what a correct answer must contain" as several separately tracked records scored against learner answers (nearest: P-91's Learning Commons evaluator, which judges each component of a standard separately, but for content alignment, not learner responses). Answer groups (Oppia) and buggy links (CTAT) match one response at a time. *If this disappeared,* we would lose the clearest worked model of evidence as content coverage across turns, as opposed to a single right or wrong response.
- **Misconceptions are meant to come from learner data, not from design up front (Extends P-66).** The 2019 authoring paper says it is "fine to keep misconception element blank" in an initial script (quote from the drafting pass; the verifier couldn't re-open the Springer chapter). Hint and prompt answers are first imagined, then added from real learner input. Text clustering of learner answers is proposed as the way to find them. This sits opposite to Oppia's must-address misconceptions declared on skills (P-13).
- **Authors are expected to tune the scorer by testing it against probes (Extends P-34, tentative; related P-141).** The BRCA Gist authors fed the tutor the expectation text itself, full ideal answers, unrelated lyrics, synonym rewrites and 81 untrained essays. They adjusted the settings until the scores ranked in the right order (separately, final coverage score vs two raters' rubric scores on tutorial answers: r(62) = .75). The procedure is published in a paper; the tool runs nothing like it.
- **Most instructive failure.** A form-based wizard for AutoTutor (ASAT-FB in Nye et al. 2014; the OpenTutor paper calls it the "Rapid Form-Based Authoring Tool for AutoTutor", so the identification is Claude's inference) was "ultimately not successful because it was hard to revise dialog content", and "content revision is often more time consuming than initial authoring" (OpenTutor paper, 2021, lead author Nye). The tool was built for the first draft, but most of the work is revision driven by learner data. That matters directly for any SuperStructure authoring surface (lineage note, not a reversal; see section 8).

## 2. Snapshot

AutoTutor (since 1997) is a family of conversational tutors in which animated agents guide a learner, by talking, to state the parts of a deep-reasoning answer. Researchers and their partners authored its scripts in ASAT (desktop, then web) and AutoTutor Lite, for computer literacy, physics, CSAL adult literacy (trialogue lessons; the draft's count of 35 wasn't re-found), ElectronixTutor and work done inside GIFT. As of 2025 the Memphis lab's new flagship is an LLM-based successor, the Socratic Playground.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Steps with expected answers | Partial | Expectations are parts of one answer, not ordered steps; 2–10 per main question |
| Hints and feedback on steps | Present | Pump → hint → prompt → assertion per expectation; short feedback and corrections |
| Skills driving mastery or selection | Partial | SKOPE-IT dialogs "in general" target one knowledge component each, shown by descriptive code names; the learner model is the LCC (coverage and irrelevance scores), not per-skill mastery |
| Wrong-answer branches | Present | Misconception records with corrections, matched semantically |
| Research-grade logs | Partial | LSA answer-quality scores logged (SKOPE-IT; per-turn granularity not stated); xAPI from AutoTutor Lite (2021); no DataShop dataset found |
| LMS delivery | Partial | Web service, embedded in host pages, GIFT and ALEKS; no LTI found |

Usually-missing items: misconception records separate from answer branches **partial**. They are records per main question, not shared or attached to skills. Objectives above skills, rationale and standard output: missing. Designer-friendly authoring: partial (natural-language content, but regex and rules need "technical expertise"; Nye 2014). Stable skill identity: missing (names). Calibrated model parameters: partial (thresholds are fitted against human ratings in several projects, but per project, not stored with the script as calibration).
Lens: depth went to the authoring model and the expectation data model. Upstream design reaches the tool only through the ideal answer the domain expert writes. The data loop runs back to content by hand (adding misconceptions and answer variants, retuning thresholds). LSA itself is summarized, because the author picks the space and sets the thresholds.

## 4. Facts

- **Maturity:** research lineage since 1997. Tools: ASAT-D (desktop, "licensed for numerous applications"), ASAT-W (web, with basic version control), ASAT-FB (form wizard, abandoned), ASAT-V (visual flow-chart rule editor, "under development" in 2014; no later release found), AutoTutor Lite (Flash/JS/Python, about 2008–2009; xAPI rework 2021), a Google-service-based "CbITS" authoring tool and a CbITS tool in GIFT (2020). GnuTutor is a separate open-source release for third-party developers; Nye 2014 calls it "a Java open-source release" (the draft's GPLv2/C#/Prolog details weren't re-found and conflict on language).
- **Output standards:** none in the e-learning sense. Delivery is through web services (ACE) called by host pages, GIFT or SKOPE-IT. xAPI comes from AutoTutor Lite (Pan et al. 2021).
- **Source format and openness:** the script format wasn't seen. No public schema, repository or licence for ASAT or ACE was found (the GitHub topic listing returned nothing). Papers call it a "script" holding production rules (from a paper; XML or JSON unverified).

## 5. Data model

```
LessonScript (one conversation unit)                       [from a paper: Cai et al. 2019; Nye 2014; field names are Claude's, not a seen schema]
  agents[]: tutor | peer, each with Speak + StatusReport    [from a paper: Cai 2019]
    tutor agents give only correct answers; peers may give any kind
  mainQuestion (deep reasoning, low uncertainty)            [from a paper]
  idealAnswer (domain expert)                               [from a paper]
  expectations[2..10]:                                      [from a paper]
     text (one sentence)
     regex patterns[] (several orderings and synonyms; bank shared across 118 items)  [from a paper: Carmon 2020]
     hints[] → hintAnswers[] (grown from learner input)
     prompts[] (target one word or phrase) → promptAnswers[]
     assertion
  misconceptions[0..5]: text, patterns, correction (may be empty at first) [from a paper]
  questionAnswerPairs[] (likely learner questions)          [from a paper]
  summary                                                   [from a paper]
  rules[]: condition {status, response type, event, item availability,
           priority, frequency} → action [agent, act, data]   [from a paper: Cai 2019]
  matching settings: LSA space choice; thresholds; (Lite) weight,
           association strength, min rank, min item weight  [from a paper: Wolfe 2013]
LearnerTurnScore (LCC): coverage scores vs each expectation/misconception;
           relevant-new, relevant-old, irrelevant-new, irrelevant-old, coverage (RN/RO/IN/IO/CO)   [from a paper: Wolfe 2013]
Dialog ↔ KC: usually one KC per dialog, descriptive code name (SKOPE-IT)   [from a paper: Nye 2018]
IDs for expectations or misconceptions: not documented           [unverified]
```

- **Enables:** coverage scoring per expectation makes partial answers first-class. A learner who has said two of four parts gets help only on the other two.
- **Enables:** misconceptions and answer variants can be added after data arrives without restructuring the script.
- **Prevents:** reuse. Expectations and misconceptions live inside one main question, with no catalogue, no link to an objective record and no documented IDs. The "same" misconception in two scripts is two strings (Claude's inference from the papers).
- **Prevents:** stable meaning for scores. Thresholds and LSA space are per-project settings, so a coverage score of .6 means different things in different projects. Nothing shows that learner logs record which settings produced a score (unverified).
- **Design context:** the ideal answer is the only design artifact. Objectives, rationale and the source of each expectation (a rubric, the CTA) stay outside. BRCA Gist's content rubric existed beside the script but was not part of it.

## 6. How it works (beyond baseline)

- **Authoring model:** template-filling. Developers make agents and page templates once; domain experts write main questions, ideal answers, expectations, hints and prompts; linguists or technical staff write regex and rules. A team is the norm ("domain experts, linguists, instruction designers, programmers, artists"). Claimed speed: a script in "under 1 h" for users with limited technical skills (Song et al. 2004, cited in Nye 2014). The BRCA Gist tuning took many iterations, with no time reported.
- **Collaboration:** ASAT-W had cloud hosting and "basic version control". The 2020 Google-service tool targeted collaboration; which service it used is unverified (abstract only).
- **AI:** the 2019 paper proposed question generation, automatic question answering and clustering of learner answers. The 2025 Socratic Playground turned expectations and misconceptions, each with weights summing to 1, into JSON prompt fields (P-55). Who writes the lists isn't stated; the appendix wording ("List key points the learner should include") reads as an instruction to the model, which suggests the LLM fills them (Claude's inference).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Agents and page templates are reused across lessons; expectation content is not shared; a regex bank was shared across ElectronixTutor items |
| Updating a delivered course (and learner progress) | Not documented |
| Localization and variants | One LSA space per language; Chinese projects existed (Hu et al. 2018, title only); no variant model found |
| Identity of items and records | Not documented; KCs by descriptive name |
| How AI writes reach content | Proposed: generated questions selected and edited by authors (2019). SPL: prompt fields read at run time |
| How review or sign-off binds to content | None found |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed: EMT template, fixed move ladder | Pedagogy built in; authors write text, not flow | Little room for other dialog forms; ASAT-V tried to open rules up visually | Nye 2014; Cai 2019 |
| Author | Team: domain expert, linguist, programmer | Quality matching | Teachers and IDs can't finish alone; regex needs specialists | Nye 2014; Cai 2019 |
| Change | Persistent rules plus thresholds | One tuning affects every turn | Per-project meaning of scores; tuning is trial and error | Wolfe 2013; Carmon 2020 |
| Expectation order | Algorithmic choice of the next expectation | Adapts to what the learner already said | Teachers prefer predictability; OpenTutor switched to author-set order | OpenTutor 2021 |
| Design context | Absent beyond the ideal answer | Fast start | Objectives and evidence design live elsewhere | All sources |
| AI role | LSA scores (to 2023); LLM tracks coverage (2025) | Less regex and threshold work | Hard to inspect; the ETH team found BERTScore "surprisingly not an apt replacement" for LSA-style matching | SPL 2025; Pal Chowdhury 2024 |
| Scope | Conversation service embedded in hosts (SKO, GIFT, ALEKS) | Reused across platforms | No course model; joins by name | Nye 2013; Nye 2018 |

## 8. Reversals and removals

- **Lineage note: form-based wizard abandoned** (ASAT-FB, under development in 2014; called unsuccessful in 2021 by a paper led by a former AutoTutor researcher). Stated reason: dialog content was hard to revise, and revision costs more than first authoring. Claude's read: an authoring surface must be judged on the revision loop driven by learner data. No dated deprecation or abandonment notice exists, so verification keeps it as a lineage note, not a reversal.
- **R-157: Scripted EMT with LSA → LLM-prompted EMT** (Socratic Playground; Zhang et al. 2024, venue not verified; Hu et al., arXiv, dated 14 Jan 2025). Stated reasons: LSA couldn't parse creative answers, the system "depended heavily on scripted misconceptions and feedback", and scaling meant "significant resources in terms of authoring scripts". The expectation/misconception structure was kept as weighted prompt fields; the matcher and most of the scripting were dropped. Counter-signal: ElectronixTutor's 2023 study found regex the best stand-alone matcher (F1 .509 vs LSA .398, human–human .532) and recommended combining regex with a semantic model trained on a domain corpus (it didn't test LLMs). Claude's read: the expectation record outlived its matcher (R-157).
- **Desktop → web → cloud authoring** (ASAT-D → ASAT-W, before 2014; Google-service CbITS tool 2020; xAPI AutoTutor Lite 2021). Lineage note; ASAT-V was never seen released.
- **Descendant change:** OpenTutor (USC ICT, 2021) replaced AutoTutor's algorithmic next-expectation choice with the author's fixed order, because "instructors preferred a predictable order" (lineage note; different institution, but lead author Nye co-wrote the 2014 AutoTutor review, so not independent of the lineage).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 6 | Review means reverse-engineering design thinking | The ideal answer → expectations split is a readable statement of what counts as understanding, but its source (rubric, objective) isn't recorded | Cai 2019; Wolfe 2013 |
| 8 | Objectives sit unused | Expectations act as micro-objectives that the runtime reads every turn, yet they link to no objective record | Nye 2014 |
| 9 | QA is manual | Threshold tuning against probe answers is a manual QA loop that restarts when expectations change | Wolfe 2013 |

Nothing notable on: 1a–1g, 2, 3, 4, 5, 7, 10.

## 10. Distribution and standing

Channel: research network and public funders (IES for CSAL, ONR, ARL through GIFT). It stayed niche. Authoring cost is the reason given by the lab itself (SPL 2025) and by OpenTutor (2021). Learning gains average about 0.8σ over controls who read static materials for the same time (Nye 2014, project-authored).

## 12. Implications for SuperStructure (Claude's leans)

- **Pattern cards:** P-160 (expectation records scored for coverage across turns); extends P-66 (misconceptions grown from learner answers), P-55 (EMT fields as LLM prompt data), P-34 (probe-set tuning as seeded tests for a scorer, tentative; retagged from P-33 in verification).
- **Pitfalls:** building for first authoring when revision is the main cost (ASAT-FB); per-project thresholds with no record attached to scores; expectations and misconceptions that can't be reused because they live inside one question.
- **Feature scope:** expectations as child records of an assessment item (the "parts a good answer must contain"), each optionally linked to an objective · Later, designed for in v1 · this is the open-response counterpart of alignment, and an LLM grader needs exactly this structure. A probe set stored with an AI-graded item (exemplar good, partial, off-topic and misconception answers with expected verdicts), rerun when the item or grader changes · Later, designed for in v1 · makes AI grading checkable (P-34, P-141).
- **ADR candidates:** expectation and misconception records with IDs, scoped per item or global · Armature · cite under "global vs owned misconception records" rather than as a new ADR. Grader configuration (model or matcher, thresholds, probe results) recorded with each scored response · Armature · new evidence for "recorded evaluation tier for AI content".
- **Open questions:** new evidence for "global vs owned misconception records" (AutoTutor: owned by one question, added from data; a third position beside Oppia and Eedi). New evidence for "where the mastery criterion lives" (here a per-expectation coverage threshold). New: should open-response items declare expectations that a grader reports per expectation, instead of one score?

## 13. Gaps

No access to ASAT, AutoTutor Lite or any script file. The script format (XML or JSON), identifier scheme and rule syntax are known only from paper prose. The 2018 Cai & Hu chapter (queue URL) and the ASAT chapter in *Design Recommendations for ITS* vol. 3 (2015) weren't reachable; the NATO HFM-237 report's AutoTutor section was blocked by the proxy. Whether ASAT-V shipped, whether the Google-service tool used Sheets, how GIFT's AutoTutor integration stores scripts, and whether learner logs record thresholds are all unverified. No DataShop or LearnSphere AutoTutor dataset was checked. Authoring-time figures are a 2004 claim cited secondhand. A script export or the Volume 3 chapter would settle the data model.

## 14. Sources

All accessed 2026-12-10.

- [Cai & Hu (2018), AutoTutor: An intelligent tutoring system and its authoring tools (Memphis Digital Commons record)](https://digitalcommons.memphis.edu/facpubs/7459)
- [Cai, Hu & Graesser (2019), Authoring Conversational Intelligent Tutoring Systems, AIS/HCII 2019 (Springer)](https://link.springer.com/chapter/10.1007/978-3-030-22341-0_46)
- [Nye, Graesser & Hu (2014), AutoTutor and Family: A Review of 17 Years of Natural Language Tutoring, IJAIED](https://link.springer.com/content/pdf/10.1007/s40593-014-0029-5.pdf)
- [Nye et al. (2021), OpenTutor: Designing a Rapid-Authored Tutor that Learns as you Grade (USC ICT; lead author a former AutoTutor researcher)](https://par.nsf.gov/servlets/purl/10313588)
- [Wolfe et al. (2013), The Development and Analysis of Tutorial Dialogues in AutoTutor Lite (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3748232)
- [Nye (2013), Integrating GIFT and AutoTutor with Sharable Knowledge Objects (CEUR)](https://ceur-ws.org/Vol-1009/0707.pdf)
- [Nye et al. (2018), SKOPE-IT: ALEKS and AutoTutor integration (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6310411)
- [Carmon (2020/2021), Semantic Matching Evaluation: Optimizing Models for Agreement Between Humans and AutoTutor (thesis)](https://core.ac.uk/download/480755362.pdf)
- [Carmon, Morgan, Hu & Graesser (2023), semantic matching in ElectronixTutor, Electronics 12(17)](https://mdpi.com/2079-9292/12/17/3654)
- [Pan, Wang, Shubeck & Hu (2021), A Generic CbITS Authoring Tool Using xAPI (record)](https://digitalcommons.memphis.edu/facpubs/7242)
- [Wang, Shubeck & Hu (2020), Google Service-Based CbITS Authoring Tool to Support Collaboration (record)](https://digitalcommons.memphis.edu/facpubs/7983)
- [Same paper, reference list (OUCI)](https://ouci.dntb.gov.ua/works/4Y0LNM07)
- [Hu, Xu, Tong & Graesser (2025), Generative AI in Education: From Foundational Insights to the Socratic Playground for Learning (arXiv)](https://arxiv.org/pdf/2501.06682)
- [Pal Chowdhury, Zouhar & Sachan (2024), AutoTutor meets Large Language Models (arXiv; independent)](https://arxiv.org/html/2402.09216v1)
- [Wikipedia, AutoTutor](https://en.wikipedia.org/wiki/AutoTutor)

Failed: NATO STO-TR-HFM-237 PDF (proxy 403); GitHub topic "autotutor" (no repos parsed); Google search (robots). Springer DOI redirect needed a retry.


## Verification

Verified 2026-12-10 by a separate agent: 24 claims checked; 6 corrected, 4 softened or relabeled, 1 removed, 3 retags (probe-set tuning now extends P-34; the ASAT-FB wizard demoted to a lineage note); 1 source couldn't be re-opened.
