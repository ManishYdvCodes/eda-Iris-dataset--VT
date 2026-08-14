# Exploratory Data Analysis (EDA) — Iris Dataset

## Description
This project performs exploratory data analysis on the classic **Iris dataset** to identify patterns, relationships, outliers, and trends across the flower measurements before drawing conclusions.

## Dataset
- **Source:** Iris Dataset (via `sklearn.datasets`), 150 samples, 3 species — *setosa*, *versicolor*, *virginica* (50 samples each, balanced)
- **Features:** `sepal_length_cm`, `sepal_width_cm`, `petal_length_cm`, `petal_width_cm`, `species`
- **File:** [`data/iris.csv`](data/iris.csv)

## Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn

## Approach & Key Steps
1. **Initial inspection** — checked shape, data types, and missing values with `.info()` / `.isnull().sum()`.
2. **Summary statistics** — used `.describe()` and grouped means per species to get a first sense of scale and spread.
3. **Correlation heatmap** — examined pairwise correlation between the 4 numeric features.
4. **Histograms** — plotted distributions of each feature, split by species, to check shape and separation.
5. **Boxplots** — checked for outliers in each feature, grouped by species.
6. **Pairplot** — visualized pairwise relationships between all features, colored by species.
7. **Violin plot** — compared all 4 feature distributions side-by-side across species in one chart.

Every chart is paired with a short written observation in the notebook explaining what it reveals and why it matters — the goal was to question the data at each step rather than just generate plots.

## Final Outcome — Top 3 Insights
1. **Petal measurements (not sepal measurements) drive species separation.** Petal length and petal width are almost perfectly correlated (r ≈ 0.96) and together nearly perfectly separate all three species.
2. **_Setosa_ is a clear outlier species**, forming a tight, isolated cluster across every visualization, while *versicolor* and *virginica* show some overlap — especially on sepal features.
3. **The dataset is clean and balanced** — no missing values, only a few mild (non-extreme) outliers in `sepal_width`, and equal representation across all 3 species — so it's ready for modeling with minimal preprocessing.

## Repository Structure
```
├── data/
│   └── iris.csv                  # dataset used for analysis
├── notebook/
│   └── EDA_Iris.ipynb            # full EDA notebook with code + outputs
├── screenshots/
│   ├── 01_correlation_heatmap.png
│   ├── 02_histograms.png
│   ├── 03_boxplots.png
│   ├── 04_pairplot.png
│   └── 05_violinplot.png
└── README.md
```

## How to Run
```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook notebook/EDA_Iris.ipynb
```
