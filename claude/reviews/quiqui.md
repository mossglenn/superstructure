Snapshot as of 2026-12-02. Living version: https://claude.ai/artifact/7GGJqhFypCrSX6sCQ2i881#175a87a9-1181

# Review: QuiQui

QuiQui (th-nuernberg/quiqui plus th-nuernberg/quiqui-questions; Technische Hochschule Nürnberg, AGPL-3.0-or-later) · as of 2026-12-02 (2026-11-23 review backfilled to v2 from code) · reviewer Claude · Light · tool type: 5. Item and assessment (borderline: live polling) · basis: desk research and code reading, hands-on no (code not run), Amos's notes no · 15 sources opened (6 new) · **evidence tier: B** (code, tests and project docs; no independent sources exist)

**Expected idea:** Questions live as YAML in a Git repo, AI-ready. Items as data in files: content option (c) in miniature. · **Held?** Partly: files in Git and the AI loop hold, but the AI prompt covers only two of the four question types, and items have no identity a hub could reference. · **Matches queue description?** Yes.

## 1. What's different here

1. **A format prompt published beside the format, with validator errors as the repair loop.** The companion README carries a copy-paste prompt (fields, letter keys, YAML escaping, a worked example); if QuiQui rejects the file, the user pastes the error back. Errors name file, question number and field, but the validator stops at the first one, so five mistakes take five rounds (from code). **Confirms P-30.**
2. **The prompt has drifted because it ships apart from the app.** It allows only `single` and `multiple` and omits `matching`, `ranking` and `shuffle`, which the validator and the README's field table accept. It lives in the question repo, not the versioned app (1.5.1). (Corrects the old review.) **Extends P-29** as a counter-example: P-29 lists quiqui as a guide shipped with the runtime, and it isn't.
3. **One format, two ways in, two identities.** A self-contained file (`config:` + `questions:`) loads with no account; the same file also works in a repo. An upload is keyed by `local:` + SHA-256(text)[0:16], used only to spot an identical re-upload; a repo is re-cloned at depth 1 on every Pull and no commit is recorded (from code). **Extends P-38 (Limits):** a content pin exists on one path and is discarded.
4. **Live votes keyed by question text.** Re-activating a question keeps its votes only if the text is identical, so a mid-poll typo fix resets the count (from code). **Confirms R-47.**

**Instructive failure: host-only fields by denylist, so unknown keys reach every phone.** The host browser sends the whole question object; the server strips only `correct`, `explanation` and `reveal_explanation` before broadcasting, and the security tests check only those. An `objective:` or `notes:` key added by convention is never validated and goes to every participant (from code; not tested live). This overturns the old review's "neither rejected nor kept". **Extends P-23** (the fail-open counterpart).

*If QuiQui disappeared:* the plainest LLM-plus-validator loop over items as files, and the warning that a field denylist is not an audience policy.

## 2. Snapshot

A self-hostable live polling tool: a lecturer loads YAML questions from a file or public GitHub repo and the room votes by phone. Used at TH Nürnberg, which runs a free instance; no sign of wider use.

## 3. Baseline check

Type 5 (borderline: it runs a room, not a bank).

| Baseline item | Present / partial / missing | Note (only if notable) |
|---|---|---|
| 10–20 question types | Partial | 4: single, multiple, matching (cloze dropdowns), ranking |
| Banks with selection | Missing | Host steps through a file; answer shuffle only |
| Item status workflow | Missing | Git, outside the tool |
| Metadata tags | Missing | Unknown keys pass through unread |
| QTI import/export | Missing | |
| *Usually missing:* typed item → objective links | Missing | |
| *Usually missing:* review tied to item revision | Missing | Not even a commit pin |
| *Usually missing:* accessibility catalog / PNP | Missing | No accessibility docs; ARIA on host dropdowns only; no alt-text check |
| *Usually missing:* AI-item provenance | Missing | |

Beyond baseline: section 1 items 1 and 3.

## 4. Facts

- **Maturity:** 148 commits on main, unchanged since 2026-11-23. `package.json` 1.5.1 = latest release v1.5.1 (16 Oct; year not shown, 2026 inferred). No CHANGELOG; 3 of 10 visible releases have notes. 5 stars, 0 forks; four test suites. `CLAUDE.md` and `.claude/` are git-ignored while code comments cite `CLAUDE.md`: built with Claude Code, agent guide kept private.
- **Output and source:** no outputs. Open YAML source, 100 KB per file, 1 MB per repo.

## 5. Data model

```
Source                                                                        [from code]
  repo: public https GitHub URL; Pull = delete dir + git clone --depth 1; no commit SHA read or stored
  local upload: raw YAML → identity 'local:' + SHA-256(text)[0:16] (detects identical re-upload only)
  config.yaml {session_url? [A-Za-z0-9_-]{1,64}, title?, shuffle? bool, reveal_explanation? bool,
               host_shortlink? (old key student_shortlink still read)}          [from code, documented]
  self-contained file {config, questions}; config ignored when the file sits in a repo
QuestionFile: *.yaml|*.yml except config.*, listed sorted by name              [from code]
  questions[] — position is identity; errors say "<file>, question <i+1>"
Question {question* string, type* ∈ single|multiple|matching|ranking,
          answers* 2–20 non-empty strings,
          correct? letters A–T, first character only, any case
                   (single: one; multiple: list, repeats not rejected; ranking: every letter once;
                    matching: forbidden — key = first option inside each [a|b|c] blank),
          explanation? (type unchecked), reveal_explanation? bool (validated since v1.4.0),
          shuffle? (non-boolean silently falls back to config),
          <any other key>: unchecked, kept, broadcast to participants}          [from code]
  no item ID, schema version, tags, objective, author, source or language field
Session (memory only, Map keyed by session_url; reaped after 90 min idle)       [from code, documented]
  {session_url (chosen by the author, one namespace per instance), sessionToken (new per load),
   ownerToken (takeover check), repoUrl, questionsDir, title, shuffle, revealExplanation,
   activeQuestion = full object sent by the host browser, votes {answer|item → counts}, voters, open,
   answersRevealed, lastActivity}
  re-activation keeps votes only if question text is identical; file, index and commit not recorded
```

- **Enables:** zero-setup authoring, Git diffs, and a format any LLM can emit.
- **Identity:** nothing outside a file can point at an item; reordering renumbers and text edits reset votes. Armature references would need minted IDs in the source (P-119).
- **Versioning:** none. Each Pull takes HEAD, so a mid-lecture re-pull swaps content silently. No format version: a v1.4 file on an older instance drops `reveal_explanation` without warning (release notes; consequence is Claude's inference).
- **Design context:** the only hook is an unknown key, which nothing reads and which leaks to learners.

## 6. How it works

- **Authoring and QA:** edit or generate YAML, then "Pull latest". Validation on load; warnings for the demo `session_url` and live-room takeover. No content or accessibility checks; no AI in the app.

| Mechanism | This tool's answer |
|---|---|
| Reuse when shared content changes | Hosts share a repo; next Pull takes HEAD |
| Updating a delivered course | Re-pull; no results to migrate |
| Localization and variants | One file per language, unlinked |
| Identity of items and records | File + position; votes keyed by question text |
| How AI writes reach content | A person pastes output into a file |
| How review or sign-off binds to content | None; unpinned Git history |

## 7. Design tensions

| Tension | Position | What it gains | What it costs | Evidence |
|---|---|---|---|---|
| Surface / source | YAML files, local or GitHub | Diffable, LLM-writable, no lock-in | Escaping rules; no commit pin | prompt; `/api/pull` |
| Author | Lecturer plus any chat LLM | No in-app AI to run or pay for | Prompt lags format; no provenance | companion README |
| Schema strictness (added) | Required fields checked, rest open | Extensible by convention | Typos vanish; extra fields leak | `validateQuestions` |
| Audience split (added) | Denylist of three host-only fields | Simple | Fails open for every new field | `activate-question`, tests |

## 8. Reversals and removals

None with dated evidence. Checked the releases page (v1.2.8–v1.5.1; notes list fixes and additions only), READMEs, FAQ, QUICKSTART and `config.yaml`; no CHANGELOG, commit history unreadable. One undated rename: `student_shortlink` → `host_shortlink`, old key still read.

## 9. Against Amos's problem list (notable rows only)

| # | Problem | What this tool does | Evidence |
|---|---|---|---|
| 1a, 1f, 1g | Version control, lock-in, cost | Git; open format; free | README |
| 2, 7 | One editable format; exports not editable | Source is what runs | README |
| 9 | Manual QA | Structural validation per load, first error only | server.js |

Nothing notable on: 1b–1e, 3, 4, 5, 6, 8, 10.

## 10. Distribution and standing

**Channel:** institution-hosted (TH Nürnberg instance, access by email). No outside mentions found.

## 11. What users say

Nothing found (2026-11-23; not re-searched).

## 12. Implications for SuperStructure (all Claude's leans)

- **Pattern cards:** confirms P-30, R-47; extends P-29 (counter-example), P-23 (fail-open denylist), P-38 (hash used only for dedupe); contrast P-119.
- **Pitfalls:** a prompt maintained apart from the schema; host-only fields as a denylist; first-error-only validation; letter keys read from the first character (`correct: "Berlin"` reads as B).
- **Feature scope:** the AI format guide generated from the validator's schema and versioned with the tool · v1 · it can't lag the format.
- **ADR candidates:** refines "item identity and unknown-field policy for file-based content": unknown fields warn and default to the most restricted audience · Armature.
- **Open questions:** new evidence for "Should AI-generated content carry a recorded evaluation tier" and "How do the content history and the hub history line up?" (Pull takes HEAD unrecorded).

## 13. Gaps

- Code read, not run; the unknown-key leak is inferred from server and host code.
- Release year, last commit and contributors unverified (atom feeds 403, compare page robots-disallowed, ecosyste.ms refused; companion repo page rate-limited).
- Participant and projector views not checked for accessibility; hosted-instance use unknown.

## 14. Sources

Opened 2026-12-02 (raw.githubusercontent.com, `main`):

- th-nuernberg/quiqui: [server.js](https://raw.githubusercontent.com/th-nuernberg/quiqui/main/server.js); [package.json](https://raw.githubusercontent.com/th-nuernberg/quiqui/main/package.json); [README.md](https://raw.githubusercontent.com/th-nuernberg/quiqui/main/README.md); [QUICKSTART.md](https://raw.githubusercontent.com/th-nuernberg/quiqui/main/QUICKSTART.md); [FAQ.md](https://raw.githubusercontent.com/th-nuernberg/quiqui/main/FAQ.md) (all re-opened; first opened 2026-11-23); [public/host.js](https://raw.githubusercontent.com/th-nuernberg/quiqui/main/public/host.js) (new); [test/security.test.js](https://raw.githubusercontent.com/th-nuernberg/quiqui/main/test/security.test.js) (new); [.gitignore](https://raw.githubusercontent.com/th-nuernberg/quiqui/main/.gitignore) (new)
- th-nuernberg/quiqui-questions: [README.md](https://raw.githubusercontent.com/th-nuernberg/quiqui-questions/main/README.md) (includes the AI prompt) and [self-contained-example.yaml](https://raw.githubusercontent.com/th-nuernberg/quiqui-questions/main/self-contained-example.yaml) (re-opened); [config.yaml](https://raw.githubusercontent.com/th-nuernberg/quiqui-questions/main/config.yaml) (new); [lesson5-matching-ranking.yaml](https://raw.githubusercontent.com/th-nuernberg/quiqui-questions/main/lesson5-matching-ranking.yaml) (new)

Other (2026-12-02):

- [th-nuernberg/quiqui repository page](https://github.com/th-nuernberg/quiqui) and [releases](https://github.com/th-nuernberg/quiqui/releases) (re-opened)
- [npm registry: quiqui](https://registry.npmjs.org/quiqui) (new; an unrelated ERC-20 package, so QuiQui is not on npm)

Failed: CHANGELOG.md, CLAUDE.md (git-ignored), AGENTS.md and ACCESSIBILITY.md (404); releases.atom and commits atom feeds (403); compare v1.5.0...v1.5.1 (robots-disallowed); repos.ecosyste.ms (proxy refused); quiqui-questions repository page (rate-limited twice).
