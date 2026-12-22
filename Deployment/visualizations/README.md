# INDUSAFE AI: YOLOv8s Visualisation and Experimental Analysis

> Visual evidence from the development and evaluation of the YOLOv8s detection model for industrial safety monitoring.

**Team Vajra | Research and Development**

## Contents

- [Overview](#overview)
- [Detection pipeline](#detection-pipeline)
- [Training configurations](#training-configurations)
- [Naming convention](#naming-convention)
- [Reading the results](#reading-the-results)
- [Evaluation metrics](#evaluation-metrics)
- [Application integration](#application-integration)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing and maintenance](#contributing-and-maintenance)

## Overview

This directory records each stage of the model development lifecycle:

1. Dataset inspection and preparation
2. Model training and configuration comparison
3. Inference and prediction analysis
4. Robustness evaluation
5. Error identification and interpretation

## Detection pipeline

YOLOv8s is a lightweight YOLO variant that both **classifies** and **localises** objects.

```mermaid
flowchart LR
    A[Input image] --> B[Preprocessing]
    B --> C[YOLOv8s]
    C --> D[Boxes, classes and confidence]
    D --> E[Detection output]
```

## Training configurations

| Parameter        | Baseline                    | Improved                  |
|------------------|-----------------------------|---------------------------|
| Architecture     | YOLOv8s                     | YOLOv8s                   |
| Input resolution | 640                         | 960                       |
| Purpose          | Initial training experiment | Improved configuration    |

A higher input resolution can preserve small details, but costs more compute. Any improvement should be confirmed with comparable evaluation metrics.

## Naming convention

| Prefix           | Meaning                         |
|------------------|---------------------------------|
| `training_`      | Training experiment             |
| `inference_`     | Inference demonstration         |
| `error_val_`     | Validation set error example    |
| `error_test_`    | Test set error example          |
| `error_test_FN_` | Test set false negative         |
| `error_test_FP_` | Test set false positive         |
| `robustness_`    | Robustness experiment           |
| `background_`    | Background analysis             |
| `split_`         | Dataset partition visualisation |

## Reading the results

### Training curves

- **Overfitting:** training loss keeps falling while validation loss stalls or rises.
- **Underfitting:** both losses stay high.

### Error types

| Error          | What it means                                    |
|----------------|--------------------------------------------------|
| False negative | A real object is missed (e.g. occluded or small) |
| False positive | A detection with no matching object              |
| Classification | Object found, wrong category                     |
| Localisation   | Box overlaps poorly with the actual object       |

### Validation vs test errors

Validation data guides configuration decisions. Test data is held out for independent evaluation and **should not be used for tuning**. Their error examples are kept separate.

### Robustness

`robustness_degradation.png` documents sensitivity to degraded conditions. Relevant factors to test include lighting, camera position, compression, motion blur, partial visibility and clutter.

## Evaluation metrics

Visual examples should be read alongside quantitative results.

| Metric        | Measures                                        |
|---------------|-------------------------------------------------|
| Precision     | Share of predicted detections that are correct  |
| Recall        | Share of actual objects that are detected       |
| mAP@0.50      | Average precision across classes at IoU 0.50    |
| mAP@0.50:0.95 | Average precision across stricter IoU thresholds |
| IoU           | Overlap between predicted and ground-truth boxes |

Report metric values only from the corresponding experiment outputs.

## Application integration

The application loads the trained weights, prepares the input image, runs inference, processes the predictions and displays the detections for review.

## Limitations

- A few examples may not represent the full dataset.
- Visual inspection is subjective.
- A successful demo does not establish production-level reliability or real-time performance.
- Robustness to one kind of degradation does not imply robustness to others.

Systematic quantitative testing and real-world validation are still needed.

## Roadmap

Phase 1 is the existing research prototype. **Phases 2 to 4 are planned and not yet implemented.**

- [x] **Phase 1, research prototype:** dataset inspection, training, baseline and improved experiments, inference demos, error analysis, robustness visualisation
- [ ] **Phase 2, extended experiments:** more configurations, per-class analysis, wider environmental testing, error categorisation, model comparison
- [ ] **Phase 3, application enhancement:** better inference, more monitoring features, visual reporting, experiment tracking
- [ ] **Phase 4, major expansion:** live camera monitoring, violation analysis, incident logging, risk assessment, alerts, central dashboard

## Contributing and maintenance

**When adding a visualisation:**

- Put it in the appropriate directory and follow the naming convention.
- Preserve original experimental outputs.
- Keep validation and test evidence separate.
- Update this README if you add a new category.
- Leave out temporary files and unrelated screenshots.

**Record for every experiment:** experiment ID, date, architecture, training and validation settings, input resolution, dataset version, evaluation dataset, metrics and output filename.

**Dataset checks:** image quality, annotation consistency, class balance, split separation and background diversity.

---

**INDUSAFE AI: Building towards safer workplaces and smarter manufacturing.**
