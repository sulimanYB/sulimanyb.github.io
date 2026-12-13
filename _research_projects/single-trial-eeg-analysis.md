---
title: "Single-Trial EEG Analysis Using Independent Component Analysis and Unsupervised Machine Learning"
excerpt: "Development and evaluation of algorithms for extracting and analysing single-trial EEG components using blind source separation, feature engineering, unsupervised clustering and statistical analysis."
collection: research_projects
header:
  teaser: /assets/images/single-trial-eeg-analysis/p300_healthy_participants.png
---

**Research Type:** Postdoctoral Research

**Institution:** Sheffield Hallam University

**Research Programme:** EU-funded BIOPATTERN Project

## Overview

Traditional averaging of electroencephalographic (EEG) recordings can obscure important trial-to-trial variations in brain responses. This research investigated the extraction and analysis of auditory evoked potentials from individual multichannel EEG recordings using independent component analysis (ICA) and unsupervised machine learning.

The study focused on P300 and contingent negative variation (CNV) responses, using simulated data and experimental recordings to evaluate the methodology and investigate differences between healthy participants and patients with Alzheimer's disease.

## Methodology

- Generated synthetic multichannel signals to evaluate algorithm performance under different noise conditions, variable source latencies and changing mixing matrices.
- Applied PCA whitening and evaluated six ICA algorithms, selecting Infomax for single-trial signal decomposition.
- Developed automated artefact rejection using zero-crossing counts and amplitude thresholds.
- Extracted temporal and spatial features, including peak amplitudes, latencies and normalised mixing matrix coefficients.
- Applied two-stage k-means clustering, using the Davies–Bouldin index to select the number of clusters.
- Refined clusters based on polarity, latency and spatial characteristics, reconstructed single-trial signals and performed statistical comparisons using ANOVA.

All analytical procedures were implemented in MATLAB.

![Signal processing and clustering pipeline](/assets/images/single-trial-eeg-analysis/signal_processing_pipeline.png)

*Source: Jervis et al. (2007), Figure 4. © 2007 IOP Publishing Ltd.*

## Personal Contribution

I developed and implemented the signal processing and machine learning algorithms in MATLAB, including synthetic data generation, EEG preprocessing, ICA-based signal decomposition, artefact rejection, feature extraction and two-stage clustering. I also performed signal reconstruction, statistical analysis, data visualisation and interpretation of the results.

The experimental data were collected by a research partner in Romania as part of the collaborative EU-funded BIOPATTERN project.

## Key Findings

- All four simulated signal sources were successfully recovered across six simulation scenarios.
- Single-trial analysis revealed variations in component amplitude, latency and polarity that were obscured by conventional averaging.
- The mean latency of the component associated with the P3b peak was significantly longer in patients with Alzheimer's disease than in healthy participants (381 ms versus 365 ms, ANOVA, p = 0.005).
- The orienting and expectancy components of the CNV were successfully identified.

Although the findings demonstrated potential clinical relevance, the small participant sample and incomplete age and sex matching limited clinical generalisability. The CNV analysis was also limited to a single participant. Further validation would be required to establish diagnostic utility.

![P300 components in healthy participants](/assets/images/single-trial-eeg-analysis/p300_healthy_participants.png)

*Source: Jervis et al. (2007), Figure 12. © 2007 IOP Publishing Ltd.*

![P300 components in Alzheimer's disease patients](/assets/images/single-trial-eeg-analysis/p300_alzheimers_patients.png)

*Source: Jervis et al. (2007), Figure 17. © 2007 IOP Publishing Ltd.*

## Technical Skills

- **Programming:** MATLAB
- **Signal Processing:** Multichannel EEG analysis, time-series analysis, blind source separation, artefact rejection and signal reconstruction.
- **Machine Learning:** PCA, ICA and unsupervised k-means clustering.
- **Feature Engineering:** Temporal and spatial feature extraction, feature normalisation.
- **Algorithm Evaluation:** Synthetic data simulation, comparative algorithm evaluation and Davies–Bouldin index-based cluster selection.
- **Statistical Analysis:** Descriptive statistics, analysis of variance (ANOVA).
- **Data Visualisation:** Signal waveforms, component visualisation and topographical maps.

## Associated Publications

Jervis, B., **Belal, S.**, Camilleri, K., Cassar, T., Bigan, C., Linden, D. E. J., Michalopoulos, K., Zervakis, M., Besleaga, M., Fabri, S. and Muscat, J. (2007). The independent components of auditory P300 and CNV evoked potentials derived from single-trial recordings. *Physiological Measurement*, 28(8), 745–771.

[https://doi.org/10.1088/0967-3334/28/8/001](https://doi.org/10.1088/0967-3334/28/8/001)