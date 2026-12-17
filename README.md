# AMCARE-Net Datasets

## Overview

This repository contains datasets and image resources used for research and experimental analysis related to camera-free multimodal recommendation of women's intimate apparel, neckline compatibility, and comfort evaluation.

The repository is organised into four components:

1. AMCARE-Net recommendation dataset
2. Neckline dataset
3. Questionnaire-based comfort dataset
4. Neckline image collection

## Repository Structure

```text
AMCARE-Net-Datasets/
│
├── README.md
│
└── datasets/
    ├── AMCARE-Net_5000.csv
    ├── Neckline Datasets.csv
    ├── Questionnaire_Comfort_82.csv
    └── Neckline Images/
        └── [neckline image files]
```

## 1. AMCARE-Net Recommendation Dataset

**File:** `AMCARE-Net_5000.csv`

- Number of records: 5,000
- Number of attributes: 30
- Task: Six-class bra-category recommendation.

The dataset contains anthropometric, health-related, outfit-related, preference-related, and contextual attributes relevant to personalised bra recommendation.

The dataset was constructed by combining available participant-related anthropometric records, IndiaSize-related data, and additional records generated through sampling and random-generation procedures. Existing bra-category labels were retained where available, while missing labels were assigned using predefined neckline–bra compatibility mappings from the Neckline Compatibility Knowledge Base (NCKB).

The dataset represents a constructed experimental benchmark and should not be interpreted as 5,000 independently recruited participants.

### Target categories

- Balconette
- Full Coverage
- Plunge
- Sports
- Strapless
- T-Shirt

## 2. Neckline Dataset

**File:** `Neckline Datasets.csv`

This file contains neckline-related dataset records associated with the research on neckline classification and bra-category compatibility.

It is maintained separately from the main AMCARE-Net recommendation dataset to support neckline-related data organisation and analysis.

**Source reference:** [IndiaSize Project](https://indiasize.in/)

Further details about the number of records, attributes, annotation procedure, and dataset composition should be documented after verification of the CSV contents.

## 3. Questionnaire-Based Comfort Dataset

**File:** `Questionnaire_Comfort_82.csv`

- Number of responses: 82
- Number of attributes: 20
- Data type: Questionnaire-based responses.

This dataset contains responses relating to bra size, wearer comfort, wearing duration, breathability, support, band and cup fit, discomfort, post-wear comfort, and relevant body-related attributes.

It was analysed separately using Random Forest and Logistic Regression for exploratory comfort-related evaluation.

**Important:** This questionnaire dataset was not used in the training, validation, or testing of the 5,000-record AMCARE-Net recommendation dataset.

## 4. Neckline Images

**Folder:** `Neckline Images/`

This folder contains neckline-related image resources associated with the research.

The images are maintained separately from the CSV datasets to support image organisation, reference, and neckline-related analysis.

Image categories, image counts, annotation details, and any image-to-record mapping should be documented once verified.

## Dataset Usage and Methodological Distinction

The four repository components serve different purposes:

| Component | Intended purpose |
|---|---|
| AMCARE-Net_5000.csv | Six-class bra-category recommendation experiments |
| Neckline Datasets.csv | Neckline-related dataset organisation and analysis |
| Questionnaire_Comfort_82.csv | Separate exploratory comfort-related analysis |
| Neckline Images/ | Neckline image resources |

These resources should not be treated as one merged dataset. In particular, the questionnaire responses were analysed independently and were not used to train or evaluate AMCARE-Net.

## Data Source and Limitations

The main recommendation benchmark combines available anthropometric records, IndiaSize-related data, and generated records. Existing labels were retained where available, and missing labels were assigned using predefined NCKB compatibility mappings.

The benchmark is therefore suitable for documenting and reproducing the specified experimental setup, but its results should not be interpreted as independent clinical validation or proof of real-world wearer satisfaction.

The provenance, permissions, and redistribution conditions of all source records and images should be verified before public distribution.

## Data Use and Sharing

These resources are intended for academic research, experimental analysis, and reproducibility.

Please cite the relevant research work when it becomes publicly available. Do not redistribute third-party or participant-related data without the required permissions, consent, and applicable institutional approvals.

## Repository Contents

This repository currently contains:

- Main AMCARE-Net recommendation dataset.
- Neckline-related CSV dataset.
- Questionnaire-based comfort dataset.
- Neckline image collection.
- Dataset documentation.

