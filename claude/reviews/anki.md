Snapshot as of 2026-12-04. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#7760273f-50fd

# Review: Anki

Anki 26.09.x desktop and its Rust core, rslib (Ankitects Pty Ltd, Damien Elmes and contributors, Australia; AGPL-3.0) · as of 2026-12-04 · reviewer: Claude · depth: Light · tool type: Adjacent field, spaced repetition (Adjacent fields map row "Spaced repetition"; "Practice and retrieval" is still under Types not yet baselined) · basis: desk research (shallow clone of ankitects/anki at c5e7d84, 3 Dec 2026, with the manual's source in `docs-site/`; release pages; the AnkiHub and AnkiWeb forums). Hands-on: no. Amos's notes: no · 14 sources opened plus about 25 source files (5 searches) · evidence tier: B (code and project docs; independent evidence is forum threads only)

**Expected idea:** Note fields rendered through card templates: one fact, many practice forms · **Held?** Yes, and it goes further than expected. The template doesn't only render a practice item. Whether the template's front renders non-empty decides whether the item exists at all · **Matches queue description?** Yes

## 1. What's different here

1. **Practice items derived as record × template, existing only where the front renders non-empty (New, P-131).** A note (one record of named fields) gets one card per card template of its note type. A card exists only if that template's front would render something from the note's non-empty fields. Literal text doesn't count (`template.rs::template_is_empty`). The manual says special fields don't count either, but current code treats every special field except `{{FrontSide}}` as non-empty (`{{Tags}}` only when the note has tags), so a front containing `{{Card}}` or `{{Deck}}` would generate a card (`cardgen.rs::new_cards_required_normal`; manual and code drift, Claude's read of the code). One exception to the rule: a new note whose templates generate nothing still gets a blank card 1, so every note has at least one card (manual, Adding Empty Notes; `ensure_not_empty`). Conditionals make this a declarative rule: `{{#Expression}}…{{/Expression}}` around the whole front means "make this card only if Expression is filled". The stock "Basic (optional reversed card)" type works this way, with an "Add Reverse" field the learner never sees. Adding a template, or editing any front, generates the missing cards across every existing note at once (`generate_cards_for_notetype`, called from `update_cards_for_changed_templates`). The rule is asymmetric. When an edit fills a field, the cards appear. When an edit empties one, nothing is deleted: the card stays, flagged only when the user runs Tools → Empty Cards, which lists what it will delete (manual; `emptycards.rs`). Learner state lives on the card: scheduling on the card row, review log rows keyed by card ID. The card has its own ID and is identified logically by note ID plus template ordinal; no database constraint enforces that pair, only the generation logic (schema has only `ix_cards_nid`). Individual cards can't be deleted, because the next edit would just regenerate them (manual, Browsing). Cloze types replace the rule with one card per cloze number found in the field (`c1`…`c500`).
2. **Shared-deck updates: guid match, whole-note last-writer-wins, and field IDs added late (Extends P-70; counter-example to P-01).** Notes carry a `guid` that survives export and import. On `.apkg` import, a note with a known guid is replaced whole if the incoming `mtime` is newer (the default), always (whenever the mtimes differ), or never (23.10+). There is no per-field merge, and the code itself has a TODO for "merged in fields" (`apkg/import/notes.rs`). The update is refused if the note type's "schema" differs. That means field count, template count and each field and template matching by ID, or by name when either side lacks an ID (`equal_schema`, `merge.rs`). Edits to template HTML don't block updates (FAQ). Field and template IDs exist only for notetypes made in Anki 23.10 (1 Nov 2023) or later. They were added in commit 14de8451, "Merging Notetypes on Import (#2612)", on 9 Sep 2023, and first shipped in 23.10, matching the proto comment. The manual's "2.1.67" is an error: no 2.1.67 was ever released, and the version went from 2.1.66 to 23.09 on 7 Sep 2023 (from git history). Older shared types match by name, and an add-on exists to stamp IDs onto them. The per-field override that P-01 describes appears only outside core. AnkiHub protects fields per note, per card or per deck, and the community page says edited fields in one deck have been protected automatically since August 2026.
3. **Structural edits are a separate change class that gives up merge sync (an instructive cost; recorded under P-131's limits rather than as a card).** Adding, removing or reordering a field or template, changing the sort field, or changing a note's type stamps a collection-level schema time (`set_schema_modified` in `schemachange.rs`). Anki warns before the edit. The next sync is then one-way: the user keeps either the local or the AnkiWeb collection, and changes on the other side are lost (manual, Syncing; `sync/collection/status.rs`). Merging note types on import also forces this (manual, Packaged Decks).
4. **Styles as rules, scoped to the record type (Confirms P-07; extends the P-06 presentation note).** Each note type has one CSS string, shared by all its cards. It gets per-template classes (`.card1`), platform and night-mode classes, and wrapper classes the author writes into templates for per-field styling (manual, Styling). Presentation filters sit at each insertion site: `{{text:}}`, `{{furigana:}}`, `{{hint:}}`, `{{type:}}`, `{{cloze:}}`, `{{tts en_US voices=…:Field}}`. The field record carries only editor settings: font, size, RTL (editing only) and plain-text mode (`notetypes.proto`). So a field rendered on several templates repeats its filters at each site, which matches what docxtpl showed (P-06 limits). There is no stylesheet above the note type. Cloning a note type copies its CSS, and the copies then drift apart.

**Most instructive failure: positional identity at the structural layer.** `notes.flds` is a single string with fields joined by 0x1f, in ordinal order (schema11.sql). The `fields` and `templates` tables are keyed `(ntid, ord)`, and cards hold a template ordinal. Every structural edit rewrites every note of the type (`reorder_fields`). Deleting a template deletes its cards and their scheduling state (`update_cards_for_changed_templates`). Their review-log rows stay behind, orphaned and pointing at card IDs that no longer exist (`remove_card_and_add_grave_undoable` deletes only from `cards`; from code). For about 15 years, shared-deck updates broke whenever an author added a field. Minted field and template IDs arrived only in 2023 (R-129).

*If Anki disappeared, the lost idea would be item 1:* practice items generated from a record by templates, whose existence is a rule over the record's values, with learner history on each derived item.

## 2. Snapshot

Anki is a free, open-source spaced-repetition flashcard system (desktop, AnkiWeb, AnkiMobile, the community AnkiDroid). It is the reference tool for medical-school and language learners, who rely heavily on shared decks (AnKing via AnkiHub). Instructional designers don't use it as an authoring tool.

## 3. Baseline check

No baselined type. Against the Adjacent fields map row: the expected pattern ("note fields rendered through card templates") is confirmed. The expected link to terms as values holds only partly. A note is a typed term record, but its presentation and language live in the templates, not on the field. The adjacent lens was applied: depth went to the note → template → card mechanism, identity, propagation and styling. FSRS and scheduling get a line.

## 4. Facts

- **Maturity:** first released 2006; current 26.09.5 (apps.ankiweb.net, Dec 2026); last commit 3 Dec 2026. Tags: 2.1.28 on 20 Jul 2020 (release commit 17 Jul), 23.10 on 1 Nov 2023. Active core team and a large add-on ecosystem.
- **Source and output:** SQLite collection (`.anki2`, with `.apkg` and `.colpkg` packages), a protobuf backend API, and CSV or text import with `#guid column`, `#notetype column` and `#deck column` headers (2.1.54+). Practice runs only in Anki clients: there is no SCORM or xAPI.
- **Scheduler:** FSRS was integrated in 23.10, with per-user parameters fitted from the review log, and the v2 scheduler was dropped (23.10 notes). Out of scope beyond this line.

## 5. Data model

```
Collection (SQLite; schema 18)                                   -- from code
 notetypes(id, name UNIQUE, mtime, usn, config: Notetype.Config)
   Config{kind NORMAL|CLOZE, sort_field_idx, css, latex_pre/post,
          reqs[legacy per-template Any/All field ords],          -- kept for old clients
          original_stock_kind (2.1.62+), original_id (import source id, 23.10)}
 fields(ntid, ord, name UNIQUE per ntid, config)  PK (ntid, ord)
   Field.Config{font_name, font_size, rtl, plain_text, sticky, description,
                exclude_from_search, prevent_deletion, tag, id?}  -- id: "merging on import"
 templates(ntid, ord, name UNIQUE per ntid, mtime, usn, config)  PK (ntid, ord)
   Template.Config{q_format, a_format, q/a_format_browser, target_deck_id, id?}
 notes(id, guid, mid→notetypes, mod, usn, tags, flds = f0␟f1␟… by ord,
       sfld, csum[first-field checksum for dupes])
 cards(id, nid→notes, did, ord→template ord | cloze n-1, type, queue, due, ivl,
       factor, reps, lapses, …, data[FSRS memory state])
 revlog(id, cid→cards, ease, ivl, lastIvl, factor, time, type)
 col.scm = schema-modified stamp → forces one-way sync when newer than last sync

Card existence (from code: cardgen.rs, template.rs)
 NORMAL: card(note, t) exists ⇔ front(t) renders a field/conditional with
         non-empty content (whitespace, <br>, <div> count as empty; literal text ignored);
         special fields other than FrontSide count as non-empty in code
         (Tags only if tagged), contrary to the manual
         added on note edit, template add or front edit; never removed automatically
         a new note that generates no card gets a blank card ord 0
 (note, ord) uniqueness enforced by generation logic only; no DB constraint
 CLOZE:  card(note, n) exists ⇔ {{cN::…}} appears in a field used by {{cloze:}}
Template language (from code, documented): {{Field}}, {{#F}}…{{/F}}, {{^F}}…{{/F}},
 filters text|type|type-cloze|hint|cloze|cloze-only|furigana|kana|kanji|tts <lang> …,
 special fields FrontSide, Card, Deck, Subdeck, Tags, Type, CardID, CardFlag
```

- **Identity:** notes have a numeric ID (local) and a `guid` (portable; import key). Note types are matched by ID on import, with `original_id` re-finding an earlier duplicate. Fields and templates are matched by optional minted ID, else by name, while storage and cards use the ordinal. A field rename rewrites the template text by name (`rename_and_remove_fields`), so templates hold names, notes hold positions and cards hold ordinals.
- **Versioning:** none for content. `mtime` and `usn` exist only for sync. There is no note or template history beyond undo and backups. Review logs point to the card, not to the template or note version shown.
- **Variants:** no audiences, editions or locales. A second language is either more fields plus more templates, or separate notes. The `tts` language is hard-coded per insertion site. Anki localizes its own UI with Project Fluent (`ftl/`) but gives deck content nothing.
- **Design context:** none. The nearest hooks are tags (hierarchical, `A::B`), the note type itself and field descriptions. Nothing links a card to an objective.
- **Enables:** one edit to a record reaches every practice form, and one new template reaches every record. Generation is selective through a flag field. Learner history stays per practice form.
- **Prevents:** knowing why a card exists or was not generated, since the rule is implicit in template text. It also prevents structural evolution without losing learner state (template delete drops cards and scheduling and orphans their review log) or blocking collaboration (one-way sync), and shared updates that keep local edits.

## 6. How it works

- **Authoring:** choose a note type (stock: Basic, Basic and reversed, Basic optional reversed, Basic type-in, Cloze, Image Occlusion since 23.10), fill fields, and cards follow. Image Occlusion is a cloze-class note whose occlusion shapes are stored in a field, one card per shape or group. Deleting a shape leaves its card for Empty Cards (manual).
- **QA:** checks that block saving a note type: template syntax, a front that references no field, duplicate fronts across templates, and a cloze type without `{{cloze:}}` (`notetype/mod.rs`). Empty Cards is a reviewed cleanup report. Check Database has recovered rather than deleted inconsistent notes since 2.1.28.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | `.apkg` re-import by guid replaces whole notes (if newer, always or never); refused if note-type structure differs, unless merged (23.10+, full sync); per-field protection only in AnkiHub |
| Updating delivered practice (learner progress) | Note updates keep all card scheduling; template removal deletes cards and scheduling, orphaning their review log; "Change Note Type" maps fields and templates by old→new ordinal and keeps scheduling (one-way sync) |
| Localization and variants | None for content |
| Identity of items and records | guid per note; card ID, logically (note, template ordinal), not DB-enforced; field and template IDs optional, 23.10+ |
| How AI writes reach content | None in core |
| How review binds to content | None |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Item existence: listed ↔ derived | Derived by render rule | Zero-effort fan-out; selective cards by flag | Rule hidden in HTML; no "why"; a front wrapped wrongly silently changes generation | Manual; code |
| Removal: automatic ↔ reviewed | Additions automatic, removals reviewed | No silent loss of learner history | Orphan cards persist until someone runs the report | Manual |
| Reuse: copy ↔ link ↔ link with override | Copy with guid re-match, whole-record overwrite | Simple; scheduling kept | Local edits lost or updates refused; overrides live outside core | Code; AnkiHub |
| Change: content ↔ structure | Structure as a separate class | Simple sync for content | One-way sync; collaboration breaks on schema edits | Manual; code |
| Styling scope | One stylesheet per record type | Rules, not per-card formatting | No shared theme across types; clones drift | Manual |

## 8. Reversals and removals

Checked: GitHub release notes for 2.1.28 and 23.10, tag dates, code comments, the manual's version notes. The 2.1.45 notes failed to load (rate-limited).

- **R-127, card generation: from a cached required-fields list to evaluating the template (2.1.28, tagged 20 Jul 2020).** Earlier versions decided card existence from a per-template cache of field requirements (`req`: Any or All of listed fields). 2.1.28 evaluates the parsed front against the note's non-empty fields and adds negated conditionals plus "a mix of required and optional fields" (release notes). The cache is still computed so older clients agree. The code comment's reason is that it "is not able to represent negated expressions or combinations of Any and All". Lesson (Claude's read): a derived rule cached apart from its source couldn't express the source's logic, and the fix was to compute it from the template itself.
- **R-128, cleanup that destroyed data replaced by recovery (2.1.28).** Notes with the wrong field count, a missing note type or missing cards "are now recovered instead of being deleted". Empty Cards no longer deletes notes by default. A template can be deleted even when some notes use only it, and those notes get a blank card 1 (release notes). Lesson: cleanup of derived structure must never delete source records.
- **R-129, identity for fields and templates: from position and name to minted IDs (23.10, 1 Nov 2023; code merged 9 Sep 2023).** Before this, shared-deck updates were refused whenever the note type changed ("Notes that could not be imported as note type has changed", forum, 18 Dec 2020, never answered). 23.10 added merging of note types on import plus always and never update modes. The merge relies on field and template IDs and falls back to names (manual). Lesson: positional schema identity blocked update propagation for years, and IDs added late leave legacy content matched by name.
- **Lineage:** schema 11 stored note types as one JSON `models` blob. Schema 15 split them into `notetypes`, `fields` and `templates` tables (from code; release unverified). Cloze numbers above 499 were dropped in 2.1.28.

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1c | No CSS-like styling | CSS per note type, with card, platform and night-mode classes | Manual |
| 5 | Collaboration duplicates files | Content merges in sync, but any structural edit forces a one-way overwrite | Manual; code |

Nothing notable on: 1a, 1b, 1d–1g, 2–4, 6–10.

## 10. Distribution and standing

Free desktop, AnkiDroid and web; paid AnkiMobile funds development. Standing comes from shared decks and communities (AnKing/AnkiHub for medicine). No adoption figures were gathered.

## 11. What users say

Forum threads center on shared-deck updates failing after note-type changes (2020) and on keeping personal edits through updates (AnkiHub community, 2024–2026). That need is why AnkiHub added field protection, and then automatic protection.

## 12. Implications for SuperStructure (all Claude's leans)

**In an ID tool:** term and fact records (a glossary entry, a procedure step, a part on a diagram) with typed fields, plus practice templates per record type: recognition, recall, typed answer, cloze, audio, image hotspot. Each record × template yields a practice item when the template's declared inputs are present. Adding "reverse recall" to a type generates items for every existing record. **Cost:** make the existence rule an explicit predicate on the template (fields required, a flag), not inferred from rendered HTML. Show why each item exists. Mint template and field IDs from day one, so learner records key on (record ID, template ID) and survive reorder. Give templates a retire state instead of deleting their items. Record per-field local overrides so shared updates merge (P-01). Treat structural change as a migration operation that syncs like other edits, not an overwrite. Put locale on the field value and presentation on the field record, not at each template site.

- **Cards:** P-131 (derived practice instances, new); the structure-change class is recorded as a P-131 limit, not a card. Extends P-70, P-06, P-07, P-48 and P-121 (contrast); counter-example to P-01 in core.
- **Pitfalls:** existence decided by rendered output; ordinals as learner-record keys; whole-record overwrite on update; deleting a template drops cards and scheduling and orphans their review log; a documented generation rule that has drifted from the code; a stylesheet per type with no shared theme.
- **Feature scope:** practice templates over term records with an explicit existence predicate · Later, designed for in v1. Template and field IDs plus a retire state · v1 (for the record model). Orphan-instance report before deletion · Later.
- **ADR candidates:** "Derived practice instances keyed by (record ID, template ID)" (Armature: identity of derived items and their learner history); "Structural schema changes as migration ops that sync" (Armature).
- **Open questions:** new evidence for terms as values (a term record with practice forms is a second consumer of the same record, beside text insertion) and for how shared content updates keep local edits.

## 13. Gaps

No hands-on use and no code run, so the special-field drift is from reading the code (and its unit tests), not from running it. The field and template ID dating is resolved from git history (23.10; the manual's 2.1.67 is wrong). The schema 15 release isn't verified. Whether `.apkg` note updates regenerate cards for newly filled fields wasn't traced (the update path is "without cards"; the package's own cards are imported). The 2.1.45 notes (Change Note Type rewrite) failed to load. AnkiHub's protection storage and its "August 2026" auto-protect date come from a community page only. Adoption numbers weren't gathered.

## 14. Sources

All accessed 2026-12-04. Code read from a shallow clone of [ankitects/anki](https://github.com/ankitects/anki) at c5e7d84 (3 Dec 2026).
- Code: `rslib/src/storage/schema11.sql`; `rslib/src/storage/upgrades/schema15_upgrade.sql`, `schema17_upgrade.sql`, `schema18_upgrade.sql`; `proto/anki/notetypes.proto`; `proto/anki/import_export.proto`; `rslib/src/notetype/cardgen.rs`, `schemachange.rs`, `merge.rs`, `emptycards.rs`, `notetypechange.rs`, `mod.rs`, `checks.rs`; `rslib/src/template.rs`; `rslib/src/template_filters.rs`; `rslib/src/import_export/package/apkg/import/notes.rs`; `rslib/src/notes/mod.rs`; `rslib/src/sync/collection/status.rs`; `ftl/`.
- Manual (source in `docs-site/manual/`, published at docs.ankiweb.net): templates/generation, templates/fields, templates/styling, editing (Customizing Fields, Image Occlusion), browsing (Change Note Type), syncing, importing/packaged-decks, importing/text-files; [Card Generation (live page)](https://docs.ankiweb.net/templates/generation.html); [FAQ: some updates were ignored because the note type has changed](https://docs.ankiweb.net/faqs/some-updates-were-ignored-because-the-note-type-has-changed.md).
- [Anki home](https://apps.ankiweb.net); [Release 2.1.28](https://github.com/ankitects/anki/releases/tag/2.1.28); [Release 23.10](https://github.com/ankitects/anki/releases/tag/23.10); tag dates from git.
- [AnkiHub: Protecting Fields and Tags](https://community.ankihub.net/t/protecting-fields-and-tags/165604); [AnkiWeb forum: Problem updating shared deck when note types has changed (18 Dec 2020)](https://forums.ankiweb.net/t/problem-updating-shared-deck-when-note-types-has-changed/5887.md); [CrowdAnki README](https://raw.githubusercontent.com/Stvad/CrowdAnki/master/README.md).

Failed: GitHub release page for 2.1.45 (rate-limited twice).
