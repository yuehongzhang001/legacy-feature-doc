---
name: legacy-feature-doc
description: Investigate how a feature works in the legacy FortiVoiceUC client checkout configured in this skill (C++ core + Kotlin/Swift UI) and write an English reference doc under doc/ for porting it to this Flutter project. Use when the user asks to "调查旧项目"/"研究老代码"/"参考旧实现" of some feature, or to document a legacy flow (call, chat, MUC, presence, login, contacts, avatars, push, …) before implementing it here.
---

# Legacy feature → porting doc

Produce `doc/<feature>.md`: a short diagram-led explanation a human can read in
five minutes, followed by an exhaustive detail dump an AI can implement from.

## 0. Scope the question first

Get the feature name and, if ambiguous, one clarifying question — no more.
Then decide the **boundary** of the investigation and state it in the doc:
which layer(s) the port needs (protocol/server contract only? C++ core logic?
UI behaviour too?). Everything outside that boundary is not investigated.

## 1. Where to look

Legacy repo: `<LEGACY_REPO>`.

> **Install step — required.** `<LEGACY_REPO>` above is a placeholder. Replace
> it with the absolute path of your local FortiVoiceUC checkout (e.g. `~/git/linux/fortivoiceuc` expanded), or ask the user for it
> the first time this skill runs and do not proceed until you have it. Never
> commit a personal path back to this skill's repository.

That absolute path is for *your* reading only — it must never appear in the doc you write
(see "Paths in the doc" below). Read its `AGENTS.md`
and `doc/*.md` (`fortifone.md`, `android.md`, `ios.md`, `fvcpjsip.md`,
`fvcxmpp.md`, `migbase.md`, `ucbase.md`, `ucdb.md`) **before** grepping — they
name the modules and entry points and save most of the search.

| Layer | Path |
|---|---|
| Logging / net utils / version | `migbase/` |
| SQLCipher DB, avatars | `ucdb/` |
| HTTP REST data modules (server API) | `ucbase/datamodule/`, `ucbase/connection/` |
| SIP / voice / video | `fvcpjsip/` |
| XMPP / IM / MUC | `fvcxmpp/` |
| Dart FFI bridge | `fvucffi/` |
| Android UI (Kotlin, authoritative reference client) | `arch/android/app/`, `chatkit/` |
| iOS UI (Swift) | `arch/ios/FortiFone/` |
| Native ⇄ Java bindings | `fvcpjsip/fvcpjsip.i`, `fvcxmpp/fvim.i` |

Search order that works: doc → SWIG `.i` interface (the public surface) →
C++ implementation → Kotlin call sites (they show the *intended* usage and the
ordering/threading assumptions).

Trace **downward to the wire**. The port target is Dart, so the durable facts
are the protocol contract (stanza/IQ shapes, REST paths, payload fields, SIP
headers) and the state machine — not the C++ class layout. Note C++ internals
only where they encode a server quirk or a non-obvious ordering rule.

Read files rather than trusting the legacy docs where they conflict with code;
the code wins. Never modify anything in the legacy repo — it is read-only here.

## 2. Cross-check against this project

Before writing, grep this repo (`lib/`, `doc/`) for what already exists: an
equivalent service, a partial port, a doc covering the same area. The doc must
say what is already done here and what is genuinely missing, and must link to
existing `doc/*.md` instead of restating them.

## 3. Write `doc/<feature>.md`

Snake_case filename matching the feature. English only. Two parts, in this
order, with the split explicit.

### Part A — the essence (for humans)

Hard limits: **≤ 2 pages, diagram-led, 3–6 mermaid diagrams, prose only as
glue.** No file listings, no API tables, no history, no "it is important to
note". Every sentence must carry a fact that the diagram cannot.

1. **One-line summary** — what the feature does and the single most surprising
   thing about how (the constraint a newcomer would otherwise get wrong).
2. **Flow diagram** — `flowchart TD`, entry point → wire → result. Label edges
   with the trigger, not with "then".
3. **Key-node diagrams** — one per decision point that actually carries risk:
   state machine (`stateDiagram-v2`), message exchange (`sequenceDiagram`),
   or the branch/retry/fallback logic. Under each, at most 3 bullets: what
   decides, what happens on each branch, what breaks if you get it wrong.

Style follows the existing docs — see `doc/muc_invite_members.md` and
`doc/avatars.md`. Use `<b>`/`<br/>`/`<code>` inside mermaid node labels, and
`style X fill:#e0ecff,stroke:#36c` sparingly to mark the entry point and the
one node that matters most. Keep labels short enough to render.

### Part B — implementation details (for AI)

Now be exhaustive; brevity is no longer a virtue. Cover, with legacy
`path/to/file.cpp:line` citations on every non-obvious claim — always relative
to the legacy repo root (`fvcxmpp/fvim.cpp:412`, never
`/Users/…/fortivoiceuc/fvcxmpp/fvim.cpp:412`):

- **Protocol contract** — exact stanzas / IQ namespaces / REST method + path +
  query params / SIP headers, with a real example payload for each direction.
  Field-by-field: name, type, required?, meaning, observed values.
- **State & storage** — every field persisted, where, key/uniqueness, when it
  is written vs. cleared, what survives a restart.
- **Sequencing & concurrency** — what must be awaited, what must not, ordering
  constraints, timeouts and their values, retry/backoff, debounce, pagination
  limits.
- **Edge cases & failure modes** — offline, expired session, server errors and
  their codes, duplicate/out-of-order events, empty results.
- **Server quirks / bugs** — anything the legacy code deliberately works
  around, with the workaround and why it exists. These are the highest-value
  lines in the doc; call them out explicitly.
- **Port notes** — mapping to this project's layers (service → repository →
  provider → screen), which existing Dart code to extend, what is already
  covered elsewhere, and what remains open/unverified.

Mark anything inferred rather than read as `**Unverified:**` — never present a
guess as fact.

### Paths in the doc

**No absolute path may appear anywhere in the generated doc** — not in prose,
citations, mermaid labels, code blocks, or example commands. This includes
machine-specific roots (`/Users/…`, `/home/…`, `/storage/…`, `C:\…`), `~`
expansions of them, and build or checkout directories. Absolute paths are
machine-specific: they break for every other reader and leak the local layout.

Write instead:

- legacy files → relative to the legacy repo root: `ucbase/datamodule/foo.cpp:88`
- files in this project → relative to the project root: `lib/services/foo.dart:41`
- when a root itself must be named, refer to it by name, e.g. "the legacy repo"
  or "the legacy repo root", never by its path

## 4. Finish

- Verify every mermaid block parses (balanced quotes/brackets, no stray `|`).
- Verify every cited `file:line` exists in the legacy repo.
- Grep the finished doc for absolute paths (`/Users/`, `/home/`, `/storage/`,
  `~/`, drive letters) and rewrite any hit as a repo-relative path.
- Report to the user: doc path, the boundary you set, and the open questions.
- Do not add the doc to git or commit unless asked.
