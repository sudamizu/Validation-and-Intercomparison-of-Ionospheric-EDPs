# Filtered RO–Ionosonde Matched Dataset

## 1. Overview

This directory contains quality-controlled and spatially/temporally matched ionospheric parameters derived from **radio occultation (RO)** observations and **ionosonde** measurements.

The dataset is generated from the daily matched RO–Ionosonde files using predefined quality-control criteria. Only matched observations satisfying all quality-control conditions are retained.

The dataset covers the period from:

**DOY 122, 2024 to DOY 120, 2025**

The RO datasets include the following missions/constellations:

- **Tianmu-1**
- **COSMIC-2**
- **FY-3**

Each `.dat` file contains the filtered matched observations for **one day**.

---

## 2. File Naming Convention

The files are named according to the year and day of year (DOY):

```text
YYYYDDD_RO_Ionosonde.dat
```

where:

- `YYYY` = four-digit year
- `DDD` = three-digit day of year

For example:

```text
2024122_RO_Ionosonde.dat
```

represents the filtered RO–Ionosonde matched observations on **DOY 122 of 2024**.

Another example:

```text
2025001_RO_Ionosonde.dat
```

represents the observations on **January 1, 2025**.

---

## 3. Data Format

The files are plain-text `.dat` files with **tab-separated columns**.

The first line contains the column names:

```text
RO_Type    t_RO    t_I    lat_RO    lon_RO    lat_I    lon_I    CS    NmF2_I    hmF2_I    NmF2_RO    hmF2_RO
```

Each subsequent line represents one quality-controlled RO–Ionosonde matched pair.

---

## 4. Variable Description

| Variable | Description | Unit |
|---|---|---|
| `RO_Type` | RO mission/constellation | — |
| `t_RO` | Observation time of the RO profile | — |
| `t_I` | Observation time of the ionosonde measurement | — |
| `lat_RO` | Latitude of the RO observation point | degree |
| `lon_RO` | Longitude of the RO observation point | degree |
| `lat_I` | Latitude of the ionosonde station | degree |
| `lon_I` | Longitude of the ionosonde station | degree |
| `CS` | Quality factor of the ionosonde data | — |
| `NmF2_I` | F2-layer peak electron density from ionosonde | el/cm³ |
| `hmF2_I` | F2-layer peak height from ionosonde | km |
| `NmF2_RO` | F2-layer peak electron density from RO | el/cm³ |
| `hmF2_RO` | F2-layer peak height from RO | km |

### RO_Type

The `RO_Type` field identifies the RO constellation:

```text
tianmu
COSMIC-2
FY
```

---

## 5. Quality-Control Criteria

An observation is retained only when **all** of the following conditions are satisfied.

### 5.1 Ionosonde Quality Factor

The ionosonde quality factor must satisfy:

```text
CS >= 70
```

Profiles with `CS < 70` are excluded.

### 5.2 Temporal Matching

The absolute difference between the RO observation time and ionosonde observation time must be no greater than:

```text
10 minutes
```

That is:

```text
|t_RO - t_I| <= 10 minutes
```

### 5.3 Latitude Matching

The latitude difference between the RO observation point and the ionosonde station must satisfy:

```text
|lat_RO - lat_I| <= 2.5°
```

### 5.4 Longitude Matching

The longitude difference must satisfy:

```text
|lon_RO - lon_I| <= 2.5°
```

### 5.5 hmF2 Range

Both RO and ionosonde `hmF2` values must fall within:

```text
180 km <= hmF2 <= 450 km
```

Specifically:

```text
180 <= hmF2_I <= 450 km
```

and

```text
180 <= hmF2_RO <= 450 km
```

Observations outside this range are excluded.

---

## 6. NmF2 Calculation

### 6.1 Ionosonde NmF2

The ionosonde NmF2 values are calculated from the ionosonde `foF2` parameter.

The relationship used is:

\[
N_{m}F_{2}
=
\left(
\frac{foF2}{8.98}\times1000
\right)^2
\]

where:

- `foF2` is in MHz;
- `NmF2` is obtained in **el/cm³**.

The resulting values are stored in the `NmF2_I` column.

### 6.2 RO NmF2

The RO NmF2 values are converted from the original RO product to **el/cm³** and stored in:

```text
NmF2_RO
```

Therefore, `NmF2_I` and `NmF2_RO` use the **same unit** and can be directly compared.

---

## 7. Numerical Precision

The output numerical values are retained to **two decimal places**.

For example:

```text
NmF2_I    hmF2_I    NmF2_RO    hmF2_RO
1.52      286.31    1.68       291.24
```

The two-decimal representation is intended for convenient storage and subsequent statistical analysis.

---

## 8. Example Record

A typical record may look like:

```text
tianmu    12.3456    12.3512    31.25    121.48    31.86    121.55    85.32    1.52    286.31    1.68    291.24
```

This represents one matched RO–Ionosonde observation satisfying all quality-control criteria.

For this observation:

- the RO constellation is Tianmu-1;
- the RO and ionosonde observations are within the specified temporal window;
- their geographic separation satisfies the latitude and longitude thresholds;
- `CS` is greater than or equal to 70;
- both `hmF2` values are between 180 and 450 km.

---

## 9. Recommended Usage

These files can be used directly for statistical validation and intercomparison between RO-derived and ionosonde-derived ionospheric parameters.

Typical applications include:

### NmF2 validation

Comparison between:

```text
NmF2_RO
```

and

```text
NmF2_I
```

Possible statistical metrics include:

- Mean Bias
- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- Relative Error
- Correlation coefficient
- Coefficient of determination (R²)

### hmF2 validation

Comparison between:

```text
hmF2_RO
```

and

```text
hmF2_I
```

The same statistical metrics can be applied.

### Mission-to-mission comparison

The `RO_Type` field can be used to separately evaluate:

```text
tianmu
COSMIC-2
FY
```

This allows the performance of different RO constellations to be investigated independently.

---

## 10. Reading the Data with Python

The files are tab-separated text files and can be read directly using `pandas`:

```python
import pandas as pd

file = "2024122_RO_Ionosonde.dat"

df = pd.read_csv(
    file,
    sep="\t"
)

print(df.head())
```

The column names can then be accessed directly:

```python
nmf2_ro = df["NmF2_RO"]
nmf2_i = df["NmF2_I"]

hmf2_ro = df["hmF2_RO"]
hmf2_i = df["hmF2_I"]

cs = df["CS"]
```

For example, the NmF2 difference can be calculated as:

```python
df["NmF2_Difference"] = (
    df["NmF2_RO"] - df["NmF2_I"]
)
```

Similarly, the hmF2 difference can be calculated as:

```python
df["hmF2_Difference"] = (
    df["hmF2_RO"] - df["hmF2_I"]
)
```

---


## 11. Important Notes

1. Each file corresponds to **one day** of observations.
2. Only observations satisfying **all quality-control criteria** are included.
3. `NmF2_I` and `NmF2_RO` are both expressed in **el/cm³**.
4. `hmF2_I` and `hmF2_RO` are expressed in **km**.
5. Numerical values in the output files are retained to **two decimal places**.
6. The dataset contains only matched observations that pass the predefined temporal, spatial, quality-factor, and `hmF2` filters.

---

## 12. Dataset Purpose

The primary purpose of this dataset is to provide a standardized set of **quality-controlled, spatially and temporally matched RO–Ionosonde ionospheric parameters** for evaluating the accuracy and consistency of ionospheric electron-density profiles retrieved from different RO missions.

The dataset is particularly suitable for investigating the consistency of:

- `NmF2`
- `hmF2`

between RO and ground-based ionosonde observations, as well as differences among the **Tianmu-1, COSMIC-2, and FY-3** RO missions.