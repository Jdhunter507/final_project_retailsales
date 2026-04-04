# Retail Sales Analysis Project

This project analyzes retail sales data to understand customer purchasing behavior and predict product preferences. Using machine learning techniques like K-Means clustering for customer segmentation and Random Forest classification for product category prediction, we aim to provide actionable insights for retail businesses to optimize marketing strategies and inventory management.

## Dataset

- **Source:** [Kaggle - Retail Sales Dataset](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset)
- **Size:** 1,000 rows of synthetic retail transaction data
- **Basic Statistics:**
  - 3 product categories: Beauty, Clothing, Electronics
  - Customer demographics: Age (18-70), Gender (Male/Female)
  - Transaction details: Quantity, Price per Unit, Total Amount
  - No missing values in the dataset

## How to Run the Code

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Dependencies
Install the required packages using pip:
```
pip install pandas scikit-learn matplotlib seaborn numpy
```

### Execution Steps
1. Clone or download this repository
2. Place the dataset file `retail_sales_dataset.csv` in the `data/RetailSalesDataset/` directory
3. Open the Jupyter notebook `retailsales_draft_notebook.ipynb`
4. Run the cells sequentially to execute the analysis

## Current Results Summary

### Models Implemented
1. **Random Forest Classifier**: Predicts product categories based on customer demographics and transaction features
   - Test Accuracy: ~31.5%
   - Cross-validation Mean Accuracy: ~31.5%
   - Training Time: ~0.86 seconds

2. **K-Means Clustering**: Segments customers into 3 clusters based on purchasing behavior
   - Silhouette Score: ~0.16 (indicating weak cluster separation)
   - Training Time: ~0.96 seconds

### Preliminary Performance
The models show moderate performance with room for improvement. The Random Forest classifier performs better than random guessing but has low accuracy, suggesting the need for feature engineering or hyperparameter tuning. K-Means clustering reveals some customer segments but with overlapping clusters, indicating complex purchasing patterns that may require more sophisticated approaches.
- Captures nonlinear relationships in the data

---

## Expected Outcomes
- Clear customer segments with distinct behaviors
- Insights into top-performing product categories
- Predictive model for customer purchase tendencies
- Data-driven recommendations for stakeholders

---

## Tools & Technologies
- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook

---

## Business Impact
This project provides value by:
- Improving **targeted marketing campaigns**
- Enhancing **customer experience**
- Supporting **inventory and product decisions**
- Driving **revenue growth through insights**

---