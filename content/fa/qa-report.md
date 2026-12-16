# Source QA — abaqat-al-anvar (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 82 |
| blocks | 48430 |
| source → extracted chars | 16,986,611 → 16,989,046 (0.0% lost) |
| print page markers | 11142 |
| footnote refs / bodies | 7386 / 7375 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x23: مشخصات کتاب
- duplicate chapter title x3: ادامه حدیث غدیر قسمت سند
- duplicate chapter title x4: ادامه حدیث غدیر (قسمت دلالت)
- duplicate chapter title x2: ادامه دلالت حدیث ثقلین
- 636 paragraph(s) shorter than 12 chars — check for fragments
- 24 chapter(s) with <=2 blocks
- 11 footnote reference(s) with no body (first: ch-008: ['4'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
