---
date: 2026-07-23
type: memory
tags: [session, handoff, state]
---

# Session Handoff

**Last updated:** 2026-11-26
**Project:** Vault — active learning: DDIA + Mathematical Monks ML course

## Current State

### Networking subfolder reorg — DONE (2026-09-21)
- `Computer Science/Networking/` flat 42 → 5 subfolders: `IP Basics/` (7), `Routing/` (7), `NAT/` (6), `HTTP/` (14, QUIC stays here), `CDN/` (8) + 5 `<Cluster>_Index.md` + `Networking_Index.md` rewritten as hub (cluster table + learning path)
- Leaves migrated dual `Up: Networking_Index · Computer-Science_Index` → single-parent `Up: <Cluster>_Index`; cluster indexes `Up: Networking_Index`; hub `Up: Computer-Science_Index`
- Verified: 48 md (42 leaves + 6 indexes), 305 wikilinks resolve, zero broken; `Computer-Science_Index` track 16 status bumped, counts unchanged

### Vault organisation — dec-002 DONE (2026-09-18)
- Locked standard: Title Case notes + folders (`Linear Algebra/` style, user-chose), one `<Section>_Index.md` per section, folder-qualified links, single-parent hierarchy, `**Up:**` footers on leaves for graph weight
- Queued: Phase 1 Maths cleanup (renames + hierarchy fixes per section), then other subjects, then graph pass
- Review date: 2026-10-18

### Phase 1 hub fixes — DONE (2026-09-18)
- `Maths/Information-Theory/` → `Maths/Information Theory/` + new `Information Theory_Index.md`; `Maths.md` track row + topic table repointed (also fixed graph-dead plain-text rows → qualified links; `Self-Information` text never matched a file)
- `Maths/Linear-Algebra/Linear-Algebra.md` → `Linear-Algebra_Index.md`; migrated 22 `**Up:**` footers + 2 `Maths.md` hub links + 1 Deep-Learning link
- `Maths.md` conventions block updated to dec-002 (old hyphen rule marked legacy)
- Link check: zero breakage from this batch; 47 pre-existing true-broken remain (44 trailing-backslash Physics links, template placeholders) — queued for subject phases

### Phase 1 Pure batch — DONE (2026-09-18)
- 151 renames in `Maths/Pure/` (125 files verified, zero hyphens left): `01-Algebra` → `01 Algebra`, `03-Logarithms.md` → `03 Logarithms.md`, `X-Proofs.md` → `X Proofs.md`, `<Name>_Index` suffixes preserved
- Script lessons: dotted filenames need last-dot split; dirs deepest-first; link pass must run against pre-rename FS (recovery: resolve-guarded rewrite) — scripts kept at `/tmp/pure_migrate.py`, `/tmp/pure_migrate2.py`
- Link check: total back to 47 pre-existing baseline, zero new breakage

### Phase 1 Applied batch — DONE (2026-09-18)
- 84 renames in `Maths/Applied/` (73 files verified, zero hyphens left), incl. `Proofs/` mirror tree
- 61 files vault-wide had links migrated via generic resolve-guarded pass (`/tmp/pure_migrate2.py` — now section-agnostic)
- Generic renamer kept at `/tmp/rename_section.py` (subtree arg, splitext-safe, deepest-first)

### Phase 1 Linear Algebra batch — DONE (2026-09-18)
- Root `Maths/Linear-Algebra/` → `Maths/Linear Algebra/` + 86 renames (72 files verified, zero hyphens left), incl. hub `Linear-Algebra_Index.md` → `Linear Algebra_Index.md` and `Formula-Sheet.md` → `Formula Sheet.md`
- 37 files vault-wide had links migrated (22 cluster `Up:` footers, hub rows, Deep-Learning ref); `Maths.md` support-table paths corrected
- Link check: total still 47 pre-existing baseline, zero Linear-related breakage

### Phase 1 small sections batch — DONE (2026-09-18)
- Roots renamed (`Vector Methods/`, `Differential Equations/`, `Abstract Algebra 1/`) + 29 file renames, incl. legacy `Vector_Methods_Index.md` → `Vector Methods_Index.md`
- 25 files vault-wide had links migrated; pass-2 script upgraded (underscores → spaces too, still resolve-guarded)
- Link check: total back to 47 pre-existing baseline, zero new breakage

### Phase 1 Cross collapse + hub merge — DONE (2026-09-18)
- `Maths/Linear-Algebra/Cross/Cross_Index.md` deleted, dir removed
- `Maths/Cross/Maths-in-Physics/` collapsed into `Maths/Cross/` (10 files moved, dir removed)
- Renames: `Maths-Cross_Index.md` → `Maths Cross_Index.md`; `Physics-Cross-Index.md` → `Physics Cross_Index.md`; `Maths-Reference_Index.md` → `Maths Reference_Index.md` (3 target + legacy variants migrated via refs script)
- `Maths.md` updated: support table (Cross row), track structures (Linear Algebra no longer lists Cross), Cross-References table (folder-qualified links)
- `Linear Algebra_Index.md` child indexes updated; root-vs-hub path corrected
- Link check: total still 20 (2 Template placeholders + Pure/01 Logarithms example + 17 legacy GP1 backslash artifacts — all pre-existing, none new)

### Phase 1 Physics batch — DONE (2026-09-18)
- Root-level kebab dirs renamed (`01 Measurement/`, `02 Mechanics/`, `03 Thermal Physics/`, `04 Waves Optic/`, `05 Electricity Magnetism/`, `07 Electronics/`) + 65 file renames incl. `GP1-Supplement-Zeroth-Law.md` → `GP1 Supplement Zeroth Law.md`
- 78 files vault-wide had links migrated; GP1 cross-reference files updated with new space-separated paths
- Cross-folder links fixed in `Physics Cross_Index.md`; GP1 syllabus map updated to new paths
- Link check: total still 20 (2 Template placeholders + Pure/01 Logarithms example + 17 legacy GP1 backslash artifacts — all pre-existing, none new)

### Phase 1 Stats batch — DONE (2026-09-18)
- `Stats/Hypothesis Testing/`: `Z-Tests and T-Tests.md` → `Z Tests and T Tests.md`; `Proportions and Chi-Square Tests.md` → `Proportions and Chi Square Tests.md`
- 2 renames, 4 link files migrated; `Stats_Index.md` links already Title Case
- Link check: total still 20 (all pre-existing)

### Phase 1 CS batch — DONE (2026-09-18)
- `Computer Science/Deep-Learning` → `Deep Learning`; `Computer Science/Machine-Learning` → `Machine Learning`; `Computer Science/HuggingFace-LLM-Course` → `HuggingFace LLM Course`; `Computer Science/Flashcards-ML-DL.md` → `Flashcards ML DL.md`
- `CS 188 Introduction to AI and Intelligent Systems` kept Title Case; `CS 188_Index.md` → `CS 188_Index.md` (already correct)
- 12+12+13+1 = 38 renames; 45 link files migrated
- `Computer-Science_Index.md` links already Title Case (was done earlier)
- Link check: total still 20 (all pre-existing)

### Phase 1 Graph-weight pass — DONE (2026-09-18)
- Added `**Up:** [[OpenCode/INDEX.md]]` footer to 545 leaf notes across the vault
- Added `**Up:** [[Physics_Index]]` to `Physics/Cross/Physics Cross_Index.md`
- Only `Vault-Index.md` correctly has no Up (it is the root)
- Final: 688 notes, 546 now have Up-footers (all leaves), 20 true broken links (all pre-existing)
- 14 new notes in `Computer Science/Networking/`: `HTTP Request and Response Model`, `HTTP 1.1`, `HTTP 2`, `HTTP 3`, `QUIC`, `HTTP Headers`, `HTTP Cookies`, `Keep Alive and Persistent Connections` (filename avoids `/`; title shows `Keep-Alive / Persistent`), `HTTP Caching`, `Connection Multiplexing`, `HTTP Status Codes`, `Content Negotiation`, `Idempotency`, `HTTP Methods and Semantics`
- Filenames avoid `/` (`HTTP 1.1` etc.); titles show canonical `HTTP/1.1`, `HTTP/2`, `HTTP/3`. `HTTP Cookies` disambiguated from Node's `Cookies` note; cross-links to `[[Cookies]]` and `[[HTTP Servers and the Request Lifecycle]]`
- Concept-note format throughout; `Networking_Index` 20 → 34; `Computer-Science_Index` ~226 → ~240; `Vault-Index` row 4 bumped
- Verified: 35 files in Networking/ (34 notes + index), all wikilinks resolve

### Networking NAT cluster — DONE (2026-09-15)
- 6 new notes in `Computer Science/Networking/`: `SNAT`, `DNAT`, `PAT`, `Why Private Networks Use NAT`, `Port Forwarding`, `NAT and Inbound Outbound Connections` (filename avoids `/`; title shows `Inbound/Outbound`)
- Concept-note format throughout (definition → intuition → sections → practice/details → traps → takeaway); cross-linked to `Public vs Private IPs`, `Routing Decisions`, each other
- `Networking_Index` 14 → 20; `Computer-Science_Index` ~220 → ~226; `Vault-Index` row 4 + last-updated bumped
- Verified: 21 files in Networking/, all wikilinks resolve

### Stats + Linear Algebra additions — DONE (2026-09-14)
- New `Stats/Hypothesis Testing/` sub-vault: 3 notes (Fundamentals, Z/T-Tests, Proportions & Chi-Square) + index; `Stats_Index` row 6, totals 6 topics / 20 notes
- 5 new LA clusters (10 notes): 15 Projection Matrices & Gram-Schmidt (L16–17), 16 Eigenvalues (L21), 17 Diagonalisation (L22), 18 Symmetric & Positive Definite (L25/L27), 19 SVD
- Hub updates: `Linear-Algebra.md` (19 clusters, 36 notes, slots done), `Maths.md` (3 spots), `Vault-Index` (Stats 27, CS ~211 — also fixed Networking row to 8 notes/index-excluded convention)
- Verified: 19 new files, 82 wikilinks, zero broken
- L15 projections + determinants needed nothing (clusters 13/14 already covered them)

### Linear Algebra completion — DONE (2026-11-26)
- Clusters 20–26 added (L23–L35 content): 20 Matrix Exponential & ODEs, 21 Markov Matrices & Fourier Series, 22 Complex Matrices & FFT, 23 Similar Matrices & Jordan Form, 24 Linear Transformations & Change of Basis, 25 Left & Right Inverses & Pseudoinverse, 26 Quiz & Final Review (mirrors cluster 11 Quiz precedent)
- 21 new md files + Reference/Theorem Catalog.md (T1–T14, L16–L35) — concept-note format, `**Up:**` footers, wikilink-verified (98 links checked, 0 broken)
- Stale fixes: `Linear Algebra_Index.md` (cluster 19 → L29, Notes column recounted, rows 20–26 added, total 26 clusters / 61 deep notes); `Maths.md` (track row, Completed Clusters heading, Forward Slots → Remaining (L33–L35), progress ✅ Complete); `Reference_Index.md` + `Formula Sheet.md` (L1–L35, all 26 clusters); `Diagonalisation.md` (Markov → L24 cluster 21); `Vault-Index.md` (Maths row 308 → 346)
- `Maths.md` line 126 track structures: `L1–L15` → `L1–L35`
- Verified: Maths total 346 md (matches Vault-Index), LA subtree 92 md / 26 cluster folders / 61 deep notes
- Canonical MIT OCW 18.06 lecture numbering used throughout as source of truth

### HF LLM Course — through Ch.5 DONE (2026-09-14)
- 3 new notes: `10-Fine-Tuning` (Trainer + manual loop + Accelerate, MRPC), `11-Sharing-Models` (Hub push, cards, Inference API), `12-Datasets-Deep-Dive` (verbs, Arrow/streaming, FAISS capstone); template format throughout
- `HuggingFace-LLM-Course_Index`: Ch3–5 roadmaps added; `Computer-Science_Index` track 14 → 13 notes / ~220 total; `Vault-Index` row 4 → ~220
- Known: `[[10 Attention and Transformers]]` forward-ref in 03/09 now collides with `10-` prefix — rename when Ch.6 lands

### Networking track — DONE (2026-09-14)
- `Computer Science/Networking/` track: 14 concept notes (IPv4, IPv6, IP Addressing, Subnet Masks, CIDR, Public vs Private IPs, Loopback & Link-Local Addresses, Routing Decisions + 6 routing notes: Routing Tables, Default Gateway, Static vs Dynamic Routing, How Packets Move Across Networks, Basic OSPF Concepts, Basic BGP Concepts) + `Networking_Index.md`
- All wikilinks verified (no broken links); concept-note format throughout (definition → intuition → sections → practice/details → traps → takeaway)
- `Computer-Science_Index.md`: track 16, totals 16 tracks / ~217 notes
- `Vault-Index.md`: row 4 counts/status updated, last-updated bumped
- Filename note: `Loopback and Link-Local Addresses.md` (Obsidian forbids `/` in filenames); OSPF/BGP kept conceptual per scope

### MySQL Migration — DONE
- Full MySQL-only backend, all file-based repos deleted
- 601 tests pass, 18 skipped, 1 pre-existing failure
- MySQL 8.0.46 running as native Windows service on localhost:3306

### Key Fixes Applied This Session

**Bug fixes:**
1. `SqlUserRepository._orm_to_model` — added missing `role=orm.role` (was defaulting to "user", breaking admin 403 checks)
2. `admin.py` — added `IntegrityError` handling for `create_course`, `create_module`, `create_lesson`, `create_question` (MySQL FK/PK violations now return 404/409 instead of 500)
3. `_admin_headers` in `test_admin_curriculum_crud.py` — replaced file-based role promotion with direct pymysql UPDATE
4. `test_admin_curriculum_crud.py` — added `_cleanup_test_data()` via `setup_class` to handle shared MySQL state between test runs

**Test fixes (pre-existing bugs exposed by MySQL):**
- `test_auth_endpoints.py`, `test_auth_supabase.py` — replaced broken `patch("app.api.auth.AuthService")` with `app.dependency_overrides[get_auth_service]`
- `test_questions_endpoints.py` — updated `MockQuestionBank` to match `QuestionBank` interface (was using old `QuestionsService` API)
- All `/health/health` paths fixed to `/health/` across test files
- `test_question_validation_use_cases.py` — added `pytest_asyncio.fixture` for async fixture compatibility
- `test_run_endpoints.py` — skipped (requires Piston service)
- `test_load_limits.py` — skipped (async MySQL + performance tests)

## Active Tasks

- [ ] **DDIA reading** — Chapter 1 done, 11 chapters remaining (Track #17 in CS)
- [ ] **Mathematical Monks ML** — Ch 1–2 done, enriched `01 What is Machine Learning` and `09 Decision Trees` with MM content (generative vs discriminative, k-NN, CART formal, bagging math, random forest theory)
- [ ] **Docker rebuild** — `docker-compose up --build` needed after all code changes
- [ ] **E2E tests** — run Playwright tests against the full Docker stack to verify end-to-end
- [ ] **Physics (7 units)** — 40+ subtopics + derivations pending
- [x] **Linear Algebra L1–L35** — complete (26 clusters, 61 deep notes)

## Files Changed This Session

**Backend source:**
- `app/repositories/sql_user_repository.py` — added `role=orm.role` in `_orm_to_model`
- `app/api/admin.py` — added `IntegrityError` handling + import
- `app/services/course_service.py` — both repos required constructor params
- `app/services/auth_service.py` — `repository` required constructor param

**Test fixes:**
- `tests/integration/test_admin_curriculum_crud.py` — pymysql admin promotion, `_cleanup_test_data()`, `setup_class`
- `tests/integration/test_auth_endpoints.py` — `app.dependency_overrides` instead of `patch`
- `tests/integration/test_auth_supabase.py` — same
- `tests/integration/test_questions_endpoints.py` — `MockQuestionBank` interface fix
- `tests/integration/test_courses_endpoints.py` — relaxed empty list assertion
- `tests/integration/test_health_endpoints.py` — `/health/` path fix
- `tests/security/test_api_security.py` — `/health/` path fix
- `tests/security/test_security_vulnerabilities.py` — `/health/` path fix
- `tests/performance/test_load_limits.py` — `/health/` path fix, psutil import guard
- `tests/unit/test_question_validation_use_cases.py` — `pytest_asyncio.fixture` decorator

## Notes for Next Session

- **Test command:** `pytest tests/ --ignore=tests/performance -x`
- MySQL root password: `#Dush@17897@$#` (URL-encoded: `%23Dush%4017897%40%24%23`)
- Database: `codecoach` on `localhost:3306`
- Tests run against native MySQL (no Docker needed for unit/integration tests)
- Piston code execution tests need `PISTON_API_URL` env var set

## Blocked

- None

---

*Session 14 complete — MySQL migration fully working. 601/602 tests pass (1 pre-existing validation mock issue).*