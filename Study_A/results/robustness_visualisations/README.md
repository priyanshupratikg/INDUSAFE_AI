# PaDiM Robustness Visualisations

## 1. Overview

This directory contains visual outputs from the robustness experiments conducted as part of **Study A – Industrial Anomaly Detection using PaDiM** under the INDUSAFE AI project.

The purpose of these experiments is to investigate how changes in image acquisition conditions affect the anomaly detection and localisation behaviour of the PaDiM model.

The experiments use the MVTec Anomaly Detection (MVTec AD) dataset, specifically its Bottle category.

## 2. Directory Structure

```text
robustness_visualisations/
│
├── README.md
│
└── robustness_heatmap_comparison.png
```

## 3. Robustness Heatmap Comparison

**File:** `robustness_heatmap_comparison.png`

This image presents a visual comparison of PaDiM anomaly heatmaps generated under different imaging conditions.

The comparison includes:

- Original input image.
- Brightness reduction.
- Gaussian blur.
- Gaussian noise.
- Resolution reduction.

Each condition introduces a controlled variation in the input image to examine whether the model continues to identify unusual visual patterns.

## 4. Experimental Conditions

| Condition | Description |
|---|---|
| Original | Unmodified input image used as the reference. |
| Brightness reduction | Reduces image brightness to simulate poor illumination. |
| Gaussian blur | Introduces blur to simulate loss of image sharpness. |
| Gaussian noise | Adds random noise to simulate sensor or acquisition disturbances. |
| Resolution reduction | Reduces image resolution to examine sensitivity to image quality. |

## 5. Purpose of Robustness Evaluation

Industrial inspection environments may experience variations in lighting, camera quality, image clarity and environmental conditions.

A model that performs well only on clean images may experience reduced reliability under practical inspection conditions.

These experiments therefore examine the stability of PaDiM anomaly responses when the input image quality changes.

The resulting heatmaps provide qualitative evidence of how the model's anomaly localisation patterns respond to these perturbations.

## 6. Interpretation

The heatmaps should be interpreted alongside the quantitative robustness results available in:

`Study_A/results/tables/robustness_results.csv`

The corresponding Image AUROC and Pixel AUROC comparisons are available in:

`Study_A/results/evaluation_graphs/`

Visual similarity between heatmaps alone does not establish equivalent detection performance. Quantitative metrics are required for a reliable comparison.

## 7. Research Significance

Robustness evaluation helps identify potential limitations of anomaly detection systems when deployed in real industrial inspection environments.

This forms an important foundation for the future development of INDUSAFE AI towards a more reliable industrial monitoring framework.

---

**INDUSAFE AI | TEAM VAJRA**

*Study A – Industrial Anomaly Detection using PaDiM.*
