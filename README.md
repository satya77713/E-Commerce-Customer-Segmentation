#  E-Commerce Customer Segmentation & Recommendation Analysis

## Project Overview

This project analyzes e-commerce customer purchasing behavior using Machine Learning techniques. It applies RFM (Recency, Frequency, Monetary) analysis and K-Means clustering to identify different customer segments.

It also implements a basic product recommendation system using cosine similarity to recommend products based on the purchasing behavior of similar customers.

## Objectives

- Analyze customer purchasing patterns.
- Perform data cleaning and exploratory data analysis.
- Calculate Recency, Frequency, and Monetary values.
- Identify customer segments using K-Means clustering.
- Determine the optimal number of clusters using the Elbow Method and Silhouette Score.
- Visualize customer segments.
- Build a product recommendation system using cosine similarity.
- Generate actionable business recommendations.

## Dataset

**Dataset Name:** UCI Online Retail Dataset

**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)

**Download:** [Online Retail Dataset ZIP](https://archive.ics.uci.edu/static/public/352/online+retail.zip)

The dataset contains online retail transaction records with information such as:

- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

After downloading and extracting the ZIP file, place `Online Retail.xlsx` in the project directory.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Joblib
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Cleaning
- Load the Online Retail dataset.
- Remove duplicate records.
- Handle missing customer IDs.
- Remove cancelled transactions.
- Remove invalid quantities and prices.
- Convert date columns into datetime format.
- Calculate total transaction amount.

### 2. Exploratory Data Analysis
- Analyze total revenue.
- Identify top-selling products.
- Analyze monthly sales trends.
- Explore customer purchasing behavior.

### 3. RFM Analysis

Calculate three important customer metrics:

- **Recency:** Number of days since the customer's last purchase.
- **Frequency:** Number of unique transactions made by the customer.
- **Monetary:** Total amount spent by the customer.

### 4. Data Preprocessing
- Apply log transformation to RFM features.
- Standardize features using StandardScaler.

### 5. Customer Segmentation
- Apply K-Means clustering.
- Use the Elbow Method to analyze cluster numbers.
- Evaluate clustering using Silhouette Score.
- Assign meaningful customer segment names based on RFM behavior.

Example segments:

- Champions
- Regular Customers
- Occasional Buyers
- At-Risk Customers
- Other Customers

### 6. Data Visualization
- Customer segmentation scatter plot.
- Customer count by segment.
- PCA-based two-dimensional cluster visualization.
- Elbow Method graph.
- Silhouette Score graph.

### 7. Product Recommendation System

Build a basic collaborative-filtering recommendation system using:

- Customer-product purchase matrix.
- Cosine similarity.
- Nearest Neighbors algorithm.

The system recommends products purchased by similar customers while excluding products already purchased by the selected customer.

### 8. Business Recommendations

Provide marketing recommendations based on customer segments, such as:

- Champions: VIP rewards and loyalty benefits.
- Regular Customers: Repeat-purchase offers and product bundles.
- Occasional Buyers: Discounts and promotional campaigns.
- At-Risk Customers: Re-engagement campaigns and personalized offers.

## Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl joblib jupyter
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/satya77713/E-Commerce-Customer-Segmentation-Recommendation.git
```

2. Open the project folder:

```bash
cd E-Commerce-Customer-Segmentation-Recommendation
```

3. Download the UCI Online Retail dataset.

4. Extract the dataset and place `Online Retail.xlsx` in the project folder.

5. Launch Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `E_Commerce_Customer_Segmentation.ipynb`.

7. Run all notebook cells sequentially.

## Project Structure

```text
E-Commerce-Customer-Segmentation-Recommendation/
│
├── Online Retail.xlsx
├── E_Commerce_Customer_Segmentation.ipynb
├── Customer_Segmentation_Results.csv
├── Customer_RFM_Analysis.csv
├── kmeans_customer_model.pkl
├── rfm_scaler.pkl
├── product_recommender.pkl
├── requirements.txt
└── README.md
```

*Note: The CSV and model files are generated when the notebook runs successfully. Upload only the files that you have actually generated.*

## Expected Outcomes

- Identification of meaningful customer segments.
- Understanding of customer purchasing behavior.
- Visualization of customer groups.
- Product recommendations based on similar customer purchases.
- Business insights to support customer retention and marketing strategies.

## Future Improvements

- Develop an interactive customer segmentation dashboard.
- Implement advanced recommendation algorithms.
- Add real-time customer purchase analysis.
- Improve recommendations using product descriptions and customer preferences.
- Deploy the model as a web application.

## Author

**Satya Aravind**

GitHub: [satya77713](https://github.com/satya77713)

---

If you find this project useful, consider giving the repository a star!
