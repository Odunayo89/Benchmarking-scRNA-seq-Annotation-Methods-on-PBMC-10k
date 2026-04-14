### Benchmarking scRNA-seq Annotation Methods on PBMC 10k

## Objective
Evaluate how clustering-based, marker-based, and automated annotation approaches compare in single-cell RNA-seq analysis.

## Dataset
PBMC 10k dataset from 10x Genomics (~10,000 human immune cells)

## Workflow
- QC and filtering  
- Normalization and log transformation  
- PCA and UMAP  
- Leiden clustering  
- Manual marker-based annotation  
- Automated annotation with CellTypist  
- K-means clustering  
- Benchmarking using ARI and silhouette score  

## Key Outputs
- UMAP with Leiden clusters  
- UMAP with manual labels  
- UMAP with CellTypist labels  
- Benchmark summary table  

## Why it matters
This project demonstrates scRNA-seq preprocessing, annotation, clustering, and benchmarking workflows relevant to computational genomics and AI/ML applications in transcriptomics.
