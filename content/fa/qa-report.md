# Source QA — abaqat-al-anvar (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 82 |
| blocks | 55092 |
| source → extracted chars | 17,687,361 → 17,709,420 (0.0% lost) |
| print page markers | 11142 |
| footnote refs / bodies | 7387 / 7267 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x23: مشخصات کتاب
- duplicate chapter title x3: ادامه حدیث غدیر قسمت سند
- duplicate chapter title x4: ادامه حدیث غدیر (قسمت دلالت)
- duplicate chapter title x2: ادامه دلالت حدیث ثقلین
- 277 paragraph(s) shorter than 12 chars — check for fragments
- 24 chapter(s) with <=2 blocks
- 112 footnote reference(s) with no body (first: ch-005: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
