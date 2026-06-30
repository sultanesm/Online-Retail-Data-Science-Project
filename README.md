# Online-Retail-Data-Science-Project

This project is a data science study aimed at analyzing customer behavior using transactional data from an international e-commerce company and developing data-driven business strategies. The project includes data cleaning, feature engineering, exploratory data analysis (EDA), customer segmentation (K-Means), and market basket analysis.

## Research Questions

The project focuses on the following three core questions to generate insights that support business decisions:

**Q1 - Country and Time-Based Sales Patterns:** How is total revenue distributed across countries? Is there seasonality in monthly sales trends?

**Q2 - Customer Segmentation:** How are customers distributed across RFM (Recency, Frequency, Monetary) dimensions, and can they be grouped into meaningful segments using the K-Means algorithm?

**Q3 - Market Basket Analysis:** Which products are most frequently purchased together within the same invoice? (Cross-selling opportunities)

## Dataset Information

**Dataset Name:** Online Retail Dataset

**Source:** UCI Machine Learning Repository (obtained via Kaggle)

**Link:** [Kaggle - Online Retail](https://www.kaggle.com/datasets/vijayuv/onlineretail)

**Content:** Approximately 541,000 transaction records between December 2010 and December 2011.

## Technologies and Libraries Used

The project was developed in Python using the Jupyter Lab environment. The required libraries are listed below:

- pandas - Data manipulation and analysis
- numpy - Mathematical operations
- matplotlib & seaborn - Data visualization
- scikit-learn - Machine learning (K-Means clustering and data scaling)
- itertools - Combination calculations (market basket analysis)

## How to Run the Project

You can follow the steps below to run the project on your own computer:

**1. Clone the Repository:**
```
git clone https://github.com/esmasultanacerbas/Online-Retail-Data-Science-Project.git
cd Online-Retail-Data-Science-Project
```

**2. Install the Required Libraries:**

Run the following command in your terminal or command line to install the required packages:
```
pip install pandas numpy matplotlib seaborn scikit-learn
```

**3. Download the Dataset:**

Download the `Online Retail.csv` (or `OnlineRetail.csv`) file from the Online Retail page on Kaggle.

Place the downloaded CSV file in the root directory of the cloned project folder (the same location as the `.ipynb` file).

**4. Launch Jupyter Notebook:**

Run Jupyter Lab or Notebook in the project directory:
```
jupyter lab
```
or
```
jupyter notebook
```

**5. Run the Code:**

In the browser window that opens, open the `online_retail_project.ipynb` file and run the cells in order to review the analyses.

## Project Outputs and Key Findings

- The vast majority of sales originate from the United Kingdom (UK). A noticeable sales increase (seasonality) was observed in the last quarter of the year, especially in November.
- Using the K-Means clustering algorithm, customers were successfully divided into 4 segments (High-Value, Loyal, At-Risk, Dormant).
- The most frequently co-purchased product pairs were identified, forming the basis for "customers who bought this also bought" recommendation modules.

## License

This project was created for educational purposes and is licensed under the MIT License. The dataset belongs to the UCI Machine Learning Repository and is shared as open source.
