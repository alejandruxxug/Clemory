# Clemory — Design

A shared, self-maintaining context layer for AI coding agents.

The team's collective understanding of a codebase — decisions, gotchas, how
subsystems really work — captured as the agent works, kept honest against git,
and inherited by every teammate's agent. New engineers' AI starts fluent.
Everyone's AI stops re-reading the same files every session.

## The three angles (one product)

- **Honest / in-sync memory** — the trust layer. Notes are anchored to the code
  so staleness is detectable, not silent.
- **Onboarding** — a new dev's agent inherits the whole team's context on day
  one instead of re-deriving it from scratch.
- **Cheaper exploration** — measurable proof it works: fewer tokens spent
  rediscovering what the team already learned.

The non-negotiable property the whole thing rests on: **a note must be
trustworthy.** A stale note is worse than no note, because the people most
helped by Clemory (new devs) are the least able to spot a wrong one.

## The model (decided for v0)

Clemory is **not** a folder of dumb markdown. It is a **graph whose nodes are
code symbols and notes**, anchored to the code so it survives refactors and
detects real drift, and **serialized as files in git** so it diffs, merges, and
reviews in a PR.

### Nodes

- **Symbol nodes** — real code entities (`refreshSession`, `PaymentService`),
  discovered by parsing the codebase. Identity is the symbol, not a line number.
- **Note nodes** — a single fact about the codebase (decision, gotcha,
  architecture, glossary, invariant), authored by a human or drafted by the
  agent.

### Edges

- `note —about→ symbol` — anchoring. The note is "about" one or more symbols.
- `symbol —calls/imports→ symbol` — pulled from the code itself (the AST).
- `note —supersedes / contradicts / depends-on→ note` — relationships between
  notes; how conflicts stay explicit instead of two notes silently disagreeing.

So when the agent is about to touch `refreshSession`, it can traverse one hop:
the notes directly about it, the notes about its callers, and any contradictions
— a *map*, not a flat search result.

### Why symbol-anchoring (not file/line)

Anchoring to `session.ts:42` breaks the moment someone reformats or moves code —
the note screams "stale" when nothing actually changed, and false alarms destroy
trust fast. Anchoring to the **symbol** (name + a hash of its
signature/body) lets Clemory tell apart:

- code *moved* → re-anchor silently, note still valid.
- code *changed* → real drift, flag it.

## A note (serialized form)

One note = one file (markdown + frontmatter) so it diffs and merges in git and a
human can read it in a PR.

```markdown
---
id: auth-session-refresh
kind: gotcha                      # decision | gotcha | architecture | glossary | invariant
title: Session refresh is driven by the mobile client, not the server
about:                            # symbol anchors — drives drift detection
  - symbol: refreshSession
    file: src/auth/session.ts
    sighash: 3f9a1c               # hash of signature+body at verify time
edges:
  supersedes: []
  contradicts: []
  depends_on: [auth-401-retry]
author: alejandrux@gmail.com
created: 2026-06-25
verified: 2026-06-25              # last time confirmed true (trust tracks this, not created)
confidence: high                  # high | medium | low — decays as anchors drift
status: active                    # active | stale | disputed | retired
---

The server never initiates a token refresh. `refreshSession` only runs in
response to a 401 retried by the mobile client. Dead-looking server paths exist
(`maybeRefresh` in middleware.ts) but are never reached in production — do not
"fix" them.

Why: legacy from the v1 mobile app; removing it broke offline mode in 2025-Q4.
```

## Drift detection — the trust mechanism

For each `about` anchor, re-parse the symbol and compare its current `sighash`
to the stored one:

- symbol unchanged → note stays `active`.
- symbol moved but unchanged → re-anchor (update file path), stay `active`.
- symbol body/signature changed → flag `⚠️ possibly stale: refreshSession changed
  since this note was verified`. Confidence decays. Drift can also flag notes
  on *neighboring* symbols via the graph.
- symbol deleted → flag `disputed`, push for human review.

Drift is **never** silent. The agent reads notes with these flags inline.

## The capture-and-heal loop

Memory that gets *more* accurate the more the team uses it, not less.

1. **Read (SessionStart / pre-task)** — notes for the symbols in play are
   injected into the agent's context, with drift flags, one graph hop out.
2. **Capture (Stop / PostToolUse after a feature lands)** — the agent drafts
   new/updated notes from the diff. Drafts, not commits.
3. **Heal (contradiction found)** — if the agent reads code that disagrees with
   a note, it proposes a correction and marks the old note `disputed`.
4. **Gate (human approval)** — drafts/corrections land as proposed changes a
   human approves, ideally in the PR. Required human discipline is *review*, not
   *authorship* — that's the bet on adoption.

## Decided

- **Model:** symbol+note graph, symbol-anchored, serialized as files in git
  (options 1 + 3 from the v0 discussion).
- **First language:** TypeScript / JavaScript — most vibe-coded projects live
  here, and the TypeScript compiler API parses both with real symbol resolution.
  Parser via `ts-morph`.
- **Stack:** Node + TypeScript CLI, distributed via `npx clemory`. Hooks call
  `clemory read | capture | check`.
- **Claude Code-native first**, store as plain files so a tool-agnostic reader
  is a cheap later addition.

## Parked (revisit later)

- **Verifiable notes** (was option 2) — a note type that *proves itself* by
  re-running a machine check (e.g. "nothing under `mobile/` imports
  `PaymentService`"). The purest form of honest memory; slots into the same
  graph as a self-checking node type. Add after the symbol-anchored graph works.
- **More languages** — Python next-most-likely. Each language = one parser
  adapter behind a common symbol interface; design the parser layer so this is
  pluggable, don't hardcode TS assumptions into the core.
- **Retrieval index** — embeddings/vector search over notes if the flat+graph
  lookup gets slow at scale. Code lookup itself stays with grep/the agent;
  notes are the learned layer on top, not a code-search replacement.
- **Closed-loop autonomy** — how aggressively the heal step self-corrects vs.
  always gating on a human. Start conservative (always gate).
