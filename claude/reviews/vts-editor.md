Snapshot as of 2026-12-05. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#3b856f04-9249

# Review: VTS Editor

VTS Editor (Virtual Training Suite, Serious Factory SAS; Suresnes, France) · as of 2026-12-05 · reviewer Claude · **Full** · tool type: **7. Branching and scenario authoring** (ID-market serious-game and role-play editor) · basis: desk research, hands-on no, Amos's notes no · about 55 URLs opened (11 docs pages returned navigation only) · **evidence tier: B** for the state mechanism (dated vendor blog posts plus docs navigation), **C** for the data model, release history and localization (docs bodies render client-side; see Gaps)

**Expected idea:** an ID-market branching editor with state (variables, flags, scores and conditions in a block graph), tested against type 7's "State: usually missing in ID-market tools". · **Held?** Yes for state, plus per-skill scores that branch; localization, versioning and file format couldn't be verified. · **Matches queue description?** Yes.

## 1. What's different here

1. **State shipped in an ID-market branching tool, built as a ladder.** Vendor says VTS has named Boolean flags (false until set) checked by Check Flags in AND or OR mode with success and failure exits; Score blocks for a global or a named skill score; Check Score (7.0, released 1 Oct 2024, to test a score "without using a variable"); and variables (text, numbers, lists, JSON) with Conditions, Switch, counters, random draws and a Web Request block (block posts, 20 May 2025). The rungs arrived in order: flags first, variables in 3.1 (community tip dated 12 Nov 2018), score checks in 7.0. Variables are sold as a tier: the INTEGRAL pack (2025 posts), now Education and Enterprise, not Freelance (G2 pricing, Nov 2026). VTS and CenarioVR (reviewed the same night) are the first ID-market branching tools in the set with state; VTS's is earlier (by Nov 2018 vs Apr 2019) and fuller. **Extends P-09 and P-45.** The recipes sit *below* general variables in one graph, and the vendor sells the boundary as a tier.
2. **A runtime LLM call as a graph block whose answer lands in scenario variables.** Vendor says the AI Request block sends a prompt (which can carry variables such as the learner's input, score, key answers and targeted skills) through an API call to a model the author picks (gpt-4o-mini by default in one post), with an API key, max tokens and timeout; the reply goes to `_aiResponse` or to declared variables (example JSON `{"feedback", "note", "route", "hint_1"}`) that Switch, Flags or Score then read. A second exit fires on error or timeout; options cover waiting for the result and conversation memory (none, same scene, or a shared custom ID) (posts 6368 and 6462, 20 May 2025; docs navigation; 7.0 post, 12 Sep 2024: "send a web query to OpenAI"). **New (P-135).** No card covers AI output written into typed authored state that deterministic graph logic then routes on; the AI judges, the author's graph decides.
3. **Per-skill scores that the graph branches on.** Competencies are enabled per project and fed by Score blocks and scored interactions; Check Score compares the global or one skill's score to a threshold (post, May 2025). BranchTrack's dimensions can't be branched on; VTS's can. **Extends P-94.** Skills are names linked to nothing, and the vendor's guidance builds the competency framework in workshops outside the tool (skills post, 28 Oct 2026). That post models skills as numeric variables changed by Modify Variable, not the scores page, so the two vendor descriptions differ.
4. **Functions: a block group made into a callable sub-graph, edited once for every call.** Shift+F turns a group into a function with inputs and outputs; a Function Call block binds inputs and maps exits; "modify the logic once in the Function: the whole project updates"; it runs in the calling scene, so a line for an absent character is skipped; recursion is allowed (vendor post, 19 Jun 2025). Cross-project "graph excerpts" exist by name only. **Extends P-76** (edits reach every call, within one project).

**Unresolved: what state leaves the package.** One vendor post lists SCORM reporting as "completion, success, global score", with competency views in VTS Perform (May 2025); a later one says custom variables "export via SCORM directly to learning management platforms" (Oct 2026). Which SCORM fields carry them, and whether a non-vendor LMS can read per-skill scores, is undocumented.

*If VTS Editor disappeared:* we would lose the only shipped ID-market editor in the set where flags, per-skill scores, variables and an LLM call share one block graph.

## 2. Snapshot

A Windows and Mac desktop editor (Unity-based, per an undated product sheet) for 3D-character role plays and gamified modules, published to SCORM, web, the VTS Player apps and VR, with VTS Perform as the vendor's LMS. Buyers are mostly French corporate L&D teams; it sits between Storyline and BranchTrack.

## 3. Baseline check

Type 7 (provisional; BranchTrack and Twine reviewed, four adjacent game-narrative tools scored). No review lens exists.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Scene graph editor | Present | Blocks in scenes; groups, notes, "to do" marks, AI block generation |
| Choices with feedback | Present | Sentence choice plus about 15 interaction blocks |
| Consequence scoring | Present | Global plus per-skill, readable by Check Score |
| Embedding plus SCORM | Partial | SCORM 1.2/2004, web, Player, VR; no embed contract into other tools found; xAPI not documented |
| *Usually missing:* State | **Found shipped** | Flags, variables (lists, JSON), conditions, switch, counters, web requests |
| *Usually missing:* Objectives behind score dimensions | Missing | Skills are named scores; no objective records |

**Beyond the baseline:** functions (P-76); runtime AI Request into variables (P-135); a Language condition block with per-language exits and an "Other" fallback (P-08); preview showing live flag state, where each flag is set and simulated states (P-03).

## 4. Facts

- **Maturity:** company founded 2007 (Craft); availability of VTS Editor announced 27 Apr 2016 (myRHline); 7.0 on 1 Oct 2024, 7.2.1 on 30 Jun 2026 (release-note index).
- **Adoption signals:** 150+ clients (2019 brochure); Fosway 9-Grid 2025 "Potential Leader" (vendor says); Capterra 4.7 from 15 reviews, mostly Dec 2022.
- **Pricing (as of Nov 2026, conflicting):** G2's pricing page lists Freelance $119, Education $129, Enterprise $178 per user per month on a yearly licence, with variables and conditions, automatic translation and the theme configurator only from Education, and a "design mistake wizard" listed for Freelance and Enterprise (Education's list is truncated); G2's reviews page lists $99 / $69 / $149; Capterra and GetApp say from €99 or £99.
- **Output standards:** SCORM 1.2 and 2004, web, VTS Player (Windows, Mac, iOS, Android), VR headsets, VTS Perform. xAPI is claimed only as content that "generates rich xAPI data" (blog, May 2026), with no export documented.
- **Source format:** closed. Projects live in a local "VTS library" with a backup page; the vendor lists "VTS format" as an export (comparison post, May 2026); no schema, API or graph export found, and G2's FAQ says there is no open API.

## 5. Data model

No schema, export file or API is public; article bodies of the docs were unreadable. The model below combines the docs navigation (page and block names) with vendor blog posts that paraphrase it.

```
Project {languages[], theme, casting (characters + voice kits per language),    [docs nav; Language-condition post]
         media library, texts manager, scores page {global, skills[] enabled},  [docs nav; Check Score post]
         badges[], variables[] {name, type: text|number|list|JSON|media},      [Flag, Check Flags posts]
         flags (Boolean, named, false until set)}                               [Check Flags post]
  Experience → Scenario* ("several scenarios per Experience")                   [docs nav title only]
    Graph → Scene block {scenery, characters} → Block*                           [docs nav]
       Block kinds: information | interaction | technical (Flag, Check Flags, Score,
         Check Score, Reset score, Variables, Conditions, Switch(1..N, last = default),
         Counter, Random, Sequence, Web Request, AI Request (+ response-format variables),
         Language condition (exit per language + "Other"), Teleport/Destination,
         Return/Checkpoint, Function Call, Reset, Recap, Progress, Badge)        [docs nav; block posts]
       Link: block exit → block (exits are success | failure | per-option)       [block posts]
    Group → Function {inputs, outputs}; Function Call {bound inputs, mapped exits} [Function Call post]
  Resource library: graph excerpts (cross-project)                              [docs nav; mechanism unverified]
Published: SCORM {completion, success, global score; custom variables per Oct 2026 post}; Perform {skills, paths, response times} [vendor posts; fields undocumented]
```

- **Relations and identity:** exits to blocks are the only typed links; skills, flags and variables are referenced by name (the vendor advises a naming glossary, implying no rename-and-update; inferred); no block or choice IDs are documented for reported data.
- **Versioning:** none documented; a reseller listing claims "version control" without detail.
- **Variants:** languages, texts and per-language voice kits in one project; structural differences go through the Language condition block and per-language media variables, and translation is export, translate, reintegrate (post, 1 Jul 2025). Stale-translation handling unverified.
- **Where design context could attach:** the project's skill list is the nearest hook. Skills are already read by Check Score and reported in Perform, so an objective reference on each skill would reach branching and reporting without new structure (Claude's inference).

## 6. How it works

- **Design context:** the AI generator turns a brief into dialogues, characters and "evaluation criteria" (vendor says, May 2026); nothing found stores the brief or links criteria to skills.
- **Review:** VTS Reviewer plays a project without an account or block editing (6.0, Sep 2021); no comment binding documented.
- **QA:** preview (F5), the running block (F7), live variable state, variable usage, simulated states; "improvement suggestions" and a "design mistake wizard" exist by name only.
- **AI:** authoring AI writes blocks straight into the graph; runtime AI writes into variables the graph reads, with guardrails left as design advice (declared format, length cap, fallback exit).

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| State: recipes ↔ general logic | Both in one graph: flags and score checks below variables | Novices start with Boolean gates; experts keep going | Two vocabularies for the same job; reviewers call flags and variables "somewhat confusing" | Check Flags post; Capterra, 15 Dec 2022 |
| Change: one-off ↔ rule | Functions as project-wide rules | Fix once, every call changes | Context-dependent behaviour (missing characters silently skipped) | Function Call post |
| AI role | Runtime judge feeding authored branches | AI output constrained to declared fields | Model call per learner, no recorded model or prompt version; error path is author-built | AI Request posts |
| Delivery | Own LMS for rich data, SCORM for the rest | Skills, paths and latency in Perform | Unclear what other LMSs see | Check Score post; skills post |

## 8. Reversals and removals

Checked: the release-note index (VTS 2 to 7.2.1; bodies unreadable), release blog posts for 4.0, 6.0, 6.6, 7.0 and 7.0.3, training programmes (2022, 2025) and the docs navigation (which lists a "Transition to version 7" page and an "Obsolete synthetic voices" page).

| What changed | When | Stated reason | Claude's read |
|---|---|---|---|
| **R-132:** 95 older synthetic voices marked obsolete; projects using them still play, but no new lines can be generated with them | 7.0.3 release post, 28 Feb 2025 | None stated | Generated media depends on a generator the vendor can retire; existing audio survives as a baked asset, but any text edit needs a new voice, so an edit becomes a re-cast (problem 7) |

Lineage notes (not reversals): variables added in 3.1 (by Nov 2018) above flags; Check Score in 7.0 (2024) as a recipe above general variables; AI Request described as OpenAI-only (Sep 2024), provider-selectable by May 2025; packs (2022–2025) became Freelance / Education / Enterprise tiers.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | None documented | Docs navigation; blogs |
| 1f | Lock-in | Closed project format, no API; rich reporting in VTS Perform | G2 FAQ; vendor posts |
| 1g | Cost | State is gated above the entry tier | G2 pricing |
| 8 | Objectives unused | Skills are named scores that branching and Perform read, but no objective records | Check Score post |
| 9 | QA is manual | Live variable state, flag usage and simulated states in preview; checks by name only | Check Flags post |

Nothing notable on: 1b–1e, 2–7, 10.

## 10. Distribution and standing

- **Channel:** suite bundle (Editor, Player, Perform) plus training and a production studio; mostly French-speaking buyers. Independent reviews are few and old (Capterra, Dec 2022).

## 11. What users say

- Praise: branching debriefs driven by variables, and adapting training to each learner's weak points (Capterra, Dec 2022); easy to start, many tutorials (2019).
- Complaints: flags and variables "somewhat confusing"; no preview beside the graph; design is time-consuming with many functions; drag-and-drop too minimal (Capterra, Dec 2022). Value for money is the lowest sub-score (4.1).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-135 (new). Extends P-09, P-45, P-76, P-94, P-08, P-03; confirms P-50 (voice obsolescence). R-132.
- **Pitfalls:** two state vocabularies with no migration; skills as free names; media tied to a retirable generator.
- **Feature scope:** skills as records bound to objectives, read by branching and carried into reported data · Later, designed for in v1. Runtime AI step with a declared schema mapped to typed variables, an error exit and a recorded model and prompt version · Later. Parameterized sub-scenarios linked across courses with pins (P-76, P-84) · Later, designed for in v1.
- **ADR candidates:** runtime AI call record (model, prompt revision, schema, data policy) · Armature. Which variables and skill scores leave the package in learner records · tool.
- **Open questions:** new evidence for *Build branching scenarios natively, or reach them through integration?*: VTS keeps its state in a closed format with no embed contract found, so a bridge has only SCORM to read.

## 13. Gaps

- docs.seriousfactory.com loads article bodies by script, so every docs and release-note page returned navigation only and **the VTS 7.1–7.2 changes are unknown**; vendor blog posts were used instead. Other unverified items are listed in proposals.md.
- No hands-on access, export file or SCORM package; those two files would settle the data model and reporting questions.

## 14. Sources

All accessed 2026-12-05.
- [VTS documentation: Variables (nav only)](https://docs.seriousfactory.com/documentation/vts/variables)
- [VTS documentation: Features (nav only)](https://docs.seriousfactory.com/documentation/vts/vts_features)
- [VTS documentation: Variables, English (nav only)](https://docs.seriousfactory.com/documentation/vts/variables?lang=en)
- [VTS 6.6-and-below docs: Flag (nav only)](https://docs.seriousfactory.com/documentation/vts_5/block_flag?lang=en)
- [VTS 6.6-and-below docs: Check flags (nav only)](https://docs.seriousfactory.com/documentation/vts_5/block_checkflags?lang=en)
- [VTS docs: Multiple scenarios per Experience (nav only)](https://docs.seriousfactory.com/documentation/vts/multiple_scenarios)
- [VTS docs: Virtual reality (full navigation list)](https://docs.seriousfactory.com/documentation/vts_5/virtual_reality?lang=en)
- [Release notes: latest release index](https://docs.seriousfactory.com/documentation/vts_release_note/latest_release?lang=en)
- [Release notes: 7.2 (nav only)](https://docs.seriousfactory.com/documentation/vts_release_note/v7.2)
- [Serious Factory homepage](https://seriousfactory.com)
- [VTS Perform features](https://seriousfactory.com/en/vts-perform-features)
- [Numeric Keypad block post (May 2025)](https://seriousfactory.com/blog/wp-json/wp/v2/posts/6335)
- [Why a new version of VTS (4.0)](https://seriousfactory.com/blog/?p=1443)
- [How to track multiple skills in VTS Editor (Oct 2026)](https://seriousfactory.com/blog/en/how-to-track-multiple-skills-in-vts-editor/)
- [VTS Editor 7.0: what's new (Oct 2024)](https://seriousfactory.com/blog/fr/vts-editor-version-7-0-decouvrez-les-nouveautes/)
- [VTS Editor 6.6 (May 2024)](https://seriousfactory.com/blog/en/vts-editor-discover-the-new-of-vts-editor/)
- [VTS Editor 7.0.3 (Feb 2025)](https://seriousfactory.com/blog/en/vts-editor-7-0-3-is-here-discover-the-latest-improvements/)
- [VTS Editor 6.0 (Sep 2021)](https://seriousfactory.com/blog/en/vts-editor-6-0-design-experience-educational-innovation/)
- [Function Call block post](https://seriousfactory.com/blog/fr/boostez-vos-modules-e-learning-avec-le-bloc-appel-de-fonction-de-vts-editor/)
- [Flag block post (May 2025)](https://seriousfactory.com/blog/fr/bloc-flag-dans-vts-editor-scenarios-adaptatifs-pour-mieux-former/)
- [Language condition block post](https://seriousfactory.com/blog/fr/adapter-lapprentissage-avec-le-bloc-condition-sur-langue-de-vts-editor/)
- [Check Score block post (May 2025)](https://seriousfactory.com/blog/wp-json/wp/v2/posts/6558)
- [Flag block post, English (May 2025)](https://seriousfactory.com/blog/wp-json/wp/v2/posts/6576)
- [Switch block post (May 2025)](https://seriousfactory.com/blog/wp-json/wp/v2/posts/6500)
- [Check Flags block post (May 2025)](https://seriousfactory.com/blog/wp-json/wp/v2/posts/6586)
- [AI Request block post (May 2025)](https://seriousfactory.com/blog/wp-json/wp/v2/posts/6462)
- [AI Query block post (May 2025)](https://seriousfactory.com/blog/wp-json/wp/v2/posts/6368)
- [Branching errors in VTS Editor (Apr 2026)](https://seriousfactory.com/blog/en/branching-errors-in-vts-editor-how-to-fix-them-quickly/)
- [Industrialize production with VTS Editor](https://seriousfactory.com/blog/en/industrialize-digital-learning-production-with-vts-editor-strategy-for-massive-deployment/)
- [LMS: SCORM, xAPI, HTML5 (May 2026)](https://seriousfactory.com/blog/en/lms-scorm-xapi-html5-whats-the-strategic-choice-for-your-training/)
- [VTS Editor vs Articulate and others (May 2026)](https://seriousfactory.com/blog/en/vts-editor-vs-articulate-adobe-captivate-ispring-genially-powtoon-easygenerator-which-e-learning-authoring-tool-should-you-choose/)
- [VTS Reviewer post (Sep 2021)](https://seriousfactory.com/blog/?p=1499)
- [AI webinar replay](https://seriousfactory.com/blog/fr/replay-du-webinaire-utiliser-lia-dans-vts-editor/)
- [Branching scenarios: avoid a monster (Nov 2026)](https://seriousfactory.com/blog/en/branching-e-learning-scenarios-how-to-avoid-building-an-unmanageable-monster/)
- [Detecting hesitations (Oct 2026)](https://seriousfactory.com/blog/en/how-to-detect-hesitations-in-training-to-measure-actual-skills/)
- [Testing a candidate under pressure (Sep 2026)](https://seriousfactory.com/blog/fr/comment-tester-un-candidat-sous-pression-avec-un-serious-game/)
- [A decade of digital learning (May 2026)](https://seriousfactory.com/blog/en/a-decade-of-digital-learning-vts-editor-anchoring-skills-for-impact/)
- Blog search API listings: [VTS Editor](https://seriousfactory.com/blog/wp-json/wp/v2/search?search=VTS%20Editor&per_page=100), [SCORM](https://seriousfactory.com/blog/wp-json/wp/v2/search?search=SCORM&per_page=100), [traduction](https://seriousfactory.com/blog/wp-json/wp/v2/search?search=traduction&per_page=100)
- [Community tip: variables part 1 (12 Nov 2018)](https://community.seriousfactory.com/tutoriels/tips-block-zones-clickable/?lang=en) and [part 2](https://community.seriousfactory.com/tutoriels/tips-variables-scenarization-part-2/?lang=en)
- [Training programme: Introduction to variables (2022)](https://seriousfactory.com/uploads/pdf/Programme-de-formation-VTS-Editor-Niveau-Avance-Introduction-aux-Variables-Intra-FOAD-2022-Q.pdf)
- [Training programme: Beginner (2025)](https://seriousfactory.com/uploads/pdf/Programme-de-formation-VTS-Editor-Niveau-Debutant-Prise-en-main-Gamification-et-Methodologies-Intra-FOAD-2025-Q.pdf)
- [Template notice SF01 BTP (2019)](https://share.seriousfactory.com/templates/notices/Notice_TemplateSF01_BTP.pdf)
- [G2 pricing](https://www.g2.com/products/vts-editor/pricing) and [G2 reviews](https://g2.com/products/vts-editor/reviews)
- [GetApp UK](https://www.getapp.co.uk/software/2062743/vts-editor); [Capterra FR](https://www.capterra.fr/software/155094/vts-editor); [eLearning Industry pricing](https://elearningindustry.com/directory/elearning-software/vts-editor/pricing)
- [SoftwareOne listing](https://platform.softwareone.com/product/vts-editor/PCP-5358-5560)
- [myRHline: VTS Editor availability (27 Apr 2016)](https://myrhline.com/type-article/serious-factory-annonce-la-disponibilite-de-son-logiciel-auteur-vts-editor)
- [Craft: Serious Factory](https://craft.co/serious-factory)
- [Serious Factory brochure (2019)](https://annuaire.myrhline.com/wp-content/uploads/2019/06/Plaquette_Serious_Factory-fr.pdf)
- [VTS product sheet (e-learning Letter, undated)](https://www.e-learning-letter.com/upload/157ffae3f4f4fb9fiche_produit_vts.pdf)
- [Tunisian medical students' serious-game design study (2021)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8796679/) and [EMERGO usability study (2017; no VTS)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5646474)

Failed: every docs.seriousfactory.com article body (client-side rendering; shell proxy 403); docs `variables.json` and `wp-json` guesses (returned the docs home); r.jina.ai proxy (invalid URL); community.seriousfactory.com home (robots unreachable); 24presse VTS 6.0 release (client error).
