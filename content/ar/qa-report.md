# Source QA — al-muqni (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 330 |
| blocks | 4653 |
| source → extracted chars | 733,760 → 733,766 (-0.001% lost) |
| print page markers | 847 |
| footnote refs / bodies | 25 / 24 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x30: اشاره
- 91 paragraph(s) shorter than 12 chars — check for fragments
- 2 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 1 footnote reference(s) with no body (first: ch-003: ['194'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
