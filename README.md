# 🎬 Netflix Movies & TV Shows Dashboard

A comprehensive exploratory data analysis (EDA) of the Netflix content library — covering content type distribution, top genres, release trends, and country-wise production, built with **Pandas**, **NumPy**, and **Matplotlib**.

---

## 📌 Objective

Analyze the Netflix Movies and TV Shows dataset to uncover insights such as:
- The split between Movies and TV Shows
- Top genres and top content-producing countries
- Trends in content additions over the years
- Average duration of Movies and average number of episodes for TV Shows

---

## 📂 Dataset

- **Name:** Netflix Movies and TV Shows
- **Source:** [Kaggle - shivamb/netflix-shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **File used:** `netflix_titles.csv`

> ⚠️ The dataset CSV is not tracked in this repository (see `.gitignore`) due to Kaggle's licensing terms. Download it from the link above and place it inside the `data/` folder before running the notebook.

---

## 🗂️ Repository Structure

```
netflix-dashboard/
│
├── notebooks/
│   └── Netflix_Dashboard.ipynb              # Main analysis notebook
│
├── outputs/
│   ├── 01_movies_vs_tvshows_pie.png
│   ├── 02_titles_added_per_year_bar.png
│   ├── 03_movies_vs_tvshows_stacked_bar.png
│   ├── 04_top_genres_horizontal_bar.png
│   └── 05_netflix_dashboard_report.png      # Combined multi-subplot PNG report
│
├── data/                                     # Not tracked — add netflix_titles.csv here
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🛠️ Tasks Performed

1. **Data Loading** — Loaded the Kaggle CSV into a Pandas DataFrame.
2. **Data Cleaning** — Handled null values, converted `date_added` to datetime, and extracted year/month.
3. **Value Counts** — Identified the top 10 genres (`listed_in`) and top 10 content-producing countries.
4. **NumPy Aggregation** — Computed average movie duration (minutes) and average TV show episode count using NumPy.
5. **Pie Chart** — `01_movies_vs_tvshows_pie.png` — Movies vs TV Shows split.
6. **Bar Chart** — `02_titles_added_per_year_bar.png` — number of titles added per year.
7. **Stacked Bar Chart** — `03_movies_vs_tvshows_stacked_bar.png` — Movies vs TV Shows added per year.
8. **Horizontal Bar Chart** — `04_top_genres_horizontal_bar.png` — top 10 genres by content count.
9. **Combined Subplot Report** — `05_netflix_dashboard_report.png` — 3+ visualizations merged into a single PNG report.

---

## 📊 Key Libraries Used

| Library | Purpose |
|---|---|
| **Pandas** | Data loading, cleaning, and aggregation |
| **NumPy** | Numerical computations (averages) |
| **Matplotlib** | Data visualization |
| **CSV (via Pandas)** | Reading the dataset file |

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/netflix-dashboard.git
   cd netflix-dashboard
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Download `netflix_titles.csv` from [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows) and place it in the `data/` folder.
4. Open and run the notebook:
   ```bash
   jupyter notebook notebooks/Netflix_Dashboard.ipynb
   ```

---

## 📈 Sample Insights

- Movies significantly outnumber TV Shows in the Netflix library.
- The United States, India, and the United Kingdom are among the top content-producing countries.
- Content additions peaked around 2018–2020 before tapering off.
- International Movies, Dramas, and Comedies rank among the most common genres.

---

## 📄 License

This project is for educational purposes. Dataset license belongs to the original Kaggle uploader ([shivamb](https://www.kaggle.com/shivamb)).
