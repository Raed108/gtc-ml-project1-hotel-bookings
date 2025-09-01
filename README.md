# Hotel Booking Cancellations -- Data Cleaning & Preprocessing

## 📌 Project Objective

The goal of this project is to build a robust **data preprocessing
pipeline** for a hotel booking cancellation prediction model.\
The business problem is that last-minute cancellations significantly
impact hotel profitability.\
Our task is not to build the model, but to prepare the raw data so the
model can succeed.

------------------------------------------------------------------------

## 📂 Dataset Overview

-   Rows: \~119,390
-   Columns: 32 (mixed categorical, numerical, and date types)
-   Target variable: **`is_canceled`** (binary: 1 = canceled, 0 = not
    canceled)

------------------------------------------------------------------------

## 🛠️ Preprocessing Steps

### 1. Import & Initial Inspection

-   Loaded CSV into a Pandas DataFrame.
-   Inspected datatypes, missing values, duplicates, and potential
    outliers.

### 2. Missing Values

-   **children** → imputed with median.\
-   **country** → imputed with most frequent value (mode).\
-   **agent** & **company** → replaced missing with `"None"` (or 0).

### 3. Duplicates

-   Dropped **exact duplicate rows**.

### 4. Outlier Handling

-   Applied **capping (Winsorization)** on unrealistic values:
    -   `adr` capped at 1000.\
    -   `lead_time` capped at 730 days (2 years).\
    -   `stays_in_week_nights` capped at 30, `stays_in_weekend_nights`
        capped at 10.\
    -   `adults` capped at 10, `children` at 5, `babies` at 3.

### 5. Date Formatting

-   Combined `arrival_date_year`, `arrival_date_month`,
    `arrival_date_day_of_month` → **`arrival_date`** (datetime).\
-   Converted `reservation_status_date` → datetime.

### 6. Feature Engineering

-   `total_guests = adults + children + babies`\
-   `total_nights = stays_in_weekend_nights + stays_in_week_nights`\
-   `is_family` → binary flag (1 if children or babies \> 0).

### 7. Encoding Categorical Variables

-   **Low-cardinality features** → One-Hot Encoding (e.g., meal,
    deposit_type, reserved_room_type).\
-   **High-cardinality features** → Frequency encoding (e.g., country,
    agent, company).

### 8. Remove Data Leakage

-   Dropped columns unavailable at prediction time:
    -   `reservation_status`\
    -   `reservation_status_date`

### 9. Train-Test Split

-   Separated `X` (features) and `y` (target = `is_canceled`).\
-   Split into **80% training** and **20% testing**, with stratification
    to preserve class balance.

``` python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```

------------------------------------------------------------------------

## ✅ Final Notes

-   The cleaned dataset is now ready for **feature scaling** and **model
    training**.\
-   Care was taken to avoid **data leakage** and **unrealistic
    values**.\
-   This pipeline ensures reproducibility and scalability for future
    hotel revenue prediction tasks.

------------------------------------------------------------------------

👨‍💻 Author: \Raed Joumaa\
📅 Date: September 2025
