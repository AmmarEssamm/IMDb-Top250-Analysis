# IMDb Top 250 Analysis

What do the 250 highest-rated films of all time have in common — and does quality actually sell? An EDA of IMDb's Top 250 with ratings, genres, directors, votes, and gross collections.

## Key findings (computed from `imdb_movies.csv`)

- **Quality barely predicts money:** rating–gross correlation is only **0.21** across the 214 films with gross data; the top earner (Avengers: Endgame, 858.37M) rates 8.4, while the highest-rated film (9.4) is not a box-office giant
- **Drama rules:** 183 of 250 films are Drama; Crime and Adventure follow at 55 each
- **Four directors own the list:** Scorsese, Kubrick, Kurosawa, and Nolan with 7 films each
- Ratings run 8.1–9.4 (avg 8.31); the 1990s–2010s supply the bulk of entries

## Data & tools

- **Data:** `imdb_movies.csv` — IMDb Top 250 (rank, title, year, genre, rating, director, cast, votes, metascore, gross)
- **Tools:** Python, pandas, NumPy, plotly

## How to run

```bash
pip install -r requirements.txt
jupyter notebook IMDb_Top250_EDA.ipynb
```
