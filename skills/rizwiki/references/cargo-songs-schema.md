# Rizline中文维基 — Cargo Tables Reference (`Songs` & `PageTags`)

Live Cargo tables on `https://rizwiki.cn` (always confirm newly added columns with `cargo_describe`).

## Table 1: `Songs`

### Core Identity & Metadata
| Field | Type | Notes |
|---|---|---|
| `_pageName` | System | Always alias as `_pageName=Title` to link rows back to wiki pages |
| `Title` | `Page` | Song title |
| `Artist` | `String` | Composer / artist |
| `Illustrator` / `Illustrator_PC` | `String` | Jacket illustrator (mobile / PC) |
| `Image` / `Image_PC` | `String` | Jacket file name |
| `Length` | `String` | Display duration (e.g. `2:15`) |
| `Length_Sec` | `Integer` | Duration in seconds (use for sorting/filtering) |
| `BPM` | `String` | Display BPM string (may show ranges like `140-210`) |
| `BPM_Val` / `BPM_Min` / `BPM_Ave` | `Float` | Numeric BPM values (use for `>` / `<` / `ORDER BY`) |
| `BPM_Type` | `String` | Constant vs variable BPM classification |
| `Disc` / `SPDisc` | `String` | Disc / collection (e.g. `Disc 1`, `EX - Single`, `EX - T.S.`) |
| `Cost` | `String` | Unlock cost / method |
| `PEVersion` / `PCVersion` | `String` | Version introduced on Mobile (PE) / PC |
| `OnlyOn` | `Integer` | Platform-exclusive flag |
| `RizlineOriginal` | `Integer` | `1` for Rizline original/exclusive tracks |
| `UpdateDate` | `String` | Release/update date |
| `PreviewTime` / `PreviewTime_Start` / `PreviewTime_End` | `String` / `Float` | Audio preview segment |

### Difficulty, Chart Designer & Note Statistics
For each difficulty tier `D` in `{EZ, HD, IN, AT, SP}` (append `_PC` for PC version columns, e.g. `IN_Hit_PC`):

- `D_Lv` (`String`): Difficulty label
- `D_Chart` (`String`): Chart designer / charter
- `D_Hit` (`Integer`): Total hits
- `D_Tap`, `D_Drag`, `D_Hold`, `D_Line` (`Integer`): Per-type note counts
- `D_Combo` (`Integer`): Max combo
- `D_Score` (`Integer`): Max theoretical score
- `D_RizHit` (`Integer`): Riztime hits
- `D_Density` (`Float`): Average note density

Cross-difficulty maximums (also with `_PC` variants):
- `Max_Hit`, `Max_Tap`, `Max_Drag`, `Max_Hold`, `Max_Line`, `Max_Combo`, `Max_Score` (`Integer`)

### Example `cargo_query` Calls

1. **Top 10 fastest songs by `BPM_Val`:**
```json
{
  "tables": "Songs",
  "fields": "_pageName=Page, Title, Artist, BPM, BPM_Val, Disc",
  "where": "BPM_Val IS NOT NULL",
  "order_by": "BPM_Val DESC, _pageName ASC",
  "limit": 10
}
```

2. **Count songs per `Disc`:**
```json
{
  "tables": "Songs",
  "fields": "Disc, COUNT(*)=SongCount",
  "group_by": "Disc",
  "order_by": "SongCount DESC",
  "limit": 30
}
```

3. **Find all songs with an `AT` chart on mobile:**
```json
{
  "tables": "Songs",
  "fields": "_pageName=Page, Title, Artist, AT_Lv, AT_Chart, AT_Hit",
  "where": "AT_Lv IS NOT NULL AND AT_Lv != ''",
  "order_by": "AT_Hit DESC, _pageName ASC",
  "limit": 50
}
```

---

## Table 2: `PageTags`

| Field | Type | Notes |
|---|---|---|
| `_pageName` | System | Page title |
| `tags` | `String[]` | List field; query using Cargo `HOLDS` operator, e.g. `tags HOLDS 'TAG_NAME'` |
