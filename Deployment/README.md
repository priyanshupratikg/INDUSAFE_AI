# INDUSAFE AI – Application Deployment and Integration

## 1. Overview

The Deployment module represents the application-level implementation of **INDUSAFE AI**, an intelligent industrial safety monitoring and visual inspection framework developed by Team Vajra.

The primary objective of this module is to integrate the trained computer vision model into an accessible application environment, allowing users to interact with the detection system and examine its outputs.

The module focuses on bridging the gap between model development and practical application by providing:

- Integration of the trained YOLOv8s detection model.
- Application-level inference and image processing.
- Visual presentation of detection results.
- Demonstration of person detection capabilities.
- Presentation of model evaluation and testing outputs.
- Analysis of detection errors and potential limitations.
- A foundation for future real-time industrial safety monitoring.

This deployment module is part of the broader INDUSAFE AI research initiative, which aims to develop an intelligent, scalable and extensible industrial monitoring framework.

---

## 2. Objectives

The major objectives of the deployment component are:

1. Integrate the trained object detection model into an application.
2. Enable image-based inference through an accessible interface.
3. Display model predictions and detection outputs.
4. Organise visual evidence from training, validation and testing.
5. Examine detection errors and model limitations.
6. Support demonstration and evaluation of the proposed system.
7. Establish a foundation for future real-time monitoring capabilities.

---

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| YOLOv8s | Object detection |
| Ultralytics | Model loading and inference |
| Streamlit | Interactive application interface |
| OpenCV | Image processing |
| PyTorch | Deep learning model execution |
| NumPy | Numerical operations |
| PIL | Image handling |

---

## 4. Directory Structure

```text
Deployment/
│
├── README.md
│
├── streamlit_app.py
│
├── person_detector.pt
│
├── requirements.txt
│
├── Screenshot 2026-12-20 135609.png
├── Screenshot 2026-12-20 135615.png
├── Screenshot 2026-12-20 135643.png
├── Screenshot 2026-12-20 135709.png
├── Screenshot 2026-12-20 135713.png
│
└── visualizations/
    │
    ├── audit_overview.png
    ├── background_samples.png
    ├── split_samples.png
    ├── inference_demo.png
    ├── robustness_degradation.png
    │
    ├── training_baseline_yolov8s_640.png
    ├── training_improved_yolov8s_960.png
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

## 5. Core Components

### 5.1 Streamlit Application

**File:** `streamlit_app.py`

The Streamlit application serves as the user-facing component of the deployment module.

It provides an interface for interacting with the detection model and presenting inference outputs.

Its intended responsibilities include:

- Loading the trained detection model.
- Accepting image inputs.
- Processing images for inference.
- Generating object detection predictions.
- Presenting annotated detection results.
- Making model outputs easier to inspect and understand.

### 5.2 Trained Detection Model

**File:** `person_detector.pt`

This file contains the trained model weights used by the deployment component.

The model weights are loaded during application execution and used for inference.

The model file is kept separately from the application source code to maintain modularity and simplify future model replacement.

### 5.3 Dependencies

**File:** `requirements.txt`

This file contains the Python dependencies required to execute the deployment application.

Keeping dependencies in a separate file makes the environment easier to reproduce and maintain.

---

## 6. Visualisation and Evaluation

The `visualizations/` directory contains graphical outputs documenting the development and evaluation of the YOLOv8s-based detection model.

These visualisations provide supporting evidence for model performance and help identify areas requiring improvement.

### 6.1 Training Performance

- `training_baseline_yolov8s_640.png`: Training results from the baseline YOLOv8s configuration.
- `training_improved_yolov8s_960.png`: Training results from the improved configuration.

These outputs support comparison of the two training configurations.

### 6.2 Inference Demonstration

- `inference_demo.png`: Visual demonstration of the model's inference output.
- `audit_overview.png`: Overview of the visual auditing process.

These images help communicate how the detection system processes and presents its predictions.

### 6.3 Dataset and Background Analysis

- `background_samples.png`: Examples of background samples.
- `split_samples.png`: Visual representation of dataset split samples.

These visualisations provide context for understanding the data used during model development and evaluation.

### 6.4 Robustness Analysis

- `robustness_degradation.png`: Visual representation of model performance under degradation conditions.

Robustness evaluation is important because industrial monitoring environments may involve changes in lighting, image quality, visibility and background conditions.

### 6.5 Error Analysis

The error analysis images are organised into two categories:

**Testing errors**

- False Negative: Missed detections.
- False Negative: Incorrect classification.
- False Positive: Background-related detections.
- False Positive: Duplicate detections.
- False Positive: Poor localisation.
- False Positive: Incorrect classification.

**Validation errors**

Corresponding validation examples are provided to examine detection behaviour before final testing.

This analysis helps identify weaknesses that may not be apparent from aggregate evaluation metrics alone.

---

## 7. Installation and Setup

### Prerequisites

- Python 3.9 or compatible version.
- pip package manager.
- Git.
- Sufficient memory and computational resources for model inference.

### Step 1: Clone the Repository

```bash
git clone https://github.com/priyanshupratikg/INDUSAFE_AI.git
```

### Step 2: Navigate to Deployment

```bash
cd INDUSAFE_AI/Deployment
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Launch the Application

```bash
streamlit run streamlit_app.py
```

Open the local URL displayed in the terminal to access the application.

---

## 8. Application Workflow

The general deployment workflow is:

1. Initialise the application environment.
2. Load the trained detection weights.
3. Prepare the input image.
4. Execute the model inference process.
5. Generate the detection predictions.
6. Present the resulting visual output.
7. Inspect the detection results and potential errors.

This workflow provides an application-level interface for demonstrating the trained computer vision model.

---

## 9. Testing and Validation

The deployment component is supported by visual evidence collected during model development and evaluation.

Testing and validation considerations include:

- Correct model loading.
- Successful inference execution.
- Input image handling.
- Prediction visualisation.
- Detection consistency.
- False positive identification.
- False negative identification.
- Robustness under changing image conditions.

The error analysis images provide additional insight into cases where the model may produce incorrect or incomplete predictions.

---

## 10. Current Scope and Limitations

The current deployment module serves as a prototype for demonstrating model integration and inference.

The present implementation should not be interpreted as a fully operational industrial safety system.

Potential limitations include:

- Dependence on input image quality.
- Possible false positive and false negative detections.
- Performance variations under challenging lighting conditions.
- Hardware-dependent inference speed.
- Need for additional validation in real industrial environments.

Further testing and development are necessary before operational deployment.

---

## 11. Future Enhancements

The deployment component is designed to support future expansion of INDUSAFE AI.

Planned development directions include:

1. Integration of live CCTV and IP camera streams.
2. Real-time object detection and monitoring.
3. Improved detection under low-light and occluded conditions.
4. Automated workplace safety violation identification.
5. Integration of additional PPE detection categories.
6. Automated incident logging and reporting.
7. Risk assessment and alert generation.
8. Centralised monitoring dashboard.
9. Database integration for historical incident records.
10. IoT-based notification and alert mechanisms.
11. Multi-camera monitoring support.
12. Integration of agentic AI for intelligent decision support.

These enhancements aim to transform the current research prototype into a more comprehensive industrial safety monitoring framework.

---

## 12. Contribution and Development

This deployment component forms part of the collaborative work undertaken by Team Vajra.

**Sarbajeet – Deployment and Bug Fixing**

Primary responsibilities:

- Application and deployment-related development.
- Image and visualisation deployment.
- Bug identification and fixing.
- Maintenance of deployment-related resources.
- Supporting the organisation and presentation of application outputs.

Other team members contribute to the research, model development, documentation, presentation and overall project coordination.

---

## 13. Project Information

**Project:** INDUSAFE AI – Industrial Safety and Anomaly Detection

**Team:** Team Vajra

**Repository:** INDUSAFE_AI

**Module:** Deployment

**Primary Framework:** YOLOv8s and Streamlit

**Development Stage:** Research Prototype

---

## 14. Research Vision

INDUSAFE AI aims to explore how computer vision, machine learning and intelligent automation can contribute to safer industrial environments.

The deployment module is an important step towards making the developed models accessible, demonstrable and extensible.

The broader vision is to move beyond isolated object detection towards an integrated framework capable of identifying workplace hazards, supporting risk assessment and assisting safety personnel through intelligent monitoring and decision support.

**Building towards safer workplaces and smarter manufacturing.**

---

*Developed by Team Vajra | INDUSAFE AI*
