# Customer Segmentation using Machine Learning

## Project Overview

This project performs customer segmentation using Machine Learning clustering techniques to group customers based on purchasing behavior and demographic features.

The project includes:

- Data Loading and Preprocessing
- Customer Profiling
- K-Means Clustering
- Elbow Method Visualization
- PCA Dimensionality Reduction
- Customer Cluster Visualization
- Exporting Segmented Customer Data

---

# Project Structure

```
Customer Segmentation/
│
├── dataset/
│   └── Mall_Customers.csv
│
├── outputs/
│   ├── cluster_summary.csv
│   ├── customer_segments.png
│   ├── elbow_plot.png
│   ├── pca_clusters.png
│   └── segmented_customers.csv
│
├── src/
│   ├── __init__.py
│   ├── clustering.py
│   ├── data_loader.py
│   ├── pca_visualization.py
│   ├── profiling.py
│   └── utils.py
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Features

### Data Preprocessing

- Load customer dataset
- Handle missing values
- Prepare features for clustering

### Customer Segmentation

- Apply K-Means Clustering
- Determine optimal clusters using Elbow Method
- Assign cluster labels

### Visualization

- Elbow Curve Plot
- Customer Cluster Visualization
- PCA 2D Cluster Projection

### Outputs Generated

After execution, the following files are generated:

| File | Description |
|------|------|
| cluster_summary.csv | Cluster statistics |
| segmented_customers.csv | Customer data with cluster labels |
| elbow_plot.png | Elbow method graph |
| customer_segments.png | Cluster visualization |
| pca_clusters.png | PCA cluster projection |

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

# Installation

## Clone Repository

```bash
git clone <repository-url>
cd Customer-Segmentation
```

## Create Virtual Environment

```bash
python -m venv venv
```

Activate Environment:

### Windows

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Run Project

Execute:

```bash
python main.py
```

---

# Dataset

Dataset used:

**Mall Customers Dataset**

Contains features such as:

- Customer ID
- Gender
- Age
- Annual Income
- Spending Score

---

# Machine Learning Workflow

```
Load Dataset
      ↓
Preprocess Data
      ↓
Feature Selection
      ↓
Elbow Method
      ↓
K-Means Clustering
      ↓
PCA Reduction
      ↓
Visualization
      ↓
Export Results
```

---

# Example Output

The project produces:

✓ Customer Segments

✓ Cluster Summary

✓ PCA Visualization

✓ Segmented Dataset Export

---

# Author

Your Name
