Snapshot as of 2026-12-07. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#ef753088-ddb4

# Review: Synthesia (script editing and video localization)

Synthesia (Synthesia Ltd.) · as of 2026-12-07 · reviewer Claude · **Light** (adjacent-fields lens) · type: **Adjacent field: text-based media editing**, near type 16 (AI-native content generators) · basis: desk research, no hands-on, no Amos notes · about 50 pages opened (14 searches) · **evidence tier B**: primary help center, product docs, developer API reference and the dated updates feed; independent evidence is a G2 aggregate only (4.6 from 2,872 reviews, no review text read).

**Expected idea:** the script as the source of generated training video: whether a script edit re-renders only the changed scene, and whether language versions stay linked to the source · **Held?** partly. The script is the source (TTS from a per-scene script), and on-screen animations anchor to script words, which the queue didn't expect. Scene-only re-render exists only as an Enterprise preview; full generation's scope is undocumented. Language versions are linked as a folder of drafts under a root video, with no stale flag, and refresh is a manual retranslation · **Matches queue description?** yes

## 1. What's different here

1. **On-screen cues anchored to script words, with a delay offset (New: P-149).** Each element's Enter, Exit and Effect triggers are dragged "to the word in the script where the element should enter or exit"; several triggers on one word form a "trigger cluster", and the timeline snaps a dragged trigger "to the nearest word in the script and adds the needed delay" (help, 23 Jul 2026; Timeline docs). Vendor says Triggers let you "edit your narrative and magically get everything moving at the 'right' time with no additional effort" (blog, 31 May 2024). This is the cue model that Camtasia Audiate lacks (P-145 limits, time-anchored) and that type 18 lists as usually missing. It is cheap here because the narration is synthesized from the script, so word timing is known at generation and never has to survive re-transcription (Claude's inference). What happens to a trigger whose word is deleted is undocumented.
2. **One glossary term record with per-consumer scope: translation, pronunciation, transcription (New: P-150; counter-evidence to the type-16 "terms split across stores" item).** A workspace Glossary term holds a source term, per-language or per-locale target terms or "Don't translate", and one or more pronunciations (IPA or respelling, or recorded), each scoped to all voices in a language, an accent or specific voices (Translation Glossary docs; Glossary help). Consumers read different parts: new translations and dubs apply the translation rules; studio TTS applies glossary pronunciations "the next time any workspace user types that word" (Pronunciation controls docs, which also say the feature is "being rolled out gradually"); dubbing ignores pronunciations but "the first 900 glossary terms also improve transcription accuracy" (Dubbing docs). Lineage: the beta doc kept a separate "Pronunciation dictionary" and said the two "will work together more closely" (undated). Mindsmith keeps three unlinked stores; this is the first reviewed tool that merged two of them into one record (Claude's reading of the current and beta docs; the merge is undated). Limits: Enterprise only; "Glossary rules apply only to newly created translations"; per-video "Apply to all" covers only instances already in the script (Pronunciation controls docs); terms are rules for consumers, not values substituted into source text (not P-06).
3. **XLIFF import reconciled against a computed change class (Extends P-25).** When a translated XLIFF 1.2 file comes back, Synthesia checks whether the source video changed since export: cosmetic changes (avatar look, backdrop) are imported "against the latest version" automatically; structural changes (a scene or on-screen element added or removed) stop the import with a message to re-export (update page and Video Translation docs, undated, Nov 2026 neighbourhood). P-25's forms reject on any moved base (DQ) or resolve per row (articy); this one tolerates a computed class of change. It is also a shipped instance of type 8's usually-missing "change classification computed from the source", applied to translation round trips. Limit: whole-file, not per segment; changed wording in an unchanged scene isn't named as a class (Claude's reading of the two classes).
4. **Instructive failure: language versions are a folder of drafts refreshed by hand (Confirms R-53, P-04 counter-model).** Translating creates "title - translations" holding the root and one video per language; moving one translated video out "breaks that video's link" (moving the root unlinks all). After editing the source, the author re-runs Translate for chosen languages; existing translations are "saved as drafts" and each must be regenerated and re-published separately (help, update translations); the existing language version is updated by default and the previous version is saved and can be restored (Video Translation docs; the help article doesn't say this). There is no out-of-date indicator, and the API has `PUT /v2/translations/{root_video_id}` (start or update) but webhooks only for `video.completed` and `video.failed`. For dubs: "Retranslation affects the whole video—any manual edits to the previous translated version are lost." Better than Mindsmith or Creator in one respect: the overwritten translation stays restorable in version history.

*If Synthesia disappeared,* the lost ideas are word-anchored cues over synthesized narration and the multi-consumer term record.

## 2. Snapshot

A hosted AI video platform for corporate training and communications: per-scene scripts voiced by stock or custom avatars, templates with variables, translation and dubbing, interactivity, SCORM, and since late 2026 the Syren generative video model and interactive avatars. It sits beside the ID stack as the narrated-video producer, increasingly overlapping type 16.

## 3. Baseline check

Adjacent row "Text-based media editing" (no baseline), scored lightly against type 16 where it overlaps:

| Type-16 item | Synthesia | Note |
|---|---|---|
| Generation from prompt or documents | Present | Assistant from prompt, document or PowerPoint (14 Jun 2024) |
| Chat edits in place plus editor | Partial | "Edit with AI" on a highlighted span with preview and Replace (AI video assistant 3.0); scene canvas plus Storyboard |
| One-click AI translation | Present | Team and Enterprise |
| Linked language versions (Split) | Partial | Root plus folder; no stale flag |
| Brand kit | Present | Can override template styling via API unless `"no_brand_kit"` |
| SCORM plus hosted/dynamic link | Present | SCORM "updates automatically" on Replace; Self-Contained SCORM separate |
| Credit-metered AI | Present | Credits replaced minutes, about Aug 2025 (update page undated; month from its image file name) |
| Version history (Split) | Present | Autosave every 30 min plus per generation; restore or duplicate; no diff |
| Reviewer comments (Split) | Present | Anchored to scenes, filterable by version |
| Dependency records for derived outputs (usually missing) | Missing | Translations, dubs, glossary effects all snapshots |
| Persistent rules or term values (usually missing) | Partial | Glossary rules for new translations and TTS (item 2); template variables are merge fields |

Lens applied: depth on script → render, cue anchoring, localization linkage and terms; avatars, Syren and Sessions in one line.

## 4. Facts

- **Output:** MP4 (not for interactive videos), share page and embed with stable URL across Replace, SCORM 1.2/2004 (linked by default), multilingual player (12 Sep 2024).
- **API:** videos, templates (`templateId` + `templateData`), translations (start/update, list, XLIFF retrieve and translate-from-XLIFF), Localization API dubbing (27 Oct 2026), MCP (23 Sep 2026). No endpoint documented for editing a scene of an existing video.

## 5. Data model

```
Workspace                                                                   [documented]
  Glossary (one per workspace; CSV sync across workspaces)                  [documented]
    Term {source_language, source_term,
          targets[{language|locale, target_term | do_not_translate}],
          pronunciations[{ipa|respelling|recording, scope: language|accent|voice}]}
    consumers: new translations, new dubs (translation part; first 900 terms bias
               transcription), studio TTS (pronunciation part); not existing videos
  Brand kits; Template library
Video (studio video, uuid)                                                  [documented; API]
  draft (always edited) ; versions[] {autosave 30 min | per Generate; who; restore|duplicate}
  published version -> share page, embed, linked SCORM (URL stable on Replace)
  comments -> scene, filterable by version                                  [documented]
  Scene* {script (<=5 min) | uploaded audio; pauses; pronunciation marks;
          variables (templates only); gestures (legacy)}                    [documented]
    Element* {text|shape|media|avatar; button -> URL | jump to scene}       [documented]
      triggers {enter|exit|effect} -> script word + delay; clusters         [documented]
    quiz question* {single|multiple}; results; after-scene: next|end|scene  [documented]
Translations folder "<title> - translations"                                [documented]
  root video + video per language (draft until generated); retranslate updates
  existing language draft, previous version restorable; no stale flag
  XLIFF 1.2 per language; import base check: cosmetic -> apply, structural -> refuse
Template {template_id, variables[{name (case-sensitive), type: script|canvas text|
          media|avatar, default}]} -> Video via templateData               [documented; API]
  link from video back to template/row                                      [not documented]
Bulk run (csv|xlsx, column per variable) -> output CSV {title, id, status, URLs}  [documented]
Dub (uploaded or YouTube video) -> per-language transcript segments (Enterprise edit);
  retranslation replaces the whole dub, manual edits lost                   [documented]
Webhooks: video.completed, video.failed                                     [documented]
```

- **Enables:** cue timing that follows script edits (vendor claim); one term record read by three services; republishing without re-upload.
- **Prevents:** knowing which translations, dubs or glossary-dependent videos are stale; any objective or design context (nearest hooks: scene comments and video description).
- **Identity:** videos, templates and assets have IDs; scenes, elements, words and triggers have none documented; template variables are keyed by case-sensitive name.
- **Variants:** languages as linked copies; audiences only as template-generated copies.

## 6. How it works

- **Script → render:** per-scene script; paragraph-level speech regeneration (about Jan 2026); Scene Preview generates one scene's avatar and voice "without waiting for a full video" (Enterprise; the update page shows no date, so the draft's 21 Sep 2026 is unverified). Whether Generate re-renders only changed scenes is not documented; the generate article says it renders "your video in full resolution, complete with all elements".
- **Storyboard:** the whole script across scenes as one view, with cross-scene find and replace, but no pasting of an edited full script back in.
- **Interactivity** (25 Jun 2025): buttons, branching menu, single/multiple-answer quizzes; SCORM reports completion, pass/fail, score and per-question responses; switching language "resets progress".
- **Mechanisms:** reuse through templates (copies); delivered video updated by Replace with a stable URL; localization as above; AI writes to script spans with a Replace step (P-24, per-request form).

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Anchoring: words ↔ time | Words, plus delay | Cues survive script edits (claimed) | Deleted-anchor behaviour undocumented; fine timing is delay arithmetic | Triggers help; Timeline docs |
| Narration: recorded ↔ synthesized | Synthesized from script (uploaded audio optional) | Text is truly the source; word timing known | Avatar or voice retirement blocks future edits to existing videos | Retirement FAQ |
| Variants: linked ↔ copy | Linked folder of copies | Shared design, one share link with language picker | No stale flag; refresh per language, per regenerate | Update translations help |
| Terms: values ↔ consumer rules | Rules per consumer | One record across translation, TTS, transcription | Not applied to existing videos; not in source text | Glossary docs |
| Reuse: template ↔ instance | Template merge, detached | Hundreds of personalized videos | Template edits don't reach instances (undocumented either way) | Bulk docs |

## 8. Reversals and removals

- **R-146: Animation Markers → Triggers.** Animation Markers shipped 14 Mar 2023, pitched at "One little change and animations are out of sync?"; "Triggers: script-driven animation 2.0" (13 May 2024 in the feed; blog 31 May 2024) says "We replaced Markers with Triggers." No stated reason beyond the "2.0" framing. Claude's read: script-position markers were rebuilt as per-element enter/exit anchors with clusters and a delay, moving the cue from the script into the element while keeping the word as anchor.
- **Lineage notes (undated or weakly dated):** separate pronunciation dictionary and translation glossary (beta) merged into one Glossary; Personal plan put in maintenance mode, with no guarantee new features reach it; minutes replaced by credits (about Aug 2025; page undated); gestures labelled legacy for non-expressive avatars; avatar and voice retirement when actors opt out, after which "any future updates to existing videos will require a new avatar or voice" (Confirms R-17 in a likeness-licensing form).
- Checked: updates feed pages 1–4, 6, 9, 11, 15, 16; developer changelog (undated entries only).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 7 | Exported assets aren't editable | Source stays editable in the hosted video; SCORM and embeds follow Replace | Versioning help; SCORM help |
| 1b | Export after every change | Not needed for linked SCORM and share links | SCORM help |
| 1f | Lock-in | No scene-level read or write API; XLIFF is the only structured text exit | API reference |

Nothing notable on: 1a, 1c–1e, 1g, 2–6, 8–10.

## 10. Distribution and standing

Large enterprise training vendor with a free-to-Enterprise ladder; G2 4.6 from 2,872 reviews. No adoption figures for the mechanisms reviewed.

## 11. What users say

Not gathered beyond the G2 aggregate (no review text read).

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-149, P-150; extends P-25, P-48, P-137, P-145 (contrast), P-62; confirms R-53, R-17, P-04 counter-model.
- **What the mechanism would look like in an ID tool, and its cost:** narration script blocks as the source of audio, with slide or animation cues stored as (script segment ID, word offset or word ID, delay). Cost: word IDs that survive edits, a rule for a deleted anchor (move to neighbour, flag, block), and translation that maps anchors across languages, which Synthesia doesn't document either.
- **Pitfalls:** term rules that apply only to future outputs, silently leaving existing videos inconsistent; translations refreshed per language with no stale flag.
- **Feature scope:** word-anchored cues on narration · Later, designed for in v1. Glossary term record with per-consumer parts (display, translation, pronunciation, transcription) · v1 lean for the record, consumers Later.
- **ADR candidates:** cue anchoring (from the Camtasia review) now has a shipped word-plus-delay precedent · Armature. One term record feeding several consumers, with a "which outputs predate this term revision" query · Armature.
- **Open questions:** new evidence for "Should every kind of dependent…" (translation staleness) and for the typed-term ADR.

## 13. Gaps

- No hands-on use. Unverified: trigger behaviour when its word is edited or deleted, and whether triggers carry into translations; whether Generate re-renders unchanged scenes; whether template edits reach existing videos; scene and element IDs; whether glossary pronunciation changes reach a regenerated older video.
- Dates missing for the Glossary, XLIFF reconciliation, pronunciation-to-glossary merge and Personal plan maintenance mode.
- No practitioner threads (E-Learning Heroes, Reddit) were opened; G2 review text not read.

## 14. Sources

All accessed 2026-12-07.

- [Synthesia update: Editing in the script box (AI video assistant 3.0)](https://www.synthesia.io/updates/editing-in-the-script-box-ai-video-assistant-3-0)
- [Synthesia changelog: Editing in the script box](https://docs.synthesia.io/changelog/️-editing-in-the-script-box-ai-video-assistant-30)
- [Docs: Script box](https://docs.synthesia.io/docs/script)
- [Docs: Storyboard](https://docs.synthesia.io/docs/storyboard.md)
- [Docs: Timeline](https://docs.synthesia.io/docs/timeline.md)
- [Help: How do I use animation triggers (23 Jul 2026)](https://help.synthesia.io/en/articles/8820304-how-do-i-use-animation-triggers)
- [Update: Triggers, script-driven animation 2.0](https://www.synthesia.io/updates/triggers-script-driven-animation-2-0)
- [Update: Animation Markers](https://www.synthesia.io/updates/animation-markers)
- [Blog: Triggers offers a new approach for manipulating time (31 May 2024)](https://synthesia.io/post/triggers-offers-a-new-approach-for-manipulating-time-in-synthesia-videos)
- [Help: Script box variables (29 Oct 2026)](https://help.synthesia.io/en/articles/6823627-script-box)
- [Developers: Guide, create a video from a template](https://developers.synthesia.io/docs/guide-create-a-video-from-template)
- [Docs: Synthesia templates](https://docs.synthesia.io/docs/synthesia-templates)
- [Help collection: Using & Creating Templates](https://help.synthesia.io/en/collections/16647013-using-creating-templates)
- [Docs: Bulk personalization](https://docs.synthesia.io/docs/bulk-personalization)
- [Help: Personalized and dubbed videos in Excel](https://help.synthesia.io/en/articles/12580271-how-to-make-personalized-and-dubbed-videos-in-excel-using-the-synthesia-add-in)
- [Help: How do I update translations after editing a video](https://help.synthesia.io/en/articles/14312285-how-do-i-update-translations-after-editing-a-video)
- [Help: How do I edit a video with translations](https://help.synthesia.io/en/articles/9897638-how-do-i-edit-a-video-with-translations)
- [Docs: Video translation](https://docs.synthesia.io/docs/video-translation)
- [Developers: PUT /v2/translations/:root_video_id](https://developers.synthesia.io/docs/video-api-reference/translations/start-update-a-video-translation)
- [Update: Keep XLIFF imports in sync with edits](https://www.synthesia.io/updates/keep-xliff-imports-in-sync-with-edits)
- [Docs: Video dubbing](https://docs.synthesia.io/docs/video-dubbing.md)
- [Docs: Translation Glossary](https://docs.synthesia.io/docs/translation-glossary)
- [Docs: Translation Glossary (beta)](https://docs.synthesia.io/docs/translation-glossary-beta)
- [Help: How do I use the Glossary](https://help.synthesia.io/en/articles/13556569-how-do-i-use-the-glossary-in-synthesia)
- [Update: Keep translations consistent with a glossary](https://www.synthesia.io/updates/keep-translations-consistent-with-a-glossary)
- [Docs: Pronunciation controls](https://docs.synthesia.io/docs/pronunciation-controls)
- [Update: Pronunciation controls](https://www.synthesia.io/updates/pronunciation-controls)
- [Docs: Versioning & commenting](https://docs.synthesia.io/docs/versioning)
- [Help: How does video versioning work (22 Jul 2026)](https://help.synthesia.io/en/articles/10925065-how-does-video-versioning-work-in-synthesia)
- [Update: The EDIT button is here](https://www.synthesia.io/updates/the-edit-button-is-here)
- [Help: How do I generate my video (22 Jul 2026)](https://help.synthesia.io/en/articles/9189319-how-do-i-generate-my-video-in-synthesia)
- [Update: Regenerate speech and adjust voice speed](https://www.synthesia.io/updates/get-the-voice-right-regenerate-speech-and-adjust-voice-speed)
- [Update: Preview individual scenes](https://www.synthesia.io/updates/preview-individual-scenes-with-fully-animated-avatars)
- [Docs: Interactivity](https://docs.synthesia.io/docs/interactivity)
- [Help: Export as a SCORM package](https://help.synthesia.io/en/articles/9771805-how-do-i-export-my-video-as-a-scorm-package)
- [Developers: Webhook events](https://developers.synthesia.io/docs/webhook-events)
- [Docs: Developer changelog](https://docs.synthesia.io/changelog)
- [Docs: llms.txt index](https://docs.synthesia.io/llms.txt)
- [Help: Avatar and voice retirement FAQs](https://help.synthesia.io/en/articles/11179378-avatar-and-voice-retirement-faqs)
- [Help: Personal plan maintenance mode](https://help.synthesia.io/en/articles/8516641-synthesia-personal-plan-is-in-maintenance-mode)
- Synthesia updates feed, pages [1](https://www.synthesia.io/updates?b5ee831f_page=1), [2](https://www.synthesia.io/updates?b5ee831f_page=2), [3](https://www.synthesia.io/updates?b5ee831f_page=3), [4](https://www.synthesia.io/updates?b5ee831f_page=4), [6](https://www.synthesia.io/updates?b5ee831f_page=6), [9](https://www.synthesia.io/updates?b5ee831f_page=9), [11](https://www.synthesia.io/updates?b5ee831f_page=11), [15](https://www.synthesia.io/updates?b5ee831f_page=15), [16](https://www.synthesia.io/updates?b5ee831f_page=16)
- [G2: Synthesia](https://www.g2.com/products/synthesia) (independent, aggregate only)

Failed or redirected: docs.synthesia.io API pages redirected to developers.synthesia.io (fetched); several pages returned stored copies with dates as noted by the fetcher.

---

