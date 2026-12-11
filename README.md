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

## Limitations and Bias

Each limitation below is connected to the evidence available in this notebook.

**Platform and Time Period**: This data set represents Steam games published between 2004-2018. The data does not include console games, mobile games, games on other PC storefronts, or any Steam game published after 2018.

**Estimated Ownership**: The owners field has a range of estimated owners instead of an exact number of owners. While these large ranges are good to compare against other developers, they do not allow us to provide an estimate of total owners nor do we have enough information to rank games on a per-game basis.

**Missing Metascores**: 23,838 out of 26,688 (89.3%) original records do not have Metascore. The reviewed sample consists of 2,850 original records (2,849 after removing the three untitled records). Bias table indicates that reviewed games differ significantly from the complete cleaned data set: the median release year was 2014 as opposed to 2017; median price was 14.99 as opposed to 5.99; and, 82.9% as opposed to 32.8% of the reviewed games had estimated owner count exceeding 20,000. Therefore, the Metascore average represents games that were scored, but does not represent all Steam games.

**Play time reference period**: The averages and medians for playtime represent the previous 14 days before the source data was obtained. A value of zero indicates that no playtime was recorded during that 14-day measurement period. It does not mean that the game has never been played during its existence. Missing playtime values are treated separately and are not automatically interpreted as zero.

**Missing Price**: We will assume that missing prices are not zero. There were 3,095 missing prices in our initial sample of data. It is possible that some missing prices were for free-to-play titles. Thus, the category of "missing price" may represent a number of factors contributing to the unavailability of price information.

**History of unevenness**: The number of game records by release year increases significantly, from 53 games released in 2004 to 8,845 games released in 2018. This uneven distribution means that later release years contribute substantially more records to the dataset and can heavily influence overall statistics. Therefore, comparisons across years should account for differences in the number of records available for each year.

**Duplicated Titles**: Repeated game titles do not automatically indicate duplicate records because different entries may represent separate records. Since the analysis did not identify any exact duplicate rows, repeated game titles were retained in the cleaned dataset. I chose to preserve them because removing records without clear, defensible criteria could result in deleting valid information.

**Limited player-level demographic data**: the provided dataset does not have sufficient individual player-level demographic data to compare results based upon factors such as age, sex, geography, etc.

**Association is not causation**: The differences among owner groups and the correlation between the price of a game and its amount of time played are examples of associations. These associations describe how two variables relate to each other, but they do not show why there are differences or that one variable causes changes in the other.

**Sampling and source limitations**: Owner counts and coverage are affected by Steam Spy's estimation process and its past data gathering practices. Therefore, the analysis of this data set is a presentation of what can be learned about the gaming industry from it, but not a total census of all gamers.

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
