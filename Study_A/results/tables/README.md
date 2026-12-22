# PaDiM Experimental Results – Data Tables

## 1. Overview

This directory contains the structured experimental datasets generated during **Study A – Industrial Anomaly Detection using Patch Distribution Modeling (PaDiM)** under the INDUSAFE AI project by Team Vajra.

The purpose of this directory is to maintain the quantitative records obtained during model evaluation, baseline testing, robustness experiments, and image-level anomaly prediction.

The CSV files provide machine-readable experimental evidence that supports performance analysis, result comparison, research documentation, and reproducibility.

The experiments are conducted using the **MVTec Anomaly Detection (MVTec AD) dataset**, specifically its Bottle category.

Unlike conventional supervised classification approaches that require labelled examples of every defect type, PaDiM follows a normal-only training approach. It learns the visual characteristics of defect-free products and identifies deviations from the learned feature distribution.

## 2. Directory Structure

```text
tables/
│
├── README.md
│
├── baseline_results.csv
│
├── final_results.csv
│
├── per_image_predictions.csv
│
└── robustness_results.csv
```

## 3. Description of Experimental Files

### 3.1 baseline_results.csv

**Purpose:** Stores the initial performance measurements obtained from the standard PaDiM evaluation.

The baseline experiment provides a reference point against which subsequent experiments can be compared.

It represents the model's performance on the original MVTec AD Bottle test images without intentionally introduced imaging disturbances.

**Research significance:**

- Establishes the reference performance of the trained model.
- Measures its ability to distinguish normal products from defective products.
- Evaluates its defect localisation capability.
- Provides a benchmark for the robustness experiments.
- Helps determine whether subsequent experimental changes improve or reduce performance.

The baseline results are essential because robustness cannot be meaningfully evaluated without an initial reference.

### 3.2 final_results.csv

**Purpose:** Contains the consolidated experimental results obtained from the baseline and robustness evaluation.

This file provides a combined view of the major performance measurements.

The consolidated results make it easier to compare different experimental conditions without manually combining multiple CSV files.

**Important evaluation parameters include:**

| Metric | Description |
|---|---|
| Image AUROC | Measures image-level normal versus anomalous discrimination. |
| Pixel AUROC | Measures pixel-level anomaly localisation performance. |
| Latency | Measures inference time per image. |
| Test images | Number of images used in the evaluation. |

**Research significance:**

This file serves as the primary quantitative reference for interpreting the overall experimental findings.

It helps answer three important research questions:

1. How effectively does PaDiM identify defective products?
2. How accurately does it identify the locations of defects?
3. How does its performance behave under changing imaging conditions?

### 3.3 per_image_predictions.csv

**Purpose:** Stores the prediction-level results associated with individual test images.

Instead of considering only the overall performance of the model, this file allows individual image predictions to be examined.

It supports a more detailed understanding of how PaDiM behaves on different test samples.

**Research significance:**

- Enables inspection of individual normal and anomalous predictions.
- Helps identify incorrectly classified images.
- Supports analysis of anomaly scores at the sample level.
- Helps investigate false-positive and false-negative predictions.
- Connects quantitative predictions with the corresponding visual anomaly heatmaps.

This file is particularly useful when analysing why a specific product image received a high or low anomaly score.

### 3.4 robustness_results.csv

**Purpose:** Contains the quantitative results obtained from the controlled robustness experiments.

The experiments investigate how changes in image acquisition conditions affect PaDiM performance.

Four imaging perturbations were evaluated in addition to the original baseline condition.

**Experimental conditions:**

| Experiment | Description | Practical scenario |
|---|---|---|
| Baseline | Original test images | Standard inspection conditions |
| Brightness reduction | Reduced image brightness | Low-light factory environment |
| Gaussian blur | Reduced image sharpness | Camera focus or motion issues |
| Gaussian noise | Added random image noise | Sensor-related disturbances |
| Resolution reduction | Reduced image resolution | Lower-quality imaging systems |

**Research significance:**

The robustness results help determine whether the model can maintain reliable anomaly detection when input image quality changes.

They also help identify which imaging conditions may negatively influence defect detection and localisation.

## 4. Evaluation Metrics

The experimental datasets support the analysis of three major performance aspects.

### 4.1 Image-Level AUROC

Image AUROC evaluates how effectively the model separates normal images from anomalous images.

A higher AUROC indicates better discrimination between the two categories.

For example, if a normal bottle receives a low anomaly score and a defective bottle receives a high anomaly score, the model is performing well at image-level discrimination.

### 4.2 Pixel-Level AUROC

Pixel AUROC evaluates the model's ability to distinguish defective pixels from normal pixels.

It is particularly important because industrial inspection systems should not only identify that a product is defective but should also help identify where the defect is located.

For example, if a bottle has a damaged region near its outer surface, pixel-level evaluation examines whether the anomaly map highlights that region.

### 4.3 Inference Latency

Inference latency represents the time required by the model to process an image and generate its prediction.

It is measured in milliseconds per image.

Lower inference latency generally indicates faster processing, which is important when considering integration into industrial inspection pipelines.

## 5. Relationship Between the CSV Files

The four files serve different but complementary purposes.

```text
                  PaDiM Evaluation
                         |
           +-------------+-------------+
           |             |             |
       Baseline       Robustness    Individual
       Evaluation     Evaluation   Predictions
           |             |             |
           v             v             v
    baseline_results  robustness_  per_image_
         .csv         results.csv  predictions.csv
           |             |
           +------+------+
                  |
                  v
            final_results.csv
                  |
                  v
        Consolidated Evaluation
```

The baseline and robustness experiments provide comparative performance measurements, while individual predictions provide a more detailed sample-level perspective.

The consolidated results bring the principal experimental findings together.

## 6. Importance for Research Reproducibility

Maintaining structured experimental records is important for scientific transparency and reproducibility.

These CSV files help:

- Preserve the numerical outputs of experiments.
- Compare different experimental conditions.
- Verify reported performance measurements.
- Support future statistical analysis.
- Generate research graphs and tables.
- Investigate individual prediction behaviour.
- Maintain a traceable record of the model evaluation process.

The structured format also makes the results suitable for further analysis using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn.

## 7. Suggested Future Extensions

The current experimental records provide a foundation for several future research directions.

### 7.1 Additional Product Categories

The evaluation can be extended beyond the Bottle category to other MVTec AD categories, including:

- Cable
- Capsule
- Carpet
- Grid
- Hazelnut
- Leather
- Metal Nut
- Pill
- Screw
- Tile
- Toothbrush
- Transistor
- Wood
- Zipper

This would help evaluate whether the anomaly detection approach generalises across different industrial products and surface characteristics.

### 7.2 Comparative Model Evaluation

Future experiments can compare PaDiM with other anomaly detection architectures, including:

- PatchCore
- SPADE
- FastFlow
- EfficientAD

Comparisons can be conducted using consistent datasets, evaluation splits, and metrics.

### 7.3 Additional Performance Metrics

Future evaluations may include:

- Precision
- Recall
- F1-score
- Average Precision
- Pixel-level precision and recall
- Memory consumption
- Throughput in frames per second

These measurements would provide additional insight into the model's performance and deployment suitability.

### 7.4 Statistical Analysis

Repeated experiments can be conducted to examine variation in performance across different runs.

Confidence intervals and statistical comparisons may help determine whether observed differences between experimental conditions are consistent.

### 7.5 Industrial Deployment Integration

The experimental results can eventually support integration with the broader INDUSAFE AI monitoring framework.

The anomaly detection module could provide:

1. Product-level anomaly scores.
2. Defect localisation heatmaps.
3. Normal or anomalous inspection decisions.
4. Visual evidence for human inspection.
5. Inputs for an AI-assisted quality monitoring dashboard.

## 8. Limitations and Considerations

- Results in this directory correspond to the evaluated MVTec AD Bottle category unless otherwise specified.
- Robustness experiments use selected controlled image transformations.
- Performance measurements depend on the dataset, evaluation split, hardware, and implementation.
- Image AUROC and Pixel AUROC measure different aspects of model performance and should not be treated as interchangeable.
- Inference latency may vary depending on hardware and execution conditions.
- Additional real-world testing is necessary before making production-level reliability claims.

## 9. Project Context

This directory forms part of **Study A – Industrial Anomaly Detection using PaDiM**, developed under the INDUSAFE AI project by Team Vajra.

The broader project explores intelligent industrial monitoring, automated defect identification, workplace safety, and AI-assisted decision support.

The quantitative records maintained here provide the numerical foundation for the visualisations, experimental comparisons, and research conclusions presented in Study A.

---

**Project:** INDUSAFE AI  
**Team:** Team Vajra  
**Study:** Study A – Industrial Anomaly Detection  
**Algorithm:** Patch Distribution Modeling (PaDiM)  
**Dataset:** MVTec Anomaly Detection – Bottle Category  
**Format:** CSV (Comma-Separated Values)  
**Directory:** `Study_A/results/tables/`

*These files collectively document the quantitative evaluation of the PaDiM anomaly detection pipeline and support further experimentation and research development.*
