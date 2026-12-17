# AMCARE-Net Datasets

## Overview

This repository contains the datasets associated with the research study:

**A Camera-Free Multimodal Framework for Personalized Bra Recommendation Using Health-Related Attributes and Outfit Compatibility**

Two separate datasets are provided for the recommendation benchmark and exploratory comfort-related evaluation.

## Dataset 1: AMCARE-Net Recommendation Dataset

**File:** `datasets/AMCARE-Net_5000.csv`

- Records: 5,000
- Attributes: 30
- Recommendation classes: 6
- Purpose: Training, validation and testing of the AMCARE-Net recommendation framework.

The dataset includes anthropometric measurements, health-related attributes, outfit characteristics, user preferences, neckline information and recommendation-related variables.

### Data Sources and Provenance

The benchmark combines available participant-related anthropometric records, IndiaSize-related data and additional records generated through sampling and random-generation procedures. Existing bra-category labels were retained wherever available, while missing labels were assigned using predefined neckline–bra compatibility relationships from the Neckline Compatibility Knowledge Base (NCKB).

The official IndiaSize project website is available at:

https://indiasize.in/

The benchmark is a constructed experimental dataset and does not represent 5,000 independently recruited participants.

## Dataset 2: Exploratory Comfort Questionnaire Dataset

**File:** `datasets/Questionnaire_Comfort_82.csv`

- Responses: 82
- Attributes: 20
- Purpose: Exploratory comfort-related analysis.

The questionnaire dataset contains information concerning current bra size, comfort, wear duration, breathability, support, band fit, cup fit, discomfort, post-wear comfort and body-related characteristics.

This dataset was analysed separately using conventional classification methods. It was not included in the AMCARE-Net recommendation benchmark or used for training, validation or testing of AMCARE-Net.

## Important Methodological Distinction

The two datasets represent separate experimental components:

1. The 5,000-record dataset evaluates six-class bra-category recommendation.
2. The 82-response questionnaire dataset supports an exploratory analysis of comfort-related attributes.

The questionnaire results should not be interpreted as direct validation of the complete AMCARE-Net recommendation pipeline or evidence of improved wearing comfort.

## Limitations

The recommendation benchmark includes knowledge-based label assignments through NCKB. Therefore, predictive performance represents agreement with the constructed labels rather than independent evidence of real-world fitting suitability or user satisfaction.

The questionnaire dataset is exploratory and limited in size. Its findings should not be interpreted as representative of the wider population.

## Intended Use

These datasets are intended for academic research and experimental evaluation of personalized intimate-apparel recommendation and comfort-related analysis.

Please consider the documented data provenance, limitations, and applicable data-sharing permissions before reusing either dataset.

## Citation

Please cite the associated research article:

Sharma, C. S., and Srinivasan, K. A Camera-Free Multimodal Framework for Personalized Bra Recommendation Using Health-Related Attributes and Outfit Compatibility. IEEE Access.

## Contact

Please refer to the corresponding author details in the associated research publication.
