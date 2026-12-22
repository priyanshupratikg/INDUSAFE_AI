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
Here is the updated README:

```markdown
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
```

## Study A — Industrial anomaly detection with PaDiM

`Study_A/` contains a Jupyter notebook and its study-specific README. The notebook implements **Patch Distribution Modeling (PaDiM)** for the Bottle category of the MVTec Anomaly Detection dataset. It uses a frozen ImageNet-pretrained ResNet-18 to extract multi-level features, models normal feature distributions by spatial location, and uses Mahalanobis distance to produce image-level anomaly scores and pixel-level defect heatmaps.

The study README reports image-level AUROC of **0.9976**, pixel-level AUROC of **0.9821**, and average CPU inference latency of **118.72 ms/image** for the reported run. It also documents robustness tests under brightness reduction, blur, noise, and reduced resolution; brightness reduction had the largest measured impact among those conditions. Results are limited to the Bottle category and the experiment described in the study README.

**To explore it:** open `Study_A/A_105_PaDiM_MvTechAD_2A1.ipynb` in Jupyter or Google Colab and run the cells in order. The MVTec AD data must be downloaded or mounted separately. See [`Study_A/README.MD`](Study_A/README.MD) for the full method, results, limitations, and setup notes.

## Study B — PPE detection and compliance prototype

`Study_B/` contains the training/evaluation pipeline and the exported inference prototype for helmet and safety-vest detection:

- `study_b_ppe_pipeline.ipynb` documents the Kaggle workflow: dataset and label audits, leakage-aware splitting, YOLOv8s baseline training, a controlled input-resolution experiment, robustness and cross-dataset checks, error analysis, final evaluation, export, and CPU/GPU benchmarking.
- `ppe_inference.py` provides frame-level inference and estimates whether detected PPE belongs to each detected person.
- `streamlit_app.py` provides image upload, webcam snapshot, and video-file demo modes.
- `config.json` records class names, model paths, thresholds, preprocessing, and the person-to-PPE association settings.
- `ppe_best.pt` is the PPE detector checkpoint; `person_detector.pt` is the separate person detector checkpoint.
- `requirements.txt`, `packages.txt`, and `gitignore` support the experiment/runtime setup.

The PPE model detects helmets and vests. Worker detection uses a separate COCO-pretrained person detector, and associating PPE boxes with people is a **geometric heuristic**, not a ground-truth-trained or independently validated compliance model. A missing detection is not proof that PPE is absent. Treat all outputs as experimental and do not use them to make real-world safety decisions.

**To explore it:** start with the notebook's opening cells and run sequentially in a Kaggle GPU environment with the dataset access it describes. For inference, review `ppe_inference.py` and `config.json`; the Streamlit app can be run locally after installing the listed dependencies and ensuring the expected model/config files are available beside the app.

## Deployment folder — reviewing the images

`Deployment/` contains the Streamlit app entry point and requirements file, a person-detector checkpoint, five timestamped PNG screenshots, and a `visualizations/` directory of saved evaluation and error-analysis plots. The screenshots are static captures for review; they are not a live deployment link.

To view them on GitHub, open the [`Deployment` folder](Deployment/) and select a PNG. GitHub displays an image preview; use the image's **Download** or **Raw** option to inspect it at full resolution. The timestamped screenshots are:

- [Screenshot — 2026-12-20 13:56:09](Deployment/Screenshot%202026-12-20%20135609.png)
- <img width="1919" height="915" alt="Screenshot 2026-12-20 135609" src="https://github.com/user-attachments/assets/05cfd183-3536-4223-90d2-6c2dbad638be" />

- [Screenshot — 2026-12-20 13:56:15](Deployment/Screenshot%202026-12-20%20135615.png)
- ![Uploading Screenshot 2026-12-20 135615.png…]()

- [Screenshot — 2026-12-20 13:56:43](Deployment/Screenshot%202026-12-20%20135643.png)
- <img width="1919" height="919" alt="Screenshot 2026-12-20 135643" src="https://github.com/user-attachments/assets/ec2e0a83-e211-46ba-b69e-accf05270940" />

- [Screenshot — 2026-12-20 13:57:09](Deployment/Screenshot%202026-12-20%20135709.png)
- <img width="1919" height="917" alt="Screenshot 2026-12-20 135709" src="https://github.com/user-attachments/assets/3543812a-d876-4fb5-b841-c3e172721fad" />

- [Screenshot — 2026-12-20 13:57:13](Deployment/Screenshot%202026-12-20%20135713.png)
- <img width="1919" height="918" alt="Screenshot 2026-12-20 135713" src="https://github.com/user-attachments/assets/3c236b00-1c4c-44db-a780-a06afc33cb56" />


The [`Deployment/visualizations/`](Deployment/visualizations/) folder contains the supporting analysis images. Start with `audit_overview.png`, `split_samples.png`, and `background_samples.png` for data/split context; compare `training_baseline_yolov8s_640.png` with `training_improved_yolov8s_960.png` for training curves; use `robustness_degradation.png` for perturbation results; and review the `error_test_*.png` and `error_val_*.png` files for example false negatives and false positives. `inference_demo.png` shows an inference example.

**Running the app:** the deployment app imports `ppe_inference` and expects `config.json` and the PPE weights referenced by that config. Those supporting files are in `Study_B/`, so the `Deployment/` directory alone is not a self-contained app bundle. For a local run, make those files available beside `Deployment/streamlit_app.py`, install `Deployment/requirements.txt`, then launch with `streamlit run streamlit_app.py`. The app is a prototype and explicitly warns against using its results for safety decisions.

## Presentation

`Presentation/` contains an editable PowerPoint and a PDF version of the project presentation, covering the motivation, architecture, both studies, evaluation, limitations, and future work. See [`Presentation/README.md`](Presentation/README.md) for the file descriptions.

## Scope and limitations

- Study A's reported experiment covers only the MVTec AD Bottle category.
- Study B's PPE/person association is heuristic and requires further validation; its training notebook documents the evaluation boundaries and dataset limitations.
- Model weights, dataset availability, and runtime requirements vary by study. Notebooks may require external datasets, Kaggle/Colab, or GPU resources.
- This repository is an academic research prototype, not a certified industrial inspection or workplace-safety product.

## Team and academic context

INDUSAFE AI was developed by **Team Vajra** for the Machine Learning Projects with Python (CSE4192) minor project in the Computer Science and Engineering department, Artificial Intelligence and Machine Learning specialisation, at ITER, Siksha 'O' Anusandhan (Deemed to be University), Bhubaneswar. The project was supervised by **Dr. Abdul Atif Khan**.

For detailed methods and results, begin with each study's notebook and accompanying documentation.
```
