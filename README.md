<p align="center"><img src="images/header.svg" alt="Penguins: clustering & dimensionality reduction (unsupervised learning)" width="100%"></p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge) [![nbviewer](https://img.shields.io/badge/view-notebook-E66581?style=for-the-badge&logo=jupyter&logoColor=white)](https://nbviewer.org/github/Aarion90/penguins-clustering-pca/blob/main/notebooks/penguins_clustering_pca.ipynb)

</p>

<h3 align="center">Penguins: clustering & dimensionality reduction (unsupervised learning)</h3>

Can body measurements alone reveal the natural groups of penguins, without using the species labels? And how much of the variation fits in two dimensions?

<table align="center"><tr>
<td align="center" width="25%"><h2>🐧<br>342</h2><sub>penguins, 3 species</sub></td>
<td align="center" width="25%"><h2>🎯<br>0.92</h2><sub>ARI of Ward clusters</sub></td>
<td align="center" width="25%"><h2>🧭<br>88%</h2><sub>variance in 2 PCs</sub></td>
<td align="center" width="25%"><h2>🔬<br>3</h2><sub>clustering algorithms</sub></td>
</tr></table>

**Dataset:** [Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/) (Gorman, Williams & Fraser 2014, CC0), 342 penguins with 4 measurements: bill length, bill depth, flipper length, body mass. The species labels are used **only for evaluation**.

**Topics:** scaling · PCA (explained variance, loadings, biplot) · K-Means (elbow, silhouette, Davies–Bouldin) · hierarchical clustering (Ward/average/complete, dendrogram) · DBSCAN (k-distance plot for eps) · t-SNE · evaluation with the Adjusted Rand Index.

## 📊 Results

| Method | Silhouette | ARI vs true species |
|---|---|---|
| Hierarchical (ward) k=3 | 0.454 | 0.916 |
| Hierarchical (complete) k=3 | 0.452 | 0.895 |
| K-Means k=3 | 0.447 | 0.793 |
| DBSCAN eps=0.6 (noise=45) | 0.496 | 0.763 |
| K-Means k=3 on PCA (2D) | 0.539 | 0.725 |
| K-Means k=2 | 0.532 | 0.655 |
| Hierarchical (average) k=3 | 0.442 | 0.637 |

- **Ward hierarchical clustering recovers the species with ARI 0.92.**
- Two principal components keep **88%** of the variance: PC1 = body size (69%), PC2 = bill shape (19%).

<p align="center"><img src="images/pca_biplot.png" alt="PCA biplot" width="85%"></p>
<p align="center"><img src="images/tsne.png" alt="t-SNE" width="85%"></p>
## 💡 Key findings
- **Gentoo** penguins form a perfectly separated cluster (larger body, shallow bill).
- **Adélie vs Chinstrap** is the hard boundary. They differ mainly in bill length, so the methods that fit elongated clusters (Ward) do best.
- The metrics can disagree: silhouette is highest at k=2 (Gentoo vs the rest), while the real structure has 3 groups. Choosing k needs domain knowledge, not just one score.

## 🗂️ Repository structure
```
data/penguins.csv                         dataset copy
notebooks/penguins_clustering_pca.ipynb   full analysis (executed, with outputs)
images/                                   figures used in this README
results/metrics.json                      clustering metrics
```

## ▶️ Run it

```bash
git clone https://github.com/Aarion90/penguins-clustering-pca.git
cd penguins-clustering-pca
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/penguins_clustering_pca.ipynb
```

<p align="center"><img src="images/footer.svg" width="100%"></p>

<p align="center"><sub>Built while attending the <b>AI Engineering Bootcamp at Big Blue Data Academy</b> — an independent practice project on a public dataset.<br>
Made by <b>Angelos Stavrakoglou</b> · <a href="https://www.linkedin.com/in/angelos-stavrakoglou-768286411">LinkedIn</a> · <a href="https://github.com/Aarion90">more projects</a> · MIT License</sub></p>
