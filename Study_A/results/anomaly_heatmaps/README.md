# PaDiM Anomaly Heatmaps

## Overview

This directory contains the visual outputs generated during **Study A – Industrial Anomaly Detection using PaDiM**, implemented as part of the INDUSAFE AI project by Team Vajra.

The visualisations demonstrate how the PaDiM model identifies deviations from normal industrial product appearances using feature distribution modelling and Mahalanobis distance-based anomaly scoring.

The experiments use the **MVTec Anomaly Detection (MVTec AD) – Bottle category**.

## Directory Contents

```text
anomaly_heatmaps/
│
├── README.md
│
├── normal_anomalous_comparison.png
│
└── individual_heatmaps/
    ├── 001_anomalous_....png
    ├── 002_normal_....png
    ├── 003_normal_....png
    ├── ...
    └── Individual test image visualisations
```

## 1. Normal and Anomalous Comparison

**File:** `normal_anomalous_comparison.png`

This image presents selected normal and defective bottle samples in a three-column comparison:

- **Input Image:** Original bottle image supplied to the model.
- **Ground-Truth Mask:** Actual defect annotation provided by the dataset.
- **PaDiM Anomaly Heatmap:** Model-generated visualisation indicating regions with unusual feature patterns.

The heatmap uses colour intensity to represent anomaly responses. Warmer regions indicate higher anomaly scores, while cooler regions indicate comparatively lower scores.

## 2. Individual Anomaly Heatmaps

**Directory:** `individual_heatmaps/`

Contains 83 individual visualisations corresponding to the MVTec AD Bottle test images.

Each visualisation includes:
- Original input image.
- Ground-truth defect mask.
- PaDiM-generated anomaly heatmap.

These individual outputs help examine the model's behaviour across normal and defective samples and compare predicted anomaly regions with actual defect annotations.

## 3. Visualisation Methodology

The heatmaps are generated using the PaDiM anomaly detection framework.

1. Extract image features using an ImageNet-pretrained ResNet-18 backbone.
2. Model the distribution of normal features at each spatial location.
3. Calculate Mahalanobis distances between test features and learned normal distributions.
4. Generate spatial anomaly maps from the resulting distance scores.
5. Compare the predicted anomaly regions with ground-truth masks.

## 4. Experimental Context

| Parameter | Details |
|---|---|
| Dataset | MVTec AD |
| Category | Bottle |
| Detection method | PaDiM |
| Feature extractor | Frozen ResNet-18 |
| Training approach | Normal-only training |
| Test images visualised | 83 |
| Output | Image-level scores and pixel-level anomaly maps |

## 5. Key Experimental Results

| Evaluation Metric | Result |
|---|---:|
| Image-level AUROC | 0.9976 |
| Pixel-level AUROC | 0.9821 |

These metrics represent the recorded baseline experiment. The visualisations provide qualitative evidence alongside the quantitative evaluation.

## 6. Purpose in INDUSAFE AI

These heatmaps demonstrate the visual anomaly detection component of INDUSAFE AI.

The broader project aims to extend industrial inspection beyond isolated defect detection towards an integrated industrial intelligence framework incorporating worker safety monitoring, risk assessment and Agentic AI-based decision support.

---

**INDUSAFE AI | TEAM VAJRA**

*Study A – Industrial Anomaly Detection using PaDiM.*
