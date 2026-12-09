---
title: "Antarctic Penguin Clustering"
excerpt: "Exploring penguin groupings using PCA and K-means."
category: "Machine Learning"
header:
  teaser: /assets/images/antarctic-penguin-clustering/kmeans_clustering.png
---

## Overview

Using PCA and K-means to identify groups of Antarctic penguins
based on their physical measurements and sex.

## Data Preparation

The original dataset contains 344 observations and five features.
After removing missing values and invalid measurements and
correcting the categorical data, 332 observations remained.

The features were standardised before applying PCA, which reduced
the five features to three principal components while retaining
94.61% of the variance.

## Elbow Method

I selected four clusters because the reduction in inertia becomes
less pronounced beyond this point.

![Elbow Method](/assets/images/antarctic-penguin-clustering/elbow_method.png)

## Clustering Results

K-means was fitted using all three principal components.
The plot below shows the first two.

![K-means Clustering](/assets/images/antarctic-penguin-clustering/kmeans_clustering.png)

The clusters differed in their physical measurements, particularly
body mass and flipper length. Each cluster contained exclusively
male or female penguins, suggesting that sex strongly influenced
the clustering.

Without species labels, it is not possible to determine whether
the clusters correspond to different species.

## GitHub Repository

[View source code](https://github.com/sulimanYB/Antarctic-Penguin-Clustering)