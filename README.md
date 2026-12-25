# NYC-Car-Crashes
Using classification models to predict car accident injuries. NYC Open Source Data, 85,560 crashes in 2025. For CS 7910 - Analytics Project I, Fall 2026. 

# NYC Motor Vehicle Collisions, 2025

* **Goal:** describe 2025 NYC crashes and classify crash outcomes with machine learning.
* **Study period:** January 1 to December 31, 2025.
* **Two research questions** (below), each with one **dependent variable** (the outcome to predict) and its **independent variables** (what the prediction can use).
* This notebook includes descriptive analysis and Part 4: machine learning classification.

## Research questions and variables

### Question 1: Where and when do crashes injure people?

* **Unit:** one crash (85,560 rows).
* **Dependent variable:** `any_injury` = 1 if anyone in the crash was injured or killed, else 0.
* **Type of model:** classification (yes/no).

| Independent variable | Column | Kind |
|---|---|---|
| Hour of the day | `crash_hour` | number, 0 to 23 |
| Day of the week | `day_of_week` | category |
| Season, month | `season`, `month_num` | category |
| Borough | `borough` | category |
| First vehicle's type | `vehicle_type_code1` | category |
| Contributing factor | `contributing_factor_vehicle_1` | category |
| People involved | `person_records` | number |
| Pedestrian, cyclist, child involved | `pedestrians_involved`, `cyclists_involved`, `children_involved` | number |
| Neighborhood income, poverty, car ownership, population | `median_income`, `poverty_rate`, `no_vehicle_rate`, `population` (from the crash's census tract) | number |

**Left out (leakage, part of the outcome):** every injured or killed count (`number_of_persons_injured`, `number_of_pedestrians_killed`, `injured_people`, `killed_people`, ...).

### Question 2: Who is most affected: when is a pedestrian or cyclist hurt?

* **Unit:** one crash (85,560 rows).
* **Dependent variable:** `vulnerable_hurt` = 1 if a pedestrian or cyclist was injured or killed, else 0.
* **Type of model:** classification (yes/no).
* **Independent variables:** the same as Question 1 (time, season, borough, vehicle, cause, neighborhood), **except** the ones below.

**Left out (leakage):**
* `pedestrians_involved` and `cyclists_involved`: when neither is involved, the outcome is always 0; when one is, it is 94% yes. They give away the answer.
* `vehicle_type_code1` = "Bike" (or e-bike): it almost always means a cyclist was involved (88% yes); group it or leave it out.
* every injured or killed count.

**Data sources**

| Source | Provides | How it joins |
|---|---|---|
| [NYC Motor Vehicle Collisions: Crashes](https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95) | one row per crash: date, time, location, injuries, deaths | main table |
| [NYC Motor Vehicle Collisions: Person](https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Person/f55k-p6yu) | every person involved: type, age, injury | summed per crash, then joined on `collision_id` |
| US Census ACS 2024 5-year estimates | tract population, income, poverty, households without a car | joined on the 11-digit tract GEOID |
| NYC 2020 census tracts | tract boundaries | crashes placed in tracts by latitude and longitude |

**Notebook map**

| Part | Section | Step |
|---|---|---|
| | | Research questions and variables (top of the notebook) |
| 1 | 1 to 3 | Crash and person data, merged |
| 1 | 4 | Data preparation (seasons, ages) |
| 1 | 5 to 7 | Census data and crashes matched to census tracts (neighborhood measures for each crash) |
| 2 | 8 | Descriptive statistics |
| 2 | 9 | Histograms |
| 2 | 10 | The dependent variables (outcomes to predict later) |
| 3 | 11 | Question 1: where and when do crashes injure people? |
| 3 | 12 | Question 2: who is most affected? |
| 3 | 13 | Notes and limitations |

* **Part 1** downloads and prepares the data (about 285 MB, about 20 minutes the first time) and saves the prepared tables; later runs reuse the saved files.
* **Part 2** starts from the saved tables (about 1 minute). See the *Start here* cell.

| Part | Section | Step |
|---|---|---|
| 4 | 14–19 | Classification, tuning, predictive evaluation, importance, group audit and summary |

Run Part 4 after Section 10 (where `crash_model` is created), or after all descriptive sections.
