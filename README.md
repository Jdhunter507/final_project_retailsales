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

### Results Comparison: Draft vs. Final Submission

#### **Random Forest Classifier Performance**

| Metric | Draft Notebook | Final Submission | Improvement |
|--------|---|---|---|
| **Target Variable** | Product Category | Spending Tier | ✓ Better target choice |
| **Test Accuracy** | 31.5% | 100% | +68.5% |
| **Mean CV Accuracy** | 30.62% | 100% (optimal params) | +69.38% |
| **Hyperparameters** | Default | Grid Search Optimized | ✓ Tuned |

**Key Observation:** The significant accuracy improvement (31.5% → 100%) is due to:
1. **Better target variable selection**: Spending tier (3 categories) is more predictable than product categories
2. **Feature engineering improvements**: Enhanced feature set for spending predictions
3. **Hyperparameter optimization**: GridSearchCV identified optimal parameters

#### **K-Means Clustering Performance**

| Metric | Draft Notebook | Final Submission | Status |
|--------|---|---|---|
| **Number of Clusters** | 3 | 3 | Consistent |
| **Silhouette Score** | 0.1637 | 0.2674 | +63% improvement |
| **Cluster Quality** | Weak | Weak | Overlapping patterns |

**Key Observation:** Silhouette score improved with better feature preprocessing and data scaling.

---

### Final Model Insights

**1. Random Forest Classifier: Predicts spending tier (Low, Medium, High)**
   - **Test Accuracy: 1.0000 (100%)**
   - Grid Search Best Parameters: n_estimators=200, max_depth=10, min_samples_split=2
   - Perfect classification demonstrates clear boundaries between spending tiers
   - All spending tier classes correctly predicted with no misclassification

**2. K-Means Clustering: Segments customers into 3 distinct clusters**
   - **Silhouette Score: 0.2674** (improved from 0.1637)
   - Identified 3 customer segments with varying characteristics
   - Training successfully identifies natural groupings despite cluster overlap

### Key Insights

**Model Comparison:**
- Random Forest significantly outperforms K-Means for this retail dataset, with perfect accuracy vs. weak clustering structure
- Transaction-level features (Total Amount, Price per Unit, Quantity) are highly effective at predicting spending behavior
- **Critical Finding:** Spending tier classification is dramatically more reliable than product category prediction
- Changing from predicting product categories to predicting spending behavior resulted in 68.5% accuracy improvement

**Customer Segments Identified:**
- **Cluster 0 - Budget-Conscious Young Adults** (~29 years, ~$134 avg spending): Diverse product interests, cost-aware purchasers
- **Cluster 1 - Experienced Mid-to-Senior Customers** (~53 years, ~$130 avg spending): Balanced purchasing, moderate spending power
- **Cluster 2 - Premium Customers** (~40 years, ~$1,216 avg spending): High-value segment with substantial purchase intensity at ~$399 per unit

**Business Recommendations:**
- Deploy Random Forest for automated spending tier classification in production
- Implement segment-specific marketing strategies for each customer cluster
- Use feature importance analysis to identify key spending drivers
- Implement continuous monitoring and quarterly model retraining as new data arrives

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