# RailPulse: Belgian Railway Operations Dashboard

> A Power BI executive dashboard combining live iRail observations with static SNCB/NMBS GTFS schedule data to analyse punctuality, delay patterns, train classes, platforms, scheduled destinations, routes, and network activity.

## Executive summary

RailPulse was developed as the third sprint of a multi-stage Belgian railway analytics project. Sprint 1 covered SQL analysis, Sprint 2 implemented the Azure ingestion and relational data platform, and Sprint 3 transformed those assets into a Power BI report for operational decision-making.

The final report contains three pages:

1. **Executive Operations Dashboard** — live operational KPIs and delay analysis.
2. **Scheduled Network Analysis** — Top 5 scheduled terminal destinations and routes from three monitored hubs.
3. **Scheduled Network Map** — geographic distribution of stations with the highest scheduled stop activity.

The operational dataset is deliberately presented as a limited observation window. Static GTFS counts describe planned timetable activity and must not be interpreted as passenger demand or actual ridership.

## Business questions

### Must-Have operational questions

- What percentage of observed trains departed on time?
- During which hours do high train volumes overlap with higher average delay?
- Which train class accounts for the most total delayed minutes?
- Which platforms or tracks have the highest average delays at the monitored hubs?

### Additional questions

- What are the Top 5 scheduled terminal destinations from each monitored hub?
- What are the Top 5 scheduled routes from each monitored hub?
- Where are the stations with the greatest scheduled stop activity located?

## Dashboard preview

### Executive dashboard — overall

![RailPulse Executive Operations Dashboard](Screenshot/01_executive_dashboard_overall.png)

### Executive dashboard — Antwerp selected

![RailPulse dashboard filtered to Antwerp](Screenshot/02_executive_dashboard_Antwerp.png)

### Executive dashboard — Ghent selected

![RailPulse dashboard filtered to Ghent](Screenshot/03_executive_dashboard_Ghent.png)

### Executive dashboard — Liège selected

![RailPulse dashboard filtered to Liège](Screenshot/04_executive_dashboard_Liege.png)

### Scheduled network analysis

![Scheduled network analysis](Screenshot/05_scheduled_network_analysis.png)

### Scheduled network map

![Scheduled network map](Screenshot/06_scheduled_network_map.png)

### Power BI data model

![Power BI data model](Screenshot/07_powerbi_data_model.png)

## Architecture

```mermaid
flowchart LR
    A[iRail liveboard API] --> B[Azure Function]
    B --> C[Azure SQL live tables]
    D[SNCB/NMBS GTFS files] --> E[Azure SQL GTFS tables]
    C --> F[Analytical SQL views]
    E --> F
    C --> G[Power BI Import model]
    E --> G
    F --> G
    G --> H[Executive dashboard]
    G --> I[Scheduled network analysis]
    G --> J[Azure Maps analysis]
```

### Technology stack

- Python and Azure Functions for liveboard ingestion
- Azure SQL Database for live and static relational storage
- SNCB/NMBS GTFS for planned timetable data
- iRail for real-time/liveboard observations
- SQL analytical views for BI-ready fields
- Power BI Desktop in Import mode
- DAX for calculated columns, dimensions and measures

## Data sources

### Live iRail observations

The live ingestion monitored departures from:

- Antwerp-Central
- Gent-Sint-Pieters
- Liège-Guillemins

The Power BI fact table uses the latest status for each observed departure rather than counting repeated API snapshots as separate trains.

Final operational scope:

- **3,186** latest-status departures
- Observation period: **29 July–4 August 2026**
- Three monitored origin stations
- **2,968** on-time departures
- **213** delayed departures
- **5** cancelled departures

### Static SNCB/NMBS GTFS

The imported schedule model includes:

- `agencies`
- `routes`
- `services`
- `service_exceptions`
- `stops`
- `trips`
- `stop_times`

The static model contains **2,165,519 stop-time records** and **134,809 distinct scheduled trip patterns**. These describe timetable definitions, not passenger counts.

### Analytical views

- `vw_station_gtfs_map`
- `vw_liveboard_analytics`
- `vw_latest_liveboard_status`

The live and static station datasets are mapped through the shared seven-digit SNCB station code.

## Data model

The Power BI model separates live operational analysis from the static scheduled-network model.

### Live model

```text
DimDate[Date] 1 ─── * Factliveboard[departure_date]

Dimstation[irail_station_id] 1 ─── * Factliveboard[origin_station_id]
```

Both relationships filter in a single direction from the dimension to the fact table.

### GTFS model

```text
agencies[agency_id] 1 ─── * routes[agency_id]
routes[route_id]    1 ─── * trips[route_id]
services[service_id] 1 ── * trips[service_id]
services[service_id] 1 ── * service_exceptions[service_id]
trips[trip_id]      1 ─── * stop_times[trip_id]
stops[stop_id]      1 ─── * stop_times[stop_id]
```

Relationships use one-to-many cardinality, single-direction filtering and active status.

## Business definitions

### On-time departure

A train is on time when:

```text
delay_seconds < 120 AND is_cancelled = FALSE
```

The threshold is strictly under two minutes, as required by the challenge.

### Delayed departure

A departure is delayed when it is not cancelled and does not meet the on-time condition.

### Scheduled trip pattern

A scheduled trip pattern is a distinct `trip_id` in the imported GTFS feed. It describes planned service, not a passenger journey or verified train movement on a particular day.

### Scheduled departure from a hub

The scheduled-network measure counts only trips where the selected hub occurs before the final stop sequence and where boarding is permitted. This prevents the selected origin from appearing incorrectly as its own destination.

## DAX calculations

The following expressions document the principal report logic. Column and measure names match the Power BI model.

### Date dimension

```DAX
DimDate =
ADDCOLUMNS(
    CALENDAR(
        MIN(Factliveboard[departure_date]),
        MAX(Factliveboard[departure_date])
    ),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMMM"),
    "Month Number", MONTH([Date]),
    "Day", DAY([Date]),
    "Weekday", FORMAT([Date], "dddd"),
    "Weekday Number", WEEKDAY([Date], 2)
)
```

### Train Count

```DAX
Train Count =
COUNTROWS(Factliveboard)
```

### Average Delay Minutes

```DAX
Average Delay Minutes =
CALCULATE(
    AVERAGE(Factliveboard[delay_minutes]),
    Factliveboard[is_cancelled] = FALSE()
)
```

### On-Time Train Count

```DAX
On-Time Train Count =
CALCULATE(
    [Train Count],
    Factliveboard[is_on_time] = TRUE()
)
```

### On-Time Rate

```DAX
On-time rate % =
DIVIDE(
    [On-Time Train Count],
    [Train Count],
    0
)
```

### Delayed Train Count

```DAX
Delayed Train Count =
CALCULATE(
    [Train Count],
    Factliveboard[is_cancelled] = FALSE(),
    Factliveboard[is_on_time] = FALSE()
)
```

### Cancelled Train Count

```DAX
Cancelled Train Count =
COALESCE(
    CALCULATE(
        [Train Count],
        Factliveboard[is_cancelled] = TRUE()
    ),
    0
)
```

### Total Delay Minutes

```DAX
Total Delay Minutes =
CALCULATE(
    SUM(Factliveboard[delay_minutes]),
    Factliveboard[is_cancelled] = FALSE()
)
```

### Train Class

```DAX
Train Class =
VAR TrainName = UPPER(TRIM(Factliveboard[vehicle_short_name]))
RETURN
    SWITCH(
        TRUE(),
        LEFT(TrainName, 2) = "IC", "IC",
        LEFT(TrainName, 1) = "S", "S",
        LEFT(TrainName, 1) = "P", "P",
        "Other"
    )
```

### Scheduled Trip Patterns

```DAX
Scheduled Trip Patterns =
DISTINCTCOUNT(stop_times[trip_id])
```

### Scheduled Stop Events

```DAX
Scheduled Stop Events =
COUNTROWS(stop_times)
```

### Scheduled Departing Trip Patterns

```DAX
Scheduled Departing Trip Patterns =
COUNTROWS(
    FILTER(
        VALUES(stop_times[trip_id]),
        VAR HubStopSequence =
            CALCULATE(MAX(stop_times[stop_sequence]))
        VAR FinalStopSequence =
            CALCULATE(
                MAX(stop_times[stop_sequence]),
                REMOVEFILTERS(stops),
                ALLEXCEPT(stop_times, stop_times[trip_id])
            )
        VAR PickupTypeAtHub =
            CALCULATE(MIN(stop_times[pickup_type]))
        RETURN
            HubStopSequence < FinalStopSequence
                && PickupTypeAtHub <> 1
    )
)
```

### Scheduled Stop Activity Rank

```DAX
Scheduled Stop Activity Rank =
RANKX(
    FILTER(
        ALL(stops),
        CALCULATE([Scheduled Stop Events]) > 0
    ),
    CALCULATE([Scheduled Stop Events]),
    ,
    DESC,
    DENSE
)
```

The Azure Maps visual filters this measure to values below 51. Because dense ranking permits ties, the map is described as showing top-ranked stations rather than making a passenger-demand claim.

## Report pages

### 1. Executive Operations Dashboard

The executive page contains:

- Total Trains
- On-Time Rate
- Average Delay
- Delayed Trains
- Cancelled Trains
- Station and departure-date slicers
- Train volume and average delay by departure hour
- Total delay minutes by train class
- Average delay by platform

The page uses a light-blue, NMBS-inspired palette with blue operational marks and an orange comparison line for average delay.

### 2. Scheduled Network Analysis

This page uses static GTFS data to show:

- Scheduled departures from the selected hub
- Top 5 scheduled terminal destinations
- Top 5 scheduled routes
- A hub slicer restricted to Anvers-Central, Gand-Saint-Pierre and Liège-Guillemins

The station labels use the language provided by the static GTFS feed.

### 3. Scheduled Network Map

The Azure Maps page plots stations using GTFS latitude and longitude. Marker size represents scheduled stop events, and tooltips expose station-level schedule metrics. A rank filter limits visual density.

### Navigation

A Page Navigator is included on every report page. In Power BI Desktop edit mode, navigation is activated with `Ctrl + click`; published/reading mode uses a normal click.

## Findings

### Live operational findings

- The overall on-time rate is **93.2%** for the observed sample.
- **2,968** of **3,186** latest-status departures were on time.
- **213** departures were delayed and **5** were cancelled.
- Average delay across non-cancelled observed departures is approximately **0.86 minutes**.
- IC services account for the largest share of total delayed minutes in the sample, but this should be interpreted together with their greater service volume.
- The hourly visual indicates that late-afternoon service combines high train volume with elevated average delay, making it the most relevant monitoring window in this sample.
- Platform performance changes with the selected hub; the platform chart is intended for station-specific investigation rather than a network-wide platform comparison.

### Scheduled-network findings

- The monitored hubs have different scheduled departure volumes and destination profiles.
- The static GTFS analysis identifies scheduled cross-border connections, including routes serving destinations in neighbouring countries. These results demonstrate the international reach of services passing through the monitored hubs. However, the model does not classify every train as domestic or international because the imported GTFS stops do not include an explicit country field.
- High scheduled stop activity is geographically concentrated around Belgium's major urban and interchange corridors.
- Static timetable activity provides broader network context than the limited live observation window.

## Recommendations

1. **Prioritise late-afternoon monitoring.** Focus operational attention on hours where high service volume overlaps with increased average delay, using the hourly chart to target dispatch and platform coordination.
2. **Investigate station-specific platform bottlenecks.** Review the highest-delay platforms separately for Antwerp-Central, Gent-Sint-Pieters and Liège-Guillemins instead of applying one network-wide platform intervention.
3. **Assess train-class delay in the context of volume.** IC services contribute the most total delayed minutes in the sample; compare this with train count, average delay and on-time rate before changing schedules.
4. **Use GTFS connectivity for planning, not demand inference.** The scheduled destination, route and map pages can support timetable and network-resilience discussions, but passenger allocation decisions require ridership data not present in this project.

## Project timeline and problem-solving log

### Sprint 2 handoff: cloud data platform

- Implemented HTTP-triggered and 30-minute timer ingestion from iRail.
- Monitored Antwerp-Central, Gent-Sint-Pieters and Liège-Guillemins.
- Stored live observations in Azure SQL.
- Migrated the static SNCB/NMBS GTFS dataset.
- Connected live and static station identifiers through a shared seven-digit station code.
- Created BI-ready analytical views.
- Added retry handling for connection errors, timeouts, rate limiting and transient server failures.

### Initial Sprint 3 model

- Connected Power BI Desktop to Azure SQL in Import mode.
- Initially imported only the latest liveboard and station-mapping views to keep the model small.
- Created the date dimension and the active one-to-many date relationship.
- Built the first operational DAX measures and train-class calculated column.

### Azure free-tier capacity incident

- Azure SQL became unavailable after the monthly free compute allowance was exhausted.
- Storage was not the constraint: the database still had substantial unused storage capacity.
- Stopped the Azure Function App to prevent further timer-triggered ingestion.
- Temporarily selected the Azure SQL option to continue beyond the free compute allowance.
- Resumed the database once and imported the required live tables, GTFS tables and analytical views into Power BI.
- Continued development from the local Import-mode snapshot without additional refreshes.

### Dashboard completion

- Verified data types and relationships.
- Created executive KPIs for train count, punctuality, average delay, delayed trains and cancellations.
- Built the hourly volume/delay visual, train-class comparison and platform analysis.
- Added station and date filtering.
- Applied a consistent NMBS-inspired visual theme and documented the observation scope.

### Static GTFS extension

- Used `stops`, `stop_times`, `trips` and `routes` to extend the analysis beyond the small live sample.
- Corrected the first destination calculation after discovering that trips terminating at the selected hub caused the hub to appear as its own destination.
- Added a departing-trip measure that checks the selected stop sequence against the final trip sequence.
- Built Top 5 scheduled destination and route visuals for three monitored hubs.

### Map and UX extension

- Replaced the retiring legacy Power BI Map/Filled Map approach with Azure Maps.
- Removed interference from a duplicated page and rebuilt the map on a clean page.
- Used GTFS coordinates, scheduled stop-event sizing and a rank filter to control visual density.
- Added Page Navigator controls across all three pages.
- Captured overall, station-filtered, scheduled-network, map and model screenshots.

## Challenges and lessons learned

### Free storage and free compute are different limits

The Azure portal showed ample remaining database storage, but the database was paused because the free monthly compute allowance had been exhausted. Monitoring both storage and compute quotas is essential in serverless deployments.

### Import mode creates a stable analytical snapshot

Once all required tables were imported, Power BI development could continue without a live database connection. This reduced cost risk and preserved a reproducible portfolio snapshot.

### A schedule count is not passenger demand

GTFS describes planned services. The project therefore uses terms such as *scheduled departures*, *scheduled trip patterns* and *scheduled stop activity*, avoiding unsupported claims about busiest routes by passenger volume.

### Direction matters in destination analysis

Counting every trip serving a hub included arriving services whose terminal headsign was the selected hub. Comparing the hub stop sequence with the trip's final stop sequence produced a valid departing-service metric.

### Hidden visuals can still filter a duplicated page

Duplicating a report page preserved hidden slicers and their interactions. Rebuilding the map on a clean page removed this inherited filter context.

## Limitations

- The live sample covers only three monitored origin stations.
- The observation period is approximately one week.
- The data should not be treated as a complete measure of national network performance.
- Latest-status observations are used to avoid counting repeated API snapshots as separate departures.
- Static GTFS describes scheduled service rather than actual operations or passenger volume.
- GTFS does not contain a reliable country or Belgian-region classification for Filled Map analysis.
- International services can be identified from selected route and destination names, but a complete international-service classification would require a validated station-to-country reference table.
- Train classes outside IC, S and P are grouped as `Other`.
- Platform results should be interpreted within the currently selected station.
- Azure Maps ranking can include tied stations at the threshold.
- **Inconsistent station-name languages:** The executive dashboard displays station names in English, while the scheduled network analysis and map use French station names from the static SNCB GTFS dataset. This difference comes from the source datasets and does not represent different stations. A future improvement would add a standardized station-name dimension or translation mapping so that all report pages use one consistent language.

## Running the report

1. Install Power BI Desktop on Windows.
2. Download or clone this repository.
3. Open `RailPulse_Sprint3_PowerBI.pbix`.
4. Use the Page Navigator to switch between report pages.
5. In Power BI Desktop edit mode, use `Ctrl + click` on navigation buttons.
6. Use the station, date and origin-hub slicers to explore the report.

The report uses imported data. A database refresh is not required to review the submitted snapshot.

## Repository structure

```text
challenge-powerbi/
├── README.md
├── RailPulse_Sprint3_PowerBI.pbix
├── nmbs-inspired-theme.json
└── Screenshot/
    ├── 01_executive_dashboard_overall.png
    ├── 02_executive_dashboard_Antwerp.png
    ├── 03_executive_dashboard_Ghent.png
    ├── 04_executive_dashboard_Liege.png
    ├── 05_scheduled_network_analysis.png
    ├── 06_scheduled_network_map.png
    └── 07_powerbi_data_model.png
```

Development backups, exercise files and private study notes are not part of the intended final portfolio deliverables.

## Security and privacy

This repository does not include:

- Azure SQL passwords or complete connection strings
- Azure Function keys or anonymous ingestion endpoints
- Azure subscription identifiers
- deployment profiles or secrets
- private self-study/process documentation

Power BI screenshots are limited to report and model views and do not show credential dialogs or Azure secrets.

## Disclaimer

This is an independent educational and portfolio project. The visual design is NMBS/SNCB-inspired, but the dashboard is not an official NMBS/SNCB product and is not endorsed by NMBS/SNCB, iRail or Microsoft.
