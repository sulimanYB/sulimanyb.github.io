---
title: "Single-Trial EEG Analysis Using Independent Component Analysis and Unsupervised Machine Learning"
excerpt: "Development and evaluation of algorithms for extracting and analysing single-trial EEG components using blind source separation, feature engineering, unsupervised clustering and statistical analysis."
collection: research_projects
header:
  teaser: /assets/images/single-trial-eeg-analysis/p300_healthy_participants.png
---

**Research Type:** Postdoctoral Research

**Institutions:** Sheffield Hallam University and Royal Liverpool and Broadgreen University Hospital

**Research Programme:** EU-funded BIOPATTERN Project

## Overview

Traditional averaging of electroencephalographic (EEG) recordings can obscure important trial-to-trial variations in brain responses. This research investigated the extraction and analysis of auditory evoked potentials from individual multichannel EEG recordings using independent component analysis (ICA) and unsupervised machine learning.

The research focused on P300 and contingent negative variation (CNV) responses, using simulated data and experimental recordings to evaluate the methodology. Further analysis investigated the temporal and spatial characteristics of individual EEG components, their underlying electrical sources and their potential as biomarkers for Alzheimer's disease.

## Methodology

- Generated synthetic multichannel signals to evaluate algorithm performance under different noise conditions, variable source latencies and changing mixing matrices.
- Applied PCA whitening and evaluated six ICA algorithms, selecting Infomax for single-trial signal decomposition.
- Developed automated artefact rejection using zero-crossing counts and amplitude thresholds.
- Extracted temporal and spatial features, including peak amplitudes, latencies, normalised mixing matrix coefficients and scalp topographies of back-projected independent components.
- Applied two-stage k-means clustering, using the Davies–Bouldin index to select the number of clusters.
- Refined clusters based on polarity, latency and spatial characteristics, and reconstructed single-trial signals.
- Assessed ICA component stability using repeated bootstrap experiments with random initial conditions.
- Applied statistical hypothesis testing to compare component characteristics between healthy participants and patients with Alzheimer's disease.
- Investigated the underlying electrical sources using Low Resolution Electromagnetic Tomography (LORETA).

The signal processing, machine learning and statistical analysis algorithms were implemented in MATLAB.

![Signal processing and clustering pipeline](/assets/images/single-trial-eeg-analysis/signal_processing_pipeline.png)

*Source: Jervis et al. (2007), Figure 4. © 2007 IOP Publishing Ltd.*

## Personal Contribution

I developed and implemented the signal processing and machine learning algorithms in MATLAB, including synthetic data generation, EEG preprocessing, ICA-based signal decomposition, artefact rejection, temporal and spatial feature extraction and two-stage clustering.

I also performed signal reconstruction, scalp topography analysis, bootstrap-based assessment of ICA component stability, statistical analysis, data visualisation and interpretation of the results.

The experimental data were collected by a research partner in Romania, while LORETA-based electrical source localisation was performed by other research collaborators as part of the EU-funded BIOPATTERN project.

## Key Findings

- All four simulated signal sources were successfully recovered across six simulation scenarios.
- Single-trial analysis revealed variations in component amplitude, latency, polarity and scalp topography that were obscured by conventional averaging.
- The mean latency of the component associated with the P3b peak was significantly longer in patients with Alzheimer's disease than in healthy participants (381 ms versus 365 ms, ANOVA, p = 0.005).
- Further analysis identified statistically significant differences in the latencies of P300-associated components and a shift towards frontal positivity in some components of Alzheimer's disease patients.
- Bootstrap analysis demonstrated amplitude estimation errors of approximately 0.1–7% for components exceeding 1 µV.
- The orienting and expectancy components of the CNV were successfully identified.

Although the findings indicated potential biomarkers for Alzheimer's disease, the small participant sample, incomplete age and sex matching, and variations in medication limited clinical generalisability. The CNV analysis was also limited to a single participant. Independent validation would be required to establish diagnostic performance.

![P300 components in healthy participants](/assets/images/single-trial-eeg-analysis/p300_healthy_participants.png)

*Source: Jervis et al. (2007), Figure 12. © 2007 IOP Publishing Ltd.*

![P300 components in Alzheimer's disease patients](/assets/images/single-trial-eeg-analysis/p300_alzheimers_patients.png)

*Source: Jervis et al. (2007), Figure 17. © 2007 IOP Publishing Ltd.*

## Technical Skills

- **Programming:** MATLAB.
- **Signal Processing:** Multichannel EEG analysis, time-series analysis, blind source separation, artefact rejection and signal reconstruction.
- **Machine Learning:** PCA, ICA and unsupervised k-means clustering.
- **Feature Engineering:** Temporal and spatial feature extraction, feature normalisation and scalp topography analysis.
- **Algorithm Evaluation:** Synthetic data simulation, comparative algorithm evaluation, Davies–Bouldin index-based cluster selection and bootstrap-based stability assessment.
- **Statistical Analysis:** Descriptive statistics, analysis of variance (ANOVA) and statistical hypothesis testing.
- **Data Visualisation:** Signal waveforms, component visualisation and topographical maps.

## Associated Publications

Jervis, B., **Belal, S.**, Camilleri, K., Cassar, T., Bigan, C., Linden, D. E. J., Michalopoulos, K., Zervakis, M., Besleaga, M., Fabri, S. and Muscat, J. (2007). The independent components of auditory P300 and CNV evoked potentials derived from single-trial recordings. *Physiological Measurement*, 28(8), 745–771.

[https://doi.org/10.1088/0967-3334/28/8/001](https://doi.org/10.1088/0967-3334/28/8/001)

Jervis, B. W., **Belal, S.**, Cassar, T., Besleaga, M., Bigan, C., Michalopoulos, K., Zervakis, M., Camilleri, K. and Fabri, S. (2010). Waveform analysis of non-oscillatory independent components in single-trial auditory event-related activity in healthy subjects and Alzheimer's disease patients. *Current Alzheimer Research*, 7(4), 334–347.

[https://doi.org/10.2174/156720510791162412](https://doi.org/10.2174/156720510791162412)