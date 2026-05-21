# Spatial Transcriptomics Analysis using Scanpy and Spatial Omics Workflows

Comprehensive spatial transcriptomics and spatial single-cell analysis workflow integrating clustering, dimensionality reduction, spatial coordinate visualisation, and marker gene exploration using Scanpy-based pipelines.

This repository demonstrates analysis strategies commonly applied to Xenium, Visium, MERFISH, and spatially resolved transcriptomic datasets.

---

# Project Overview

This project implements a complete spatial omics analysis workflow using Python and Scanpy. The analysis includes:

* Spatial quality control
* Dimensionality reduction
* Graph-based clustering
* UMAP embedding
* Spatial coordinate mapping
* Marker gene analysis
* Cluster heatmaps
* Spatial cluster visualisation
* Spatial transcriptomic feature exploration

The project combines both transcriptomic and spatial coordinate information to identify biologically meaningful tissue structures and spatially organised cellular populations.

---

# Objectives

Main objectives of this project:

* Process spatial transcriptomics datasets
* Perform clustering of spatial spots/cells
* Visualise clusters in transcriptomic and spatial domains
* Identify cluster-enriched marker genes
* Explore spatial heterogeneity
* Compare molecular and spatial organisation patterns
* Build reproducible Scanpy-based spatial analysis workflows

---

# Repository Structure

```bash
Spatial-Transcriptomics-Analysis/
│
├── notebooks/
│   ├── 01_xenium_analysis.ipynb
│   ├── 03_visium_fluo_analysis.ipynb
│   └── 04_scanpy_spatial_basic.ipynb
│
├── figures/
│   ├── merfish_umap.png
│   ├── merfish_spatial.png
│   ├── spatial_coordinates.png
│   ├── counts.png
│   ├── umap_clusters.png
│   └── cluster_markers.png
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

# Analysis Workflow

# 1. Data Loading and Preprocessing

Spatial transcriptomics datasets were imported into AnnData structures and preprocessed using Scanpy-compatible workflows.

Initial preprocessing included:

* Count matrix loading
* Metadata integration
* Spatial coordinate extraction
* Basic filtering of low-quality observations
* Feature normalisation

---

# 2. Quality Control (QC)

QC metrics assessed:

* Total transcript counts
* Number of detected genes
* Spatial count distributions
* Spot/cell-level heterogeneity

### QC Histograms

The following metrics were visualised:

* Total counts distribution
* Gene count distribution

Included figure:

```bash
figures/counts.png
```

---

# 3. Normalisation and Feature Scaling

Expression matrices were normalised and transformed to stabilise variance across spots/cells.

Typical Scanpy workflow:

```python
sc.pp.normalize_total(adata, target_sum=1e4)
sc.pp.log1p(adata)
sc.pp.scale(adata)
```

---

# 4. Dimensionality Reduction

Principal Component Analysis (PCA) performed to reduce high-dimensional transcriptomic features.

Neighbourhood graph construction performed using:

```python
sc.pp.neighbors(adata)
```

UMAP embedding generated using:

```python
sc.tl.umap(adata)
```

---

# 5. Graph-Based Clustering

Spatial spots/cells clustered using Leiden community detection:

```python
sc.tl.leiden(adata)
```

Distinct spatially organised clusters identified across tissue architecture.

---

# 6. Spatial Coordinate Mapping

Spatial coordinates projected directly onto tissue space to preserve anatomical context.

Spatial plots generated using:

* spot coordinates
* tissue overlays
* cluster-specific spatial localisation

---

# 7. Marker Gene Analysis

Cluster-enriched marker genes identified and visualised using:

* heatmaps
* hierarchical clustering
* cluster expression maps

Marker-based interpretation used to infer biologically distinct spatial populations.

---

# Included Visualisations

# UMAP Cluster Embedding

Transcriptomic cluster separation visualised using UMAP.

```bash
figures/umap_clusters.png
```

---

# Spatial Cluster Mapping

Spatial coordinates coloured by cluster identity.

```bash
figures/merfish_spatial.png
```

```bash
figures/spatial_coordinates.png
```

---

# MERFISH UMAP

MERFISH transcriptomic embedding visualisation.

```bash
figures/merfish_umap.png
```

---

# Cluster Marker Heatmap

Cluster-specific marker expression heatmap with hierarchical clustering.

```bash
figures/cluster_markers.png
```

---

# Quality Control Histograms

Spatial QC metrics visualisation.

```bash
figures/counts.png
```

---

# Key Analytical Components

## Transcriptomic Analysis

* PCA
* UMAP
* Graph construction
* Leiden clustering
* Marker gene identification

---

## Spatial Analysis

* Coordinate mapping
* Tissue-space projection
* Spatial cluster organisation
* Spatial heterogeneity exploration

---

# Tools and Libraries Used

# Core Frameworks

| Tool    | Purpose                                          |
| ------- | ------------------------------------------------ |
| Scanpy  | Single-cell and spatial transcriptomics analysis |
| AnnData | Annotated matrix storage                         |
| NumPy   | Numerical computing                              |
| Pandas  | Data manipulation                                |
| SciPy   | Scientific computing                             |

---

# Spatial Transcriptomics Tools

| Tool                       | Purpose                                             |
| -------------------------- | --------------------------------------------------- |
| Scanpy Spatial API         | Spatial coordinate analysis                         |
| Squidpy                    | Spatial graph analysis and neighbourhood enrichment |
| Xenium workflows           | Spatial single-cell transcriptomics                 |
| Visium workflows           | Spatial spot-based transcriptomics                  |
| MERFISH analysis workflows | Spatial molecular profiling                         |

---

# Machine Learning and Clustering

| Tool          | Purpose               |
| ------------- | --------------------- |
| scikit-learn  | PCA and preprocessing |
| leidenalg     | Leiden clustering     |
| python-igraph | Graph construction    |
| UMAP-learn    | UMAP embeddings       |

---

# Visualisation Libraries

| Tool       | Purpose                   |
| ---------- | ------------------------- |
| Matplotlib | Plotting                  |
| Seaborn    | Statistical visualisation |

---

# Software Environment

| Software      | Version |
| ------------- | ------- |
| Python        | 3.10+   |
| Scanpy        | 1.9+    |
| AnnData       | 0.9+    |
| NumPy         | 1.24+   |
| Pandas        | 1.5+    |
| Matplotlib    | 3.7+    |
| Seaborn       | 0.12+   |
| leidenalg     | 0.10+   |
| python-igraph | 0.10+   |
| Squidpy       | 1.3+    |

---

# Notebooks Included

## 01_xenium_analysis.ipynb

Spatial single-cell transcriptomics analysis workflow using Xenium-style data.

---

## 03_visium_fluo_analysis.ipynb

Visium fluorescence-associated spatial transcriptomics workflow.

---

## 04_scanpy_spatial_basic.ipynb

Core Scanpy spatial transcriptomics workflow including clustering and visualisation.

---

# Installation

Clone repository:

```bash
git clone https://github.com/yourusername/Spatial-Transcriptomics-Analysis.git
cd Spatial-Transcriptomics-Analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# Running the Analysis

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run notebooks sequentially from the `notebooks/` directory.

---

# Biological Insights

This workflow enables:

* Identification of spatially distinct molecular regions
* Exploration of tissue heterogeneity
* Spatial mapping of transcriptomic programs
* Discovery of region-specific marker signatures
* Integrated transcriptomic-spatial interpretation

---

# References

* Wolf FA, Angerer P, Theis FJ. SCANPY: large-scale single-cell gene expression data analysis. Genome Biology (2018).
* Bergenstråhle J et al. Super-resolved spatial transcriptomics by deep data fusion. Nature Biotechnology.
* 10x Genomics Xenium and Visium documentation.
* MERFISH spatial transcriptomics workflows.

---
