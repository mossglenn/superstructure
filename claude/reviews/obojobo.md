Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#59b050bd-8da2

# Review: Obojobo Next

Obojobo Next by UCF Open (Center for Distributed Learning, University of Central Florida) · as of 2026-11-27 (originally reviewed 2026-11-25; backfilled to template v2 2026-11-27) · reviewer: Claude · depth: Light · tool type: 3. Courseware platforms · basis: desk research and source code; hands-on no; Amos's notes no · sources opened: 40 (21 from the original review, 19 new) · evidence tier: B (code, project docs and release notes; no independent evaluation found)

**Expected idea:** UCF's open course-content platform, "easy for beginners, powerful for researchers"; a university-built model. · **Held?** partly: the research side shrank (Caliper events removed in v14.0.0, Dec 2021) and the beginner side rests on docs five majors old · **Matches queue description?** yes

## 1. What's different here

- **Evidence reuse gated on the identical revision (New, P-68).** A placement can allow a learner to import their best score on the same module from another LMS placement. The server refuses unless the score is the learner's own, for the same draft and the same content revision (`draft_content_id`), and no attempt exists yet in the new placement. The imported attempt and score are new rows flagged `is_imported`, pointing to the originals (from code: `attempt-import.js`, `assessment-score.js`, migrations 7 Nov 2019). Use case: one library tutorial assigned in many courses. Contrast P-56 (exemption by objective, not revision).
- **What a content change does to learners (Extends P-38).** Each launch pins a new visit to the newest revision. An in-progress attempt begun on an older revision is invalidated on resume or submit, with an event. Completed older-revision attempts still count toward attempt limits, and attempt review renders the revision attempted (from code: `visit.js`, `attempt-resume.js`, `attempt-end.js`).
- **Text view without stable IDs (Extends P-41, limit; overturns the 25 Nov review).** The XML editor reloads stored XML as written. If IDs were omitted, every XML-editor save regenerates every node ID, so the `question_id` and `assessment_id` that responses and scores key on change between revisions (from code: `drafts.js`, `xml-to-draft-object.js` with `generateIds=true`). "Stable IDs after save" holds only for visual and JSON saves.
- **Instructive failure: the objective frame dropped, then back as inert tags (R-39).** Classic required one objective (task, conditions, criteria) per learning object, inside a fixed Objective, Content, Practice, Assessment frame (Classic site, ©2010). Next "drops the requirement" (migration guide, 14 Dec 2020). Objectives returned in v15.1.0 (14 Dec 2022) as optional tags that nothing in v17.1.0 reads (code search of all packages and the compiled viewer, 2026-11-27).

## 2. Snapshot

An AGPL, self-hosted content engine. Modules run inside an LMS through LTI 1.1 with score passback. Used in practice only at UCF.

## 3. Baseline check

| Baseline item | Status | Note |
|---|---|---|
| Fixed content hierarchy | Present | Module → Content/Assessment → Page → chunk |
| Hosted or LTI delivery with passback | Present | LTI 1.1 only |
| Open, exportable source | Present | XML/JSON |
| Banks with selection rules; attempt policies | Present | `random-unseen`, pass/fail results |
| Learner analytics | Present | Stats page; Caliper removed (R-40) |

Usually missing here too: SCORM, rationale, revision-bound review; docs lag code. Beyond baseline: section 1 items. No type-3 lens.

## 4. Facts

- **Maturity:** Classic was in use from 2008 (64,500 users and 300,000 assessments by 2013, per UCF News). Next has been on npm since Feb 2019. The last release is still 17.1.0, from 22 Mar 2024 (re-verified 2026-11-27). The editor is pinned to Slate 0.57.2 (Slate's latest is 0.147.4, Oct 2026), with React 16 and Node ^18.16 (Node 18 reached end of life in Apr 2025).

## 5. Data model

From code (npm 17.1.0 tarballs: express, repository, sections-assessment, document-engine, both parsers) unless marked.

```
drafts            {id uuid, user_id, created_at, deleted}
drafts_content    {id uuid, draft_id, created_at, user_id, content jsonb, xml text|null}  -- one row per save
  content = OboNode {id, type, content{title, triggers[], objectives[], ...}, children[]}  -- documented + code
  Module.content.objectives[] = {objectiveId uuid, objectiveLabel, description}           -- v15.1.0
  node.content.objectives[]   = [{objectiveId, ...}]                                       -- tags, read by nothing
drafts_metadata   {draft_id, key: 'copied' -> source draft_id | 'read_only', value}
repository_map_user_to_draft {user_id, draft_id, access_level 1 full | 2 partial | 3 minimal}
visits            {id, user_id, draft_id, draft_content_id, resource_link_id, launch_id,
                   is_active, is_preview, score_importable}
attempts          {id, user_id, draft_id, draft_content_id, assessment_id (node id), resource_link_id,
                   state jsonb {chosen[], invalid}, result, is_preview, is_imported, imported_attempt_id}
attempts_question_responses {attempt_id, assessment_id, question_id (node id), score, response jsonb}
assessment_scores {id, user_id, draft_id, draft_content_id, assessment_id, attempt_id, score,
                   score_details, is_imported, imported_assessment_score_id}
lti_assessment_scores {assessment_score_id, launch_id, score_sent, status (11-value enum), status_details}
events            {action, draft_id, content_id, visit_id, is_preview, payload, version}
```

- **Identity:** drafts and revisions have UUIDs. Node IDs are strings, either generated UUIDs or written by hand (the template uses `my-assessment`). Visual and JSON saves keep them; id-less XML saves regenerate them.
- **Copies:** a copy regenerates UUID-form node IDs by global string replace, which also rewrites trigger references. Hand-written and objective IDs survive. Lineage is draft-level only (`copied`), with no node ID map. Syncing a read-only copy (v17.0.0, Sep 2023) overwrites it without remapping, so node IDs revert to the original's. Claude's inference: attempts keyed to the copy's old `assessment_id` stop matching after a sync.
- **Versioning:** a revision per save. Visits, attempts and scores carry it; attempt history filters by draft, assessment node and placement, not by revision.
- **Design context:** module objective records with UUIDs. Node tags reference them, and the editor also copies label and description onto each tag (whether renames reach those copies is unverified). Nothing reads them. The nearest hook is `question_id` on responses.

## 6. How it works

Unchanged from the original review except checks: duplicate node IDs and invalid numeric settings block saves. No AI (2026-11-27).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copy; read-only copies resynced wholesale |
| Updating a delivered course | Next launch gets the newest revision; stale attempts invalidated |
| Localization, AI writes, sign-off | None |
| Identity of items and records | Node ID strings; regenerated on copy and on id-less XML save |

## 7. Design tensions

- **Structure:** moved from an imposed frame (Classic) to a free tree (Next). This gained freedom and a mobile layout; it cost objectives, which became optional and then inert.
- **Surface:** visual, XML and JSON views keep text as written, but IDs churn when the text omits them.
- **Reuse:** copy with wholesale resync loses local edits and node identity.
- **Delivery:** live and revision-pinned, so evidence is tied to what learners saw, at the cost of discarding in-progress attempts.

## 8. Reversals and removals

- **R-39:** the required objective and four-part frame were dropped for Next (guide, 14 Dec 2020: "drops the requirement", for simplicity and a "more mobile friendly" layout). Objectives came back as optional, unread tags (v15.1.0, 14 Dec 2022). Claude's read: required structure removed without a payoff, then re-added without readers.
- **R-40:** Caliper event generation was removed in v14.0.0 (14 Dec 2021, #1908), and `caliper_store` was dropped (migration of 10 Sep 2021). No reason found. Claude's read: the research platform lost its standard event export.
- **R-41:** Classic's per-semester instances were removed. The guide warns that Next updates "go live immediately" and "risk breaking existing content". Read-only copies with Synchronize (v17.0.0, 13 Sep 2023) partly restore staging, but without identity mapping.
- **Minor:** "last attempt" and "average" scoring dropped as "rarely used" (guide); `nav:goto` lock default flipped back (v14.1.0, Feb 2022).

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | A revision per save; learner records pinned to revisions | Migrations |
| 8 | Objectives unused | Stored with UUIDs, read by nothing | Code search |

Nothing notable on the rest (see the original table).

## 10. Distribution and standing

Institution-hosted at UCF; no other deployment found (2026-11-27).

## 11. What users say

Skipped (Light; nothing new found).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-68; P-38, P-41 and P-01 extended.
- **Pitfalls:** unread tags, wholesale resync, stale docs, server-bound delivery (kept). NEW: IDs generated from a text form that doesn't write them back; copies without node lineage.
- **Feature scope:** declarative attempt and scoring policy · Later, designed for in v1 · kept. NEW: evidence reuse across placements only on an identical revision · Later, designed for in v1 · cheap once records carry the revision. NEW: generated IDs written back into the text form on save · v1 · protects learner-data identity.
- **ADR candidates:** text-form fidelity · Tool · kept, now with the ID write-back cost. NEW: node-level copy lineage (old-to-new ID map) · Armature · lets sync merge and evidence follow. NEW: in-progress learner work when content changes (invalidate, finish on old revision, migrate) · Tool · extends the delivered-version policy candidate.
- **Open questions:** evidence for shared-copy sync (sync reverts identities) and objective containment vs. linking (Classic contained; Next tags).

## 13. Gaps

No hands-on access. Last commit date unknown (repo pages unreadable). Untraced: Caliper removal reason, LMS passback on score import, objective rename propagation. No independent evaluation or non-UCF deployment found.

## 14. Sources

Original review (accessed 2026-11-25):
- [Obojobo README (raw, master)](https://raw.githubusercontent.com/ucfopen/Obojobo/master/README.md), accessed 2026-11-25
- [Obojobo package.json (raw, master)](https://raw.githubusercontent.com/ucfopen/Obojobo/master/package.json), accessed 2026-11-25; re-opened 2026-11-27
- [Obojobo lerna.json (raw, master)](https://raw.githubusercontent.com/ucfopen/Obojobo/master/lerna.json), accessed 2026-11-25; re-opened 2026-11-27
- [Obojobo LICENSE (raw, master)](https://raw.githubusercontent.com/ucfopen/Obojobo/master/LICENSE), accessed 2026-11-25
- [npm registry: obojobo-express (release history)](https://registry.npmjs.org/obojobo-express), accessed 2026-11-25; re-verified 2026-11-27
- [npm package obojobo-express 17.1.0](https://registry.npmjs.org/obojobo-express/-/obojobo-express-17.1.0.tgz), accessed 2026-11-25; re-read 2026-11-27
- [npm package obojobo-document-engine 17.1.0](https://registry.npmjs.org/obojobo-document-engine/-/obojobo-document-engine-17.1.0.tgz), accessed 2026-11-25; re-read 2026-11-27
- [npm package obojobo-repository 17.1.0](https://registry.npmjs.org/obojobo-repository/-/obojobo-repository-17.1.0.tgz), accessed 2026-11-25; re-read 2026-11-27
- [Obojobo Docs home](https://ucfopen.github.io/Obojobo-Docs/), accessed 2026-11-25
- [OboNode Structure (v12.1.0)](https://ucfopen.github.io/Obojobo-Docs/releases/v12.1.0/developers/), accessed 2026-11-25
- [Writing Your First Obojobo Document (v12.1.0)](https://ucfopen.github.io/Obojobo-Docs/releases/v12.1.0/authors/), accessed 2026-11-25
- [Assessment Scoring (v12.1.0)](https://ucfopen.github.io/Obojobo-Docs/releases/v12.1.0/authors/assessment_scoring.html), accessed 2026-11-25
- [Variables (v12.1.0)](https://ucfopen.github.io/Obojobo-Docs/releases/v12.1.0/authors/variables.html), accessed 2026-11-25
- [QuestionBank node (v12.1.0)](https://ucfopen.github.io/Obojobo-Docs/releases/v12.1.0/developers/obo_nodes/question_bank.html), accessed 2026-11-25
- [Caliper Event Reference (v12.1.0)](https://ucfopen.github.io/Obojobo-Docs/releases/v12.1.0/developers/events/caliper_events.html), accessed 2026-11-25
- [Published Research Using Obojobo Next (wiki)](https://github.com/ucfopen/Obojobo/wiki/Published-Research-Using-Obojobo-Next), accessed 2026-11-25
- [Obojobo (UCF Center for Distributed Learning)](https://cdl.ucf.edu/obojobo/), accessed 2026-11-25; re-opened 2026-11-27
- [Faculty support: information literacy modules (UCF Libraries, June 2020)](https://library.ucf.edu/news/faculty-support-information-literacy-modules-2020/), accessed 2026-11-25
- [UCF Division of Digital Learning Annual Report (2023)](https://digitallearning.ucf.edu/wp-content/uploads/2023/01/DDL-Annual-Report_Digital.pdf), accessed 2026-11-25
- [Obojobo Next: The Future of Course Content](https://next.obojobo.ucf.edu/), accessed 2026-11-25; re-opened 2026-11-27
- [Obojobo Features (Classic site, c. 2010)](https://obojobo.ucf.edu/index.html%3Fp=33.html), accessed 2026-11-25

New in this backfill (accessed 2026-11-27):
- [npm package obojobo-sections-assessment 17.1.0 (attempts, scores, import, invalidation, migrations)](https://registry.npmjs.org/obojobo-sections-assessment/-/obojobo-sections-assessment-17.1.0.tgz)
- [npm package obojobo-document-xml-parser 17.1.0 (ID generation, objectives parser)](https://registry.npmjs.org/obojobo-document-xml-parser/-/obojobo-document-xml-parser-17.1.0.tgz)
- [npm package obojobo-document-json-parser 17.1.0](https://registry.npmjs.org/obojobo-document-json-parser/-/obojobo-document-json-parser-17.1.0.tgz)
- [npm package obojobo-chunks-question-bank 17.1.0](https://registry.npmjs.org/obojobo-chunks-question-bank/-/obojobo-chunks-question-bank-17.1.0.tgz)
- [npm package obojobo-modules-module 17.1.0](https://registry.npmjs.org/obojobo-modules-module/-/obojobo-modules-module-17.1.0.tgz)
- [npm package obojobo-lib-utils 17.1.0](https://registry.npmjs.org/obojobo-lib-utils/-/obojobo-lib-utils-17.1.0.tgz)
- [npm registry: slate (version history)](https://registry.npmjs.org/slate)
- [Obojobo-Docs README (raw)](https://raw.githubusercontent.com/ucfopen/Obojobo-Docs/master/README.md)
- [Obojobo-Docs gh-pages index (raw)](https://raw.githubusercontent.com/ucfopen/Obojobo-Docs/gh-pages/index.html)
- [Releases: ucfopen/Obojobo (v13.1.0 to v17.1.0 notes, via GitHub redirect mirror)](https://github-redirect.dependabot.com/ucfopen/Obojobo/releases)
- [Releases & Deploying (Obojobo wiki, edited Dec 2021)](https://github.com/ucfopen/Obojobo/wiki/Releases-&-Deploying)
- [Obojobo Classic to Obojobo Next Migration Guide (wiki mirror, edited 14 Dec 2020)](https://worker-github.shheric.workers.dev/ucfopen/Obojobo/wiki/Obojobo-Classic-to-Obojobo-Next-Migration-Guide)
- [Learning Objects (Obojobo Classic site, ©2010)](https://obojobo.ucf.edu/index.html%3Fp=54.html)
- [Building Assessments (Obojobo Classic site)](https://obojobo.ucf.edu/index.html%3Fp=280.html)
- [Version History (Obojobo Classic site, 2009–2011)](https://obojobo.ucf.edu/category/version-history/index.html)
- [UCF's Obojobo instructional network wins national recognition (UCF News, 2013)](https://ucf.edu/news/ucfs-obojobo-instructional-network-wins-national-recognition)
- [UCF Information Literacy: faculty posts archive (2010–2013)](https://infolit.ucf.edu/category/faculty/)
- [Designing Instruction with Learning Objects (Hamel and Ryan-Jones, IJET, 2002; opened, not about Obojobo)](https://ascilite.org/archived-journals/ijet/v3n1/hamel/index.html)
- [UCF iLab Team 6 Project Details (2024; opened, no mention of Obojobo)](https://digitallearning.ucf.edu/ilab/wp-content/uploads/2024/05/Team-6_Project-Details.pdf)

Failed: academia.edu "Practical Guidelines for Learning Object Granularity" (client error); repos.ecosyste.ms API (no JSON returned); GitHub repo page via mirror (no metrics shown); raw CHANGELOG paths (404, none exist).
