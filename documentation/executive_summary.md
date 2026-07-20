# Executive Summary

This project analyzed 479 race-result records from the 2024 Formula 1 season to identify the strongest drivers and teams and to examine how starting-grid position influenced final race results. The dataset included information about drivers, teams, starting positions, finishing positions, laps completed, points, and fastest laps.

The analysis was completed using Python and pandas. The data was checked for missing values and duplicate rows. No duplicate records were found. The finishing-position column included non-numeric values such as NC and DQ, so a separate numeric column was created for classified finishes. A new feature called Positions Gained was also calculated by subtracting the final position from the starting-grid position.

Max Verstappen finished as the highest-scoring driver with 399 points. He also recorded the most race wins, with 9, and the most podium finishes, with 14. Lando Norris ranked second with 344 points, followed by Charles Leclerc with 327 points.

At team level, McLaren Mercedes scored the highest total with 609 points, narrowly ahead of Ferrari with 595 points. Red Bull Racing ranked third with 537 points.

The relationship between starting-grid position and finishing position produced a correlation of 0.78. This indicates that drivers starting near the front usually finished near the front. However, race strategy, overtaking, reliability, and incidents still affected the final results.

The findings suggest that qualifying performance is important, but teams must also improve race execution and consistency to maximize points.