Snapshot as of 2026-12-07. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#8703fb45-8fb5

# Review: WeVideo Interactivity (formerly PlayPosit)

WeVideo Interactivity (WeVideo Inc., Mountain View CA; PlayPosit acquired 16 Aug 2022) · as of 2026-12-07 · reviewer Claude · **Light** · tool type: **18. Interactive video and immersive (proposed)**; adjacent to types 7 and 12 · basis: desk research (vendor help center, vendor developer docs, release notes, institution guides), hands-on no, Amos's notes no · 32 pages opened · **evidence tier: A** for the migration and the reported-data contract (vendor developer docs plus help center plus six institution guides); B for the content model (help pages plus API payloads, no export file); independent reviews are thin

**Expected idea:** Branched video interactions with LMS gradebook analytics, and what the PlayPosit-to-WeVideo merger kept or removed. · **Held?** Partly. Branching is a plain timestamp seek, and it works only if skip prevention is switched off. The gradebook link is one total score per placement. The stronger finding is a vendor-published classification of post-assignment edits by grade impact, with in-place rescoring of stored attempts. The merger kept content and learner data but removed several things. · **Matches queue description?** Yes. One correction: the "summer 2026 transition" is the institutional LTI cutover. Vendor accounts moved in Mar–May 2025.

## 1. What's different here

1. **Edits after assignment are classified by grade impact, and stored attempts are rescored in place.** The vendor sorts edits into four classes:
   - **Critical (grade-changing):** points, adding or removing scored interactions, changing the correct answer. The designer then shows a warning with an **Update Score** button that rescores existing attempts. The instructor must also re-sync the LMS by hand.
   - **Experience-changing:** playback, retake and minimum-score settings.
   - **Non-critical:** segments, timing, placement, text, zero-point interactions, captions.
   - **Causes discrepancies:** changing an interaction's type ("not making this change once … assigned").
   No revision is kept. The edited key simply replaces the old one for every past attempt. **New (P-148).** It differs from P-42, where impact is declared before release, and from P-37, where the change class decides restart or keep. Here the class decides whether *past* scores are recomputed.
2. **An interaction-level event contract with stable IDs, plus a total-only gradebook.** Embedded players post `interactive_video_interaction_completed` with `interactiveVideoId`, `attemptId`, `interactionId`, `interactionType`, `correct` and `response.interactionOptionIds`. Over LTI 1.3 and the vendor's "pseudo-LTI", the LMS gets only `scoreGiven`/`scoreMaximum` per placement, from the *latest* attempt rather than the best. There is no attempt ID and no version. **Extends P-93 and P-54.** Per-interaction identity exists, but only the embedding page and the vendor's CSV see it. No xAPI was found.
3. **The merger removed a pedagogical setting along with the integration.** Under the LTI 1.3 upgrade, "The previous option to disable grade syncing is no longer supported in LTI 1.3." "All interactive videos now sync grades by default", and ungraded practice means you "hide and drop the associated grade item in the Brightspace gradebook" (University of Arizona FAQ, 19 May 2026; institution-reported, Brightspace). Scope caveat: in Canvas, vendor help says items embedded through the Rich Content Editor "will not create a grade item", so an ungraded route still exists there by placement type, not by setting. **R-143.**
4. **Instructive failure: branching is built on seek.** A jump is an absolute timestamp attached to an answer, a correct/incorrect result, a pause button, feedback text or an "Auto Jump". For branching to work, the author must enable "Allow learners to skip interactions" (which, by Claude's inference, makes *every* interaction optional) and "Allow viewers to fast forward", and tell learners not to touch the progress bar. **Confirms** H5P's seek-on-answer adaptivity (type 18 beyond baseline) and shows what it costs.

*If this tool disappeared:* we would lose the only shipped example found of edit classes that drive rescoring of past attempts.

## 2. Snapshot

A hosted interactive-video layer, PlayPosit's "bulbs" now run inside WeVideo's video editor platform. It overlays questions, pauses, embeds and discussions on YouTube, Vimeo, Canvas Studio, Kaltura, Boclips or WeVideo-made video, and delivers through LTI 1.3 to LMS gradebooks. Higher ed and K-12 use it widely; PlayPosit claimed 5M+ learners at acquisition.

## 3. Baseline check

Type 18 (proposed).

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Interactions anchored to the timeline, with pause on reach | Present | A timestamp, plus a duration when "pauses video" is off |
| Per-interaction xAPI | **Missing** (not found) | Per-interaction data goes through postMessage events and a CSV export; no xAPI in any page opened |
| Embedding plus hosted player | Present | Embed codes, LTI 1.3, contained iframe mode |
| *Split:* captions | Present | VTT/SRT upload, caption tracks streamed from Canvas Studio and Kaltura, a disable toggle; audio descriptions uploaded or generated (May 2026) |
| *Split:* 360° scenes | Missing | |
| *Split:* state | Missing | Jumps only; no variables or conditions |
| *Usually missing:* content localization | Missing | AI "translate" rewrites one interaction in place (help); no language variants |
| *Usually missing:* objectives behind interactions | Partial | One free-text "learning objective" per video, hidden from learners, "to help instructors organize"; a Bloom level as AI input only |
| *Usually missing:* editing of source footage | Partial | Segments with trim, internal crops and source swap in the designer; WeVideo's full editor (Multimedia Creation) is a separate space whose exports are imported as the base video (projects sent to PlayPosit since Oct 2022) |
| *Usually missing:* word- or segment-anchored cues | Missing | Absolute time |

**Beyond the baseline:**
- P-148.
- LTI 1.3 plus a documented pseudo-LTI JSON flow, with HMAC-signed grade and deep-link callbacks.
- AI question generation from caption tracks: Bloom level, count, educator context, purple "AI-generated" mark until edited.
- Learner-made interactive videos (Oct 2023) and broadcast (live) mode (May 2024).
- Playlists with completion certificates (badges unverified).

*Lens applied:*
- **Anchors:** time.
- **What survives a re-edit:** the vendor classes segment edits as non-critical, but jump targets and cue times are absolute (risk is Claude's inference).
- **Identity:** numeric IDs per video, interaction, option and attempt.
- **Localization:** none.

## 4. Facts

- **Maturity:** PlayPosit was founded in 2013 and acquired by WeVideo on 16 Aug 2022 (Business Wire). At that point WeVideo claimed 38M accounts created.
- **Timeline:**
  - Jul 2023: an Interactivity space in WeVideo.
  - Apr 2024: AI interactions.
  - Jun 2024: LTI 1.3 for Canvas and Schoology.
  - Mar 2025: Pro accounts migrated.
  - Apr–May 2025: free accounts migrated.
  - 2026: institutional cutovers (Rutgers 19 May, Arizona week of 18 May, NC State Summer 1).
- **Pricing (wevideo.com, accessed 2026-12-07):**
  - Education "Instructor" plan: $384/yr per 30-seat account. "Classroom" from $374/yr.
  - Organization plan by quote.
  - "LMS LTI integrations available for additional fee."
  - 5 GB storage per seat.
  - The free PlayPosit tier is gone.
- **Market signal:** a Forrester TEI study commissioned by WeVideo (Jan 2025; not opened).
- **Output:** hosted only. The only interaction export is a printable PDF worksheet (order, timestamp, points). There is no QTI, SCORM or source export.

## 5. Data model

```
InteractiveVideo ("bulb") {interactiveVideoId:number, title, thumbnail,
   learningObjective:text (hidden), tags[], targetAudience, subject,
   privacy (library visibility), playbackOptions{rewind, skip, fastForward,
   retake, minScore, speed, captionsOff, hideScore}}            [documented; id from API]
  segments[] {source: YouTube|Vimeo|URL|Canvas Studio|Kaltura|Boclips|
     WeVideo export|recording, trim{start,end}, internalCrops[], replaceable}  [documented]
  captions (VTT|SRT), audioDescription                          [documented]
  interactions[] {interactionId, interactionType, time, duration?, placement,
     points, required, pauses, rewindAllowed, attempts, randomize,
     options[]{interactionOptionId, text, correct, feedback, jump:timestamp},
     jumpIfCorrect/Incorrect:timestamp, aiGenerated (mark cleared on edit)}
     types: multiple_choice, check_all_apply, free_response, poll_q,
     short_answer [API]; fill in the blank, discussion, pause (with jump
     buttons), web embed, PDF, auto jump [help]                 [API + documented; storage inferred]
Playlist {playlistId, items[] (videos, resources, sites), certificate|badge} [API + documented]
Assignment {assignmentId, class, dueDate ("End date"), completionType regular|broadcast} [API]
Attempt {attemptId, userId, status completed|incomplete, pointsEarned,
   pointsAvailable; archived on retake; latest attempt is the grade}  [API + documented]
  Response {interactionId, response.text | interactionOptionIds[], correct:bool|null,
   submitted-at, time spent}                                    [API + CSV help]
LMS (LTI 1.3): one External Tool assignment per placement → total score on
   completion; manual re-sync after rescoring; course copy keeps the link;
   attempts stored per course; Blueprint master and children share one video [documented]
Pseudo-LTI grade callback {contextId, classId, userId, timestamp, scoringUserId,
   scoreGiven, scoreMaximum, targetLink, contentType, contentId}   [API]
Content revision: none on video, attempt or callback             [absence in docs]
```

- **Enables:** per-interaction analytics keyed by stable numeric IDs that survive edits to text and timing, and retroactive regrading.
- **Prevents:** interpreting old attempts against what learners actually saw (P-38). Answer-key edits rewrite history.
- **Placement vs content:** one shared video across course copies and Blueprint children means one edit changes every section at once (P-54).
- **Design context hook:** the per-video objective field and per-interaction metadata. Bloom level and educator context are inputs to generation, and their storage on the item is undocumented.

## 6. How it works

- **Authoring:**
  1. Pick a source.
  2. Trim it into segments.
  3. Add interactions by hand, from templates, from "My Interactions" (copies), or by AI generation.
  4. Review settings.
  5. Assign in the LMS.
  Sharing is "Copy & Edit". Co-editing is through Collaborate.
- **Design context:** the hidden objective field, tags, subject and audience; nothing reads them that was found. A Colorado guide recommends stating objectives in a Reflective Pause, which puts design context in learner-facing text.
- **QA:** the edit-impact warning (P-148), a "too many interactions" warning (not re-verified), and preview while creating (release notes, Feb 2026; a "Learner mode" name is unverified).
- **AI:**
  - Input is a caption track: Canvas Studio and Kaltura captions stream in; YouTube transcripts must be pasted by hand.
  - Settings: Bloom's six levels, educator context, and placement at a time or across the whole video.
  - Output: the chosen interaction type; enhance options (modify by prompt, complexity, similar, translate) cover four types (multiple choice, check all, fill in the blank, free response).
  - Admins can gate access (Feb 2025). AI Assist is not available to Arizona instructors while the team is "testing and evaluating" it (May 2026).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Copies; templates and "My Interactions" are added to the video and edited there (copy rather than link is Claude's inference; help doesn't say) |
| Updating a delivered course | Edit live; grade-changing edits rescore stored attempts, then a manual LMS re-sync |
| Localization and variants | None; AI translates one interaction in place |
| Identity of items and records | Numeric video, interaction, option and attempt IDs; LMS sees placement totals |
| How AI writes reach content | Drafts inserted into the video, marked purple until edited |
| How review or sign-off binds to content | None |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Change | Edit live, rescore past attempts | Fixes wrong keys for everyone | History rewritten; no record of what was seen | Help: edited after learners |
| Delivery | Hosted, LTI total per placement | Low setup, grades flow | Interaction data stays vendor-side; latest score not best | Help; pseudo-LTI docs |
| Branching | Seek to timestamp | Simple to author | Must open skipping and fast forward; absolute times | Branched learning help |
| Graded intent | Always synced on graded LTI 1.3 placements (Arizona, Brightspace); Canvas RCE embeds make no grade item | Fewer misconfigured links | Formative vs summative moves into placement type or LMS gradebook workarounds | Arizona FAQ; Canvas assign help |
| AI role | Generates from captions | Fast drafts | Depends on caption access; inputs not kept | AI help; YouTube help |

## 8. Reversals and removals

- **R-143: grade-sync opt-out removed with the LTI 1.3 upgrade (Brightspace, May 2026).**
  - Stated reason (institution FAQ): LTI 1.3 "Improves security and data privacy" and "Supports long‑term platform stability."
  - Scope: evidence is one institution's Brightspace FAQ; no vendor statement found. Canvas RCE embeds still create no grade item (vendor help).
  - Claude's read: a delivery-integration change silently removed a pedagogical choice (ungraded practice), so graded or ungraded intent belongs in the design record, not the integration.
- **R-144: free tier ended; legacy PlayPosit made read-only; anonymous links not migrated (Mar–Sep 2025).**
  - What changed:
    - "No, we will no longer offer a free version."
    - Legacy login allows no new content, "only … old data."
    - Bulbs assigned "Do Not Require Login" or "Do Not Require Learner Name" lost their links and embeds and had to be reassigned. Authenticated assignments redirect.
  - Stated reason: consolidation onto WeVideo ("enhanced stability, faster performance, and overall greater reliability"; "continue innovating and improving PlayPosit efficiently").
  - Claude's read: identity carried over only where a record bound content to an authenticated placement. Anonymous placements had nothing to redirect.
- **R-145 (lineage, weakly dated): AI generation directly from YouTube withdrawn.**
  - What changed: interactions can no longer be generated directly from YouTube video; the workarounds are pasting the transcript or uploading captions.
  - Stated reason: "YouTube's privacy and compliance policies."
  - Dating: the vendor blog dated 25 Nov 2024 says WeVideo is "no longer allowing users to generate content with AI directly from YouTube videos", so the withdrawal falls between the Apr 2024 AI launch and 25 Nov 2024. The help article's update date and screenshot label were not visible on re-check (unverified).
  - Claude's read: the AI's main design context (the transcript) is a borrowed asset whose access the host controls.
- **Kept (vendor and institution claims):** bulbs, playlists, analytics, learner data and links. Copied courses keep links. Retake archives the prior submission. NC State notes that retake deletes notes.
- **Checked:** vendor release notes Aug 2022 to Jun 2026 (no removals listed), migration FAQ, Arizona, Rutgers, NC State, Colorado.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1f | Lock-in | Hosted only; the interaction export is a print worksheet | Export help |
| 7 | Exported assets not editable | Same: the PDF worksheet is not re-importable | Export help |
| 8 | Objectives unused | A per-video objective field "to help instructors organize", hidden, read by nothing found | Settings help |
| 9 | QA restarts after change | Edit-impact warning plus rescoring for grade-changing edits | Edited-after help |

Nothing notable on: 1a–1e, 1g, 2, 3, 4, 5, 6, 10.

## 10. Distribution and standing

**Channel:** institution site licences through LMS LTI (paid add-on), and formerly a free tier (ended 2025). It is bundled into WeVideo's editor suite.

Claude's hypothesis: PlayPosit spread through LMS gradebook integration and free individual accounts. Post-merger, adoption rests on institutional licences, and the free funnel is gone.

## 11. What users say

Common Sense Education (undated): praise for the template library and premade bulbs, assessment variety and per-question analytics. Complaints:
- weak accessibility and collaboration;
- interruptions;
- a free plan capped at 100 attempts per month;
- privacy concerns about public display.

No G2 or Capterra page for Interactivity was successfully opened.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-148. Extends P-93, P-54, P-38 (counter-model), P-109, P-28.
- **Pitfalls:**
  - rescoring without revisions;
  - graded intent living in the integration;
  - branching that needs skip prevention switched off;
  - absolute timestamps for jumps over editable segments.
- **Feature scope:**
  - Edit-impact classes computed from the diff, deciding rescore or pin per change · Later, designed for in v1.
  - Graded or ungraded intent as design data emitted to any delivery route · v1.
  - Interaction-level results with stable IDs to the host · v1.
- **ADR candidates:**
  - Assessment intent (formative/summative) as a design field independent of delivery integration · Armature.
  - Result rescoring policy and revision pin per attempt · Armature.
- **Open questions:**
  - *Build interactions natively or integrate?* New evidence: a mature vendor exposes interaction IDs to the embedding page but sends LMSs only totals.
  - *Updating a delivered course:* rescoring is a third option beside restart and keep.

## 13. Gaps

- No hands-on use, no trial, and no export file. Interaction storage is inferred from help pages and API payloads.
- Undocumented:
  - what a segment swap or crop does to interaction times and jump targets;
  - whether "Update Score" covers free-response or manual grades;
  - whether the rescore is recorded anywhere.
- Unverified:
  - LTI 1.3 line-item details (AGS `resourceId`/`tag`);
  - whether Canvas also lost the grade-sync opt-out;
  - xAPI.
- The reporting-exports developer page failed to load.
- PlayPosit-era feature lists were not compared item by item, so smaller removals may be missed.

## 14. Sources

All accessed 2026-12-07.
- WeVideo help center:
  - [FAQs about migrating PlayPosit accounts](https://support.wevideo.com/hc/en-us/articles/31483557108891-FAQs-about-migrating-PlayPosit-accounts)
  - [Legacy PlayPosit category](https://support.wevideo.com/hc/en-us/categories/29242964127003-Legacy-PlayPosit)
  - [Interactive videos section](https://support.wevideo.com/hc/en-us/sections/46028437604891-Interactive-videos)
  - [Branched learning](https://support.wevideo.com/hc/en-us/articles/29316986403867-How-do-I-create-branched-learning-in-Interactivity)
  - [Advanced settings for interactions](https://support.wevideo.com/hc/en-us/articles/39010013881883-How-do-instructors-adjust-the-advanced-settings-for-interactions-in-Interactivity)
  - [Generate interactions with AI](https://support.wevideo.com/hc/en-us/articles/24005096557083-How-can-I-generate-interactions-with-AI-in-Interactivity)
  - [AI generator with YouTube videos](https://support.wevideo.com/hc/en-us/articles/29545580284699-How-to-use-AI-interaction-generator-with-YouTube-videos)
  - [Templates and reuse](https://support.wevideo.com/hc/en-us/articles/36967959346459-How-to-add-templates-or-reuse-interactions-in-Interactivity)
  - [Edited after learners take it](https://support.wevideo.com/hc/en-us/articles/35644308492827-What-happens-if-the-interactive-video-is-edited-after-learners-take-it)
  - [Export interactions](https://support.wevideo.com/hc/en-us/articles/50555174082075-Can-I-export-interactions-from-interactive-videos)
  - [Re-syncing grades on retake](https://support.wevideo.com/hc/en-us/articles/47899655120155-What-is-the-process-for-re-syncing-grades-if-a-student-retakes-an-interactive-video-session)
  - [Assign to Canvas](https://support.wevideo.com/hc/en-us/articles/26852348839707-How-do-I-assign-Interactivity-content-to-Canvas)
  - [Sync in-video graded scores](https://support.wevideo.com/hc/en-us/articles/47379465633819-How-do-I-sync-the-scores-from-an-in-video-graded-assignment-directly-to-Canvas)
  - [CSV engagement export](https://support.wevideo.com/hc/en-us/articles/49404953267099-Can-I-export-a-CSV-comparing-video-engagement-and-quiz-performance)
  - [Interactive video settings](https://support.wevideo.com/hc/en-us/articles/38773498367643)
  - [WeVideo exports in the LMS](https://support.wevideo.com/hc/en-us/articles/45252075566491-Can-instructors-create-interactive-videos-using-their-WeVideo-exports-in-the-LMS)
  - [YouTube or Vimeo videos (segments, replace)](https://support.wevideo.com/hc/en-us/articles/35412169103259-How-do-I-build-interactive-videos-with-YouTube-or-Vimeo-videos)
  - [Release Notes](https://support.wevideo.com/hc/en-us/articles/25553371360667-WeVideo-Release-Notes)
  - [Pricing per user or class](https://support.wevideo.com/hc/en-us/articles/50904307167771-Is-pricing-per-user-or-per-class-or-school-in-WeVideo)
  - [Playlist completion certificates](https://support.wevideo.com/hc/en-us/articles/38849618554779-How-do-I-customize-completion-certificates-for-playlists-in-Interactivity) (search result only, added by verifier)
- WeVideo developer docs: [Pseudo LTI flow](https://www.wevideo.com/documentation/docs/guides/pseudo-lti); [Interactive video events](https://www.wevideo.com/documentation/docs/guides/interactive-video-events)
- WeVideo: [Pricing](https://wevideo.com/pricing); [AI interactions blog (25 Nov 2024)](https://wevideo.com/blog/ai-interactions); [Business Wire: WeVideo acquires PlayPosit (16 Aug 2022)](https://www.businesswire.com/news/home/20220816005318/en/WeVideo-Acquires-PlayPosit-to-Pioneer-Next-Evolution-of-Video-Creation-With-Interactive-Content-and-Measurable-Analytics)
- Institutions:
  - [University of Arizona FAQ (19 May 2026)](https://help.intech.arizona.edu/article/958-playposit-wevideo-interactivity-faq)
  - [Arizona May 2026 Updates](https://help.intech.arizona.edu/article/985-may-2026-updates)
  - [Rutgers migration notice (18 May 2026)](https://canvas.rutgers.edu/2026/05/18/migration-of-playposit-to-wevideo-on-may-19-2026/)
  - [NC State WeVideo PlayPosit](https://teaching-resources.delta.ncsu.edu/playposit)
  - [NC State DELTA news tag](https://news.delta.ncsu.edu/tag/wevideo/)
  - [CU Boulder WeVideo FAQ](https://oit.colorado.edu/services/teaching-learning-applications/wevideo/faq)
  - [Villanova Branched Learning (Jul 2026)](https://villanova.teamdynamix.com/TDClient/2759/UNIT/KB/Article/161080/WeVideo-Branched-Learning)
  - [PLU WeVideo: Interactivity (Aug 2026)](https://kb.plu.edu/163693)
- Independent: [Common Sense Education: PlayPosit](https://www.commonsense.org/education/reviews/playposit)

Failed: WeVideo developer "Reporting exports" (client error). The G2 PlayPosit URL returned an unrelated category page.

---

