# Adaptive Privacy Risk Intelligence System (APRIS)

### Automatic Quasi-Identifier Discovery and Explainable Privacy Risk Assessment for Tabular Data

## Overview

The **Adaptive Privacy Risk Intelligence System (APRIS)** is a Python-based privacy analytics framework designed to automatically identify privacy-sensitive attributes, evaluate multidimensional privacy risks, and recommend suitable anonymization techniques for structured tabular datasets.

Traditional privacy protection approaches often focus on individual privacy metrics, such as k-anonymity or l-diversity. However, evaluating these metrics independently may not provide a comprehensive understanding of privacy risks.

APRIS addresses this challenge by integrating statistical attribute profiling, hybrid quasi-identifier identification, multidimensional privacy assessment, composite privacy risk scoring, and privacy–utility evaluation into a unified framework.

The system is experimentally evaluated using the **UCI Adult Income Dataset**.

## 🎯 Objectives

- Automatically profile dataset attributes using statistical characteristics.
- Identify potential direct identifiers, quasi-identifiers, sensitive attributes, and non-sensitive attributes.
- Evaluate privacy using multiple privacy-preserving metrics.
- Develop a Composite Privacy Risk Score (APRS).
- Explain the contribution of individual privacy indicators to overall risk.
- Recommend suitable anonymization strategies.
- Compare privacy improvement and predictive utility before and after anonymization.

## Key Features

### 1. Automatic Attribute Profiling
Analyzes attributes based on:
- Data types
- Cardinality
- Uniqueness ratio
- Entropy
- Normalized entropy
- Missing-value ratio

### 2. Hybrid Quasi-Identifier Identification

Combines:
- Semantic rule-based identification
- Statistical attribute profiling
- Decision Tree classification

The framework classifies attributes into privacy-relevant categories.

### 3. Multidimensional Privacy Risk Assessment

APRIS evaluates privacy through:

- **k-Anonymity:** Measures indistinguishability among records.
- **l-Diversity:** Evaluates diversity of sensitive attributes within equivalence classes.
- **t-Closeness:** Measures the difference between sensitive-attribute distributions.
- **Record Uniqueness:** Identifies records that are distinguishable through quasi-identifiers.
- **Sensitive Attribute Exposure:** Evaluates potential disclosure of sensitive information.

### 4. Composite Privacy Risk Score (APRS)

Combines normalized privacy indicators into a single score ranging from 0 to 1.

The score provides a comparative representation of privacy risk and identifies the major contributing privacy factors.

### 5. Explainable Privacy Risk Analysis

Provides component-level risk contributions to identify the privacy indicators responsible for higher estimated risk.

### 6. Intelligent Anonymization

Implements and compares three anonymization strategies:

- Generalization
- Suppression
- Hybrid Anonymization (Generalization + Suppression)

### 7. Privacy–Utility Trade-off Analysis

Evaluates anonymization strategies using privacy risk reduction and machine-learning predictive performance.

## System Architecture

The APRIS framework follows these major stages:

1. Dataset Input
2. Data Preprocessing
3. Automatic Attribute Profiling
4. Hybrid Quasi-Identifier Identification
5. Equivalence Class Construction
6. Multidimensional Privacy Risk Assessment
7. Composite Privacy Risk Scoring (APRS)
8. Explainable Risk Decomposition
9. Intelligent Anonymization Recommendation
10. Privacy–Utility Evaluation

## 📊 Dataset

**Dataset:** UCI Adult Income Dataset

**Dataset characteristics:**
- Original records: 32,561
- Records after duplicate removal: 32,537
- Attributes: 15
- Attribute categories: Demographic, educational, employment, and income-related information.

The dataset is used to investigate privacy risks arising from combinations of quasi-identifying attributes.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Statistical Analysis | SciPy |
| Data Visualization | Matplotlib, Seaborn |
| Explainability | Component-level risk decomposition |
| Development Environment | Google Colab / Jupyter Notebook |

## Experimental Results

The research compares four dataset configurations:

| Configuration | APRS |
|---|---:|
| Original Dataset | 0.8112 |
| Generalization | 0.7198 |
| Suppression | 0.6248 |
| Hybrid Anonymization | 0.5048 |

**Key findings :**

- Hybrid anonymization achieved the lowest reported APRS of 0.5048.
- The reported privacy-risk score decreased by 37.77% compared with the original configuration.
- Generalization achieved the highest mean F1-score of 0.8215 ± 0.0041.
- Hybrid anonymization achieved a mean F1-score of 0.8092 ± 0.0014.
- Hybrid anonymization achieved the highest reported privacy–utility trade-off score of 0.6208 under the study's 60:40 weighting scheme.

These results are specific to the Adult dataset and experimental configuration.

## Research Contributions

The major contributions of APRIS include:

1. Integration of statistical profiling and hybrid attribute classification for potential quasi-identifier discovery.
2. A composite privacy risk assessment mechanism combining multiple privacy indicators.
3. Component-level explanations of privacy risk contributions.
4. Comparative evaluation of generalization, suppression, and hybrid anonymization.
5. Joint assessment of privacy improvement and predictive utility.


