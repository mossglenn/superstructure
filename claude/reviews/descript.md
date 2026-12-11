Snapshot as of 2026-12-05. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#4ea45477-c06a

# Review: Descript

Descript (Descript, Inc.) · as of 2026-12-05 · reviewer Claude · **Light** · type: **Adjacent field: text-based media editing** (Adjacent fields map) · basis: desk research, no hands-on, no Amos notes · 36 pages opened · **evidence tier A** on page count and primary docs (help center, OpenAPI 1.2, changelog); independent evidence is thin (Engadget 2022, Softpedia, Adobe and Descript forums).

**Expected idea:** media edited by editing its transcript (problem 7 for media) · **Held?** partly: inside a Descript project, yes; across export, no · **Matches queue description?** yes

## 1. What's different here

1. **A word-aligned text track as the edit surface for time-based media, with typed edit kinds (New: P-137).** The "script" is the transcribed media track. Deleting words cuts the media; cutting and pasting moves it ("the media moves with the text"). Deletes are non-destructive and can be undone with "Restore removed media". Three other edits leave the media alone or only hide it: **Correct** changes text only ("your recording stays exactly as it was") and then re-aligns; **Remove from transcript** keeps the audio but hides the words from the script, captions and transcript exports; **Ignore** strikes text through so it stays visible but doesn't play. Silence can be shown as editable "wordless media". The ID question is a narration script whose edits are edits to the audio and screen recording, with slide or animation cues tied to words, not seconds.
2. **"Ignore" is visible exclusion with different results per output (Extends P-08).** Ignored text may be included in a transcript export but is left out of playback, subtitles and the web link; three timeline formats (FCPXML, Premiere XML, Resolve) carry it as "ignored script". It is a condition tag that each output reads differently, kept visible to the editor.
3. **Regenerate: a text edit fills the media span by synthesis, with authorization gates (New: P-138).** Highlight script text and choose Regenerate, for audio or for audio and video. With the text unchanged, it re-voices the span or smooths a jump cut. With new words, it requires an "authorized custom AI speaker"; video regeneration also asks speaker consent. English only; not for sequences, B-roll or multi-speaker shots.
4. **Instructive failure: the editable asset lives only in the hosted project (problem 7 holds only inside the tool).** Rendered exports are flat. Timeline exports (Premiere XML and .prproj beta, Resolve and Final Cut XML, EDL, SESX, AAF) keep cuts, trims, markers and timecode (ignored script in three formats), but drop effects, speed changes, titles, shapes, images and scenes; .prproj also drops layer transforms. No timeline format comes back in: an FCPXML round-trip request from 31 Jan 2018 (80 votes) has no status or staff reply. The partner "Edit in Descript" flow is one-way, and a new import URL makes a new project. Translations are copies that re-translation overwrites (Confirms R-53, P-04 limits).

*If Descript disappeared,* the lost idea is the typed edit vocabulary over word-aligned media (cut, ignore, correct, regenerate). Plain transcript editing also exists in the ID market (Camtasia Audiate).

## 2. Snapshot

Descript is a hosted, text-first audio and video editor for podcasters, marketers and course creators, with recording (Rooms), an AI agent (Underlord), AI voices, dubbing and a public API plus MCP server. It sits beside the NLEs (Premiere, Resolve, Final Cut) as a rough-cut and finishing tool, not inside the ID stack.

## 3. Baseline check

No baseline exists for this adjacent row. Depth went to the transcript–media binding, export, synthetic speech, translation and versioning; recording, avatars, stock media and pricing were skipped.

## 4. Facts

- **Source format:** closed. Projects are cloud-stored; the manual backup is a `.debackup` file that opens only in Descript (format undocumented).
- **Interop:** the timeline exports above; transcript export as txt, md, html, rtf, docx or srt (API `/export/transcript`); no OTIO.
- **API (OpenAPI 1.2, Dec 2026):** import media and compositions, agent edit jobs, publish (signed URLs; no rendered download without publishing), transcript export, project search, jobs (30 days). No endpoint reads the composition structure or word timings; SRT export carries caption-level timing only.

## 5. Data model

```
Drive ─ Project (container; versions saved per project)              [documented]
  ├─ Project files (source media, shared across compositions)       [documented]
  ├─ Sequence (synced multitrack group; track offset in seconds)     [documented; API]
  └─ Composition* {name, width, height, fps, clips[{media, mute}]}   [documented; API]
       ├─ Script track: transcribed media as Words + word gaps,      [documented]
       │    each word bound to a media span (wordbar timing editable)
       │    word state ∈ {active, deleted (restorable), ignored (visible, not played),
       │                  removed-from-transcript (plays, text hidden)}
       │    text-only correction → re-alignment                      [documented]
       │    regenerated span: synthesized audio/video, AI Speaker     [documented; storage inferred]
       ├─ Scene* (non-overlapping segments split with "/" in script; own layout/effects) [documented]
       ├─ Layer* (video, image, text, music; outside the script track;
       │    attachable to a scene; otherwise timeline-positioned)     [documented; anchoring inferred]
       ├─ Speaker {label, color, voice?, avatar?} (drive-level, reusable) [documented]
       ├─ Comment → anchored to selected words; resolved → archive    [documented]
       └─ Translation → separate Composition per language (copy)     [documented]
```

- **Enables:** editing order, length and wording of media through text; scene boundaries that live at script positions, so they move with text edits (Claude's inference from "/" splits); comments that point at words.
- **Prevents:** any external consumer seeing the word-to-media binding. The API exports transcript files (SRT at caption level) but no word alignment or structure, and timeline XML carries clip cuts, not words.
- **Identity:** no documented IDs for words, scenes or layers; compositions have IDs (API header `X-Composition-Id`). Comments don't survive copying or duplicating a composition.
- **Versioning:** automatic project-level versions with author and date, preview and restore (restoring affects every composition); no diff; Underlord checkpoints per response, session-only.
- **Variants:** languages as copied compositions, with no link or stale flag.
- **Design context:** none. The nearest hooks are comments on words, markers and speaker records.

## 6. How it works

- **Authoring:** import or record → automatic transcription → edit text → add scenes, layers and captions → export, publish or hand off as a timeline.
- **AI:** Underlord applies edits (filler removal, Studio Sound, scenes, highlight reels, captions) behind per-response checkpoints; no per-change accept or reject (P-24 contrast).

- **Mechanisms:** reuse through shared project files and drive-level speakers; delivered output is republished; the rest is in sections 1 and 5.

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Surface: direct manipulation ↔ text | Text first, timeline for fine work | Editing speed for speech-led media | Layers and effects sit outside the text; non-speech media needs "wordless" tokens | Help: terms, layers |
| Source: hosted ↔ files | Hosted project, closed backup | Server-side alignment and synthesis | The editable asset can't leave the tool | Backups; timeline exports |
| Change: destructive ↔ typed | Four typed states per span | Reversible, legible edits | More concepts; the share of deletes vs ignores is invisible downstream | Delete vs ignore |
| AI role | Generates speech in place, gated | Fixes without re-recording | Voice clones need consent; English only | Regenerate |

## 8. Reversals and removals

- **R-134, scene rail removed.** The scene rail (scene cards beside the script) was added in 57.1.1 (7 Feb 2023, Softpedia; blog of 8 Feb 2023) so scenes would "feel a little more like slides". "The new timeline" changelog says "Scene rail has been removed", with scenes moved into the timeline and a Storyboard overview; stated reason: a more streamlined editor. The entry is undated; the new timeline was on by default in Labs with a temporary opt-out, and all users were to move later. Dating is indirect but bounded: a vendor feedback post on the new timeline is dated 15 May 2025, and scene-sidebar complaints run from 21 Jun 2025 to May 2026 ("my editing time has increased by 2x"), with no staff reply found. Claude's read: long media needs a structural index beside the text, and time-based views don't supply one.
- **Lineage notes (weak dating):** Release Version 103 (undated; about early 2025 by version cadence) retired "Overdub" as "confusing", splitting it into Regenerate and AI Speakers, and sunset Classic projects. Prompt templates gave way to skills on 30 Nov 2026 with no conversion. The Hedra avatar model was turned off on 16 Apr 2026 (confirms R-17).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 7 | Exported assets aren't editable | Solved inside the project (edit text, media follows); exports flatten or keep only cuts; nothing re-imports | Timeline exports; FCPXML request |
| 1f | Lock-in | Closed `.debackup`; the API has no structure read | Backups; OpenAPI |
| 1a | No version control | Project-level autosave versions, no diff | Version history |

Nothing notable on: 1b–1e, 1g, 2–6, 8–10.

## 10. Distribution and standing

Free tier plus subscriptions, now with an API and MCP; no adoption data gathered. ID-market check: Camtasia Audiate edits audio by its transcript and passes cuts to the Camtasia editor (vendor page, 31 Aug 2026); Synthesia's update page doesn't say whether script edits re-render.

## 11. What users say

Few threads checked. Premiere users relink by hand because Descript XML points at uploaded MP4 copies (Adobe community, Oct 2024 to Mar 2025).

## 12. Implications for SuperStructure (all Claude's leans)

- **Cards:** P-137 and P-138; extends P-08; confirms R-53, R-17 and the P-04 limits; contrast P-24.
- **Pitfalls:** an editable asset that exists only in a host service; translations as overwrite-on-refresh copies; voice synthesis without an origin mark on the span.
- **Feature scope:** narration script as the source of narration audio, with word-anchored cues for slides and animations and typed edits (cut, ignore, correct, regenerate) · Later, designed for in v1.
- **ADR candidate:** a media-alignment record (word or segment → media span, with the producing aligner or synthesizer and its revision) as a derived record under the derived-from relation · Armature.
- **Open question:** new evidence for "Should every kind of dependent…" (see proposals).

## 13. Gaps

- No hands-on use, so word, scene and layer identity and the storage of regenerated spans are inferred. It is unverified whether a regenerated span re-renders when its text changes again.
- Whether layers anchor to words or only to scenes and time; comment behaviour when anchored words are deleted.
- Edit-in-Descript schema fields; the OpenAPI spec was read only to 100k of 120k characters.
- Release date for v103; the new timeline's date rests on feedback-board dates (May–Jun 2025). A sample XML export, API key or trial would settle most of this.

## 14. Sources

All accessed 2026-12-05.

- [Descript help: Delete vs ignore](https://help.descript.com/script-editing/delete-vs-ignore.md)
- [Descript help: Edit like a doc](https://help.descript.com/getting-started/edit-like-a-doc.md)
- [Descript help: Correct your transcript](https://help.descript.com/script-editing/correct-your-transcript.md)
- [Descript help: Wordless media](https://help.descript.com/script-editing/wordless-media.md)
- [Descript help: Terms and concepts](https://help.descript.com/descript-terms-and-concepts)
- [Descript help: Projects overview](https://help.descript.com/working-in-projects/overview)
- [Descript help: Layers and clips overview](https://help.descript.com/visuals/working-with-layers-and-clips-overview.md)
- [Descript help: Attaching a layer to a scene](https://help.descript.com/visuals/attach-layer)
- [Descript help: Regenerate overview](https://help.descript.com/script-editing/regenerate-overview.md)
- [Descript help: Timeline exports](https://help.descript.com/export-and-share/timeline-exports.md)
- [Descript help: Dubbing](https://help.descript.com/repurpose/dubbing.md)
- [Descript help: Translate captions](https://help.descript.com/repurpose/translate-captions.md)
- [Descript help: Version history](https://help.descript.com/working-in-projects/version-history)
- [Descript help: Backups](https://help.descript.com/working-in-projects/backups.md)
- [Descript help: Underlord revert](https://help.descript.com/ai-assistant/revert.md)
- [Descript help: Project comments](https://help.descript.com/collaboration/project-comments.md)
- [Descript help: Descript API](https://help.descript.com/api-and-mcp/api)
- [Descript developers](https://help.descript.com/developers)
- [Descript OpenAPI spec 1.2](https://help.descript.com/developers/openapi.json)
- [Descript developers: Edit in Descript](https://help.descript.com/developers/partners/edit-in-descript.md)
- [Jentic: Descript API endpoints](https://jentic.com/apis/descriptapi.com/descriptapi.md)
- [Descript changelog: The new timeline is on](https://descript.canny.io/changelog/the-new-timeline-is-on)
- [Descript changelog: Release Version 103](https://feedback.descript.com/changelog/release-version-103)
- [Descript changelog: Introducing AI Speakers](https://feedback.descript.com/changelog/introducing-ai-speakers)
- [Descript changelog: Season 6 (v91)](https://feedback.descript.com/changelog/descript-season-6-release-version-91)
- [Descript changelog: Release roundup, 5 Jun 2025](https://feedback.descript.com/changelog/release-roundupjune-5th-2025)
- [Descript changelog index](https://descript.canny.io/changelog)
- [Descript blog: Scene rail, set free canvas](https://www.descript.com/blog/article/new-in-descript-scene-rail-set-free-canvas-improvements-tons-of-bugs-crushed-more)
- [Descript feedback: Removing scene sidebar is a mistake](https://feedback.descript.com/feature-requests/p/new-timeline-changes-are-buggy-removing-scene-sidebar-is-a-mistake)
- [Descript feedback: Give feedback on the new timeline (15 May 2025)](https://feedback.descript.com/feature-requests/p/give-feedback-on-the-new-timeline) (verifier)
- [Descript feedback: I miss the scenes being in the sidebar (21 Jun 2025)](https://feedback.descript.com/feature-requests/p/i-miss-the-scenes-being-in-the-sidebar) (verifier)
- [Descript feedback: Final Cut Pro XML round trip](https://feedback.descript.com/feature-requests/p/final-cut-pro-xml-roundrtip)
- [Engadget: Descript redesign with write mode (15 Nov 2022)](https://www.engadget.com/descript-video-editor-redesign-write-mode-144520552.html) (independent)
- [Softpedia: Descript changelog](https://www.softpedia.com/progChangelog/Descript-Changelog-261943.html) (independent)
- [Adobe community: Descript exports and original clips](https://community.adobe.com/t5/premiere-pro-discussions/best-workflow-for-using-descript-exports-and-replacing-sample-clip-with-originals/td-p/14942128) (independent)
- [TechSmith: Camtasia AI text-based editing](https://www.techsmith.com/camtasia/features/ai-text-based-editing/)
- [Synthesia: Editing in the script box](https://www.synthesia.io/updates/editing-in-the-script-box-ai-video-assistant-3-0)
- [Descript help: No longer supported](https://help.descript.com/hc/en-us/articles/36189168488077-This-version-of-Descript-is-no-longer-supported)

Failed or redirected fetches: docs.descriptapi.com redirected to help.descript.com/developers (fetched); the OpenAPI spec was read to 100k of 120k characters.
