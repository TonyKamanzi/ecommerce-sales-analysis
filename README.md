# E-commerce Sales Analysis

## Project Overview

An exploratory data analysis and customer segmentation project using the **UCI Online Retail dataset**. The project investigates sales performance, product trends, geographical revenue distribution, and customer purchasing behaviour to identify actionable business insights.

## Objectives

- Clean and prepare raw retail transaction data.
- Analyse revenue and transaction trends over time.
- Identify top-performing products and countries.
- Segment customers using RFM (Recency, Frequency, Monetary) analysis.
- Investigate customer revenue concentration using Pareto analysis.
- Develop data-driven business recommendations.

## Dataset

**Source:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset contains 541,909 transactions from a UK-based online retailer between December 2010 and December 2011.

## Data Cleaning

The cleaning process included:

- Removing 5,268 duplicate records.
- Handling missing customer identifiers.
- Separating cancelled invoices and negative-quantity adjustments.
- Identifying zero-price and invalid records.
- Excluding non-merchandise transactions from product sales analysis.
- Calculating revenue using quantity multiplied by unit price.

The final merchandise sales dataset contained **522,540 records**, representing approximately **£10.25 million** in merchandise revenue.

Records without customer IDs were retained for general sales analysis but excluded from customer-level segmentation.

## Exploratory Data Analysis

The analysis covered:

- Monthly revenue and transaction trends.
- Monthly revenue growth.
- Top 10 products by revenue.
- Top 10 products by quantity sold.
- Revenue distribution by country.

### Key Findings

- November 2011 recorded the highest monthly merchandise revenue.
- The Regency Cakestand 3 Tier was the highest-revenue product.
- Paper Craft, Little Birdie had the highest quantity sold.
- The United Kingdom generated approximately 85.1% of merchandise revenue.
- December 2011 results represent only the first nine days of the month.

## Customer Segmentation (RFM)

RFM analysis was performed using:

- **Recency:** How recently a customer purchased.
- **Frequency:** How many distinct invoices a customer placed.
- **Monetary:** How much revenue a customer generated.

A custom scoring approach was used to classify customers into five segments.

| Segment | Customers | Revenue Share |
|---|---:|---:|
| Champions | 1,296 | 72.70% |
| Others | 1,605 | 9.37% |
| Loyal Customers | 570 | 9.12% |
| Potential Loyalists | 731 | 6.05% |
| At Risk | 132 | 2.75% |

The analysis identified 4,334 customers with known customer IDs.

## Pareto Analysis

Customer revenue was ranked from highest to lowest to examine revenue concentration.

Key findings:

- The top 10 customers contributed approximately 16.09% of identified-customer revenue.
- Approximately 26% of identified customers generated 80% of identified-customer revenue.

This highlights the importance of retaining high-value customers while continuing to develop the wider customer base.

## Business Recommendations

1. **Retain Champions:** Introduce loyalty rewards, exclusive offers, and personalised experiences.
2. **Develop Loyal Customers:** Use cross-selling and complementary product recommendations.
3. **Encourage Potential Loyalists:** Offer incentives that encourage repeat purchases.
4. **Reactivate At-Risk Customers:** Use targeted campaigns to bring inactive customers back.
5. **Explore International Markets:** Investigate opportunities to grow sales outside the UK.
6. **Improve Customer Retention:** Develop strategies that increase repeat purchases across all customer segments.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- ucimlrepo
- Git and GitHub

## Project Structure

```text
ecommerce-sales-analysis/
├── notebooks/
│   └── sales_analysis.ipynb
├── src/
│   └── data_cleaning.py
├── outputs/
│   └── figures/
├── requirements.txt
├── README.md
└── .gitignore
```

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd ecommerce-sales-analysis
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/sales_analysis.ipynb` to explore the analysis.

## Limitations

- The dataset covers a limited historical period.
- Approximately 25% of paid transaction records have missing customer IDs, limiting customer-level analysis.
- December 2011 is incomplete.
- RFM segment definitions use custom project-specific thresholds.
- Merchandise revenue excludes certain non-merchandise transaction categories and should not be interpreted as official accounting revenue.

## Author

Developed as a practical data analysis portfolio project.