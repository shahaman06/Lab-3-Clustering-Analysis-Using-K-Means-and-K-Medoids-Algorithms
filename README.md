# Lab 3

## Lab Overview
This lab explores clustering techniques using the Wine Dataset from the `sklearn` Python library. Both K-Means and K-Medoids algorithms are applied to analyze the dataset. The quality of the resulting clusters is evaluated using the **Silhouette Score** and **Adjusted Rand Index (ARI)**. Visualizations help compare cluster formation and the placement of centroids/medoids.

---

## Dataset Preparation
- Loaded the Wine Dataset from `sklearn`.
- Explored the dataset to understand feature distributions and class balance.
- Standardized features using z-score normalization for consistent scaling.

---

## Clustering Implementation

### K-Means
- Number of clusters: 3 (matching the three wine classes).
- Obtained cluster labels using the K-Means algorithm.
- **Evaluation Metrics:**
  - Silhouette Score: `[insert K-Means silhouette score]`
  - Adjusted Rand Index (ARI): `[insert K-Means ARI]`

### K-Medoids
- Number of clusters: 3.
- Obtained cluster labels using the K-Medoids algorithm.
- **Evaluation Metrics:**
  - Silhouette Score: `[insert K-Medoids silhouette score]`
  - Adjusted Rand Index (ARI): `[insert K-Medoids ARI]`

---

## Visualizations
- Reduced the dataset to 2D using PCA for plotting.
- Side-by-side scatter plots were created for both K-Means and K-Medoids clusters.
- Cluster centroids (K-Means) and medoids (K-Medoids) are marked for clarity.

**Insights:**
- K-Means tends to form more spherical clusters.
- K-Medoids is more robust to outliers and can adapt better to irregular cluster shapes.
- Differences in cluster shapes and positioning highlight when each algorithm may be preferable.

---

## Key Observations
- K-Means is generally faster but may be sensitive to outliers.
- K-Medoids is robust to outliers but computationally more intensive.
- Both algorithms can capture the natural grouping of the Wine dataset, with subtle differences in cluster compactness and center placement.

---

## Challenges & Decisions
- Standardization of features was essential for accurate clustering.
- PCA was applied to reduce dimensionality for visualization purposes.
- Evaluation metrics helped objectively compare the cluster quality between K-Means and K-Medoids.

---

## Submission
- This repository includes:
  - `Lab_3_Clustering.ipynb`: Jupyter Notebook with full implementation, plots, and metrics.
  - `README.md`: This file, summarizing lab objectives, methods, results, and observations.
- All screenshots and outputs are part of the Jupyter Notebook itself; no separate screenshot folder is included.
