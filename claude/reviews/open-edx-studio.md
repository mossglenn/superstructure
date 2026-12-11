Snapshot as of 2026-11-27. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#72ccba1c-b2ec

# Review: Open edX Studio

Open edX Studio (authoring side of Open edX; Axim Collaborative and community) · as of 2026-11-27 (originally reviewed 2026-11-23; backfilled to template v2 2026-11-27) · reviewer: Claude · depth: Light · tool type: 3. Courseware platforms · basis: desk research and source code; hands-on no; Amos's notes no · sources opened: 65 (25 from the original review, six of which returned navigation only; 40 new, counting 14 decision records and the package source as separate items) · evidence tier: A overall (primary docs plus independent sources); the new research alone is B (code, decision records and project docs).

**Expected idea:** open-source course authoring at MOOC scale with a mature component-based course model · **Held?** partly. The mature model is the new Open edX Core (libraries, tagging, competency criteria). Courses still live in modulestore. · **Matches queue description?** yes

## 1. What's different here

- **Side-effect records and publish intent (New, P-69).** A child edit doesn't bump its container's version. Instead it writes a `DraftSideEffect` row, child to parent, one level at a time. Since Verawood, each `PublishLogRecord` stores `direct`, which records whether the author picked that entity or it was published as a dependency. Older rows are null, since that intent "cannot be reliably inferred" (from code). The idea that would be lost: a history that separates "what I changed" from "what changed because of it."
- **Vocabulary identity by an agreed key (New, P-70).** Content tags cache the taxonomy `export_id` and tag value, so deleting a tag never orphans content (ADR 0006). An import column, `previous_id`, renames a tag in place and keeps its links (ADR 0010, accepted Jul 2026). Cross-instance copies match taxonomies by a human-chosen `export_id`. An import that would rename, reparent or delete shared tags is refused, not forked (ADR 0011, proposed).
- **Per-field overrides on library links (Extends P-01).** Each linked block records the synced and declined upstream versions and a `downstream_customized` list. Upstream values are stashed for revert. Due date, weight and attempts are never synced (from code).
- **Instructive failure: retiring linked reuse took four years.** Legacy libraries were proposed for removal in 2023 and re-filed in 2025 and 2026. The 2026 filing admits the earlier migration path "wasn't up to our standards" (R-45).

## 2. Snapshot

Studio is the authoring application of Open edX, the AGPL platform behind edX.org, MITx and about 1,500 active sites, stewarded by Axim Collaborative. Its authors are university course teams and academy staff on provider-run instances, and since 2023 it has been rebuilt on "Open edX Core."

## 3. Baseline check

Type 3, courseware platforms.

| Baseline item | Present / partial / missing | Note |
|---|---|---|
| Fixed content hierarchy | Present | Core containers nest freely; each container app enforces its level (ADR 0007) |
| Hosted delivery or LTI with passback | Present | LTI Advantage Complete certified (Verawood) |
| Open or exportable source format | Present | OLX; TOML plus OLX library archive |
| Question banks; attempt policies | Present | Problem Banks replace legacy randomized blocks |
| Learner analytics | Present | |

**Beyond the baseline:** per-field overrides on linked reuse; library history with diff; competency criteria in code. **Usually missing items found:** none.

## 4. Facts

- **Maturity:** Verawood was released 30 Jul 2026. Willow (scheduled for Dec 2026) was delayed on 27 Aug 2026 to a cut in early January and a release in late February 2027. `openedx-learning` (79 releases from Jul 2023) became `openedx-core` on 18 Feb 2026, reached 1.0.0 on 30 Apr 2026, and was at 1.29.0 on 25 Nov 2026 (PyPI).
- **Output and format:** unchanged; no SCORM export.

## 5. Data model

```
LearningPackage {uuid, package_ref, media_file_namespace*}                       (code; * ADR 0012, proposed)
  PublishableEntity {id, uuid immutable, entity_ref mutable + unique in package}  (code)
    PublishableEntityVersion {entity, version_num unique per entity}              (code)
    Draft {entity 1:1, version 1:1} · Published {entity 1:1, version 1:1}         (code)
    Component → ComponentVersion → ComponentVersionMedia {"block.xml" | "static/…"} → Media {hash}   (code)
    Container {section | subsection | unit} → ContainerVersion → EntityListRow {order, entity, entity_version | null = unpinned}  (code)
  DraftChangeLogRecord {old, new} ← DraftSideEffect {cause, effect}               (code)
  PublishLogRecord {old, new, direct: null before Verawood} ← PublishSideEffect   (code)
Course XBlock (modulestore) + upstream, upstream_version, upstream_version_declined,
  downstream_customized[], upstream_<field> stash                                 (code, openedx-platform)
ComponentLink | ContainerLink {downstream_usage_key unique, version_synced, version_declined, top_level_parent}  (code)
CourseRun 0..1 — CourseContent — LearningPackage (not unique); get_entity_usage_key(context, entity)  (ADR 0012, proposed)
Taxonomy {export_id mutable, cross-instance identity} → Tag {value, external_id renamed via previous_id}  (code; ADRs 0010, 0011)
ObjectTag {object_id, tag, cached export_id + value}                              (ADR 0006)
CompetencyCriteriaGroup {tag, parent, course?, AND|OR, archived} → CompetencyCriterion {object_tag, rule_profile: Grade gte|lte|eq, archived}  (code)
Student*Status per learner × criterion | group | competency, updated in place     (code; ADR 0004)
```

- **Identity:** UUIDs are immutable and used by outside systems. Refs and codes may change and must not be parsed. ADR 0012 has usage keys come from a function of (context, entity), because one entity may appear in several contexts (documented).
- **Versioning:** per entity, with draft and published pointers. Containers pin a child version or follow the latest. Copies get new entities and no lineage, so "is this run's copy unchanged?" needs a hash comparison (ADRs 0011, 0012, proposed). Library archives carry only the draft and published versions, keyed by `entity_ref` without the UUID (Claude's reading of a test fixture).
- **Variants:** none. Each language is a separate course run (Confluence proposals, 2025).
- **Design context:** tags on any object, plus competency criteria that read tag-to-content links and grades. There is no objective record and no rationale (code).

## 6. How it works

- **Design context:** Verawood's Align sidebar applies "taxonomy tags or learning outcome alignments" at every level. Taxonomies are now editable in-platform, and changes reach tagged content.
- **Review:** library publish confirmations list contributors and affected courses. Verawood's new roles are Course Admin and Course Staff; a read-only role is "planned." This corrects the original review's Editor and Auditor roles, taken from Edly.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Per-block sync; customized fields kept and revertible; versions can be declined |
| Localization and variants | One course run per language; two 2025 proposals unresolved; MIT's plugin machine-translates OLX exports |
| Identity of items and records | UUID plus mutable ref; usage keys mapped per context (planned) |
| How review binds to content | Not at all |

## 7. Design tensions

| Tension | Position | Gains | Costs | Evidence |
|---|---|---|---|---|
| Reuse | Link with per-field override, decline, revert | Local edits survive sync | Whole-field only; same instance | upstream_sync.py |
| Propagation | Side-effect record, not version bump | Parent history stays meaningful | Two logs to join | draft_log.py |

## 8. Reversals and removals

- **Blockstore to Learning Core** (R-44). Removal was proposed 1 Feb 2024 for Redwood (June 2024). Reasons given: S3 latency, no production users, and the need for relational storage versioned per component, not per bundle. ADR 0002: authoring models, meant for Blockstore, were built in the core first.
- **Legacy libraries** (R-45). Proposed 14 Jun 2023, re-filed 4 Mar 2025 and 27 Jan 2026. From Willow, v1 libraries can't be viewed or edited. Course references still work but can't update until migrated. On-platform migration ends in Xylon (about June 2027).
- **Tag `external_id` made mutable** (R-46). Proposed 3 Jul 2026 and revised 7 Jul, dropping a new `Tag.code` field. Reason: institutions renumber competencies, and delete-and-recreate lost criteria links.
- Legacy Studio frontends were removed as early as Ulmo (accepted Mar 2025).

## 9. Against Amos's problem list

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a | Version control | Library objects have history and diff; courses have neither in Studio | Verawood notes |
| 8 | Objectives unused | Competency status computed from tag links at runtime | CBE code |

Nothing notable on: 1b–1g, 2–7, 9, 10 (as in the original review).

## 10. Distribution and standing

Channel: nonprofit network, institution-hosted and resellers. It spread through distribution, not authoring quality (original review).

## 11. What users say

No new sources.

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** P-69 and P-70; extends P-01, P-03, P-04, P-17 and P-46.
- **Pitfalls:** archives that drop UUIDs and history; retiring linked reuse without a tested migration.
- **Feature scope:**
  - Upstream preview before sync · Later (kept from the original review).
  - Rollover link check · Later (kept).
  - NEW: decline a shared-content version, recorded so the prompt doesn't return · Later, designed for in v1.
  - NEW: publish confirmation listing affected courses and whose drafts would ship · v1.
- **ADR candidates:**
  - Archive-only alignment (kept).
  - NEW: side-effect records and publish intent instead of parent version bumps · Armature · lines up content and hub history.
  - NEW: runtime IDs from one (context, entity) mapping, never composed from codes · Armature.
  - NEW: framework identity by an agreed key, with rename-by-previous-ID and refusal of destructive imports · Armature.
- **Open questions:** evidence for content/hub history, shared-copy merge (supports (b)) and layers (no variants).

## 13. Gaps

- No hands-on use.
- Course outline mapping onto containers is still undecided.
- Unverified: learner state pinned to a version; a CBE authoring UI. ADRs 0011, 0012 and 0015 are "Proposed."

## 14. Sources

Original review (accessed 2026-11-23):
- [Open edX Latest Release Verawood (Edly)](https://edly.io/blog/openedx-latest-release-verawood/)
- [What's New in Ulmo? (openedx.org)](https://openedx.org/blog/whats-new-in-ulmo)
- [Discover the Open edX Teak Release](https://openedx.org/blog/discover-the-open-edx-teak-release)
- [The Content Libraries Redesign Initiative (Teak, rst source)](https://docs.openedx.org/en/ulmo/_sources/community/release_notes/teak/libraries_unit_support.rst)
- [Open edX Ulmo Product Release Notes (rst source)](https://docs.openedx.org/en/release-teak/_sources/community/release_notes/ulmo/feature_release_notes.rst)
- [Open edX Verawood Product Release Notes](https://docs.openedx.org/en/latest/community/release_notes/verawood/feature_release_notes.html)
- [Open edX Ulmo Product Release Notes](https://docs.openedx.org/en/ulmo/community/release_notes/ulmo/feature_release_notes.html)
- [The Library Archive Format (rst source)](https://docs.openedx.org/en/latest/_sources/educators/references/library_archive_format.rst)
- [OLX Directory Structure (rst source)](https://docs.openedx.org/en/latest/_sources/educators/olx/directory-structure.rst)
- [OLX Course Building Blocks (rst source)](https://docs.openedx.org/en/ulmo/_sources/educators/olx/organizing-course/course-structure-overview.rst)
- [Content Tagging - Product Release Notes (Confluence)](https://openedx.atlassian.net/wiki/spaces/OEPM/pages/4229070852)
- [Content Tagging Strategy for the Open edX Platform](https://openedx.atlassian.net/wiki/spaces/OEPM/pages/3695542440/Content+Tagging+Strategy+for+the+Open+edX+Platform)
- [Manage Taxonomy Tags](https://docs.openedx.org/en/latest/educators/how-tos/content-tagging-how-tos/manage_taxonomy_tags.html)
- [Content Tagging Release Notes (Redwood)](https://docs.openedx.org/en/ulmo/community/release_notes/redwood/content_tagging.html)
- [Decision 0003: Competency criteria versioning (Open edX Core)](https://openedx-core.readthedocs.io/en/latest/openedx_learning/decisions/0003-competency-criteria-versioning.html)
- [Decision 0002: Learning Core is now Open edX Core](https://openedx-core.readthedocs.io/en/stable/openedx_core/decisions/0002-openedx-core.html)
- [Open edX AI Extensibility Framework](https://docs.openedx.org/projects/openedx-ai-extensions/en/latest/readme.html)
- [Course Optimizer](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/course_features/course_optimizer.html)
- [Major usability findings (Confluence, Oct 2025)](https://openedx.atlassian.net/wiki/spaces/OEPM/pages/5283872871/Major+usability+findings.)
- [Enhancing user-friendliness for course creation in Open edX (discuss)](https://discuss.openedx.org/t/enhancing-user-friendliness-for-course-creation-in-open-edx/12708)
- [Reusing Course Content with LTI](https://docs.openedx.org/en/ulmo/educators/concepts/advanced_features/lti_reuse_content.html)
- [Harvard and MIT's $800 Million Mistake (Class Central)](https://classcentral.com/report/2u-edx-bankruptcy)
- [5 Things We Learned Mapping the Open edX Global Footprint 2025–2026 (eduNEXT)](https://www.edunext.co/?p=35371)
- [Best Open edX Service Providers in 2026 (Edly)](https://edly.io/blog/openedx-service-providers/)
- [openedx/openedx-platform (GitHub)](https://github.com/openedx/openedx-platform)

New in this backfill (accessed 2026-11-27):
- [openedx-learning on PyPI (JSON)](https://pypi.org/pypi/openedx-learning/json)
- [openedx-core on PyPI (JSON)](https://pypi.org/pypi/openedx-core/json)
- [openedx-core 1.29.0 source distribution](https://files.pythonhosted.org/packages/3a/68/985d8de63a51a234e116959ecb1b4c5b5c7e8e6fd672b74a65a329ae6a8e/openedx_core-1.29.0.tar.gz), files read: README.rst; models `publishing/models/publishable_entity.py`, `draft_log.py`, `publish_log.py`, `containers/models.py`, `openedx_learning/applets/cbe/models/criteria.py`, `cbe/rule_payloads.py`; library backup test fixture (`package.toml`, entity TOMLs, `block.xml`)
- openedx-core decision records (same sdist): [content 0003 Identifier conventions](https://raw.githubusercontent.com/openedx/openedx-core/main/docs/openedx_content/decisions/0003-identifier-conventions.rst), content 0007 Generalized containers, content 0011 Do not implement copy-on-write, content 0012 Course learning packages, content 0015 Shadow components, core 0001 Purpose of this repo, core 0002 Learning Core is now Open edX Core, tagging 0006 Tag changes, tagging 0010 Mutable tag external_id, tagging 0011 Cross-instance taxonomy identity, learning 0001 Competency criteria location, learning 0002 Competency criteria model (changelog), learning 0003 Competency criteria versioning (full), learning 0004 (status and changelog)
- [openedx-core README (raw)](https://raw.githubusercontent.com/openedx/openedx-core/main/README.rst)
- [openedx-platform `cms/lib/xblock/upstream_sync.py` (raw, master)](https://raw.githubusercontent.com/openedx/openedx-platform/master/cms/lib/xblock/upstream_sync.py)
- [openedx-platform `cms/djangoapps/contentstore/models.py` (raw, master)](https://raw.githubusercontent.com/openedx/openedx-platform/master/cms/djangoapps/contentstore/models.py)
- [openedx-platform `xmodule/html_block.py` (raw, master)](https://raw.githubusercontent.com/openedx/openedx-platform/master/xmodule/html_block.py)
- [Verawood Product Release Notes (docs repo source)](https://raw.githubusercontent.com/openedx/docs.openedx.org/main/source/community/release_notes/verawood/feature_release_notes.rst)
- [Libraries in Verawood (docs repo source)](https://raw.githubusercontent.com/openedx/docs.openedx.org/main/source/community/release_notes/verawood/verawood_libraries.rst)
- [Verawood tagging notes (docs repo source)](https://raw.githubusercontent.com/openedx/docs.openedx.org/main/source/community/release_notes/verawood/verawood_tagging.rst)
- [Verawood roles and permissions notes (docs repo source)](https://raw.githubusercontent.com/openedx/docs.openedx.org/main/source/community/release_notes/verawood/verawood_rp.rst)
- [Open edX Verawood - July 2026 Release (docs repo source)](https://raw.githubusercontent.com/openedx/docs.openedx.org/main/source/community/release_notes/verawood.rst)
- [Willow release notes index (docs repo source)](https://raw.githubusercontent.com/openedx/docs.openedx.org/main/source/community/release_notes/willow.rst)
- [Willow Product Release Notes (docs repo source)](https://raw.githubusercontent.com/openedx/docs.openedx.org/main/source/community/release_notes/willow/feature_release_notes.rst)
- [Open edX Willow - December 2026 Release (docs site)](https://docs.openedx.org/en/ulmo/community/release_notes/willow.html)
- [Migrate Legacy Libraries (docs repo source)](https://raw.githubusercontent.com/openedx/docs.openedx.org/main/source/educators/how-tos/course_development/migrate_legacy_libraries.rst)
- [Willow Release Delay (discuss)](https://discuss.openedx.org/t/willow-release-delay/19461)
- [Deprecation/Removal: Blockstore (discuss)](https://discuss.openedx.org/t/deprecation-removal-blockstore/12228)
- [Deprecation/Removal: Content Libraries V1 (discuss, 2023)](https://discuss.openedx.org/t/deprecation-removal-content-libraries-v1/10421)
- [Deprecation/Removal: Legacy (V1) Content Libraries (discuss, 2025)](https://discuss.openedx.org/t/deprecation-removal-legacy-v1-content-libraries/15158)
- [Deprecation/Removal: Legacy Content Libraries (V1) (discuss, 2026)](https://discuss.openedx.org/t/deprecation-removal-legacy-content-libraries-v1/18317)
- [DEPR RFC: Legacy Libraries (openedx-platform #37931, mirror)](https://gh.ali360.cloudns.ch/openedx/openedx-platform/issues/37931)
- [Deprecation/Removal: All Legacy Studio Frontends (discuss)](https://discuss.openedx.org/t/deprecation-removal-all-legacy-studio-frontends/15049)
- [Proposed: Multilingual Courses (Confluence)](https://openedx.atlassian.net/wiki/spaces/OEPM/pages/5028118539/Proposed+Multilingual+Courses)
- [Proposal: Open edX Multi-Language Course Delivery (Confluence)](https://openedx.atlassian.net/wiki/spaces/OEPM/pages/4875223051/Proposal+Open+edX+Multi-Language+Course+Delivery)
- [ol-openedx-course-translations 0.6.0 (PyPI)](https://pypi.org/project/ol-openedx-course-translations/0.6.0/)

Failed fetches (2026-11-27): the Verawood feature notes HTML and the Migrate Legacy Libraries HTML on docs.openedx.org (navigation only; raw docs-repo sources used instead); docs.openedx.org `_sources` URLs from Bash (connection refused).
