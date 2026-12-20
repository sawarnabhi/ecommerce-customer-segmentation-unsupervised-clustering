# 🛒 E-Commerce Customer Segmentation System

## 📌 Project Overview

This project applies **unsupervised machine learning** to segment SmartCart customers into distinct behavioral groups. By analyzing demographic data, spending habits, and purchasing channels, businesses can better understand their customer base and design targeted marketing strategies for each segment.

## 🛠️ Tech Stack & Libraries

| Category | Tools | 
| ----- | ----- | 
| **Data Manipulation** | `pandas`, `numpy` | 
| **Data Visualization** | `matplotlib`, `seaborn` | 
| **Machine Learning** | `scikit-learn` (PCA, StandardScaler, OneHotEncoder, KMeans, AgglomerativeClustering) | 
| **Optimal K Detection** | `kneed` (KneeLocator) | 
| **Environment** | Jupyter Notebook | 

## 🔄 Workflow & Methodology

1. **Data Preprocessing & Cleaning**
   * Handled missing values in the `Income` column using median imputation.
   * Removed extreme outliers (`age >= 100` and `Income >= 600,000`), reducing the dataset from `2,240` to `2,236` records.

2. **Feature Engineering**
   * **`age`**: Derived from `Year_Birth`.
   * **`Tenure_Days`**: Calculated days since `Dt_Customer` joined.
   * **`Total_MntSpending`**: Sum of spending across all product categories (`Wines`, `Fruits`, `Meat`, `Fish`, `Sweets`, `Gold`).
   * **`Total_Children`**: Combined `Kidhome` and `Teenhome`.
   * **Categorical Consolidation**: Simplified `Education` (`UnderGraduate`, `Graduate`, `PostGraduate`) and `Marital_Status` into `Living_With` (`Partner`, `Alone`).

3. **Encoding & Scaling**
   * Applied `OneHotEncoder` to categorical features (`Education`, `Living_With`).
   * Standardized all numerical features using `StandardScaler`.

4. **Dimensionality Reduction (PCA)**
   * Reduced the feature space to **3 Principal Components** using PCA for noise reduction and 3D visualization.

5. **Clustering & Evaluation**
   * Determined the optimal number of clusters (**K = 4**) using the **Elbow Method** (`KneeLocator`) and **Silhouette Score**.
   * Trained and compared both **K-Means Clustering** and **Agglomerative (Hierarchical) Clustering**.
   * Used Agglomerative Clustering labels for final customer profiling.

## 📊 Customer Segments (Cluster Profiles)

Based on the final cluster summary, the customers are grouped into **4 distinct segments**:

| Cluster | Avg. Income | Avg. Spending | Avg. Children | Living Status | Profile Summary | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **0** | ~$39,681 | ~$222 | 1.24 | Partner | **Budget Families** – Lower income and spending, living with a partner and children; prefer web visits over catalog purchases. | 
| **1** | ~$72,808 | ~$1,237 | 0.51 | Partner | **High-Value Couples** – High income and highest overall spending; strong engagement across store, web, and catalog channels. | 
| **2** | ~$36,960 | ~$166 | 1.27 | Alone | **Value-Conscious Singles** – Lowest income and spending, living alone with children; price-sensitive and deal-focused. | 
| **3** | ~$70,723 | ~$1,190 | 0.46 | Alone | **Affluent Singles** – High income and high spending, living alone with fewer children; highest campaign response rate (~32%). | 

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.8+ installed on your system.

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/E-Commerce-Customer-Segmentation-System.git
   cd E-Commerce-Customer-Segmentation-System
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Notebook**
   ```bash
   jupyter notebook
   ```
   Navigate into the `scr/` folder, open `E-commerce_Customer_Segmentation.ipynb`, and run the cells sequentially. The notebook automatically loads the dataset from `../sample data/smartcart_customers.csv`.

## 📂 Project Structure

```text
E-Commerce Customer Segmentation System/
├── sample data/
│   └── smartcart_customers.csv            # Raw dataset
├── scr/
│   └── E-commerce_Customer_Segmentation.ipynb  # Main analysis & clustering notebook
├── customers_segmentation.pdf             # Exported notebook report / documentation
├── requirements.txt                       # Project dependencies
└── README.md                              # Project documentation
```