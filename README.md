# Supermarket Sales Analysis

## 1. Introduction

This project explores supermarket transaction data using Python in
Google Colab. It focuses on understanding sales performance across
product lines and cities, and comparing sales generated through
different payment methods. The analysis uses Pandas for data handling
and Matplotlib for visualizations.

## 2. Problem Statement

The project investigates the following question:

**What patterns can be identified in supermarket sales across product
lines, cities, and payment methods?**

Understanding these patterns can help describe which product categories
and cities generate higher sales and how sales are distributed across
payment methods.

## 3. Objectives

-   Load and inspect the supermarket sales dataset.
-   Check data quality, including missing values, duplicate records, and
    negative numeric values.
-   Prepare the date information for analysis by extracting the month
    and day of the week.
-   Calculate total sales by product line.
-   Compare average sales across cities.
-   Examine the distribution of sales by payment method.
-   Present the results using charts and summary findings.

## 4. Dataset Description and Source

The project uses the Supermarket Sales dataset, commonly distributed
through Kaggle.

-   **Dataset source:** [Kaggle -- Supermarket
    Sales](https://www.kaggle.com/datasets/aungpyaeap/supermarket-sales)
-   **Number of records:** 1,000 rows.
-   **Original dataset columns:** 17.
-   **Final processed dataset columns:** 19.
-   **Date coverage:** January 1, 2019 to March 30, 2019.

The dataset contains transaction details such as invoice ID, branch,
city, customer type, gender, product line, unit price, quantity, tax,
sales, date, time, payment method, cost of goods sold (COGS), gross
margin percentage, gross income, and customer rating. The processed file
also includes two derived fields: `Month` and `Day`.

### Project Files

- `README.md` — project documentation.
- `SuperMarket Analysis.csv` — original input dataset (1,000 rows and 17 columns).
- `Supermarket_Sales_Analysis.ipynb` — Google Colab notebook containing the analysis.
- `Supermarket_Sales_Final.csv` — processed dataset (1,000 rows and 19 columns).

## 5. Data Cleaning and Analysis

The following steps are implemented in the Google Colab notebook:

1.  **Import and load data:** Import Pandas and load the CSV file into a
    DataFrame.
2.  **Inspect the dataset:** Display the dataset shape, column
    information, data types, and descriptive statistics.
3.  **Check missing values:** Count missing values in each column. The
    inspected dataset contains no missing values.
4.  **Check duplicates:** Count duplicate rows. No duplicate rows were
    found.
5.  **Check negative numeric values:** Review numeric columns for
    negative values. No negative values were found.
6.  **Convert dates:** Convert the `Date` column to datetime format.
7.  **Create date features:** Extract `Month` from the date and create
    `Day` containing the weekday name.
8.  **Analyze product lines:** Group the data by `Product line` and
    calculate the sum of `Sales`.
9.  **Analyze cities:** Group the data by `City` and calculate the
    average `Sales`.
10. **Analyze payment methods:** Group sales by `Payment` and visualize
    each payment method's share of total sales.
11. **Visualize and save:** Create a bar chart for sales by product
    line, a bar chart for average sales by city, and a pie chart for
    sales by payment method. Save the processed dataset as
    `Supermarket_Sales_Final.csv`.

No rows were removed during the documented cleaning checks because the
inspected data had no missing values, duplicate rows, or negative
numeric values.

## 6. Key Findings

The notebook reports the following findings:

-   **Product lines:** Food and beverages recorded the highest total
    sales (**56,144.84**), while Health and beauty recorded the lowest
    (**49,193.74**).
-   **Cities:** Naypyitaw had the highest average sales (**337.10**),
    followed by Mandalay (**319.87**) and Yangon (**312.35**).
-   **Payment methods:** Cash represented the largest share of sales
    (**34.7%**), followed by Ewallet (**34.1%**) and Credit card
    (**31.2%**).
-   **Overall:** Sales varied across product lines and cities, while the
    three payment methods contributed relatively similar shares of total
    sales.

## 7. Limitations

-   The analysis is descriptive and is based on the available
    transaction records; it does not predict future sales.
-   The dataset covers only three months (January--March 2019), so it
    may not represent current or long-term sales patterns.
-   The analysis focuses on product line, city, and payment method. It
    does not provide a detailed investigation of every available
    variable.
-   The findings describe the dataset and do not establish the reasons
    behind differences in sales.

## 8. Team Contributions

The project was completed collaboratively by the following five team members:

1. **Shatha:** Loaded and explored the dataset in Google Colab, performed data cleaning and analysis, created the three visualizations, documented the key findings, and provided the notebook and CSV files.
2. **Rawan:** Created the project's GitHub repository, uploaded the Google Colab notebook and CSV dataset, organized the project files, and checked that the files were accessible.
3. **Rama:** Prepared this README documentation, including the project description, problem statement, objectives, dataset source, data cleaning and analysis process, findings, limitations, and instructions for running the project.
4. **Reema:** Prepared the project PowerPoint presentation, covering the introduction and problem, objectives, dataset, data preparation, visualizations and findings, limitations, and conclusion.
5. **Jana:** Reviewed the project requirements and documentation, checked that the limitations and conclusion were included, gathered the team members' contributions, verified the Colab and GitHub links, and coordinated the final presentation and submission.

## 9. Instructions to Run the Project

1. Download `Supermarket_Sales_Analysis.ipynb` and `SuperMarket Analysis.csv` from the GitHub repository.
2. Open [Google Colab](https://colab.research.google.com/) and select **File → Upload notebook** to open the downloaded notebook. Alternatively, open the [project notebook in Google Colab](https://colab.research.google.com/drive/1un6k2JrhjX-ZTolpcYtF49Ezh_8thWeU?usp=sharing).
3. Open the Files panel in Colab and upload the original dataset, `SuperMarket Analysis.csv`.
4. Ensure that the uploaded file name matches the path in the notebook's first code cell: `/content/SuperMarket Analysis.csv`.
5. Select **Runtime → Run all** to execute the existing notebook cells in order.
6. Review the dataset inspection, cleaning checks, aggregated results, and three visualizations.
7. The final cell generates `Supermarket_Sales_Final.csv`. Download it from the Files panel if needed.

**Note:** Use the original 17-column dataset as the input. The 19-column final dataset is the output. Colab session files may need to be uploaded again after a runtime reset.
