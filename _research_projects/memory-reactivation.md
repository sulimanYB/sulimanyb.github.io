---
title: "Detecting Memory Reactivation During Sleep Using Machine Learning"
excerpt: "Development of a machine learning methodology to detect memory reactivation during sleep using EEG signal processing and pattern recognition."
header:
  teaser: /assets/images/memory-reactivation/classification_pipeline.png
---

**Postdoctoral Research | University of Manchester and Cardiff University**

## Overview

Memory reactivation during sleep plays an important role in learning and memory consolidation. However, detecting this activity in human brain recordings is challenging due to weak, noisy and temporally unpredictable signals.

This research developed a machine learning approach to identify memory reactivation from EEG recordings, using classifiers trained on brain activity recorded during wakefulness and subsequently applied to sleep data.

![Experimental design](/assets/images/memory-reactivation/experimental_design.png)

*Figure 1. Experimental design.*

## Methodology

EEG recordings from 16 channels were collected during wakefulness and sleep. The machine learning pipeline consisted of five main stages:

- **Preprocessing:** EEG segmentation, artefact removal and normalisation.
- **Feature extraction:** 1,344 time-domain, spectral and wavelet-based features per trial.
- **Feature selection:** Joint mutual information and wrapper-based feature selection.
- **Classification:** Participant-specific linear discriminant classifiers and sliding-window classification.
- **Validation:** Cross-validation, held-out evaluation and statistical permutation testing.

![Machine learning pipeline](/assets/images/memory-reactivation/classification_pipeline.png)

*Figure 2. Machine learning classification pipeline.*

## Personal Contribution

I designed and implemented the complete machine learning pipeline, including EEG preprocessing, feature extraction, feature selection, classification and statistical validation.

I developed a sliding-window classification and voting strategy to address the unpredictable timing of memory reactivation during sleep.

I was also responsible for programming the experimental task in MATLAB, analysing the data and writing the research paper as first author. Experimental protocol design and EEG data collection were undertaken by other members of the research team.

## Key Findings

- Classification was significantly above chance in all 15 participants during slow-wave sleep and in 5 of 14 participants during N2 sleep.
- Wavelet-based features were the most frequently selected for memory-related EEG classification.
- Classification performance declined with repeated memory stimulation during slow-wave sleep.
- Control experiments supported the interpretation that the classifier detected memory-related activity rather than simply distinguishing auditory stimuli.

![Classification results](/assets/images/memory-reactivation/classification_results.png)

*Figure 3. Classification performance across experimental conditions.*

## Technical Skills

MATLAB · Machine Learning · EEG Signal Processing · Time-Series Analysis · Feature Engineering · Feature Selection · Statistical Analysis · Experimental Validation

## Publication

Belal, S., et al. (2018). Identification of memory reactivation during sleep by EEG classification. *NeuroImage*, 176, 203–214.

[Read the full publication](https://doi.org/10.1016/j.neuroimage.2018.04.029)

*Figures reproduced from Belal et al. (2018) under the [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/).*