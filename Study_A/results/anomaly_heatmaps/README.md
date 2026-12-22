# PaDiM Anomaly Heatmaps – Visual Analysis and Defect Localization

## 1. Overview

This directory contains the visual outputs generated during **Study A – Industrial Anomaly Detection Using PaDiM (Patch Distribution Modeling)**, developed as part of the INDUSAFE AI research project by Team Vajra.

The primary purpose of these visualizations is to demonstrate how the PaDiM anomaly detection model identifies unusual patterns and potential defects in industrial products.

The experiments use the **MVTec Anomaly Detection (MVTec AD) dataset**, specifically the Bottle category.

Unlike conventional image classification systems that only predict whether a product is normal or defective, PaDiM also generates spatial anomaly maps that highlight potentially defective regions within an input image.

These visual outputs help understand the model's behaviour, evaluate localization quality, and interpret its predictions.

---

## 2. Directory Structure

```text
anomaly_heatmaps/
│
├── README.md
│
├── normal_anomalous_comparison.png
│
└── individual_heatmaps/
    │
    ├── 001_anomalous_000.png
    ├── 012_anomalous_011.png
    ├── 013_anomalous_012.png
    ├── 026_anomalous_005.png
    ├── 029_anomalous_008.png
    ├── 043_anomalous_000.png
    ├── 055_anomalous_012.png
    ├── 071_normal_007.png
    ├── 080_normal_016.png
    ├── 083_normal_019.png
    └── ... additional visualizations
```

### Directory Components

| File / Folder | Description |
|---|---|
| `README.md` | Documentation of anomaly heatmap outputs |
| `normal_anomalous_comparison.png` | Combined comparison of normal and anomalous samples |
| `individual_heatmaps/` | Individual test-image anomaly visualizations |

The exported results include 83 individual test-image visualizations.

---

## 3. Normal and Anomalous Comparison

**File:** `normal_anomalous_comparison.png`

This image provides a side-by-side comparison of normal and defective industrial product samples.

Each sample is represented through three visual components.

### 3.1 Input Image

The original image of the industrial product supplied to the PaDiM model.

It represents the actual visual appearance of the product before anomaly analysis.

### 3.2 Ground-Truth Mask

The ground-truth mask represents the reference annotation of the actual defective region.

- White regions indicate annotated anomalous areas.
- Black regions indicate normal areas.

For normal images, the ground-truth mask is generally entirely black because no defect is annotated.

These masks are used to evaluate the model's localization performance.

### 3.3 PaDiM Anomaly Heatmap

The anomaly heatmap is generated from the anomaly scores calculated by PaDiM.

It uses colour variations to represent the relative anomaly response across different image locations.

General interpretation:

- Blue regions: Relatively lower anomaly scores.
- Green regions: Intermediate anomaly responses.
- Yellow regions: Higher anomaly responses.
- Red regions: Strong anomaly responses.

The heatmap helps identify locations where the observed visual features differ from the learned normal distribution.

**Important:** A high anomaly response indicates an unusual region, not necessarily a confirmed physical defect.

---

## 4. Individual Heatmaps

**Directory:** `individual_heatmaps/`

This folder contains the individual anomaly visualizations generated for the test images.

Each visualization presents the model's response to a particular product image.

The individual heatmaps allow detailed inspection beyond the combined comparison image.

### 4.1 Normal Product Samples

Normal samples are used to investigate whether the model correctly recognizes products that follow the learned normal appearance distribution.

Ideally:

- The anomaly response should remain relatively low.
- The heatmap should not contain strong localized anomaly responses.
- The model should avoid incorrectly identifying normal product regions as defects.

These visualizations help investigate false-positive behaviour.

### 4.2 Anomalous Product Samples

Anomalous samples contain actual defects or unusual visual characteristics.

The PaDiM model evaluates these images against the learned normal feature distributions.

Ideally:

- Defective regions should receive higher anomaly scores.
- The heatmap should highlight suspicious image locations.
- The predicted anomaly regions should correspond reasonably well with the ground-truth mask.

These visualizations help investigate defect detection and localization performance.

---

## 5. How PaDiM Generates Anomaly Heatmaps

PaDiM follows a feature-distribution-based anomaly detection approach.

The general process consists of the following stages.

### Stage 1: Feature Extraction

A pretrained convolutional neural network extracts visual features from normal training images.

These features represent important visual characteristics such as:

- Edges.
- Textures.
- Shapes.
- Local appearance patterns.
- Spatial information.

### Stage 2: Normal Feature Distribution Modelling

The extracted features are collected from different spatial locations.

PaDiM models their statistical distribution using a multivariate Gaussian distribution.

This creates a representation of what normal product appearances typically look like.

### Stage 3: Feature Comparison

During testing, features are extracted from an unseen product image.

The model compares these features with the learned normal distributions.

### Stage 4: Mahalanobis Distance Calculation

PaDiM uses Mahalanobis distance to measure how far an observed feature vector deviates from its learned normal distribution.

A larger distance indicates a greater deviation from expected normal behaviour.

### Stage 5: Anomaly Map Generation

The calculated anomaly scores are arranged spatially to produce an anomaly map.

The map is resized to correspond to the input image dimensions and visualized using a colour map.

The resulting heatmap provides an interpretable representation of suspicious regions.

---

## 6. Purpose of Visual Analysis

The heatmaps serve several important research purposes.

| Objective | Importance |
|---|---|
| Defect localization | Identifies potentially defective image regions |
| Model interpretability | Helps understand the model's prediction behaviour |
| False-positive analysis | Reveals suspicious responses on normal samples |
| False-negative analysis | Helps investigate defects that receive weak anomaly responses |
| Ground-truth comparison | Enables visual assessment against reference defect annotations |
| Research documentation | Provides visual evidence of experimental observations |

---

## 7. Relationship Between Heatmaps and Evaluation Metrics

The visualizations complement the quantitative evaluation metrics used in Study A.

### Image AUROC

Measures how effectively the model distinguishes normal images from anomalous images.

It evaluates the overall image-level anomaly discrimination capability.

### Pixel AUROC

Measures the model's ability to distinguish anomalous pixels from normal pixels.

It evaluates pixel-level localization performance.

### Relationship

The anomaly heatmaps provide a visual representation of the spatial anomaly scores that contribute to pixel-level evaluation.

The ground-truth masks provide the reference annotations used for comparison.

Therefore, visual analysis and quantitative metrics together provide a more complete understanding of model performance.

---

## 8. Experimental Observations

The generated heatmaps provide evidence of the following aspects of the experimental investigation:

1. The model produces spatial anomaly responses for normal and anomalous product images.
2. Normal samples can be examined to understand unwanted anomaly responses.
3. Defective samples can be inspected to assess whether suspicious regions are highlighted.
4. Ground-truth masks provide reference information for localization analysis.
5. Different samples demonstrate variations in anomaly intensity and spatial distribution.

The heatmaps should be interpreted alongside the numerical evaluation results rather than treated as independent proof of model accuracy.

---

## 9. Practical Industrial Relevance

Visual anomaly localization is particularly useful in industrial quality inspection.

For example, during bottle manufacturing, a visual inspection system may encounter:

- Surface scratches.
- Irregular appearance.
- Structural abnormalities.
- Unusual textures.
- Other deviations from normal product appearance.

A heatmap can help an inspection operator identify which regions require additional attention.

This can support human quality-control decisions and improve the interpretability of automated inspection workflows.

The current implementation is an experimental research prototype and requires further validation before real-world industrial deployment.

---

## 10. Limitations

The current visualization approach has certain limitations:

- Heatmap intensity does not directly represent defect severity.
- Some normal regions may receive elevated anomaly scores.
- Small or subtle defects may not always be localized accurately.
- Heatmaps depend on the quality of extracted visual features.
- Ground-truth masks and predicted anomaly maps may not match perfectly.
- Visual localization alone does not establish the physical nature of a defect.

These limitations should be considered when interpreting individual predictions.

---

## 11. Future Scope

Potential improvements include:

- Evaluating additional industrial product categories.
- Improving localization of small defects.
- Investigating alternative pretrained feature extraction networks.
- Comparing different anomaly detection architectures.
- Exploring improved heatmap thresholding techniques.
- Integrating heatmap outputs into an industrial inspection dashboard.
- Connecting anomaly localization with automated inspection alerts.

---

## 12. Conclusion

The `anomaly_heatmaps` directory provides the visual evidence generated during the PaDiM-based industrial anomaly detection experiments.

It contains both combined normal-versus-anomalous comparisons and individual test-image heatmaps.

These visualizations demonstrate how feature-distribution-based anomaly detection can identify unusual product appearances and provide spatial information about potentially defective regions.

By combining original images, ground-truth masks, and predicted anomaly heatmaps, the directory supports qualitative analysis of model behaviour and complements the quantitative evaluation performed in Study A.

---

**Project:** INDUSAFE AI  
**Research Team:** Team Vajra  
**Study:** Study A – Industrial Anomaly Detection  
**Model:** PaDiM (Patch Distribution Modeling)  
**Dataset:** MVTec AD – Bottle Category  
**Output Format:** PNG  
**Visualization Count:** 83 individual test-image visualizations
