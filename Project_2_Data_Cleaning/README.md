# Project 2: Nashville Housing Data Cleaning

## Project Overview
This project focuses on cleaning and preprocessing the Nashville Housing dataset using Python. The objective was to improve data quality, handle duplicate records, investigate missing values, correct data types, and prepare the dataset for further analysis.

## Dataset Information
- Dataset: Nashville Housing Data
- Original Records: 56,636
- Original Columns: 31
- Final Records: 56,533
- Final Columns: 29

## Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Process

1. Loaded and explored the dataset.
2. Examined missing values.
3. Checked for duplicate records.
4. Removed two unnecessary index columns.
5. Investigated missing property information.
6. Removed 103 exact duplicate records.
7. Standardized text columns by removing leading and trailing spaces.
8. Converted Sale Date into datetime format.
9. Corrected numeric data types.
10. Investigated unusually high property sale prices.
11. Validated the cleaned dataset.
12. Exported the cleaned dataset as a CSV file.

## Missing Value Handling

Missing values were investigated rather than automatically replaced or deleted.

Records were retained where essential sales information was available, even when optional property details were missing.

## Final Results

| Metric | Result |
|---|---:|
| Original Records | 56,636 |
| Final Records | 56,533 |
| Duplicate Records Removed | 103 |
| Final Columns | 29 |
| Remaining Duplicate Rows | 0 |

## Project Files

```text
Project_2_Data_Cleaning/
│
├── Dataset/
│   ├── Nashville_Housing_Data.csv
│   └── Nashville_Housing_Cleaned.csv
│
├── Notebook/
│   └── Data_Cleaning.ipynb
│
└── README.md
```

## Conclusion

The Nashville Housing dataset was successfully cleaned using Python and Pandas. Duplicate records were removed, formatting inconsistencies were corrected, data types were standardized, and missing values were investigated.

The final dataset contains 56,533 records and 29 columns, with zero duplicate rows. It is ready for further data analysis and visualization.

## Author
Janhavi Tandalekar