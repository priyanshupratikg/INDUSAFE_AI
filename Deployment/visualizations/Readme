# YOLOv8s – Training, Evaluation and Visualisation Results

## 1. Overview

This directory contains the visualisation outputs generated during **Study B – PPE Detection and Worker Safety Monitoring** under the INDUSAFE AI project by Team Vajra.

The visualisations document the development and evaluation of the YOLOv8s-based object detection model, including training performance, inference behaviour, dataset distribution, error analysis and robustness testing.

These outputs provide visual evidence of the model's learning process, detection capabilities and potential limitations in industrial safety monitoring scenarios.

## 2. Directory Structure

```text
visualizations/
│
├── README.md
│
├── audit_overview.png
├── background_samples.png
│
├── split_samples.png
│
├── training_baseline_yolov8s_640.png
├── training_improved_yolov8s_960.png
│
├── inference_demo.png
├── robustness_degradation.png
│
├── error_test_FN_missed.png
├── error_test_FN_wrong_class.png
├── error_test_FP_background.png
├── error_test_FP_duplicate.png
├── error_test_FP_poor_localization.png
├── error_test_FP_wrong_class.png
│
├── error_val_FN_missed.png
├── error_val_FN_wrong_class.png
├── error_val_FP_background.png
├── error_val_FP_duplicate.png
├── error_val_FP_poor_localization.png
└── error_val_FP_wrong_class.png
```

## 3. Training Visualisations

### 3.1 Baseline YOLOv8s Training

**File:** `training_baseline_yolov8s_640.png`

Contains the training visualisations associated with the baseline YOLOv8s model trained using a 640-pixel image size.

It provides insight into the model's learning behaviour and training performance.

### 3.2 Improved YOLOv8s Training

**File:** `training_improved_yolov8s_960.png`

Contains training visualisations for the improved YOLOv8s configuration using a 960-pixel image size.

The experiment investigates the effect of higher input resolution on object detection and localisation performance.

## 4. Dataset and Audit Visualisations

### audit_overview.png

Provides an overview of the dataset audit and associated inspection results.

### background_samples.png

Displays background samples used to understand the visual characteristics of the dataset and identify potential background-related detection errors.

### split_samples.png

Presents representative samples from the dataset splits, supporting visual inspection of the training, validation and testing data.

## 5. Inference and Robustness Visualisations

### inference_demo.png

Demonstrates the model's inference behaviour on visual inputs, showing the detection outputs produced by the trained YOLOv8s model.

### robustness_degradation.png

Illustrates the model's detection behaviour under degraded or challenging visual conditions.

It helps examine potential limitations in industrial environments where image quality and visibility may vary.

## 6. Error Analysis Visualisations

The error analysis images categorise common detection mistakes observed during model evaluation.

Both test and validation error visualisations are included.

### 6.1 False Negatives (FN)

False negatives occur when an actual object is present but the model fails to detect it.

| File | Description |
|---|---|
| error_test_FN_missed.png | Missed detections in test data |
| error_test_FN_wrong_class.png | Actual objects incorrectly classified or missed |
| error_val_FN_missed.png | Missed detections in validation data |
| error_val_FN_wrong_class.png | Classification-related errors in validation data |

### 6.2 False Positives (FP)

False positives occur when the model predicts an object where the prediction is incorrect.

| File | Description |
|---|---|
| error_test_FP_background.png | Background regions incorrectly detected as objects |
| error_test_FP_duplicate.png | Multiple detections for the same object |
| error_test_FP_poor_localization.png | Incorrect bounding-box localisation |
| error_test_FP_wrong_class.png | Incorrect predicted class |
| error_val_FP_background.png | Background-related false detections |
| error_val_FP_duplicate.png | Duplicate predictions |
| error_val_FP_poor_localization.png | Poor bounding-box localisation |
| error_val_FP_wrong_class.png | Incorrect class predictions |

## 7. Research Significance

These visualisations support a systematic understanding of YOLOv8s performance beyond a single accuracy metric.

They help investigate:

- Model learning and convergence.
- Dataset quality and distribution.
- Object detection and localisation behaviour.
- False positive and false negative patterns.
- Performance under challenging visual conditions.
- Potential improvements for industrial PPE monitoring.

## 8. Role in INDUSAFE AI

Study B contributes to the broader INDUSAFE AI vision of intelligent industrial safety monitoring.

The current research prototype focuses on computer-vision-based detection and provides a foundation for future enhancements such as real-time camera monitoring, automated safety compliance assessment, risk identification and AI-assisted decision support.

---

**INDUSAFE AI | TEAM VAJRA**

*Study B – YOLOv8s-based PPE Detection and Worker Safety Monitoring.*
