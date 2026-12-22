# INDUSAFE AI – YOLOv8s Training, Evaluation and Visualisation Documentation

## 1. Introduction

This directory contains the visualisation resources generated during the development and evaluation of the YOLOv8s-based object detection component of **INDUSAFE AI**.

The visualisations belong to **Study B – PPE Detection and Worker Safety Monitoring**, which explores the application of computer vision for identifying people and supporting automated workplace safety monitoring.

The purpose of this directory is to maintain organised visual evidence of the model development lifecycle, including dataset inspection, training performance, inference behaviour, robustness assessment and error analysis.

These resources support the technical evaluation, interpretation and presentation of the developed research prototype.

---

## 2. Purpose of Visualisation

Visualisation plays an important role in understanding the behaviour of an object detection model.

While numerical evaluation metrics provide quantitative information about model performance, graphical representations help researchers understand:

- How the model learns during training.
- How the dataset is distributed.
- How predictions differ from expected results.
- Where detection failures occur.
- How the model behaves under challenging conditions.
- Whether incorrect detections are caused by background interference, classification errors or localisation problems.

This directory combines these visual resources to provide a more interpretable view of the model's performance.

---

## 3. Directory Structure

```text
visualizations/
│
├── README.md
│
├── audit_overview.png
├── background_samples.png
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

---

## 4. Dataset Inspection and Analysis

### 4.1 Dataset Audit Overview

**File:** `audit_overview.png`

This visualisation provides an overview of the dataset inspection process.

Dataset auditing is important before training because inconsistencies in image quality, annotations and class distribution can influence the learning process.

The audit helps establish an understanding of the available training resources and their suitability for object detection.

### 4.2 Background Samples

**File:** `background_samples.png`

This visualisation contains representative background samples.

Background images are useful for understanding how the model behaves when relevant objects are absent.

They also help investigate false positive predictions, where the model incorrectly identifies an object in an irrelevant background region.

### 4.3 Dataset Split Samples

**File:** `split_samples.png`

This visualisation represents samples from the dataset partitions.

The dataset is organised into training, validation and testing subsets.

- Training data is used to learn object features.
- Validation data helps assess model performance during development.
- Testing data provides an independent evaluation of the trained model.

Maintaining separate dataset partitions helps reduce evaluation bias.

---

## 5. Model Training Visualisations

### 5.1 Baseline YOLOv8s Training

**File:** `training_baseline_yolov8s_640.png`

This visualisation documents the training behaviour of the baseline YOLOv8s configuration using a 640-pixel input resolution.

It provides graphical evidence of the initial model training experiment.

Training curves are useful for examining:

- Changes in training loss.
- Changes in validation loss.
- Detection performance across epochs.
- Learning stability.
- Potential overfitting or underfitting.

### 5.2 Improved YOLOv8s Training

**File:** `training_improved_yolov8s_960.png`

This visualisation documents the improved YOLOv8s configuration using a 960-pixel input resolution.

The experiment provides a basis for studying the influence of input resolution on object detection.

Higher input resolution can preserve additional visual details, which may be useful when detecting smaller objects.

However, it can also increase computational requirements.

The baseline and improved configurations can therefore be examined together to understand the trade-offs between detection performance and computational efficiency.

---

## 6. Inference Demonstration

**File:** `inference_demo.png`

This visualisation demonstrates the inference stage of the object detection pipeline.

Inference refers to the process in which a trained model receives an image and generates predictions.

The model analyses visual patterns and produces object detection outputs that can be examined through the application interface.

The demonstration provides a visual representation of how the trained model can be used beyond the training environment.

It also supports the integration of the detection component into the broader INDUSAFE AI deployment framework.

---

## 7. Robustness and Degradation Analysis

**File:** `robustness_degradation.png`

Industrial monitoring environments can contain several challenging visual conditions.

Examples include:

- Reduced image brightness.
- Poor image quality.
- Visual noise.
- Partial obstruction.
- Changes in illumination.
- Complex backgrounds.

Robustness analysis helps investigate whether the detection model continues to identify relevant objects under altered visual conditions.

The degradation visualisation provides supporting evidence for examining the sensitivity of the model to changes in input quality.

Such analysis is important when considering the future integration of CCTV and IP camera feeds.

---

## 8. Error Analysis

Error analysis is essential for understanding the limitations of an object detection model.

A model may achieve satisfactory overall evaluation metrics while still producing incorrect predictions in particular situations.

The error visualisations are divided into false negatives and false positives.

### 8.1 False Negative Analysis

A false negative occurs when an actual object is not correctly detected by the model.

#### Missed Detection

**Files:**
- `error_test_FN_missed.png`
- `error_val_FN_missed.png`

These visualisations represent cases where an expected object is missed.

Possible reasons include:

- Partial visibility.
- Occlusion.
- Small object size.
- Insufficient visual information.
- Difficult background conditions.

#### Wrong Classification

**Files:**
- `error_test_FN_wrong_class.png`
- `error_val_FN_wrong_class.png`

These visualisations represent incorrect class predictions in the analysed examples.

Such errors can affect the reliability of automated monitoring systems.

### 8.2 False Positive Analysis

A false positive occurs when the model generates an incorrect detection.

#### Background False Positives

**Files:**
- `error_test_FP_background.png`
- `error_val_FP_background.png`

These examples help examine instances where background patterns may be interpreted as relevant objects.

#### Duplicate Detections

**Files:**
- `error_test_FP_duplicate.png`
- `error_val_FP_duplicate.png`

These examples represent duplicate predictions associated with an object.

Duplicate detections can affect the clarity and reliability of the final output.

#### Poor Localisation

**Files:**
- `error_test_FP_poor_localization.png`
- `error_val_FP_poor_localization.png`

These examples represent predictions where the bounding box does not adequately match the actual object location.

Accurate localisation is important for interpreting detection outputs.

#### Incorrect Classification

**Files:**
- `error_test_FP_wrong_class.png`
- `error_val_FP_wrong_class.png`

These examples help identify incorrect class assignments made by the detection model.

---

## 9. Validation and Testing Comparison

The error analysis resources include both validation and testing examples.

The distinction is important:

**Validation analysis**

Used during model development to understand performance and identify areas requiring improvement.

**Testing analysis**

Used to examine the final model's behaviour on the held-out test data.

Analysing both provides a more complete understanding of model behaviour and potential generalisation issues.

---

## 10. Importance in Industrial Safety Monitoring

The visualisation resources support the broader research objective of INDUSAFE AI.

In an industrial environment, automated monitoring systems must be evaluated not only on their ability to detect objects but also on their consistency and reliability.

The documented experiments help investigate:

1. Object detection performance.
2. Training stability.
3. Generalisation behaviour.
4. Incorrect detection patterns.
5. Robustness under changing visual conditions.
6. Potential improvements for practical monitoring.

These findings can guide future development of intelligent workplace safety applications.

---

## 11. Future Development

The visualisation framework can be expanded as the research progresses.

Potential additions include:

- Real-time detection visualisations.
- CCTV-based monitoring demonstrations.
- Detection confidence distribution plots.
- Per-class precision and recall comparisons.
- Confusion matrix visualisations.
- Precision-recall curves.
- Additional robustness experiments.
- Detection performance under low-light conditions.
- Temporal detection analysis.
- Comparative evaluation of additional object detection architectures.

Future visualisations may also integrate safety violation detection and automated incident analysis.

---

## 12. Repository Organisation and Maintenance

To maintain consistency:

- Use descriptive filenames for every visualisation.
- Keep training and evaluation outputs separate from application source code.
- Preserve original experimental outputs.
- Avoid replacing evaluation results without documenting the corresponding experiment.
- Maintain separate validation and testing error examples.
- Update this README when new visualisation categories are introduced.

All images should be retained in their original resolution wherever possible to preserve useful experimental details.

---

## 13. Project Information

**Project:** INDUSAFE AI – Industrial Safety and Anomaly Detection

**Team:** Team Vajra

**Study:** Study B – PPE Detection and Worker Safety Monitoring

**Model:** YOLOv8s

**Framework:** Ultralytics

**Application Integration:** Streamlit

**Repository Module:** Deployment / Visualizations

**Project Stage:** Research Prototype

---

## 14. Conclusion

The visualisation directory provides an organised collection of experimental evidence supporting the development and evaluation of the YOLOv8s-based object detection component.

By documenting training behaviour, dataset characteristics, inference demonstrations, robustness experiments and detection errors, these resources help make the research process more transparent and interpretable.

The visualisations also provide a foundation for future improvements towards an intelligent industrial safety monitoring framework.

# INDUSAFE AI – Comprehensive YOLOv8s Visualisation and Experimental Analysis

## 15. Experimental Documentation Methodology

The visualisation directory follows a structured documentation approach intended to preserve the evidence generated throughout the model development lifecycle.

Rather than storing experimental images without context, each visualisation is associated with a particular stage of the research process.

The documentation methodology consists of five major stages:

1. Dataset inspection and preparation.
2. Model training and configuration comparison.
3. Inference and prediction analysis.
4. Robustness evaluation.
5. Error identification and interpretation.

This organisation makes it easier for researchers and reviewers to understand the relationship between the experimental procedure and its corresponding outputs.

## 16. Understanding the YOLOv8s Detection Pipeline

YOLOv8s is a lightweight variant of the YOLO object detection architecture.

Object detection involves two related tasks:

- Classification: identifying the category of an object.
- Localisation: determining the position of an object within an image.

The model processes an input image and generates bounding-box predictions, class labels and confidence scores.

The general detection workflow can be represented as follows:

```text
Input Image
     |
     v
Image Preprocessing
     |
     v
YOLOv8s Detection Model
     |
     v
Feature Extraction
     |
     v
Object Prediction
     |
     v
Bounding Box Generation
     |
     v
Confidence Evaluation
     |
     v
Final Detection Output
```

The visualisation resources in this directory help examine the different stages of this process.

## 17. Understanding Training Behaviour

Training visualisations provide information about how the model learns from the available dataset.

During training, the model adjusts its parameters to minimise prediction errors.

Loss functions provide a numerical representation of these errors.

### 17.1 Training Loss

Training loss measures the error associated with predictions on the training dataset.

A decreasing training loss generally indicates that the model is learning patterns from the training examples.

However, a low training loss alone does not guarantee good generalisation.

### 17.2 Validation Loss

Validation loss measures the model's error on data that is not directly used for parameter updates.

It helps assess whether the model is learning patterns that generalise beyond the training samples.

### 17.3 Overfitting

Overfitting occurs when a model learns the training examples too closely and performs less effectively on unseen data.

Comparing training and validation curves helps identify possible overfitting.

### 17.4 Underfitting

Underfitting occurs when the model is unable to learn sufficient patterns from the available data.

It may result from insufficient training, unsuitable model capacity or inadequate feature learning.

The training visualisations provide supporting evidence for examining these possibilities.

## 18. Baseline and Improved Configuration Comparison

The repository contains visualisations from two YOLOv8s training configurations.

| Parameter | Baseline | Improved |
|---|---|---|
| Architecture | YOLOv8s | YOLOv8s |
| Input resolution | 640 | 960 |
| Purpose | Initial training experiment | Improved configuration experiment |
| Documentation | Training visualisation | Training visualisation |

The comparison is useful for understanding the influence of image resolution.

A higher resolution can preserve smaller visual details, potentially helping the model identify objects that occupy relatively few pixels.

However, higher resolution also increases computational requirements.

The actual performance improvement must be determined using comparable evaluation metrics rather than assuming that higher resolution automatically produces better results.

## 19. Understanding Object Detection Errors

Detection errors are important because they reveal specific weaknesses that aggregate performance metrics may conceal.

### 19.1 False Negative

A false negative represents an object that should have been detected but was not correctly identified.

In industrial safety monitoring, missed detections can reduce the reliability of automated observation.

Examples include:

- An object partially hidden behind another object.
- A person appearing at the edge of an image.
- A small object in a distant region.
- An object with insufficient visual contrast.

### 19.2 False Positive

A false positive represents an incorrect prediction generated by the model.

Examples include:

- Background patterns incorrectly identified as objects.
- Duplicate bounding boxes.
- Incorrect object categories.
- Bounding boxes placed around irrelevant regions.

False positives can reduce the usefulness of automated monitoring by generating unnecessary detections.

### 19.3 Classification Error

A classification error occurs when the model identifies an object but assigns an incorrect category.

This is particularly important when different object categories require different monitoring or safety responses.

### 19.4 Localisation Error

Localisation error occurs when a predicted bounding box does not sufficiently overlap with the actual object.

Accurate localisation is important for interpreting model predictions and supporting downstream analysis.

## 20. Why Validation and Test Error Analysis Are Separate

Validation and test datasets serve different purposes.

The validation dataset is used during model development to examine performance and guide configuration decisions.

The test dataset is reserved for independent evaluation.

Keeping their error visualisations separate makes it easier to understand whether a problem is observed during development, final testing or both.

This distinction also helps prevent inappropriate tuning based on the held-out test results.

## 21. Robustness Evaluation Considerations

A practical industrial monitoring system may encounter environmental changes that are not fully represented in its training dataset.

Examples include:

- Different illumination conditions.
- Camera positioning changes.
- Image compression.
- Motion blur.
- Partial object visibility.
- Cluttered backgrounds.

Robustness experiments help investigate how sensitive the model is to such changes.

The `robustness_degradation.png` visualisation is maintained as part of this experimental documentation.

For future experiments, additional quantitative measurements should accompany the visual evidence so that performance changes can be compared objectively.

## 22. Dataset Quality and Its Influence on Detection

Dataset quality directly influences the learning process.

A dataset containing inconsistent annotations, insufficient examples or significant class imbalance may affect model performance.

The dataset visualisations help document the characteristics of the available samples.

Important dataset considerations include:

**Image quality:** Images should contain sufficient visual information for the intended detection task.

**Annotation consistency:** Bounding boxes should accurately represent the objects.

**Class representation:** Relevant categories should have adequate representation.

**Dataset separation:** Training, validation and test data should be appropriately separated.

**Background diversity:** The model should encounter different environmental backgrounds to reduce dependence on specific visual patterns.

These considerations are important when preparing future iterations of the detection model.

## 23. Visualisation Naming Convention

A consistent naming convention makes experimental resources easier to locate.

The current naming pattern uses descriptive terms indicating the experiment or error category.

Examples:

| Prefix or Pattern | Meaning |
|---|---|
| `training_` | Training experiment |
| `error_test_` | Test dataset error example |
| `error_val_` | Validation dataset error example |
| `error_test_FN_` | Test false negative |
| `error_test_FP_` | Test false positive |
| `inference_` | Inference demonstration |
| `robustness_` | Robustness experiment |
| `background_` | Background analysis |
| `split_` | Dataset partition visualisation |

Future visualisations should follow the same convention to maintain consistency.

## 24. Reproducibility and Experiment Tracking

Reproducibility is an important consideration in machine learning research.

Researchers should be able to understand how a particular visualisation was generated and which experiment it represents.

For future experiments, the following information should be recorded:

- Experiment identifier.
- Model architecture.
- Training configuration.
- Input image resolution.
- Dataset version.
- Training and validation settings.
- Evaluation dataset.
- Relevant evaluation metrics.
- Date of experiment.
- Output filename.

Recording these details helps distinguish results generated under different configurations.

It also reduces confusion when comparing multiple experimental versions.

## 25. Model Evaluation Beyond Visual Inspection

Visualisations provide qualitative evidence, but they should be interpreted alongside quantitative evaluation metrics.

Some useful object detection metrics include:

### Precision

Precision measures how many predicted positive detections are correct.

Higher precision generally indicates fewer false positive predictions.

### Recall

Recall measures how many actual positive objects are successfully detected.

Higher recall generally indicates fewer missed objects.

### Mean Average Precision

mAP summarises detection performance across object categories and evaluation thresholds.

Common variants include:

- mAP@0.50
- mAP@0.50:0.95

### Intersection over Union

IoU measures the overlap between a predicted bounding box and the corresponding ground-truth bounding box.

These metrics complement the error visualisations and provide a quantitative basis for evaluating the detection model.

Actual metric values should be reported from the corresponding experiment outputs.

## 26. Application Integration and Visual Evidence

The visualisation resources also support the application-level deployment of the detection component.

The deployment workflow connects the trained model with an application interface.

The general integration process involves:

1. Loading the trained model weights.
2. Preparing the input image.
3. Performing model inference.
4. Processing the generated predictions.
5. Displaying the detection results.
6. Examining the visual output.

This integration helps demonstrate how a trained model can be incorporated into an accessible software application.

## 27. Limitations of Visualisation-Based Evaluation

Although graphical outputs provide useful insights, they have certain limitations.

- A small number of examples may not represent the complete dataset.
- Visual inspection can be subjective.
- A successful demonstration does not establish production-level reliability.
- Graphical results do not independently prove real-time performance.
- Robustness under one degradation condition does not guarantee robustness under all environmental conditions.

Therefore, visualisation should be combined with systematic quantitative testing and additional real-world validation.

## 28. Research and Development Roadmap

The current visualisation directory provides a foundation for future experimental expansion.

### Phase 1 – Existing Research Prototype

- Dataset inspection.
- YOLOv8s training.
- Baseline and improved configuration experiments.
- Inference demonstrations.
- Validation and test error analysis.
- Robustness visualisation.

### Phase 2 – Extended Detection Experiments

- Additional training configurations.
- Per-class performance analysis.
- Expanded environmental testing.
- More comprehensive error categorisation.
- Comparative model evaluation.

### Phase 3 – Application Enhancement

- Improved image-based inference.
- Integration of additional monitoring features.
- Better visual reporting.
- Structured experiment tracking.

### Phase 4 – Major Project Expansion

- Live camera integration.
- Continuous workplace monitoring.
- Automated safety violation analysis.
- Incident detection and logging.
- Risk assessment.
- Intelligent alert generation.
- Centralised industrial monitoring dashboard.

These phases describe potential development directions and should not be interpreted as features already implemented.

## 29. Maintenance Guidelines

The visualisation repository should be maintained using the following practices:

1. Store each visualisation in the appropriate directory.
2. Use descriptive and consistent filenames.
3. Preserve original experimental outputs.
4. Document new experiments when adding images.
5. Avoid mixing unrelated research outputs.
6. Keep validation and test evidence separate.
7. Update the documentation when new categories are introduced.
8. Ensure that reported metric values correspond to actual experiment results.
9. Avoid committing temporary files and unrelated screenshots.
10. Maintain a clear distinction between completed and planned features.

## 30. Final Remarks

The visualisation directory is an important component of the INDUSAFE AI research repository.

It provides a structured record of the development and evaluation process associated with the YOLOv8s detection model.

By combining training plots, dataset visualisations, inference examples, robustness experiments and error analysis, the directory supports a more transparent understanding of the model's capabilities and limitations.

The documented work contributes to the broader objective of developing an intelligent industrial monitoring framework that can eventually integrate computer vision, automated safety assessment and AI-assisted decision support.

**INDUSAFE AI – Building towards safer workplaces and smarter manufacturing.**

*Team Vajra | Research and Development*
