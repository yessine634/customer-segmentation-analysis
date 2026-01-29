# Customer Segmentation Analysis

A machine learning project that segments customers based on their purchasing behavior using unsupervised learning techniques.

## 📊 Project Overview

This project analyzes customer data from a marketing campaign to identify distinct customer segments. By understanding these segments, businesses can tailor their marketing strategies to target specific customer groups more effectively.

## 🔍 Dataset

- **Source:** Marketing Campaign Dataset (`marketing_campaign.csv`)
- **Features Used:**
  - `age` - Customer's age
  - `Income` - Annual income
  - `TotalAmount` - Total spending on products
  - `NumWebPurchases` - Number of purchases made through the web
  - `NumStorePurchases` - Number of purchases made in-store
  - `NumWebVisitsMonth` - Number of website visits per month
  - `Recency` - Days since last purchase

## 🛠️ Techniques Used

- **Data Preprocessing:** Outlier removal using IQR, feature scaling with StandardScaler
- **Clustering:** K-Means clustering with Elbow Method and Silhouette Score analysis
- **Dimensionality Reduction:** PCA (Principal Component Analysis) for visualization

## 📈 Key Findings

### Customer Segments Identified:

| Cluster | Profile | Characteristics |
|---------|---------|-----------------|
| **Cluster 0** | High-Value Customers | High income, high spending, frequent store purchases |
| **Cluster 1** | Budget Customers | Lower income, lower spending, more web browsing |

### PCA Interpretation:
- **PCA1 (Wealth Axis):** Driven by Income, TotalAmount, and Store Purchases
- **PCA2 (Activity Axis):** Driven by Recency and Web Visits

## 📁 Files

- `customer_perso_analysis.ipynb` - Main analysis notebook
- `marketing_campaign.csv` - Dataset

## 🚀 How to Run

1. Clone this repository
2. Install required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn yellowbrick
   ```
3. Open and run `customer_perso_analysis.ipynb`

## 📦 Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- yellowbrick

## 📝 License

This project is open source and available for educational purposes.
