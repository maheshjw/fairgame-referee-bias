# FairGame: Measuring referee decisions in European football

QST843 Team 1 project. We ask whether referee decisions in European football are fair, using
match data from 14 core leagues from the 2012/13 season on.

## What we looked at

**Stage 1**
- Do home teams get fewer cards than away teams (about 15% overall)?
- What happens to that gap in empty stadiums?
- Are big clubs punished less for the same foul?

**Stage 2 (machine learning), five questions**

| # | Question | Method |
|---|----------|--------|
| Q1 | How many cards should a match produce, and which factors matter most? | Gradient-boosted trees vs. Poisson and league-average baselines |
| Q2 | Which referees give more or fewer cards than expected, and which favour the home side? | Funnel plot with 95% control limits on Q1's predictions |
| Q3 | Do referees fall into distinct styles, and are styles concentrated in certain leagues? | k-means (k by silhouette score), Gaussian mixture check, stability checks |
| Q4 | Does a bigger or fuller crowd widen the home-away card gap? | Fill-rate bins and a regression with club fixed effects |
| Q5 | Did VAR change penalties, red cards, the home-away gap or the big-club advantage? | Staggered difference-in-differences (event study) |

## Team

| Name | Stage 2 part | Shared section |
|------|--------------|----------------|
| Devansh | Q1: expected cards model | Executive summary and conclusions |
| Daksh | Q2: which referees should be reviewed | Setup: imports and one-time table loading |
| Mahesh | Q3: referee styles (clustering) | Clean-up: outputs and leftover text |
| Khoi | Q4: crowd size vs refereeing | Chart check: titles, axis labels, legends |
| Burak | Q5: VAR before vs after | VAR dates table, references, AI disclosure, final run |

## Data

- Source: Transfermarkt data from [dcaribou/transfermarkt-datasets](https://github.com/dcaribou/transfermarkt-datasets) (CC0-1.0).
- Curated tables (`tm_matches`, `tm_team_matches`, feature tables such as `referee_profiles`) are stored in the team's cloud bucket, which is private. The data is not included in this repository.
- The COVID window (14 Mar 2020 to 30 Jun 2021) is excluded from the main samples and used only as a control group where a question needs one.

## Repository contents

- `Main-FairGame-Stage2.ipynb`: the main Stage 2 notebook (shared setup, Q1 to Q5, shared sections).
- Slides: *FairGame: Measuring referee decisions in European football*.

## How to run

1. Run the notebook on the team cluster, where PySpark and the bucket are available.
2. Run **Restart & Run All** from the top, so the shared setup cell loads every table once.
3. Python libraries used: pandas, NumPy, matplotlib, scikit-learn, SciPy, PySpark.

## AI use

Team members used Claude (Anthropic) as an assistant for code, understanding methods and drafting text.
Each owner's use is listed in the AI disclosure section of the main notebook.

## Notes

- Results describe patterns in the data. They do not prove referee bias.
- Cards and match results can affect each other, so goals and the final result are not used as model inputs.
