# 🎬 CineVault: Movie Recommendation System

A content-based movie recommender built on MovieLens data. Pick a film you like and get a ranked list of films with similar genres, served through a Streamlit app.

## Features

- Search or choose from the movie catalogue
- Get 5 to 20 recommendations, each with its genres and a similarity score
- View dataset statistics in the sidebar
- Follow the work from data preparation to modelling in Jupyter notebooks

## How it works

1. Each movie's genres are turned into a vector with scikit-learn's `CountVectorizer`.
2. Cosine similarity is computed between every pair of movies.
3. The app returns the movies closest to your selection.

Movies with no listed genres are left out of the model.

## Dataset

| | |
|---|---|
| Ratings | 100,836 |
| Users | 610 |
| Movies in catalogue | 9,742 |
| Movies with at least one rating | 9,724 |
| Tag applications | 3,683 |
| Rating scale | 0.5 to 5.0 |

## What the data shows

- **Ratings lean positive:** the mean is 3.50 and 4.0 is the most common score.
- **Long tail:** 2,225 movies account for 80% of all ratings, and 3,446 movies have only one.
- **Sparse matrix:** about 98.3% of user-movie pairs have no rating.
- **Uneven activity:** the median user has about 70 ratings, while the most active has 2,698.

![Movie popularity and cumulative share of ratings](images/popularity_long_tail.png)

![Rating distribution, most-rated movies, genre combinations and ratings per user](images/rating_analysis.png)

## Project structure

```
movie_recommendation_system/
├── app.py                  # Streamlit app
├── requirements.txt
├── README.md
├── data/
│   └── raw/                # movies.csv, ratings.csv, tags.csv
├── images/                 # charts used in this README
└── notebooks/
    ├── data_preparation.ipynb
    ├── 01_data_preparation.ipynb
    ├── 02_exploratory_data_analysis.ipynb
    ├── 03_metadata_enrichment.ipynb
    └── 04_content_based_model.ipynb
```

## Getting started

```bash
git clone https://github.com/<your-username>/movie_recommendation_system.git
cd movie_recommendation_system
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

The app reads `movies.csv` and `ratings.csv` from `data/raw/`, so run it from the project root.

### Running the notebooks

- `data_preparation.ipynb` reads from `../data/raw/` and writes to `../data/processed/`.
- Notebooks `01` to `04` read the CSV files from their own folder, so copy the files from `data/raw/` into `notebooks/` before running them.

## Limitations

- Recommendations use genres only. Ratings and tags do not affect the results.
- Many movies share the same genres, so their similarity scores tie and the order among them says little about quality.

## Roadmap

- [ ] Add tags to the content features (the enriched text field is prepared in notebook `03`)
- [ ] Add collaborative filtering (SVD)
- [ ] Add a third approach and compare all three on held-out ratings

## Tech stack

Python, pandas, NumPy, scikit-learn, Streamlit, Matplotlib, Seaborn, Jupyter

## Acknowledgements

Data from [MovieLens](https://grouplens.org/datasets/movielens/), provided by GroupLens Research.

F. Maxwell Harper and Joseph A. Konstan. 2015. The MovieLens Datasets: History and Context. *ACM Transactions on Interactive Intelligent Systems* 5, 4, Article 19.
