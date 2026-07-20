# Formula 1 2024 Driver and Team Performance Analysis

## Business Question

Which drivers and teams performed best during the 2024 Formula 1 season, and how effectively did drivers convert their starting-grid positions into race results?

## Project Objective

The objective of this project is to analyze Formula 1 race results from the 2024 season, compare driver and team performance, and examine how starting-grid position affected final race position.

## Data Source

The dataset contains race results from the 2024 Formula 1 season and was obtained from the GitHub repository `toUpperCase78/formula1-datasets`. The analysis uses the file `Formula1_2024season_raceResults.csv`.

## Methodology

The dataset was analyzed using Python, pandas, and matplotlib. The process included checking missing values, duplicate rows, and data types, converting race positions into numeric form, calculating positions gained, and summarizing driver and team performance.

## Key Findings

- Max Verstappen scored the most driver points with 399.
- Max Verstappen recorded the most wins with 9.
- Max Verstappen achieved the most podiums with 14.
- McLaren Mercedes earned the highest team total with 609 points.
- Ferrari ranked second with 595 points.
- Starting-grid position and finishing position had a strong correlation of 0.78.
![Top 10 Drivers by Total Points](../visualizations/top_10_drivers_by_points.png)
![Team Points 2024](../visualizations/team_points_2024.png)
![Starting Grid vs Finish Position](../visualizations/starting_grid_vs_finish_position.png)


## Recommendations

- Teams should prioritize strong qualifying performance because starting position had a major influence on finishing position.
- Race strategy should focus on overtaking, consistency, and reliability because these factors can still improve results after qualifying.
- Teams with close point totals should study races where positions were gained or lost to identify opportunities for improvement.
