# Sales Data Exploratory Analysis: Finding Business Insights

CS-3703 Artificial Intelligence, Assignment No. 4  
Riphah International University, Sahiwal Campus, BS (AI)  
**Name:** Hadia Rizwan | **Roll No:** F25-BSAI-0017

## Contents
| File | Description |
|---|---|
| `Business_Report.pdf` | Report for company leaders |
| `Superstore_EDA.ipynb` | Inspection, cleaning, calculations and charts |
| `Reflection.pdf` | One analysis choice and its effect |
| `data/superstore_raw.csv` | Original dataset (9,994 rows, 21 columns) |
| `data/superstore_cleaned.csv` | Prepared dataset (9,993 rows, 25 columns) |
| `figures/` | Charts used in the report |

## How to run
```
pip install -r requirements.txt
jupyter notebook Superstore_EDA.ipynb
```

## Data source
Sample Superstore dataset, copy taken from
<https://github.com/yajasarora/Superstore-Sales-Analysis-with-Tableau>

## Main findings
- Furniture has 32% of sales but only 6% of profit.
- Rows with discounts above 20% lost $135,364 in total.
- Texas is third in sales but has the largest loss.

## Google Colab
Open `Superstore_EDA.ipynb` in Google Colab and choose Runtime, then Run all. The dataset is downloaded automatically if the `data` folder is not present.
