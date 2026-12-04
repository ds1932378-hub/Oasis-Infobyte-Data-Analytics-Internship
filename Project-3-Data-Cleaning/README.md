
# Oasis Infobyte – Task 3: Data Cleaning

## Project Overview
This project focuses on cleaning and preprocessing a Cafe Sales dataset using Python.

## Dataset
- Original records: 10,000
- Columns: 8
- Final cleaned records: 9,540

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Key Cleaning Activities
- Identified missing values and invalid placeholders.
- Handled missing numerical and categorical values.
- Converted transaction dates to datetime.
- Removed 460 rows with missing or invalid dates.
- Standardised categorical values.
- Checked and removed duplicate records (none found).
- Detected outliers using the IQR method.
- Retained 259 valid high-value transactions.
- Corrected column data types.

## Before and After Results

| Metric | Before | After |
|---|---:|---:|
| Rows | 10,000 | 9,540 |
| Columns | 8 | 8 |
| Missing cells | 10,082 | 0 |
| Duplicate rows | 0 | 0 |
| Duplicate IDs | 0 | 0 |

## Project Files
- `Oasis_Infobyte_Task_3_Data_Cleaning.ipynb` – Complete cleaning workflow.
- `Cafe_Sales_Cleaned.csv` – Final cleaned dataset.

## Conclusion
Successfully cleaned the Cafe Sales dataset and prepared it for further data analysis.
