# hmF2 and NmF2 Distribution Dataset

## 1. Overview

This directory contains daily ionospheric **F2-layer peak electron density (NmF2)** and **F2-layer peak height (hmF2)** data derived from radio occultation (RO) observations.

The data are organized into two seasonal periods:

- **Summer:** DOY 173–203, 2024
- **Winter:** DOY 356, 2024 – DOY 021, 2025

The RO datasets currently included are:

- **Tianmu-1**
- **FY-3**
- **COSMIC-2**

The purpose of this dataset is to provide daily RO-derived ionospheric parameters for investigating the spatial and temporal distributions of **NmF2** and **hmF2**, as well as their seasonal characteristics.

---

## 2. Directory Structure

The directory is organized as follows:

```text
hmf2_Nmf2_distr/
│
├── README.md
│
├── summer/
│   ├── 2024173_RO.dat
│   ├── 2024174_RO.dat
│   ├── 2024175_RO.dat
│   ├── ...
│   └── 2024203_RO.dat
│
└── winter/
    ├── 2024356_RO.dat
    ├── 2024357_RO.dat
    ├── ...
    ├── 2025001_RO.dat
    ├── 2025002_RO.dat
    ├── ...
    └── 2025021_RO.dat
```

### `summer/`

Contains daily RO observations from:

**2024 DOY 173 to DOY 203**

### `winter/`

Contains daily RO observations from:

**2024 DOY 356 to 2025 DOY 021**

The winter dataset crosses the calendar year boundary. Therefore, files beginning with `2024` correspond to the end of 2024, while files beginning with `2025` correspond to the beginning of 2025.

---

## 3. File Naming Convention

Each daily file follows the naming convention:

```text
YYYYDDD_RO.dat
```

where:

- `YYYY` = four-digit year
- `DDD` = three-digit day of year (DOY)

For example:

```text
2024173_RO.dat
```

represents RO observations from **DOY 173 of 2024**.

Similarly:

```text
2025001_RO.dat
```

represents RO observations from **DOY 001 of 2025**, i.e., January 1, 2025.

---

## 4. Data Format

Each `.dat` file is a tab-separated text file.

The header is:

```text
RO_Type    Year    DOY    hour_UT    LT    lat    lon    NmF2    hmF2
```

Each row represents one RO observation.

---

## 5. Variable Description

| Variable | Description | Unit |
|---|---|---|
| `RO_Type` | RO mission/constellation | — |
| `Year` | Observation year | — |
| `DOY` | Day of year | — |
| `hour_UT` | Observation hour in Universal Time | hour |
| `LT` | Local solar time calculated from longitude | hour |
| `lat` | Latitude of the RO observation | degree |
| `lon` | Longitude of the RO observation | degree |
| `NmF2` | F2-layer peak electron density | As provided by the original RO data |
| `hmF2` | F2-layer peak height | km |

The `RO_Type` field identifies the source constellation:

```text
tianmu
FY
COSMIC-2
```

---

## 6. Local Time Calculation

The local time (`LT`) is calculated from the observation time in UT and the longitude of the RO observation point.

The calculation is:

\[
LT = (UT + \frac{lon}{15}) \bmod 24
\]

where:

- `UT` is the observation hour in Universal Time;
- `lon` is the longitude in degrees;
- positive longitude corresponds to east longitude.

The resulting `LT` is expressed in hours within the range:

```text
0 ≤ LT < 24
```

---

## 7. Data Preprocessing

The original RO data are stored in fixed-width text files. During preprocessing, the following parameters are extracted:

- Latitude
- Longitude
- Observation hour
- NmF2
- hmF2

Invalid or missing records are removed.

The preprocessing procedure is applied independently to each RO constellation and each observation day.

---

## 8. Daily Data Organization

The dataset is stored on a daily basis rather than being aggregated over the entire seasonal period.

This organization allows users to:

- investigate day-to-day variations;
- calculate daily statistics;
- analyze seasonal distributions;
- identify individual disturbed or anomalous days;
- construct temporal sequences of NmF2 and hmF2;
- compare the performance or sampling characteristics of different RO constellations.

For example, users can analyze all observations on 2024 DOY 173 by reading:

```text
summer/2024173_RO.dat
```

or analyze January 1, 2025 using:

```text
winter/2025001_RO.dat
```

---

## 9. Seasonal Periods

### Summer

The summer dataset covers:

\[
2024,\ DOY\ 173-203
\]

This corresponds approximately to the period from **June 21 to July 21, 2024**.

### Winter

The winter dataset covers:

\[
2024,\ DOY\ 356
\rightarrow
2025,\ DOY\ 021
\]

This period crosses the year boundary and covers approximately **December 21, 2024 to January 21, 2025**.

The exact date corresponding to each observation should be determined from the `Year` and `DOY` fields rather than from the folder name alone.

---

## 10. Recommended Usage

The dataset can be used for analyzing the spatial and temporal distributions of the ionospheric F2-layer parameters.

### 10.1 NmF2 Distribution

The `NmF2` field can be used to investigate:

- global or regional NmF2 distributions;
- latitudinal variations;
- longitudinal variations;
- seasonal differences;
- day-to-day variations;
- differences between different RO constellations.

### 10.2 hmF2 Distribution

The `hmF2` field can be used to investigate:

- global or regional hmF2 distributions;
- latitudinal variations;
- longitudinal variations;
- seasonal differences;
- day-to-day variations;
- differences between different RO constellations.

### 10.3 Local-Time Dependence

The `LT` field can be used to investigate the local-time dependence of NmF2 and hmF2.

For example, observations can be grouped into local-time intervals such as:

```text
00–02 LT
02–04 LT
04–06 LT
...
22–24 LT
```

This is useful for constructing local-time-dependent spatial distributions.

---

## 11. Reading the Data with Python

The files can be directly read using `pandas`:

```python
import pandas as pd

file = r"summer\2024173_RO.dat"

df = pd.read_csv(
    file,
    sep="\t"
)

print(df.head())
```

The individual variables can then be accessed as:

```python
ro_type = df["RO_Type"]

year = df["Year"]
doy = df["DOY"]

ut = df["hour_UT"]
lt = df["LT"]

lat = df["lat"]
lon = df["lon"]

nmf2 = df["NmF2"]
hmf2 = df["hmF2"]
```

---

## 12. Example: Selecting One RO Constellation

For example, to select Tianmu-1 observations:

```python
tianmu = df[
    df["RO_Type"].str.lower() == "tianmu"
]
```

---

## 13. Example: Local-Time Selection

To select observations between 10:00 and 12:00 LT:

```python
subset = df[
    (df["LT"] >= 10) &
    (df["LT"] < 12)
]
```

This can be used to construct local-time-dependent NmF2 or hmF2 distributions.

---

## 14. Important Notes

1. Each `.dat` file corresponds to **one observation day**.
2. `summer` and `winter` represent the two predefined seasonal periods described above.
3. The winter dataset spans two calendar years.
4. `NmF2` is retained from the original RO data and is not recalculated during this preprocessing step.
5. `hmF2` is retained from the original RO data.
6. Invalid fill values and records containing missing values in the required parameters are removed.
7. `LT` is calculated from UT and longitude using the standard longitude-based conversion described above.
8. The dataset currently includes **Tianmu-1 FY-3 and COSMIC-2** RO observations.
9. The numerical values in the output files are stored with **two decimal places**.

---

## 15. Dataset Purpose

This dataset is intended to support the analysis of the **seasonal and spatial distributions of ionospheric NmF2 and hmF2 derived from RO observations**.

The separation into summer and winter periods facilitates direct comparison of ionospheric morphology under different seasonal conditions and provides a convenient input dataset for subsequent analyses, including:

- global distribution mapping;
- latitude-dependent analysis;
- local-time-dependent analysis;
- seasonal comparison;
- RO constellation comparison;
- statistical characterization of NmF2 and hmF2.