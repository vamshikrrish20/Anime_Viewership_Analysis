# Anime Viewership Analysis

**Exploring anime engagement, audience ratings, and content recommendations with Python.**

**Completed academic project** · CS 667: Practical Data Science · MS in Data Science, Pace University · April 2024

[Explore the analysis notebook](notebooks/Anime_Viewership_Analysis.ipynb) · [View the final presentation (PDF)](docs/VamshiKrishnaBangaru_CS%20667_Practical_Data_Science_Project_Final_Presentation.pdf) · [Project data](data/)

<div align="center">

| **17,562** | **546,123** | **200,431** |
| :---: | :---: | :---: |
| Anime titles in the catalog | Sampled user–anime interactions | Distinct user IDs in the sample |

</div>

## Project overview

The growing number of anime titles can make it difficult for viewers to decide what to watch. This project investigates how historical audience engagement and catalog information can be used to understand popularity, estimate average ratings, and recommend similar titles.

It was developed as a graduate-level practical data science project, connecting exploratory analysis, supervised machine learning, recommendation techniques, and the communication of findings.

### Research questions

- Which genres, formats, and titles attract the most engagement in the historical dataset?
- How are membership, viewing activity, and completion associated with average ratings?
- How well can a regression model estimate existing titles' average scores?
- Can similar anime be surfaced from catalog features and a user's highly rated titles?

## Data

The project uses the [MyAnimeList Database 2020](https://github.com/Hernan4444/MyAnimeList-Database) by Hernán Valdivieso, also published as the [Anime Recommendation Database 2020 on Kaggle](https://www.kaggle.com/datasets/hernan4444/anime-recommendation-database-2020). The source contains approximately 109 million user–anime interactions; a much smaller sample was used for this coursework to limit computational requirements.

| File | Recorded size | Purpose |
| :--- | ---: | :--- |
| [anime.csv](data/anime.csv) | 17,562 × 35 | Title metadata, genres, ratings, membership, and aggregate engagement |
| [user_list.csv](data/user_list.csv) | 546,123 × 6 | Sampled viewing records, including numeric user IDs, scores, status, and episodes watched |
| [watching_status.csv](data/watching_status.csv) | 5 × 2 | Lookup for viewing statuses |

The original dataset describes user IDs as randomly generated, non-identifying IDs. The sample contains 13,132 distinct anime IDs and 200,431 distinct user IDs. The 17,562-title count refers to the full catalog, not the sampled user interactions.

The dataset is a historical snapshot, not a current anime ranking or streaming audience census. The source includes metadata for mature-rated titles.

## Analytical workflow

| Stage | Approach |
| :--- | :--- |
| **Data preparation** | Load the three datasets, examine their structure, normalize fields, encode genre labels, and map viewing-status codes to descriptions. |
| **Exploratory analysis** | Compare formats, genres, membership, scores, viewing statuses, completions, and episode counts. |
| **Rating estimation** | Train an XGBoost regressor on genre and aggregate engagement features using an 80/20 random train/test split (seed 42). |
| **Recommendation** | Use cosine similarity on eight title-level features to return similar anime, either by title or from a user's highly rated titles. |
| **Communication** | Present methods, results, interpretations, and recommendations in the original final presentation. |

## Findings and model results

### 1. Catalog engagement

In the saved notebook output, Comedy and Action are the leading genres by aggregated membership. Death Note has the highest title-level membership count (2,589,552), while Fullmetal Alchemist: Brotherhood has the highest average score (9.19).

<div align="center">
  <img src="docs/figures/title-membership.png" alt="Original horizontal bar chart showing ten anime titles ranked by membership" width="760" />
</div>

*Original notebook visualization. Although its title says “Most Watched,” the measured field is membership, not actual viewing or unique audience size. Membership can overlap across titles and genres.*

### 2. Average-score estimation with XGBoost

The model used eight features: encoded genre, members, watching, completed, favorites, on-hold, dropped, and plan-to-watch. The target was the catalog's average rating. The test set contained 3,513 titles.

| Metric | Training | Test |
| :--- | ---: | ---: |
| RMSE (rating points) | 0.628 | **0.694** |
| R² | 0.958 | **0.948** |

<div align="center">
  <img src="docs/figures/actual-vs-predicted.png" alt="Original scatter plot of actual versus predicted anime scores with a diagonal reference line" width="620" />
</div>

*Results are from the original saved notebook execution, not a new validation run. The high R² measures fit on held-out records from this snapshot; it does not establish forecasting performance on unreleased titles.*

The model assigned the largest feature importance to completion counts, followed by membership. This describes model behavior, not a causal effect of completion or membership on audience ratings.

<div align="center">
  <img src="docs/figures/feature-importance.png" alt="Original feature importance bar chart with completion and membership as the leading features" width="680" />
</div>

### 3. Content-based recommendations

The notebook builds a cosine-similarity matrix using encoded genres and engagement attributes. Its two recommendation examples demonstrate:

- **Title-based discovery:** provide an anime title to retrieve ten similar catalog entries.
- **User-based discovery:** average similarity scores for titles a sampled user rated at least 8/10, then return ten recommendations, excluding the high-rated seed titles.

For example, the saved recommendation for *Dragon Ball* includes *Dragon Ball Kai*, *Sword Art Online II*, *Nanatsu no Taizai*, and *Death Note*. These are illustrative outputs, not independently validated recommendations.

## Technology stack

**Python · Jupyter Notebook / Google Colab · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · XGBoost**

Methods: exploratory data analysis, data cleaning, categorical encoding, regression, train/test evaluation, feature importance, and content-based similarity.

## Repository guide

```text
Anime_Viewership_Analysis/
├── data/         # Historical catalog, sampled viewing records, status lookup
├── notebooks/    # Original analysis and sampling notebooks
├── docs/         # Original final presentation and extracted notebook figures
└── README.md     # Portfolio overview and interpretation notes
```

| Artifact | Description |
| :--- | :--- |
| [Main analysis notebook](notebooks/Anime_Viewership_Analysis.ipynb) | Original analysis, visualizations, XGBoost model, and recommendation examples |
| [Sampling notebook](notebooks/animelist_to__userlist.ipynb) | Original draft of the sampling workflow |
| [Final project presentation](docs/VamshiKrishnaBangaru_CS%20667_Practical_Data_Science_Project_Final_Presentation.pdf) | Original 36-slide academic presentation, dated April 16, 2024 |

### How to explore the work

The main notebook includes saved charts, tables, and outputs and can be reviewed without running any code. Open it directly on GitHub or in Jupyter/Colab. For a local rerun, the libraries listed above are needed (Graphviz may also be required for the tree plot); the original hard-coded Google Drive paths must be adapted to the files in `data/`. Package versions were not pinned, and the original full `animelist.csv` is not included.

## Retrospective and limitations

This repository preserves the original academic submission. The following notes put the results into context without modifying the code or rewriting history:

- **Sampling:** the presentation describes an approximately 0.5% random sample, consistent with the saved subset. The draft sampling notebook instead multiplies by 0.5 and references an undefined variable when exporting; it is retained as-is and should not be treated as a reproducible pipeline.
- **Target definition:** unknown anime average scores were filled with zero. This can bias model metrics; zero in the user-rating data indicates unrated entries, not a negative rating. Status code 0 also has no matching lookup label.
- **Forecasting:** the model uses engagement measures available after publication, so it estimates historical scores rather than proving pre-release predictions. A temporal holdout and features available before release would be needed to test that use case.
- **Recommendations:** unscaled engagement counts and an ordinal genre code may influence similarity disproportionately. Recommendation quality was demonstrated through examples rather than evaluated on a separate held-out ranking dataset.
- **Scope:** platform membership is not equivalent to actual viewing, and the sample is not established as representative of the worldwide anime audience.

## Author

**Vamshi Krishna Bangaru** · MS in Data Science, Pace University

Completed as the final project for CS 667: Practical Data Science in April 2024. Preserved as a historical portfolio project; the original notebooks, datasets, and presentation are unchanged. The README and figure previews were added for accessibility and clearer interpretation.

[Portfolio](https://vamshikrishnabangaru.com/) · [GitHub profile](https://github.com/vamshikrrish20)
