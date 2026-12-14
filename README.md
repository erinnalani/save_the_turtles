# Risk Of Turtle Bycatch by Fishing Equipment Type and Turtle Hotspot

## save_the_turtles

## Team Members 

- Simran Zaveri 
- Erin Lukow
- Swechchha Parajuli

## Problem Statement

We are trying to determine what areas are more at risk for turtle bycatch given data on turtle hotspots and fishing vessel location. 

## Analysis Goals

1. Potential risk to turtles by gear type: Which gear types are most frequently used in areas with turtle presence and how long are they fishing in those areas?
2. Seasonal overlap in regions: In which months does longline effort overlap most with turtle records. The monthly files do the direct month by month join. 
3. Trend over time(2012-2024): Fishing effort inside turtle record hotspots grown, shrunk or shifted faster than effort elsewhere?

#### Global AIS-based Apparent Fishing Effort Dataset:

_Data used in Notebook 01 to identify vessel locations and vessels date/time spent at location_

https://zenodo.org/records/14982712?preview_file=undefined

### Data description 
Apparent fishing effort derived from AIS vessel tracks, aggregated by grid cell, flag state, and gear type. Daily files are at 0.01° resolution and monthly files are at 0.1° resolution. Goal 2 uses the monthly files, but the turtle join uses 1° cells, as the turtle data is sparse at 0.1˚.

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

_Data used in Notebook 02 to identify turtle sightings_

https://api.gbif.org/

### Data description 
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
├── 00_setup_gcp.ipynb
├── 01_create_fleet_rdd.ipynb
├── 02_create_occurences_rdd.ipynb
├── 03_join_fleet_occurences.ipynb
├── 04_vis_gear_type_fishing_hours.ipynb
├── 05_time_trend_viz
├── 06_seasonal_overlap_viz
├── LICENSE
├── .gitignore
└── README.md
```


## Notebooks 

#####00_setup_gcp.ipynb
> - Set up GCS credentials
> - Force setting the spark config to our project 

#####01_create_fleet_rdd.ipynb
> Clean AIS vessel tracking data and bin into 1-degree grid cells by year and month so they can be joined with the turtle sighting data in `03_join_fleet_occurences`

#####02_create_occurences_rdd.ipynb
> Clean raw GBIF sea-turtle record and bin into 1 degree grid cells by year and month so they can be joined with the fishing data in `03_join_fleet_occurences`.

#####03_join_fleet_occurences.ipynb
> Join the binned fishing effort and binned turtle records on (lat_bin, lon_bin, year, month), producing three joined datasets.

#####04_vis_gear_type_fishing_hours.ipynb
> Visualize: Potential risk to turtles by gear type: Which gear types are most frequently used in areas with turtle presence and how long are they fishing in those areas? Where is this overlap concentrated geographically?

#####05_time_trend_viz
> Visualize: Has fishing effort inside turtle record hotspots grown, shrunk or shifted faster than effort elsewhere?

#####05_seasonal_overlap_viz
> Visualize: Has fishing effort inside turtle record hotspots grown, shrunk or shifted faster than effort elsewhere?

