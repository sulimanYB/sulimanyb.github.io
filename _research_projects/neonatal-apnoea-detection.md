---
title: "Automatic Detection of Neonatal Apnoea Using Time-Series Analysis and Machine Learning"
excerpt: "Development and evaluation of automated event detection algorithms using multivariate physiological time series, signal processing, unsupervised clustering and artificial neural networks."
collection: research_projects
header:
  teaser: /assets/images/neonatal-apnoea-detection/neural_network_architecture.png
---

**Research Type:** Postdoctoral Research

**Institutions:** The University of Manchester and Saint Mary's Hospital, Manchester

## Overview

This research investigated the automatic detection of neonatal apnoea using heart rate, respiratory rate and oxygen saturation time series. Conventional threshold-based monitoring methods often suffer from poor specificity and sensitivity to measurement artefacts.

Approximately 2,426 hours of physiological data collected from 54 neonates were analysed. The research combined signal processing, statistical analysis and machine learning to develop and evaluate three detection approaches. An expert-assisted data labelling procedure using unsupervised clustering was also developed to address the practical difficulties of manually annotating large clinical datasets.

## Methodology

Eight features, including signal slopes, pairwise correlations, Shannon entropy and event duration, were extracted from candidate events. K-means clustering, optimised using the Davies–Bouldin index, supported clinical expert-assisted data labelling.

![K-means clustering results](/assets/images/neonatal-apnoea-detection/clustering_results.png)

Three detection approaches were developed:

- **CUSUM-based detection:** Statistical change-point detection combined with entropy features and feed-forward neural networks.
- **Correlation-based detection:** Moving-window correlation analysis combined with principal component analysis (PCA) and neural networks.
- **Derivative-based detection:** Signal gradient analysis, threshold optimisation and median filtering.

![Neural network architecture](/assets/images/neonatal-apnoea-detection/neural_network_architecture.png)

Detector parameters were optimised using the Nelder–Mead simplex algorithm to maximise ROC-AUC. Neural network architectures and training parameters were systematically investigated. Performance was assessed using a separate detector evaluation dataset.

## Personal Contribution

I designed and implemented the complete data analysis and event detection pipeline in MATLAB, including data preparation, exploratory analysis, signal preprocessing, feature extraction and clustering. I developed the expert-assisted data labelling procedure, with clinical interpretation provided by a clinical collaborator.

I developed all three detection approaches, designed and trained the neural networks, optimised algorithm parameters and evaluated classification performance. I also designed the experiments, prepared the figures and wrote both research publications.

## Key Findings

- K-means clustering supported expert-assisted labelling, resulting in 98 accepted apnoea events from 104 candidates.
- Incorporating entropy features into the CUSUM-based neural network improved both sensitivity and specificity.
- The derivative-based detector outperformed the neural network approaches, achieving 100% sensitivity, 96.19% specificity, 96.79% accuracy and a ROC-AUC of 0.9809 on the separate detector evaluation dataset.
- The CUSUM and correlation-based approaches supported real-time processing, whereas the derivative-based detector required retrospective analysis.

![ROC curves for the CUSUM and entropy-based neural network detector](/assets/images/neonatal-apnoea-detection/roc_curves.png)

Potential selection bias in the data labelling procedure was acknowledged, and prospective clinical validation remained necessary.

*Figures reproduced from Belal et al. (2011), Physiological Measurement, 32(5), 523–542. © 2011 Institute of Physics and Engineering in Medicine.*

## Technical Skills

- **Data Analysis:** Multivariate time-series analysis, exploratory data analysis and statistical analysis.
- **Signal Processing:** Digital filtering, frequency spectrum analysis and change-point detection.
- **Feature Engineering:** Robust linear fitting, correlation analysis and entropy-based features.
- **Machine Learning:** K-means clustering, artificial neural networks and PCA.
- **Optimisation:** Nelder–Mead simplex algorithm and hyperparameter tuning.
- **Model Evaluation:** ROC-AUC, sensitivity, specificity and accuracy.
- **Programming:** MATLAB.

## Associated Publications

- **Belal, S. Y.**, Emmerson, A. J. and Beatty, P. C. W. (2011). Automatic detection of apnoea of prematurity. *Physiological Measurement*, 32(5), 523–542. [DOI: 10.1088/0967-3334/32/5/003](https://doi.org/10.1088/0967-3334/32/5/003).

- **Belal, S. Y.**, Emmerson, A. and Beatty, P. C. W. (2010). Automatic detection of incidents of simultaneous cardiac and respiratory deceleration, and apnoea in preterm infants. *BIOSIGNAL 2010 — Analysis of Biomedical Signals and Images*, 20, 459–466.
