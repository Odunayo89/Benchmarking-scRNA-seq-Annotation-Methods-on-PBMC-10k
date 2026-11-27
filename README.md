# Benchmarking Single-Cell RNA-seq Annotation Methods (PBMC 10k)

## Overview
Cell-type annotation is a critical bottleneck in single-cell RNA-seq (scRNA-seq) analysis. This project evaluates and benchmarks unsupervised clustering (**Leiden**, **K-means**), **manual marker-gene annotation**, and **automated machine learning annotation (CellTypist)** on the **10x Genomics PBMC 10k** dataset (`12,012` human immune cells across `36,601` genes).

## Key Findings & Visualizations

### UMAP Clustering & Cell-Type Annotation
![UMAP Clustering and Annotation](umap.png)

### Marker Gene Expression Across Clusters
![Cluster Marker Dotplot](dotplot.png)

## Analytical Workflow
1. **Quality Control & Filtering (`Scanpy`):** Filtered low-quality cells (`< 200` detected genes or `> 10%` mitochondrial reads) and lowly expressed genes (`< 3` cells), retaining **4,339 high-confidence cells** and **23,792 genes**.
2. **Normalization & Feature Selection:** Applied library-size normalization (`1e4` target sum), log1p transformation, and selected the top **2,000 highly variable genes (HVGs)**.
3. **Dimensionality Reduction:** Computed Principal Component Analysis (**PCA**) and constructed a k-nearest neighbor graph (`n_neighbors=10`, `n_pcs=20`) for **UMAP** embedding.
4. **Clustering & Differential Expression:** Performed graph-based **Leiden clustering** (`resolution=0.5`) and identified cluster-specific marker genes via the **Wilcoxon rank-sum test** (`results/cluster_markers.csv`).
5. **Annotation & Quantitative Benchmarking:**
   * **Manual Annotation:** Assigned canonical immune cell identities using top differential marker genes (`NEAT1`, `TCF7`, `IL7R`, `CD79A`, `MZB1`, `TCF4`).
   * **Automated ML Annotation (`CellTypist`):** Predicted cell labels using the pre-trained `Immune_All_Low.pkl` model with majority voting over-clustering.
   * **Unsupervised Baseline (`K-means`):** Partitioned PCA embeddings for baseline comparison.
   * **Evaluation Metrics (`Scikit-learn`):** Benchmarked clustering agreement and cluster compactness using **Adjusted Rand Index (ARI)** and **Silhouette Score** (`benchmark_summary.csv`).

## Repository Structure
```text
├── Benchmarking scRNA-seq Annotation Methods on PBMC 10k.ipynb  # Complete Python analysis notebook
├── benchmark_summary.csv      # ARI and Silhouette Score comparison table
├── cluster_markers.csv        # Differential expression marker genes (Wilcoxon test)
├── umap.png                   # UMAP comparing Leiden, manual, and CellTypist labels
├── qc_violin.png              # Quality control violin plots (gene counts & MT%)
├── dotplot.png                # Canonical marker gene expression dotplot
├── heatmap.png                # Top differentially expressed genes heatmap
└── featureplot.png            # UMAP feature plots of key immune markers
```

## Tech Stack
* **Core Analysis:** Python, Scanpy, AnnData, Pandas, NumPy
* **Machine Learning & Metrics:** CellTypist, Scikit-learn (K-Means, Adjusted Rand Index, Silhouette Score)
* **Visualization:** Matplotlib
