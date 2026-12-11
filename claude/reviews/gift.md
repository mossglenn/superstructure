Snapshot as of 2026-12-06. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#2e5dfe76-0103

# Review: GIFT (Generalized Intelligent Framework for Tutoring)

GIFT, US Army DEVCOM Soldier Center (formerly ARL), with Dignitas Technologies as main developer · as of 2026-12-06 · reviewer: Claude · Light · tool type: 11. Intelligent tutoring and adaptive tutor authoring · basis: desk research (public wiki pages, release notes, papers), hands-on no, Amos's notes no · 33 sources opened · evidence tier B (primary docs and project-authored papers; the few outside authors co-wrote with ARL staff; content-metadata schema not seen)

**Expected idea:** An open authoring framework that keeps domain, learner and pedagogy modules separate. · **Held?** partly. The files keep the modules apart, but the framework isn't under an open-source licence (custom EULA: source downloadable after registration, but no sale and mandatory GIFT branding on derivatives, terms the Open Source Definition doesn't allow; Claude's reading) and concept names hold the modules together. · **Matches queue description?** partly ("open" holds only as source-available after registration, not as an open-source licence)

## 1. What's different here

1. **Content tagged by instructional role, chosen at run time by a separate pedagogy policy (New: P-146).** Each content file has a metadata file listing the concepts it covers and LOM-derived attributes (interactivity type, difficulty, skill level, coverage). A pedagogy configuration, authored in its own tool (PCAT), states the ideal metadata attributes for content in the Merrill quadrants (Hoffman & Ragusa, GIFTSym2), moderated by learner attributes such as knowledge, motivation, self-regulatory ability and self-efficacy (Goldberg 2015; eMAP wiki). In practice this applies to Rule and Example: Recall is a generated quiz, and Practice configuration was "still being addressed" in 2015 (Goldberg 2015). On entering the Rule or Example quadrant the eMAP engine picks content in a stated order: no repeats; fewest items covering the needed concepts; best learner-state match; paradata (past use); then random (eMAP wiki). Authors describe content and policy and never draw a path. This is the strongest "describe, don't hand-build" mechanism in type 11. P-102 (build-time, one-way), P-120 (specificity among alternatives) and P-23 (audience filters) don't cover it.
2. **Concept-tree assessment that drives strategies through declared state transitions (Extends P-46, P-81).** DKF tasks → concepts → conditions; Java conditions assess simulator data into Below, At or Above Expectation. Each state transition is an AND of (node, previous level, current level) that names the strategies it may fire: feedback, scenario adaptation or an assessment request. The pedagogical module decides which strategies to suggest (DKF wiki). So the micro-adaptive policy is data.
3. **An upstream design package seeds the assessment and is written back on save (New, tentative: P-147).** XTSP import from the Experience Design Tool fills in DKF tasks, teams, places and triggers (2022-1), and each save writes DKF changes back to the XTSP (2023-1). GIFT can't create an XTSP from scratch (Roberts & Goldberg 2024). The field mapping is undocumented.
4. **Instructive failure: the modules are joined by names, and the theory-shaped flow was loosened in use.** Course concepts must also appear in the DKF concept list for remediation to work (2020-1). xAPI activity IDs embed concept names (`…/its/course.concept/suppress+opfor+with+well-aimed+fire`), so a rename splits history (Claude's inference). One course left Rules "generally not used" and Practice unused (Rowe et al., c. 2018). Another was restructured into more courseflows with fewer concepts each, which "reduces the chances of a student essentially getting 'stuck'" in one courseflow (Sinatra et al. 2025). The fixed quadrant flow was loosened: Rule became optional and remediation was authored separately (R-141).

*If this disappeared,* we would lose a working example of content described by instructional role and chosen by a pedagogy policy kept apart from both content and learner model.

## 2. Snapshot

A government-funded framework (since about 2012) for authoring and running adaptive tutors, with a web Course Creator (GAT), GIFT Cloud and a downloadable build. It is used by Army training researchers and university ITS labs, and lately for team and simulator training.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Steps with expected answers | Partial | Conditions assess simulator behaviour or survey answers; no step model |
| Hints and feedback on steps | Partial | Strategy feedback that can escalate, triggered by concept transitions |
| Skills driving mastery or selection | Present | Concepts drive Recall scoring, content selection and learner state |
| Wrong-answer branches | Partial | Remediation routed by expectation level (Below → Rule, At → Example); no misconception records |
| Research-grade logs | Partial | Per-session logs, ERT CSV export, xAPI to an LRS (2018-1); not DataShop format |
| LMS delivery | Present | LTI provider (interim 2017-12-22); hosted Cloud |

Usually missing: objectives above skills partial (CaSS import 2021-1; multi-parent concepts 2025-1); CTA partial (XTSP); designer-friendly partial (web GAT); standard output missing (no SCORM); stable skill identity missing (names). Lens: authoring, data model, upstream design, data loop.

## 4. Facts

- **Maturity:** release 2025-1 (date not stated in the notes; images uploaded 09/12/2025, read as Sep 2025); roughly yearly since 2016 (the 2025-1 docs still link "2024-1" pages). Linux and Docker server installs since 2023-1.
- **Licence:** custom US Government EULA: copies "for your use", GIFT branding on derivatives, source after registration; no OSI licence; internal SVN.
- **Format:** XML validated by `course.xsd` and `dkf.xsd` (the DKF schema is "not yet complete", per the wiki); Cloud and desktop exchange courses by import and export.

## 5. Data model

```
Course  (<name>.course.xml; course.xsd; version auto-incremented on save) [documented]
  name (display), description, surveyContext key, exclude            [documented]
  concepts: flat list or hierarchy; many parents since 2025-1         [documented: RN 2025-1; Aleven 2019]
  transitions[] (course objects, ordered):                            [documented]
    Guidance | PresentSurvey (GIFT survey key | AutoTutor session + DKF)
    | LessonMaterial (inline list | files) | TrainingApplication (dkfRef,
      interop, finishedWhen) | AAR | AuthoredBranch (2020-1) | LocalVideo
    | AdaptiveCourseflow (the wiki's "Merrill's Branch Point"; the eMAP wiki uses both names for one object):
        concepts managed (selected from course concepts)            [from a paper: Goldberg 2015]
        quadrants Rule (optional since 2017-12) → Example → Recall → Practice,
        Remediation (separate; ICAP policy Default.icap.policy.xml, 2021-1) [documented]
ContentMetadata (one file per content file; MAT, now Course Creator)    [from a paper; element names unverified]
  concepts covered (by name: Claude's inference)
  quadrant / presentation role (inferred from PCAT description)
  attributes from LOM: interactivity type, difficulty, skill level, coverage
  (extensible via MetadataAttributeEnum.java)
Paradata (usage data per content; fields unknown)                       [documented as a term]
PedagogyConfiguration (PCAT → eMAP)                                    [from a paper: Goldberg 2015; Hoffman & Ragusa]
  quadrant × learner-attribute value → ideal metadata attributes
QuestionBank (survey context): question → concepts[], difficulty        [documented; paper]
DKF (<name>.dkf.xml; dkf.xsd)                                          [documented]
  assessment.tasks[task name, nodeId, start/endTriggers,
    concepts[concept name, nodeId, (concepts[] | conditions[condition
      conditionImpl=JavaClass, input, default assessment, scoring])]]
  actions.stateTransitions[ AND of (nodeId, prev level, current level) → strategy refs ]
  actions.strategies[name; InstructionalIntervention | ScenarioAdaptation
      | PerformanceAssessment request; handler class; stress/difficulty (2022-1)]
LearnerState                                                            [documented: eMAP wiki]
  per concept: Unknown | BelowExpectation | AtExpectation | AboveExpectation
  Cognitive Knowledge, Cognitive Skill: Novice | Journeyman | Expert
  affect (engagement, frustration, confusion, boredom; short/long/predicted); traits
xAPI statement: activity IRI built from names                           [documented]
  …/its/course.concept/<name>, …/its/<file>.course.xml, …/domain.session/<int>
  overrides void the original and reference it (revision)
```

- **Enables:** new content is picked up by policy with no path edits; micro-adaptation is declared, not coded.
- **Identity:** DKF task and concept nodes have "a unique node id" to identify the node "in the domain" (documented); whether that holds across DKFs is unstated. Concepts, courses (file name) and xAPI activities are keyed by name. A concept rename would orphan metadata tags, the course–DKF match and LRS history (Claude's inference). No learner-side course revision was found.
- **Prevents:** a typed objective layer. Concepts stand in; CaSS import (2021-1) is the nearest hook, with the mapping unverified. Rationale has no field. No language variants.

## 6. How it works

- **Authoring model:** a tree of course objects in the web Course Creator. Adaptive parts list concepts and take tagged content, concept-tagged question banks and thresholds. DKFs are built in a real-time assessment editor, with Java conditions for simulators. Desktop XML tools (CAT, DAT, MAT, PCAT) are still documented in 2025-1. A 2016 heuristic review found tagging lacked "a complete experience" (Ososky & Sottilare).
- **Upstream design:** XTSP only. Domain decomposition happens outside the tool (GIFTSym12), and one team kept its design map and revisions in PowerPoint (Rowe et al.).
- **Data loop:** xAPI to an LRS; ERT CSV for SPSS, never returned to authoring. Paradata feeds selection, the only computed loop. Design revision from data is manual (Sinatra et al. 2025).
- **AI:** ICAP remediation with a machine-learning policy (2021-1); external strategy providers; no generative authoring found.

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Change: edit ↔ rule | Selection as policy | Paths computed | No run-time preview of remediation prompts or content | Goldberg 2015; Rowe et al. |
| Structure | Imposed by theory (CDT) | Shared strategy vocabulary | Quadrants left empty | RN 2018-1; Rowe et al. |
| Design context | Concepts, by name | Low cost | No objectives or stable IDs | DKF, xAPI wikis |

## 8. Reversals and removals

| What changed | When (evidence) | Stated reason | Claude's read |
|---|---|---|---|
| New version of the Adaptive courseflow object (documented in the course-file wiki as Merrill's Branch Point with a "fixed" quadrant flow): Rule optional, remediation authored separately | Introduced in the interim release 2017-12-22; legacy objects auto-converted in the full release, July 2018 (RN 2018-1). RN 2018-1 doesn't use the name "Merrill's Branch Point"; the equivalence is from the eMAP wiki, and the 2024-1 course-file page still describes the fixed flow (stale docs) | None stated | Role tags survived; the theory's fixed order didn't |
| Published courses no longer locked copies; editable after unlocking | RN 2020-1 | None stated | Snapshot → live edit, with no learner-side revision found |
| Java Web Start and JDK 8 dropped (zip, OpenJDK 11) | RN 2022-1 | Removes code signing | Desktop-era deployment retired |

Checked: release notes 2018-1, 2020-1, 2021-1, 2022-1, 2023-1, 2025-1; no licence change found.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives unused | Concepts drive selection, scoring and xAPI; they are names, not objectives | eMAP, xAPI wikis |
| 4 | Handoff not standard | XTSP import with write-back | RN 2022-1, 2023-1 |

Nothing notable on: 1a–1g, 2, 3, 5–7, 9, 10.

## 10. Distribution and standing

Public mandate (Army-funded, free, with an annual users' symposium since 2013). Cloud on AWS for about eight years, "hundreds of simultaneous users for experiments" (Roberts & Goldberg 2024). No commercial ID-market adoption found.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-146, P-147 (tentative); extends P-46, P-81, P-70, P-09.
- **Pitfall:** modules kept apart without IDs just move the coupling into name strings.
- **Feature scope:** instructional-role tags on content that a policy can read · Later, designed for in v1.
- **ADR:** role tags and selection policies keyed to objective IDs · Armature.

## 13. Gaps

No hands-on use, no registration. Metadata and pedagogy-configuration schemas unseen (fields from papers; the quadrant field is inferred); course-concept elements and CaSS mapping unverified; learner-side revision unknown. Evidence is mostly project-authored. A downloaded build's `config/domain` folder would settle the schemas.

## 14. Sources

All accessed 2026-12-06.

- [GIFT Portal home](https://www.gifttutoring.org)
- [Release Notes 2025-1](https://gifttutoring.org/projects/gift/wiki/Release_Notes_2025-1)
- [Release Notes 2023-1](https://gifttutoring.org/projects/gift/wiki/Release_Notes_2023-1)
- [Release Notes 2022-1](https://gifttutoring.org/projects/gift/wiki/Release_Notes_2022-1)
- [Release Notes 2021-1](https://gifttutoring.org/projects/gift/wiki/Release_Notes_2021-1)
- [Release Notes 2020-1](https://gifttutoring.org/projects/gift/wiki/Release_Notes_2020-1)
- [Release Notes 2018-1](https://gifttutoring.org/projects/gift/wiki/Release_Notes_2018-1)
- [Wiki index](https://www.gifttutoring.org/projects/gift/wiki/index)
- [Documentation](https://www.gifttutoring.org/projects/gift/wiki/Documentation)
- [Documentation 2025-1](https://www.gifttutoring.org/projects/gift/wiki/Documentation_2025-1)
- [Domain Course File 2024-1](https://www.gifttutoring.org/projects/gift/wiki/Domain_Course_File_2024-1)
- [Domain Course File 2016-1](https://www.gifttutoring.org/projects/gift/wiki/Domain_Course_File_2016-1)
- [Domain Knowledge File 2024-1](https://www.gifttutoring.org/projects/gift/wiki/Domain_Knowledge_File_2024-1)
- [eMAP 2023-1](https://www.gifttutoring.org/projects/gift/wiki/Engine_For_Management_of_Adaptive_Pedagogy_(eMAP)_2023-1)
- [eMAP 2017-1](https://gifttutoring.org/projects/gift/wiki/Engine_For_Management_of_Adaptive_Pedagogy_(eMAP)_2017-1)
- [Authoring Guide (2025-1 content)](https://www.gifttutoring.org/projects/gift/wiki/Authoring_Guide_2024-1)
- [XML Authoring Tools](https://www.gifttutoring.org/projects/gift/wiki/XML_Authoring_Tools_2024-1)
- [xAPI Statements](https://www.gifttutoring.org/projects/gift/wiki/XAPI_Statements_2024-1)
- [Event Report Tool Instructions](https://www.gifttutoring.org/projects/gift/wiki/Event_Report_Tool_Instructions_2024-1)
- [Developer Guide](https://www.gifttutoring.org/projects/gift/wiki/Developer_Guide_2024-1)
- [GIFT SVN Repo](https://www.gifttutoring.org/projects/gift/wiki/GIFT_SVN_Repo)
- [GIFT EULA](https://gifttutoring.org/attachments/download/4897/gift_eula.html)
- [Goldberg & Hoffman 2015, Adaptive Course Flow and Sequencing through EMAP (AIED workshop)](https://ceur-ws.org/Vol-1432/gift_pap7.pdf)
- [Goldberg 2015, Augmenting Instructional Practice in GIFT Using EMAP (AC 2015)](https://link.springer.com/10.1007/978-3-319-20816-9_57)
- [GIFTSym2 proceedings (Hoffman & Ragusa; Sottilare)](https://gifttutoring.org/attachments/download/862/GIFTSym2_2nd%20Annual%20GIFT%20User%20Symposium%20Proceedings_Final_errata%20addressed.pdf)
- [Unwrapping GIFT (AIED 2013 workshop)](http://ceur-ws.org/Vol-1009/0702.pdf)
- [Design Recommendations for ITS, Vol. 4: Domain Modeling (2016)](https://apps.dtic.mil/sti/pdfs/AD1170874.pdf)
- [Ososky & Sottilare 2016, Heuristic Evaluation of the GIFT Authoring Tools (ARL-SR-0353)](https://apps.dtic.mil/sti/pdfs/AD1004929.pdf)
- [Ososky 2017, GIFT Cloud Quick-Start Guide (ARL-CR-0816)](https://apps.dtic.mil/sti/pdfs/AD1036211.pdf)
- [Sinatra et al. 2025, Examples and Lessons Learned Utilizing GIFT (AHFE)](https://openaccess-api.cms-conferences.org/articles/download/978-1-964867-56-4_4)
- [Aleven et al. c. 2019, One-way Student Model Sharing between GIFT and CTAT (GIFTSym7)](https://learninganalytics.upenn.edu/ryanbaker/GIFTSym7_paper_13.pdf)
- [Aleven et al. c. 2017, Integrating MOOCs and ITSs: edX, GIFT, and CTAT (GIFTSym5)](https://learninganalytics.upenn.edu/ryanbaker/GIFTSym5_paper_20.pdf)
- [Rowe et al. c. 2018, Adaptive Hypermedia-Based Course for Counterinsurgency Training in GIFT (GIFTSym6)](https://gifttutoring.org/attachments/download/2689/06_GIFTSym6_Instr%20Mgt_paper_24.pdf)
- [GIFTSym12 proceedings (Roberts & Goldberg 2024; Cambata et al.)](https://meteor.ame.asu.edu/airtable-media/publications/publications-pdfs/GIFTSym12Proceedings_Final.pdf)

Failed fetches: ADL Vol. 9 Competency-Based Scenario Design (robots unreachable); curl downloads of GIFT proceedings (proxy 403); no public code mirror found.
