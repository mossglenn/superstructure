Snapshot as of 2026-12-01. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#f927c8df-52db

# Review: Xerte Online Toolkits

Xerte Online Toolkits (The Xerte Project, Apereo) · as of 2026-12-01 · reviewer Claude · Light · tool type: 1. Block/rapid authoring · basis: desk research and code, hands-on no, Amos's notes no · 72 sources opened (46 new) · **evidence tier: A** (code, project posts, and university and tracker pages) · v2 backfill of the 2026-11-24 review

**Expected idea:** Server-based suite of accessible authoring tools with SCORM and xAPI publishing, long used in UK higher ed. · **Held?** Partly. Accessibility rests on institutions' audits. The code adds values, in-schema deprecation and an opt-in AI release line. · **Matches queue description?** Yes.

## 1. What's different here

1. **Values in a block tool.** A project-level Variable Data table holds named values. Each is fixed, random from a list, or random in a range, with number formatting. Authors write `[name]` in any text; the player inserts `<span class="x_var x_var_<name>">value</span>`, so the project stylesheet can style each variable by name. A glossary is matched against all page text at runtime, with no tagging (from code). **Extends P-06**: a type-1 "usually missing" item found shipped.
2. **Deprecation declared in the component schema.** The wizard file defining all 98 page types marks 21 and many fields `deprecated="<message>"`, optionally `deprecatedLevel="low"`. They leave the insert menu but keep rendering in old projects, flagged with a message naming the successor (from code). **Extends P-50**, for component types.
3. **AI as an opt-in release line.** AI ships as separately tagged releases (`AI-v3.15` to `AI-v3.15.5`). The non-AI 3.14 line gets the same fixes on the same days (2 Jan and 30 Apr 2026). Within the AI line, all 14 seeded vendors start disabled and generation needs an `aiuser` role (from code). Bristol chose 3.14 in Jan 2026 (independent). **New (P-116).**
4. **Instructive failure: a stable page ID that tracking ignores.** Each page gets a `linkID` (`PG` plus a millisecond timestamp). It survives reordering and project copy and is re-minted on duplicate. Links and AI context use it; tracking doesn't (the xAPI line reading it is commented out):
   - SCORM IDs come from page position, interaction position, type and label text.
   - xAPI IDs come from the play URL, the project's database ID and the page title.
   
   Reordering or retitling changes them; a Tracking Label fixes only the label part (from code). **Confirms R-18.**

*If Xerte disappeared:* we would lose the only reviewed block tool whose values (variables, glossary) reach every text field.

## 2. Snapshot

A free, Apache-licensed PHP/MySQL web app, hosted by a university's learning technology team, where staff fill in forms over a catalogue of page types and publish to a link, LTI, SCORM or xAPI. Used mainly in UK and Dutch higher education.

## 3. Baseline check

Type 1; notable rows only.

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Theme plus brand kit | Partial | Server themes plus a project stylesheet; no organization kit |
| Review link with comments; version list | Missing | 10 rotating server backups, no restore UI found |
| AI draft, questions, translation | Partial | AI line only; the Translate button type isn't wired up |
| Languages as variants | Missing | One language per project |
| Update without re-upload | Present | A publish gate (`preview.xml` → `data.xml`) for link and LTI |
| *Usually missing:* term values or variables | **Present** | Section 1 |
| *Usually missing:* author-time checks | Partial | Deprecation flags, field validation, variable errors in preview |

**Beyond the baseline:** Adaptive Content pages that read LRS results across projects.

## 4. Facts

- **Release (re-verified 1 Dec 2026):**
  - The latest releases are AI-v3.15.5 and v3.14.6 (30 Apr 2026); there is no 3.16.
  - A new interface is promised for "the next few months" (16 Oct 2026).
  - 158 tags exist (the Nov 24 review found none).
- **Security:** a setup-folder exploit was fixed in 3.15.5 and 3.14.6.
- **AI vendors (from code; the Nov 24 review found none named):** OpenAI, Anthropic and Mistral for text, plus image, transcription and embedding services.

## 5. Data model

From code on master (AI v3.15), checked against develop.

```
DB (MySQL)                                                                   [from code]
  originaltemplatesdetails {template_type_id, template_framework, template_name (e.g. Nottingham), parent_template, active}
  templatedetails {template_id auto-increment, creator_id, template_type_id, template_name, dates, access_to_whom,
     tsugi_* (LTI publish, per-project xAPI endpoint/key/secret, student-ID mode)}      -- no origin or copy-of field
  templaterights {template_id, user_id, role, folder}   templatesyndication {description, keywords, licence, category}
  grouping {id, name}  (seeded 'Grouping 1'…'Grouping 10')   course {id, name}   educationlevel
  management_helper {vendor, type ai|image|imagegen|transcription|encoding, enabled=0, preferred_model}
  ai_request_logs {occurred_at, service, model, actor_user_id, tokens, images, audio, cost_total, pricing version}
     -- no project or node reference
USER-FILES/<template_id>-<user>-<type>/                                        [from code]
  preview.xml (draft) · data.xml (published; play serves it) · *.xml.1…10 + JSON backups · lockfile.txt · media/ · RAG/corpus/
  <learningObject editorVersion=3 targetFolder name language theme navigation
       glossary="term|def||…" variables="name|fixed|random|min|max|step|DP|SF|0s|exclude|default||…"
       stylesheet styles script trackingMode trackingPassed meta* course module oaiPmhAgree wcagLink>
    <chapter linkID>                                                          (3.14)
      <page-type linkID="PG<ms>" pageID? name trackinglabel? grouping? hidePage/hideOnDate…
           + learner-facing UI strings (468 fields flagged language="true")>  CDATA text; child nodes
Wizard data.xwd (per parent template)                                         [from code]
  page type {menu, menuItem, hint, example, wiki, deprecated?, deprecatedLevel?}
    → field {type (~40 kinds incl. DataGrid, aibutton), label, optional, mandatory, condition, language?, deprecated?, flashonly?}
Tracking IDs                                                                   [from code]
  SCORM  urn:x-xerte:p-<page pos>:<ia pos>-<type>:<label text>
  xAPI   <play URL dir>/<template_id>/<page title | pos>[/<ia label | pos>]; grouping → context activity
```

- **Identity:** linkID is the only stable content ID. Copies keep it but record no lineage. Learner data keys on position and titles.
- **Versioning:** a draft/published file pair, plus ten rotating backups. No version reaches learner records.
- **Variants:** none.
  - The project language picks the player's UI file and seeds 468 per-page UI strings at creation. Switching language offers to reset them all, losing edits (forum, Apr 2025).
  - A Translate button calls a function the editor never loads (Claude's inference: unfinished).
- **Design context:** absent. The nearest hook is `grouping`, a site-wide label list sent as xAPI context. Adaptive Content pages average scores per grouping across projects. **Extends P-46**: keyed by label, not objective.

## 6. How it works

**AI:** returned page XML merges straight into the node after a confirm ("may override some of the content"). Context: the object or one node, plus an uploads corpus. Nothing marks generated content; the request log records cost, not provenance.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copy only |
| Updating a delivered course | Link and LTI update on publish; SCORM needs re-export |
| Localization and variants | One language; UI strings copied per page |
| Identity of items and records | linkID for navigation; tracking by position and title |
| How AI writes reach content | Direct merge after a confirm |
| How review binds to content | None; a lock file allows one editor |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Change | Variables live; UI strings are presets | One edit per value | Language switch wipes edits | Code; forum |
| AI role (added: release) | Separate opt-in line | Institutions can skip AI | Two lines to patch | Tracker; Bristol |
| Source | XML on the host's server | Readable | Hosts patch PHP | Durham; blog |

## 8. Reversals and removals

Checked: tags, v3 notes, 2015 mailing list, 2025–26 posts, wizard deprecations (no CHANGELOG).

- **Flash to HTML5 plus a licence change (beta 26 May 2015; v3.0 29 Jul 2015).**
  - Flash editing and delivery were dropped "to remove all dependencies on Flash Player".
  - GPL became Apache 2.0, to remove adoption barriers.
  - Twelve Flash or dead-service page types remain declared "no longer supported".
  - Cost: the Jmol page says "We cannot redistribute GPL components".
  
  **R-106.**
- **Undated consolidations:** four navigators were folded into a Multi-Navigator, and Show Graph was "superseded by the Adaptive content page".
- **R-10 re-verified:** Durham's stated reason is "security concerns and very low levels of use". It doesn't cite the May 2026 exploit.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1c | No CSS-like styling | Themes, a project stylesheet, per-variable classes | Code |
| 8 | Objectives unused | No objective field; groupings and AI prompts only | Code |

Nothing notable on the other rows (the Nov 24 rows hold).

## 10. Distribution and standing

Institution-hosted. Hosting got harder in 2026 (setup exploit, PHP advisory), and hosts upgrade on their own schedules (Cardiff yearly; Bristol skipped the AI line).

## 11. What users say

The 3.15 feedback thread is still unanswered.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:**
  - New: P-116.
  - Extends: P-06, P-50, P-46.
  - Confirms: R-18; P-35 (the code has no register).
- **Pitfalls:** stable IDs that reporting ignores; UI strings copied into content.
- **Feature scope:**
  - A deprecated state on component types · v1 · lets blocks retire without breaking courses.
  - Number formatting on term records · Later, designed for in v1.
- **ADR candidate:** tracking IDs derived from stable content IDs · Armature · strengthens the stable-IDs ADR.
- **Open questions:** new evidence for style propagation. New: should AI ship as a separate opt-in build?

## 13. Gaps

- No hands-on use: variables UI, backup restore and export contents unverified.
- Commit history and deprecation dates: GitHub API and ecosyste.ms blocked.
- Tracking IDs from code only; no package or LRS capture.
- AI backend (prompts, corpus) not read; whether 3.14 gets features unverified.

## 14. Sources

Opened 2026-12-01 (new), code (raw.githubusercontent.com, thexerteproject/xerteonlinetoolkits):
- [master readme.md](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/readme.md); [develop version.txt](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/develop/version.txt)
- [Nottingham wizard data.xwd (master)](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/parent_templates/Nottingham/wizards/en-GB/data.xwd) and [develop](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/develop/modules/xerte/parent_templates/Nottingham/wizards/en-GB/data.xwd)
- [setup/basic.sql](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/setup/basic.sql)
- [xAPI tracking](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/xAPI/xttracking_xapi.js); [SCORM 2004 tracking](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/scorm2004.3rd/xttracking_scorm2004.3rd.js); [SCORM 1.2 tracking](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/scorm1.2/xttracking_scorm1.2.js)
- [Player engine xenith.js](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/parent_templates/Nottingham/common_html5/js/xenith.js); [MCQ page model](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/parent_templates/Nottingham/models_html5/mcq.html); [ai-master.js](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/parent_templates/Nottingham/common_html5/js/ai-master.js)
- Editor: [tree.js](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/editor/js/tree.js), [toolbox.js](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/editor/js/toolbox.js) (and [develop](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/develop/editor/js/toolbox.js)), [data.js](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/editor/js/data.js), [application.js](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/editor/js/application.js), [upload.php](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/editor/upload.php), [edithtml.php](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/edithtml.php)
- [duplicate_template.php](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/duplicate_template.php); [template_library.php](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/website_code/php/template_library.php); [template_close.php](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/website_code/php/versioncontrol/template_close.php); [lti13_launch.php](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/lti13_launch.php)
- [language-config.xml](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/languages/language-config.xml); [engine_en-GB.xml](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/languages/engine_en-GB.xml); [wizard_en-GB.xml](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/languages/wizard_en-GB.xml)
- [Blank project data.xml](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/modules/xerte/templates/Nottingham/data.xml); [USER-FILES readme](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/USER-FILES/readme.txt); [blackround theme .info](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/themes/Nottingham/blackround/blackround.info)

Opened 2026-12-01 (new), web:
- [Xerte blog, news listing](https://www.xerte.org.uk/index.php/nl/news/blog/80-news)
- [Xerte 3.14 and 3.15: important security update (10 May 2026)](https://www.xerte.org.uk/index.php/nl/news/blog/80-news/364-xerte-3-14-and-3-15-important-security-update)
- [Xerte community website online again (29 Jul 2026)](https://www.xerte.org.uk/index.php/nl/news/blog/80-news/366-xerte-community-website-online-again)
- [Join us at the Xerte Conference 2026 (16 Oct 2026)](https://www.xerte.org.uk/index.php/nl/news/blog/80-news/367-join-us-at-the-xerte-conference-2026)
- [AI impact on website security (28 Oct 2026)](https://www.xerte.org.uk/index.php/nl/news/blog/80-news/368-ai-impact-on-website-security)
- [Xerte Conference 2026 is nearly upon us (10 Nov 2026)](https://www.xerte.org.uk/index.php/nl/news/blog/80-news/369-xerte-conference-2026)
- [Xerte Online Toolkits v3 is out (blog, undated)](https://www.xerte.org.uk/index.php/en/blog/80-news/252-xerte-online-toolkits-v3-is-out)
- [Mailing list: Xerte Online Toolkits v3.1 (17 Dec 2015)](https://lists.nottingham.ac.uk/pipermail/xerte/2015-December/018136.html)
- [releasealert.dev: xerteonlinetoolkits releases, page 1](https://releasealert.dev/github/thexerteproject/xerteonlinetoolkits) and [page 2](https://releasealert.dev/github/thexerteproject/xerteonlinetoolkits?page=2)
- [Forum: Changing system generated text into Welsh (Apr 2025)](https://xerte.org.uk/index.php/en/forum/bugs-and-issues/3490-changing-system-generated-text-into-welsh)
- [Forum: Translation tool (Jul 2021)](https://www.xerte.org.uk/index.php/en/forum/wish-list/2582-translation-tool)
- [Forum: XerteTrans (Oct 2017)](https://xerte.org.uk/index.php/en/forum/general-chat/1383-xertetrans)
- [University of Bristol: Xerte (Digital Education)](https://bristol.ac.uk/digital-education/tools/xerte)
- [Bristol: Xerte now available (28 Oct 2025)](https://blackboard.blogs.bristol.ac.uk/2025/10/28/xerte-now-available)
- [Bristol: Xerte downtime 7 January 2026 (upgrade to 3.14)](https://blackboard.blogs.bristol.ac.uk/2025/12/01/xerte-downtime-7th-january-2026)
- [Cardiff University status: Xerte upgrade maintenance (24 Apr 2025)](https://status.cardiff.ac.uk/incidents/sm8qdyppnm6m)
- [Bath Teaching Hub: Xerte, how to use it (updated Sep 2024)](https://teachinghub.bath.ac.uk/guide/xerte-how-to-use-it/)

Re-opened and re-verified 2026-12-01 (first opened 2026-11-24): [GitHub repo page](https://github.com/thexerteproject/xerteonlinetoolkits); [master version.txt](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/version.txt); [develop readme.md](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/develop/readme.md); [Xerte 3.15 released](https://xerte.org.uk/index.php/en/news/blog/80-news/360-happy-new-year); [Release notes listing](https://www.xerte.org.uk/index.php/nl/getting-started-menu/showcase-manuals/item/25-xerte-release-notes); [v3 release notes PDF](https://www.xerte.org.uk/jdownloads/Xerte%20Online%20Toolkits/v3ReleaseNotes.pdf); [Forum: 3.15 feedback](https://xerte.org.uk/index.php/en/forum/wish-list/3626-what-do-you-think-about-our-latest-xerte-3-15-assistant-ai-release); [Xerte: Accessibility](https://xerte.org.uk/index.php/en/main-pages/accessibility); [Nottingham accessibility statement for Xerte](https://nottingham.ac.uk/utilities/accessibility/xerte.aspx); [Durham help guides: Xerte](https://helpguides.webspace.durham.ac.uk/?p=177).

Opened 2026-11-24 (Nov 24 review, kept): [GitHub releases page](https://github.com/thexerteproject/xerteonlinetoolkits/releases); [composer.json](https://raw.githubusercontent.com/thexerteproject/xerteonlinetoolkits/master/composer.json); [The Xerte Project home](https://xerte.org.uk); [Ease of Use](https://xerte.org.uk/index.php/en/main-pages/ease-of-use); [AI in Xerte](https://www.xerte.org.uk/index.php/en/news/blog/80-news/359-ai-in-xerte-coming-soon); [Xerte 3.14 released](https://www.xerte.org.uk/index.php/en/news/blog/80-news/354-xerte-3-14-released); [Forum: v3.15 image search and help tool](https://xerte.org.uk/index.php/en/forum/general-chat/3650-xerte-v3-15-and-image-search-and-help-tool); [Forum: SCORM 1.2 not available anymore](https://www.xerte.org.uk/index.php/nl/forum/bugs-and-issues/3418-scorm-1-2-not-available-anymore); [LTI, xAPI and Xerte (video post)](https://xerte.org.uk/index.php/nl/news/blog/158-videos/329-lti-xapi-xerte-tom-reijnders); [Apereo: Xerte v3.14](https://www.apereo.org/news/2025/xerte-v314); [Nottingham: The Xerte Project](https://www.nottingham.ac.uk/xerte/toolkits.htm); [Nottingham Learning Technology blog, Feb 2025](https://blogs.nottingham.ac.uk/learningtechnology/?p=2955); [Edinburgh: It's Good To Share (2019)](https://open.ed.ac.uk/?p=3754); [Bath Teaching Hub: Xerte, multiple (formative)](https://teachinghub.bath.ac.uk/?p=5852054); [Bristol: Xerte upgrade successful (2024)](https://blackboard.blogs.bristol.ac.uk/2024/06/12/xerte-upgrade-successful-6); [York IT Services: Xerte](https://www.york.ac.uk/it-services/tools/xerte/).

Failed: GitHub API tree and codeload (403, repository not enabled for this session); GitHub commits page (robots disallowed); commits and tags Atom feeds (403); repos.ecosyste.ms (403, proxy refused).
