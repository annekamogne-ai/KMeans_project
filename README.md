#  KMeans Clustering on Financial Data (SCF 2019)

##  Project Overview
In this project, I explore real-world financial data from the 2019 Survey of Consumer Finances (SCF) to identify and analyze credit-challenged households in the United States.

The goal is to segment these households into meaningful subgroups using KMeans clustering, and to provide insights into their financial characteristics.

---

##  Methodology

### 1. Feature Engineering & Dimensionality Reduction
In the first notebook:
- I perform feature selection using trimmed variance
- I apply Principal Component Analysis (PCA) to reduce 5 features into 2 dimensions
- I visualize cluster differences using side-by-side bar charts

---

### 2. Interactive Dashboard
In the second notebook:
- I build an interactive dashboard that allows users to:
  - Choose between trimmed and non-trimmed features
  - Select the number of clusters (K)
  - Visualize how clustering results change dynamically

---

##  Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- Plotly / Dash

---

##  Project Structure
notebook/
├── KMeans_with_multiple_features.ipynb
├── web_application.ipynb
└── data/


---

##  Key Outcomes
- Identification of distinct financial profiles among credit-challenged households
- Visualization of cluster behavior and feature impact
- Interactive tool for exploring clustering results

---

## 🚀 Future Improvements
- Deploy the dashboard as a web application
- Experiment with other clustering methods (e.g., DBSCAN, Hierarchical Clustering)
- Extend analysis to additional financial indicators