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

## Data Description (includes Schema and sources with URL)
The file holds weekly ad spending per political advertiser. It is
tab-separated, and its first line is a header.

| Property | Value |
| --- | --- |
| Data rows (excluding header) | 104,266 |
| Columns | 24 |
| Date range | 2025-01-05 to 2026-10-25 (95 weekly dates, each a Sunday) |
| Distinct `advertiser_id` | 8,859 |
| Distinct `advertiser_name` | 8,696 (one name can have several ids) |

Columns, in file order:

| Column | Type | Notes |
| --- | --- | --- |
| `advertiser_id` | string | e.g. `AR02508940244431142913` |
| `advertiser_name` | string | Free text. May contain quotes, leading spaces and non-Latin characters. |
| `election_cycle` | string | Empty in every row |
| `week_start_date` | date | `YYYY-MM-DD` |
| `spend_usd`, `spend_eur`, `spend_inr`, `spend_bgn`, `spend_czk`, `spend_dkk`, `spend_huf`, `spend_pln`, `spend_ron`, `spend_sek`, `spend_gbp`, `spend_nzd`, `spend_ils`, `spend_aud`, `spend_twd`, `spend_brl`, `spend_ars`, `spend_zar`, `spend_clp`, `spend_mxn` | int | Spend in each currency. Most values are 0, and some columns (e.g. `spend_eur`) are 0 in every row. |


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