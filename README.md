# Scoop Center: Movie Recommendation Website

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square) ![BeautifulSoup](https://img.shields.io/badge/Web%20Scraping-BeautifulSoup-4B8BBE?style=flat-square) ![TMDB API](https://img.shields.io/badge/API-TMDB-01B4E4?style=flat-square)

> موقع ويب لاقتراح الأفلام يعتمد على تعلّم الآلة وجمع البيانات من الويب، ويحلّل آراء المشاهدين تلقائياً (إيجابي / سلبي).

A full-stack web application where the user searches for a movie and gets:

- **Full details:** overview, genres, rating, runtime, release date, status, top cast and their bios.
- **Recommended similar movies**, computed by a content-based recommender.
- **Real user reviews scraped from IMDb**, each classified as **Positive** or **Negative** by an NLP sentiment model.

## How it works

```text
User types a title ──► autocomplete (main_data.csv)
        │
        ▼
TMDB API ──► movie details, cast, posters
        │
        ├──► Content-based recommender
        │      features: genres + director + top 3 actors
        │      CountVectorizer ─► cosine similarity ─► top-N similar movies
        │
        └──► IMDb reviews (web scraping, BeautifulSoup)
               TF-IDF ─► Multinomial Naive Bayes ─► Positive / Negative
        │
        ▼
Flask renders the results page (AJAX + Jinja2)
```

| Component | Technique | Result |
|---|---|---|
| Recommender | Bag-of-words "soup" of metadata + cosine similarity | Top-N similar titles |
| Review sentiment | TF-IDF (English stop words removed) + Multinomial Naive Bayes | **97.5% test accuracy** |
| Data collection | Kaggle datasets + **Wikipedia scraping** for 2018–2020 releases, enriched through the TMDB API | ~6K movies in `main_data.csv` |

## Repository structure

```text
main.py                 # Flask app: routes, scraping, sentiment inference
main_data.csv           # processed movie dataset used by the recommender
nlp_model.pkl           # trained Naive Bayes sentiment model
tranform.pkl            # fitted TF-IDF vectorizer
static/  templates/     # front end (HTML, CSS, JavaScript, jQuery)
notebooks/
├── 01_data_preprocessing_kaggle.ipynb   # merge IMDB 5000 + The Movies Dataset
├── 02_scraping_2018_2019_movies.ipynb   # Wikipedia lists + TMDB enrichment
├── 03_scraping_2020_movies.ipynb
└── 04_review_sentiment_model.ipynb      # TF-IDF + Naive Bayes training
Procfile                # gunicorn entry point for deployment
```

## Run locally

1. Get a free API key from [TMDB](https://www.themoviedb.org/settings/api).
2. Put it in `static/recommend.js`, replacing `YOUR_TMDB_API_KEY`.
3. Install the requirements and start the app:
   ```bash
   pip install -r requirements.txt
   python main.py
   ```
4. Open <http://127.0.0.1:5000/>.

## Datasets

[IMDB 5000 Movie Dataset](https://www.kaggle.com/carolzhangdc/imdb-5000-movie-dataset) · [The Movies Dataset](https://www.kaggle.com/rounakbanik/the-movies-dataset) · Wikipedia lists of American films for [2018](https://en.wikipedia.org/wiki/List_of_American_films_of_2018), [2019](https://en.wikipedia.org/wiki/List_of_American_films_of_2019) and [2020](https://en.wikipedia.org/wiki/List_of_American_films_of_2020).

## Acknowledgements

This app builds on the open-source project [The-Movie-Cinema](https://github.com/kishan0725/The-Movie-Cinema) by Kishan Lal, which provides the original recommender, scraping and sentiment pipeline.
