---
date: 2026-09-18
type: decision
status: active
tags: [vault, naming, hierarchy, graph]
---

# Decision: Vault naming, hierarchy, and graph-weight standard

## Context

## Decision
Adopt one vault-wide standard with three pillars:

**1. Single-parent hierarchy (core subject nodes).**
Every note is table-linked from exactly one section `_Index.md`; every section index is linked from its subject hub (`Vault-Index → hub → section index → notes`, no skipped levels). Cross-track links live only in section `Cross/` pages — one `Cross/` per subject, no nested per-section Cross folders, no bidirectional `*-in-*` pairs.

**2. Clean naming.**
- Notes: `Title Case with spaces`, keep numeric ordering prefixes (`01`, `12.1`) — numbers stay, kebab-case goes.
- Folders: `Title Case with spaces` (e.g. `Linear Algebra/`, not `Linear-Algebra/`).
- Indexes: exactly one `<Section>_Index.md` per section; one `<Subject>.md` hub per subject. No MOCs, no `-Index` dashes, no suffix-less hubs.
- Links: always folder-qualified wikilinks (e.g. a link pointing at `Pure/01 Logarithms`); plain-text entries in index tables are forbidden.

**3. Subjects are the biggest graph nodes.**
Obsidian sizes nodes by link degree, so link-weight must concentrate upward: complete index tables (every note listed), one `**Up:**` footer pointing at the parent index on every leaf (extends the existing index-note convention), hub links to all section indexes. Cross/MOC registry pages link sparingly — they must never rival hubs.

## Rationale
- Title Case chosen over kebab-case because AGENTS.md already mandates it for notes and most newer tracks (Stats, Networking) follow it — standardising on the incumbent, not inventing a third dialect.
- Folders with spaces chosen explicitly by Dushmilan (2026-09-18); matches `Stats/`, `Software Engineering/`, `Discrete Math/`.
- Single-parent + folder-qualified links eliminate the two observed breakage modes: ambiguous bare links (e.g. a bare `03-Logarithms` link matching multiple tracks) and graph-dead plain-text rows.
- Up-footers on leaves are the cheapest way to grow hub degree (~670 inbound links for one `**Up:**` footer line each) without touching note bodies.

## Options Considered
- **Kebab-case folders, Title Case notes:** rejected — two conventions to remember, user chose spaces.
- **Strip numeric prefixes in renames:** rejected — prefixes carry ordering that titles don't; keep them.
- **Leave leaves footer-less, grow hubs by outbound links only:** rejected — hubs linking out grows hub degree but leaves orphans invisible; Up-footers make parentage auditable by script.

## Consequences
- ~670 notes across 5 subjects need renaming/relinking; Maths first (326 notes), batched per section with a zero-broken-links check after each batch (renames must migrate links in the same pass).
- AGENTS.md note-conventions section to be updated with the folder rule + Up-footer-on-leaves rule once Phase 1 proves them.

## Confidence
8/10 — standard mirrors what already works in the newest tracks; risk is rename-link churn, contained by per-batch verification.

## Supersedes
Nothing (first vault-organisation decision).

## Review date
2026-10-18 — check: Maths fully converted, graph ranking reads hubs-largest, zero broken links.

## Related
- `[[Memory/rules]]`
- `[[Memory/session-handoff]]`
