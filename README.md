# REVERA collection routing benchmark

This benchmark contains 42 real-data instances of a selective inventory routing problem for reusable glass bottle collection. All instances use the same depot and a seven-day planning horizon. There are 5 to 104 collection points per instance (excluding the depot).

## Files

- `data/I001.json` through `data/I042.json`: instance inputs.
- `data/travel_matrix/I001.csv` through `data/travel_matrix/I042.csv`: corresponding directed travel-time matrices.

## Instance format

Each JSON is an object keyed by local node index (as a string). Node `0` is the depot and nodes `1` through `n` are collection points. Each node includes:

| Field | Meaning |
|---|---|
| `id` | Local integer node index, equal to the matrix row and column labels |
| `schedules` | Opening intervals by weekday, in decimal hours (e.g. 9.5 = 09:30); an empty list denotes closure |
| `capacity_max` | Storage capacity in bottles, as in the source benchmark |
| `current_stock` | Initial estimated stock in bottles |
| `forecast` | Forecasted bottle arrivals, indexed by days `0` through `6` |
| `type` | `depot` for node 0 only |

Forecasts, stocks, capacities and schedules are preserved without rounding or conversion. No separate bottle types are introduced.

The CSV matrices have row and column headers matching the local node indices. Entry `(i,j)` is the travel time from node i to node j in five-minute time slots, according to the benchmark documentation. The matrices are asymmetric and their original CSV contents are preserved byte for byte. Diagonal entries are zero. The JSON node order is unchanged relative to the source.

## Instance overview

The public labels follow the chronological order of the source snapshots; exact snapshot dates are omitted. The snapshot weekday is supplied below to preserve calendar information where a solver uses it to align the planning horizon with weekday schedules. Solvers should use the same day-index convention as in their original experimental setup.

| Instance | Collection points (excluding depot) | Source snapshot weekday |
|---|---:|---|
| I001 | 5 | Tuesday |
| I002 | 6 | Monday |
| I003 | 6 | Wednesday |
| I004 | 7 | Wednesday |
| I005 | 8 | Wednesday |
| I006 | 9 | Wednesday |
| I007 | 11 | Tuesday |
| I008 | 12 | Thursday |
| I009 | 13 | Friday |
| I010 | 19 | Tuesday |
| I011 | 21 | Thursday |
| I012 | 23 | Tuesday |
| I013 | 28 | Friday |
| I014 | 31 | Wednesday |
| I015 | 42 | Thursday |
| I016 | 37 | Monday |
| I017 | 47 | Monday |
| I018 | 50 | Thursday |
| I019 | 50 | Tuesday |
| I020 | 58 | Tuesday |
| I021 | 66 | Wednesday |
| I022 | 61 | Wednesday |
| I023 | 60 | Wednesday |
| I024 | 65 | Tuesday |
| I025 | 72 | Tuesday |
| I026 | 74 | Thursday |
| I027 | 75 | Wednesday |
| I028 | 79 | Monday |
| I029 | 76 | Tuesday |
| I030 | 78 | Tuesday |
| I031 | 81 | Thursday |
| I032 | 82 | Wednesday |
| I033 | 89 | Monday |
| I034 | 91 | Wednesday |
| I035 | 91 | Thursday |
| I036 | 91 | Monday |
| I037 | 99 | Wednesday |
| I038 | 104 | Wednesday |
| I039 | 101 | Thursday |
| I040 | 101 | Thursday |
| I041 | 99 | Tuesday |
| I042 | 98 | Thursday |

## Privacy and reproducibility

Original establishment names, original identifiers, and geographic coordinates (including those of the depot) are not included. Node identifiers are local to each instance. No original filenames, raw data, geographic plots, or identity mapping are included. The retained road travel times, schedules and stock patterns may still enable indirect re-identification when combined with external information; this is a de-identified benchmark, not a guarantee of anonymity.

The archive contains data only, not solver code or experimental outputs. A solver that requires names or coordinates for visualization must be adapted to operate on local IDs and the provided matrices. Publication and reuse are subject to authorization from the data owner; no license is asserted here.
