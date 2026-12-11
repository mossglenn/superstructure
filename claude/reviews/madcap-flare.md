Snapshot as of 2026-11-26. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#f7200a1e-0fc5

# Review: MadCap Flare

MadCap Flare (MadCap Software) · as of 2026-11-26 (backfilled to v2 2026-11-26 from the Nov 19 review) · Reviewer: Claude · Depth: Full · Tool type: 2. Structured single-source and content management · Basis: desk research, hands-on no, Amos's notes no · Sources opened: 31 primary files (MadCap's own Flare 2024 r2 help-project source, read as raw files from a public GitHub copy, plus real Flare project files from public repos); vendor web pages and review sites were blocked from this run · Evidence tier: C → B

**Expected idea:** variables, snippets and conditions as the tech-writing standard for single-sourcing, with variables that carry no formatting (the italic "All of Us" case) · **Held?** partly: the single-sourcing model held; the "no formatting" premise did not, because styled variables (Flare 2020 r2) bind a style rule to each variable · **Matches queue description?** partly

## 1. What's different here

- **A style rule bound to each term, applied to every instance (Extends P-06; counter-evidence to its limit line and to the type-2 "usually missing" item).** The Styled Variables help topic (Flare 2024 r2 source; the same topic is listed in the 2025 and 2026 help) says: select a variable's row in the Variable Set Editor and choose *Edit Variable Style*; "a new class is added under the MadCap|variable style," and these "auto-generated style classes … will automatically apply to the matching variable, without having to manually apply the style class." The look shows "in the XML Editor and in any generated output type," for all variable types (vendor says). The docs do not print the selector; exported stylesheets show it as `MadCap|variable.General\00002EPhoneNumber`, i.e. set plus name (from export; 126 GitHub code hits). Release: 2020 r2 (Oct 2020), per the vendor blog title only (not opened). The Nov 19 review said italic "All of Us" needs a variable plus a style around each use; it takes one variable and one rule. Limits (vendor says): whole value only, "do not allow for partial- or character-level styling" (use a snippet instead); one variable at a time; normal CSS precedence applies. Claude's inference: value and style live in two files keyed by name, so a rename may orphan the rule (unverified).
- **Identity on the placement, content by reference (New: P-54).** Each question's tracking ID is a GUID on its wrapper element (`<MadCap:multipleChoice MadCap:questionID="3e23655f-…">`, from export). To reuse a question, authors put the question body in a snippet *inside* a fresh wrapper, so two placements share content but keep separate IDs. The docs warn that an ID copied into a snippet breaks tracking; nothing checks it (vendor says).
- **Phrase-keyed answer units (New: P-53).** Micro content files (`.flmco`) hold several question phrasings mapped to one structured XHTML response, extracted from topics or written fresh, and surfaced in HTML5 search results and field-level context help (vendor says; file from export).
- **Most instructive failure:** logic kept in stylesheets and identity kept inline in content; both work only by conventions the docs enforce.

*If Flare disappeared,* the lost idea is the term whose presentation is a rule set once, not a format repeated per use.

## 2. Snapshot

Flare is MadCap's topic-based, single-source documentation tool (Flare Desktop for Windows, plus the cloud Flare Online), standard in technical writing and used by some L&D teams for simple eLearning. MadCap also owns IXIA CCMS and Xyleme (now MadCap Syndicate).

## 3. Baseline check

Type 2, structured single-source.

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Reuse by reference at component or topic level, with "where used" | Present | Snippets by relative path; where-used view not verified this run |
| Several outputs from one source | Present | HTML5, PDF, Word, EPUB, Clean XHTML, PowerPoint (2024 r2), eLearning SCORM/xAPI |
| Style separate from content | Present | CSS per target and medium; also behavior properties (`mc-required-question`) |
| Lifecycle or review states; per-item history | Partial | History through external Git, Perforce, SVN or TFS; review states in Flare Online |
| Translation through XLIFF or derived layers | Present | MadCap Lingo (not re-verified) |

**Beyond the baseline:** styled variables (a "usually missing" item: term value bound to presentation, whole-term only); per-target variable overrides; micro content. Lens: type 2 has none.

## 4. Facts

- **Maturity:** founded 2005; Flare 2026 is current (vendor release notes listed, not opened). Flare 2024 r2 shipped in early Oct 2024.
- **Deployment:** Flare Desktop (Windows). MadCap Central was relaunched as **MadCap Flare Online** in 2025 (vendor press release, componentsource "Flare Online v2025"; exact date unverified).
- **Pricing:** Nov 19 search excerpts reported Flare Desktop rising from $2,999 to $3,150 per author per year in Jul 2026; not re-verified (pricing pages blocked).
- **Users and buyer:** technical writers first; L&D second.
- **Market signals:** G2 4.4/5, about 490 reviews (Nov 19 excerpt).
- **Output standards:** SCORM 1.2/2004 and xAPI for eLearning; HTML5 and the others above.
- **Source format and openness:** plain XML and XHTML files in folders, in the author's own source control; documented MadCap namespace.

## 5. Data model

Recovered from MadCap's help-project source (Flare 2024 r2) and real project files on GitHub.

```
Project (.flprj; folders Content/ and Project/)                    [documented]
├─ Topic (.htm, XHTML + MadCap namespace)                          [from export]
│   ├─ <MadCap:variable name="Set.Name"/>                          name-keyed
│   ├─ <MadCap:snippetBlock|snippetText src="../Resources/Snippets/x.flsnp"/>   path-keyed
│   ├─ any element MadCap:conditions="Set.Tag"                     name-keyed
│   └─ <MadCap:multipleChoice MadCap:questionID="<GUID>" [isMultiResponse]>
│        question · multipleChoiceItem[correctAnswer] · correct/incorrectFeedback
├─ Snippet (.flsnp, XHTML fragment, nestable)                      [from export]
├─ VariableSet (.flvar): <Variable Name Comment [Type=DateTime]     [from export]
│        EvaluatedDefinition>text</Variable>   (plain text; several definitions allowed)
├─ ConditionTagSet (.flcts): <ConditionTag Name BackgroundColor/>   [from export]
├─ Target (.fltar): Type, ConditionTagExpression="include[A or B]",  [from export]
│        MasterStylesheet, Glossaries[], Variables[ Name="Set/Name" → override value ]
├─ Stylesheet (.css): MadCap|variable.Set\00002EName {…}            [from export + documented]
│        MadCap|multipleChoice { mc-required-question: true }       [documented]
├─ Glossary (.flglo): GlossaryEntry{ Terms[Term…], Definition }    [from export]
├─ MicroContentSet (.flmco): MicroContent{ Phrase+, Response(XHTML) } [from export]
└─ also: TOC (.fltoc), page layouts, skins, file tag sets (.flfts),
   relationship tables (.flrtb), reports (.flrep)                  [documented, file list]
```

- **Identity:** files by relative path; variables and conditions by `Set.Name` strings; only questions carry GUIDs. Whether a rename rewrites every reference and the generated CSS selector is not verified (Claude's inference: name-keyed style rules are the fragile point).
- **Relations:** all references are untyped pointers in markup; variants are tag expressions resolved at build. Target files are the recipe for a variant: which tags, which variable values, which stylesheet.
- **Versioning:** none internal; per-file history and diffs in Git. Learner records carry question GUIDs only.
- **Variants:** conditions plus per-target variable overrides; translation in separate Lingo projects (not re-verified).
- **Where design context could attach:** nowhere today. Nearest hooks: file tag sets (metadata on files), condition tags, and the question wrapper, which already holds a stable ID.
- **Enables / prevents:** plain files make Git, diffs and handoff easy; name-keyed references and untyped links mean no objective-to-question relation exists to check.

## 6. How it works

- **Authoring model:** direct editing in a WYSIWYG or XML editor; authors coin variables, snippets and conditions mid-task; targets choose the variant.
- **Design context:** none.
- **Collaboration, review and handoff:** Git branching from the UI; review and concurrent editing in Flare Online (vendor says).
- **QA and checks:** build warnings and reports; required questions block "next". No check for duplicated question IDs.
- **Output and interoperability:** one project, many targets; one-click publish to MadCap Syndicate (Flare 2024, vendor page title).
- **AI features:** AI Assist (Sep–Oct 2023) connects a ChatGPT account to the Central/Flare Online editor for drafting, rewriting and feedback on open files; not available in topic reviews; the docs list cautions (accuracy, bias, privacy) and no project context is described (vendor says).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Snippets and variables by reference; every build picks up the change |
| Updating a delivered course (and learner progress) | Rebuild and redeploy the package; no live update found |
| Localization and variants | Conditions, per-target variable overrides, multiple definitions; Lingo for translation |
| Identity of items and records | Paths and names; GUIDs on questions only, stored inline |
| How AI writes reach content | Chat output pasted into the open file in Flare Online; human edits |
| How review or sign-off binds to content | Flare Online reviews on files; binding to a revision not verified |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Chosen by the author | Writers coin reuse mid-task | Conventions drift; architecture needs guidance (MadCap publishes an "Architecture" section) | Help source |
| Surface | Both (WYSIWYG and XML) | Power users see the markup | Steep learning curve | Help; G2 excerpts |
| Reuse | Link (snippets); no override | One edit updates all | Local variation needs conditions | Help source |
| Change | Persistent rule | Styled variables, CSS behavior properties | Logic hidden in stylesheets | Help source |
| Source | Files | Git, diffs, no lock-in | Desktop-centric; Online lacks some features | Central limits page |
| Delivery | Package | Works in any LMS | No live update | eLearning docs |
| Design context | Absent | Simple model | Nothing to align or check | Data model |
| AI role | Generates on request | Low effort to add | No design or project context | AI Assist docs |
| Scope | Platform for docs; eLearning add-on | One tool for manuals and courses | Two question types only | Question types snippet |

## 8. Reversals and removals

- **R-25, reader community and feedback dropped for analytics.** Pulse (comments and community in published help) and Feedback are deprecated, with Central Analytics as the replacement (Flare 2024 r2 help, Oct 2024). No reason given beyond the replacement. Claude's read: in-output discussion needs moderators; passive analytics survived (compare R-05).
- **R-26, output targets retired.** DITA output, WebHelp and WebHelp Plus are deprecated in favor of Clean XHTML and HTML5; the Toolstrip gives way to ribbons (same page). Claude's read: output targets accumulate and need an exit plan (compare R-15).
- **R-27, the cloud layer became the product.** MadCap Central, sold as a review and hosting add-on, was relaunched as MadCap Flare Online in 2025, pitched for "the AI-driven future of content"; the desktop became "Flare Desktop" (press release title; componentsource). Claude's read: collaboration and AI moved value to the hosted layer, while file-based authoring stayed for power users.

Checked: Flare 2024 r2 deprecation topics, Central limits page, What's New topic (table not resolved), release-note and press titles.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | External Git, Perforce, SVN, TFS; branching in the UI | Source control topic |
| 1c | No CSS-like styling | CSS for looks and some behavior; styled variables per term | Styled Variables topic |
| 1f | Lock-in | Open XML files | Project files |
| 1g | Cost | About $3,150 per author per year (unverified) | Nov 19 excerpt |
| 4 | Handoff isn't standard | Transparent files plus source control | G2 excerpt |
| 5 | Collaboration means duplicating files | Git branching; concurrent authoring in Flare Online | Vendor |

Nothing notable on: 1b, 1d, 1e, 2 (strong for docs, thin for eLearning), 3, 6, 7, 8, 9, 10.

## 10. Distribution and standing

- **Channel:** profession standard (tech writing).
- **Why it won there:** Claude's hypotheses from Nov 19 still stand: authors own the structure, the payoff shows on every build, the work is variant-heavy, and files stay open. eLearning stayed niche because interactions are thin (two question types, linear courses).

## 11. What users say

From Nov 19 search excerpts (not re-opened): praise for topic-based authoring, conditions and support; complaints about the learning curve, needed HTML/CSS knowledge, price and lag.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** extends P-06 (styled variables; revise its "no tool binds value and presentation" limit), confirms P-07 (behavior as CSS) and P-08 (targets as variant recipes); new P-53 (micro content), P-54 (placement identity).
- **Pitfalls to avoid:** binding presentation to a term by name string in a separate file; IDs that copy with content; logic hidden in stylesheets.
- **Feature scope candidates:** term record with a presentation slot applied to every use, plus character-level formatting inside the value · v1 · Flare proves the whole-term rule and shows the gap. Per-placement IDs for reused items · Later, designed for in v1 · matters for tracking.
- **ADR candidates:** term presentation as a rule on the term record, keyed by stable ID, not name · Armature · Flare's name-keyed CSS is the cautionary form. Item identity vs placement identity for reused questions · Armature · Flare chooses per-placement.
- **Open questions:** new evidence for "terms as values": the remaining gap is character-level presentation and one-record binding, not binding as such.

## 13. Gaps

- No hands-on use; vendor web pages, review sites and forums were blocked, so evidence is primary files only (tier B).
- Whether renaming a variable updates its generated style class is unverified.
- Flare 2025–2026 changes beyond page titles, current pricing, and Flare Online's review model are unverified.
- The help-source copy is a third-party GitHub account (apparently a MadCap test account); its content matches published help paths.

## 14. Sources

Opened 2026-11-26 (raw files; MadCap Flare 2024 r2 help-project source in the public GitHub repo test1MC/Ramy-Shared925):
- [Styled Variables](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Step2-Authoring/Variables/Other-Activities/Styled-Variables.htm)
- [Internal architecture: Variables](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Architecture/Internal-Architecture/Variables.htm)
- [Architecture](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Architecture/Architecture.htm)
- [Types of Variables](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Step2-Authoring/Variables/General-Information/Types-Variables.htm)
- [Upcoming Deprecated Features](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Whats-New/Upcoming-Deprecated-Features/Upcoming-Deprecated-Features.htm), [Deprecated Output Types](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Step4-Developing-Targets/Process/Determining-Output-Type/Deprecated-Output-Types.htm), and the Pulse, Feedback and WebHelp deprecation snippets
- [MadCap eLearning Styles](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Learning-Development/Other-Activities/Working-eLearning-Content/MadCap-eLearning-Styles.htm), [mc-required-question](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Resources/Snippets/Flare/Step3-Design/Styles/MadCap-Specific-Styles-Properties/mc-required-question.flsnp), [Questions and Answers](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Learning-Development/Process/Creating-eLearning-Content/Questions-Answers.htm), [question types](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Resources/Snippets/Flare/Learning-Development/LMS-Question-Types-Summary.flsnp), [questions using snippets](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Resources/Snippets/Flare/Learning-Development/LMS-Questions-Using-Snippets.flsnp)
- [Main files table](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Resources/Snippets/Flare/Interface-Files/Folders-Files/Main-Files-Icons-Table.flsnp), [Micro content summary](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Resources/Snippets/Flare/Step2-Authoring/Micro-Content/Micro-Content-Summary.flsnp)
- [Source Control](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Project-Management/Source-Control/Source-Control.htm), [Flare features not supported in Central](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Project-Management/MadCap-Central-Flare/General-Information/Flare-Features-Not-Supported.htm), [What's New](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Flare/Whats-New/Whats-New.htm)
- [AI Assist](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Central/Projects/Step2-Authoring/AI-Assist/AI-Assist.htm) with its summary snippets, [Cautions With ChatGPT](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Central/Projects/Step2-Authoring/AI-Assist/General-Information/Cautions-ChatGPT.htm), [OpenAI Paths](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Central/Projects/Step2-Authoring/AI-Assist/General-Information/OpenAI-Paths.htm), [AI Assist Integration](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Content/Central/License/AI-Assist-Integration.htm)
- [Help project variable set Other.flvar](https://raw.githubusercontent.com/test1MC/Ramy-Shared925/HEAD/Project/VariableSets/Other.flvar) (version 2024 r2)

Real Flare project files (from export), opened 2026-11-26: [General.flvar](https://raw.githubusercontent.com/Gigaspaces/xap-docs/HEAD/site-flare/Project/VariableSets/General.flvar) and [NewSet.flcts](https://raw.githubusercontent.com/Gigaspaces/xap-docs/HEAD/site-flare/Project/ConditionTagSets/NewSet.flcts) (Gigaspaces); [NetWeb.fltar](https://raw.githubusercontent.com/lytico/db4o/HEAD/reference/DB4OFlare/Project/Targets/NetWeb.fltar), [SharedGlossar.flglo](https://raw.githubusercontent.com/lytico/db4o/HEAD/reference/DRSFlare/Project/Glossaries/SharedGlossar.flglo) and [queries.htm](https://raw.githubusercontent.com/lytico/db4o/HEAD/reference/DB4OTutorial/Content/queries.htm) (db4o); [First-Knowledge-Check.htm](https://raw.githubusercontent.com/test1MC/002155/HEAD/Content/Course-Knowledge-Check/First-Knowledge-Check.htm); [FAQ.flmco](https://raw.githubusercontent.com/OlenaT2021/madcap_test/HEAD/Content/Resources/MicroContent/FAQ.flmco); stylesheets with `MadCap|variable.` selectors from [test1MC/aaaq](https://raw.githubusercontent.com/test1MC/aaaq/HEAD/Content/Resources/Stylesheets/aaa/styles.css), [photuris5/wfdssMadcap](https://raw.githubusercontent.com/photuris5/wfdssMadcap/HEAD/Content/Resources/Stylesheets/Styles.css), [tiilt-lab/blinc-dashboard](https://raw.githubusercontent.com/tiilt-lab/blinc-dashboard/HEAD/src/UA/enu/Content/Resources/Stylesheets/sony.css) and [norasalles.github.io](https://raw.githubusercontent.com/norasalles/norasalles.github.io/HEAD/gt-help/user/resources/stylesheets/styles.css).

Opened Nov 19 2026 (kept): Single-Sourcing for eLearning, Single-Sourcing Variables, Source Control and Questions and Answers (help.madcapsoftware.com, flare2025/2026).

Titles or excerpts only, not opened: Flare 2026 release notes and What's New; 2020 r2 styled-variables blog and componentsource 2020 r2 note (Oct 8 2020); Flare 2024 r2 componentsource note (Oct 3 2024); Flare Online press release and componentsource v2025; AI Assist press release and componentsource news (Oct 10 2023); "One-Click Publish to Syndicate" (Flare 2024); MadCap forum threads on styling variables; G2, Capterra and PricingSaaS pages (Nov 19 excerpts).

Failed fetches: help.madcapsoftware.com, docs., kb., documentation. and forums.madcapsoftware.com, madcapsoftware.com, componentsource.com, pricingsaas.com, g2.com (all refused by this run's network allowlist); GitHub repo metadata API (repository not enabled for this scheduled task).
