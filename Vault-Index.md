---
date: 2026-08-24
type: index
tags: [vault-map, navigation]
---

# Vault Index

> Master entry point. This page links **only** to the six main hubs — every hub owns its own detail. `University/Semester 1/` → `Physics/` 2026-09-01; `Knowledge Base/` → `Computer Science/` tracks 12–15 2026-09-01.

**Hierarchy rule:** `Vault-Index → main hub → section index → topic index → notes`. No skipped levels.

## 🌐 Main Vaults

| #   | Subject                                                                                                                           | Hub                        | Notes | Status                                                                                                                                                                            |
| --- | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 📐 Mathematics — Algebra · Calculus · Mechanics · Linear Algebra · Differential Equations · Abstract Algebra · Information Theory | [[Maths]]                  | 362   | ✅ Complete                                                                                                                                                                        |
| 2   | ⚛️ Physics — GCE A/L, 7 units                                                                                                     | [[Physics_Index]]          | 73    | ✅ Complete                                                                                                                                                                        |
| 3   | 📊 Statistics — Probability · Regression · Inference · Hypothesis Testing                                                         | [[Stats_Index]]            | 27    | ✅ Complete                                                                                                                                                                        |
| 4   | 💻 Computer Science — Fundamentals · Languages · Databases · DSA · ML/DL/HF · Networking                                          | [[Computer-Science_Index]] | 268   | ✅ Complete — Knowledge Base merged as tracks 12–15 (2026-09-01); Networking track 16 (2026-09-14); NAT 6 + HTTP 14 + CDN 8 notes (2026-09-15); HF course through Ch5 (2026-09-14) |
| 5   | 🤖 CS 188 — Intro to AI                                                                                                           | [[CS 188_Index]]           | 3     | 🟡 Started                                                                                                                                                                        |
| 6   | 🛠️ Projects & Operations                                                                                                         | [[Opencode INDEX]]         | 22    | 🔵 Active                                                                                                                                                                         |

---

## 🧭 How to navigate

- **Know the subject?** Jump straight to its hub above.
- **Lost?** Any note → its `_Index` → hub → here.
- **Cross-subject links** live in each hub's `🌐 Main Vault Network` table.


*Last updated: 2026-09-15*

## 🕒 Recently Updated (live via Dataview)

```dataview
TABLE WITHOUT ID file.link AS "Note", dateformat(file.mtime, "yyyy-MM-dd HH:mm") AS "Modified"
WHERE contains(file.path, "Computer Science") OR contains(file.path, "Maths")
SORT file.mtime DESC
LIMIT 8
```

> Requires the **Dataview** community plugin (Settings → Community plugins → Browse → "Dataview" → Enable). Without it this block shows as plain code.
