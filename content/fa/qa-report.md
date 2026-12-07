# Source QA — abaqat-al-anvar (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 42 |
| blocks | 75324 |
| source → extracted chars | 17,711,231 → 17,711,556 (-0.002% lost) |
| print page markers | 11142 |
| footnote refs / bodies | 7985 / 7375 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x3: ادامه حدیث غدیر قسمت سند
- duplicate chapter title x5: اشاره
- duplicate chapter title x4: ادامه حدیث غدیر (قسمت دلالت)
- duplicate chapter title x2: ادامه دلالت حدیث ثقلین
- 840 paragraph(s) shorter than 12 chars — check for fragments
- 1 chapter(s) with <=2 blocks
- 543 footnote reference(s) with no body (first: ch-004: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
