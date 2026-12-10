# Steam Games Analysis (2004–2018)

CIS215 Foundations of Data Analytics, Final Capstone (Skills Lab 12A), Phoenix College.

## Project overview

This project analyzes the TidyTuesday Steam video-games dataset (week of July 30, 2019), originally
collected by Steam Spy. It covers 26,688 Steam games released from 2004 through 2018. The notebook
inspects the structure and quality of the data, cleans a separate copy, and tests whether review
(Metascore) and recent-playtime data are more complete for games with more estimated owners.

## Analysis question

**How are Steam games from 2004–2018 distributed across estimated ownership groups, and how does the
availability of Metascores, recent playtime, and price information differ across those groups?**

Starting research questions:
1. Why does the dataset contain a specific number of game records?
2. Why are records not displayed alphabetically or by release date?

## Ethical questions

* Is there personal information about real people in this data, or only games and companies?
* The data only covers Steam games released 2004–2018. Who or what is left out?

Answered in [`data/README.md`](data/README.md#ethics) and in the notebook's
**Limitations and Bias Considerations** and **Questions & Analysis** cells.

## Key findings

* **`number` is not an ID.** It restarts at 1 in every release year with no gaps, which is why the
  row order and `number` do not match.
* **Most games have very few owners.** 67.2% of cleaned games (17,921) are in the 0–20,000 range;
  1.1% (298) have 2 million or more.
* **Review data favors popular games.** 65.4% of 2M+ owner games have a Metascore, compared with
  2.7% of games under 20,000 owners. Overall, 89.3% of original records have no Metascore.
* **Playtime is mostly zero because it covers only two weeks.** 96.5% of original records show 0
  average playtime; only 710 cleaned games (2.7%) have both a price and a median playtime above 0.
* **A missing price is not $0.** No game has a price of exactly 0, and well-known free-to-play games
  have a missing price, so missing prices were kept missing.

## Charts

![Pie chart of games by owner group](output/figures/chart1_pie_owner_groups.png)

![Scatter chart of price vs. recent median playtime on log scales](output/figures/chart2_scatter_price_playtime_log.png)

![Spider chart of data coverage by owner group](output/figures/chart3_spider_coverage_by_owner_group.png)

## Data source

* **Video Games (Steam), TidyTuesday 2019-07-30**, R for Data Science community;
  original data from Steam Spy, provided by Liza Wood. Accessed December 2, 2026.
  https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-07-30
* License: CC0-1.0 (TidyTuesday repository license).
* The raw file is included at `data/raw/video_games.csv` (about 2.7 MB) and is never edited.
  Column meanings, limits and ethics: [`data/README.md`](data/README.md).

## How to run

1. `git clone https://github.com/tol2128518/steam-games-analysis.git`
2. `cd steam-games-analysis`
3. `python -m pip install -r requirements.txt`
4. `jupyter lab`, then open `notebooks/analysis.ipynb` **from inside the repository**.
5. **Kernel → Restart Kernel and Run All Cells.** Section 13 should print
   "All three required chart files are present."

All paths are relative to `notebooks/` (`../data/raw/`, `../output/figures/`).

**Tested with:** Python 3.10, pandas 2.3.3, NumPy 2.2.6, Matplotlib 3.10.9 on Windows.

## Limitations

* Owners are estimated ranges from Steam Spy, not exact counts.
* Playtime covers only the two weeks before collection.
* About 1 in 10 games has a Metascore, mostly older, pricier and more widely owned ones.
* Missing price mixes free-to-play games with unrecorded prices.
* Only Steam, only 2004–2018, and no player demographics.
* Group differences and correlations are descriptive, not proof of cause and effect.

Full list: [`docs/limitations_and_bias.md`](docs/limitations_and_bias.md).

## Future work

* Repeat the comparison within single release years so newer, unreviewed games do not drive the totals.
* Add a bar chart of the same coverage percents for exact comparisons.
* Compare with a later Steam dataset collected after the April 2018 privacy change.

## Documentation

| File | Contents |
|---|---|
| `notebooks/analysis.ipynb` | Full analysis; every code cell has SOURCE / WHAT / WHY / CHECK lines |
| `data/README.md` | Source, columns, missing values, limits, ethics |
| `docs/data_dictionary.md` | Original and derived columns |
| `docs/cleaning_audit.md` | Cleaning decision for every column |
| `docs/statistical_methods.md` | Methods behind each summary and chart |
| `docs/limitations_and_bias.md` | Limitations and bias considerations |

## AI use

Claude Opus 5.5 (Anthropic) drafted the code cells in `notebooks/analysis.ipynb`. Every code cell
names the tool on its `SOURCE` line, and every printed output starts with a `SOURCE:` label. I wrote My own notes and my 
analysis documentation on my thinking, on my purpose, why and how i did it, my error/mistakes, and my input and output that im
discovering and saying what it shows and why that.

## Project structure

```
steam-games-analysis/
├── data/
│   ├── raw/video_games.csv     # original data, never edited
│   └── README.md               # source, columns, limits, ethics
├── docs/                       # data dictionary, cleaning audit, methods, limitations
├── notebooks/analysis.ipynb    # the full analysis
├── output/figures/             # the three saved charts
├── .gitignore
├── requirements.txt
└── README.md
```

## Author

Tola Duressa, December 2026.
