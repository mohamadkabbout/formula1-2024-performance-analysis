# Formula 1 2024 Driver and Team Performance Analysis

## Project Overview

This project analyzes race-result data from the 2024 Formula 1 season using Python, pandas, and matplotlib.

The analysis compares driver and team performance, calculates wins and podium finishes, measures positions gained during races, and examines the relationship between starting-grid position and final race position.

## Business Question

Which drivers and teams performed best during the 2024 Formula 1 season, and how effectively did drivers convert their starting-grid positions into race results?

## Project Objectives

The main objectives of this project are to:

- Identify the highest-scoring drivers.
- Identify the highest-scoring teams.
- Calculate race wins and podium finishes.
- Measure how many positions drivers gained or lost.
- Analyze the relationship between starting-grid position and finishing position.
- Create clear visualizations that communicate the main findings.

## Dataset

The dataset contains race results from the 2024 Formula 1 season.

The analysis uses the following file:

`Formula1_2024season_raceResults.csv`

The dataset was obtained from the GitHub repository:

`toUpperCase78/formula1-datasets`

The dataset contains:

- 479 race-result records
- 24 races
- 24 drivers
- 10 teams
- 11 original columns

Important columns include:

- Track
- Driver
- Team
- Starting Grid
- Position
- Laps
- Points
- Fastest Lap Time

## Tools and Technologies

The following tools were used:

- Python
- pandas
- matplotlib
- Jupyter Notebook
- Visual Studio Code
- Markdown

## Data Cleaning

The dataset was checked for:

- Missing values
- Duplicate rows
- Incorrect data types
- Non-numeric finishing positions

No duplicated rows were found.

The `Fastest Lap Time` column contained 16 missing values.

The `Position` column included the values:

- `NC`: Not Classified
- `DQ`: Disqualified

A new numeric column called `Finish Position` was created. Values such as `NC` and `DQ` were converted into missing numeric values.

A new feature called `Positions Gained` was also calculated:

`Positions Gained = Starting Grid - Finish Position`

A positive value means the driver gained positions.

A negative value means the driver lost positions.

A value of zero means the driver finished in the same position where they started.

## Analysis Performed

The project included the following analyses:

- Total points by driver
- Total points by team
- Race wins by driver
- Podium finishes by driver
- Average positions gained
- Classified races per driver
- Correlation between starting-grid position and finishing position

Drivers with at least 15 classified races were used when comparing average positions gained. This prevented drivers with only a few races from appearing unfairly strong.

## Key Findings

### Driver Performance

Max Verstappen scored the most driver points with:

**399 points**

The highest-scoring drivers were:

1. Max Verstappen — 399 points
2. Lando Norris — 344 points
3. Charles Leclerc — 327 points
4. Oscar Piastri — 265 points
5. Carlos Sainz — 262 points

### Race Wins

Max Verstappen recorded the most victories:

**9 wins**

Other leading drivers included:

- Lando Norris — 4 wins
- Charles Leclerc — 3 wins
- Carlos Sainz — 2 wins
- George Russell — 2 wins
- Lewis Hamilton — 2 wins
- Oscar Piastri — 2 wins

### Podium Finishes

Max Verstappen also recorded the most podium finishes:

**14 podiums**

Charles Leclerc and Lando Norris each recorded 13 podium finishes.

### Team Performance

McLaren Mercedes earned the highest team total:

**609 points**

The leading teams were:

1. McLaren Mercedes — 609 points
2. Ferrari — 595 points
3. Red Bull Racing Honda RBPT — 537 points
4. Mercedes — 433 points

### Positions Gained

Among drivers with at least 15 classified races, Lewis Hamilton gained the most positions on average:

**2.5 positions per classified race**

### Starting Grid and Finishing Position

The correlation between starting-grid position and finishing position was:

**0.78**

This indicates a strong relationship between qualifying position and race result.

Drivers who started near the front generally finished near the front. However, overtaking, strategy, reliability, weather, and race incidents could still change the final result.

## Visualizations

### Top 10 Drivers by Total Points

![Top 10 Drivers by Total Points](visualizations/top_10_drivers_by_points.png)

### Team Points

![Team Points 2024](visualizations/team_points_2024.png)

### Starting Grid vs Finish Position

![Starting Grid vs Finish Position](visualizations/starting_grid_vs_finish_position.png)

## Verification Checks

The main calculations were verified using the following checks:

- Total driver points: 2,443
- Total team points: 2,443
- Number of races: 24
- Total recorded race wins: 24
- Number of duplicated rows: 0

The matching totals confirm that the main aggregation calculations are consistent.

## Recommendations

- Teams should prioritize qualifying performance because starting position strongly influenced finishing position.
- Teams should continue improving race strategy, overtaking, pit-stop execution, and reliability.
- Teams with similar championship points should study races where positions were gained or lost.
- Driver performance should not be evaluated using points alone; wins, podiums, consistency, and positions gained should also be considered.
- Comparisons based on averages should include a minimum number of races to avoid misleading conclusions.

## Project Structure

```text
Formula1_2024_Portfolio/
│
├── data/
│   └── Formula1_2024season_raceResults.csv
│
├── documentation/
│   ├── project_snapshot.md
│   ├── executive_summary.md
│   ├── linkedin_case_study.md
│   └── prompts_and_notes.md
│
├── visualizations/
│   ├── top_10_drivers_by_points.png
│   ├── team_points_2024.png
│   └── starting_grid_vs_finish_position.png
│
├── Formula1_2024_Analysis.ipynb
└── README.md