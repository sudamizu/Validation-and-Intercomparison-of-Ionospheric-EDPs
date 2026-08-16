# Daily GNSS System Performance Metrics

## 1. Overview

This directory contains daily statistical evaluation results of radio occultation (RO) observations for different GNSS navigation systems.

The statistics are organized by:

- RO constellation
- Year
- Day of Year (DOY)
- GNSS system
- Statistical metric

The RO constellations included in this dataset are:

- **Tianmu-1**
- **FY-3**
- **COSMIC-2**

The evaluated GNSS systems are:

- **GPS**
- **BDS**
- **GLO**
- **GAL**
- **ALL**

where `ALL` represents the combined results from all available GNSS systems.

The statistical metrics included in the dataset are:

- **MD**
- **RMSE**

Both metrics are expressed in **TECU**.

---

## 2. File Naming Convention

The files follow the naming convention:

```text
[RO constellation]_SYS_YYYYDDD_YYYYDDD_[metric]_neq.dat
```

where:

- `[RO constellation]` = RO constellation
- `SYS` = system-level GNSS statistics
- `YYYYDDD` = starting year and DOY
- `YYYYDDD` = ending year and DOY
- `[metric]` = statistical metric
- `neq` = identifier used by the original processing workflow

For example:

```text
tianmu_SYS_2024122_2025120_md_neq.dat
```

represents the daily **MD** results for Tianmu-1 from **2024 DOY 122 to 2025 DOY 120**.

Similarly:

```text
cosmic2_SYS_2024122_2025120_rmse_neq.dat
```

represents the daily **RMSE** results for COSMIC-2 over the same period.

> **Note:** The exact capitalization of the RO constellation name and metric in filenames should follow the actual filenames in this directory.

---

## 3. Available Metrics

Two statistical metrics are provided.

### 3.1 MD

The `md` files contain the daily Mean Deviation (MD) value of the evaluated parameter for each GNSS system.

The unit is:

```text
TECU
```

### 3.2 RMSE

The `rmse` files contain the daily Root Mean Square Error (RMSE) for each GNSS system.

The unit is:

```text
TECU
```


---

## 4. Data Format

Each file is a fixed-width formatted text file, where each column is defined by a fixed character length.

The header is:

```text
year    doy    GPS    BDS    GLO    GAL    ALL
```

Each row represents the statistical result for one day.

For example:

```text
year    doy    GPS     BDS     GLO     GAL     ALL
2024    122     6.8293  6.7870  6.9154  6.7381  6.8181
2024    123     7.0922  6.9673  6.7832  7.0367  6.9709
```

---

## 5. Variable Description

| Variable | Description | Unit |
|---|---|---|
| `year` | Calendar year | — |
| `doy` | Day of year | — |
| `GPS` | Daily statistical result for GPS | TECU |
| `BDS` | Daily statistical result for BeiDou (BDS) | TECU |
| `GLO` | Daily statistical result for GLONASS (GLO) | TECU |
| `GAL` | Daily statistical result for Galileo (GAL) | TECU |
| `ALL` | Daily statistical result using all available GNSS systems | TECU |

---

## 6. GNSS System Definitions

### GPS

`GPS` represents the statistical result obtained from GPS observations.

### BDS

`BDS` represents the statistical result obtained from BeiDou Navigation Satellite System observations.

### GLO

`GLO` represents the statistical result obtained from GLONASS observations.

### GAL

`GAL` represents the statistical result obtained from Galileo observations.

### ALL

`ALL` represents the statistical result obtained by considering all available GNSS systems together.

The `ALL` value should therefore be treated as a combined-system result rather than as an additional independent GNSS constellation.

---

## 7. Daily Organization

The data are organized on a daily basis.

For example:

```text
2024    122
```

represents:

**2024, DOY 122**

and:

```text
2025    001
```

represents:

**2025, DOY 001**

The DOY field ranges from 1 to 365 or 366 depending on the year.

The filename specifies the overall temporal coverage, while the `year` and `doy` columns specify the exact date associated with each individual record.

---

## 8. Temporal Coverage

The current dataset covers:

```text
2024 DOY 122
        to
2025 DOY 120
```

This corresponds to the same overall analysis period used in the associated RO evaluation dataset.

The daily records allow temporal variations in the statistical metrics to be examined throughout the analysis period.

---

## 9. Example Interpretation

Consider the following record:

```text
2024    122    6.8293    6.7870    6.9154    6.7381    6.8181
```

If this record comes from a `md` file, it means that on **2024 DOY 122**:

- GPS: **6.8293 TECU**
- BDS: **6.7870 TECU**
- GLO: **6.9154 TECU**
- GAL: **6.7381 TECU**
- ALL: **6.8181 TECU**

If the same record comes from an `rmse` file, the corresponding values represent the **daily RMSE** for each GNSS system.

Therefore, the meaning of the numerical values depends on whether the file is a `md` or `rmse` file.

---

## 10. Reading the Data with Python

The files can be directly loaded using `pandas`:

```python
import pandas as pd

file = "tianmu-1_SYS_2024122_2025120_md_neq.dat"

df = pd.read_csv(
    file,
    sep="\t"
)

print(df.head())
```

The individual GNSS system results can then be accessed using:

```python
gps = df["GPS"]
bds = df["BDS"]
glo = df["GLO"]
gal = df["GAL"]
all_systems = df["ALL"]
```

The corresponding date information is available from:

```python
year = df["year"]
doy = df["doy"]
```

---

## 11. Comparing GNSS Systems

The data can be used to compare the statistical performance of different GNSS systems.

For example:

```python
systems = ["GPS", "BDS", "GLO", "GAL", "ALL"]

md_values = df[systems].md()

print(md_values)
```

This calculates the average value over the entire analysis period for each GNSS system.

Similarly, the temporal evolution of a particular system can be examined using:

```python
gps_series = df[
    ["year", "doy", "GPS"]
]
```

---

## 12. Mean and RMSE Files

For each RO constellation, the `md` and `rmse` files should be considered as complementary datasets.

For example:

```text
tianmu_SYS_2024122_2025120_md_neq.dat
tianmu_SYS_2024122_2025120_rmse_neq.dat
```

The first file provides the daily mean values, while the second provides the daily RMSE values.

The same structure applies to:

```text
FY
cosmic2
```

---

## 13. RO Constellations

The dataset contains statistical results for three RO constellations:

| RO Constellation | Description |
|---|---|
| `tianmu1` | Tianmu-1 radio occultation constellation |
| `FY` | FY-3 radio occultation observations |
| `cosmic2` | COSMIC-2 radio occultation constellation |

The same statistical framework is applied independently to each constellation, allowing their performance to be compared.

---

## 14. Recommended Applications

These daily system-level statistics can be used for:

- evaluating the performance of different GNSS systems;
- comparing GPS, BDS, GLONASS, and Galileo;
- comparing different RO constellations;
- investigating temporal variations in RO-derived products;
- identifying periods with increased statistical errors;
- analyzing the overall performance of the combined GNSS system;
- calculating seasonal or long-term statistics.

The data are particularly suitable for generating time-series plots of daily MD and RMSE values.

---

## 15. Important Notes

1. Each row represents **one day** of statistical results.
2. `year` and `doy` uniquely identify the observation day.
3. `GPS`, `BDS`, `GLO`, `GAL`, and `ALL` represent different GNSS-system results.
4. `ALL` represents the combined result of all available GNSS systems.
5. `md` files contain **MD** values.
6. `rmse` files contain **RMSE** values.
7. Both metrics are expressed in **TECU**.
8. The filename indicates the RO constellation and overall analysis period.
9. The exact physical definition of the evaluated quantity and the reference product should be interpreted according to the corresponding processing methodology or associated scientific documentation.
10. Missing or unavailable daily results may appear as empty or missing values in the corresponding files.

