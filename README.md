# AMCARE-Net Datasets

## Overview

This repository provides two datasets developed for research and experimental analysis in personalized women's intimate-apparel recommendation and comfort evaluation.

The repository contains:
1. A structured benchmark dataset for multimodal bra-category recommendation.
2. A questionnaire dataset for exploratory comfort-related analysis.

---

## Dataset 1: AMCARE-Net Recommendation Dataset

**File:** `datasets/AMCARE-Net_5000.csv`

### Dataset Information

- **Number of records:** 5,000
- **Number of attributes:** 30
- **Recommendation categories:** 6
- **Format:** CSV
- **Purpose:** Training, validation and testing of a multimodal bra-category recommendation framework.

### Data Attributes

The dataset contains five broad information groups:

1. **Anthropometric attributes:** Body measurements and body-shape characteristics.
2. **Health-related attributes:** Support requirements, posture-related information and other comfort-related characteristics.
3. **Outfit attributes:** Neckline and garment-related characteristics.
4. **Preference attributes:** User preferences related to bra styles and features.
5. **Contextual attributes:** Context-related information associated with apparel selection.

### Recommendation Categories

The target variable includes six bra categories:

- Balconette
- Full Coverage
- Plunge
- Sports
- Strapless
- T-Shirt

### Data Sources and Provenance

The benchmark combines available participant-related anthropometric records, IndiaSize-related data and additional records generated through sampling and random-generation procedures.

The official IndiaSize project website is available at:

https://indiasize.in/

Existing bra-category labels were retained wherever available. Missing bra-category labels were assigned using predefined neckline–bra compatibility relationships from the Neckline Compatibility Knowledge Base (NCKB).

The benchmark is a constructed experimental dataset and does not represent 5,000 independently recruited participants. The exact source-wise record counts and complete generation parameters are not available.

---

## Dataset 2: Exploratory Comfort Questionnaire Dataset

**File:** `datasets/Questionnaire_Comfort_82.csv`

### Dataset Information

- **Number of responses:** 82
- **Number of attributes:** 20
- **Format:** CSV
- **Purpose:** Exploratory analysis of bra-related comfort characteristics.

### Questionnaire Attributes

The questionnaire dataset contains information related to:

- Current bra size and cup size
- Body-related characteristics
- Bra-wearing duration
- Breathability and support
- Band and cup fit
- Discomfort-related experiences
- Post-wear comfort
- Other bra-related comfort attributes

### Intended Analysis

This dataset was analysed separately using conventional machine-learning classification methods, including Random Forest and Logistic Regression, to explore comfort-related patterns.

It was not included in the 5,000-record AMCARE-Net recommendation benchmark and was not used for training, validation or testing of the recommendation model.

---

## Relationship Between the Two Datasets

The datasets represent two independent experimental components:

| Dataset | Records | Research purpose |
|---|---:|---|
| AMCARE-Net Recommendation Dataset | 5,000 | Six-class bra-category recommendation |
| Comfort Questionnaire Dataset | 82 | Exploratory comfort-related analysis |

The questionnaire dataset does not constitute direct validation of the complete recommendation framework or establish improvements in actual wearing comfort.

---

## Limitations

### Recommendation Dataset

- The benchmark includes both retained existing labels and NCKB-based label assignments.
- Predictive performance should be interpreted as agreement with the constructed target labels.
- The dataset does not represent 5,000 independently recruited participants.
- The available documentation does not provide complete source-wise record counts or all data-generation parameters.
- Independent real-world fitting and user-satisfaction validation are not established by this dataset.

### Comfort Questionnaire Dataset

- The questionnaire contains 82 responses and is exploratory in nature.
- Its findings should not be interpreted as representative of the wider population.
- It does not independently validate the complete AMCARE-Net recommendation pipeline or establish clinical or health-related benefits.

---

## Intended Use

These datasets are intended for academic research, educational purposes and experimental evaluation of:

- Multimodal recommendation systems
- Anthropometric and body-aware apparel analysis
- Health-aware apparel recommendation
- Neckline–bra compatibility analysis
- Exploratory comfort-related classification

Researchers should inspect missing values, perform appropriate preprocessing and consider the documented provenance and limitations before conducting further analysis.

---

## Data Usage and Sharing

Users must respect applicable data-protection requirements, participant-consent conditions, institutional ethics approvals and third-party data-use restrictions when accessing, using or redistributing these datasets.

The availability of a dataset in this repository does not imply permission to redistribute third-party source data.

---

## Repository Contents

```text
AMCARE-Net-Datasets/
│
├── README.md
│
└── datasets/
    ├── AMCARE-Net_5000.csv
    └── Questionnaire_Comfort_82.csv
```
