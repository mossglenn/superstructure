Snapshot as of 2026-11-26. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#ab032f14-e31b

# Review: CTAT (Cognitive Tutor Authoring Tools)

CTAT, Carnegie Mellon University HCII (Aleven, Koedinger, McLaren, Sewall and colleagues) · as of 2026-11-26 · reviewer: Claude · Full · tool type: 11. Intelligent tutoring and adaptive tutor authoring · basis: desk research, hands-on no, Amos's notes no · 38 sources opened · evidence tier A (primary docs, file format, repos and papers; independent evidence thin)

**Expected idea:** Mass production (problem templates filled from a spreadsheet of values) and authoring by demonstration (example-tracing behavior graphs), with hints and error messages tied to steps and skills. · **Held?** yes. Correction: mass production shipped and was used at scale, but as a desktop merge to independent files, with no validation and no link back to the template · **Matches queue description?** yes

## 1. What's different here

1. **Authoring by demonstration in the learner's own interface (New; proposed card "Demonstrate in the delivery interface, then generalize").** The author builds the learner screen, then solves the problem in it while the Behavior Recorder captures each action as a selection-action-input (SAI) triple. Correct paths, alternative strategies and common errors are demonstrated, then annotated with hints, error messages and skill labels (project docs). One demonstration is widened by declarations instead of more demonstrations: ordered, unordered and nested groups; optional steps (min traversals 0); and input matchers (range, wildcard, regex, and formulas that reference other steps, such as `link1.authorInput+5`) (wiki, Jul 2024). For one experimental-design tutor, a keystroke-level model put example-tracing authoring at about 27 minutes (26.96: 168 demonstrations plus 24 unordered-group specifications, with mass production assumed to cost nothing). Without unordered groups the same tutor would have needed 40,376 demonstrations, about 99 hours (98.69) (MacLellan & Koedinger 2020, project-affiliated; modelled estimates, not measured times). No reviewed tool records expected behavior by performing it.
2. **Mass production: a structure template × a table of values (New; proposed card "Structure template filled from a value table").** The author replaces problem values in a debugged behavior graph with `%(name)%` variables, including inside hints, error messages and skill labels. CTAT exports a tab-delimited table (variables as rows, **each problem a column**), the author fills it in Excel, and a merge writes one BRD per column (wiki, modified 1 Sep 2026). It was used: 35 stoichiometry problems from three templates, and "over a thousand" whole-number-division graphs. The authors say it pays off even for four isomorphic problems (Aleven et al. 2009, project-authored). For near-isomorphs, setting a link's max traversals to 0 switches that link off for one problem. Unlike P-06 (one value per build target) and OATutor's variabilization, CTAT varies whole worked solutions, feedback and skill tags together.
3. **Competing skill models scored against learner data (New; proposed card "Alternative skill models scored by learner data").** Skill labels sit on the logged step, so every CTAT tutor logs to DataShop with no extra effort (2016 paper). DataShop keeps several named KC models per dataset (step-to-KC mappings keyed by Step ID), scores each by AIC, BIC and cross-validated RMSE, and accepts a new model as a `KC (name)` column added to an exported spreadsheet (DataShop help). Tested redesigns followed: geometry students "reached mastery in 25% less time" (a 2013 close-the-loop study by Koedinger, Stamper, McLaughlin and Nixon, as reported in Koedinger & McLaughlin 2016; also Liu & Koedinger 2017, all project-authored). No reviewed tool treats the skill map as a hypothesis that data can reject.
4. **Instructive failure: skills are free-text labels, and objectives live nowhere in the tool.** A skill is a `name category` string in a `<rule>` element on each edge. The skill inventory is rebuilt on every save (wiki, 2018). There is no skill ID, no shared skill description and no objective layer. Objectives come from the host. OLI attaches objectives to pages and skills to questions; every objective has at least one skill, and a skill can serve many objectives (OLI help, 2018). This confirms the type's "Usually missing" line and gives the KC ADR a concrete shape.

*If CTAT disappeared,* the idea lost would be specifying a tutor's behavior by doing the task once and then declaring what may vary.

## 2. Snapshot

CTAT is CMU's free-for-research toolset for building step-based tutors without programming (example-tracing) or with production rules (cognitive tutors), deployed through CMU's Tutorshop and logged to DataShop. It is used by learning-science researchers and sits behind dozens of studied tutors (Mathtutor, Lynnette, Stoichiometry, Fractions), not in the ID market.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Steps with expected answers | Present | Steps are graph edges; several paths per problem |
| Hints and feedback on steps | Present | |
| Step-level skills driving mastery | Present | Any number per link |
| Wrong-answer branches | Present | Plus "suboptimal" links the learner can continue past |
| Research-grade logs | Present | 1,082 CTAT datasets in DataShop (June 2024; the authors estimate about 147 studies) |
| LMS delivery | Present | Tutorshop; SCORM, OLI, Open edX export since 4.0 |

Beyond the baseline: the section 1 items, plus demonstrated graphs used as regression tests for rule models. Lens applied: depth on authoring, data model, CTA and data loop; runtime in one line each.

## 4. Facts

- **Maturity:** in development since 2002 (2016 paper); at least 54 contributors and about 60 person-years by 2016. The CMUCTAT/CTAT repo has 125 stars and 167 commits; repos in the org were last updated Oct 2024.
- **Adoption:** about 44,000 students (2016). 41,550 Tutorshop accounts in total, about 1,440 with authoring rights, and 121 accounts that created a package since 1 June 2023 (2025 paper, project-authored).
- **Cost claim:** 1:50 to 1:100 hours of instruction to hours of development, against 1:200–1:300 in earlier literature, or "4–8 times as cost-effective" (2016). Per-project ratios ran from 48:1 to 107:1 (2009). The 2009 paper says small projects "have not consistently done better than the historical averages"; the 2016 paper claims even relatively small projects reach 4–8 times.
- **Licence:** "free to use for academic and research purposes" (README). The new web version is available on request.
- **Format:** BRD XML per problem, plus an HTML/CSS/JS interface.

## 5. Data model

```
Problem (BRD file, root <stateGraph>)                         [from export: BRD files]
  attrs: tutorType, caseInsensitive, unordered, lockWidget,
         hintPolicy, suppressStudentFeedback, startStateNodeName
  startNodeMessages: StartProblem(ProblemName), interface
         start values as NotePropertySet messages             [from export]
  node*: uniqueID, text, doneState, x/y                       [from export]
  edge* (a step):                                             [from export]
    actionLabel(preferPathMark, minTraversals, maxTraversals)
    message: Selection (component id), Action, Input          (SAI)
    actor: Student | Tutor | Tutor (unevaluated)              [documented]
    actionType: Correct | Buggy | Fireable Buggy (Suboptimal)
                | Untraceable Error                           [documented]
    hintMessage*            (ordered levels; correct links only)
    buggyMessage            (one; buggy/suboptimal links)
    successMessage
    matchers: Exact | Any | Range | Wildcard | Regex | Formula
              (formula may reference other links, components) [documented]
    rule*: text = "skillName category", indicator             [from export; documented]
    sourceID -> node, destID -> node                          (per-file integer ids)
  EdgesGroups(ordered; reenterable) nested groups of edges    [from export; documented]
  productionRule*: skill inventory + opportunities count,
                   regenerated on save                        [documented]

Skill (no own file):                                          [documented]
  name, category, label, description,
  pKnown, pGuess, pSlip, pLearn, history (bit vector)
  mastery: pKnown >= 0.95 default; values held by Tutorshop

Mass production:                                              [documented]
  Template BRD with %(var)% anywhere (start state, inputs, hints,
  buggy msgs, skills) + Problems table (row = variable,
  column = problem, row 1 = problem name)
  --merge--> N independent BRD files

DataShop (outside CTAT):                                      [documented]
  Dataset -> KC model* (named) -> step-to-KC mapping by Step ID;
  fit: AIC, BIC, CV RMSE (AFM)

Host objectives (OLI, outside CTAT):                          [documented, OLI help]
  LearningObjective -> page; LO <-> Skill many-to-many (LO has >=1 skill);
  Skill -> question
```

- **Enables:** one human-readable file holds a problem's behavior, feedback and skill tags; whole problem families can be generated; DataShop analysis needs no later tagging pass.
- **Prevents:** stable skill identity (a rename or misspelling creates a new KC); reuse of hints or error messages across problems; any link to objectives or rationale inside the tool.
- **Identity:** IDs are per file only. Generated problems keep the column name but no link to the template or table row, so a re-merge would overwrite hand edits (Claude's inference from the workflow).
- **Variants:** none in the format. Translation relies on a third-party prototype script that rewrites BRD and HTML text, with hand-written overrides per string (translate-ctat-tutors).
- **Design-context hook:** the `<rule>` label on each edge. If it held a KC ID instead of a string, objectives could attach above it.

## 6. How it works

- **Authoring model:** build the interface (drag-and-drop HTML editor since 4.2, before Sep 2017 per the release-notes page date; the exact release date is unverified; before that, code) → set the start state → demonstrate correct, alternative and buggy paths → annotate → generalize → optionally template and mass-produce → test in Test Tutor mode → package for Tutorshop.
- **Design context:** the papers name cognitive task analysis as step one, but it reaches the tool only as the graph's shape and its skill labels. No CTA artifact is stored. Quantitative CTA in DataShop feeds back into labels and redesigns. Skills are read by the runtime (knowledge tracing, problem selection) and by DataShop.
- **QA:** Test Tutor mode can start from any state. For rule-based tutors, "Test Cognitive Model on All Steps" checks the model's verdict against every demonstrated link. Mass-production merges have little validation: a blank cell can break the merge (enter `NA`), a malformed variable (for example `%(` without `)%`) raises an error when the problems table is created, and overwriting an existing table erases its data (Mass Production wiki). What happens to a misspelled but well-formed variable is undocumented.
- **AI:** SimStudent and Apprentice Learner models learn rules from the author's demonstrations and feedback (research builds only).
- **One line each:** BKT per skill; Tutorshop serves fixed sequences or mastery-based selection, with an API for custom selectors; a real-time teacher dashboard; Rails hosting; export to OLI, Open edX, SCORM.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Template re-merge regenerates all problems; nothing else linked |
| Updating a delivered course | New Tutorshop package; version pinning undocumented |
| Localization and variants | None built in |
| Identity of items and records | Problem name, per-file IDs; skills by name string |
| How AI writes reach content | n/a |
| How review or sign-off binds to content | None |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Surface | Demonstrate in the real UI, then edit a graph | Non-programmers specify behavior by doing the task | The graph is "too complex to handle," and hints need "a lot of manual input" | CTAT-Redesign (METALS students with Aleven) |
| Change | Declarations (groups, matchers, formulas) and templates | One demonstration covers many orders and values | Matcher logic is invisible in the graph view | Generalizing wiki |
| Reuse | The template merge produces copies | Simple, file-based, works with Excel | No path back to the template; hand fixes are lost on re-merge (inference) | Mass Production wiki |
| Design context | Skills linked and tested against data; objectives absent | The skill model is tested empirically | Skill labels mean little to SMEs; alignment must live in the host | Skill wiki; OLI help |
| Structure | Example tracing by default; rule models optional | No programming; completeness is explicit | Only moderately branching problems; inefficient for simple MCQs | 2016 paper |

## 8. Reversals and removals

| What changed | When (evidence) | Stated reason | Claude's read |
|---|---|---|---|
| Flash deprecated (it "will not be supported in the future"); HTML5 components added; Java interfaces fade from the docs | CTAT 4.0 notes (undated; the release-notes page was last modified 6 Sep 2017, so 4.0 predates that); the 2016 paper calls Flash "on the decline" | Flash not supported on every client | Interfaces built in a vendor runtime had to be rebuilt (a Mathtutor Flash-to-HTML converter repo was updated Apr 2022). The BRD outlived the interfaces |
| Jess superseded: Nools "recommended" for new tutors; rule engines moved into the browser | Wiki, Apr 2019; 4.4.0, 16 Jul 2020 | Server capacity | Moving the runtime to the client let it scale |
| Desktop CTAT superseded by a web reimplementation inside Tutorshop; all authors urged to move | Wiki news, 4 Dec 2023 | Not stated (the 2025 paper cites collaborative authoring and publishing) | Authoring moved inside the host. One documented loss: "For the online CTAT, right now we are only supporting toggling the ordered mode globally" (wiki, 30 Jul 2024) |

No end-of-support notice for CTAT was found.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1f | Lock-in | Open XML format, but licensed for academic and research use only | README |
| 2 | No single editable format | One BRD per problem holds steps, feedback and skills; the interface is separate HTML | BRD files |
| 8 | Objectives unused | Inverted, as in OATutor: skills drive selection and analysis, and objectives are absent | Skill wiki |
| 9 | Manual QA | Demonstrated graphs act as regression tests for rule models; merges go unvalidated | Wiki |

Nothing notable on: 1a–1e, 1g, 3–7, 10.

## 10. Distribution and standing

- **Channel:** research network (LearnLab, summer schools, OLI, DataShop) and research funding.
- **Why niche:** tens of thousands of students, but only about 1,440 authoring accounts ever, and an estimated 800 or so that made a package (2025 paper); an academic-only licence. Claude's hypothesis: CTAT is built for research validity, so its payoff goes to researchers, the same mismatch seen in OATutor and Coursetune.

## 11. What users say

Little practitioner talk exists. Dermeval et al. (2018, independent) found that eight of 33 ITS-authoring studies involve CTAT, with no dedicated usability study. In a comparison with 16 authors (Devasani et al. 2012, via Dermeval), CTAT's early speed advantage over xPST was gone by the third problem; the authors call time comparisons "speculative" given the small sample. A student redesign project (project-affiliated) names graph complexity and manual hint entry as the main barriers.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** New: P-47 (demonstrate in the delivery interface, then generalize), P-48 (structure template filled from a value table) and P-49 (alternative skill models scored by learner data; DataShop's mechanism). Reversals R-19 to R-21. Extends P-06 (values that vary whole worked solutions, not just terms), P-08 (switching a link off for one instance), P-30 (contrast: CTAT's merge has only minimal validation), P-44 (Tutorshop has no condition records; randomization is done by spreadsheet import) and P-13 (error messages exist per problem, with no misconception records).
- **Mass production in an ID tool, and what it would cost (inference):** an item or block template with named slots (values, options, feedback, objective or KC links), plus a value table whose rows are linked instances with stable row IDs. When the template changes, instances regenerate and keep their overrides. Cost: slot validation (an unknown or empty slot is an error), a table editor or XLSX round trip, an instance-to-template relation, override handling, and a review model (review the template and table, then sample instances). Moderate; much of it overlaps term values and CoQui items.
- **Authoring by demonstration in an ID tool, and what it would cost (inference):** a record mode where the designer plays the learner view, each action becomes an expected response or a tagged wrong answer, and matchers and order groups then generalize it. Cost: high. It needs runtime components with stable IDs, a uniform event model (SAI), a matcher library and a path editor. That is Storyline-ceiling work, suited to software simulations and multi-step problems.
- **Pitfalls:** skills as strings on each step; generated copies with no path back; dependence on a vendor interface runtime.
- **Feature scope candidates:**
  - Item templates with named slots filled from a value table, each generated item linked to its template and row · Later, designed for in v1 · CTAT mass production; identity has to exist from v1.
  - Answer matchers beyond exact match (range, pattern, formula over other responses) · Later · in CTAT these cut demonstrations by orders of magnitude.
  - Record-mode authoring of expected and wrong responses · Open · CTAT's core idea, at high cost.
  - KC model export and import keyed by stable step IDs, with named alternative models · Later · DataShop bridge.
- **ADR candidates:**
  - New evidence for "Knowledge components as their own record type" · Armature · CTAT keeps KCs as strings; OLI holds objective ↔ skill links many-to-many; DataShop keeps several named step-to-KC mappings. This suggests KC records, an objective ↔ KC relation, and step ↔ KC mapping stored as a named, versioned model rather than a field on the item.
  - Template-instance relation (item → template revision + value row) · Armature · lets regeneration keep identity and review state.
- **Open questions:**
  - New: should generated items stay linked to their template or become detached copies? Options: (a) detached copies, as CTAT does; (b) linked instances with overrides; (c) linked, with no overrides. Lean: (b), consistent with P-01.
  - New: one canonical skill map, or several named KC models compared against data? Lean: one active model now, alternates later through the DataShop bridge.
  - Evidence for "Should learner answer data flow back into authoring": CTAT and DataShop form the longest-running working loop, with tested redesigns.

## 13. Gaps

- No hands-on use. The 2023 web version is by request only, so its data model, and whether mass production survives in it, are unverified.
- Release dates for 3.4–4.1, and when Flash was finally removed, are unverified (the mirrored notes are undated).
- The opened BRD files contain no skills or groups; `<productionRule>` and the group XML come from the docs.
- Mass-production counts come from 2009; later papers give none.
- Independent evidence is thin.

## 14. Sources

All accessed 2026-11-26.

- [CMUCTAT/CTAT GitHub wiki, home](https://github.com/CMUCTAT/CTAT/wiki)
- [CTAT wiki Home (mirror, news items)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/Home)
- [CTAT Release Notes (mirror)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/Release-Notes)
- [Mass Production (mirror)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/Mass-Production)
- [CTAT Behavior Graphs (mirror)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/CTAT-Behavior-Graphs)
- [Annotating a Behavior Graph (mirror)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/Annotating-a-Behavior-Graph)
- [Generalizing a Behavior Graph (mirror)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/Generalizing-a-Behavior-Graph)
- [Example-tracing Tutors (mirror)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/Example-tracing-Tutors)
- [Skill Attributes and Behavior (mirror)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/Skill-Attributes-and-Behavior)
- [Cognitive Tutors (rule based) (mirror)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/Cognitive-Tutors-(rule-based))
- [Creating an HTML Tutor Interface (mirror)](https://github-wiki-see.page/m/CMUCTAT/CTAT/wiki/Creating-an-HTML-Tutor-Interface)
- [CMUCTAT GitHub organization](https://github.com/CMUCTAT)
- [CMUCTAT/CTAT repository](https://github.com/CMUCTAT/CTAT)
- [CTAT BRDs directory index](https://pact-cvs.pact.cs.cmu.edu/CMUCTAT/CTAT/BRDs)
- [ctat-manual-tutor-creation-example-01.brd (raw)](https://raw.githubusercontent.com/CMUCTAT/CTAT/master/BRDs/ctat-manual-tutor-creation-example-01.brd)
- [ctat-manual-tutor-creation-example-06.brd (raw)](https://raw.githubusercontent.com/CMUCTAT/CTAT/master/BRDs/ctat-manual-tutor-creation-example-06.brd)
- [CTAT Examples directory index](https://pact-cvs.pact.cs.cmu.edu/CMUCTAT/CTAT/Examples)
- [CTATTextInput.brd (raw)](https://raw.githubusercontent.com/CMUCTAT/CTAT/master/Examples/CTATTextInput.brd)
- [FractionAddition.brd (raw; edges beyond readable range)](https://raw.githubusercontent.com/CMUCTAT/CTAT/master/Examples/FractionAddition.brd)
- [mathtutor_templates/HTML directory index](https://aceh.pact.cs.cmu.edu/CMUCTAT/CTAT/Templates/mathtutor_templates/HTML/?C=N&O=D)
- [CTAT Tutorials and Documentation](https://pact-cvs.pact.cs.cmu.edu/CMUCTAT/CTAT/docs/tutorials-and-doc.html)
- [Creating an Example-Tracing Tutor (tutorial)](https://pact-cvs.pact.cs.cmu.edu/CMUCTAT/CTAT/docs/tutorial-example-tracing.html)
- [Aleven, McLaren, Sewall & Koedinger 2009, A new paradigm for intelligent tutoring systems: Example-tracing tutors (IJAIED; project-authored)](https://learnlab.org/wp-content/uploads/2025/07/AlevenMcLarenSewallKoedinger2009.pdf)
- [Aleven et al. 2016, Example-tracing tutors: Intelligent tutor development for non-programmers (IJAIED; project-authored)](https://aceh.pact.cs.cmu.edu/Aleven_etal_2016_CTAT_IJAIED.pdf)
- [An Integrated Platform for Studying Learning with Intelligent Tutoring Systems: CTAT+TutorShop (arXiv 2502.10395, 2025; project-authored)](https://arxiv.org/pdf/2502.10395)
- [MacLellan & Koedinger 2020, Domain-General Tutor Authoring with Apprentice Learner Models (IJAIED; project-affiliated)](https://link.springer.com/article/10.1007/s40593-020-00214-2)
- [Liu & Koedinger 2017, Closing the Loop (JEDM 9(1); project-authored)](https://jedm.educationaldatamining.org/index.php/JEDM/article/view/212)
- [Liu & Koedinger, Going Beyond Better Data Prediction (Handbook of Learning Analytics ch. 6, 2017)](https://solaresearch.org/wp-content/uploads/2017/05/chapter6.pdf)
- [Koedinger & McLaughlin 2016, Closing the loop with quantitative cognitive task analysis (EDM)](https://www.cais.usc.edu/wp-content/uploads/2018/02/Koedinger-2016-Quantitative-CTA.pdf)
- [DataShop Help: KC Models](https://pslcdatashop.web.cmu.edu/help?page=kcm)
- [LearnLab wiki: KC Model in Transaction Export](https://learnlab.org/research/wiki/index.php/KC_Model_in_Transaction_Export)
- [OLI help: What are learning objectives and skills?](https://olihelp.freshdesk.com/support/solutions/articles/32000023904-what-are-learning-objectives-and-skills-)
- [CTAT in OLI Development, Tips and Tricks V2 (31 Jul 2018)](https://ringenberg.github.io/blog/2018/07/31/CTAT-OLI2)
- [translate-ctat-tutors README](https://raw.githubusercontent.com/conradborchers/translate-ctat-tutors/main/README.md)
- [CMU Open Simon: Mathtutor](https://www.cmu.edu/simon/open-simon/toolkit/tools/learning-tools/mathtutor.html)
- [Dermeval et al. 2018, Authoring tools for designing ITS: a systematic review (IJAIED; independent)](https://link.springer.com/content/pdf/10.1007/s40593-017-0157-9.pdf)
- [Redesign of Cognitive Tutor Authoring Tools (TutorTown, METALS project)](https://tutortown.github.io/CTAT-Redesign)
- [TutorsFromData README (raw; title only)](https://raw.githubusercontent.com/CMUCTAT/TutorsFromData/master/README.md)

Failed fetches: github.com wiki Mass-Production and Home (rate limited; read via mirror), github.com BRDs tree (robots), pact-cvs example-06.brd (served as binary), translate-ctat-tutors repo page (rate limited; raw README read).
