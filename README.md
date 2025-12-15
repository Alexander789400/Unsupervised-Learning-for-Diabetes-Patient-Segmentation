# Unsupervised-Learning-for-Diabetes-Patient-Segmentation
Project Overview :

This project applies unsupervised machine learning techniques to a large-scale diabetes clinical dataset to discover hidden patterns and patient subgroups based on health and lifestyle attributes. The goal is to identify meaningful clusters that can support risk stratification, population health analysis, and data-driven insights without using labeled outcomes.

Dataset Description :

Records: 100,000+ individuals

Type: Clinical & demographic data

Features include:

Age, gender, BMI

Blood glucose level, HbA1c

Hypertension & heart disease indicators

Smoking history

The dataset is unlabeled for clustering purposes and is suitable for exploratory and pattern-discovery tasks.

Unsupervised Models Used :

K-Means Clustering

DBSCAN (Density-Based Spatial Clustering)

All features were standardized prior to clustering.

Clustering Performance :
Algorithm	Silhouette Score ↑	Davies–Bouldin Index ↓
K-Means	0.2534	1.6159
DBSCAN	0.2029	1.9097

Results & Insights :

K-Means outperformed DBSCAN, achieving higher cluster separation and better compactness.

The results indicate moderate but meaningful clustering, suggesting overlapping yet distinguishable patient subgroups.

DBSCAN was less effective due to the high-dimensional and continuous nature of clinical features.

Conclusion :

K-Means clustering proved to be more suitable for segmenting patients in the diabetes dataset. While cluster overlap exists due to shared clinical characteristics, the discovered patterns provide valuable insights into population-level health trends and risk profiles.
