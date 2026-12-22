# PaDiM Robustness Visualisations

## 1. Overview

This directory contains the visualisation outputs generated during the robustness evaluation of **Patch Distribution Modeling (PaDiM)** in Study A – Industrial Anomaly Detection under the INDUSAFE AI project by Team Vajra.

The primary objective of this experiment is to investigate how variations in image acquisition conditions influence the performance, reliability, and localisation capability of the trained anomaly detection model.

Industrial inspection systems often operate under changing environmental conditions. Differences in illumination, image sharpness, sensor noise, and image resolution can affect the quality of captured product images. Therefore, evaluating a model only under ideal imaging conditions may not provide a complete picture of its practical reliability.

This experiment examines the behaviour of PaDiM under controlled image perturbations using the **MVTec Anomaly Detection (MVTec AD) – Bottle category**.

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

This visualisation presents the anomaly heatmap responses produced by PaDiM under different image acquisition conditions.

The comparison helps understand whether the model continues to identify abnormal regions when the quality of input images changes.

The heatmap represents the anomaly scores assigned to different spatial locations in an image.

- **High anomaly response:** Indicates regions whose visual features differ significantly from the learned normal feature distribution.
- **Low anomaly response:** Indicates regions that are relatively consistent with the learned normal appearance.

The heatmap comparison provides a visual understanding of how imaging disturbances influence anomaly localisation.

## 4. Robustness Experiments

Four controlled perturbation conditions were investigated in addition to the original baseline evaluation.

### 4.1 Brightness Reduction

Brightness reduction simulates industrial environments where lighting conditions are weaker than expected.

This experiment examines whether PaDiM can recognise defective regions even when the overall image becomes darker.

### 4.2 Gaussian Blur

Gaussian blur simulates reduced image sharpness caused by camera focus problems or motion during image capture.

This experiment evaluates the sensitivity of anomaly detection to loss of fine visual details.

### 4.3 Gaussian Noise

Gaussian noise introduces random intensity variations into the image.

It simulates disturbances that may arise from imaging sensors or electronic acquisition systems.

The experiment examines whether the model can maintain reliable anomaly detection despite noisy inputs.

### 4.4 Resolution Reduction

Resolution reduction decreases the spatial detail available in an image.

It simulates lower-quality cameras or reduced image acquisition resolution.

This experiment helps determine whether the model can still identify defects when small structural details become less distinguishable.

## 5. Experimental Comparison

The robustness experiments compare the original test images against the four modified imaging conditions.

The evaluation considers:

- Image-level AUROC: Measures how effectively the model distinguishes normal images from anomalous images.
- Pixel-level AUROC: Measures how effectively the model distinguishes defective pixels from normal pixels.
- Inference latency: Measures the time required to process an image under the evaluated conditions.

These metrics provide complementary information about image classification performance, defect localisation, and computational efficiency.

## 6. Experimental Results

The baseline and robustness results are documented in the parent results directory.

The following observations are investigated through this visualisation:

1. Whether the model maintains its ability to distinguish normal and defective products.
2. Whether anomaly heatmaps continue to highlight defective regions.
3. Whether image degradation affects the spatial accuracy of anomaly localisation.
4. Whether certain imaging conditions have a greater influence on model behaviour.
5. Whether the model is sufficiently robust for practical industrial inspection scenarios.

The visualisation should be interpreted together with the numerical results in the corresponding evaluation tables.

## 7. Importance in Industrial Applications

Robustness is an important requirement for real-world industrial inspection systems.

A model trained under ideal conditions may encounter several unexpected imaging situations during deployment.

For example:

- A production line may experience temporary lighting fluctuations.
- A camera may capture slightly blurred images.
- Electronic sensors may introduce image noise.
- Lower-resolution cameras may be used in cost-sensitive inspection environments.

By evaluating the model under these conditions, the experiment provides insight into its potential reliability beyond controlled laboratory settings.

## 8. Limitations

The robustness experiments are conducted using controlled image transformations rather than every possible real-world industrial disturbance.

Therefore:

- The results do not guarantee performance under all factory environments.
- The tested perturbations represent selected imaging conditions.
- Additional testing with real industrial camera variations would strengthen the evaluation.
- Further experiments may be required before production deployment.

## 9. Future Scope

Future work can extend the robustness evaluation through:

1. **Additional imaging conditions:** Evaluate contrast variations, colour shifts, shadows, reflections, and other acquisition disturbances.
2. **Multiple product categories:** Extend experiments beyond the Bottle category to other MVTec AD categories such as Cable, Capsule, Grid, Hazelnut, Leather, Metal Nut, Pill, Screw, Tile, Toothbrush, Transistor, and Wood.
3. **Comparative anomaly detection:** Compare PaDiM with other anomaly detection approaches such as PatchCore, SPADE, and FastFlow.
4. **Real-time camera evaluation:** Test the model using images captured directly from industrial cameras.
5. **Domain adaptation:** Investigate methods to improve model performance when production environments differ from training conditions.
6. **Automated quality monitoring:** Integrate anomaly scores and localisation outputs into a broader industrial monitoring dashboard.

## 10. Project Context

This directory is part of **Study A – Industrial Anomaly Detection using PaDiM**, developed under the INDUSAFE AI project by Team Vajra.

The broader project explores intelligent industrial monitoring, automated defect identification, visual inspection, and AI-assisted decision support.

The robustness visualisations serve as supporting experimental evidence for evaluating the reliability of the anomaly detection approach under changing image acquisition conditions.

---

**Project:** INDUSAFE AI  
**Team:** Team Vajra  
**Study:** Study A – Industrial Anomaly Detection  
**Model:** Patch Distribution Modeling (PaDiM)  
**Dataset:** MVTec Anomaly Detection – Bottle Category  
**Directory:** `Study_A/results/robustness_visualisations/`
