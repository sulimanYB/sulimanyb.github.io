---
title: "Intelligent Clinical Decision Support for Neonatal Intensive Care"
excerpt: "Real-time physiological time-series analysis, fuzzy logic and knowledge-based reasoning for ventilation and oxygenation management in premature infants."
header:
  teaser: /assets/images/neonatal-decision-support/system_interface.png
---

**Research type:** Doctoral Research (PhD)

**Doctoral Research (PhD) | Keele University and Royal Liverpool University Hospital**

## Overview

This doctoral research focused on developing an intelligent clinical decision support system for managing ventilation and oxygenation in premature infants. The system continuously analysed physiological and ventilator data, identified clinically significant trends and generated management recommendations using fuzzy logic and knowledge-based reasoning.

The aim was to support clinical decision-making by automatically interpreting complex physiological time-series data while retaining clinician control over treatment decisions.

## Methodology

The system acquired and analysed 18 physiological and ventilator parameters in real time. Incoming signals were continuously preprocessed to detect artefacts and reduce noise.

A fuzzy trend template fitting approach was developed to recognise temporal patterns in physiological time-series data in real time. The identified trends were interpreted by a knowledge-based decision support engine to generate ventilation and oxygenation management recommendations.

System performance was evaluated using clinical data collected from seven premature infants, comparing the generated recommendations with clinicians' decisions.

![Decision support architecture](/assets/images/neonatal-decision-support/decision_support_architecture.png)

*Source: Belal et al. (2005).*

## Personal Contribution

I designed, developed and implemented the complete clinical decision support system as part of my PhD research. This included real-time data acquisition, signal preprocessing, artefact detection, fuzzy trend template fitting and knowledge-based reasoning.

I developed the software application using LabVIEW, integrated Microsoft Access for data storage and developed dynamic-link libraries (DLLs) in C++ for integration with LabVIEW. I also conducted the experimental evaluation and performance analysis in collaboration with clinical specialists.

![Clinical decision support system interface](/assets/images/neonatal-decision-support/system_interface.png)

*Source: Belal et al. (2005).*

## Key Findings

- Evaluated over 124 hours of clinical monitoring involving seven premature infants.
- Following retrospective review, 93% of system recommendations agreed with clinical decisions.
- Generated 13 early alerts, identifying clinically significant changes an average of 10.3 minutes before clinicians.

The findings demonstrated the potential of real-time intelligent clinical decision support, although further validation with a larger patient population was required.

## Technical Skills

- Real-time data acquisition and processing
- Multivariate time-series analysis
- Digital signal processing
- Temporal pattern recognition
- Fuzzy logic and fuzzy trend modelling
- Knowledge-based reasoning
- Intelligent clinical decision support
- Experimental design and performance evaluation
- LabVIEW, C++ and Microsoft Access
- Software development and system integration

## Associated Publication

Belal, S. Y., Taktak, A. F. G., Nevill, A., & Spencer, A. (2005).

**An intelligent ventilation and oxygenation management system in neonatal intensive care using fuzzy trend template fitting.**

*Physiological Measurement*, 26(4), 555–570.

[DOI](https://doi.org/10.1088/0967-3334/26/4/019) | [Full text on ResearchGate](https://www.researchgate.net/publication/7632719_An_intelligent_ventilation_and_oxygenation_management_system_in_neonatal_intensive_care_using_fuzzy_trend_template_fitting)