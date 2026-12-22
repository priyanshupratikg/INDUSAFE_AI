# PaDiM Evaluation Graphs – Quantitative Performance Analysis

## 1. Overview

This directory contains graphical representations of the quantitative evaluation results obtained during **Study A – Industrial Anomaly Detection Using PaDiM (Patch Distribution Modeling)** under the INDUSAFE AI research project.

The primary objective of these visualizations is to evaluate the performance, localization capability, and computational efficiency of the PaDiM anomaly detection model.

The experiments are conducted using the **MVTec Anomaly Detection (MVTec AD) dataset**, specifically the Bottle category.

The evaluation compares the standard baseline experiment against four controlled image perturbation experiments:

1. Brightness Reduction
2. Gaussian Blur
3. Gaussian Noise
4. Resolution Reduction

These experiments help investigate how changes in input image quality affect the model's anomaly detection performance.

---

## 2. Directory Structure

```text
evaluation_graphs/
│
├── README.md
│
├── image_auroc_robustness.png
│
├── pixel_auroc_robustness.png
│
└── inference_latency.png
```

### File Description

| File | Purpose |
|---|---|
| `README.md` | Documentation of evaluation graphs and metrics |
| `image_auroc_robustness.png` | Comparison of image-level AUROC |
| `pixel_auroc_robustness.png` | Comparison of pixel-level AUROC |
| `inference_latency.png` | Comparison of inference time across experiments |

Each graph represents a different aspect of model performance.

---

## 3. Image-Level AUROC

**File:** `image_auroc_robustness.png`

### 3.1 What is Image AUROC?

Image AUROC stands for Image-level Area Under the Receiver Operating Characteristic Curve.

It evaluates how effectively the model distinguishes between normal and anomalous product images.

For example, consider an industrial bottle inspection system:

- A normal bottle should receive a relatively low anomaly score.
- A defective bottle should receive a relatively high anomaly score.

Image AUROC measures how well the model separates these two groups across different anomaly-score thresholds.

### 3.2 Why is this metric important?

In industrial manufacturing, the first requirement is to identify whether a product is potentially defective.

Image AUROC helps determine the model's overall ability to distinguish normal products from defective ones.

### 3.3 Experimental Results

| Condition | Image AUROC |
|---|---:|
| Original Baseline | 0.9976 |
| Brightness Reduction | 0.9833 |
| Gaussian Blur | 0.9968 |
| Gaussian Noise | 0.9968 |
| Resolution Reduction | 0.9976 |

### 3.4 Interpretation

The baseline achieves an Image AUROC of 0.9976, indicating strong image-level discrimination on the evaluated test split.

Brightness reduction produces the largest observed decrease in Image AUROC.

Gaussian blur and Gaussian noise produce relatively small changes, while resolution reduction retains the baseline Image AUROC in the reported results.

---

## 4. Pixel-Level AUROC

**File:** `pixel_auroc_robustness.png`

### 4.1 What is Pixel AUROC?

Pixel AUROC evaluates how effectively the model identifies defective regions within an image.

Unlike Image AUROC, which evaluates the entire image, Pixel AUROC examines individual pixel-level anomaly scores.

For example, imagine a bottle containing a small surface scratch.

A good anomaly detection system should not only identify the bottle as potentially defective but should also highlight the region containing the scratch.

Pixel AUROC measures the model's ability to distinguish anomalous pixels from normal pixels.

### 4.2 Why is this metric important?

In industrial inspection, identifying the presence of a defect is useful, but locating the defect provides additional information.

Pixel-level evaluation therefore helps assess the quality of anomaly localization.

### 4.3 Experimental Results

| Condition | Pixel AUROC |
|---|---:|
| Original Baseline | 0.9821 |
| Brightness Reduction | 0.9569 |
| Gaussian Blur | 0.9823 |
| Gaussian Noise | 0.9789 |
| Resolution Reduction | 0.9823 |

### 4.4 Interpretation

The baseline Pixel AUROC is 0.9821, demonstrating strong pixel-level discrimination on the evaluated test split.

Brightness reduction causes the largest observed decrease in localization performance.

Gaussian blur and resolution reduction retain values slightly above the baseline, while Gaussian noise produces a small decrease.

These results indicate that the effect of image degradation differs depending on the perturbation applied.

---

## 5. Inference Latency

**File:** `inference_latency.png`

### 5.1 What is Inference Latency?

Inference latency represents the time taken by the model to process an input image and generate its prediction.

It is measured in milliseconds per image (ms/image).

For example, if an industrial inspection system processes a bottle image and generates an anomaly prediction, the time taken for that operation contributes to inference latency.

### 5.2 Why is latency important?

Industrial inspection systems may need to examine large numbers of products.

A model with high detection quality but excessive processing time may be difficult to integrate into high-speed manufacturing environments.

Latency evaluation helps understand the computational requirements of the model.

### 5.3 Experimental Considerations

The baseline and robustness experiments should be interpreted separately with respect to their execution conditions.

The exported baseline latency is approximately 123.7292 ms/image.

The robustness measurements are reported separately in the experimental results table.

Latency can vary depending on:

- Hardware configuration.
- CPU or GPU execution.
- Feature extraction overhead.
- Image preprocessing.
- Batch size.
- Runtime environment.

Therefore, latency comparisons should only be made when the measurement conditions are consistent.

---

## 6. Robustness Experiment Design

The evaluation investigates the effect of four image perturbations.

### 6.1 Brightness Reduction

The brightness of the original image is reduced.

**Purpose:** To investigate the model's sensitivity to darker imaging conditions.

**Industrial relevance:** Manufacturing environments may experience variations in lighting intensity.

### 6.2 Gaussian Blur

A Gaussian blur operation is applied to the input image.

**Purpose:** To examine the impact of reduced image sharpness.

**Industrial relevance:** Camera focus problems and motion blur can reduce image clarity.

### 6.3 Gaussian Noise

Random Gaussian noise is introduced into the input image.

**Purpose:** To investigate the effect of image noise on anomaly detection.

**Industrial relevance:** Industrial cameras and image acquisition systems may produce noisy images.

### 6.4 Resolution Reduction

The input image resolution is reduced.

**Purpose:** To evaluate the model's response when fine image details become less visible.

**Industrial relevance:** Lower-resolution cameras and image compression can affect defect visibility.

---

## 7. Consolidated Experimental Results

The following table summarizes the reported evaluation measurements.

| Experiment | Image AUROC | Pixel AUROC |
|---|---:|---:|
| Baseline | 0.9976 | 0.9821 |
| Brightness Reduction | 0.9833 | 0.9569 |
| Gaussian Blur | 0.9968 | 0.9823 |
| Gaussian Noise | 0.9968 | 0.9789 |
| Resolution Reduction | 0.9976 | 0.9823 |

### Key Findings

1. The baseline experiment demonstrates strong image-level and pixel-level performance.
2. Brightness reduction has the largest observed negative impact on both AUROC measurements.
3. Gaussian blur produces only a small change in the reported metrics.
4. Gaussian noise produces a small reduction in pixel-level performance.
5. Resolution reduction retains strong performance under the tested configuration.

These findings indicate that the model responds differently to different forms of image degradation.

---

## 8. Understanding the Relationship Between the Three Graphs

The three evaluation graphs measure complementary aspects of the model.

| Evaluation Graph | Research Question |
|---|---|
| Image AUROC | Can the model distinguish normal products from defective products? |
| Pixel AUROC | Can the model identify where the defect is located? |
| Inference Latency | How much time does the model require to generate predictions? |

Together, these measurements provide a broader evaluation of anomaly detection performance.

A model should ideally demonstrate:

- Strong image-level discrimination.
- Accurate pixel-level localization.
- Acceptable inference time.

No single metric is sufficient to describe all aspects of model performance.

---

## 9. Role in the INDUSAFE AI Framework

The evaluation graphs form an important part of the experimental evidence for Study A.

They support:

- Quantitative comparison of different experimental conditions.
- Evaluation of model reliability.
- Identification of sensitivity to imaging variations.
- Performance reporting in research documentation.
- Evidence-based discussion during project presentations and viva examinations.

These results can also guide future improvements to the industrial visual inspection pipeline.

---

## 10. Limitations

The current evaluation has several limitations:

1. The experiments focus on the MVTec AD Bottle category.
2. The baseline evaluation uses 83 test images.
3. Only four selected image perturbations are investigated.
4. AUROC does not directly measure practical defect severity.
5. Latency depends on hardware and execution conditions.
6. Performance on additional industrial product categories requires separate validation.
7. Results from controlled perturbations do not guarantee performance under every real-world imaging condition.

---

## 11. Future Scope

Further experiments can investigate:

- Additional industrial product categories.
- More realistic lighting variations.
- Different noise intensities.
- Multiple image-resolution configurations.
- Alternative pretrained feature extractors.
- Other industrial anomaly detection architectures.
- GPU and CPU inference comparisons.
- Optimized inference pipelines.
- Real-time industrial camera integration.

---

## 12. Conclusion

The `evaluation_graphs` directory provides a visual summary of the quantitative performance evaluation performed during Study A.

Image AUROC measures image-level anomaly discrimination, Pixel AUROC evaluates anomaly localization, and inference latency provides information about computational efficiency.

The robustness experiments further investigate how different image-quality variations influence model performance.

Together, these graphs provide an important foundation for interpreting the PaDiM experimental results and assessing its potential applicability to industrial visual inspection.

---

**Project:** INDUSAFE AI  
**Research Team:** Team Vajra  
**Study:** Study A – Industrial Anomaly Detection  
**Model:** PaDiM (Patch Distribution Modeling)  
**Dataset:** MVTec AD – Bottle Category  
**Evaluation Metrics:** Image AUROC, Pixel AUROC, Inference Latency  
**Output Format:** PNG
