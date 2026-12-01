---
title: "Antarctic Penguin Clustering"
excerpt: "Unsupervised learning using PCA and K-means clustering."
category: "Machine Learning"
header:
  teaser: /assets/images/antarctic-penguin-clustering/kmeans_clustering.png
---

## Project Overview

An unsupervised machine learning project to identify groups of
Antarctic penguins based on their physical characteristics and sex.

## Dataset

- 344 original observations.
- Four numerical features and one categorical feature.
- 332 observations retained after data cleaning.

## Methodology

- Data cleaning and outlier removal.
- Categorical encoding and feature standardisation.
- Principal Component Analysis (PCA).
- Cluster selection using the elbow method.
- K-means clustering and cluster profiling.

## Elbow Method

![Elbow Method](/assets/images/antarctic-penguin-clustering/elbow_method.png)

## Clustering Results

![K-means Clustering](/assets/images/antarctic-penguin-clustering/kmeans_clustering.png)

## Key Findings

- Reduced five features to three principal components.
- Retained 94.61% of the original variance.
- Identified four clusters with distinct physical characteristics.
- Each cluster consisted exclusively of male or female penguins.

Without species labels, the clusters cannot be confirmed as
distinct penguin species.

## Technologies

Python, Pandas, NumPy, Scikit-learn, Matplotlib and Seaborn.

## GitHub Repository

[View source code](https://github.com/sulimanYB/Clustering_antarctic_penguin_species)