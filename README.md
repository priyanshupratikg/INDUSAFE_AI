# INDUSAFE AI — Industrial Safety and Anomaly Detection

INDUSAFE AI is a Team Vajra research prototype exploring computer-vision support for safer workplaces and improved industrial inspection. This repository brings together two complementary studies: **Study A** investigates visual anomaly detection for product quality inspection, while **Study B** explores personal protective equipment (PPE) detection and worker-level compliance estimates. A Streamlit demo and saved evaluation visuals are included for review.

The broader project vision includes risk assessment and AI-assisted decision support. The studies in this repository are separate prototypes; they should not be interpreted as a fully integrated or production-ready safety system.

## Repository contents

```text
.
├── Study_A/
│   ├── A_105_PaDiM_MvTechAD_2A1.ipynb
│   └── README.MD
├── Study_B/
│   ├── study_b_ppe_pipeline.ipynb
│   ├── ppe_inference.py
│   ├── streamlit_app.py
│   ├── config.json
│   ├── requirements.txt
│   ├── packages.txt
│   ├── gitignore
│   ├── ppe_best.pt
│   └── person_detector.pt
├── Deployment/
│   ├── streamlit_app.py
│   ├── requirements.txt
│   ├── person_detector.pt
│   ├── Screenshot 2026-12-20 135609.png
│   ├── Screenshot 2026-12-20 135615.png
│   ├── Screenshot 2026-12-20 135643.png
│   ├── Screenshot 2026-12-20 135709.png
│   ├── Screenshot 2026-12-20 135713.png
│   └── visualizations/
└── Presentation/
    ├── A-105_PPT_7thSem_MLPWP_MinorProject2A1.pdf
    ├── A_105_PPT_Minorproject.pptx
    └── README.md
