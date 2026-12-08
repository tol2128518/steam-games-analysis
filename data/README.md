# Data

## video_games.csv

* **Location:** `data/raw/video_games.csv` (original file, never edited)
* **Source:** TidyTuesday, week of 2019-07-30
  https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-07-30
* **Original data:** Steam Spy, provided by Liza Wood
* **License:** CC0-1.0 (TidyTuesday repository license)
* **Accessed:** December 1,2026
* **Size:** 26,688 rows, 10 columns (from `df.shape` in `notebooks/analysis.ipynb`)

### Columns

| Column | Type in pandas |
|---|---|
| number | int64 |
| game | object (text) |
| release_date | object (text) |
| price | float64 |
| owners | object (text range) |
| developer | object (text) |
| publisher | object (text) |
| average_playtime | float64 |
| median_playtime | float64 |
| metascore | float64 |

### Missing values (from Section 5 of the notebook)

| Column | Missing | Percent |
|---|---|---|
| metascore | 23,838 | 89.3% |
| price | 3,095 | 11.6% |
| developer | 152 | 0.6% |
| publisher | 120 | 0.4% |
| median_playtime | 12 | 0.0% |
| average_playtime | 9 | 0.0% |
| game | 3 | 0.0% |

## Limits 

Metascore is missing for 23,838 of 26,688 games (89.3%). If you tried to say which games are "best reviewed," why couldn't you trust it?

Price is missing for 3,095 games (11.6%). You already decided not to turn those into $0. Why?

Owners only come as ranges, like 10,000,000 .. 20,000,000. What can't you know about a game's exact number of owners?

Most games show 0 playtime. Does that really mean nobody played them, or could the data just be missing?

## Ethics

5. Look at the columns (game, developer, publisher, price, owners…). Is there anything about a real person, like a player's name or email?

6. The data only covers Steam games from 2004–2018. What games or players are left out?
