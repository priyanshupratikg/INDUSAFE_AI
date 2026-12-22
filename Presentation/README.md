# INDUSAFE AI — Complete Project Presentation & Research Documentation

<p align="center">

# INDUSAFE AI
### Agentic AI-Based Industrial Safety, Quality Inspection and Anomaly Detection Framework

**Team Vajra | Machine Learning Projects with Python (CSE4192)**

**Minor Project – 7th Semester**

</p>

---

## 1. Introduction

INDUSAFE AI is a research-oriented intelligent industrial monitoring framework developed by Team Vajra. The project explores how Artificial Intelligence, Computer Vision, Deep Learning and automated decision-support mechanisms can contribute to safer workplaces, improved industrial quality inspection and more efficient manufacturing operations.

Traditional industrial inspection and workplace safety monitoring frequently depend on manual observation, periodic inspections and human intervention. Although these methods remain important, they can be time-consuming, inconsistent and difficult to scale across large industrial environments.

INDUSAFE AI explores the use of computer vision-based intelligence to assist industrial operators in identifying product defects, monitoring personal protective equipment (PPE) compliance and understanding potential workplace safety risks.

The project is divided into two complementary research studies:

1. **Study A – Industrial Anomaly Detection using PaDiM**
2. **Study B – PPE Detection and Worker Safety Monitoring using YOLOv8**

Together, these studies investigate two important aspects of industrial intelligence: product quality assurance and workplace safety.

The broader vision is to develop an extensible framework that can eventually combine visual inspection, safety monitoring, risk assessment and intelligent decision support.

---

## 2. Project Vision

The primary vision of INDUSAFE AI is to explore how intelligent visual monitoring systems can support modern industrial environments.

The framework aims to investigate:

- Automated identification of defective industrial products.
- Detection and localisation of visual anomalies.
- Recognition of workers and personal protective equipment.
- Identification of potential PPE compliance violations.
- Visual documentation of detected safety-related events.
- Evaluation of model reliability under changing environmental conditions.
- Development of a foundation for automated risk assessment.
- Future integration of intelligent decision-support mechanisms.

The project follows a modular research approach so that individual AI components can be developed, tested and improved independently before any larger system integration.

---

## 3. Research Objectives

The major objectives of the project are:

### 3.1 Industrial Quality Inspection

Develop an anomaly detection approach capable of learning the appearance of normal industrial products and identifying deviations that may indicate manufacturing defects.

### 3.2 Workplace Safety Monitoring

Investigate object detection techniques for identifying workers and PPE-related objects in industrial environments.

### 3.3 Model Performance Evaluation

Evaluate the developed models using appropriate quantitative metrics, visual inspection outputs and controlled experiments.

### 3.4 Robustness Assessment

Study how changes in image acquisition conditions, such as brightness, blur, noise and resolution, influence anomaly detection performance.

### 3.5 Visual Interpretability

Generate visual outputs that help users understand where anomalies occur and how detection models respond to different input conditions.

### 3.6 Future Intelligent Decision Support

Establish a foundation for integrating model predictions, safety alerts, risk prioritisation and automated reporting into a unified industrial monitoring workflow.

---

## 4. Research Study A – Industrial Anomaly Detection using PaDiM

### 4.1 Overview

Study A focuses on automated industrial defect identification using Patch Distribution Modeling (PaDiM).

Unlike conventional supervised classification approaches, which require labelled examples of different defect categories, PaDiM follows a normal-only training approach.

The model learns the visual characteristics of defect-free products and identifies deviations from the learned normal feature distributions during inference.

The experiments use the MVTec Anomaly Detection (MVTec AD) dataset, specifically the Bottle category.

### 4.2 Research Motivation

In practical manufacturing environments, collecting and labelling every possible defect type can be difficult.

For example, a bottle manufacturing facility may encounter:

- Surface scratches.
- Cracks.
- Broken or damaged sections.
- Contamination.
- Deformations.
- Unexpected visual irregularities.

It is not always possible to collect sufficient labelled samples for every defect category.

PaDiM addresses this challenge by learning from normal samples and identifying unusual visual patterns without requiring a separate training class for every possible defect.

### 4.3 Methodology

The PaDiM workflow consists of the following stages:

1. Loading defect-free industrial product images.
2. Extracting visual features using a pretrained convolutional neural network.
3. Dividing the feature representations into spatial patches.
4. Modelling the distribution of normal feature representations.
5. Computing Mahalanobis distance during inference.
6. Generating anomaly scores for image regions.
7. Producing anomaly heatmaps and image-level predictions.
8. Evaluating the model using quantitative metrics.

### 4.4 Feature Extraction

A pretrained ResNet-18 backbone is used to extract hierarchical visual representations.

The pretrained network provides useful feature information such as:

- Edges.
- Textures.
- Shapes.
- Surface patterns.
- Higher-level visual structures.

The feature extractor is kept frozen during the PaDiM experiment rather than being trained from scratch.

This reduces training requirements and allows the model to use previously learned visual representations.

### 4.5 Mahalanobis Distance

PaDiM models the normal distribution of features at different spatial locations.

During testing, the distance between an observed feature and its learned normal distribution is calculated using Mahalanobis distance.

A larger distance indicates that the observed visual feature is less consistent with normal training patterns.

This distance contributes to the anomaly score and helps identify unusual regions.

### 4.6 Experimental Evaluation

Study A includes:

- Baseline evaluation.
- Image-level anomaly detection.
- Pixel-level anomaly localisation.
- Individual image predictions.
- Anomaly heatmap generation.
- Robustness testing under controlled image perturbations.
- Inference latency measurement.

### 4.7 Robustness Experiments

The model is evaluated under multiple image acquisition conditions.

| Experiment | Purpose |
|---|---|
| Baseline | Establish original model performance. |
| Brightness reduction | Examine sensitivity to darker images. |
| Gaussian blur | Study the effect of reduced image sharpness. |
| Gaussian noise | Evaluate resistance to image noise. |
| Resolution reduction | Examine performance with lower-resolution images. |

These experiments help determine whether the model can maintain reliable anomaly detection when image quality changes.

### 4.8 Evaluation Metrics

The major evaluation metrics include:

**Image AUROC**

Measures how effectively the model separates normal images from anomalous images.

**Pixel AUROC**

Measures how effectively the model distinguishes anomalous pixels from normal pixels.

**Inference Latency**

Measures the time required to process an image.

These metrics provide complementary information about image-level detection, pixel-level localisation and computational efficiency.

---

## 5. Research Study B – PPE Detection and Worker Safety Monitoring

### 5.1 Overview

Study B focuses on computer vision-based detection of personal protective equipment and worker safety-related objects.

Personal protective equipment plays an important role in reducing workplace injuries.

Examples include:

- Safety helmets.
- Protective vests.
- Other protective equipment represented in the selected dataset.

Manual monitoring of PPE compliance across industrial facilities can be challenging, especially in environments involving multiple workers and continuous operations.

This study investigates how object detection models can assist in recognising relevant safety objects from images.

### 5.2 Research Motivation

Consider an industrial manufacturing facility where several workers are operating machinery.

A safety supervisor may need to verify whether workers are wearing the required protective equipment.

A computer vision-based detection system can assist by analysing camera images and identifying objects relevant to safety monitoring.

This can support more consistent visual inspection and provide evidence for further review.

### 5.3 Model and Technology

YOLOv8 is used as the primary object detection framework in this study.

The model predicts:

- Object locations.
- Object categories.
- Confidence scores.
- Bounding boxes.

The detection outputs are used to visualise the objects recognised in the input images.

### 5.4 Training and Evaluation

The study includes baseline and improved YOLOv8 experiments.

Different training configurations are evaluated to understand the effect of model settings and image resolution on detection behaviour.

The repository includes visual outputs from:

- Baseline YOLOv8s training.
- Improved YOLOv8s training.
- Training and evaluation comparisons.
- Validation error analysis.
- Test error analysis.
- Inference demonstrations.

### 5.5 Detection Error Analysis

The visualisation directory contains examples of different detection error categories.

**False Negative – Missed Detection**

An object that should have been detected is not identified by the model.

**False Positive – Background Detection**

The model incorrectly identifies a background region as an object.

**False Positive – Duplicate Detection**

The same physical object receives multiple predicted detections.

**False Positive – Poor Localisation**

The predicted bounding box does not accurately match the object's actual location.

**False Positive – Wrong Class**

The model detects an object but assigns an incorrect category.

**False Negative – Wrong Class**

The model fails to identify the correct object category.

These examples help analyse limitations beyond simply looking at the overall detection score.

---

## 6. Relationship Between Study A and Study B

Both studies address different but complementary industrial requirements.

| Aspect | Study A | Study B |
|---|---|---|
| Main objective | Product quality inspection | Workplace safety monitoring |
| AI approach | Anomaly detection | Object detection |
| Model | PaDiM | YOLOv8 |
| Feature extraction | Frozen ResNet-18 | YOLOv8 backbone |
| Main output | Anomaly scores and heatmaps | Bounding boxes and class predictions |
| Main application | Detecting defective products | Identifying workers and PPE-related objects |
| Evaluation focus | Image AUROC, Pixel AUROC, latency | Object detection performance and error analysis |

The two studies should be understood as separate research prototypes within the broader INDUSAFE AI vision, rather than a fully integrated production-ready system.

---

## 7. Proposed Overall System Architecture

The long-term INDUSAFE AI framework can be organised into the following conceptual modules:

1. **Visual Input Module:** Receives images or frames from industrial cameras.
2. **Image Processing Module:** Performs image preparation and preprocessing.
3. **Quality Inspection Module:** Uses PaDiM-based anomaly detection.
4. **Safety Monitoring Module:** Uses YOLOv8-based PPE and object detection.
5. **Analysis Module:** Processes model predictions and evaluation outputs.
6. **Risk Assessment Module:** Prioritises detected events based on defined rules and severity.
7. **Decision Support Module:** Provides information to operators and supervisors.
8. **Visualisation Module:** Displays detection results, anomaly heatmaps and monitoring information.

The conceptual workflow is:

```text
       INDUSTRIAL CAMERA INPUT
                 |
                 v
          IMAGE PROCESSING
                 |
          +------+------+
          |             |
          v             v
    STUDY A          STUDY B
     PaDiM            YOLOv8
          |             |
          v             v
    ANOMALY          PPE / OBJECT
    DETECTION         DETECTION
          |             |
          v             v
    HEATMAPS         BOUNDING BOXES
          |             |
          +------+------+
                 |
                 v
          FUTURE INTEGRATION
                 |
                 v
          RISK ASSESSMENT
                 |
                 v
       INTELLIGENT DECISION SUPPORT
                 |
                 v
        INDUSTRIAL DASHBOARD
```

This architecture represents the proposed direction for future development, not a claim that every module is already implemented.

---

## 8. Presentation Files

This directory contains the official presentation documents prepared for the INDUSAFE AI minor project.

| File | Format | Purpose |
|---|---|---|
| `A-105_PPT_Minorproject.pptx` | PPTX | Editable project presentation. |
| `A-105_PPT_7thSem_MLPWP_MinorProject2A1.pdf` | PDF | Readable and shareable presentation copy. |
| `README.md` | Markdown | Documentation of the presentation directory. |

### PowerPoint Presentation

The PowerPoint file is intended for editing, updating slide content, modifying visual elements and adapting the presentation for academic demonstrations.

### PDF Presentation

The PDF version provides a convenient format for reading, sharing, reviewing and submitting the presentation without requiring PowerPoint editing software.

Both formats represent the project's academic presentation materials.

---

## 9. Presentation Coverage

The presentation documents the research and development journey of INDUSAFE AI.

The major areas covered include:

1. Project introduction and motivation.
2. Problem identification.
3. Research objectives.
4. Literature review and existing approaches.
5. Proposed research methodology.
6. Study A – PaDiM-based anomaly detection.
7. Study B – YOLOv8-based PPE detection.
8. Dataset and preprocessing.
9. Model implementation.
10. Experimental evaluation.
11. Quantitative and qualitative results.
12. Robustness analysis.
13. Visual error analysis.
14. System architecture.
15. Research limitations.
16. Future development possibilities.
17. Conclusion and references.

---

## 10. Research Findings and Significance

The two studies demonstrate the potential of applying different computer vision techniques to industrial applications.

Study A investigates the ability of a normal-only anomaly detection model to identify deviations from defect-free product appearances.

Study B explores the use of object detection for identifying PPE-related objects and analysing detection errors in safety monitoring scenarios.

An important outcome of this research is the demonstration that different industrial problems require different machine learning approaches.

Anomaly detection and object detection are not interchangeable techniques.

PaDiM is appropriate for learning normal feature distributions and detecting unexpected visual patterns, whereas YOLOv8 is designed to identify and localise predefined object categories.

The project therefore provides a foundation for exploring multiple AI approaches within a common industrial application domain.

---

## 11. Current Limitations

The current research prototypes have several limitations that should be considered.

- Study A uses the MVTec AD Bottle category and does not yet represent every industrial product category.
- Study B depends on the quality and diversity of its training dataset.
- Detection accuracy may vary under changing lighting, camera angles and environmental conditions.
- False positives and false negatives can affect the practical reliability of automated monitoring.
- The current studies are complementary prototypes and do not constitute a fully integrated industrial deployment.
- Real-world deployment requires extensive testing under actual factory conditions.
- Safety-related decisions should involve human supervision and appropriate validation.

Understanding these limitations is important for evaluating the research objectively and identifying areas for improvement.

---

## 12. Future Scope and Planned Enhancements

INDUSAFE AI is designed with an extensible research direction. Future development can expand both studies beyond their current experimental configurations.

### 12.1 Expansion of Industrial Product Categories

The current PaDiM experiment focuses on the Bottle category of MVTec AD.

Future experiments can investigate additional categories, including:

- Cable.
- Capsule.
- Carpet.
- Grid.
- Hazelnut.
- Leather.
- Metal Nut.
- Pill.
- Screw.
- Tile.
- Toothbrush.
- Transistor.
- Wood.
- Zipper.

This would help determine how well the anomaly detection approach generalises across different material types, shapes, textures and manufacturing defects.

### 12.2 Defect-Specific Classification

Future versions can investigate whether detected anomalies can be further categorised into defect types.

Possible categories include:

- Surface scratches.
- Cracks.
- Missing components.
- Deformation.
- Contamination.
- Structural damage.
- Texture irregularities.

This would extend the current normal-versus-anomalous approach towards more detailed defect analysis.

### 12.3 Advanced Anomaly Detection Methods

Additional anomaly detection methods can be investigated and compared with PaDiM.

Potential directions include:

- PatchCore.
- EfficientAD.
- FastFlow.
- Reverse Distillation.
- Other feature-distribution-based approaches.

The objective would be to evaluate trade-offs between detection performance, computational efficiency, memory requirements and robustness.

### 12.4 Improved PPE Detection

Future work can extend the safety monitoring model to recognise additional PPE categories and investigate more diverse industrial environments.

Possible directions include:

- Safety helmet compliance.
- Protective vest compliance.
- Additional protective equipment.
- Worker-specific detection.
- Multiple-object tracking.
- Detection under occlusion.
- Low-light detection.

### 12.5 Real-Time Video Monitoring

The current studies primarily establish model-level experimental capabilities.

A future version can investigate continuous video-stream processing using CCTV or IP cameras.

This would involve:

- Frame extraction.
- Object detection.
- Anomaly analysis.
- Event tracking.
- Alert generation.
- Timestamped event records.

Real-time performance would need to be measured separately before claiming operational suitability.

### 12.6 Intelligent Risk Assessment

Future development can introduce a rule-based or learning-based risk assessment module.

The module could use information such as:

- Type of detected event.
- Detection confidence.
- Severity category.
- Frequency of repeated violations.
- Location of the event.
- Duration of the detected condition.

This information could be used to prioritise events for human review.

### 12.7 Agentic AI Integration

An important long-term direction is the integration of Agentic AI.

An agentic system could coordinate multiple specialised AI components rather than relying on a single prediction model.

For example:

1. A vision model identifies a possible safety violation.
2. An analysis component examines the detection.
3. A risk assessment component assigns a priority.
4. A reporting component prepares an event summary.
5. A notification component communicates the event to the appropriate supervisor.

Such a system would require controlled tool access, validation, human approval for consequential actions and reliable audit records.

Agentic AI is a future development direction and should not be confused with the current PaDiM and YOLOv8 research implementations.

### 12.8 Industrial Dashboard

A future unified dashboard could provide:

- Product inspection summaries.
- Anomaly heatmap visualisation.
- PPE detection results.
- Safety event history.
- Risk prioritisation.
- Model performance monitoring.
- Downloadable reports.
- Historical trend analysis.

### 12.9 Model Optimisation

Further research can explore:

- Model quantisation.
- Efficient inference.
- GPU acceleration.
- Edge deployment.
- Memory optimisation.
- Reduced processing latency.

These improvements could help prepare the framework for resource-constrained industrial environments.

---

## 13. Reproducibility and Research Documentation

The project repository maintains separate directories for research studies, deployment resources, presentation files and supporting documentation.

The presentation documents should be read alongside the corresponding implementation and experimental result files.

The repository provides supporting materials such as:

- Research notebooks.
- Experimental result tables.
- Anomaly heatmaps.
- Robustness visualisations.
- Evaluation graphs.
- Detection examples.
- Deployment resources.
- Project documentation.

For detailed experimental values, readers should refer to the corresponding CSV files and experiment summaries rather than relying exclusively on presentation slides.

---

## 14. Repository Organisation

The presentation directory is part of the larger INDUSAFE AI repository.

```text
INDUSAFE_AI/
|
|-- Presentation/
|   |-- A-105_PPT_Minorproject.pptx
|   |-- A-105_PPT_7thSem_MLPWP_MinorProject2A1.pdf
|   |-- README.md
|
|-- Study_A/
|   |-- A_105_PaDiM_MvTechAD_2A1.ipynb
|   |-- results/
|   |-- README.MD
|
|-- Study_B/
|   |-- Implementation and research resources
|   |-- README.md
|
|-- Deployment/
|   |-- Application resources
|   |-- visualizations/
|   |-- README.md
|
|-- Documentation/
|   |-- Supporting project documentation
|
|-- README.md
```

*Note: The tree is a simplified representation of the repository. Refer to the actual directory contents for the complete file listing.*

---

## 15. Intended Audience

This presentation directory is intended for:

- Faculty members and project evaluators.
- Academic researchers.
- Machine Learning and Computer Vision students.
- Developers interested in industrial AI applications.
- Readers exploring anomaly detection and object detection.
- Future contributors interested in extending INDUSAFE AI.

---

## 16. Team Information

**Project Name:** INDUSAFE AI

**Team Name:** Team Vajra

**Course:** Machine Learning Projects with Python (CSE4192)

**Academic Level:** B.Tech – 7th Semester

**Project Domain:** Artificial Intelligence, Machine Learning, Computer Vision and Industrial Automation.

**Team Members:**

- Priyanshu Pratik – `priyanshupratikg`
- Tushar Mallick – `tusharmallick`
- Sarbajeet – `Sarbajeet123`
- Aditya Prasad Mishra – `adityaprasadmishra9`

---

## 17. Conclusion

INDUSAFE AI represents an academic research effort to explore the application of Artificial Intelligence in industrial quality inspection and workplace safety monitoring.

Through two complementary studies, the project investigates how normal-only anomaly detection and object detection can address different visual monitoring challenges.

Study A demonstrates the application of PaDiM for learning normal industrial product appearances and identifying anomalies.

Study B investigates YOLOv8-based object detection for PPE-related workplace safety monitoring.

Beyond the current experiments, the project establishes a foundation for exploring additional industrial product categories, defect-specific analysis, advanced anomaly detection methods, real-time video processing, intelligent risk assessment and Agentic AI-based decision support.

The long-term objective is to move towards a modular, explainable and extensible industrial intelligence framework that can assist human operators in making better-informed quality and safety decisions.

**INDUSAFE AI – Towards Smarter Industrial Inspection, Safer Workplaces and Intelligent Manufacturing.**

---

## 18. Acknowledgement

We acknowledge the guidance and academic support provided during the Machine Learning Projects with Python course.

We also acknowledge the publicly available research resources, datasets, open-source libraries and frameworks that supported the development and evaluation of the project.

This repository is maintained as an academic record of the research, implementation, experimental observations and future development direction of Team Vajra.

---

<p align="center">

**INDUSAFE AI | TEAM VAJRA**
**Team No A105**

*Intelligence for Industrial Quality. Vision for Workplace Safety.*

</p>
