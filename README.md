# IMDb movie analysis | 2010–2016

**Mohini Patil** · Python · pandas · Matplotlib · Jupyter

Do bigger budgets go with higher box-office grosses? Do critics and audiences agree on the same films? This exploratory analysis compares 100 highly rated films across 62 fields, including production budgets, genre tags, cast popularity, and voter demographics.

[View the notebook with results](movie_analysis.ipynb) · [Dataset](data/movies.csv) · [Data dictionary](data/data_dictionary.xlsx)

## Box office

Budget and reported gross had a Pearson correlation of **0.76**. Eleven movies grossed less than their production budgets. *Star Wars: The Force Awakens* had the largest spread, with gross exceeding budget by **$691.66 million**. This difference excludes marketing, distribution, and revenue sharing, so it cannot establish net profit.

![Budget versus gross for all 100 films](charts/box-office.png)

## Critics and audiences

Among the **95 films** with both scores, IMDb and Metacritic ratings had a weak correlation of **0.13**. After converting Metacritic to a ten-point scale, *Boyhood* showed the largest absolute gap at 10.0 versus 7.9 on IMDb.

![Eight largest differences between critic and audience scores](charts/ratings.png)

## Viewer demographics

Under-18 viewers gave higher average scores than viewers aged 45+ in every genre shown. The difference was 0.62 points for romance and 0.40 for animation. Each film carries equal weight regardless of vote count.

![Genre and age group heatmap with movie counts](charts/audiences.png)

## Method and limitations

- Checked title and year combinations for duplicates and excluded missing values only from analyses that needed those fields.
- Combined all three genre columns, counted each movie once per genre, and retained genres with at least ten films. A film can appear in multiple rows.
- Compared cast Facebook likes only for complete trios. Examined under-18 vote counts for R-rated titles separately from their ratings.
- The source is a historical movie assignment dataset. Selection for high ratings limits how far these results generalize. The analysis describes associations and does not predict future box-office performance.

## Run locally

From the project folder, use Python 3.11 or 3.12 and run the following commands.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab movie_analysis.ipynb
```

Choose **Run All Cells** to regenerate the figures in the charts folder. The original CSV and Excel dictionary are included under shorter filenames. The notebook reads only the CSV.
