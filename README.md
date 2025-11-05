# MSCS_634_Lab_3 — Clustering Analysis Using K-Means and K-Medoids Algorithms

## Purpose
This lab explores unsupervised clustering on the **Wine** dataset from `scikit-learn`, comparing **K-Means** and **K-Medoids (PAM)**. You will evaluate cluster quality with **Silhouette Score** and compare to ground-truth classes with the **Adjusted Rand Index (ARI)**, and visualize the resulting clusters with marked centroids/medoids.

---

## Results
- **K-Means — Silhouette:** `0.2849`  |  **ARI:** `0.8975`  
- **K-Medoids — Silhouette:** `0.2676`  |  **ARI:** `0.7411`  

**Summary:** K-Means produced slightly better-defined clusters (higher Silhouette and ARI). K-Medoids remains attractive when robustness to outliers or non-Euclidean dissimilarities is desired.

---

## Repository Structure
```
MSCS_634_Lab_3/
├─ MSCS_634_Lab_3.ipynb              # Main Jupyter Notebook (run this)
├─ README.md                         # This file
├─ requirements.txt                  # Python dependencies
├─ images/
│  ├─ wine_kmeans_kmedoids_pca.png   # Comparision image
└─ .gitignore
```

> Note: The image is created when you run the notebook and saved into `images/` automatically.

---

## Quickstart: Clone & Run

### 1) Clone
```bash
git clone https://github.com/nhemani33090/MSCS_634_Lab_3.git
cd MSCS_634_Lab_3
```

### 2) (Optional) Create & activate a virtual environment
```bash
python -m venv .venv

# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

### 3) Install dependencies
```bash
pip install -r requirements.txt
```

### 4) Launch Jupyter and run the notebook
```bash
jupyter notebook
```
Open **MSCS_634_Lab_3.ipynb** and run all cells (Kernel → Restart & Run All).  
This will standardize features (z-score), run K-Means and K-Medoids with `k=3`, compute Silhouette/ARI, and generate the comparison scatter plots under `images/`.

---

## Key Insights
- **Performance:** K-Means achieved higher Silhouette and ARI on this dataset, indicating tighter clusters and better alignment with the ground-truth classes.  
- **Behavioral Differences:** K-Means optimizes within-cluster variance using continuous centroids, while K-Medoids chooses actual data points as representatives, often providing **better robustness to outliers** and supporting **arbitrary distance metrics**.  
- **When to Prefer Which:**  
  - Prefer **K-Means** for spherical, well-separated clusters with minimal outliers and when Euclidean distance is appropriate.  
  - Prefer **K-Medoids** for robustness (e.g., noisy data/outliers) or when you need to use non-Euclidean distances or interpretability of medoids as real samples.

---

## Challenges & Decisions
- **Standardization:** We used z-score scaling to balance feature influence across the 13 chemical variables.  
- **Dimensionality for Plots:** Visualization uses PCA (2D) to project the 13D space. Separation in 2D may appear less distinct than in the full feature space.  
- **Initialization & Stability:** We used `random_state=42` for reproducibility in K-Means initialization and PCA.  
- **K-Medoids Implementation:** If `scikit-learn-extra` is unavailable in your environment, the notebook automatically falls back to a pure-Python PAM implementation that produces equivalent labels and metrics for this lab’s scope.

---


