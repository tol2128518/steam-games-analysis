# Data Dictionary

| Source column | Meaning | Handling |
|---|---|---|
| `number` | Sequence number that restarts within release year | Retained; not a global unique ID |
| `game` | Game title | Three missing-title rows removed from cleaned copy |
| `release_date` | Release date stored as text | Parsed to datetime |
| `price` | Listed price in US dollars | Missing values preserved |
| `owners` | Estimated ownership range | Ordered categorical text range |
| `developer` | Developer name | Missing values labeled `Unknown` |
| `publisher` | Publisher name | Missing values labeled `Unknown` |
| `average_playtime` | Average playtime in minutes for source measurement window | Missing values preserved |
| `median_playtime` | Median playtime in minutes for source measurement window | Missing values preserved |
| `metascore` | Available Metacritic score | Missing values preserved |

## Derived columns
- `release_year`: year extracted from `release_date`.
- `owners_group`: five broader ownership groups; an `Unknown / missing` category is reserved for missing ownership values.
- `price_missing`: whether price is missing.
- `has_metascore`: whether a Metascore is present.
- `played_recently`: nullable flag for `average_playtime > 0`; missing playtime remains missing, not False.
