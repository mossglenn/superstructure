Snapshot as of 2026-11-30. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#549325a0-2997

# Review: Dozuki

Dozuki (Dozuki, Mountain View, Calif.; founded 2011 as an iFixit spin-off; now sold as a "Connected Worker Platform") · as of 2026-11-30 · reviewer: Claude · depth: Light · tool type: 14. Performance support and digital adoption (third review of the type, after Whatfix and WalkMe; the type's sign-off test) · basis: desk research (help center, the platform's API v2.0 reference (vendor-authored, served from the University of Maryland's Dozuki site, so vendor docs on a customer domain, not independent), product blog, iFixit help pages on the shared platform); hands-on: no; Amos's notes: no · 27 pages opened by the drafter, about 30 more opens by the verifier · evidence tier: B (primary help and API docs; independent evidence limited to G2's summary, no dated reviews)

**Expected idea:** Versioned frontline work instructions with sign-off · **Held?** yes, and further than expected: approval is bound to a pending release, and the publisher's Major/Minor label on that release decides both the approval route and, per course stage, whose training it invalidates. Part 11 is addressed in marketing, not in the help: the work-instructions page advertises "Title 11 compliant electronic signatures" (sic), and the Security page has a "Software validation and 21 CFR Part 11" section offering a validation program while leaving the Part 11 evaluation to the customer (vendor says, undated; no explicit compliance claim). Nothing links guides to objectives. · **Matches queue description?** yes

## 1. What's different here

1. **One release label routes approval and invalidates training (Extends P-42; retagged by the verifier from New: P-42 already holds an author-declared impact class that decides what happens to learner state (LiaScript), and type 13's Kuali declares a change class that routes approval. New here: a per-course-stage policy that reads the class, and one label driving both).** Edits go to "Head"; publishing creates a release with title, date, release notes and a **Major/Minor** choice (vendor says). A guide can carry a separate approval process per class, or one class only, so the other publishes unapproved. Each course stage then has an invalidation setting: None, All Releases or Major Releases. When a release of that class publishes, completions of that stage become invalid and the learner must complete a new work log session on the guide (vendor says, How to Create a Course help). The API names the field `strictness` ("major", "minor" or null) on the course stage (from API docs; the rules themselves aren't defined there). So "who must retrain" is answered by a declared class plus a per-course policy, not computed from the change. Whatfix and WalkMe have neither half. Unlike P-42 and P-67, one declaration drives both approval and training validity (Claude's reading).
2. **Training periods: learners train on the approved release before it reaches the floor (New, P-101).** The window between approval and publication can be zero, end on a set date, or last a fixed number of days. During it, Guides show the old release for work while Courses serve the new one (vendor says, undated post). The releases API now carries separate `creation_date`, `scheduled_date` and `publish_date` (section 8); it exposes no approval timestamp, so the window's start isn't readable from the release (from API post). Claude's inference: two pointers (current for work, current for training) over one release record, which no reviewed tool has.
3. **Approval is bound to a specific release, reviewed change by change (Extends P-18; a type-14 "usually missing" item found shipped).** An approval process has up to 10 ordered stages, each a user or a team (for a team, a required number of signers); stage two signs only after stage one; only Admins create and assign processes (vendor says, iFixit help on the shared platform). The reviewer must mark every change reviewed, can leave stage notes, and re-enters their password before Approve or Reject. Rejection requires notes and closes the release for good (kept in History); final approval publishes it now or at its scheduled date (vendor says). Wikis gained approvals c. Aug 2022 (undated post; date from screenshot filenames). Undocumented: Head edits during a pending release. Part 11: see the header; the validation program is marketing-level, with no help article on how signatures meet Part 11.
4. **Prerequisite guides pinned by release or floating (Extends P-84).** A guide's `prerequisite_releases` lists guide ID plus `releaseid`, where null means "always use the most recent release"; prerequisite steps are inlined in the guide by default (from API docs).

**Most instructive failure:** translation sits outside version control. With version control on, guides are machine-translated at view time (Google Translate plus a term × language glossary), not translated manually (vendor says: MT instead of manual translation under version control, answer 65636; Google Translate and a human-translation project promised for an undated "fall", answer 65026, status unverified). Translations can't go stale, but none is ever reviewed or approved, so non-English operators work from unsigned text (Claude's inference).

*If Dozuki disappeared, the lost idea would be:* a declared release class that both picks the approval route and decides whose training expires.

## 2. Snapshot

Dozuki began in April 2012 as iFixit's step-guide platform sold to companies. It is now marketed to manufacturers as a connected worker platform: work instructions, courses ("Learning Pathways"), skills matrix, work-order sign-offs and Forge AI (28 Sep 2026).

## 3. Baseline check

| Baseline item (type 14, provisional) | Present / partial / missing | Note |
|---|---|---|
| Guides by recording a process | Partial | Step editor; CreatorPro AI turns frontline video into instructions (vendor says, Sep 2026) |
| Anchoring to interface elements | Missing (n/a) | Work instructions for physical work, no overlay |
| Analytics plus failure report; failure detection, repair, runtime staging | Partial / n/a | Training analytics only; nothing anchored |
| A step before Production; version per save/restore | Present | Head vs. released; revert from History; scheduled release |
| Machine translation with fallback | Present | View-time MT; API returns 404 when `langid` is omitted and no default-language version exists; `useSourceLang` returns the source language |
| SCORM/xAPI export | Not found | Courses are internal; External Course stages link out |
| Simulations | Missing | |

**"Usually missing" found:** approval bound to a revision (release-level); version diff (partial: per-change before/after in approval requests); links to competencies (partial: skills matrix, no objective records). Lens: depth on versioning and sign-off; anchoring n/a. Deployment: SaaS, OnPrem, PrivateCloud; quote-based.

## 5. Data model

Built from the platform's API v2.0 reference (vendor-authored; read on the University of Maryland's Dozuki site, examples on ifixit.com) and help pages; "from API docs" means documented in that reference, not observed in API calls; keys partly inferred.

```
Guide {guideid, guide_revisionid (revisionid deprecated), langid, locale,      -- from API docs
       title, type, steps[], prerequisites[], prerequisite_releases[{guideid,
       releaseid|null=latest}], work_log_enabled, number_of_dependent_guides,
       patrol_threshold, published_date}
  GET ?released (feature-release-versions) | ?unpatrolled | ?langid |          -- from API docs
      ?machineTranslateLangid ; PATCH ?revisionid=                             -- (concurrency use inferred)
  Step {stepid, orderby, revisionid, title, lines[], media}                    -- from API docs
       per-step history at /Guide/history/step/{guideid}/{stepid}              -- inferred from URL/UI
    Line {lineid (null in samples), text_raw, bullet, level}                   -- from API docs
Release {releaseid, title, major|minor, notes, creation_date,                  -- documented; dates from API post;
         scheduled_date, publish_date, approval state}                        -- no approval timestamp documented
ApprovalProcess {name, stages[≤10]{user|team, signers n}, multiStage?,         -- documented
                 default?} ; Guide → {majorProcess?, minorProcess?}
ApprovalRequest {release, stage, changes[]{reviewed}, notes, decision,         -- documented
                 password-verified}
Course (wiki namespace COURSE) {wikiid, revisionid, langid, stages[]}          -- from API docs
  Stage {course_stageid, docid, doctype=guide, orderby, strictness             -- from API docs
         major|minor|null, frequency_quantity, frequency_unit}
  Assignee {userid, course_assignmentid, completionTotal}                      -- from API docs
StageSignoff (trainer assessment) ; TeamSignoff (work-order step, by team)     -- documented
Glossary {term × language}                                                     -- documented
```

- **Enables:** "what changed, who signed, who must retrain" answered from one release record.
- **Identity:** steps have IDs with their own history; order is positional; lines have no working ID. The API shows no release ID on completions (a product mock-up shows "Revision 12" on a qualification).
- **Prevents:** invalidation finer than class × stage.
- **Design context:** no objective field; nearest hooks are course stages and the skills matrix.

## 6. How it works

| Mechanism | This tool's answer |
|---|---|
| Updating delivered content | Release publishes to Guides; training period can serve it to Courses first |
| Localization | View-time machine translation plus glossary; no stored, reviewed translations under version control |
| Identity | guideid, stepid, releaseid; lines positional |
| How sign-off binds | Approval request on a release; password re-entry; rejection closes the release |

Execution sign-off is separate: a Team Signoff gates a step in a work order (password-verified). A separate Periodic Review feature reminds assigned authors of due reviews, with an admin dashboard of due and overdue reviews (vendor staff answer 65702; not researched further). Forge AI: the launch release says only that "existing permissions govern access"; no approval gate on AI writes is documented (vendor says, 28 Sep 2026).

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Retraining trigger: computed ↔ declared | Declared Major/Minor + course policy | Simple, auditable | A mislabel retrains everyone or no one | Create a Course help |
| Release: approve = publish ↔ approve then train | Both (training period) | Operators trained before go-live | Two "current" versions to explain | Training Periods post |
| Translation: stored ↔ generated | Generated at view | Never stale | Never reviewed | Support answer |

## 8. Reversals and removals

- **Review moved into the guide (7 Jan, year not stated; 2020 inferred from the post's Dec 2019 URL slug):** in-line per-change review with before/after (vendor says), under the heading "A New Level of Confidence". Not a removal.
- **`release_date` deprecated** in the releases API, split into `scheduled_date`, `creation_date` and `publish_date`; `publish_date` now stays null until publication (undated). Vendor's reason: the field "was updated with several dates during approval and publishing", confusing API users, as part of integration work. Lesson (Claude's read): one "release date" can't hold created, scheduled and live once release and publication are separated; the tie to training periods is Claude's inference, not stated.
- **Repositioning:** "a new way to publish manuals" (18 Apr 2012) to "Connected Worker Platform" (2026); shift date not found. Checked: product blog, version control help, release API post.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | Releases with notes, class, revert, scheduled publish | Version Control help |
| 6 | Review reverse-engineers thinking | Release notes plus per-change review | Approval request help |
| 8 | Objectives unused | None stored; training tied to procedures and roles | Learning Pathways page |

Core idea (localization): machine translation with a term × language glossary is the only path under version control. Nothing notable on: 1b–1g, 2–5, 7, 9, 10.

## 10. Distribution and standing

Direct sales to manufacturers; partnerships with TWI Institute and Innovapptive. G2 4.4/5 (210 reviews, updated 4 Nov 2026).

G2's summary asks for richer step media, bulk updates, better quizzes and report export; approvals aren't mentioned.

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-101; extends P-42, P-18, P-84.
- **Pitfalls:** one coarse class for retraining; translations outside the approval chain.
- **Feature scope:** release class plus per-assignment invalidation policy · Later, designed for in v1.
- **ADR candidate:** release record (class, notes, approval, dates) read by training validity · Armature.

## 13. Gaps

No hands-on use. Unverified: Head edits during a pending release; release ID on completions; how Dozuki's signatures meet Part 11 (marketing claims only; the e-signature video page makes no claim); skills matrix schema; release endpoint fields; human translation; Periodic Review. iFixit's API doc was robots-blocked and Dozuki's own apidocs.dozuki.com failed to load; the same vendor reference served from the University of Maryland's Dozuki site was used. Several posts undated.

## 14. Sources

All accessed 2026-11-30.
- [Version Control Management Page (iFixit help, shared platform)](https://www.ifixit.com/Help/Version_Control_Management_Page)
- [Approvals Processes (iFixit help, shared platform)](https://www.ifixit.com/Help/Approvals_Processes)
- [How to Review an Approval Request](https://help.dozuki.com/Guide/How+to+Review+an+Approval+Request/6484)
- [Team Signoff](https://help.dozuki.com/Guide/Team+Signoff/6776)
- [Version control upgrade (blog, Dec 2019)](https://www.dozuki.com/blog/version-control-upgrade-122019)
- [Feature launch: Approvals for Wikis](https://www.dozuki.com/product-blog/feature-launch-approvals-for-wikis)
- [Courses: Introducing Training Periods](https://dozuki.com/product-blog/courses-introducing-training-periods)
- [Updates to the Releases API endpoint](https://www.dozuki.com/product-blog/updates-to-the-releases-api-endpoint)
- [Courses category](https://help.dozuki.com/c/Courses); [How to Create a Course](https://dozuki.dozuki.com/Guide/How+to+Create+a+Course/6721?lang=en); [How to Request a Signoff on a Trainer Assessment](https://help.dozuki.com/Guide/How+to+Request+a+Signoff+on+a+Trainer+Assessment/6812)
- [Answers: Can the system prompt a user to review a guide](https://help.dozuki.com/Answers/View/65702/Can+the+system+prompt+a+user+to+review+a+guide)
- [Work instructions solution page ("Title 11 compliant electronic signatures")](https://www.dozuki.com/solutions/need/work-instructions); [Security: Software validation and 21 CFR Part 11](https://www.dozuki.com/features/security); [Video: Collecting E-Signatures in Dozuki](https://www.dozuki.com/product-blog/video-collecting-e-signatures-in-dozuki) (verifier)
- [API v2.0 doc index (vendor reference served from the University of Maryland's Dozuki site)](https://dozuki.umd.edu/api/2.0/doc/), [Guides](https://dozuki.umd.edu/api/2.0/doc/Guides), [Courses](https://dozuki.umd.edu/api/2.0/doc/Courses)
- [iFixit step history example](https://ifixit.com/Guide/history/step/599/3148); [iFixit Guide History](https://about.ifixit.com/c/Guide_History)
- [Answers: Manual guide translation with version control](https://dozuki.dozuki.com/Answers/View/65636/Manual+guide+translation+with+version+control); [How to Machine Translate a Guide](https://help.dozuki.com/Guide/How+to+Machine+Translate+a+Guide/6502); [Translation Glossary (iFixit)](https://about.ifixit.com/Help/Translation_Glossary); [Answers: Can guides be viewed in multiple languages](https://help.dozuki.com/Answers/View/65026/Can+guides+be+viewed+in+multiple+languages)
- [Connected Worker Platform overview](https://www.dozuki.com/dozuki-connected-worker-platform-overview); [Digital Learning Pathways](https://www.dozuki.com/operational-training); [About us](https://www.dozuki.com/about-us); [Product blog](https://www.dozuki.com/product-blog)
- [Dozuki names Jerry Dolinsky CEO](https://www.dozuki.com/blog/dozuki-names-enterprise-software-veteran-jerry-dolinsky-as-ceo); [Forge AI launch (PR Newswire via Webull, 28 Sep 2026)](https://www.webull.com/news/15655768091264000)
- [Announcing Dozuki (iFixit, 18 Apr 2012)](https://www.ifixit.com/News/2306/announcing-dozuki)
- [What the doc ordered (Dozuki blog)](https://dozuki.com/blog/what-the-doc-ordered-better-performance-in-medical-manufacturing)
- [G2: Dozuki reviews](https://g2.com/products/dozuki/reviews)

Failed: iFixit API 2.0 doc (robots-disallowed); UMD Approvals and Translation Glossary pages (login wall).

