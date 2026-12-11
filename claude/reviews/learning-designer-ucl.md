Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#dd1d86ee-1766

# Review: Learning Designer (UCL)

Learning Designer, UCL Knowledge Lab (team led by Diana Laurillard; the site's metadata names CoMD UK as web developer) · as of 2026-11-30 (originally reviewed 2026-11-21; backfilled to v2 2026-11-30 from the 2026-11-21 review) · reviewer: Claude · depth: Light · tool type: 4. Design and mapping · basis: desk research, project papers and a third-party importer's source code; hands-on no; Amos's notes no · 40 sources opened (23 new; 17 carried over, 7 of them re-opened) · evidence tier: A (primary docs and papers plus independent sources; practitioner talk is thin)

**Expected idea:** A free design tool built on Laurillard's Conversational Framework: each activity is tagged with a learning type, duration, group size and mode, and the tool charts the balance of learning types; a research-based design layer with a shared library of designs. · **Held?** yes · **Matches queue description?** yes

## 1. What's different here

- **The design is a small typed record that leaves the tool (Extends P-10).** By Sep 2019 designs exported as LDJ JSON: session properties and outcomes as text, then TLAs holding learning activities, each with a type key, minutes, group size, description and resource URLs (from code: a third-party Moodle importer). The idea that would be lost: pedagogy as a few typed fields per activity, so the mix is computed, not judged by eye.
- **Learning type mapped to a build component by an editable table (New, P-102).** The importer turns each learning type into a Moodle module kind (Read→URL, Discuss→forum, Collaborate→wiki, Practice→quiz, Investigate and Produce→assignment); an admin setting replaces the table (from code). UCL's ABC method has the same mapping on paper (ABC Moodle Tool Wheel; Moodle.com, Jan 2022). One-way: created modules get a timestamp as ID number, so a re-import duplicates them.
- **Instructive failure: the research model was cut to fit the web (R-86).** The 2011–2014 prototype (LDSE) worked at module, session and TLA level, planned an ontology relating outcomes, activities and assessment, estimated teacher time and recommended designs (project papers). The current tool is session-only, counts student time only and keeps outcomes as unlinked text. Stated reason: "too complex to run online" (BJET 2018).

## 2. Snapshot

A free web tool for planning one teaching session as typed activities, with charts of the learning-type mix and designed time. Used by teachers across sectors via UCL's FutureLearn course; research-funded.

## 3. Baseline check (type 4, Design and mapping)

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Objective or outcome list | Present | Flat text list, optional Bloom (1956) category |
| Coverage or orphan view | Missing | Charts cover activity mix and time, not outcomes |
| Export to documents or LMS push | Present | Word; LMS only via a third-party importer (2019) |

"Usually missing": framework mapping, design-to-content link, rationale and blocking checks all missing. **Payoff for the person entering the data:** partial; the teacher gets the chart and time total at once, with no separate buyer. Beyond baseline: computed mix and time (P-10); a public library under CC BY 4.0. No type-4 lens; depth went to the data model and the prototype cut.

## 4. Facts

- **Maturity:** footer "Version 4.02", © 2013–2026; the undated "new version was installed" banner is still up (2026-11-30). The app runs at learning-designer.ucl.ac.uk with UCL single sign-on beside open registration, in English and Greek (Greek by Birkbeck Knowledge Lab, 2017–2021). Privacy notice last updated 1 Nov 2020. Usage figures still stop in 2017 (BJET 2018).
- **Output and source:** Word (PHPWord is among the listed libraries); LDJ JSON in 2019, current status unverified; no SCORM or xAPI. The about page licenses only 14 third-party libraries; no licence or repository for the tool was found, so Moodle.com's "open source" label stays unsupported (Claude's read). Public designs are CC BY 4.0; users own their designs (privacy notice).

## 5. Data model

```
# Current web tool, v4.02. Fields: documented (LDer Guide 2020; site, Nov 2026).
# Export keys: from code (local_learningdesigner_import, v0.1.0 alpha, 7 Sep 2019).
Design {id = 64-character code in an unlisted URL (privacy notice); owner; space personal | public (CC BY 4.0);
        origin note when copied ("turn editing on"); topic; description; aims;
        outcomes[{details}] (optional Bloom 1956 category; no outcome ID read by the importer);
        groupSize; learningTime (designed total, computed)}
  └─ TLA, "activities"[] {title}  (order = position; no ID read)
       └─ learning activity, "slas"[] {type Read | Investigate | Discuss | Practice | Collaborate | Produce
             (UI labels: Acquisition, Inquiry, Discussion, Practice, Collaboration, Production),
             duration (minutes), groupSize, description, resources[{url}],
             teacher present, online, synchronous (documented; not read by the importer)}
Analysis (computed, not stored): time by learning type; individual / group / class; f2f / online; teacher present / absent
Word export: design plus a Notes field per panel for reviewers

# Research lineage, 2011–2014 (from papers and the PPC guide; not in the current tool)
LDSE: module → session → TLA; TLA = proportions of learning types + social mode (individual | social | same for all);
      "core concepts ontology" defining pairwise relations among outcomes, activities and assessment; IMS LD representation
PPC (2012): pattern {outcome, segments → TLAs}; "Save Abstraction" = generic pattern with topic slots; "Export to LDSE" as XML
CRAM: module datafile; TLA {type proportions, preparation and support hours per run, staff grade} over three runs
```

- **Identity:** only the design has a stable ID, an opaque URL code; TLAs and activities expose none, so they are positional (Claude's inference). A copy records its origin as a note, not a link.
- **Relations:** containment only; no activity points to an outcome (guide 2020), and an independent 2022 study participant asked to "include learning outcomes in the context of an activity".
- **Vocabulary:** stored type keys (Read, Investigate, Produce) differ from today's labels (Acquisition, Inquiry, Production); integrations key on the stored names, so the relabel was safe (Claude's inference).
- **Versioning and variants:** the 2018 paper says others' edits become "their own version, with versions tracked by the software"; no history view is documented. Variants: interface language only.
- **Where design context could attach:** an outcome reference list per learning activity is the missing hook; `type` is the hook for a swappable vocabulary.

## 6. How it works

- **Design context:** outcomes displayed; mix and time read by charts; alignment judged by human peer review outside the tool (BJET 2018).
- **QA, AI, collaboration:** no checks, no AI, no co-editing (unchanged since 2026-11-21).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copy with an origin note; no update path |
| Updating a delivered course | Third-party import only: one-way, duplicates on re-import |
| Localization and variants | UI in English and Greek; no design variants |
| Identity of items and records | Design: URL code; TLAs and activities positional |
| How AI writes reach content | No AI |
| How review or sign-off binds to content | Word export with Notes; nothing bound to a version |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed: session → TLA → typed activity | Charts work on every design | No module level since the relaunch | Guide 2020; JCAL 2013 |
| Vocabulary | One framework, fixed keys | Shared language with ABC workshops | Users want to edit it | Zalavra et al. 2022 |
| Scope | One job (session design) | Runs free at scale | LMS bridge left to others | BJET 2018; importer |

## 8. Reversals and removals

- **R-86 Research prototype cut to a session-level web tool.** LDSE (ESRC/EPSRC TEL; stand-alone and web versions by 2014) had module-level design, TLAs as learning-type proportions, a planned outcome–activity–assessment ontology, IMS LD representation, teacher-time costing and a recommender (JCAL 2013; RB90 2014; 2012 slides). The web tool relaunched in Nov 2018 keeps session design and student time only. Stated reason: "too complex to run online" (BJET 2018). Claude's read: what survived is what the chart needs; the links to outcomes and cost went. Whether the prototype ever showed users outcome links is unverified.
- **R-87 The LMS bridge never stabilised.** 2012: Moodle export as IMS Common Cartridge 1.1 labels (drawbacks stated: few activity types, buggy import, short labels), with a backup exporter left to the community via a planned API. Sep 2019: a third-party LDJ importer (alpha, 4 commits). Jun 2020: the guide reports "remaining technical difficulties" and advises copying from Word. Jan 2022: Moodle.com claims backup export. Nov 2026: the site lists Word only. Claude's read: an open export let someone else build the bridge, but nobody owned it.
- **Other:** the pattern collector's abstraction step (2012) and CRAM's cost model, both separate tools, weren't carried into the web tool.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 3 | SMEs can't see alignment | Mix visible; outcome links absent, and users asked for them | Zalavra et al. 2022 |
| 8 | Objectives unused | Outcomes are export text nothing reads | Importer code |
| 10 | Syllabus drifts | One-way Moodle scaffold, duplicates on re-import | Importer code |

Nothing notable on: 1a–1g, 2, 4, 5, 6, 7, 9.

## 10. Distribution and standing

Research network plus free tier, via UCL's MOOC and ABC LD workshops; still maintained (v4.02), no usage figures after 2017.

## 11. What users say

New, independent: in a small comparative study, teachers preferred Learning Designer's single-screen, structured format to WebCollage but wanted outcomes per activity, an editable taxonomy and an "other" type; one called its output "a narrative which is not helpful" (Zalavra et al., EAIT, online 19 Nov 2022).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** new P-102 (from Learning Designer backfill); extends P-10 (export fields, the cut), P-5 (blanket CC BY licence, no gate) and P-48 (pattern abstraction with topic slots, 2012); reversals R-86, R-87.
- **Pitfalls:** generated components that carry no ID back to the design; an export nobody owns on the receiving end; cutting outcome and cost links for simplicity.
- **Feature scope:** build scaffold from an editable map of activity type to component kind, each created item recording its design ID · Later · the "describe, then produce" path for typed attributes (from Learning Designer backfill).
- **ADR candidates:** none new; evidence for "Controlled vocabularies as swappable schemes" (stable keys under changed labels).
- **Open questions:** new: should activities carry teaching effort (preparation and support hours) beside learner time? (from Learning Designer backfill). New evidence for "What does it output?" (R-87) and the default-framework question (users asked to edit the taxonomy).

## 13. Gaps

- No hands-on use; LDJ is known only from the keys one 2019 importer reads, and whether v4.02 still exports it is unverified. An account and one export would settle the format, IDs and outcome linking.
- The importer's commits and issues weren't readable (GitHub API not enabled this session).
- learningdesigner.org's redirect, the banner's date and v4.02's changes are unknown; two UCL Discovery records failed.
- The LDSE ontology wasn't found; the JCAL 2013 text came through a mirror. Moodle backup export and "open source" remain unverified.

## 14. Sources

Accessed 2026-11-30 unless marked.
- [Learning Designer app home](https://learning-designer.ucl.ac.uk/) (banner, footer v4.02, links)
- [Learning Designer login page](https://learning-designer.ucl.ac.uk/home.php)
- [About Learning Designer](https://learning-designer.ucl.ac.uk/about.php)
- [Learning Designer privacy notice](https://learning-designer.ucl.ac.uk/privacy-policy.php)
- [Zalavra, Papanikolaou, Dimitriadis and Sgouropoulou, "Representing learning designs in a design support tool", EAIT 28 (2023), online 19 Nov 2022](https://link.springer.com/10.1007/s10639-022-11441-6) (also the [PDF](https://link.springer.com/content/pdf/10.1007/s10639-022-11441-6.pdf))
- [Laurillard et al. 2013, JCAL 29(1), LSE record](https://researchonline.lse.ac.uk/id/eprint/40053) and [full text via SciSpace](https://scispace.com/pdf/a-constructionist-learning-environment-for-teachers-to-model-3xac7inl94.pdf)
- [Learning Design Support Environment (EduTech Wiki)](https://edutechwiki.unige.ch/en/Learning_Design_Support_Environment)
- [Laurillard et al., "Representing and sharing learning designs", ALT-C 2011 (Kingston record)](https://eprints.kingston.ac.uk/id/eprint/33366)
- [Kennedy, Dimakopoulos and Laurillard, "Designing active learning in Moodle: a preview of the Learning Designer tool" (MoodleMoot slides, 2012)](https://www.slideshare.net/slideshow/designing-active-learning-in-moodle-a-preview-of-the-learning-designer-toolseileen-kennedy-d-n-dimakopoulos-diana-laurillard/34661863)
- [The Pedagogical Patterns Collector user guide (17 Sep 2012)](https://www.slideshare.net/slideshow/the-pedagogical-patterns-collector-user-guide/15313161)
- [Kennedy, Laurillard, Horan and Charlton, the Course Resource Appraisal Model (CRAM paper)](https://discovery-pp.ucl.ac.uk/id/eprint/1475686/3/Kennedy_1475686_CRAM%20paper%20for%20Distance%20Education.pdf)
- [Laurillard, HEPI blog (15 Feb 2021)](https://www.hepi.ac.uk/2021/02/15/how-can-we-support-teachers-to-handle-their-students-catch-up-and-new-distancing-rules/)
- [nadavkav/moodle-local_learningdesigner_import (GitHub)](https://github.com/nadavkav/moodle-local_learningdesigner_import), raw [import_ld.php](https://raw.githubusercontent.com/nadavkav/moodle-local_learningdesigner_import/master/import_ld.php), [locallib.php](https://raw.githubusercontent.com/nadavkav/moodle-local_learningdesigner_import/master/locallib.php), [lib.php](https://raw.githubusercontent.com/nadavkav/moodle-local_learningdesigner_import/master/lib.php), [version.php](https://raw.githubusercontent.com/nadavkav/moodle-local_learningdesigner_import/master/version.php), [README.md](https://raw.githubusercontent.com/nadavkav/moodle-local_learningdesigner_import/master/README.md)
- Opened, not relevant: [Tang et al., LAK 2026 workshop paper (HKU LDS)](https://ceur-ws.org/Vol-4268/GenAILA-short4.pdf); [Spanoudakis et al., CSEDU 2019](https://www.scitepress.org/PublishedPapers/2019/77150/77150.pdf); [Stylianakis et al., INTED 2026](https://library.iated.org/view/STYLIANAKIS2026COM)
- Carried over and re-opened 2026-11-30 (first accessed 2026-11-21): [Learning Designer (UCL)](https://www.ucl.ac.uk/learning-designer/); [Learning Designer guide (UCL)](https://www.ucl.ac.uk/learning-designer/guide/); [LDer Guide 2020](https://meitalconfold.iucc.ac.il/wp-content/uploads/2020/07/LDer-Guide-2020.pdf); [Laurillard et al. 2018, BJET](https://www.sun.ac.za/english/learning-teaching/ctl/Documents/Laurillard%20et%20al.%20%282018%29.pdf); [Research Briefing 90 (2014)](https://discovery-pp.ucl.ac.uk/id/eprint/10018745/1/RB90_Learning_Designer_App_Laurillard.pdf); [Moodle.com, ABC Learning Design (19 Jan 2022)](https://moodle.com/news/abc-learning-design); [Learning designer tool (EduTech Wiki)](https://edutechwiki.unige.ch/en/Learning_designer_tool)
- Carried over, accessed 2026-11-21 only: [Learning Designer help (UCL LTU)](https://blogs.ucl.ac.uk/ltu/projects/learning-designer-help); [THE Campus (2021)](https://www.timeshighereducation.com/campus/applying-conversational-framework-using-online-learning-design-tool); [ORO record](https://oro.open.ac.uk/73771); [BERA blog (2018)](https://www.bera.ac.uk/?p=14190); [IOE news (Nov 2018)](https://www.ucl.ac.uk/ioe/news/2018/nov/new-tool-help-teachers-digital-learning-designers); [Laurillard HKU keynote (2023)](https://www.cite.hku.hk/wp-content/uploads/2023/10/20231102keynote4.pdf); [Laurillard profile (UM)](<https://umevent.um.edu.my/upload/871-1/iucel/Prof-_Dr-_Diana_Laurillard_(1).pdf>); [ABC LD (EduTech Wiki)](https://edutechwiki.unige.ch/en/ABC_LD); [Online ABC (UCL)](https://blogs.ucl.ac.uk/abc-ld/home/online-abc); [UCL case study (2015)](https://www.ucl.ac.uk/teaching-learning/case-studies/2015/jun/using-learning-designer-enhance-module-or-programme)

Failed: learningdesigner.org and wwwapps-live.ucl.ac.uk (robots.txt unreachable); www.ucl.ac.uk/learning-designer/index.php, UCL Discovery 10199551 and 10222069 (client error or robots); comd.uk (robots); GitHub API for the importer repo (not enabled for this session); direct curl to UCL hosts (proxy 403).
