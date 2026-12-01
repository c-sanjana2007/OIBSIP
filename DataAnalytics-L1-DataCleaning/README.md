# Data Cleaning and Preprocessing

## Project Overview

This project focuses on cleaning and preprocessing a deliberately messy customer contact dataset using Python, Pandas, and NumPy.

The objective is to identify and handle data quality issues such as missing values, duplicate records, inconsistent formatting, incorrect data types, and invalid dates.

## Dataset Information

- Dataset: `uncleaned_data.csv`
- Original records: 1,000
- Original columns: 6
- Columns: id, full_name, email, phone, address, signup_date

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning Steps

1. Loaded and inspected the original dataset.
2. Generated a data quality report to identify missing values, duplicates, and data type issues.
3. Removed duplicate records.
4. Handled missing text values using an `Unknown` placeholder.
5. Standardized names, email addresses, phone numbers, and text formatting.
6. Converted signup dates into datetime format.
7. Corrected data types, including treating IDs as strings.
8. Checked numeric columns for outliers where applicable.
9. Compared the dataset before and after cleaning.
10. Exported the cleaned dataset as a CSV file.

## Missing Value Handling

Missing values in text columns were replaced with `Unknown` to avoid inventing personal information.

Missing or invalid signup dates were converted to `NaT` and retained because reliable replacement dates were unavailable.

## Final Dataset

- Final records: 1,000
- Final columns: 6
- Missing values in text columns: 0
- Missing signup dates: 98
- ID and text columns: String data type
- Signup date: Datetime data type

## Output Files

- `Customer_Data_Cleaning.ipynb` – Jupyter Notebook containing the complete cleaning process.
- `dataset/uncleaned_data.csv` – Original messy dataset.
- `cleaned_dataset.csv` – Final cleaned dataset.

## Conclusion

The project demonstrates a systematic data cleaning workflow, including data quality assessment, missing value handling, duplicate removal, standardization, date conversion, data type correction, and CSV export.

The final dataset is more consistent and suitable for further analysis.


