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
| `data/flights_2025.parquet` | 117,696 US flights in 2025 between five large airports (ATL, DEN, EWR, LAX and ORD), for the Airline Delay Report task: carrier, airports, scheduled and actual times, delays in minutes, the five delay causes, and cancellations with their reason (see "The flight data" below) |
| `notebooks/flight_delays.ipynb` | The task's starting notebook: the five questions, and a cell that loads the flights |

The `outputs` folder holds exported charts and the HTML report.

## The flight data

`data/flights_2025.parquet` holds every 2025 flight between ATL, DEN, EWR, LAX and ORD, in both directions, from the US
Bureau of Transportation Statistics' "Reporting Carrier On-Time Performance (1987-present)" table on TranStats
(https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FGJ). The columns, with the BTS field each comes from:

| Column | BTS field | Meaning |
|---|---|---|
| `flight_date` | FlightDate | The scheduled day of the flight |
| `carrier`, `airline` | Reporting_Airline | The operating carrier's code, such as UA, and its short name, such as United |
| `flight_number` | Flight_Number_Reporting_Airline | The flight number |
| `origin`, `origin_city`, `dest`, `dest_city` | Origin, OriginCityName, Dest, DestCityName | The airports and their cities |
| `sched_dep`, `sched_arr` | CRSDepTime, CRSArrTime | Scheduled local departure and arrival times as numbers, such as 1730 for 5:30 p.m. |
| `dep_time`, `arr_time` | DepTime, ArrTime | Actual local times, in the same form (blank for nearly every cancelled flight) |
| `dep_delay`, `arr_delay` | DepDelay, ArrDelay | Minutes late (negative means early). The departure delay is blank for nearly every cancelled flight; the arrival delay for every cancelled or diverted flight |
| `taxi_out`, `air_time` | TaxiOut, AirTime | Minutes from the gate to takeoff, and in the air |
| `cancelled`, `diverted` | Cancelled, Diverted | Whether the flight was cancelled, or landed somewhere else |
| `cancellation_reason` | CancellationCode | Carrier, Weather, National Air System or Security (blank if not cancelled) |
| `sched_minutes`, `distance` | CRSElapsedTime, Distance | Scheduled minutes gate to gate, and miles between the airports |
| `carrier_delay`, `weather_delay`, `nas_delay`, `security_delay`, `late_aircraft_delay` | CarrierDelay, WeatherDelay, NASDelay, SecurityDelay, LateAircraftDelay | Minutes of delay by cause, filled only for flights that arrived 15 or more minutes late |

BTS counts a flight as late when it arrives 15 or more minutes after its scheduled time.

## Data and credits

- The trips and the weather are made-up sample data, written for this course. The trips are shaped like the trip records
  that US bike-share systems publish, but no trip, station or rider is real, and the data holds no rider identities.
  The street names and coordinates are real Chicago locations.
- The used-car listings and dealers are made up too (Section 7); the dealers' cities and coordinates are real US cities.
- The flight data is real: a subset of the US Bureau of Transportation Statistics' on-time records, a work of the US
  government in the public domain. Source: Bureau of Transportation Statistics, "Reporting Carrier On-Time Performance
  (1987-present)", TranStats, US Department of Transportation, 2025 monthly files.
