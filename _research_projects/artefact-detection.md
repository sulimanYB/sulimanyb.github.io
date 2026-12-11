
---
title: "Automatic Artefact Detection in Physiological Signals Using Fuzzy Logic and Machine Learning"
excerpt: "Physiological waveform analysis and automatic artefact detection using knowledge-based fuzzy logic and adaptive neuro-fuzzy machine learning."
header:
  teaser: /assets/images/artefact-detection/waveform_feature_extraction.png
---

**Research type:** Doctoral Research (PhD)  
**Institutions:** Keele University and North Staffordshire Hospital

## Overview

This doctoral research focused on the automatic detection of artefacts in physiological waveforms obtained from pulse oximetry in neonatal and paediatric patients.

The objective was to distinguish valid from distorted waveforms and improve the reliability of oxygen saturation monitoring. Two approaches were investigated: a knowledge-based fuzzy logic classifier and a data-driven adaptive neuro-fuzzy inference system (ANFIS).

The artefact detection algorithms formed part of a broader intelligent clinical decision support system developed for neonatal intensive care.

## Methodology

Plethysmogram recordings were preprocessed using digital Butterworth band-pass filtering and peak/trough detection. Waveform features, including systolic upstroke time, diastolic time and heart rate, were extracted and statistically analysed.

![Waveform feature extraction](/assets/images/artefact-detection/waveform_feature_extraction.png)

*Source: Belal et al. (2001), Physiological Measurement, Figure 5, p. 402.*

Two classification approaches were developed:

- **Knowledge-based fuzzy logic (2001):** A Mamdani fuzzy inference system using manually defined membership functions and rules to classify individual pulses and waveform segments.
- **Adaptive neuro-fuzzy inference system (2002):** A Sugeno-based ANFIS model with data-driven parameter optimisation. A systematic search across 48 model configurations was conducted using ROC analysis and classification threshold optimisation.

Both approaches were evaluated using data from patients not included in model development.

![ANFIS development workflow](/assets/images/artefact-detection/anfis_workflow.png)

*Source: Belal et al. (2002), Artificial Intelligence in Medicine, Figure 5, p. 157.*

## Personal Contribution

I led the research and was responsible for the entire technical workflow, from signal preprocessing and feature extraction to classifier development and performance evaluation.

I developed the waveform annotation software in LabVIEW, designed and implemented both fuzzy logic and neuro-fuzzy classifiers, conducted model optimisation in MATLAB, and performed statistical analysis and interpretation of the results.

I was the first author of both associated peer-reviewed publications.

## Key Findings

- The knowledge-based fuzzy classifier achieved 86% accuracy, 82% sensitivity and 93% specificity across 1,420 waveform segments.
- The ANFIS model achieved an ROC-AUC of 0.92 during model selection and 81% accuracy, 87% sensitivity and 74% specificity on 2,843 independent evaluation segments.
- ANFIS demonstrated significantly higher specificity than conventional threshold-based classification (74% versus 58%, p = 0.008).

Both approaches demonstrated the potential of automatic artefact detection for real-time physiological monitoring.

![Classification threshold optimisation](/assets/images/artefact-detection/threshold_optimisation.png)

*Source: Belal et al. (2002), Artificial Intelligence in Medicine, Figure 7, p. 161.*

## Technical Skills

- Digital signal processing and physiological waveform analysis
- Data preprocessing and signal quality assessment
- Feature extraction and engineering
- Statistical analysis and feature selection
- Fuzzy logic and neuro-fuzzy machine learning (ANFIS)
- Binary classification and hyperparameter optimisation
- ROC analysis and model performance evaluation
- MATLAB and LabVIEW

## Associated Publications

1. Belal, S. Y., Taktak, A. F. G., Nevill, A. J. and Spencer, S. A. (2001). [A fuzzy system for detecting distorted plethysmogram pulses in neonates and paediatric patients](https://www.researchgate.net/publication/11929261_A_fuzzy_system_for_detecting_distorted_plethysmogram_pulses_in_neonates_and_paediatric_patients). *Physiological Measurement*, 22, 397–412.

2. Belal, S. Y., Taktak, A. F. G., Nevill, A. J., Spencer, S. A., Roden, D. and Bevan, S. (2002). [Automatic detection of distorted plethysmogram pulses in neonates and paediatric patients using an adaptive-network-based fuzzy inference system](https://www.sciencedirect.com/science/article/abs/pii/S0933365701000999). *Artificial Intelligence in Medicine*, 24, 149–165.
