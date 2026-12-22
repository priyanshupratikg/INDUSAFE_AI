# INDUSAFE AI – Application Deployment

## 1. Overview

This directory contains the application deployment components and demonstration resources developed as part of **INDUSAFE AI**, an intelligent industrial monitoring framework by Team Vajra.

The deployment module provides an interactive Streamlit-based interface for demonstrating computer-vision capabilities related to industrial monitoring and worker safety.

It brings together the trained person detection model, application dependencies, visualisation resources and demonstration screenshots.

The current implementation serves as a prototype for demonstrating the project's computer-vision functionality, with scope for further integration and expansion during the major-project phase.

## 2. Directory Structure

```text
Deployment/
│
├── visualizations/
│   └── Application visualisation assets
│
├── Screenshot 2026-12-20 135609.png
├── Screenshot 2026-12-20 135615.png
├── Screenshot 2026-12-20 135643.png
├── Screenshot 2026-12-20 135709.png
├── Screenshot 2026-12-20 135713.png
│
├── person_detector.pt
├── requirements.txt
├── streamlit_app.py
│
└── README.md
```

## 3. Description of Files

### 3.1 streamlit_app.py

The main application file responsible for launching the Streamlit-based user interface.

It provides the application entry point and connects the available computer-vision functionality with the demonstration interface.

### 3.2 person_detector.pt

Contains the trained person detection model weights used by the deployment application.

The model supports person detection from the supplied visual input, subject to the implementation and configuration in the application.

### 3.3 requirements.txt

Lists the Python libraries and dependencies required to configure and run the application.

It helps maintain a consistent software environment during setup and deployment.

### 3.4 visualizations/

Contains visualisation assets used by the application for presenting or demonstrating the system's outputs.

### 3.5 Application Screenshots

The PNG screenshots document the application's interface and demonstration outputs.

They provide visual evidence of the implemented deployment and help understand the application's workflow.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application programming |
| Streamlit | Interactive application interface |
| PyTorch | Model execution and inference |
| Computer Vision | Visual input processing and detection |
| Person Detection Model | Identifying people in visual inputs |

The exact installed dependencies and model configuration are specified in the corresponding application files.

## 5. Running the Application Locally

### Prerequisites

- Python installed on the system.
- Git installed.
- Project repository downloaded or cloned.
- Required model weights available in the expected application path.

### Setup Instructions

**Step 1 – Clone the repository**

```bash
git clone https://github.com/priyanshupratik/INDUSAFE_AI.git
```

**Step 2 – Navigate to the deployment directory**

```bash
cd INDUSAFE_AI/Deployment
```

**Step 3 – Create a virtual environment**

```bash
python -m venv venv
```

**Step 4 – Activate the environment**

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

**Step 5 – Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 6 – Launch the application**

```bash
streamlit run streamlit_app.py
```

The application will be accessible through the local URL displayed in the terminal.

## 6. Current Implementation Scope

The deployment directory represents the application-level demonstration of INDUSAFE AI.

The broader research prototype investigates two complementary computer-vision studies:

- **Study A:** PaDiM-based industrial product anomaly detection using the MVTec AD dataset.
- **Study B:** YOLOv8s-based personal protective equipment detection and worker safety monitoring.

The deployment module provides a foundation for presenting and extending these capabilities into a unified industrial monitoring interface.

The current deployment should be considered a research prototype rather than a fully integrated, production-ready industrial safety system.

## 7. Future Development

The deployment module is intended to evolve towards a more comprehensive industrial intelligence platform through:

- Integration of industrial anomaly detection and PPE monitoring.
- Real-time CCTV and IP-camera input support.
- Automated industrial risk assessment.
- Centralised monitoring dashboard.
- Alert generation and notification mechanisms.
- Agentic AI-based decision support.
- Improved scalability and deployment architecture.

## 8. Team Vajra – Responsibilities

| Member | Responsibility |
|---|---|
| Priyanshu Pratik | Team Lead, PaDiM implementation, overall management and roadmap |
| Tushar Mallick | YOLOv8s implementation and PPE detection |
| Aditya Prasad Mishra | Project report and documentation |
| Sarbajeet Sahoo | Bug fixing and image deployment |

---

**INDUSAFE AI | TEAM VAJRA**

*Building safer workplaces through intelligent industrial monitoring.*
