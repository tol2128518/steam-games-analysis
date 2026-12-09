# Statistical Methods

- Counts and percentages are both reported; percentages support comparisons across unequal group sizes.
- Median is emphasized for skewed playtime distributions. Full-dataset medians and positive-playtime subset statistics are described separately.
- Grouped summaries compare owner categories using game counts, median price, Metascore availability, positive average-playtime coverage, and missing-price percentage.
- The scatter plot uses log scales and includes only positive, non-missing price and median-playtime values.
- Pearson correlation is calculated between `log10(price)` and `log10(median_playtime)` for plotted records only. It does not establish causation.
- The radar chart compares percentages on a common 0–100 scale. The recent-playtime percentage excludes missing average-playtime observations from its denominator.
- A bias table compares all cleaned records with the subset having a Metascore.
