# PaDiM Evaluation Graphs

## Overview

This directory contains graphical representations of the quantitative evaluation results obtained during **Study A – Industrial Anomaly Detection using PaDiM** under the INDUSAFE AI project.

The graphs compare the baseline performance of the PaDiM model against four controlled imaging perturbations using the MVTec Anomaly Detection (MVTec AD) Bottle category.

These visualisations help assess the model's detection performance, localisation capability and computational efficiency.

## Directory Contents

```text
evaluation_graphs/
│
├── README.md
├── image_auroc_robustness.png
├── pixel_auroc_robustness.png
└── inference_latency.png
```

## 1. Image-Level AUROC

**File:** `image_auroc_robustness.png`

This graph compares image-level anomaly detection performance across the baseline and robustness experiments.

Image AUROC measures how effectively the model distinguishes an anomalous product image from a normal product image.

A higher AUROC indicates better image-level discrimination.

## 2. Pixel-Level AUROC

**File:** `pixel_auroc_robustness.png`

This graph illustrates the model's pixel-level anomaly localisation performance.

Pixel AUROC evaluates how effectively the model distinguishes defective pixels from normal pixels using the ground-truth segmentation masks.

It provides an indication of the model's ability to identify the spatial regions associated with defects.

## 3. Inference Latency

**File:** `inference_latency.png`

This graph compares the inference latency across the baseline and robustness evaluation conditions.

Latency represents the time required to process an image and generate an anomaly prediction.

Lower latency indicates faster inference.

The baseline latency was measured on CPU, while robustness measurements should be interpreted according to the respective experimental timing methodology.

## 4. Experimental Conditions

The evaluation includes the following conditions:

| Experiment | Condition |
|---|---|
| E1 | Original M
