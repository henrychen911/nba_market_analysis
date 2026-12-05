# The Evolution of NBA Three-Point Shooting and Salary Caps

ISA 401 Final Project · Fall 2026 · Section B · Group 8

## Submission

| Item | Link |
|---|---|
| Tableau Public dashboard | [The Evolution of NBA Three-Point Shooting and Salary Caps](https://public.tableau.com/app/profile/henry.chen3657/viz/NBA_Shooting_and_Salary_Caps/TheEvolutionofNBAThree-PointShootingandSalaryCaps_?publish=yes) |
| Recorded technical presentation (unlisted YouTube) | https://youtu.be/SBUlS6o80kc?si=LAucAoOAaKORELOl |
| This repository | [nba_market_analysis](https://github.com/henrychen911/nba_market_analysis) |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Griffin Rosbottom | Combined shooting, salary cap, and inflation data by NBA season and calculated year-over-year changes | https://griffros.github.io/portfolio/#nba-market-analysis |
| Henry Chen | Identified the project’s data sources, scraped NBA salary cap history, and built the Tableau Public dashboard |https://henrychen911.github.io/portfolio |
| Kyle Dodson | Built the R validation notebook and produced descriptive summaries and exploratory charts | https://kyled2023-ctrl.github.io/portfolio/#nba-shooting-and-salary-caps |

## The Question

Over the last 15 NBA regular seasons, were the larger increases in the inflation-adjusted salary cap associated with larger increases in three-point attempts and makes per game?

Adjusting the salary cap for inflation makes cap amounts comparable across seasons. Combining game box scores with salary cap history and consumer prices lets us compare how much the cap and three-point shooting changed from one season to the next.

## Data Sources

| Source | Acquisition method | One row represents |
|---|---|---|
| [ESPN NBA team box scores](https://hoopr.sportsdataverse.org/reference/load_nba_team_box.html) | Load ESPN-derived box scores in R with `hoopR` | One team in one game |
| [GM Demon Salary Cap History](https://gmdemon.com/salary-cap-history) | Scrape the historical table with `rvest` | One NBA season |
| [U.S. Bureau of Labor Statistics CPI-U, all items](https://data.bls.gov/timeseries/CUUR0000SA0) | Request series `CUUR0000SA0` from the BLS public API with `httr2` | One monthly CPI observation |

## Pipeline

| Step | File | What it does |
|---|---|---|
| Acquire | [01_acquire.Rmd](markdowns/01_acquire.Rmd) | Loads box scores, scrapes salary cap history, and requests monthly CPI. |
| Clean and transform | [02_clean.Rmd](markdowns/02_clean.Rmd) | Filters regular-season team games, removes duplicate team-game records, converts salary caps to dollars, and averages October–April CPI by season. |
| Merge | [03_merge.Rmd](markdowns/03_merge.Rmd) | Calculates season shooting averages, matches the three sources by season, and computes inflation-adjusted caps and year-over-year changes. |
| Validate and summarize | [04_validate.Rmd](markdowns/04_validate.Rmd) | Checks season coverage, plausible values, source matches, and formulas. Produces a validation table, descriptive statistics, and exploratory charts. |

Raw inputs are stored in `data/raw/`. Cleaned inputs and the merged CSV are stored in `data/processed/`.

## How to Reproduce

1. Clone this repository and open the project in RStudio.
2. Install the required packages with `install.packages(c("rmarkdown", "knitr", "tidyverse", "hoopR", "rvest", "httr2", "jsonlite"))`. The one-to-one joins require `dplyr` 1.1.1 or later.
3. Keep the `data/raw/` folder in place and knit the four notebooks in `markdowns/` in order from 01 through 04. Acquisition requires internet access and uses the public BLS API without a key.
4. To run the validation using the committed data, knit `04_validate.Rmd` directly. Tableau uses `data/processed/nba_season_shooting_cap.csv`.

## The Final Dataset

The [merged CSV](data/processed/nba_season_shooting_cap.csv) has 15 rows and 10 columns. Each row represents one NBA regular season, labeled by its ending year from 2012 through 2026.

| Column | Type | Description | Source |
|---|---|---|---|
| `season` | Integer | Season ending year used to match the data | All three sources |
| `attempts_per_game` | Numeric | Mean three-point attempts per team per game | ESPN box scores |
| `makes_per_game` | Numeric | Mean three-point makes per team per game | ESPN box scores |
| `salary_cap` | Numeric | Nominal salary cap per team in dollars | GM Demon |
| `avg_cpi` | Numeric | Average available monthly CPI from October through April | BLS |
| `months_available` | Integer | Number of months used in the season CPI average | BLS |
| `real_salary_cap` | Numeric | Salary cap expressed in 2025 dollars | Calculated from GM Demon and BLS |
| `cap_change_pct` | Numeric | Year-over-year percentage change in the inflation-adjusted cap | Calculated |
| `attempts_change_pct` | Numeric | Year-over-year percentage change in three-point attempts per team per game | Calculated |
| `makes_change_pct` | Numeric | Year-over-year percentage change in three-point makes per team per game | Calculated |

## Data Issues and How We Handled Them

- We filtered the box scores to eligible regular-season games, excluded three game IDs listed in the cleaning notebook, and kept one record per team and game.
- We converted salary cap labels to season ending years and caps from millions to dollars. We assigned October through December CPI observations to the season ending the following calendar year.
- October 2025 CPI is missing from the source extract. The season ending in 2026 uses the six available months, which the validation notebook flags.
- The three year-over-year fields are blank in 2012 because the dataset begins that season. The remaining 14 seasons have complete comparisons.

## Validation Table

The [validation notebook](markdowns/04_validate.Rmd) generates the rule counts and identifies affected seasons.

| Rule | Rows that break it | What we did |
|---|---:|---|
| All 15 expected seasons are present with one row per season | 0 | Checked season labels, coverage, and duplicates. |
| Shooting values are nonnegative and makes never exceed attempts | 0 | Checked both shooting measures by season. |
| Salary cap and CPI are positive | 0 | Checked both fields for every season. |
| Merged values match the cleaned shooting, salary cap, and CPI inputs | 0 | Compared values and CPI month counts by season. |
| Real caps and year-over-year changes match their formulas | 0 | Recalculated the measures and treated the 2012 blanks as expected. |
| CPI average uses seven months | 1 (2026) | Retained the season and flagged the shorter coverage. |

## Limitations

The analysis uses 14 year-over-year league-level comparisons. It describes associations, and establishing causation would require a different study design. League averages can hide differences in team spending and playing style. The 2026 inflation-adjusted cap also uses six CPI observations, compared with seven for the other seasons.
