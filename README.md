# Shill Bidding Detection with Clustering

Coursework for the **Machine Learning and Data Mining** module of my MSc Data Science at the University of Salford (September–December 2024).

**Question:** without using the labels, can clustering separate **shill bidders** (people who place fake bids to push up the price) from normal bidders in online auctions?

**Data:** the Shill Bidding dataset from the UCI Machine Learning Repository: 6,321 bidder–auction records with behaviour features such as bidder tendency, bidding ratio, successive outbidding, last bidding and winning ratio. The dataset has a `Class` label (675 shill records, 5,646 normal), which I left out of training and only used afterwards to check the clusters.

## Approach

1. **Exploration:** pair plots, a correlation heatmap and the class balance.
2. **Preparation:** dropped the ID columns and the label, then standardised the features.
3. **K-Means:** used the elbow method (WCSS for 1–10 clusters) to choose **3 clusters**.
4. **Agglomerative clustering:** Ward linkage, with a dendrogram to check the structure.
5. **Visualisation:** plotted both sets of clusters on the first two principal components (PCA).

## Results

| Method | Silhouette score | Cluster that captured the shill bidders |
|---|---|---|
| K-Means (k = 3) | 0.25 | One cluster was **79% shill bidders**; the other two were under 1.5% |
| Agglomerative (Ward, 3 clusters) | 0.21 | One cluster was **65% shill bidders**; the other two were under 2% |

Even without the labels, both methods produced one cluster made up mostly of shill bidders. K-Means gave the cleaner separation. The silhouette scores are modest, so the clusters overlap. These results would work well for **flagging bidders for review**, not as a final decision.

## Files

- `clustering.ipynb`: the full workflow

## Tech stack

Python · pandas · scikit-learn (K-Means, agglomerative clustering, PCA, silhouette score) · SciPy (dendrogram) · Matplotlib · Seaborn
