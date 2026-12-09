# Cleaning Audit Trail

| Field | Issue | Decision | Reason |
|---|---|---|---|
| `game` | 3 missing titles in original data | Remove those rows from analysis copy | Cannot reliably identify an untitled record |
| `release_date` | Text | Parse datetime; derive year | Enables chronological analysis |
| `owners` | Estimated ranges and non-breaking spaces | Normalize whitespace; keep ordered ranges | Avoid false precision |
| `owners_group` | 13 ranges | Explicitly map to five broad groups | Easier comparisons and charts |
| `price` | 3,095 missing originally | Preserve missing; add flag | Missing is not necessarily free |
| `metascore` | 23,838 missing originally | Preserve missing; add flag | Do not invent review scores |
| `developer` / `publisher` | 152 / 120 missing originally | Label `Unknown` | Preserve rows without guessing |
| Playtime | 9 / 12 missing; many zeros | Preserve missing and zero separately | Different data states |
| `number` | Repeats by year | Retain but do not use as global ID | It restarts within each release year |

Original rows: 26,688. Cleaned rows: 26,685. The raw CSV remains unchanged.
