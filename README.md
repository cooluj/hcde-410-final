# hcde-410-final

HCDE 410 final project: can a listener's Spotify top-artist affinity surface the artists they actually attended live, and the Seattle shows they missed, better than a popularity-only ranking?

## Contents
- `A7.ipynb` — final report notebook with required sections, analysis code, findings, and discussion.
- `A5-plan.md` — project plan.
- `proposal.ipynb` — A4 preliminary proposal.
- `data/attended_artists.csv` — attended artists used as ground truth.
- `data/top_artists.csv` — aggregated Spotify top artists by term and rank.
- `data/seattle_opportunity.csv` — Seattle-area opportunity annotation for top-ranked artists.

## Data sources
- Personal Spotify top artists, aggregated by term/rank only. Raw listening history is not committed.
- Existing Spotify artists dataset from Kaggle (`nimishasen27/spotify-dataset`), used for popularity, followers, and genres. The large `artists.csv` file is gitignored; download it into `data/artists.csv` to reproduce the population benchmark.
- setlist.fm for Seattle-area show occurrence/opportunity annotation.

## How to run
1. Install Python packages: `pip install pandas numpy matplotlib`
2. Download the Kaggle Spotify dataset and place `artists.csv` in `data/`.
3. Open `A7.ipynb` and run all cells from the repo root.

## Notes
Ticketmaster candidate shows, ticket price, and venue distance were cut from the tested model after developer access was not activated; they are discussed as limitations/future work in the notebook.

## Key findings
- Affinity top 10 contains 4 attended artists; popularity top 10 contains 1.
- Personal vs. popular top 10 overlap is 1 artist.
- Wrapped opportunity-adjusted precision@5 is 2/2.
- Followed-artist rank surfaces Porch Light, Quarters, and Telescreens at #2-#4.
- Three of eight attended artists are missing from the existing Spotify artists dataset.
