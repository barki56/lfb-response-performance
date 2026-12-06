# London Fire Brigade Response Performance (Power BI)

Are London's fire engines getting slower, and why? This Power BI report analyses every London Fire Brigade (LFB) incident and fire-engine mobilisation from 2021 onwards (about 760,000 incidents and 1.1 million mobilisations) to track response times against the LFB's 6-minute first-engine target.

> 2026 is a partial year in the source data, so 2026 figures cover only the months published so far.

## Key findings

| Year | Incidents | Avg first engine (min) | % first engine within 6 min | P90 first engine (min) | Notional cost |
|---|---|---|---|---|---|
| 2021 | 109,577 | 5.17 | 72.7% | 7.70 | £49.1m |
| 2025 | 137,981 | 5.48 | 66.8% | 8.25 | £80.5m |

- **Demand is up and responses are slower.** Incidents rose about 26% between 2021 and 2025, and every response measure got worse each year.
- **Summer is the slowest season.** Average response times peak in July every year.
- **Outer London is slowest.** Hillingdon, Bromley, Enfield and Havering have the lowest share of incidents reached within 6 minutes. These large boroughs have longer distances between stations.
- **The delay is on the road, not in the station.** Turnout time (crew leaving the station) stays at about 1 minute. Travel time is what is growing. Traffic and roadworks are the most common recorded delay reason.
- **Location is the strongest driver.** Overall, 29% of incidents miss the 6-minute mark. Key Influencers shows a miss is 1.64× more likely in Hillingdon, 1.52× in Bexley and 1.46× in Bromley, which points to station coverage of large outer boroughs rather than crew performance.
- **Example (Wembley):** average first-engine time of 6.45 minutes, with only 46.7% of incidents reached within 6 minutes. Responses are slowest at the evening rush hour.

## Report pages

### Overview
KPI cards, incidents by type, the monthly response trend against the 6-minute target, the seasonal pattern, and boroughs ranked by % reached within 6 minutes. Hovering over a borough shows a report-page tooltip with that borough's own trend.

![Overview page](docs/screenshots/overview.png)

### Response performance
A field parameter switches every visual between the average, % within 6 minutes and the 90th percentile. The borough × year heatmap uses a separate colour direction for each measure, so green always means good.

![Response performance page](docs/screenshots/response-performance.png)

### Station detail (drillthrough)
Right-click any station to see its hour-of-day pattern, recorded delay reasons, property types, and turnout vs travel time.

![Station detail page](docs/screenshots/station-detail.png)

### What drives delays
Key Influencers and a decomposition tree identify which factors make a first engine more likely to arrive after 6 minutes.

![What drives delays page](docs/screenshots/what-drives-delays.png)

Two hidden pages support the report: **Borough tooltip** (the hover tooltip) and **Data checks** (validation visuals used while building the model).

## Data model

A star schema with two fact tables and shared dimensions:

- **FactIncident:** one row per incident (date, time, location, property, first and second engine attendance times, cost).
- **FactMobilisation:** one row per fire engine sent (turnout, travel and attendance seconds, station, delay reason).
- **DimDate** (DAX calendar, marked as date table), **DimBorough**, **DimStation**, **DimProperty**.

The two fact tables are not related directly; they share the dimensions. DimStation has two relationships to FactIncident: an active one for the station whose engine arrived first, and an inactive one for the station area where the incident happened. The inactive one is used with `USERELATIONSHIP` in the *Incidents (Station Ground)* measure.

## Techniques used

- **Power Query:** folder connector combining multiple CSV and Excel files, a folder-path parameter, a start-year parameter, UK-locale date parsing, `NULL` text cleaning, Reference queries to build dimensions.
- **DAX:** `CALCULATE`, variables, `PERCENTILE.INC`, `SAMEPERIODLASTYEAR` with a partial-year guard, `USERELATIONSHIP`, `SELECTEDVALUE` for dynamic titles, and a calculated column using context transition.
- **Visuals:** field parameters, conditional-format heatmap (colour direction set per measure), drillthrough with a back button, report-page tooltip, Key Influencers, decomposition tree, constant target lines, cross-filtering.
- **Security:** dynamic row-level security. A `UserSecurity` table maps user emails to boroughs, and the `Borough Manager` role filters `DimBorough` using `USERPRINCIPALNAME()`. Users missing from the table see no data.
- **Power BI service:** published to a workspace, RLS role membership assigned and tested with *Test as role*, a KPI dashboard with a data alert, and the report distributed through an app.

## Data quality notes

- UK dates (`dd/mm/yyyy`) in the mobilisation CSVs were parsed with an English (UK) locale. A default US parse silently swapped day and month for days 1–12.
- `DateAndTimeReturned` was removed: it is populated in only 1 of about 1.1 million rows.
- DimStation has 116 stations, more than London's roughly 100, because it includes engines borrowed from neighbouring fire services (for example Surrey). Stations with 500 or fewer incidents are filtered out of station comparisons because their averages are unreliable.
- About 190 incidents (mostly 2026) have no incident group yet and are excluded from incident-type charts.
- A handful of mobilisations (5) have no station name.
- AI visuals can surface patterns based on very few rows: one decomposition-tree path showing a 9.5-minute average was a single incident. Incident counts are shown in tooltips so sample size is always visible.
- Known limitation: RLS filters `FactIncident` through `DimBorough`, but `FactMobilisation` has no borough key, so mobilisation counts are not restricted by the role.

## Data sources

All from the [London Datastore](https://data.london.gov.uk/):

- [LFB Incident Records](https://data.london.gov.uk/dataset/london-fire-brigade-incident-records)
- [LFB Mobilisation Records](https://data.london.gov.uk/dataset/london-fire-brigade-mobilisation-records)
- Home Fire Safety Visits by London Borough (planned for a prevention page)
- ONS mid-year population estimates for local authorities (planned for per-resident rates)

See each source page for licence terms. Raw files are not included in this repo because of their size.

## How to open

1. Download the files above into `data/raw/incidents/`, `data/raw/mobilisation/` and `data/reference/`.
2. Open `report/LFB Response Performance.pbip` in Power BI Desktop.
3. Set the `pRootFolder` parameter to the folder that contains `data/`, then refresh.

## Status

Complete. Built as hands-on preparation for the Microsoft PL-300 (Power BI Data Analyst) exam, covering data preparation, modelling, visualisation, and deployment and security.
