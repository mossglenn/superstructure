Snapshot as of 2026-12-03. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#4078651c-6495

# Review: deliberate-lesson-planning

Deliberate Lesson Planning (GitHub `dmg-arts/deliberate-lesson-planning`, MIT, © 2026 David Gaspar) · as of 2026-12-03 (first reviewed 2026-11-25; backfilled to v2 2026-12-03) · reviewer: Claude · Light · **type 4, Design and mapping** (single-lesson planning form; borderline) · basis: desk research and source reading from a full git clone; hands-on: no; Amos's notes: no · 31 sources opened (14 new) · **evidence tier B** (code only for the tool; the independent pages are about other products).

**Expected idea:** an offline PWA whose exported PDFs reopen for editing, a direct take on problem 7 · **Held?** yes, for this app only · **Matches queue description?** yes.

## 1. What's different here

- **The export is the source, carried twice (Extends P-39).** Each PDF holds the plan's JSON as a standards-visible attachment (`/EmbeddedFiles` plus `/AF`) and as a `%%DLP-DATA:` comment found by one regex, with no PDF parsing; a test strips the comment to prove the fallback. New this backfill: three shipped precedents work the same way (LibreOffice Hybrid PDF, Illustrator's "Preserve Illustrator Editing Capabilities", draw.io), and none detects edits made to the PDF elsewhere. Silent loss of outside edits is the pattern's norm.
- **Loss checked by test (Extends P-104).** `test-layout.mjs` re-extracts text with poppler and asserts every typed character survives, a blank plan prints all twelve headings, and every field round-trips byte-identical (from code).
- **One schema drives form and PDF (Confirms P-07),** with a shared palette so screen and print can't drift.
- **Instructive failure: identity dropped at the export boundary (correction).** Drafts have identity (a UUID, `createdAt`, `updatedAt` per IndexedDB record), but export writes only the field map and never uses the envelope's `extra` slot. Every reopen mints a new UUID, so the README's "your plan moves with it" makes unrelated copies (from code). The 13 Oct 2026 revision adds a second gap: prompts changed under unchanged field IDs, one in meaning, and the envelope records no form revision, so old answers reopen under new prompts. P-52 solves that by re-keying.

*If it disappeared,* no unique idea would be lost; it is the clearest small example of P-39's two channels and their limits.

## 2. Snapshot

A dependency-free offline web app that fills one fixed worksheet, "Teaching on Purpose · Deliberate Lesson Model (Worksheet: Practice / Group)", and exports a print-ready PDF that the app can reopen. Its users appear to be one programme's instructors (the guidance refers to "cadets"); the worksheet's model has no public trace.

## 3. Baseline check (type 4)

| Baseline item | Status | Note |
|---|---|---|
| Objective or outcome list | Partial | One free-text objective per lesson |
| Coverage or orphan view | Missing | |
| Export to documents or LMS | Present | PDF only |
| *Usually missing:* framework mapping; design-to-build link; checks that block | Missing | |
| *Usually missing:* rationale; typed evidence | Partial | Rationale prose in two fields; assessment type is an enum |
| *Usually missing:* payoff for the data-entry person | Partial | The instructor gets the print and a reopenable file; no computed help |

Beyond baseline: P-39 and P-104 (section 1). Type 4 has no review lens.

## 4. Facts

- **Maturity:** 4 commits by one author, 7 Sep–18 Oct 2026 (first commit 3,190 lines; full history from git clone, Dec 3); unchanged since 18 Oct. 0 stars, 0 forks, no releases or CHANGELOG. All four commits carry a Claude co-author trailer (Opus 5, then 5.5).
- **Output standards:** PDF 1.7 from its own writer. No SCORM, xAPI, QTI or HTML.
- **Source format and openness:** open JSON envelope inside each PDF; code MIT; worksheet content "reproduced here with that author's involvement" (README).

## 5. Data model

```
IndexedDB "plans" (keyPath id)                                   [from code: storage.js]
  LocalRecord { id: UUID, createdAt, updatedAt, data: Plan }      id never leaves the device
Plan = flat map, 30 keys, fieldId -> string                       [from code: schema.js]
  header  topic, course, level ∈ {Ka,Kb,P1,P2,P3}
  part 1  objective, assessmentType ∈ {Diagnostic,Formative,Summative}, assessmentMethod,
          hook, input, guided, independent, closure
  part 2  feedUpWhen ∈ {Hook,Input,Guided,Independent,Closure}, feedUpNotes, checkpointAfter,
          checkpointNotes, feedForward, toneIntended, toneFeedbackPoints, toneSignals
  part 3  startingIntensity ∈ {Green,Yellow,Red}, intensityRationale, scaffold1..4,
          signal1..3, redNotUntil, redWhy
Schema (code, not data): META, COLORS, HEADER_FIELDS, STAGES[{id, number, title,
  fields[{id, number, label, type, help, choice{id, options}, lead{id}}]}]   [from code]
Envelope in each PDF {format, version: 1, savedAt, data: Plan}   [from code: embed.js]
  (extra slot unused; no plan id, no form revision)
  carried as attachment lesson-plan.json (/EmbeddedFiles + /AF) and %%DLP-DATA:<base64>
  PDF trailer /ID = 16 random bytes per export, unrelated to the plan  [from code: writer.js]
Import: {...emptyPlan(), ...envelope.data} -> new LocalRecord with a fresh UUID  [from code: app.js]
```

- **Identity:** field IDs are the only durable keys, decoupled from labels, so the 13 Oct revision reworded 12 labels and help strings without breaking old files (commit message). But `scaffold2` went from "Partial Cues · Green / Yellow" to "· Yellow", and nothing marks which prompt an answer was written to (Claude's inference).
- **Relations:** the only typed cross-reference, `feedUpWhen`, stores a display string ("Guided"), not the field ID `guided`, so renaming an option would orphan stored values (inferred). Objective, assessment and checkpoint are unlinked prose, though the footer demands "explicit connections".
- **Unknown fields** survive import (object spread), unseen (inferred). **Versioning:** none; autosave overwrites, and each PDF is a dated snapshot.
- **Where design context could attach:** a `feedUpWhen`-style typed reference from assessment to objective; the unused `extra` slot for plan ID and form revision.

## 6. How it works (beyond baseline only)

- **Authoring model:** direct form entry with autosave; no reuse, templates or localization.
- **Design context:** a three-part backward-design worksheet with a mastery gate in help text ("8+ of 10, on two separate sessions", added 13 Oct). Nothing reads the fields.
- **Handoff:** the PDF, by share sheet or mail draft; deliberately no Drive sign-in (OAuth breaks offline use; a shared upload target risks student data).
- **QA:** export-integrity tests; a warning when storage is blocked. **AI:** none.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | None |
| Updating a delivered course | Not applicable; a new export is a new file |
| Localization and variants | None; English only |
| Identity of items and records | Local UUID per draft, dropped at export; field IDs stable across wording revisions |
| How AI writes reach content | Not applicable |
| How review or sign-off binds to content | Not applicable |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Source | Files (the PDF) | Offline, no account | No identity, no merge | app.js |
| Change | IDs kept, labels revised | Old plans keep loading | Answers silently re-labelled | commit 7cb6ed6 |
| Design context | Displayed | Objective frames the form | Prose links; nothing checks | schema.js |
| Round trip | Embedded data canonical | Lossless reload | Outside edits ignored (as in LibreOffice, Illustrator, draw.io) | embed.js; Adobe forum |

## 8. Reversals and removals

None. The full history (4 commits, read from a git clone) was checked; there are no releases or CHANGELOG. The 13 Oct 2026 revision (Blueprint Worksheet → Practice / Group, Stage → Part, learners → cadets, revised scaffolding and overload wording) changes content, not a design decision, so it is not logged as a reversal.

## 9. Against Amos's problem list (notable rows)

| # | What this tool does | Evidence |
|---|---|---|
| 3 | Objective, assessment and sequence printed side by side, linked only in prose | schema.js |
| 5 | Worse: each reopen or device move makes an unrelated copy | app.js, storage.js |
| 6 | Forces rationale fields (intensity, Red timing, "what good looks like") | schema.js |
| 7 | The export is the editable asset, in this app only; outside edits are dropped | embed.js |
| 8 | Objective is item 2, read by nothing | schema.js |
| 9 | Tests prove no typed content is lost; no pedagogical checks | test-layout.mjs |

Nothing notable on: 1a–1g, 2, 4, 10.

## 10. Distribution and standing

Channel: none (one programme's worksheet). No adoption data to explain.

## 11. What users say

Nothing found (no issues, reviews or mentions; Dec 3).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** no new card. Extends P-39 (three shipped precedents; outside edits silently lost in all four), P-104 (loss asserted by tests). Confirms P-07; evidence for P-52's problem (a meaning change under a kept ID).
- **Pitfalls:** dropping record identity at the export boundary; an envelope `version` that names the file format but not the form revision the answers were written to; typed references stored as display strings.
- **Feature scope:** no new candidate. The existing "identity envelope" candidate from the first review stands.
- **ADR candidates:** evidence for the existing export provenance envelope: "schema version" must name the content-model revision, not just the envelope format (from deliberate-lesson-planning backfill).
- **Open questions:** new evidence for "When an exported file is read back, what happens to edits made outside the tool?": three shipped hybrid formats also don't detect them.

## 13. Gaps

- No hands-on use. Running the repo's own tests was refused this session, so PDF-tool survival (Preview, print-to-PDF, compressors) is still untested.
- Worksheet origin not public (Dec 3 search found nothing).
- Illustrator's "Acrobat edits are always lost" is a community member's claim; Adobe staff say only that changes in one "will not reflect" in the other. LibreOffice bug 142051 was unreadable (bot wall).
- Data-model inferences (orphaned option values, unseen fork fields, re-labelled answers) are from code, not tested.

## 14. Sources

Tool (read from a full git clone on 2026-12-03 unless marked 2026-11-25):
- [Repo page](https://github.com/dmg-arts/deliberate-lesson-planning) (2026-11-25); [git history, 4 commits](https://github.com/dmg-arts/deliberate-lesson-planning/commits/main) (via clone, 2026-12-03)
- Commits [722a513](https://github.com/dmg-arts/deliberate-lesson-planning/commit/722a513), [7cb6ed6](https://github.com/dmg-arts/deliberate-lesson-planning/commit/7cb6ed6e3f4437ecf40a671406c53ae78a2ba0f3), [c1a3128](https://github.com/dmg-arts/deliberate-lesson-planning/commit/c1a3128620b4d40d3841a8b944dce0c244d56cbb), [6831adb](https://github.com/dmg-arts/deliberate-lesson-planning/commit/6831adb82310828e860f77734816f2f37d46b713) (via clone, 2026-12-03)
- [README.md](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/README.md), [js/schema.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/js/schema.js), [js/pdf/embed.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/js/pdf/embed.js), [js/pdf/writer.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/js/pdf/writer.js), [js/pdf/layout.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/js/pdf/layout.js), [js/app.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/js/app.js), [js/storage.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/js/storage.js), [js/form.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/js/form.js), [tools/test-layout.mjs](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/tools/test-layout.mjs) (2026-11-25, re-read 2026-12-03)
- [js/share.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/js/share.js) (new, 2026-12-03)
- [js/pdf/encoding.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/js/pdf/encoding.js), [sw.js](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/sw.js), [package.json](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/package.json), [LICENSE](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/LICENSE), [manifest.webmanifest](https://raw.githubusercontent.com/dmg-arts/deliberate-lesson-planning/main/manifest.webmanifest) (2026-11-25)

Precedents and comparisons:
- [Export a diagram to a PDF file (draw.io)](https://www.drawio.com/doc/faq/export-to-pdf) (2026-11-25, re-read 2026-12-03)
- [ZUGFeRD and Factur-X (PDFlib)](https://www.pdflib.com/pdf-knowledge-base/zugferd-and-factur-x/) (2026-11-25)
- [LibreOffice users list: Hybrid PDF opens in Draw, 31 Dec 2023](https://listarchives.libreoffice.org/global/users/2023/msg00855.html) and [reply, 1 Jan 2024](https://listarchives.libreoffice.org/global/users/2024/msg00003.html) (2026-12-03)
- [LibreOffice bug 152661: Hybrid PDF size doubles with embedded ODT](https://www.libreoffice.org/bugzilla/show_bug.cgi?id=152661) (2026-12-03)
- [How to make editable hybrid PDFs (desdelinux, 2012/2015)](https://blog.desdelinux.net/en/how-to-make-editable-hybrid-pdfs/) (2026-12-03)
- [Adobe forum: Illustrator opens a different file than Acrobat shows (2022)](https://community.adobe.com/t5/illustrator-discussions/open-file-different/m-p/12814654) (2026-12-03)
- [Adobe forum: Reader doesn't show Illustrator edits (2024)](https://community.adobe.com/t5/acrobat-reader-discussions/acrobat-reader-does-not-show-edits-in-a-pdf-document-made-in-illustrator/m-p/15023249) (2026-12-03)
- [Adobe forum: Preserve Editing fails to embed AI data (2025)](https://community.adobe.com/t5/illustrator-discussions/illustrator-pdf-save-with-preserve-editing-capabilities-fails-to-embed-ai-data/td-p/15359436) (2026-12-03)

Failed: LibreOffice bug 142051 (bot wall); running the repo's tests (refused this session). Search for the worksheet's origin returned no relevant pages (2026-12-03).
