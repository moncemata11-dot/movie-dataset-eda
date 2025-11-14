# 🎬 Movie Dataset — Exploratory Data Analysis (EDA)

This project explores patterns in movie performance using a sampled subset of the dataset (up to 300 rows) to keep the repository lightweight while preserving analysis value.

## Detected columns in sample

```
['Title', 'US Gross', 'Worldwide Gross', 'US DVD Sales', 'Production Budget', 'Release Date', 'MPAA Rating', 'Running Time (min)', 'Distributor', 'Source', 'Major Genre', 'Creative Type', 'Director', 'Rotten Tomatoes Rating', 'IMDB Rating', 'IMDB Votes']
```

## Visuals included

![sample_genre_revenue.png](visuals/sample_genre_revenue.png)

![sample_movies_per_genre.png](visuals/sample_movies_per_genre.png)

![sample_ratings_by_genre.png](visuals/sample_ratings_by_genre.png)

![sample_rating_vs_revenue.png](visuals/sample_rating_vs_revenue.png)

## Project structure

```
movie-dataset-eda/
├── data/
│   └── sample_movies.csv
├── visuals/
│   └── (generated PNGs)
├── notebooks/
│   └── movie_eda.ipynb
└── README.md
```

## Research questions
1. Which genres earn the most revenue?
2. Which genres are most frequently produced?
3. How do IMDb ratings vary across genres?
4. Is there a relationship between ratings and box office revenue?

## Tools
- Python (pandas, matplotlib)
- Tableau (original analysis)

## Contributor
Moncerrat Mata
