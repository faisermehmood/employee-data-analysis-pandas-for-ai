# Employee Data Analysis with Pandas

A beginner-friendly Python project that explores a real-world employee dataset using **pandas** — covering data loading, inspection, and handling missing values.

---

## Dataset

**File:** `employee.csv`  
**Records:** 20 employees | **Columns:** 8

| Column | Type | Description |
|---|---|---|
| EmployeeID | int | Unique employee identifier |
| Name | object | Employee full name |
| Age | float | Employee age (has missing values) |
| Gender | object | Male / Female |
| City | object | Work city — Dubai, Sharjah, Abu Dhabi (has missing values) |
| Department | object | IT, HR, Sales, Support, Management |
| Salary | float | Monthly salary in AED (has missing values) |
| Purchased | object | Yes / No (has missing values) |

---

## Tasks Covered

| # | Task |
|---|---|
| 1 | Load the CSV file and display the first 5 records |
| 2 | Display the last 3 records |
| 3 | Count total rows and columns |
| 4 | Print all column names |
| 5 | Check the data type of each column |
| 6 | Identify missing values in each column |

---

## Missing Data Summary

```
Age         → 1 missing value
City        → 1 missing value
Salary      → 1 missing value
Purchased   → 3 missing values
```

---

## Getting Started

### Prerequisites

```bash
pip install pandas jupyter
```

### Run the Notebook

```bash
jupyter notebook employee.ipynb
```

---

## Project Structure

```
employees-missingData/
├── employee.csv       # Raw dataset
├── employee.ipynb     # Jupyter notebook with analysis
└── README.md          # Project documentation
```

---

## Key Pandas Concepts Used

- `pd.read_csv()` — load data from CSV
- `df.head()` / `df.tail()` — preview records
- `df.shape` — row and column count
- `df.columns` — list all column names
- `df.dtypes` / `df.info()` — data types and null counts
- `df.isnull().sum()` — count missing values per column
