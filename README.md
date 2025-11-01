# NBA Score Generator AI

A small research project that explores generating synthetic NBA game scores using statistics from real games.

This repository contains datasets and a Jupyter notebook used to analyze real NBA results and generate artificial (synthetic) game scores that mimic the distribution of real scores.

## What this project does

- Loads real NBA game data and per-player/per-team box score details.
- Computes summary statistics (mean, std) for home and away team scores.
- Generates a large synthetic dataset of home and away scores using Gaussian sampling.
- Compares real vs synthetic distributions visually and statistically (chi-square goodness-of-fit).
- Saves synthetic data to `synthetic_data.csv` for downstream experiments.

## Key files

- `BasketballScoreGenerator.ipynb` — Main notebook. Loads the CSV data, computes statistics, generates synthetic scores, plots distributions, and runs chi-square tests.
- `games.csv` — Aggregated per-game team-level statistics and results (used as the main real dataset in the notebook).
- `games_details.csv` — Play/box-score-level details (per-player box scores for games).
- `players.csv` — Player roster mapping across seasons (PLAYER_NAME, TEAM_ID, PLAYER_ID, SEASON).
- `teams.csv` — Team metadata (IDs, abbreviation, city, arena, etc.).
- `ranking.csv` — Team standings / ranking snapshots (contains TEAM_ID, SEASON_ID, STANDINGSDATE, W, L, W_PCT, HOME_RECORD, ROAD_RECORD, etc.).

## Notebook overview (what I found)

The notebook `BasketballScoreGenerator.ipynb` performs the following steps:

1. Imports: `pandas`, `numpy`, `matplotlib.pyplot`, and from `scipy.stats` functions such as `chisquare` and `ks_2samp`.
2. Loads `games.csv` into a DataFrame.
3. Runs basic cleaning (drops NA), converts date columns, and extracts columns of interest.
4. Computes mean and standard deviation for `home_score` and `away_score`.
5. Generates synthetic scores using a normal distribution with the computed mean and std, saves the synthetic dataset to `synthetic_data.csv`.
6. Plots histograms comparing real vs synthetic score distributions (home and away).
7. Performs chi-square tests to compare binned histograms between real and synthetic data and prints p-values.

Notes from the notebook:
- The notebook has some Windows-style absolute file paths (e.g., `C:/Users/Vidya/Desktop/games.csv`). You should update paths to point to the CSV files in this repository before running locally.
- The notebook sets `num_synthetic_games = 100000000` (100 million) — this is very large and may be impractical on most machines. Consider using a smaller number (e.g., 100k - 1M) while experimenting.

## Data schemas (headers I inspected)

- games.csv (example header columns found):
  - GAME_DATE_EST, GAME_ID, GAME_STATUS_TEXT, HOME_TEAM_ID, VISITOR_TEAM_ID, SEASON,
    TEAM_ID_home, PTS_home, FG_PCT_home, FT_PCT_home, FG3_PCT_home, AST_home, REB_home,
    TEAM_ID_away, PTS_away, FG_PCT_away, FT_PCT_away, FG3_PCT_away, AST_away, REB_away, HOME_TEAM_WINS

- games_details.csv (per-row header; I read a sample of the file):
  - GAME_ID, TEAM_ID, TEAM_ABBREVIATION, TEAM_CITY, PLAYER_ID, PLAYER_NAME, NICKNAME,
    START_POSITION, COMMENT, MIN, FGM, FGA, FG_PCT, FG3M, FG3A, FG3_PCT,
    FTM, FTA, FT_PCT, OREB, DREB, REB, AST, STL, BLK, TO, PF, PTS, PLUS_MINUS
  - (The file is large; I loaded a 60-line sample to confirm the schema and content.)

- players.csv (header):
  - PLAYER_NAME, TEAM_ID, PLAYER_ID, SEASON

- teams.csv (header):
  - LEAGUE_ID, TEAM_ID, MIN_YEAR, MAX_YEAR, ABBREVIATION, NICKNAME, YEARFOUNDED,
    CITY, ARENA, ARENACAPACITY, OWNER, GENERALMANAGER, HEADCOACH, DLEAGUEAFFILIATION

- ranking.csv (header / columns seen):
  - TEAM_ID, LEAGUE_ID, SEASON_ID, STANDINGSDATE, CONFERENCE, TEAM, G, W, L, W_PCT,
    HOME_RECORD, ROAD_RECORD, RETURNTOPLAY

## How to run the notebook locally

1. Create (optional but recommended) a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate  # macOS / Linux (zsh)
python -m pip install --upgrade pip
pip install pandas numpy matplotlib scipy jupyter
```

2. Open the notebook in Jupyter or VS Code and update file paths in the notebook to point to the CSV files included in this repository (relative paths are easiest):

- Replace any `C:/Users/Vidya/.../games.csv` occurrences with `games.csv` or the relative path in this repo.

3. Run the cells. When generating synthetic data, start with a small sample (e.g., `num_synthetic_games = 100000`) to validate and profile performance, then scale up if needed.

## Quick tips & recommendations

- Path portability: change absolute Windows paths in the notebook to relative paths (e.g., `pd.read_csv('games.csv')`) so the notebook runs on macOS and Linux without editing.
- Synthetic sample size: the notebook uses 100 million by default — this will likely exhaust memory on a typical laptop. Try 100k–1M first.
- For plotting, consider saving figures to files (e.g., `plt.savefig(...)`) if running headless or when generating many plots.
- Use chunked reads or selective columns when working with `games_details.csv` because it is large. Example for a quick preview: `head -n 100 games_details.csv`.

## Small reproducible checks you can run now

- Preview the first 10 rows of `games.csv` in Python:

```python
import pandas as pd
df = pd.read_csv('games.csv')
print(df.head(10))
```

- Preview `games_details.csv` header without loading whole file (macOS / Linux):

```bash
head -n 5 "games_details.csv"
```

## Next steps (optional)

- Add a small driver script (e.g., `run_generator.py`) that standardizes file paths, exposes parameters (synthetic size, random seed), and performs the whole pipeline non-interactively.
- Add tests that validate the generated synthetic distribution properties (means/variances) against the real data.
- Add a smaller sample synthetic dataset committed to repo for demos (e.g., `synthetic_sample.csv`) to avoid long generation times for others.

## Contact / Author

If you want, I can now:
- Tidy and tailor this README further (tone, length, or add badges).
- Produce a compact `run_generator.py` runner that keeps the same notebook logic but makes paths and parameters configurable.

---

README generated by an automated scan of the repository. I did not modify any existing files.
