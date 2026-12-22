# PaDiM Experimental Results – Data Tables

## 1. Overview

This directory contains the structured experimental data generated during **Study A – Industrial Anomaly Detection using PaDiM** under the INDUSAFE AI project.

The CSV files provide quantitative records of baseline performance, robustness experiments, consolidated evaluation results and image-level anomaly predictions.

These datasets support the analysis, interpretation and reproducibility of the experimental findings obtained using the MVTec Anomaly Detection (MVTec AD) Bottle category.

## 2. Directory Structure

```text
tables/
│
├── README.md
├── baseline_results.csv
├── final_results.csv
├── per_image_predictions.csv
└── robustness_results.csv
```

## 3. Description of Files

### 3.1 baseline_results.csv

Contains the quantitative evaluation results obtained from the original PaDiM baseline experiment.

It records the model's performance on the standard MVTec AD Bottle test split.

Key evaluation parameters include:
- Image-level AUROC.
- Pixel-level AUROC.
- Inference latency.
- Number of test images.
- Experiment identification.

**Purpose:** Establishes the reference performance against which the robustness experiments are compared.

### 3.2 robustness_results.csv

Contains the results obtained under controlled image perturbation conditions.

The experiments investigate the effect of:
- Brightness reduction.
- Gaussian blur.
- Gaussian noise.
- Resolution reduction.

**Purpose:** Helps evaluate the stability of PaDiM's anomaly detection performance when image acquisition conditions change.

### 3.3 final_results.csv

Contains the consolidated evaluation results combining the baseline experiment and the four robustness conditions.

It provides a unified comparison of:
- Experiment type.
- Dataset condition.
- Image AUROC.
- Pixel AUROC.
- Inference latency.
- Number of test images.

**Purpose:** Provides a single reference table for interpreting and comparing the overall experimental performance.

### 3.4 per_image_predictions.csv

Contains individual prediction records for the test images.

The table includes:
- Image filename.
- Ground-truth class.
- Anomaly score.
- Ground-truth anomaly label.

**Purpose:** Supports image-level analysis of the model's predictions and helps examine how individual normal and defective samples are scored.

## 4. Experimental Summary

The baseline experiment was conducted using the MVTec AD Bottle category.

| Metric | Baseline Result |
|---|---:|
| Image AUROC | 0.9976 |
| Pixel AUROC | 0.9821 |
| CPU inference latency | 123.7292 ms/image |
| Test images | 83 |

Four controlled imaging perturbations were evaluated as part of the robustness study.

## 5. Evaluation Methodology

### Image-level AUROC
Measures the model's ability to distinguish normal product images from anomalous product images.

### Pixel-level AUROC
Measures the model's ability to distinguish defective pixels from normal pixels using ground-truth segmentation masks.

### Inference Latency
Measures the time required to generate anomaly predictions for an input image.

### Robustness Evaluation
Examines changes in model performance under controlled brightness, blur, noise and resolution variations.

## 6. Research Significance

These structured datasets provide quantitative evidence for evaluating the PaDiM anomaly detection approach.

Together with the visual outputs in `anomaly_heatmaps/`, `evaluation_graphs/` and `robustness_visualisations/`, they provide a comprehensive record of the experiments.

The results also establish a foundation for further research and integration into the broader INDUSAFE AI industrial monitoring framework.

---

**INDUSAFE AI | TEAM VAJRA**

*Study A – Industrial Anomaly Detection using PaDiM.*
