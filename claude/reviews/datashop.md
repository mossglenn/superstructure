Snapshot as of 2026-11-29. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#1bbdc098-6b04

# Review: DataShop (LearnSphere)

DataShop and Tigris, LearnSphere / LearnLab, Carnegie Mellon University (with MIT, Stanford, Memphis for LearnSphere) · as of 2026-11-29 · reviewer: Claude · depth: Light · tool type: 9. QA, evidence, standards and analytics (data side of type 11) · basis: desk research (help pages, web-services API PDF, workflow component metadata, project papers); hands-on: no; Amos's notes: no · 37 pages opened (11 searches) · evidence tier: B (primary docs and code; the papers are project-authored, with no independent evaluation found)

**Expected idea:** Learning curves and KC model comparison as a data-to-design feedback loop (Torus pins one model per section and leaves alternatives to the analysis side). · **Held?** yes, and it goes further. Beyond scoring models (P-49), DataShop sorts every KC's learning curve into a named category with a suggested design action, and it exposes that through a web service. The loop back into authoring tools is thin: results are text exports, and the KC map goes back only by hand · **Matches queue description?** yes

## 1. What's different here

1. **Learning-curve categories as design findings (New, P-86).** For error-rate curves by KC, DataShop drops points with too few students, then checks the rest in order and assigns each KC one category. *Too little data*: fewer points remain than the opportunity threshold. *Low and flat*: the help says a point "ever dips beneath" the low-error threshold (the API PDF instead describes all points below it; the two documents disagree). *Still high*: the last point is above the high-error threshold. *No learning*: the AFM-predicted slope is under the slope threshold. *Good*: none of these apply. The API's defaults are 10 students, 3 opportunities, 20%, 40% and a slope of 0.001; the help traces the 20% to Bloom's mastery learning and calls 40% "a more arbitrary default". The help pairs each category with a design reading: too little data → add tasks or merge KCs; low and flat → likely over-practice, reduce tasks; still high → add practice; no learning → split the KC via KC model export and import (help; the API PDF gives no suggestions). Categorization shipped in 7.1 (25 Oct 2013) and reached web services in 8.1 (16 Dec 2014). The service returns one tab-delimited row per KC (category, KC intercept and slope, unique steps, opportunities, step instances) plus a model summary: % per category, observations, AIC and item cross-validation. P-49 ranks whole models and draws a curve per KC; this goes one step further and puts a named, threshold-based verdict on each skill, and so on each group of items. The thresholds are parameters, so the policy can be stated and changed. Contrast P-20 (Oppia's detector tasks), P-66 and P-58: those flag cards, answers or interface anchors and suggest content fixes, while DataShop flags the skill model and suggests changing its granularity or the practice dose (Claude's reading of the novelty: the detector-with-suggestion form is shared with P-20 and P-58; the target is new).
2. **Step identity is the problem name plus the step name, and a revised KC model is a new name or an overwrite (Extends P-49).** In the KDD Cup data format, the pair (problem name, step name) is "the only unique identifier for a step", since step names collide across problems (project says). For KC import, DataShop exports a "Step ID" column ("a unique step identifier used for importing a KC model"), which "must remain intact"; it is DataShop-generated and scoped to the dataset (Claude's inference that it is a surrogate). An import file is `Step ID` plus one `KC (ModelName)` column per model, with extra same-named columns for multi-KC steps. The web service refuses unknown step IDs (error -20), any model name that already exists, and names over 50 characters, and lists no update or delete method. The web import, by contrast, lets a same-named column overwrite an existing model (help: delete duplicate columns "unless you want to overwrite these"). So a revision is either a new model name, which makes the model list a rough version history with no record of which model each one revised, or an overwrite, which keeps no history (Claude's inference). Two auto-generated baselines, Single-KC and Unique-step, sit beside the authored models. In Unique-step, steps observed below a threshold get no KC; the help states it as "10% of the total number of students represented in the dataset, or 10 or more students" (how the two clauses combine is unclear).
3. **A bridge from the design record into the analysis (Extends P-49; new evidence for the KC ADR).** The Tigris component OliLoToKc (Bier, Aug 2018) turns an OLI course's skills, problems and learning-objectives tables into a DataShop KC import. It can import the result into a named dataset itself, and it warns that skill IDs are often "unintelligible", so titles can stand in. RISE (Lumen Learning, Nov 2018) classifies each *outcome* into quadrants by average resource views and average assessment score, for courses whose content and items are aligned to outcomes. The LearnSphere paper's example flags "Classify different types of atomic bonds" at 58% despite higher-than-average use. Both feed design data in. Neither writes findings back to the authoring tool.

**Most instructive failure:** the loop runs only through researchers. After a better model is found (by fitting AFM, reading curves, hypothesizing and re-fitting), Liu & Koedinger (JEDM, 2017; project-authored) name four more manual steps: interpret the finding, test the interpretation on new datasets, change the deployed tutor, and show learning gains in a classroom study. It produced real gains: geometry post-test 0.85 vs 0.73 (d = 0.47), though time on the tutor was not lower (111.6 vs 105.4 minutes, not significant). A 2019 LearnLab summary cites "25% less time" to mastery from a different, earlier study (Koedinger, Stamper & McLaughlin 2013). The LFA Search component caps input at 100,000 rows because search is "very computational expensive" (a run time of days or weeks is unverified). Its output reaches a tutor only when someone re-tags the tutor's skill strings (Claude's inference).

## 2. Snapshot
DataShop is CMU's open repository of fine-grained learner-interaction data. It started under the Pittsburgh Science of Learning Center in 2006 and is now part of LearnSphere, adding learning curves, AFM model comparison, an error report and Tigris analysis workflows. Its users are learning-science researchers and tutor teams (CTAT, OLI, Carnegie Learning), not instructional designers.

## 3. Baseline check (type 9, provisional)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Deterministic checks with reason codes | Present | Category plus thresholds in the response header; error codes on the API |
| Findings framed as prompts, not verdicts | Present | Each category is a suggestion ("consider splitting"); "Other" was renamed "Good" in 2014 |
| Usually missing: persistent finding history | Missing | Classify recomputes on every call; no first-seen or resolved state |
| Usually missing: stable IDs to key results on | Partial | Surrogate Step ID inside a dataset; KCs are name strings; models are keyed by name |

Beyond the baseline: per-KC findings derived from a fitted model; named alternative models; DOIs on datasets (11.4, 11 Apr 2026). Lens: the type-11 data-feedback item got the depth. Governance, IRB and access are covered in one line here: per-project access at view, edit or admin level, and free.

## 4. Facts
- **Adoption:** 164 datasets and 25M transactions (Jun 2009). 2,063 datasets, 302M student actions and 882k student hours (Jul 2019). Over 4,330 datasets and 395M transactions (Jan 2024). Tigris: over 2,000 workflows by 600+ users, and 80+ components (Jan 2024). The WorkflowComponents repo has 1,184 commits and 28 stars (unverified; GitHub API not enabled for this run).
- **Activity:** 11.0 (Jun 2024, redesign); 11.4 (Apr 2026, DOIs); help footer dated 23 Mar 2026.
- **Formats:** DataShop XML logging (context, tool and tutor messages); tab-delimited transaction import; exports at transaction, student-step and student-problem level, plus KC model export; signed REST web services.

## 5. Data model

```
Project {PI, data provider, IRB, access: view|edit|admin}            [documented]
 └ Dataset {unique name, released?, DOI (11.4), citation fields}       [documented]
    ├ Sample* {filters ANDed, shared?}  "All Data" default             [documented]
    │    └ → new Dataset (same project, inherits permissions;
    │          user KC models optional; ≤250k transactions)            [documented]
    ├ Level(type,title)* → Problem {name; problem view counter}       [documented]
    │    └ Step {step name; Step ID for KC import}                     [documented; identity = problem+step name per KDD format; Step ID as surrogate inferred]
    │         └ Transaction {student, session, time, attempt|hint,
    │             selection/action/input, outcome, feedback, condition,
    │             event type assess|instruct, CF(name)*, KC(model)*}    [documented: import format]
    ├ KC model* {name ≤50, unique; API import refuses existing names,
    │    web import can overwrite a same-named model;
    │    mapping step→KC (0..n) | correct-transaction→KC (logged);
    │    Single-KC, Unique-step auto}                                  [documented]
    │    └ AFM fit {AIC, BIC, CV RMSE student/item/unblocked;
    │         per KC: intercept (difficulty), slope (learning rate);
    │         per student: intercept}                                   [documented]
    │    └ Curve category per KC {too little data|low and flat|
    │         no learning|still high|good; thresholds}                  [documented: help + API doc]
    ├ Problem content (by conversion tool + content version) ↔ problem [documented]
    └ External analysis*, Files*                                       [from API doc]
Tigris Workflow {components (XSD + program), connections, outputs zip} [documented; component info.xml]
```

- **Enables:** comparing hypotheses about the skill map on the same evidence; findings scoped to a skill; a data side that already accepts a KC map from a design record (OliLoToKc).
- **Prevents:** following a step across content revisions. Renaming a problem or step creates new steps, and old mappings don't apply to them (Claude's inference from the identity rule). There is no lineage between KC models and no record of why a model was added.
- **Error attribution:** if a step has a correct attempt, only that attempt's KCs count. Otherwise the union of KCs from error attempts counts, as the tutor's "best guess."
- **Design context hook:** the KC label. Objectives exist only in what feeds the import (OLI tables, RISE outcome columns).

## 6. How it works
- **Authoring model:** none; the KC map is edited in a spreadsheet and re-imported.
- **Output and interoperability:** API endpoints `exportkcm`, `importkcm`, `learningcurves/classify` and `learningcurves/points`, plus custom fields and external analyses. Workflow API: list, modify (upload inputs), run, and fetch outputs as a zip.
- **AI:** a Tigris component scores text answers with an OpenAI model and returns a rationale (Sep 2024).

| Mechanism | This tool's answer |
|---|---|
| Identity of items and records | Problem + step name; surrogate Step ID per dataset; KCs and models by name |
| Updating a delivered course | New data becomes a new dataset; no link to content revision beyond optional content versions |
| How review binds | n/a |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Skill map: one ↔ many | Many named models per dataset | Hypotheses tested against data | Picking the active model is outside the tool | KC help |
| Finding: score ↔ category | Category with thresholds and a suggestion | Readable by non-statisticians | Default cut-offs (one called "arbitrary" by the help) that few will change; categories are recomputed, never tracked | Help; API v0.39 |
| Scope: repository ↔ loop | Repository plus analysis | Long-lived, reusable data | Write-back to tutors is manual | Liu & Koedinger |

## 8. Reversals and removals
- **Export headers renamed (Oct 2013):** in the KC model export `KC Model (name)` became `KC (name)`, and in the transaction format `KC(name)` became `KC (name)` (export format history). Since import reads these headers, older scripts would have had to change (Claude's inference). Lesson (Claude's read): column headers in an exchange format are a contract.
- **Categories renamed (14 Mar 2014):** "Other" became "Good". It was introduced as four categories in Oct 2013. Lesson: the leftover bucket became a positive verdict, which makes the finding more of a judgment than before.
- **Problem View added to exports (Jul–Oct 2011):** opportunity boundaries depend on problem starts, which the tab-delimited format marks by incrementing Problem View; before this, a transaction export lost that information (LearnLab wiki: data lost for Carnegie Learning datasets). DataShop 5.1 (14 Oct 2011) added Problem View and Problem Start Time, warning that metrics, and so AIC and BIC, could shift for datasets created from the tab-delimited format.
- **No removals found** in the 2011, 2013 and 2014 news, the export history or the API. Whether MOOCdb and DataStage are still active in LearnSphere is not stated (2024 paper). These changes are small and are not added as pattern-library reversal rows.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives unused | Skills, not objectives, are tested against data; objectives only through OliLoToKc or RISE inputs | Component info |
| 9 | Manual QA | Learning-curve categories turn learner data into an automatic per-skill check, after delivery | Help; API |

Nothing notable on: 1a–1g, 2–7, 10.

## 10. Distribution and standing
Channel: research network and funders (NSF, LearnLab, Simon Initiative), free access. Growth comes from tutor platforms logging to it directly (CTAT, OLI).

## 12. Implications for SuperStructure (Claude's leans)
- **Cards:** P-86 (learning-curve categories as design findings); extends P-49 (and corrects its "keyed by stable step ID" wording).
- **Pitfalls:** step identity by name; model revisions with no lineage; findings with no lifecycle.
- **Feature scope:** import per-KC curve categories as advisory findings on KC and objective records · Later, designed for in v1 · identity has to line up from v1. Export the step→KC map in DataShop's KCM format, keyed by stable IDs · Later.
- **ADR evidence:** step-to-KC named model (DataShop models are keyed by name: new name or overwrite, no lineage); stable IDs into runtime data (problem + step name is the key); finding lifecycle records (classify is stateless).

## 13. Gaps
No hands-on use; no account (web services need approved keys). The Step ID scheme (surrogate vs derived) and the behaviour on renamed problems are inferred. Beyond the help's note on the 20% and 40% defaults, no study of the categories' accuracy was found. The help and the API PDF disagree on the low-and-flat rule (any point vs all points below the threshold); live behaviour is unverified. LFA run times were not found in the sources opened. Torus's DataShop export was not verified (source path not found). Independent evidence is absent. The /about page contained embedded instructions addressed to AI systems; they were ignored as untrusted page content.

## 14. Sources
All accessed 2026-11-29.
- [DataShop Help: KC Models](https://pslcdatashop.web.cmu.edu/help?page=kcm)
- [DataShop Help: Learning Curve](https://pslcdatashop.web.cmu.edu/help?page=learningCurve)
- [DataShop Help: Learning Curve Algorithm](https://pslcdatashop.web.cmu.edu/help?page=learningCurveAlgorithm)
- [DataShop Help: Model Values](https://pslcdatashop.web.cmu.edu/help?page=modelValues)
- [DataShop Help: Tab-delimited import format](https://pslcdatashop.web.cmu.edu/help?page=importFormatTd)
- [DataShop Help: Importing New Data](https://pslcdatashop.web.cmu.edu/help?page=import)
- [DataShop Help: Samples](https://pslcdatashop.web.cmu.edu/help?page=samples)
- [DataShop Help: Step List](https://pslcdatashop.web.cmu.edu/help?page=stepList)
- [DataShop Help: Problem Content](https://pslcdatashop.web.cmu.edu/help?page=problemContent)
- [DataShop Help: Workflows](https://pslcdatashop.web.cmu.edu/help?page=workflows)
- [DataShop Help: Glossary](https://pslcdatashop.web.cmu.edu/help?page=terms)
- [DataShop Help: Citing](https://pslcdatashop.web.cmu.edu/help?page=citing)
- [DataShop Help: Export Format History](https://pslcdatashop.web.cmu.edu/help?page=exportFormatHistory)
- [DataShop Help index](https://pslcdatashop.web.cmu.edu/help)
- [DataShop home](https://pslcdatashop.web.cmu.edu/), [About](https://pslcdatashop.web.cmu.edu/about), [About (index)](https://pslcdatashop.web.cmu.edu/about/) (news: 11.0, 2 Jun 2024; 11.4, 11 Apr 2026), [FAQ](https://pslcdatashop.web.cmu.edu/about/faq.html)
- [News 2011](https://pslcdatashop.web.cmu.edu/about/news-2011.html), [News 2013](https://pslcdatashop.web.cmu.edu/about/news-2013.html), [News 2014](https://pslcdatashop.web.cmu.edu/about/news-2014.html)
- [DataShop Public API v0.39 (PDF)](https://pslcdatashop.web.cmu.edu/api/DataShop%20Public%20API-v0.39.pdf)
- [LearnSphere Workflow Public API v0.2 (PDF)](https://pslcdatashop.web.cmu.edu/api/LearnSphere%20Workflow%20Public%20API-v0.2.pdf)
- [KDD Cup 2010 data format](https://pslcdatashop.web.cmu.edu/KDDCup/rules_data_format.jsp)
- [Case study: Using DataShop to discover a better KC model](https://pslcdatashop.web.cmu.edu/about/case-studies/koedinger-geometry-script-for-web.htm)
- [Koedinger et al., A Data Repository for the EDM community: The PSLC DataShop (Handbook of EDM, 2010; project-authored)](https://learninganalytics.upenn.edu/ryanbaker/10.1.1.206.4841.pdf)
- [Stamper et al. 2011, Managing the Educational Dataset Lifecycle with DataShop (AIED; abstract only)](https://link.springer.com/content/pdf/10.1007%2F978-3-642-21869-9_100.pdf)
- [Koedinger, McLaughlin & Stamper 2012, Automated Student Model Improvement (EDM; abstract)](https://learntechlib.org/p/54716)
- [Liu & Koedinger, Closing the Loop (JEDM; project-authored)](https://jedm.educationaldatamining.org/index.php/JEDM/article/download/212/pdf_29)
- [Stamper et al., LearnSphere: A Learning Data and Analytics Cyberinfrastructure (JEDM, c. 2024; project-authored)](https://jedm.educationaldatamining.org/index.php/JEDM/article/download/769/202)
- [LearnLab: DataShop and LearnSphere summary (2019)](https://learnlab.org/wp-content/uploads/2019/11/DataShopLearnSphere.pdf)
- [LearnSphere help](https://learnsphere.org/help.html)
- [LearnSphere/WorkflowComponents (GitHub)](https://github.com/LearnSphere/WorkflowComponents), README (raw), and component info.xml files (raw): [OliLoToKc](https://raw.githubusercontent.com/LearnSphere/WorkflowComponents/dev/OliLoToKc/info.xml), [RISE](https://raw.githubusercontent.com/LearnSphere/WorkflowComponents/dev/RISE/info.xml), [OliToRISE](https://raw.githubusercontent.com/LearnSphere/WorkflowComponents/dev/OliToRISE/info.xml), [AnalysisLFASearch](https://raw.githubusercontent.com/LearnSphere/WorkflowComponents/dev/AnalysisLFASearch/info.xml), [KCImport](https://raw.githubusercontent.com/LearnSphere/WorkflowComponents/dev/KCImport/info.xml), [AILessonScoring](https://raw.githubusercontent.com/LearnSphere/WorkflowComponents/dev/AILessonScoring/info.xml)
- [LearnLab wiki: KC Model in Transaction Export](https://learnlab.org/research/wiki/index.php/KC_Model_in_Transaction_Export), [Add Problem View to Export and Import](https://learnlab.org/research/wiki/index.php/Add_Problem_View_to_Export_and_Import)

Failed fetches: OLI Torus DataShop export source paths on raw GitHub (404); full text of Stamper & Koedinger 2011 (paywalled); direct curl to pslcdatashop.web.cmu.edu (proxy refused; WebFetch worked).
