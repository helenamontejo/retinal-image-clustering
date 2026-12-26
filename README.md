# Clustering of retinal images

Machine learning coursework, completed in December 2026. The goal is to group 5,600 macular optical coherence tomography (OCT) images without using any labels, and to check whether the groups make sense.

The clustering does not use the images directly. It uses the embeddings (numeric vectors) extracted from them by three neural networks: ResNet50, ViT-L/16 and Swin Transformer V2.

## Contents

| Notebook | What it does |
|---|---|
| `00_preparation.ipynb` | Computes the PCA and UMAP reductions shared by the other notebooks. |
| `01_kmeans.ipynb` | K-Means. |
| `02_hac.ipynb` | Hierarchical clustering with Ward, average and complete linkage. |
| `03_gmm.ipynb` | Gaussian mixture models. |
| `04_hdbscan_dbscan.ipynb` | HDBSCAN and DBSCAN. |
| `05_conclusions.ipynb` | Comparison of methods, embeddings and reductions. |

The notebooks are in Spanish. Run `00` first and `05` last.

## Results
- In the best configuration of K-Means, hierarchical clustering and Gaussian mixtures, all three embeddings give 8 groups. HDBSCAN gives 8 with ViT and Swin, and 10 with ResNet50.
- Hierarchical clustering is stable (adjusted Rand index of 0.98 to 1.00 on 80 % subsamples) and the three embeddings lead to very similar groups (0.94 to 0.96).
- Reducing dimensions is not essential for hierarchical clustering: with Ward and average linkage the silhouette changes little in most cases. Complete linkage is more sensitive to it.

## Limitations
The groups partly follow the image resolution, which depends on the scanner (normalised mutual information of about 0.6), so device and disease may be mixed. There are no real labels or specialist review to confirm what each group means.

## Data
The images and embeddings are not included because they are course material. The outputs that showed retinal images have been removed from the notebooks. To run them, place the three embedding files (CSV) in `data/` and the images in `data/images/`.

Libraries: pandas, NumPy, scikit-learn, SciPy, umap-learn, Matplotlib, Pillow.
