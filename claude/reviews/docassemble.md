Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#9a8dd9be-ab62

# Review: Docassemble

Docassemble (Jonathan Pyle; MIT-licensed Python/YAML platform), with the Suffolk LIT Lab Document Assembly Line (AssemblyLine, ALWeaver, ALKiln) as its SME-authoring layer · as of 2026-11-28 · reviewer: Claude · depth: Light · tool type: Adjacent: document assembly · basis: desk research; hands-on: no; Amos's notes: no · 18 sources opened (5 web searches; 3 source files and 4 PyPI records fetched directly), plus the ALWeaver 2.4.0 PyPI release README opened at verification · evidence tier: B (primary docs, source code and a project-authored paper; little independent evidence)

**Expected idea:** Interview-driven templates with variables and conditions, for non-technical authors · **Held?** partly (the mechanism holds and is stronger than expected: question order is computed from what the output needs; the "non-technical author" part holds only through the Assembly Line's label conventions and the Weaver, and core docassemble is a developer tool) · **Matches queue description?** yes

## 1. What's different here

1. **The output pulls in the questions (goal-driven question resolution).** An interview is a YAML file of unordered blocks. On every screen load the engine runs from the top, tries each unfinished `mandatory` block (or the document being assembled), and when it hits an undefined variable it catches the `NameError`, searches the blocks bottom-up for one that defines that variable (a question, or code that computes it), asks or runs it, and starts over. The docs call this "dependency satisfaction" and contrast it with drawing "a decision tree or flowchart" (logic.html). A DOCX template is a goal like any other: if it references `users[0].address.zip`, answering that becomes required. Referencing a list in a loop triggers automatic gathering questions (`there_are_any`, `there_is_another`; groups.html). The author describes outputs and how each variable can be obtained; the engine works out which questions to ask, in what order, and skips ones the output never reaches. **New** (proposed `P-71`). The nearest cards are P-45 (author-wired event triggers), P-09 (closed recipes) and P-08 (conditions per build target); P-48 (slots filled from a value table) and P-28 (gated AI phases) also fill or sequence inputs, but from a table or a fixed phase order. None of them computes what to ask from what the output still needs (novelty re-checked by the verifier, 2026-11-28).
2. **Label contracts: a name in the template selects a typed object and a vetted question.** Assembly Line authors label blanks in a court's own PDF or DOCX with a fixed vocabulary: `users1_name_first` in a PDF, `users[0].name.first` in DOCX; type endings `_date` and `_amount`; `is_minor_yes`/`is_minor_no` pairs become one yes/no. The Weaver reads the labels and generates a runnable interview that uses "vetted and pre-written" questions for recognized names (label_variables docs; the project site calls its question library "pre-built, user-tested"; whether those questions come pre-translated is unverified). This part is shipped. A 2026 contract table goes further: `users1_name_and_address_block` means a formatted block whose name and address dependencies are both collected. That table is documented in variable-support.md on the main branch, but the contracts are implemented only on a feature branch (`feature/expanded-variable-support`) with "no released minimum versions" and need an AssemblyLine patch, so it is unreleased. The naming convention is the interface between the SME's document and the engine. **New** (proposed `P-72`). Contrast P-06: there, a name points to a value. Here, a name points to a typed record plus the question that fills it.
3. **Instructive failure: translations keyed on the exact source string.** Interview phrase files (XLSX: `interview, question_id, index_num, hash, orig_lang, tr_lang, orig_text, tr_text`; XLIFF since 1.2.11, Dec 2020) load into a dictionary keyed by `orig_text` itself (parse.py lines 2139–2149, from code). The MD5 `hash` column only lets a person check whether the source was edited. Any edit, even to punctuation or whitespace, silently drops the translation, and learners see source-language text with no error (LIT Lab class guide). **Extends P-52** as the automatic extreme of re-keying: every change re-keys, with no meaning judgment and no stale flag.
4. **Presentation is set where a variable is inserted, not on the variable.** In DOCX templates (docxtpl), plain `{{ var }}` "will keep the current style" of its run. `{{r var }}` with RichText sets style in code but "removes the current character styling" (docxtpl docs). Each insertion site carries its own formatting. **Confirms P-06's limit** (no record binds value, presentation and locale).

*If docassemble disappeared, the lost idea would be the first one:* describe what the output needs, and let the engine derive the question sequence.

## 2. Snapshot

Docassemble is a self-hosted, open-source guided-interview and document-assembly server (Python, YAML, Jinja2/docxtpl, Pandoc, PDF form filling), built and maintained by Jonathan Pyle of Philadelphia Legal Assistance. It is used mostly in access-to-justice work (legal aid, court self-help, Upsolve) and underlies commercial no-code layers such as Documate (now Gavel).

## 3. Baseline check

No baseline exists for the adjacent type. Against the map row:

| Expectation (map row) | Present / partial / missing | Note |
|---|---|---|
| SMEs answer an interview; documents generated with variables and conditions | Present | DOCX/Jinja2, PDF field filling, Markdown → PDF/RTF/DOCX |
| Interview-driven templates; conditional clauses | Present | `{%p if %}` paragraph conditionals; `show if` on fields |
| Non-technical authors | Partial | End users are non-technical; authors write YAML, Python and Jinja. Assembly Line labels plus the Weaver lower the floor; the LIT Lab site still says code handles complex forms better than drag and drop |

Lens applied: only the interview/template mechanism, its data model, localization and identity were reviewed. Hosting, e-filing, SMS/chat and the API were skipped.

## 4. Facts

- **Maturity:** docassemble.base on PyPI since 31 May 2017, 911 releases, latest 1.10.16 (25 Nov 2026). The CHANGELOG (8,141 lines) shows near-weekly releases through Oct 2026. One principal maintainer. Assembly Line: AssemblyLine 4.9.0 (5 Nov 2026), ALWeaver 2.4.0 (10 Nov 2026), funded by a State Justice Institute grant and court contracts (Massachusetts Trial Court, Alaska Court System, Legal Services Vermont). "More than 200 volunteers from around the world" automated "about 30 key processes" (Steenhuis et al. 2023; project-authored; Massachusetts is implied by context, not stated).
- **Source format:** plain YAML plus Python modules and DOCX/PDF templates in installable Python packages (files, git). Answers are pickled per session.

## 5. Data model

```
Package (pip-installable; Playground = per-developer package)   -- documented
  └─ Interview YAML file = ordered list of Blocks (+ include)     -- documented
Block (Question) { id?, language?, mandatory?|initial?,          -- from code (parse.py Question)
   kind: question | code | attachment | objects | terms | translations | ...,
   fields_used: set[variable name]   -- the variables this block can define
   need / depends on / reconsider / supersedes / order / if }
Attachment { docx template file | pdf template file | content (Markdown),
   fields | field variables | field code; valid formats; language } -- documented
Variable store (one per session) = Python dict name -> value/objects  -- documented
   DAObject tree: DAList (index 0..n, .gathered, .there_is_another),
   DADict (keys), Individual{name{first,last}, address{...}}       -- documented
   snapshot per step (Back = restore previous)                      -- documented
Translation table (runtime) = dict[orig_text][orig_lang][tr_lang] -> tr_text
   loaded from XLSX/XLIFF rows {interview, question_id, index_num,
   hash(MD5 of orig_text), orig_lang, tr_lang, orig_text, tr_text}  -- from code; documented
System phrases: word(phrase) -> words file (YAML/XLSX/XLIFF) keyed by English phrase -- documented
AL label vocabulary: template label -> {object type, vetted question} -- documented (label_variables docs, shipped)
   + dependencies per label (e.g. name_and_address_block) -- documented (variable-support.md; feature branch, unreleased)
```

- **Identity is the variable name everywhere.** Blocks are found by the names they define, templates bind by name, PDF fields must match "exactly", list items are positional (`[0]`), and tests are keyed to names. A block `id` exists but is optional. It serves ordering and supersession, not reference.
- **No explicit flow is stored.** Order is computed at run time from `mandatory` blocks and dependencies. The control surface is block position, `need`, `order` and `supersedes`.
- **Renames (Claude's inference from the model):** each screen re-runs the latest YAML against the stored dict, so renaming a variable in a live interview leaves the old answer orphaned in open sessions, and the engine simply asks for the new name again. Unaffected templates keep working, and anything still using the old name fails or asks again. Nothing records the rename.
- **Translation identity is the source text itself** (see section 1, item 3). Variants by language come from block-level `language` modifiers, per-language DOCX files or the phrase table.
- **Where design context could attach:** nowhere today. The nearest hooks are the `mandatory` goal block and `metadata`. In an ID tool, the objective plus its evidence would sit in the goal position.

## 6. How it works

- **Authoring model:** text-first (YAML in the Playground or git). The Weaver adds an upload-a-labelled-template route and a graphical editor with an editing assistant and AI drafting of screens and fields (both in the README released with ALWeaver 2.4.0, 10 Nov 2026). New interviews get one mandatory interview-order block by default. (Verifier note: the earlier claims of an `/al/editor` path, a question library and a README calling the older route the "legacy wizard" were not found in the README; an order builder appears only in the main-branch accessibility test list.)
- **QA:** ALKiln runs end-to-end browser tests from "story tables" generated from an interview's variables. Weaver's Readiness check runs DAYamlChecker plus optional AI legal-source research and a "second opinion". Its findings can seed an assistant repair only "after their block hash has been verified", and repairs go through the assistant's "existing diff, validation, and Apply workflow" (**extends P-24, P-25**). The Readiness check is described only in the main-branch README, not in the 2.4.0 release README, so it is unreleased as of 2.4.0; the editing assistant itself shipped.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Python packages and `include`; later blocks supersede earlier ones for the same variable |
| Updating a delivered interview | Sessions run the latest YAML; answers persist by name |
| Localization and variants | Per-block `language`; phrase files keyed on exact source text; `word()` for system phrases |
| Identity of items and records | Variable names; optional block ids |
| How AI writes reach content | Weaver assistant: diff, validation, author Apply |
| How review or sign-off binds | None in core; GitHub issues from readiness reports |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure: author-drawn flow ↔ inferred by the tool | Inferred from dependencies | Questions appear only when an output needs them; adding a clause adds its questions automatically | Order is invisible and hard to predict; the engine re-runs from the top, so code must be idempotent; authors bolt on `need`, `order` and a single interview-order block to regain control | logic.html; Weaver README |
| Author: developer ↔ SME | Developer core, SME edge through conventions | Vetted questions reused across courts and forms | SMEs must learn a naming grammar; custom names lose the free questions | label_variables docs |
| Translation key: ID ↔ source text | Source text | Zero setup; shared phrases translate once | Silent fallback after any edit | parse.py; class guide |
| Presentation: on the value ↔ at the insertion site | Insertion site | Word users format visually | No global rule for how a term looks | docxtpl docs |

## 8. Reversals and removals

Checked: the docassemble CHANGELOG (2017–2026), the ALWeaver CHANGELOG (deprecated after v1.9.0 in favour of GitHub releases, which were not reachable) and the AssemblyLine docs. No major feature reversals were found. The changelog is overwhelmingly additive.
- **System phrases re-keyed from code names to source text** (0.4.75, 12 Aug 2019): "The `words` system no longer uses code names like `pdf_message` and `save_as_multiple`." No reason was stated. Interview phrase translation files, keyed by source text, had arrived in 0.4.35 (20 Apr 2019), so the change brought system phrases onto the same key. Claude's read: it chose zero-setup translation over stable IDs, the same choice that produces the silent-fallback failure in section 1. Proposed `R-47`.
- Minor: `depends on` no longer implies `need` (0.5.96, 15 Feb 2020); a scikit-learn dependency was removed (1.4.26, 15 Jan 2023), with machine-learning features otherwise unconfirmed; the Mermaid helper was deprecated (1.8.15, 27 Sep 2025). Assembly Line: singular-to-plural label conversion "still works but is confusing now" and is no longer recommended (undated).

## 9. Against Amos's problem list

Notable only on 2 and 9: the interview and its templates are one plain-text, versionable source, and ALKiln automates re-testing after changes. Nothing notable on the rest.

## 10. Distribution and standing

Channel: research or nonprofit network (LIT Lab, SJI grant, court contracts) plus embedding in commercial products (Documate/Gavel). It is a niche standard in access-to-justice tech.

## 11. What users say

Not gathered (Light). Gavel's guide says Jinja templating draws "many requests for a cheat sheet", and Gavel sells a Word add-in to avoid Jinja.

## 12. Implications for SuperStructure (all Claude's leans)

**What it would look like in an ID tool:** objectives and their evidence specs are the "mandatory" goals. A learning experience template references design variables (audience, prior knowledge, context, scenario setting, terms). The tool asks the designer or SME only for values the chosen outputs need, and in a sensible order. Adding a scenario block adds its questions. A label vocabulary (`audience.role`, `scenario.setting`, `term.<key>`) plays the Assembly Line's part, binding each name to a typed Armature record and a vetted prompt.

**What it would cost:**
- Order has to stay inspectable. A dependency graph view and "why am I being asked this?" are needed, since docassemble's users fall back to explicit order blocks.
- Answers need stable IDs, not names, to survive renames.
- Translations must be keyed by segment ID with a source revision, not by the source text.
- Presentation rules belong on the term record, not at each insertion point.

- **Pattern cards:** `P-71`, `P-72`; extends P-52, P-24, P-25; confirms P-06's limit.
- **Feature scope:** goal-driven intake for SME interviews · Later, designed for in v1 · this is the describe-not-build mechanism applied to the inputs.
- **ADR candidate:** design variables as typed records with stable IDs, referenced by templates and filled by prompts · Armature.
- **Open questions:** new evidence for "which feature best shows describe, don't hand-build", and for translation-segment provenance (a counter-example to source-text keys).

## 13. Gaps

- No hands-on use. Rename behaviour in live sessions is inferred, not tested.
- Whether the phrase-file download prefills earlier translations is implied by the docs ("blank if the phrase has not yet been translated") but unverified.
- ALWeaver GitHub releases (post-2023 change history) and the ALKiln story-table syntax weren't opened.
- No independent usage counts for docassemble overall.
- The label-contract table (dependencies per label) is implemented only on a feature branch with no release; the Readiness check and block-hash repair gate are in the main-branch README but not in ALWeaver 2.4.0's.
- Whether Assembly Line's vetted questions ship pre-translated is unverified.

## 14. Sources

All accessed 2026-11-28.
- [Interview logic (docassemble docs)](https://docassemble.org/docs/logic.html)
- [Language and translation (docassemble docs)](https://docassemble.org/docs/language.html)
- [Documents (docassemble docs)](https://docassemble.org/docs/documents.html)
- [Groups (docassemble docs)](https://docassemble.org/docs/groups.html)
- [Administration / Utilities (docassemble docs)](https://docassemble.org/docs/admin.html)
- [What is a docassemble interview?](https://www.docassemble.org/docs/interviews.html)
- [docassemble CHANGELOG.md (raw)](https://raw.githubusercontent.com/jhpyle/docassemble/master/CHANGELOG.md)
- [docassemble parse.py (raw)](https://raw.githubusercontent.com/jhpyle/docassemble/master/docassemble_base/docassemble/base/parse.py)
- [PyPI: docassemble.base](https://pypi.org/pypi/docassemble.base/json); [docassemble.AssemblyLine](https://pypi.org/pypi/docassemble.AssemblyLine/json); [docassemble.ALWeaver](https://pypi.org/pypi/docassemble.ALWeaver/json); [docassemble.ALToolbox](https://pypi.org/pypi/docassemble.ALToolbox/json); [docassemble.ALWeaver 2.4.0 release record (README as released)](https://pypi.org/pypi/docassemble.ALWeaver/2.4.0/json)
- [docxtpl documentation](https://docxtpl.readthedocs.io/en/latest/)
- [Creating interviews in multiple languages (LIT Lab legal-tech class)](https://projects.suffolklitlab.org/legal-tech-class/docs/practical-guide-docassemble/translating-interviews/)
- [Label variables (Assembly Line docs)](https://assemblyline.suffolklitlab.org/docs/authoring/label_variables)
- [Document Assembly Line home](https://assemblyline.suffolklitlab.org/)
- [ALKiln intro (Assembly Line docs)](https://assemblyline.suffolklitlab.org/docs/components/ALKiln/intro)
- [ALWeaver README (raw)](https://raw.githubusercontent.com/SuffolkLITLab/docassemble-ALWeaver/main/README.md); [ALWeaver CHANGELOG (raw, deprecated)](https://raw.githubusercontent.com/SuffolkLITLab/docassemble-ALWeaver/main/CHANGELOG.md); [variable-support.md (raw)](https://raw.githubusercontent.com/SuffolkLITLab/docassemble-ALWeaver/main/variable-support.md)
- [Steenhuis, Colarusso & Willey, "Weaving Pathways for Justice with GPT" (arXiv 2312.09198, Dec 2023)](https://arxiv.org/html/2312.09198v1)
- [National Document Assembly Hosting and E-filing Initiative (SJI)](https://www.sji.gov/national-document-assembly-hosting-and-e-filing-initiative/)
- [LawNext podcast: Jonathan Pyle on docassemble (Apr 2022)](https://lawnext.com/2022/04/lawnext-podcast-jonathan-pyle-on-why-he-developed-docassemble-and-made-it-open-source.html)
- [Gavel: templating Word documents in docassemble](https://www.gavel.io/automation/docassemble-templating-word-documents-in-docassemble)

Failed: `docassemble/webapp/server.py` (now a 9-line stub; the translation-file generator wasn't located); assemblyline `/docs/label_variables/` and `/docs/alkiln/intro` (empty redirect stubs, retried at canonical paths); legal-tech-class github.io (302 to projects.suffolklitlab.org, followed).
