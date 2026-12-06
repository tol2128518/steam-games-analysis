# Capstone Project (1)

<!-- WRITE THIS YOURSELF: one paragraph on what this project analyzes, for whom,
and why it matters. Write it for a reader who has never seen the data. -->

## Analysis Question

< Why does it not show all the games in the data table and why does the numbers skip from 0 to 56(for example) immediately?

## Data Sources

* **Video Games (Steam), TidyTuesday 2019-07-30**: published by the TidyTuesday project
  (R for Data Science community); original data from Steam Spy, provided by Liza Wood.
  Accessed <!-- FILL IN: the date you downloaded it -->.
  https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-07-30
  Local file: `data/raw/video_games.csv`. License: CC0-1.0 (TidyTuesday repository license).

See `data/README.md` for the full data description and its limits.

## How to Run This Project

1. Clone or download this repository.
2. Install the packages: `pip install -r requirements.txt`
3. Open `notebooks/analysis.ipynb` in JupyterLab.
4. Choose **Kernel > Restart Kernel and Run All Cells**.

## Key Findings

<!-- WRITE THIS YOURSELF: each finding needs a number from your notebook output. -->
* [Finding 1, with a number in it.]
* [Finding 2, with a number in it.]
* [Finding 3, with a number in it.]

## Limitations and Future Work

<!-- WRITE THIS YOURSELF -->
* [The most important limit of this data or analysis.]
* [What you would do next with more time or more data.]

## AI Use

Claude Opus 5.5 (Anthropic) helped draft the code cells in `notebooks/analysis.ipynb`.
Each code cell has a comment naming what it suggested, and every printed output is
labeled with a `SOURCE:` line.

<!-- WRITE THIS YOURSELF: how you used it and what you checked or changed. -->

## Project Structure

```
portfolio-project/
├── data/
│   ├── raw/              # Original data, never edited
│   │   └── video_games.csv
│   └── README.md         # Data sources and limits
├── notebooks/
│   └── analysis.ipynb    # The full analysis
├── output/
│   └── figures/          # Saved charts
├── requirements.txt
└── README.md
```

## Author

Tola Duressa, December 2026. Built for CIS215 Foundations of Data
Analytics at Phoenix College.
