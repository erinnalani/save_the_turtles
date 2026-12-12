# Risk Of Turtle Bycatch by Fishing Equipment Type and Turtle Hotspot
## save_the_turtles

## Team Members 

- Simran Zaveri 
- Erin Lukow
- Swechchha Parajuli

## Problem Statement

We are trying to determine what areas are more at risk for turtle bycatch given data on turtle hotspots and fishing vessel location. 

## Analysis Goals

1. Gear type ranking of overlap: Which gear types put the largest share of their fishing hour into 0.1 degree cells with the GBIF records of Cheloniidae or Dermochelyidae?
2. Seasonal overlap in regions: In which months does longline effort overlap most with turtle records. The monthly files do the direct month by month join. 
3. Trend over time(2012-2024): Fishing effort inside turtle record hotspots grown, shrunk or shifted faster than effort elsewhere?
4. Overlap between inside and outside of the regulated areas: For some fishery closure start dates, did effort in turtle-record cells fall after designation? 

#### Global AIS-based Apparent Fishing Effort Dataset:

https://zenodo.org/records/14982712?preview_file=undefined

## Data description 
Apparent fishing effort derived from AIS vessel tracks, aggregated by grid cell, flag state, and gear type. Daily files are at 0.01° resolution and monthly files are at 0.1° resolution. Goal 2 uses the monthly files, and the turtle join uses 0.1° cells.

**Schema**

| Column | Type | Notes |
| --- | --- | --- |
| `date` | date | `YYYY-MM-DD` (daily files). Monthly files carry a month field instead. |
| `cell_ll_lat` | float | Latitude of the cell's lower-left corner |
| `cell_ll_lon` | float | Longitude of the cell's lower-left corner |
| `flag` | string | Vessel flag state (ISO3). |
| `geartype` | string | Gear class, e.g. `drifting_longlines`, `trawlers`, `purse_seines` |
| `hours` | float | Total vessel hours present in the cell |
| `fishing_hours` | float | Hours classified as fishing |
| `mmsi_present` | int | Count of distinct vessels (MMSI) in the cell |


#### GBIF API

https://api.gbif.org/

## Data description 
Filtered to families Cheloniidae and Dermochelyidae, with `hasCoordinate=true` and `hasGeospatialIssue=false`.

**Schema**

| Column | Type | Notes |
| --- | --- | --- |
| `gbifID` | string | Unique GBIF occurrence ID |
| `scientificName` | string | e.g. *Chelonia mydas* |
| `family` | string | `Cheloniidae` or `Dermochelyidae` |
| `species` | string | May be null |
| `taxonKey` | int | GBIF taxon identifier |
| `decimalLatitude` | float | WGS84 |
| `decimalLongitude` | float | WGS84 |
| `coordinateUncertaintyInMeters` | float|
| `eventDate` | string | ISO 8601 |
| `year`, `month`, `day` | int | May be null |
| `basisOfRecord` | string | `HUMAN_OBSERVATION` |
| `countryCode` | string | ISO2, null for many open-ocean records |
| `datasetKey` | string | Source dataset, useful for spotting duplicates |


## Repository Structure

```text
.
├── requirements.txt
├── main.ipynb
├── set_gcp_credentials.ipynb
├── create_fleet_rdd.ipynb
├── create_occurences_rdd.ipynb
├── join_fleet_occurences.ipynb
├── LICENSE
├── .gitignore
└── README.md
```