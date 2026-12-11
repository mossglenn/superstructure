Snapshot as of 2026-11-28. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#f8e31e43-b1dc

# Review: Scenari / Opale

Scenari / Opale (publisher: Kelis, a cooperative; community: Association Scenari) · as of 2026-11-28 (originally reviewed 2026-11-21; backfilled to v2 2026-11-28) · reviewer: Claude · depth: Full · type: 2. Structured single-source and content management · basis: desk research; hands-on no; Amos's notes no · 47 sources opened (28 carried over, 19 new; 7 carried pages re-opened) · evidence tier: A. Most sources are French, paraphrased here.

**Expected idea:** A French XML publishing chain for courses in use for two decades: structured single-source authoring with SCORM, PDF and web outputs, where the document model is designed per need — single-sourcing built for education rather than borrowed from tech writing. · **Held?** yes · **Matches queue description?** yes. The backfill shows the strongest idea is the layer system built on top of the single source.

## 1. What's different here

- **Per-item derivation status in variant layers — New P-77.** A derived workshop overlays a reference workshop. It is used for translation, partner adaptation and next year's edition. Each item in it has an origin (inherited, overridden, or specific to the layer) and a reconciliation state (never marked complete, complete, or complete then "out of phase, to check"). That makes nine statuses. They show as explorer icons, can be searched and colour-coded, and can be changed in bulk. Inherited items can be marked complete too, so a translator's coverage includes content the layer never touched. Source: Kelis training booklet, 12 Jul 2022 (vendor). This answers P-04's open limit on how divergence is displayed. Gaps: what triggers "out of phase" is undocumented (a reference change after completion is Claude's inference), and no diff view is described.
- **Working layers that merge back item by item — Extends P-04.** A working layer is a synchronized draft over the reference.
  - Each item is unchanged, modified, created or deleted. An "Items à valider" tab lists the pending ones (6.2, Jun 2023), and each is validated or abandoned.
  - Reference changes flow in automatically, except into items already modified in the layer.
  - Teams use it to prepare the new academic year, then validate into the main workshop (association webinar, 18 Sep 2025).
  - Derived layers never merge back; working layers do. One overlay mechanism serves both.
- **Scenarist tier with typed preset items — New P-78.** A scenarist sits between the modeller, who writes the schema in SCENARIbuilder, and the author.
  - In Parcours 25 the scenarist makes "Types" items that bundle settings and sets up the authors' workshop; Parcours 26 adds summary Types (Kelis, Jun 2026).
  - Progress' 26.0.2 ships five ready-made adaptive scenarios that a scenarist can modify or replace (Oct 2026).
  - Configuration becomes content items that authors reference. This has shipped in the newer models only, not in Opale.
- **Live LMS delivery that versions only when it must — Extends P-37.** LTI-suite 26 cuts a new resource version only when two things are both true: the structure changed (for example a quiz answer or a learning path), and learners have already used the resource. Other edits go live in place (Kelis, 25 Jun 2026). How learner traces carry across versions is undocumented.
- **Most instructive failure:** twenty years of rigorous content structure and still no design structure; in Opale 26 objectives are still one free-text field. *If Scenari disappeared,* the idea lost would be an overlay that tracks, item by item, whether a variant still matches its source.

## 2. Snapshot
Scenari is an open-source family of "editorial chains". Authors fill typed XML items, and generators publish web, PDF, OpenDocument, slideshow, SCORM and Moodle quiz XML. Opale, its course model (UTC Compiègne, 2006), serves francophone universities, ministries and training bodies, and is niche elsewhere.

## 3. Baseline check
Type 2.

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| Reuse by reference, "where used" | Present (where-used unverified) | Several public workshops as libraries since 6.5 (Nov 2026) |
| Several outputs | Present | Plus Moodle quiz export (2020) |
| Style separate from content | Present | Skins |
| Lifecycle states; per-item history | Present | History plus a version comparator on servers (Jun 2025) |
| Translation via XLIFF or derived layers | Present | "Translation" mode with a remaining-work tab and side-by-side reference (6.2) |
| Partial: term values bound to presentation | Missing | Glossary entries are referenced definitions, not values |
| Usually missing: design context | Missing | One free-text objectives field |
| Usually missing: approachable onboarding | Missing | Confirmed (UBE) |

**Beyond the baseline:** per-item derivation status; working layers; user-defined models (SCENARIbuilder); a scenarist tier; structure-triggered LTI versions; automatic adaptation of older-model content on import (6.4, Sep 2025).

## 4. Facts
- **Maturity:** about 27 years. Scenari 6.5 shipped about Jul 2026 (6.5.5 by Nov); Opale is at 26.0.4. Branches 6.2–6.4 are still maintained (Sep 2026).
- **Vendor, pricing:** Kelis publishes the core; the association runs MyScenari, a free hosted tier with "no guarantee". Software is free (MPL, GPL, LGPL or CeCILL); support starts at €1,500 membership; micro-donations bring in about €5 a month (Oct 2026). Kelis joined ECTEG in Dec 2025.
- **Standards and source:** SCORM (2004 favoured by LTI-suite 26); LTI 1.1 and 1.3; no xAPI or cmi5 found. Source is open XML items. Model sources sit in a public SVN (project says; blocked here).
- **Signals:** forum sign-ups fell 33% in 2024; the top mini-webinar has 969 views (Nov 2026).

## 5. Data model

```
Workshop {model + version (e.g. Opale 26 on SCENARI 6.5);
          kind: main | derived(ref→Workshop) | working(ref→Workshop); public → usable as library}   [documented]
  └─ Space (folder; storage only)                                                                 [documented]
       └─ Item = one XML file; identity = workshop path (e.g. ../&/Barbarisme.ref, n.quiz)          [from code; identity inferred]
            <sc:item xmlns:sc="http://www.utc.fr/ics/scenari/v3/core">
              <op:match|op:field|op:cloze …  xmlns:op="utc.fr:ics/opale3" xmlns:sp="…/v3/primitive">
                <op:exeM><sp:title/></op:exeM>                              metadata block
                <sc:question>, <sc:group><sc:target/><sc:label/></sc:group>,
                <sc:choice solution=…>, <sp:asw><sc:SFSolution>, <sc:globalExplanation>   parts: positional, no IDs
                inline <sc:uLink role="glos" sc:refUri="../&/Barbarisme.ref">       reference by relative path
                inline <op:txtM><sp:lang><op:langM><sp:code>la</sp:code>…        per-span language
            part = internalised (nested) | externalised (separate item, linked)                    [documented; link syntax inferred]
  lifecycle: in progress | finished | validated  (Module, Grain, Exercise)                         [documented]
  derived-layer state: {inherited | overridden | specific} × {never | complete | complete→out of phase}   [documented]
  working-layer state: {unchanged | modified | created | deleted} → validate | abandon              [documented]
  Publication item {web | paper | slideshow | SCORM | Moodle export; options} → Module              [documented]
Model: SCENARIbuilder source → compiled storage, editing and publication sheets; Kotlin "Kdo" compiler in 6.5   [paper 2005; vendor 2026]
LTI-suite Resource → version (new only if structure changed AND already used) → LTI links → traces  [vendor slides]
```

- **Relations:** containment is nested XML; reuse is a relative-path reference to another item file. Glossary, acronym and bibliography items, referenced from inline spans, generate lists and tooltips at publish time. Source: Opale 3.6-era templates in a public converter repo (from code) and the UTC guide (2021).
- **Identity:** the item's workspace path. Choices, groups and answers carry no IDs, so anything keyed to them is positional (from code). Inherited items can't be renamed or moved in a derived layer, which suggests overrides key on the path (Claude's inference).
- **Versioning:** per-item history with a comparator. Workshops are pinned to a model version and migrated by changing it (Jun 2024). Since 6.4, imports of items from 6.3 onward are adapted automatically (Sep 2025). LTI-suite doesn't document links from traces to versions.
- **Variants:** one overlay mechanism for locale, institution and edition; short and long publication filters (product page); per-span language tags.
- **Design context:** nearest hooks are the module's free-text "objectifs du module" field and each item's `op:exeM` block. Nothing reads them.
- **Enables and prevents:** invalid structure can't be authored, and one source feeds every output. Positional parts and path identity make learner-data keys and cross-workshop identity fragile (Claude's inference). The current Opale 26 schema wasn't seen.

## 6. How it works
- **Authoring:** form-like structured editor. The path runs workshop → module → grains and activities → references → states → publication item → generate. "Conseils" add spelling, grammar and URL checks (6.2).
- **Collaboration:** server roles and communities (Platine 26); working layers; comments reworked in Opale 26. Independent (UBE, 2026): edit in a working layer, validate, merge to master, propagate to institutions, export to the LMS. Expertise is person-bound.
- **QA:** model-enforced structure; Opale 26 accessibility conformity report; no alignment or answer-key checks.
- **AI:** none first-party (Nov 2025–Nov 2026). ECTEG's 2024 pipeline translates keyed XML elements into a derived workshop, now "assisted by an internal AI" (May 2026).

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Externalised items change everywhere; libraries cross workshops; local change only via a layer override |
| Updating a delivered course | LTI-suite updates in place unless structure changed after use; otherwise SCORM re-upload |
| Localization and variants | Derived layer per language or partner, with per-item status and side-by-side reference |
| Identity | Workshop path; positional parts |
| How AI writes reach content | Community pipelines write into derived layers, where status marks them to check |
| Review binding | Lifecycle state per item, not tied to a revision; per-item validation in working layers; "complete" turns "out of phase" (inferred trigger) |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Structure | Modeller imposes; scenarist configures; author fills | Invalid structure impossible; many outputs | Learning cost; schema changes need SCENARIbuilder | UTC guide; Kelis 2026 |
| Author | Faculty and pedagogical engineers | Institutional volume | Fragile without a local trainer | UBE 2026 |
| Reuse | Link or copy per item, override via layers | Explicit, reversible | Item-level only as documented; no rules or values | UTC guide; booklet 2022 |
| Variant tracking | Per-item status in the layer | Covers untouched items | Status without a documented diff | Booklet 2022 |
| Delivery | Packages plus live LTI | Updates without re-upload | Trace continuity unclear | Kelis Jun 2026 |
| Design context | Absent | — | No alignment views or checks | UTC guide |
| Scope | Platform family | Coherent chain | Thin funding across many products | LinuxFr Oct 2026 |

## 8. Reversals and removals

| What changed | When | Stated reason | Claude's read |
|---|---|---|---|
| **R-54** MyScenari 6.4.5 is the last release with Opale 5 and 24, Dokiel 5 and 6, and Optim 3. The bridge is an import that adapts older-model items from 6.4 on; self-hosted branches 6.2–6.4 are still maintained | Import Sep 2025; announced 9 Feb 2026; branches Sep 2026 | None given beyond "migrate your models (and skins)" | Retirement on the hosted tier, with an adapting import as the bridge. This softens the Nov 21 "strands old content" pitfall |
| **R-55** Opale 26 adds a content-fragment item, and grains are being migrated to fragments | Jun 2026 slides; 14 Sep 2026 webinar agenda | None found | The smallest unit is being redefined; evidence is thin |
| **R-56** Réseau Canopé shut CanoprofCloud, its hosted Scenari service for school teachers; Canoprof 3 can no longer connect; Kelis offered recovery | Shutdown 31 Jul 2026 | None given | Content outlived the host because the source is local XML (Claude's inference) |

Not reversals: the 6.5 compiler rewrite keeps 6.x models working; LTI-suite left beta (Oct 2024 → Jun 2026). Checked: LinuxFr monthly posts (Jun 2024–Nov 2026), RSC26, 6.2 handout.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | No version control | History plus comparator; working layers act as branches with per-item merge; no git | 6.2; booklet 2022 |
| 1f, 1g | Lock-in, cost | Free, open XML, but model-bound | Converter repo |
| 2 | No single editable format | One XML source per model | Vendor; CESI |
| 3, 8 | Alignment unseen; objectives unused | One free-text field, read by nothing | UTC guide |
| 5 | Collaboration duplicates files | Externalised items, libraries, layers | Vendor; UBE |

Nothing notable on: 1b, 1c (skins, baseline), 1d, 1e, 4 (person-bound expertise), 6, 7, 9, 10.

## 10. Distribution and standing
Channel: public mandate and research network, institution servers, an association free tier. CanoprofCloud's closure (2026) removed a ministry-network channel. The Nov 21 hypotheses stand.

## 11. What users say
- **Praise:** content and form separation shapes maintenance (Montréal/Sherbrooke adviser, Sep 2026); Opale, Topaze, Parcours and Moodle work together (Université de Lille engineer, Oct 2026).
- **Complaints:** concepts hard to grasp (LinuxFr, 2008); SCENARIbuilder needs a new methodology (techno-science); support needed (UBE, 2026); hosted outage without notice (29 Sep 2026).

## 12. Implications for SuperStructure (all Claude's leans)
- **Pattern cards:** P-77, P-78; extends P-04, P-02, P-37; confirms P-07 and P-08.
- **Pitfalls:** an out-of-phase flag with no view of what changed upstream; positional parts that learner data keys on; path identity across layers; objectives left as a text box.
- **Feature scope (new):** per-item variant status (inherited / overridden / local × reconciled / out of date), searchable and bulk-actionable, untouched items included · Later, designed for in v1 · gives translators and partner adapters coverage without a stale flag on every link. Claude's lean, from Scenari / Opale backfill.
- **ADR candidates (evidence for existing):** *Course model versioning and migration*: an adapting import plus hosted-tier retirement. *Delivered-version policy*: "structural change AND prior use" as a computable default. *Variant records*: the 3×3 state as a candidate field set. Claude's lean, from Scenari / Opale backfill.
- **Open questions (new evidence):** *Divergence display*: Scenari uses per-item status and search, not a diff. *Who defines structure*: the scenarist tier shipped in Parcours and Progress' (2025–26).

## 13. Gaps
- Opale 26 XML unseen; samples are Opale 3.6-era templates (date unverified). The SVN, Software Heritage and GitHub tree pages were blocked. The SCENARIbuilder language is unrecovered.
- Undocumented: the out-of-phase trigger, field-level overrides, conflict handling in working layers, where-used, grain migration details, and LTI traces across versions.
- No English independent reviews. No hands-on use; a trial would show the derivation icons, the comparator and the accessibility report.

## 14. Sources
New, accessed 2026-11-28:
- [Utiliser les calques de dérivation et de travail (Kelis training booklet, 12 Jul 2022)](https://forums.scenari.org/uploads/short-url/9DY9ETWOE8xJW7qalcDl5oVSZyl.pdf)
- [Mises à jour des contenus Scenari (association webinar, 18 Sep 2025)](https://forums.scenari.org/uploads/short-url/Abo0iE1S6rnqNUUBuhCcv5YUtqh.pdf)
- [Travailler dans Scenari Builder avec les sources SVN d'Opale (L. Alejandro, undated)](https://forums.scenari.org/uploads/short-url/3pD8gddA9zAROKLuYPMobNYwFI0.pdf)
- [Opale documentation home (doc.scenari.software)](https://doc.scenari.software/Opale/fr/)
- [Opale 26 reference (page metadata only: SCENARI 6.5.4, rev. 2026-09-21)](https://doc.scenari.software/Opale@26/reference/fr/)
- [SCENARIplatform RNTL proposal (UTC et al., Jun 2005)](https://ics.utc.fr/scenariplatform/docs/SCENARIplatform.RNTL.20050616.2.pdf)
- [Scenari–Opale: cadena editorial digital (Gonzales-Aguilar, Ramírez-Posada, Crozat, 2012)](https://core.ac.uk/download/296528573.pdf)
- [Export Opale vers Moodle (Université de Lille, 30 Mar 2020)](https://infotuto.univ-lille.fr/fileadmin/user_upload/infotuto/pdf-docs/Tutoriel_ExportOpaleToMoodle.pdf)
- [Moodle_to_ScenariChain (repo, with convert_XML.py and Opale36 templates)](https://github.com/suipnice/Moodle_to_ScenariChain)
- [opale_mj (derived Opale model source repo)](https://github.com/Bigood/opale_mj)
- [Nouveautés LTI-Suite (Kelis, 25 Jun 2026)](https://scenari.org/rencontres2026/presentations/RSC26_nouveautesLTIsuite.pdf)
- [Nouveau terrain de jeu pour le scénariste dans Parcours et Platine (Kelis, Jun 2026)](https://scenari.org/rencontres2026/presentations/RS26_ScenaristeParcoursPlatine.pdf)
- [Nouveautés de juillet 2026](https://linuxfr.org/news/nouveautes-de-juillet-2026-de-la-communaute-scenari)
- [Nouveautés de mai 2026](https://linuxfr.org/news/nouveautes-de-mai-2026-de-la-communaute-scenari)
- [Nouveautés de décembre 2025](https://linuxfr.org/news/nouveautes-de-decembre-2025-de-la-communaute-scenari)
- [Nouveautés de septembre 2025](https://linuxfr.org/news/nouveautes-de-septembre-2025-de-la-communaute-scenari)
- [Nouveautés de juin 2025](https://linuxfr.org/news/nouveautes-de-juin-2025-de-la-communaute-scenari)
- [Nouveautés d'octobre 2024](https://linuxfr.org/news/nouveautes-d-octobre-2024-de-la-communaute-scenari)
- [Nouveautés de juin 2024](https://linuxfr.org/news/nouveautes-de-juin-2024-de-la-communaute-scenari)

Carried over, accessed 2026-11-21 (marked items re-opened 2026-11-28):
- [Scenari (wiki mirror, 2014 snapshot)](https://bafybeiemxf5abjwjbikoz4mc3a3dla6ual3jsgpdr4cjr3oz3evfyavhwq.ipfs.4everland.io/wiki/Scenari.html)
- [Opale, un logiciel libre pour produire des documents de formation (LinuxFr, 2008)](https://linuxfr.org/news/opale-un-logiciel-libre-pour-produire-des-documents-de-formatio)
- [Association Scenari news list (LinuxFr)](https://linuxfr.org/users/assoscenari/news)
- [Nouveautés Scenari 26 (Rencontres 2026 slides)](https://scenari.org/rencontres2026/presentations/RSC26_nouveautesScenari26.pdf) (re-opened)
- [Nouveautés de novembre 2026](https://linuxfr.org/news/nouveautes-de-novembre-2026-de-la-communaute-scenari) (re-opened)
- [Nouveautés d'octobre 2026](https://linuxfr.org/news/nouveautes-d-octobre-2026-de-la-communaute-scenari) (re-opened)
- [Nouveautés de septembre 2026](https://linuxfr.org/news/nouveautes-de-septembre-2026-de-la-communaute-scenari) (re-opened)
- [Nouveautés de février 2026](https://linuxfr.org/news/nouveautes-de-fevrier-2026-de-la-communaute-scenari) (re-opened)
- [Nouveautés de janvier 2026](https://linuxfr.org/news/nouveautes-de-janvier-2026-de-la-communaute-scenari)
- [Nouveautés de juillet 2024](https://linuxfr.org/news/nouveautes-de-juillet-2024-de-la-communaute-scenari)
- [Guide auteur Opale (UTC, 2021)](https://scenariutc.utc.fr/scenari/web/et-lios/guide_auteur_scenari/guide_Opale_pdf) (re-opened)
- [Installer et comprendre Scenari et Opale (UT Capitole)](https://cours24-25.ut-capitole.fr/pluginfile.php/1882297/mod_resource/content/3/co/Opale-urfist2017_logiciel_4.html)
- [Scenari 10 ans, press release (2009)](https://scenari.org/rencontres2009/res/CP_Scenari10_sept09.pdf)
- [CESI use of Scenari (Rencontres 2026)](https://scenari.org/rencontres2026/presentations/RSC26_CESI.pdf)
- [Usages Scenari à l'UBE (Rencontres 2026)](https://scenari.org/rencontres2026/presentations/RSC26_usagesScenariUBE.pdf)
- [Localisation de Scenari (Rencontres 2026)](https://scenari.org/rencontres2026/presentations/RSC26_localisationScenari.pdf)
- [AI translation with Scenari Topaze, ECTEG (Rencontres 2024)](https://scenari.org/rencontres2024/res/AI_translation_ScenariTopaze.pdf)
- [Scenari 6.2 handout (Rencontres 2023)](https://scenari.org/rencontres2023/supports/Scenari62.pdf) (re-opened)
- [Guide de bienvenue nouvel adhérent](https://scenari.org/res/guide_bienvenue_nouvel_adherent.pdf)
- [Scenari (techno-science.net)](https://www.techno-science.net/fr/definitions/scenari)
- [Scenari software (landing)](https://scenari.software/)
- [Scenari software, English home](https://scenari.software/en/)
- [Scenari licence](https://scenari.software/license/)
- [Engine room](https://scenari.software/en/co/tech.xhtml)
- [Fields](https://scenari.software/en/co/domain.xhtml)
- [Teaching and professional training](https://scenari.software/en/co/training.xhtml)
- [Kelis, Scenari publisher](https://scenari.kelis.fr/)
- [Conception d'un cours UNJF](https://univ-droit.fr/annuaire-des-docteurs-en-droit/36243-conception-d-un-cours-unjf)

Failed to load: scenari.software/opale/ and /en/opale/, docs.moodle.org SCORM tools page (2026-11-21); source.scenari.software SVN, GitHub search and tree pages (robots); Software Heritage and edutice.archives-ouvertes.fr (bot wall); one forums.scenari.org PDF (stub only); doc.scenari.software from the shell (proxy 403).
