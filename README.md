# 📊 Pandas Practice Notebook

This repository contains a Jupyter Notebook demonstrating the basics of **Pandas**, a powerful Python library for data manipulation and analysis. It covers fundamental operations on **Series** and **DataFrames**, along with importing/exporting data and performing inspection and transformations.

---

## 🚀 Features Covered

### 1. Series (1D)
- Creating Series with custom indexes
- Accessing elements by label and position

### 2. DataFrame (2D)
- Creating DataFrames from:
  - Dictionaries
  - Lists of lists
- Viewing DataFrames

### 3. Data Import & Export
- Reading data from:
  - CSV
  - Excel
  - JSON
  - SQL
- Exporting data to:
  - CSV
  - Excel
  - JSON

### 4. Basic Data Inspection
- `.head()`, `.tail()`
- `.shape`, `.columns`, `.index`
- `.info()`, `.describe()`

### 5. Column Operations
- Selecting single/multiple columns
- Adding new columns
- Renaming columns
- Dropping columns

### 6. Row Operations
- Selecting rows using `.iloc` and `.loc`

---

## 📂 Example Dataset
The notebook uses sample datasets:
- `students.csv`
- `courses.csv`
- `enrollments.csv`

These demonstrate how to join, filter, and manipulate tabular data.

---

## 🛠 Requirements
- Python 3.x
- Pandas
- Jupyter Notebook

Install dependencies:
```bash
pip install pandas jupyter
