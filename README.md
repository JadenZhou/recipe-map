# FlavorVerse: Unsupervised Clustering of Recipes Using Ingredients

This project explores whether meaningful culinary structure can be discovered directly 
from ingredient lists using unsupervised learning techniques. Recipes are represented 
with TF–IDF ingredient features, reduced using PCA and UMAP, and clustered using 
k-means and hierarchical agglomerative clustering. The resulting groups reveal strong 
alignment with real-world cuisines (e.g., Indian, East Asian, Mexican, Mediterranean) 
and distinct ingredient profiles.

This repository contains all notebooks, figures, and materials needed to reproduce 
the analysis presented in the final project report.

---

## Repository Structure

```yaml
.
├── data/
│ ├── raw/ # place raw dataset here (see instructions below)
│ └── processed/ # intermediate files
├── figures/ # generated plots saved by notebooks
├── notebooks/ # main analysis notebooks (01–04)
├── proposal.pdf # original project proposal
└── requirements.txt # Python dependencies
```

Large datasets (e.g., raw recipes, TF–IDF matrices, PCA/UMAP embeddings) are **not included** 
in this repository per project requirements.

---

## Downloading the Dataset (Required Step)

This project uses the **Recipe Ingredients Dataset** from Kaggle:

**https://www.kaggle.com/datasets/kaggle/recipe-ingredients-dataset**

Download, then save `train.json` as:
```yaml
data/raw/recipes.json
```

This file is required to run **Notebook 01**, which performs preprocessing and TF–IDF construction.

---

## Installation

Create a Python environment and install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project
Run notebooks in order:

### Notebook 01 — Preprocessing + TF–IDF
- Load recipes.json
- Clean + normalize ingredients 
- Build TF–IDF matrix
- Save processed data

### Notebook 02 — Embeddings (PCA + UMAP)
- PCA (100D)
- UMAP-10D and UMAP-2D embeddings
- Save embeddings

### Notebook 03 — Clustering Experiments
- k-means sweeps (PCA + UMAP-10D)
- silhouette + inertia evaluation
- HAC on PCA subset
- Select final model

### Notebook 04 — Cluster Analysis
- UMAP visualizations
- Cuisine distributions
- Ingredient grids
- Save final cluster labels