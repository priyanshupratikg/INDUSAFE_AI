# Study A – Industrial Anomaly Detection Using PaDiM

**INDUSAFE AI | Team Vajra | Team No A105 | Industrial Visual Inspection Research**

---

## 1. Introduction

Study A focuses on developing an AI-based industrial visual inspection system using **PaDiM (Patch Distribution Modeling)** for automated anomaly detection and defect localization.

The study investigates how deep learning-based anomaly detection can identify unusual patterns in industrial products by learning the visual characteristics of normal products.

Unlike conventional supervised classification approaches that require labelled examples of different defect categories, PaDiM follows a normal-only training strategy. It learns the statistical distribution of normal product features and identifies deviations during inference.

The current experimental implementation focuses on the **Bottle category of the MVTec Anomaly Detection (MVTec AD) dataset**.

This study forms the industrial product quality inspection component of the broader INDUSAFE AI framework developed by Team Vajra.

## 2. Research Problem

Industrial manufacturing requires continuous inspection to maintain product quality.

Traditional manual inspection can be time-consuming and may be affected by human error, fatigue, and inconsistent inspection conditions.

Conventional supervised defect classification also presents challenges:

- Large labelled defect datasets may be difficult to obtain.
- New defect types may not be represented in the training data.
- Small defects can be difficult to classify.
- Classification models may identify a defective product without explaining the location of the defect.

Study A investigates an alternative approach in which the model learns normal product appearance and detects deviations from that learned behaviour.

## 3. Research Objectives

The primary objectives are:

1. Develop a feature-based industrial anomaly detection pipeline using PaDiM.
2. Learn normal visual patterns from defect-free industrial product images.
3. Identify anomalous products during testing.
4. Generate pixel-level anomaly heatmaps for defect localization.
5. Compare predicted anomaly regions with ground-truth masks.
6. Evaluate image-level and pixel-level performance.
7. Investigate robustness under different image-quality perturbations.
8. Measure inference latency.
9. Establish a foundation for extending the approach to additional industrial product categories.

## 4. Dataset

### MVTec Anomaly Detection (MVTec AD)

The experiments use the MVTec AD dataset, a benchmark dataset designed for industrial anomaly detection research.

It contains normal and anomalous industrial product and texture images, along with ground-truth annotations for defective regions.

**Current experimental category: Bottle**

The Bottle category is used for the initial implementation and evaluation.

The dataset provides examples of normal products and different types of anomalies, allowing the model's detection and localization performance to be investigated.

### Current Dataset Scope

- Dataset: MVTec AD
- Category: Bottle
- Training approach: Normal-only training
- Evaluation: Original test split
- Test images: 83
- Output: Image-level anomaly scores and pixel-level anomaly maps

## 5. Methodology – PaDiM

PaDiM stands for Patch Distribution Modeling.

It is a feature-based anomaly detection method that models the statistical distribution of normal visual features.

### 5.1 Feature Extraction

A pretrained convolutional neural network extracts visual features from normal training images.

These features capture important visual information, including:

- Texture.
- Edges.
- Shape.
- Surface appearance.
- Spatial characteristics.

### 5.2 Normal Distribution Modelling

The extracted feature representations are collected from different spatial locations.

PaDiM models the normal feature distribution using multivariate Gaussian distributions.

This allows the system to establish a statistical representation of normal product appearance.

### 5.3 Anomaly Detection

During testing, the model extracts features from an unseen product image.

It compares these features against the learned normal distributions.

The Mahalanobis distance is used to calculate the deviation of observed features from the learned normal distribution.

Higher distances indicate greater deviations from expected normal behaviour.

### 5.4 Anomaly Map Generation

The calculated anomaly scores are arranged spatially to produce an anomaly map.

The map is visualized as a heatmap to highlight potentially abnormal regions.

This provides both anomaly detection and approximate defect localization.

## 6. Experimental Workflow

The overall experimental workflow is:

1. Load the MVTec AD Bottle dataset.
2. Prepare normal training and test samples.
3. Extract pretrained CNN features.
4. Build statistical distributions of normal features.
5. Calculate anomaly scores using Mahalanobis distance.
6. Generate image-level anomaly predictions.
7. Generate pixel-level anomaly heatmaps.
8. Compare predictions with ground-truth masks.
9. Evaluate Image AUROC and Pixel AUROC.
10. Perform robustness experiments.
11. Measure inference latency.
12. Export graphs, CSV files, and individual visualizations.

## 7. Experimental Evaluation

The study evaluates the model using three principal measurements.

| Metric | Purpose | Desired Direction |
|---|---|---|
| Image AUROC | Distinguishes normal and anomalous images | Higher |
| Pixel AUROC | Evaluates pixel-level anomaly localization | Higher |
| Inference Latency | Measures processing time per image | Lower |

### 7.1 Image AUROC

Measures the ability of the model to distinguish normal images from anomalous images.

### 7.2 Pixel AUROC

Measures the ability of the model to distinguish defective pixels from normal pixels.

### 7.3 Inference Latency

Measures the time required to process an input image and generate anomaly predictions.

Using all three metrics provides a broader evaluation of the model than image-level classification accuracy alone.

## 8. Baseline Experimental Results

The baseline experiment was conducted using the original MVTec AD Bottle test split.

| Parameter | Result |
|---|---:|
| Experiment | E1 – Standard Baseline |
| Dataset | MVTec AD Bottle |
| Test Images | 83 |
| Image AUROC | 0.9976 |
| Pixel AUROC | 0.9821 |
| Inference Latency | 123.7292 ms/image |

The results demonstrate strong image-level discrimination and pixel-level localization performance on the evaluated test split.

These baseline measurements serve as the reference for the robustness experiments.

## 9. Robustness Experiments

An important part of the research is investigating whether the model continues to perform reliably when the quality of input images changes.

Four controlled perturbations were investigated.

| Experiment | Image AUROC | Pixel AUROC |
|---|---:|---:|
| Original Baseline | 0.9976 | 0.9821 |
| Brightness Reduction | 0.9833 | 0.9569 |
| Gaussian Blur | 0.9968 | 0.9823 |
| Gaussian Noise | 0.9968 | 0.9789 |
| Resolution Reduction | 0.9976 | 0.9823 |

### Observations

- Brightness reduction produced the largest decrease in both AUROC measurements.
- Gaussian blur resulted in relatively small changes.
- Gaussian noise produced a small decrease in pixel-level performance.
- Resolution reduction retained strong performance under the tested configuration.

These experiments help understand the sensitivity of the model to different imaging conditions.

## 10. Repository Structure

```text
Study_A/
│
├── README.md
│
├── A_105_PaDiM_MvTechAD_2A1.ipynb
│
└── results/
    │
    ├── README.md
    ├── experiment_summary.txt
    ├── final_results.csv
    │
    ├── anomaly_heatmaps/
    │   ├── README.md
    │   ├── normal_anomalous_comparison.png
    │   │
    │   └── individual_heatmaps/
    │       └── Individual test-image heatmaps
    │
    ├── evaluation_graphs/
    │   ├── README.md
    │   ├── image_auroc_robustness.png
    │   ├── pixel_auroc_robustness.png
    │   └── inference_latency.png
    │
    ├── robustness_visualisations/
    │   ├── README.md
    │   └── robustness_heatmap_comparison.png
    │
    └── tables/
        ├── README.md
        ├── baseline_results.csv
        ├── robustness_results.csv
        ├── per_image_predictions.csv
        └── final_results.csv
```

### Main Components

**A_105_PaDiM_MvTechAD_2A1.ipynb**

The primary experimental notebook containing the implementation, feature extraction, statistical modelling, anomaly prediction, evaluation, robustness experiments, and result export operations.

**results/**

Stores the generated experimental outputs, including numerical measurements, heatmaps, and evaluation graphs.

The separation between implementation and results makes the study easier to inspect, understand, and reproduce.

## 11. Future Expansion – Additional Industrial Product Categories

The current implementation focuses on the Bottle category. However, the long-term objective is to expand the anomaly detection framework to additional industrial product categories available in MVTec AD.

This expansion will help investigate whether the proposed approach can be applied across different product types and surface characteristics.

### 11.1 Planned Categories

The following categories are potential candidates for future experiments.

| Category | Product Type | Potential Anomalies |
|---|---|---|
| Bottle | Industrial bottle | Broken glass, contamination, surface damage |
| Cable | Electrical cable | Cuts, damaged insulation, deformation |
| Capsule | Pharmaceutical capsule | Cracks, contamination, shape irregularities |
| Hazelnut | Food product | Surface damage, structural abnormalities |
| Metal Nut | Mechanical component | Surface defects, deformation |
| Pill | Pharmaceutical product | Cracks, contamination, irregular appearance |
| Screw | Mechanical fastener | Damaged threads, deformation |
| Toothbrush | Consumer product | Bristle irregularities, structural defects |
| Transistor | Electronic component | Structural and surface abnormalities |
| Zipper | Textile component | Missing or damaged teeth |
| Carpet | Textile surface | Texture irregularities |
| Grid | Industrial texture | Structural pattern abnormalities |
| Leather | Material surface | Cuts, scratches, texture defects |
| Tile | Construction material | Cracks, surface irregularities |
| Wood | Natural material | Knots, scratches, surface defects |

These are planned evaluation categories, not completed experiments.

### 11.2 How the Expansion Will Work

The future implementation will follow a category-wise experimental approach.

**Step 1 – Dataset Preparation**

Load the selected product category from MVTec AD.

Prepare its normal training samples and corresponding test samples.

**Step 2 – Category-Specific Feature Extraction**

Extract visual features from normal training images belonging to the selected category.

**Step 3 – Distribution Modelling**

Build the statistical feature distributions for that category.

Each category has different visual characteristics, so its normal feature distributions must be learned separately.

**Step 4 – Anomaly Detection**

Evaluate normal and anomalous test images using the category-specific model.

**Step 5 – Heatmap Generation**

Generate anomaly maps to identify potentially defective regions.

**Step 6 – Evaluation**

Calculate Image AUROC, Pixel AUROC, and inference latency.

**Step 7 – Cross-Category Comparison**

Compare the results across different product categories to understand how anomaly detection performance changes with product appearance and defect characteristics.

### 11.3 Why Category-Wise Training?

A normal bottle and a normal screw have completely different visual characteristics.

A model trained to understand the appearance of bottles should not automatically treat the appearance of a screw as normal.

Therefore, category-specific feature distributions are important.

In the proposed expansion, the same PaDiM methodology can be evaluated independently on each category.

This will allow us to investigate:

- Which categories are easier to inspect.
- Which categories present more difficult localization challenges.
- How texture and shape influence anomaly detection.
- Whether some categories are more sensitive to image degradation.
- How inference requirements change across categories.

### 11.4 Future Research Direction

After category-wise evaluation, the study can investigate a more general industrial inspection framework.

Possible directions include:

1. Automated category selection before anomaly detection.
2. A unified interface for multiple product categories.
3. Comparative evaluation of PaDiM across different categories.
4. Investigation of alternative anomaly detection architectures.
5. Integration with industrial camera systems.
6. Combining anomaly localization with an inspection dashboard.
7. Generating automated inspection reports.

The ultimate objective is to move from a single-category experimental prototype towards a more general industrial visual anomaly detection framework.

## 12. Limitations of the Current Study

The present implementation has the following limitations:

- Experimental evaluation is currently focused on the Bottle category.
- The baseline test split contains 83 images.
- Robustness evaluation covers four selected image perturbations.
- PaDiM provides anomaly scores rather than semantic defect classification.
- Heatmaps indicate suspicious regions but do not independently confirm defect severity.
- Additional categories require separate experimentation and validation.
- Deployment performance may vary with hardware and image acquisition conditions.

## 13. Future Improvements

Further development may include:

- Evaluation on additional MVTec AD categories.
- Comparison with alternative feature extraction networks.
- Comparison with other industrial anomaly detection approaches.
- Investigation of improved localization techniques.
- Evaluation using additional image-quality perturbations.
- Inference optimization.
- Integration with the INDUSAFE AI deployment interface.
- Real-time inspection using industrial camera feeds.
- Development of a category-wise performance dashboard.

## 14. Conclusion

Study A establishes an experimental foundation for industrial anomaly detection using PaDiM.

The current Bottle-category implementation demonstrates how normal visual patterns can be learned and used to identify anomalous products and localize suspicious regions.

The evaluation combines image-level AUROC, pixel-level AUROC, and inference latency with additional robustness experiments.

The generated heatmaps, graphs, and numerical result files provide supporting evidence for the experimental investigation.

The next major research direction is to extend the methodology to additional industrial product categories, evaluate category-specific performance, and investigate a more generalized visual inspection framework.

Through these extensions, Study A aims to contribute towards the broader objective of INDUSAFE AI: intelligent, reliable, and scalable industrial monitoring.

---

## 15. Project Information

| Field | Details |
|---|---|
| Project | INDUSAFE AI |
| Research Team | Team Vajra |
| Study | Study A |
| Research Domain | Industrial Anomaly Detection |
| Primary Model | PaDiM |
| Dataset | MVTec Anomaly Detection |
| Current Category | Bottle |
| Future Scope | Multi-category industrial anomaly detection |
| Implementation | Python / Jupyter Notebook |
| Main Output | Anomaly scores, heatmaps, graphs and CSV results |

**Research Status:** Initial Bottle-category experimentation completed; additional product-category evaluation is proposed as future work.
