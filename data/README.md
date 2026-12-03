# Data

## video_games.csv

* **Location:** `data/raw/video_games.csv` (original file, never edited)
* **Source:** TidyTuesday, week of 2019-07-30
  https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-07-30
* **Original data:** Steam Spy, provided by Liza Wood
* **License:** CC0-1.0 (TidyTuesday repository license)
* **Accessed:** <!-- FILL IN: the date you downloaded it -->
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

<!-- WRITE THIS YOURSELF: the limits you found (missing metascore and price,
playtime zeros, owners stored as ranges, repeated titles, etc.). -->
