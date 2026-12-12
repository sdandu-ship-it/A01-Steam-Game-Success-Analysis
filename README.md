# The Anatomy of a Hit: Steam Game Success Analysis

BA777 Final Project · Group A01

## Contributors

- Sree Dandu (Project Manager)
- Rislyn Raja
- Bhavya Kandhari

## About the project

Steam gets more crowded every year: releases grew from 1,523 games in 2014 to 24,973 in 2025. This project looks at what successful Steam games have in common and turns it into practical guidance for small indie studios, who usually get one real shot at a launch.

Using SQL in Google BigQuery, we cleaned and joined a catalog of about 125,000 Steam games with a log of user purchases and playtime. We then compared release timing, price, genre, player mode and engagement.

## Key findings

- **The market is crowded.** Releases grew about 16x from 2014 to 2025. October is the busiest month and June the quietest.
- **Pricing matters.** Games priced $20–$39.99 combine the widest reach with strong reviews.
- **A sale is not the same as success.** Massively Multiplayer games are bought and never played far more often than Strategy games, while co-op games are the most likely to be played after purchase.
- **Players focus on a few favorites.** The median player spends most of their playtime on their top three games.

## Deliverables

- **Report:** A01-Steam-Game-Success-Analysis.ipynb (in this repository)
- **Dashboard 1, Making one shot count:** https://datastudio.google.com/reporting/a9722cb9-93d0-485b-bc05-ec9a32d1291e/page/wHOEG
- **Dashboard 2, After you launch:** https://datastudio.google.com/reporting/a9722cb9-93d0-485b-bc05-ec9a32d1291e/page/p_ws91hi6u9d
- **Front end:** https://a01-anatomy-of-steam-hit.vercel.app/

## Data sources

1. [Steam Games Dataset](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset/data) by Fronkon Games (Kaggle). Game metadata from the Steam Web API and SteamSpy, about 125,855 games.
2. [Steam Video Games](https://www.kaggle.com/datasets/tamber/steam-video-games) by Tamber (Kaggle). About 200,000 user purchase and playtime records.

## Tools

Google BigQuery (SQL), Google Colab, Looker Studio / Data Studio, Graphviz (ERD).
