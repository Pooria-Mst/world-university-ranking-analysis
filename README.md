# World University Ranking Analysis

Exploratory data analysis of a 2018–2019 world university ranking dataset: 1,000 universities in 61 countries, each with an overall score and seven sub-rankings.

## Data

`eighteen_nineteen_university_datasets.csv` has one row per university:

- World Rank, Institution, Location, National Rank, Score (69.8 to 100)
- Sub-rankings: Quality of Education, Alumni Employment, Quality of Faculty, Research Output, Quality Publications, Influence, Citations

## What the notebook does

1. **Cleaning.** Two column names contained hidden non-breaking spaces (`Quality\xa0of Education`, `Quality\xa0of Faculty`), so lookups by name failed. The notebook finds them with `repr()` and renames them.
2. **Handling non-numeric ranks.** Sub-rankings use `> 1000` for unranked and `-` for missing. `> 1000` becomes 1001; `-` becomes one more than the worst rank in that column, so the columns can be treated as numbers.
3. **Visual analysis.**
   - Quality of Faculty and Quality of Education against World Rank, coloured by score
   - Citations rank for US universities
   - Sunburst chart of the top 100 by country and score (Plotly)
   - Word cloud of countries in the top 100
   - Choropleth map of scores by country (Plotly)
   - Interactive map of all 1,000 universities, geocoded with geopy and drawn with Folium

## Findings

- The USA has 213 of the 1,000 universities and 51 of the top 100. The UK is next in the top 100 with 8.
- China is second overall with 108 universities, but only 2 in the top 100.
- Quality of Education and Quality of Faculty are missing for most universities (597 and 731 rows). They are mainly reported for top-ranked institutions, so they say little about the lower part of the list.

## Limitations

- Filling missing sub-ranks with "worst rank + 1" is a simple choice; it treats every missing value as the lowest rank.
- Geocoding uses the free Nominatim service, so some locations may be approximate, and the step takes about 10 minutes.
- This is descriptive analysis only; no model is trained.

## Tools

Python, pandas, Matplotlib, seaborn, Plotly, Folium, geopy, GeoPandas, WordCloud

## How to run

Open `world-university-ranking-analysis.ipynb` in Jupyter or on Kaggle. The notebook reads the CSV from a Kaggle input path; change the path in the `read_csv` cell if you run it locally.
