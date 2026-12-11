Snapshot as of 2026-12-05. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#71c72d20-107c

# Review: SimStudent / Apprentice Learner (AL_Core, AI2T)

SimStudent (CMU; Matsuda, Cohen, Koedinger) and the Apprentice Learner framework (MacLellan, Harpstead, Weitekamp; CMU, now also Georgia Tech's Teachable AI Lab) · as of 2026-12-05 · reviewer: Claude · Light · tool type: 11. Intelligent tutoring and adaptive tutor authoring · basis: desk research plus code (AL_Core and AL_Train cloned), hands-on no, Amos's notes no · 13 sources opened (11 pages plus 2 cloned repos) · evidence tier B (papers and code, all project-authored; no independent evaluation found)

**Expected idea:** Authoring by teaching an AI student instead of writing rules: the author demonstrates and gives correctness feedback, the simulated learner induces production rules, and the induced model becomes the tutor's expert model (extends P-47). · **Held?** yes, with two corrections: the model gives only correctness and bottom-out hints; and reaching a *complete* model was the hard part for a decade. · **Matches queue description?** yes

## 1. What's different here

1. **The author verifies an agent's proposals instead of declaring the generalization (Extends P-47).** CTAT widens a demonstration by declarations (groups, matchers). Here the agent proposes every action it thinks applies in a state, the author marks each ✓ or ✗, and demonstrates only when nothing correct is proposed. Each demonstration is explained as a composition of primitive functions over interface fields; the author picks among competing formulas (AI2T paper). The model then solves unseen problems. Costs (project says): in a one-author case study, SimStudent tutoring took 77 minutes for 20 algebra problems against 238 for demonstration (20 training plus 10 test problems), problem scores 0.80 vs 0.62 (Matsuda et al. 2015); keystroke-level estimates put AL at about 9 minutes against about 27 for CTAT example-tracing (modelled, MacLellan & Koedinger 2020).
2. **Self-assessed certainty per proposal tells the author when to stop (New: P-141).** AI2T shows a certainty from −100% to 100% on each proposed action, computed by STAND, a precondition learner that weighs every rule consistent with the feedback instead of picking one. All proposals at 100% suggests the agent is complete in similar states. In simulation, random forest and XGBoost confidence tracked held-out gains only about 50% of the time; STAND's was "considerably higher" (no single figure given). In Study 2, 4 of 10 users said they used certainty to stop and 3 of them reached 100% in both domains (AI2T). It answers the CHI 2020 failure: authors could not tell when they were done.
3. **Completeness as the acceptance measure, with a held-out check in code (Extends P-47).** "Model-tracing completeness" means accepting every intended correct action and no incorrect one (CHI 2020). AL_Core ships `gen_completeness_profile` (all correct actions per reachable state, as JSONL) and `eval_completeness` (the agent's action set scored against it) (from code). CHI 2020 users averaged 85% (median 92%), none at 100% when they stopped or at 45 minutes (CTAT users 20%); in AI2T Study 2, 8 of 10 reached 100% on multi-column addition and 5 of 10 on fractions (median 22 minutes each).
4. **Instructive failure: induced skills have no stable identity and no meaning to a designer.** A skill's ID is a random `SK_` string minted at induction and its label is optional (from code), so retraining mints new skills and nothing ties "the carry skill" across versions (Claude's inference from code). CHI 2020 users faced element IDs such as `div64`. AI2T calls mislabelled feedback the hardest mistake to find; two users ended near 40% on fractions after clear mistakes; removing a whole skill is future work.

*If this disappeared,* we would lose authoring an expert model by correcting an AI learner that says how sure it is.

## 2. Snapshot

A research line from SimStudent (a Java CTAT plug-in) to the Python Apprentice Learner (2016–) and AI2T (2024): authors teach a simulated learner whose induced rules become a tutor's expert model; the same agents act as simulated students. Users are CMU and Georgia Tech researchers.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Steps with expected answers | Present | Induced, not listed |
| Hints and feedback on steps | Partial | Bottom-out hints only; conceptual hints and messages "not a focus" (AI2T) |
| Step-level skills driving mastery | Partial | Induced skills; no mastery runtime in AL |
| Wrong-answer branches | Partial | Incorrect actions rejected; no buggy rules or misconception messages |
| Research-grade logs | Partial | Agents run against CTAT tutors; AL_Train reads DataShop AFM exports (from code) |
| LMS delivery | Missing | Research harness only |

Usually missing: stable skill identity still missing (1.4); objectives above skills absent. Lens: authoring model, data model, CTA, data loop.

## 4. Facts

- **Maturity:** AL_Core: 694 commits on main since 9 May 2016, MIT; peak 2019–2020, 7 commits in 2025; main last changed 26 Oct 2025; draft `game-agents` branch commits 13 Nov 2026. Last tag v0.4.3 (Feb 2020); 30+ branches. AL_Train: v0.5.7 (Jul 2020). Since 2024 one maintainer does most work (Weitekamp, 43 of 47 AL_Core commits).
- **Format:** agents behind a Django HTTP API (`act`, `train`, `explain_demo`, `get_skills`, `eval_completeness`), trained against CTAT HTML interfaces and BRDs.

## 5. Data model

```
Agent (Django record: uid, name, num_act/num_train/num_check)    [from code]
  config: where/when/which/how/process mechanism classes         [from code]
  skills{uid -> Skill}
Skill                                                            [from code]
  uid = "SK_" + 30 random chars (minted at induction)
  label?            (optional, author-supplied skill_label)
  action_type, how_part (composition of primitive functions)
  where: match pattern over interface elements (args, selection)
  when: precondition classifier (STAND in AI2T; DT/Trestle earlier; FOIL in SimStudent)
  which: utility / conflict resolution
  explanation_set   (alternative formulas consistent with demos)
State  uid = hash(working memory)                                [from code]
SkillApplication uid = hash(skill.uid, state.uid)                [from code]
  match, action (selection, action type, input), when_pred, reward,
  arg_foci (author-selected fields), how_help (formula hint)
Process (HTN): methods with ordered/unordered steps, optional and
  conditional steps, learned bottom-up from action sequences     [from a paper: AI2T]
Completeness profile (JSONL): {state, actions[] all correct}     [from code]
SimStudent rule: what (WME path) / when (feature predicates) /
  how (operator sequence); predicates and operators hand-coded
  in Java (16 and 28 for algebra)                                [from a paper: Matsuda 2015]
```

- **Enables:** generalization to new problems without templates; every proposal and verdict is a record, so completeness is measurable.
- **Prevents:** stable skill identity across retraining; readable KCs; attached objectives, rationale or hint text. The model is corrected only by more feedback.
- **Design-context hook:** `skill_label` on `train`, and `get_skills(states=…)`, documented "for identifying the knowledge components of a domain" (from code). Passing an objective or KC ID as the label is the nearest hook (Claude's inference).

## 6. How it works

- **Authoring model:** build the interface (CTAT HTML editor) → demonstrate, optionally selecting argument fields or typing the formula → ✓/✗ on all proposals → demonstrate gaps → repeat over 9–21 problems → stop on certainty or holdout.
- **Upstream design (CTA):** enters as interface layout (tables afford generalization over rows and columns, MacLellan & Koedinger 2020), the primitive function library and, in SimStudent, hand-coded Java predicates. No CTA artifact is stored.
- **QA:** completeness profile (code); induced behavior graph (AI2T).
- **Data loop:** the agents double as simulated students. Fractions data chose between two memory theories (EDM 2016); simulated A/B tests reproduced interleaving and item-design effects in DataShop datasets (MacLellan 2025). TutorGym (2025) wraps 223 CTAT, OATutor and Apprentice Tutor domains; none of four LLMs tested beat chance (50%) at labelling incorrect student actions, reported per platform group (project-authored preprint).
- **AI:** AI throughout; AI2T and the thesis avoid LLMs for expert models because they hallucinate.

Mechanisms, in one line: no reuse or localization; updates mean more training; random skill IDs, hashed state and application IDs; AI output reaches the tutor gated only by per-proposal ✓/✗ records.

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Inferred by the tool | 20–30 minutes per domain in two math domains | Only arithmetic-like domains tested; function library limits reach | AI2T |
| AI role | Proposes; author verifies everything | No hand-written rules | Mislabels propagate; hard to find | AI2T |
| Design context | Absent | — | Skills unnamed; hints elsewhere | code |

## 8. Reversals and removals

| What changed | When (evidence) | Stated reason | Claude's read |
|---|---|---|---|
| SimStudent (Java CTAT plug-in, domain-specific predicates and operators in Java) replaced by the Python Apprentice Learner with six domain-general operators | AL_Core first commit 9 May 2016; contrast stated in MacLellan & Koedinger 2020 | Prior SimStudent work relied on domain-specific prior knowledge; AL aims to be domain-general | Rule-writing cost moved to background knowledge, then to a shared function library |
| Single-hypothesis when-learning (FOIL; then decision trees) replaced by STAND, and HTN process learning added | CREAgent added 8 Jul 2022; first process learning 26 Jun 2023, process mechanisms 23 Mar 2024 (git); thesis Sep 2024 | Earlier learners pick one generalization and give no usable certainty; STAND is more data-efficient; process learning "considerably simplifies" ordering constraints | Making the learner able to say "I'm unsure" mattered more than accuracy |

Lineage note: CHI 2020 users gave feedback only on the first proposal; AI2T asks for feedback on all proposals and generates the behavior graph (unordered groups came from AI2T's own user testing). Georgia Tech's Apprentice Tutor Builder (arXiv 2024) learns HTN methods merged by anti-unification with author step labels; 13 of 14 participants built models that solved both tasks.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 8 | Objectives unused | Inverted: skills are induced and unnamed; no objective layer | code |
| 9 | Manual QA | Completeness profile scored automatically after training | code |

Nothing notable on: 1a–1g, 2–7, 10.

## 10. Distribution and standing

CMU HCII and Georgia Tech TAIL; no deployment outside studies found.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-141; extends P-47 (teach-by-verifying, completeness check) and P-49 (simulated learners as a second test of KC models and sequencing).
- **Pitfall:** induced objects with minted-per-training IDs cannot carry alignment or review state.
- **Feature scope:** per-proposal certainty on any AI-proposed item or rule, with "review least certain first" · Later, designed for in v1.
- **ADR:** induced or AI-proposed records keep a stable ID across regeneration, matched to their predecessor · Armature.

## 13. Gaps

No hands-on use; AI2T's UI seen only in papers; `ai2t` branch, agent persistence, SimStudent code not inspected; STAND paper not opened; all evaluations project-authored, n = 1–14; EDM 2016 read as abstract only.

## 14. Sources

All accessed 2026-12-05.

- [apprenticelearner/AL_Core (git clone; README, cre_agent.py, shared.py, views.py, models.py, game_agents.md on branch game-agents)](https://github.com/apprenticelearner/AL_Core)
- [apprenticelearner/AL_Train (git clone; tags, eval.js)](https://github.com/apprenticelearner/AL_Train)
- [Weitekamp, Harpstead & Koedinger, AI2T: Building Trustable AI Tutors by Interactively Teaching a Self-Aware Learning Agent (arXiv 2411.17924)](https://arxiv.org/pdf/2411.17924)
- [Building Educational Technology Quickly and Robustly with an Interactively Teachable AI (CMU thesis, KiltHub, 2024)](https://kilthub.cmu.edu/articles/thesis/Building_Educational_Technology_Quickly_and_Robustly_with_an_Interactively_Teachable_AI/27317301)
- [Matsuda, Cohen & Koedinger 2015, Teaching the Teacher: Tutoring SimStudent Leads to More Effective Cognitive Tutor Authoring (IJAIED)](https://link.springer.com/content/pdf/10.1007/s40593-014-0020-1.pdf)
- [MacLellan & Koedinger 2020, Domain-General Tutor Authoring with Apprentice Learner Models (IJAIED)](https://link.springer.com/article/10.1007/s40593-020-00214-2)
- [Weitekamp, Harpstead & Koedinger 2020, An Interaction Design for Machine Teaching to Develop AI Tutors (CHI; NSF PAR)](https://par.nsf.gov/servlets/purl/10174647)
- [Smith, Gupta & MacLellan, Apprentice Tutor Builder (arXiv 2404.07883)](https://ar5iv.labs.arxiv.org/html/2404.07883)
- [MacLellan et al. 2016, The Apprentice Learner Architecture: Closing the Loop between Learning Theory and Educational Data (EDM)](https://tail.cc.gatech.edu/publications/maclellan-edm-2016)
- [Weitekamp et al. 2019, Toward Near Zero-Parameter Prediction Using a Computational Model of Student Learning (EDM)](https://tail.cc.gatech.edu/publications/weitekamp-edm-2019)
- [MacLellan 2025, Model Human Learners: Computational Models to Guide Instructional Design (arXiv 2502.02456v4)](https://arxiv.org/html/2502.02456v4)
- [Weitekamp, Siddiqui & MacLellan 2025, TutorGym (arXiv 2505.01563v1)](https://arxiv.org/html/2505.01563v1)
- [HCII project page: SimStudent](https://www.hcii.cmu.edu/project/simstudent)

Failed fetches: git clone of apprenticelearner/apprentice (repo not public or absent).
