# Blinkit Data Analysis (Python EDA)

Exploratory Data Analysis (EDA) of Blinkit retail sales data (**8,523 rows, 12 columns**) performed in Python using Pandas, NumPy, Matplotlib, and Seaborn.

## Key Performance Indicators (KPIs)
* **Total Sales:** $1,201,681
* **Average Sales:** $141.0
* **Number of Items Sold:** 8,523
* **Average Rating:** 4.0

## Dataset Overview
The dataset (`blinkit_data.csv`) contains transaction-level retail data across 12 fields:
* `Item Fat Content`, `Item Identifier`, `Item Type`, `Item Visibility`, `Item Weight`
* `Outlet Establishment Year`, `Outlet Identifier`, `Outlet Location Type`, `Outlet Size`, `Outlet Type`
* `Sales`, `Rating`

## Project Workflow
1. **Data Inspection:** Loaded CSV data and checked sample records (`head()` / `tail()`), dimensions (`shape`), column names, and data types.
2. **Data Cleaning:** Standardized inconsistent categorical values in `Item Fat Content` (`LF`, `low fat` → `Low Fat`; `reg` → `Regular`).
3. **KPI Calculation:** Computed total sales, average sales per item, total item count, and average customer rating.
4. **Data Visualization (6 Charts):**
   * **Total Sales by Fat Content** — Pie Chart
   * **Total Sales by Item Type** — Sorted Vertical Bar Chart with value labels
   * **Fat Content by Outlet Location Tier** — Grouped Bar Chart
   * **Total Sales by Outlet Establishment Year** — Line Chart with data labels
   * **Sales by Outlet Size** — Pie Chart
   * **Total Sales by Outlet Location Type** — Horizontal Bar Chart (Seaborn)

## Tech Stack
* Python 3
* Pandas & NumPy
* Matplotlib & Seaborn
* Google Colab / Jupyter Notebook

## Repository Structure
* `BlinkitDA.ipynb` — Complete notebook with code, outputs, and visualizations
* `blinkit_data.csv` — Raw dataset
* `README.md` — Project documentation

## How to Run
1. Clone this repository or download `BlinkitDA.ipynb` and `blinkit_data.csv` into the same folder.
2. Ensure `df = pd.read_csv("blinkit_data.csv")` points to the CSV path in your environment.
3. Open `BlinkitDA.ipynb` in Jupyter Notebook or Google Colab and run all cells.

