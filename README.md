# City Bike Trips Report

An exploratory data analysis of a year of bike-share trips in Chicago: when people ride, how long their trips last, how
the weather changes riding, and how members and casual riders differ. The finished report is
`outputs/trips_report.html`, exported from `notebooks/trips_report.ipynb`.

## Set it up

1. Copy this `bike-trips-report` folder to `C:\MLCourse\bike-trips-report` (on macOS, `~/MLCourse/bike-trips-report`).
2. Open the folder in VS Code.
3. In VS Code's terminal, run:

   ```
   uv sync
   ```

   It creates the `.venv` folder with the exact versions in `uv.lock`: pandas and pyarrow (for Parquet files), seaborn
   and matplotlib for statistical charts, Plotly for interactive charts, and nbconvert to export a notebook as a report,
   plus ipykernel for the notebooks.
4. Create each lecture's notebook in the `notebooks` folder, and choose the `.venv` kernel for it.

To export the report after a Restart and Run All, run:

```
uv run jupyter nbconvert --to html --no-input --log-level ERROR --output-dir outputs notebooks/trips_report.ipynb
```

## What's in the kit

| File | What it is |
|---|---|
| `data/trips_2025.parquet` | About 101,000 bike-share trips from January 1 to December 31, 2025: ride ID, bike type, start and end times, start and end stations with their coordinates, and whether the rider is a member or a casual rider |
| `data/weather_2025.csv` | The city's daily weather for the same days: the day's high temperature (degrees Fahrenheit), precipitation (inches) and average wind speed (miles an hour) |
| `data/listings_clean.parquet` | 4,970 cleaned used-car listings from Section 7, for the seaborn and Plotly lectures |
| `data/dealers.csv` | The 60 used-car dealers, with their city, state and coordinates, for the Plotly map |

The `outputs` folder holds exported charts and the HTML report.

## Data and credits

- Every file in `data` is made-up sample data, written for this course. The trips are shaped like the trip records
  that US bike-share systems publish, but no trip, station or rider is real, and the data holds no rider identities.
  The street names and coordinates are real Chicago locations.
- The used-car listings and dealers are made up too (Section 7); the dealers' cities and coordinates are real US cities.
