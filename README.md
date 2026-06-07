# Clinical Trials Data Analysis

This project demonstrates the fundamental processes of Data Analysis, specifically focusing on **Data Wrangling** (Accessing and Cleaning Data) and **Exploratory Data Analysis (EDA)** using a clinical trials dataset.

## Overview

The dataset contains records for 500 patients, of which 350 participated in a clinical trial testing a new oral insulin drug, **Auralin**, against a popular injectable insulin, **Novodra**. The project aims to process raw, messy data into a clean, tidy format suitable for analysis to determine if Auralin is as effective as Novodra.

## Data Analysis Process

This project follows a structured data analysis framework:

1.  **Asking Questions**: Understanding the goals of the clinical trial and the metrics for success (e.g., HbA1c levels, adverse reactions).
2.  **Data Wrangling**:
    *   **Gathering Data**: Reading multiple CSV files into Pandas DataFrames.
    *   **Assessing Data**: Identifying issues with data quality (dirty data) and tidiness (messy data) both manually and programmatically.
    *   **Cleaning Data**: Fixing the identified issues (handling missing values, correcting data types, dealing with duplicates, and restructuring tables to meet tidy data principles).
3.  **Exploratory Data Analysis (EDA)**: (Upcoming) Analyzing the cleaned data to find patterns and relationships.
4.  **Drawing Conclusions**: (Upcoming) Evaluating whether Auralin is noninferior to Novodra based on HbA1c changes.
5.  **Communicating Results**: (Upcoming) Sharing the findings through visualizations and summaries.

## Datasets

The project uses the following datasets:

*   `patients.csv`: Demographic and physical information about the patients.
*   `treatments.csv`: Details about the insulin dosages and HbA1c levels at the start and end of the trial.
*   `treatments_cut.csv`: Additional treatment data that needs to be combined with the main treatments table.
*   `adverse_reactions.csv`: Records of adverse side effects experienced by patients during the trial.

## Key Learnings & Skills

*   **Pandas & NumPy**: Extensive use of Python libraries for data manipulation.
*   **Data Assessment**: Using `.head()`, `.info()`, `.describe()`, `.isnull()`, and `.duplicated()` to find anomalies.
*   **Data Quality vs. Tidiness**: Distinguishing between structural issues (e.g., columns containing multiple variables) and content issues (e.g., inaccurate or missing records).
*   **Regular Expressions (Regex)**: Extracting structured information (phones and emails) from messy text columns.
*   **Tidy Data Principles**: Reshaping DataFrames using `pd.melt()` and `pd.concat()` to ensure each variable forms a column and each observation forms a row.

## Getting Started

1.  Clone the repository.
2.  Ensure you have Python installed along with `pandas`, `numpy`, and `openpyxl`.
3.  Open the Jupyter Notebook (`session_28_data_accessing_and_cleaning.ipynb`) to follow along with the data wrangling steps.