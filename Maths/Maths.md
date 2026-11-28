---
date: 2026-08-23
type: subject-hub
tags:
  - maths
  - a-level
  - combined-mathematics
  - linear-algebra
  - university
  - hub
---

# Mathematics — Master Hub

> **Tracks:** Pure Mathematics · Mechanics · Abstract Algebra 1 · Differential Equations · Linear Algebra · Information Theory · Vector Methods · Reference · Cross

---

## 🗺️ Track Map

| Track | Scope | Entry Point | Status |
|-------|-------|-------------|--------|
| 📐 **Pure Mathematics** | Algebra, Analytical Geometry, Trigonometry, Calculus, Vectors | [[Pure/Pure_Index]] | ✅ Complete |
| ⚙️ **Mechanics** | Kinematics, Dynamics, Statics, Circular Motion, SHM, Moment of Inertia | [[Mechanics/Mechanics_Index]] | ✅ Complete |
| ➗ **Abstract Algebra 1** | Sets, relations, divisibility, groups, modular arithmetic | [[Abstract Algebra 1/Abstract Algebra 1_Index]] | 🟡 In progress |
| ∫ **Differential Equations** | ODEs, first-order through higher-order | [[Differential Equations/Differential Equations_Index]] | 🟡 In progress |
| 🔢 **Linear Algebra** | Strang MIT 18.06 — clusters L1–L32 + L33–L35 review of 35 | [[Linear Algebra/Linear Algebra_Index]] | 🟢 L1–L32 complete · L33–L35 review done |
| 📊 **Information Theory** | Self-information, entropy, dependence | [[Information Theory/Information Theory_Index]] | ✅ 3 notes |



---

> **Vector Methods** (Stewart Ch12–13) is cross-listed under Pure Mathematics — [[Vector Methods/Vector Methods_Index]].

---

## 🔢 Linear Algebra — Strang MIT 18.06

> Hub: [[Linear Algebra/Linear Algebra_Index]] · Isolated self-study track · each cluster = sub-vault with `_Index` + deep sub-notes

### Completed Clusters (L1–L32)

| # | Cluster | Sub-Vault | Lectures | Notes |
|---|---------|-----------|----------|-------|
| 01 | **Linear Systems & $A\mathbf{x}=\mathbf{b}$** | [[01 Linear Systems/01 Linear Systems_Index]] | L1 | 2 |
| 02 | **Elimination & RREF** | [[02 Elimination/02 Elimination_Index]] | L2, L7 | 2 |
| 03 | **Matrix Multiplication & Inverses** | [[03 Multiplication Inverses/03 Multiplication Inverses_Index]] | L3 | 2 |
| 04 | **LU Factorization** | [[04 LU/04 LU_Index]] | L4 | 2 |
| 05 | **Transposes, Permutations** | [[05 Transposes Permutations/05 Transposes Permutations_Index]] | L5, L6 | 2 |
| 06 | **Complete Solutions & Rank** | [[06 Complete Solutions/06 Complete Solutions_Index]] | L8 | 2 |
| 07 | **Independence, Basis, Dimension** | [[07 Independence Basis/07 Independence Basis_Index]] | L9 | 2 |
| 08 | **Four Fundamental Subspaces** | [[08 Four Subspaces/08 Four Subspaces_Index]] | L10 | 1 |
| 09 | **Matrix Spaces & Rank 1** | [[09 Matrix Spaces Rank1/09 Matrix Spaces Rank1_Index]] | L11 | 2 |
| 10 | **Graphs, Networks, Incidence** | [[10 Graphs Networks/10 Graphs Networks_Index]] | L12 | 2 |
| 11 | **Quiz 1 — Synthesis** | [[11 Quiz Synthesis/11 Quiz Synthesis_Index]] | L13 | 1 |
| 12 | **Orthogonality** | [[12 Orthogonality/12 Orthogonality_Index]] | L14 | 2 |
| 13 | **Projections & Least Squares** | [[13 Projections Least Squares/13 Projections Least Squares_Index]] | L15 | 2 |
| 14 | **Determinants** | [[14 Determinants/14 Determinants_Index]] | L18–L20 | 2 |

### Remaining (L33–L35)

L33–L35 are Quiz 3 and Final Course reviews, covered by cluster 26 (Quiz and Final Review). All content lectures L1–L32 are complete.

### Support Structure

| Folder | Contents |
|--------|----------|
| `Linear Algebra/Proofs/` | [[Proofs/Proofs_Index]] |
| `Linear Algebra/Reference/` | [[Reference/Reference_Index]] · `Formula Sheet.md` |
| `Cross/` | [[Cross/Maths Cross_Index]] · problem patterns, formula sheets, cross-track links |

---

## 📊 Information Theory

| Topic | File |
|-------|------|
| **Self-Information** | [[Information Theory/Information Content (Self-Information)]] |
| **Shannon Entropy** | [[Information Theory/Shannon Entropy H(X)]] |
| **Measuring Relationships** | [[Information Theory/Measuring Relationships]] |

---

## 📐 Vault Conventions (how this folder is organized)

**Naming rules** (per [[dec-002-vault-naming-and-hierarchy]] — supersedes the old hyphenated-names rule below during migration)
- Folders & files: `Title Case with spaces`, numeric ordering prefixes kept (`01`, `12.1`)
- One `<Section>_Index.md` per section, one hub per subject; links always folder-qualified (e.g. `Mechanics/01 Kinematics/01 Kinematics_Index`)
- Legacy (still present in unmigrated sections): `Hyphenated-Names`, bare links — being converted section by section

**Track structures** — each track keeps its own internal logic:

| Track | Structure | Proofs | Reason |
|-------|-----------|--------|--------|
| Pure Mathematics | Deep sub-vault per subtopic (`concept.md` + `-Proof.md` + `_Index`) | Beside concepts | Topic grouping |
| Mechanics | Concept notes in topic folder; proofs centralized in `Mechanics/Proofs/NN-Topic/` | Central tree | Keeps mechanics folders lean |
| Linear Algebra | Cluster sub-vaults (L1–L35) + own `Proofs/`, `Reference/` | Own folder | Course-style self-study |
| Vector Methods | Flat numbered notes (`12.x`, `13.x` Stewart sections) | None by design | Mirrors textbook sections |
| Abstract Algebra 1 / Differential Equations | Flat numbered notes + Quiz Synthesis | None by design | Course notes |
| Information Theory | Standalone concept notes | — | Small reference set |

> Numbering note: inside a topic, the topic index reuses the topic number (`03-Trigonometry_Index` alongside subtopics `03.1-`…`03.8-`) — this is intentional, not a collision.

---

## 🔗 Cross-References & Resources

| Resource | Purpose |
|----------|---------|
| [[Cross/Maths Cross_Index]] | Cross-track connections, problem patterns, formula sheets |
| [[Maths Reference_Index]] | Code patterns, papers, external resources |
| `Reference/Math-Note-Template.md` | The 8-block math note template & style guide |
| [[Maths-MOC]] | Cross-track connections (MOC index) |

---


---

## 📊 Progress Summary

| Track | Units | Sub-units | Proofs | Status |
|-------|-------|-----------|--------|--------|
| Pure Mathematics | 5 topics | 41 subtopics | 41 | ✅ Done |
| Mechanics | 6 topics | 33 subtopics | 33 | ✅ Done |
| Abstract Algebra 1 | 5 + quiz | — | — | 🟡 In progress |
| Differential Equations | 10 + quiz | — | — | 🟡 In progress |
| Linear Algebra | 26 clusters (L1–L32 + L33–L35 review) | 61 deep notes | Proofs folder | ✅ Complete |
| Information Theory | 3 notes | — | — | ✅ Done |

---

*Last updated: 2026-08-24* | *Vault root: `Maths/`*

---

**Up:** [[Vault-Index]]
