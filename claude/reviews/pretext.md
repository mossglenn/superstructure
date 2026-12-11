Snapshot as of 2026-12-10. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#6ba65f94-8c83

# Review: PreTeXt

PreTeXt, open source, led by Robert A. Beezer (University of Puget Sound, emeritus); Runestone Academy (nonprofit) hosts the interactive side · as of 2026-12-10 · reviewer Claude · Depth: Full · Tool type: 2. Structured single-source and content management · Basis: desk research plus source code (core `eaf844f`, 9 Dec 2026; CLI 2.59.0; Runestone DB models); hands-on no; Amos's notes no · Sources opened: 34 (22 code/doc, 12 web) · **Evidence tier: A** (schema, code, Guide, changelogs, a peer-reviewed paper, forum and adoption data)

**Expected idea:** XML single source with publication settings kept apart from authoring, and accessibility-first output · **Held?** yes, and stronger than expected: the split is a written rule with worked tests, and about a dozen switches have moved across it since 2019, each with a dated notice · **Matches queue description?** yes

## 1. What's different here

*If PreTeXt disappeared, which idea would be lost?* A **written, testable rule for which decisions belong to the author and which to the publisher**, enforced by two separate files and kept honest by a dated record of switches that moved.

- **The author/publisher dividing line, written as three ordered principles.** The developer Guide ("Choosing a Home for Configuration") says each new switch goes in `docinfo` (the author's source) or the publication file, and "this is not a matter of taste": mistakes cost "a deprecation, a period of honoring both, and churn in every project." (1) `docinfo` decides *what* letters appear, the publication file *how*. (2) A publisher may select or suppress *whole units the author provided* (hint, answer, solution) and control *generated apparatus* (numbers, running heads), but never alter authored words "nor words that must agree grammatically with them." (3) A document-wide default for an authored attribute stays with the source. Worked edge case: cross-reference text style is authorial, since a publisher switch could produce "Section Section 5.4" in proofread prose (`coding.xml` at `eaf844f`; the section predates the clone window). The root AGENTS.md tells coding agents to place switches by these principles. **New** (closest: P-07, P-08, P-78).
- **Two identifiers with separate duties, plus an edition in the learner-record key.** `@xml:id` is an internal cross-reference target; `@label` is the durable name for page files, images and Runestone rows. With neither, the ID is built from ancestor plus position and "can change as you edit" (Guide). Runestone builds print `PTX:ERROR` for a component, chapter or subchapter with neither attribute and a fallback notice when only `@xml:id` exists; the build continues (from code; divisions added Oct 2026, though the CLI 2.56.0 changelog says "warn"). The key is `document-id_edition_label`, so declaring a new edition lets authors rename labels and get new rows "while preserving the old." **Extends P-119** (required before hosting, but author-typed, not minted) and **P-42** (author-declared edition in the key).
- **A dated deprecation registry with an in-memory repair pass.** 132 dated deprecation calls in `pretext-common.xsl` (2015–2026) plus 5 older ones moved to validation-plus. Each prints `PTX:DEPRECATE: (date) message (N times)` with locations; a "repair" stage rewrites deprecated markup to canonical form before conversion, so every output sees one tree and the authored file is never rewritten. Publishers can limit notices to the last four years. No schema version number: the date on each notice does that job (from code). **Extends P-142** (a third form beside H5P's chained upgrades and HAX's tolerant readers) and **P-50**.
- **Accessible renditions as ordinary conversions.** Braille (Nemeth via MathJax and Speech Rule Engine, literary text via liblouis), tactile diagrams, screen-reader math, and an experimental FOP PDF path the project says passes veraPDF's PDF/UA-1 check. A certified transcriber and a blind mathematician evaluated the braille of two large textbooks (Austin, Beezer, Sorge et al., ICCHP 2024, LNCS 14750). **Extends P-129**: another build target, not a learner-switchable mode, so the cost moves to authoring guidance.
- **Most instructive failure: layers keyed by ID, with no staleness check.** Private solutions sit in a separate file keyed by exercise `xml:id`; the Guide's only guard is "leaving a comment inside the exercise" in case the statement changes. Runestone answer rows carry no content revision, so answers likely stay attached across edits under one label (Claude's inference from the schema). Objectives and outcomes are display lists nothing links to or reads. **Confirms P-38's limits**; new evidence for the one-validity-mechanism question.

## 2. Snapshot

PreTeXt is an XML vocabulary (RELAX NG schema) and XSLT/Python toolchain that turns one source into HTML, PDF via LaTeX, EPUB, braille, Reveal.js/Beamer slides, Jupyter and SCORM. It is used mainly for open STEM textbooks (Active Calculus, AATA, ORCCA, CLP), increasingly for course materials, and as the authoring format behind most new Runestone Academy books.

## 3. Baseline check

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Reuse by reference with "where used" | partial | `xi:include`; knowls transclude blocks; no cross-project reuse or where-used |
| Several outputs from one source | present | 10+ formats, incl. braille and SCORM per division (2.58.0, experimental) |
| Variants resolved at publish | present | `@component` plus `version/@include`; exercise-component visibility |
| Style separate from content | present | Enforced: authors can't set presentation |
| Glossary terms as referenced records | partial | `<gi>` items; inline `<term>` not linked to them |
| Lifecycle/review states; per-item history | missing | git only; feedback URL or Hypothesis |
| Translation via XLIFF/derived layers | missing | 210 generated strings × 18 locales; authored text untranslatable |

Beyond the baseline: §1 items, plus WeBWorK, STACK, DoenetML and Runestone interactives. Usually missing, found: none fully. **Term values bound to presentation**: partial (`<custom>` values hold markup and are chosen per build, but have no locale variants and, per the Guide, don't handle capitalization or irregular plurals). **Approachable onboarding**: PreTeXt.Plus browser editor. No type lens.

## 4. Facts

- **Maturity:** begun 2013 as MathBook XML, renamed 2019; CLI on PyPI with 276 releases, latest 2.59.0 (9 Dec 2026). Funding: NSF (named in talks), AIM, NFB American Action Fund.
- **Adoption:** about 35 books in 2018 (Balisage); 140+ catalog entries in 2026, almost all mathematics. Runestone lists 107 books, including CSAwesome2 (46,838 students, 3,021 courses), and says "over 75,000 students worldwide each semester."
- **AI in the toolchain:** 482 of 727 non-merge commits (30 Jul–9 Dec 2026) carry a Claude co-author trailer; root AGENTS.md authored 5 Sep 2026.
- **Pricing:** free (GPL). **Output standards:** HTML5 with ARIA, EPUB 3, BRF braille, SCORM, LTI via Runestone; no xAPI or QTI. **Source format:** plain XML in git; RELAX NG and XSD; fully open.

## 5. Data model

```
project.ptx  (ptx-version="2")                                   [from code: CLI templates]
  target{name, format, source, publication, platform=web|runestone,
         compression=zip|scorm, divisions="worksheet|<xml:id>…", xsl}
publication.ptx                                                  [documented: publication-schema.rnc]
  common{chunking@level, tableofcontents@level,
         exercise-{inline|divisional|worksheet|reading|project}@{statement,hint,answer,solution}=yes|no}
  source{@customizations=file, @private-solutions=file, version@include="compA compB"}
  numbering{divisions@level, blocks@level, figures@distinct, exercises@distinct, equations, footnotes}
  html{css@theme|palette|colors, knowl@{theorem…objectives,outcomes}, platform@host,
       webwork@{inline…}=dynamic|static, feedback@href, annotation@platform, visibility}
  latex{…} epub{…} braille{page@width,height} revealjs{…} webwork{server…} stack{server}
source  main.ptx + xi:include                                    [documented: pretext.rnc]
  pretext@xml:lang
    docinfo{document-id@edition, macros, rename, defaults{xrefs, images@width},
            directories@{external,data}}
    book|article|slideshow → part? → chapter → section → subsection…
      + specialized divisions: exercises, reading-questions, worksheet, handout, glossary
      every division/block: @xml:id (ref target)  @label (durable name)  @component (variant)
      objectives? / outcomes?  = {title?, intro?, list(li), conclusion?}   ← display only
      exercise{statement, hint*, answer*, solution*, task*} | webwork | stack | cardsort | parsons…
      inline: term, xref@ref|@provisional, custom@ref, idx, fn, notation{usage, description}
customizations file   pi:customizations{custom@name → markup}    [documented]
private solutions     pi:privatesolutions{… keyed to exercise xml:id}   [documented]
localizations         xsl/localizations/<locale>.xml: 210 string-ids × 18   [from code]
build pipeline        original → versions/custom → ID stamp → assembly → exercise kinds →
                      representations → repair (deprecated → canonical) → enrichment →
                      labels (xml:id promoted to label) → final ID stamp → conversion   [from code]
Runestone DB          questions{name = document-id_edition_label, base_course, chapter,
                      subchapter, htmlsrc, topic, difficulty, pct_on_first} unique(name, base_course)
                      *_answers{div_id, sid, course_name, timestamp}  — no content revision   [from code: rs models.py]
```

- **Typed vs positional:** cross-references are typed (`xref@ref` to `xml:id`; `@provisional` for unwritten targets); numbering is positional. Objective `li` items get string IDs and can be xref targets (from code), but no exercise points to them.
- **Identity:** survives rename and reorder only with an authored `@label` (or promoted `@xml:id`); otherwise positional. `@permid` was abolished 2024-07-24.
- **Versioning:** none; git holds history; the author-declared edition is the only revision-like key segment.
- **Variants:** `@component`, customization file and private solutions, all chosen in the publication file and resolved early, so numbering follows filtering.
- **Design-context hook:** the exercise `@label` is already Runestone's grade key; an objective `li` with an ID could be linked to it by a typed attribute, but none exists (Claude's inference).

## 6. How it works (beyond baseline)

- **Authoring:** XML in any editor, the VS Code extension, Codespaces, or PreTeXt.Plus (visual and code modes; LaTeX import).
- **QA:** `pretext validate` adds "validation-plus" checks no schema can express (image needs a `shortdescription` unless `@decorative`; short descriptions over 125 characters flagged), naming source file, path and line. Schema checks in a build "never block a build" (CLI 2.46.0, 3 Aug 2026); experimental constructs are surveyed, not errors (2.50.0).
- **Review:** feedback URL and Hypothesis. When per-element review links were proposed (pretext-dev, Oct 2025), Beezer warned of "layers of editors and contributors" and suggested a separate project.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Include within a project; across projects, copy. PreTeXt.Plus instructor copies "won't get updates after copying" (Levin, Aug 2026) |
| Updating a delivered course | Runestone rebuilds from git; answers keyed to label and edition, no content revision (Claude's inference: edits keep old answers) |
| Localization and variants | Generated strings per locale; authored text single-language; variants by component, customization, private solutions |
| Identity of items and records | `@label`, else promoted `xml:id`, else positional |
| How AI writes reach content | None in the product; the toolchain is largely agent-written |
| How review or sign-off binds to content | Not bound |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Structure | Imposed by schema | Every output generable; accessibility follows | XML learning curve (Carleton, 2018) | Balisage 2018; NFB 2022 |
| Change | Persistent rules in the publication file | One switch restyles or renumbers every output | No local presentation overrides, by design | coding.xml |
| Surface | Text first, visual editor late | Diffable, git-native | LaTeX authors must convert | web-editor README |
| Delivery | Static package plus live Runestone | Free hosting, gradebook | Learner data keyed without revision | rs models.py |
| Design context | Displayed (objectives boxes) | Visible to readers | Not linked or checked | pretext.rnc |
| Deprecation | Honour, warn with date, repair in memory | Old books keep building | ~137 hand-kept entries; repair code in every build | pretext-common.xsl |

## 8. Reversals and removals

- **R-155: Directories moved back to the author:** external and data directories went from the publication file into `docinfo` (core 2026-07-30; CLI 2.46.0, 3 Aug 2026). Stated reason: curated files are "source material—swap the directory and it is a different book"; the generated-output directory stays with the publisher. Claude's read: even with a written rule, one concept straddled the line and had to be split, as the rule advises.
- **R-156: CodeChat removed (CLI 2.50.0, 24 Aug 2026):** no more `.mapping.json` source-to-output map, because neither Codespaces nor the VS Code extension used it. **`pretext import`** (LaTeX via plastex) removed too: it "never reached a stable enough state."
- **Lineage, author → publisher moves (notices give no reason):** Google search ID (2019-04-14), analytics (2019-11-28), HTML base URL (2020-11-22), feedback button (2023-01-07), covers (2023-01-10), favicon (2024-11-09), block numbering (2026-06-07), brand logo and image archive (2026-07-30).
- **Lineage, identity:** `@filebase` (deprecated 2014) → `xml:id` doing both jobs → list `@label` deprecated "for renewal" (2022-04-25) → `@label` as durable name → `@permid` abolished 2024-07-24 ("Experiments … have concluded"; no reason) → Runestone errors on unlabelled divisions (Oct 2026). Claude's inference: generated persistent IDs lost to author-typed names.
- **Lineage, content model:** `defined-term` → `gi` (2021-10-04); exercise `ol` → `task` (2026-08-20). Runestone's move from reStructuredText made new base courses (`csawesome` → `csawesome2`, Jul 2025); nothing on carrying learner data across was found.

## 9. Against Amos's problem list

| # | Problem | What PreTeXt does | Evidence |
|---|---|---|---|
| 1a, 2 | version control; one format | Whole book, exercises included, as XML in git | Guide; schema |
| 1c | no CSS-like styling | Stronger: authors can't style at all | publication-schema |
| 5 | collaboration duplicates files | git, yet PreTeXt.Plus instructor copies don't get updates | support thread, Aug 2026 |
| 8 | objectives unused | `<objectives>` render as boxes; nothing reads them | code |

Nothing notable on: 1b, 1d, 1e, 1f (open), 1g (free), 3, 4, 6, 7, 9, 10.

## 10. Distribution and standing

Research and nonprofit network (AIM, NSF, Runestone), free; the standard in open-math publishing, while Runestone's largest PreTeXt books are CS. Hypothesis (Claude's): it won where authors already wrote LaTeX and valued accessible HTML. Accessibility mandates now pull in non-author coordinators: a UC Riverside coordinator is moving all course materials to PreTeXt "to comply with accessibility requirements" (pretext-support, 4 Aug 2026).

## 11. What users say

New users cite the learning curve and installation (UCR thread; Levin's 2022 setup steps). A 2018 Carleton team chose bookdown over MathBook XML partly to avoid XML tags. Runestone calls the XML "more verbose" but worth it (2022 workshop post).

## 12. Implications for SuperStructure (Claude's leans)

- **Pattern cards:** new P-159; extended P-119, P-42, P-142, P-50, P-129, P-06, P-38, P-33 (see "For the main session").
- **Pitfalls:** ID-keyed overlays without validity; display-only objectives; durable IDs that depend on authors typing them; a hand-kept deprecation registry.
- **Feature scope:** written rule for which settings are design data and which are build profile (v1); durable label separate from reference ID, with build errors before learner data exists (v1); dated deprecations with in-memory repair (Later, designed for in v1); accessible renditions as build targets (Later, designed for in v1).
- **ADR candidates:** settings home, design record vs publication profile (tool); learner-record key of edition, label and content revision (Armature; evidence for P-38).
- **Open questions:** new evidence for "adopt an existing text format" (adoption would need an extension namespace for objective links, translation and cross-project reuse: Claude's inference), "ONE validity mechanism", "where accessibility checks live" and "separate block ID/label". New: should AI edits respect the same line, restyling freely but never rewording?

## 13. Gaps

- No hands-on build; PreTeXt.Plus limits unverified.
- Runestone behaviour on edits under one label is inferred from the schema, not tested; whether division IDs reach the database was left open on the dev list (Oct 2026).
- Reasons for the `@permid` experiment and its end are undocumented.
- No independent HTML accessibility audit beyond the ICCHP paper; PDF/UA-1 is the project's claim.
- AI-commit share and catalog counts come from a shallow clone and a truncated page read.

## 14. Sources (accessed 2026-12-10)

Code and docs (PreTeXtBook/pretext @ eaf844f; pretext-cli @ 2.59.0): [AGENTS.md](https://github.com/PreTeXtBook/pretext/blob/master/AGENTS.md); [developer/coding.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/developer/coding.xml); [xsl/pretext-common.xsl (deprecations)](https://github.com/PreTeXtBook/pretext/blob/master/xsl/pretext-common.xsl); [xsl/pretext-assembly.xsl](https://github.com/PreTeXtBook/pretext/blob/master/xsl/pretext-assembly.xsl); [xsl/pretext-runestone.xsl](https://github.com/PreTeXtBook/pretext/blob/master/xsl/pretext-runestone.xsl); [xsl/pretext-html.xsl](https://github.com/PreTeXtBook/pretext/blob/master/xsl/pretext-html.xsl); [schema/pretext.rnc](https://github.com/PreTeXtBook/pretext/blob/master/schema/pretext.rnc); [schema/publication-schema.rnc](https://github.com/PreTeXtBook/pretext/blob/master/schema/publication-schema.rnc); [schema/pretext-validation-plus.xsl](https://github.com/PreTeXtBook/pretext/blob/master/schema/pretext-validation-plus.xsl); [schema/experimental-features.xml](https://github.com/PreTeXtBook/pretext/blob/master/schema/experimental-features.xml); Guide sources: [author/overview.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/author/overview.xml), [author/topics.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/author/topics.xml), [author/author-faq.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/author/author-faq.xml), [publisher/custom-versions.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/publisher/custom-versions.xml), [publisher/publication-file.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/publisher/publication-file.xml), [publisher/ancillaries.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/publisher/ancillaries.xml), [publisher/instructor-version.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/publisher/instructor-version.xml), [publisher/braille.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/publisher/braille.xml), [publisher/runestone.xml](https://github.com/PreTeXtBook/pretext/blob/master/doc/guide/publisher/runestone.xml); [xsl/localizations/](https://github.com/PreTeXtBook/pretext/tree/master/xsl/localizations); [doc/pretext-fo-roadmap.md](https://github.com/PreTeXtBook/pretext/blob/master/doc/pretext-fo-roadmap.md); [pretext-cli CHANGELOG.md](https://github.com/PreTeXtBook/pretext-cli/blob/main/CHANGELOG.md); [pretext-cli templates/project.ptx](https://github.com/PreTeXtBook/pretext-cli/blob/main/templates/project.ptx); [pretext-cli docs/tagged-pdf-roadmap.md](https://github.com/PreTeXtBook/pretext-cli/blob/main/docs/tagged-pdf-roadmap.md); [Runestone rs models.py](https://raw.githubusercontent.com/RunestoneInteractive/rs/main/components/rsptx/db/models.py); [PyPI pretext JSON](https://pypi.org/pypi/pretext/json).

Web: [pretextbook.org](https://pretextbook.org/); [Gallery and catalog](https://pretextbook.org/gallery.html); [Guide: Localization](https://pretextbook.org/doc/guide/html/topic-localization.html); [Beezer, Balisage 2018](https://balisage.net/Proceedings/vol21/html/Beezer01/BalisageVol21-Beezer01.html); [Austin et al., ICCHP 2024](https://research.birmingham.ac.uk/en/publications/pretext-as-authoring-format-for-accessible-alternative-media/); [Beezer, NFB braille workshop 2022](https://buzzard.pugetsound.edu/talks/beezer-2022-braille-nfb/braille-nfb.html); [PreTeXt.Plus web-editor README](https://cdn.jsdelivr.net/npm/@pretextbook/web-editor@0.11.1/README.md); [pretext-support: PreTeXt.Plus for Course Coordination, Aug 2026](https://groups.google.com/g/pretext-support/c/3lsFm3YyDOw); [pretext-dev: missing ids in Runestone builds, Oct 2026](https://groups.google.com/g/pretext-dev/c/aNFYisc5NHI); [pretext-dev: Mechanisms for content review, Oct 2025](https://groups.google.com/g/pretext-dev/c/wGEQVvtkeyA); [Runestone Mid-July Update 2025](https://blog.runestone.academy/2025/07/19/mid_july_update.html); [Runestone About Us](https://landing.runestone.academy/about-us.html); [Runestone library](https://author.runestone.academy/ns/books/index); [Carleton TLS blog, 2018](https://carleton.ca/tls/2018/blog-writing-a-math-ebook-part-1-choosing-an-authoring-tool); [Levin, PreTeXt for course materials, 2022](https://math.oscarlevin.com/2022/04/22/pretext-course-materials.html).

Failed: oscarlevin.github.io (redirect, refetched); the gallery page was read only to 100k characters.


## Verification

Verified 2026-12-10 by a separate agent: 30 claims checked; 6 corrected, 4 softened, 1 removed; 1 reversal demoted to a lineage note (@permid); body trimmed from about 2,900 to 2,300 words.
