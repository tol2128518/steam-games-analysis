# Data

## video_games.csv

* **Location:** `data/raw/video_games.csv` (original file, never edited; all cleaning happens in the notebook)
* **Source:** TidyTuesday, week of 2019-07-30
  https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-07-30
* **Original data:** Steam Spy (steamspy.com), provided by Liza Wood
* **License:** CC0-1.0 (TidyTuesday repository license)
* **Accessed:** December 2, 2026
* **Size:** 26,688 rows, 10 columns, about 2.7 MB (under the 10 MB limit, so it is committed)
* **Years covered:** games released 2004–2018

### Columns

| Column | Type in pandas | Meaning (TidyTuesday data dictionary) |
|---|---|---|
| number | int64 | Game number. Restarts at 1 in every release year (tested in notebook Section 2) |
| game | text | Game title |
| release_date | text | Release date (converted to a date in Section 8) |
| price | float64 | US dollars and cents |
| owners | text range | Estimated number of people owning the game, e.g. `20,000 .. 50,000` |
| developer | text | Group that developed the game |
| publisher | text | Group that published the game |
| average_playtime | float64 | Average playtime in minutes, **last two weeks only** |
| median_playtime | float64 | Median playtime in minutes, **last two weeks only** |
| metascore | float64 | Metacritic score (20–98 in this file) |

### Missing values (notebook Section 5)

| Column | Missing | Percent |
|---|---|---|
| metascore | 23,838 | 89.3% |
| price | 3,095 | 11.6% |
| developer | 152 | 0.6% |
| publisher | 120 | 0.4% |
| median_playtime | 12 | 0.0% |
| average_playtime | 9 | 0.0% |
| game | 3 | 0.0% |

### Hidden formatting

The `owners` values use non-breaking spaces (`\xa0`) around the `..`. The notebook's
`clean_games()` function replaces them so the ranges sort in order.

## Limits

* **Metascore:** only 2,850 of 26,688 games have one. Reviewed games are older, pricier and
  more widely owned than the full file (notebook Section 12), so a Metascore average describes
  reviewed games, not Steam as a whole.
* **Price:** no game has a price of exactly 0, and well-known free-to-play games
  (Team Fortress 2, Dota 2, Counter-Strike: Global Offensive, Warframe, Path of Exile)
  have a missing price (notebook Section 8). A missing price can mean "free" or "not recorded."
* **Owners:** only ranges are given, so the exact number of owners of any game is unknown.
* **Playtime:** covers only the two weeks before the data was collected, so 0 does not mean
  a game was never played. 96.5% of games show 0 average playtime (notebook Section 4).

## Ethics

* **Personal information:** there are no player names, emails or account IDs. Every row is a
  game. However, some `developer` values are the names of individual solo developers, so a few
  real people are named as game creators. The analysis reports them only in group totals.
* **Consent:** Steam Spy estimated owners from public Steam profiles. Players did not opt in to
  this analysis individually; their game libraries were visible because public was Steam's
  default setting. Steam made libraries private by default in April 2018.
* **Who is missing:** games outside Steam (consoles, other PC stores), games released before
  2004 or after 2018, players with private profiles, and any player details such as age, gender
  or country. Low-sales games have the least accurate owner estimates.
