# Capstone Project (1)


## Analysis Question

 Why do the entries and data shown has only a specific amount of games and why arent they in order?
 Why do the data shown a mess up in the years and also not in aplhabetical order?
 Why does the rows shown and the rows in the data are different or hidden?

 ## Ethical Question
 Is there personal information about real people in this data, or only games and companies?

 The data only covers Steam games released 2004–2018. Who or what is left out?

## Data Sources

* **Video Games (Steam), TidyTuesday 2019-07-30**: published by the TidyTuesday project
  (R for Data Science community); original data from Steam Spy, provided by Liza Wood.
  Accessed Date: December 2, 2026 at 3:50 pm
  https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-07-30

  Local file: `data/raw/video_games.csv`. License: CC0-1.0 (TidyTuesday repository license).

See `data/README.md` for the full data description and its limits.

## How to Run This Project

1. Clone or download this repository.
2. Install the packages: `pip install -r requirements.txt`
3. Open `notebooks/analysis.ipynb` in JupyterLab.
4. Choose **Kernel > Restart Kernel and Run All Cells**.

## Key Findings
* Missing Data: There are 3,095 missing prices in our data set, which represents approximately 11.6% of all entries. Since a missing price doesn't indicate that the game was given away for free, I'll allow these missing prices to remain missing instead of converting them to zero.

* I need to convert several columns in my dataset: For example, the release_date column is currently stored as a string (text) and will require conversion to a date format prior to analysis of trend data on a yearly basis. The owners column contains ranges of numbers rather than single numbers. Therefore, I plan on keeping this column as grouped owner range categories.

* There are 77 repeated game titles in the dataset; however, there are no exact duplicate rows. There is no unique identifier in the number column since multiple values are repeated.

* Bias or incomplete data set: Only 2,850 of 26,688 entry's Metascore is available, which means that 89.3% of the Metascore entries are missing. Therefore, any analysis performed using the Metascore data will not provide a true picture of the total data set, as it only represents a very limited number of games.

* Outliers: The columns for "playtime" have extremely high maximum values (average_playtime = 5,670; median_playtime = 3,293). This can potentially affect the summary statistics, so they need to be reviewed prior to making any conclusions.

## AI Use

Claude Opus 5.5 (Anthropic) helped draft the code cells in `notebooks/analysis.ipynb`.

I used Claude Opus 5.5 (Anthropic) as a co-student to suggest code for loading the ../data/raw/video_games.csv dataset file and any errors Claude Opus 5.5 also helped with any error in the codes, checking duplicates, summary statistics, and missing values, and helped convert my data file to a CSV. I tested each suggested cell myself, checked the results with RUN CHECK notes, fixed my own setup error by installing pandas, and wrote all MY NOTE lines and question answers on my own.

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
