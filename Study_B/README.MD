diff --git a/root/INDUSAFE_AI/Study_B/README.MD b/root/INDUSAFE_AI/Study_B/README.MD
create file mode 100644
index 0000000..0000000
--- a/dev/null
+++ b/root/INDUSAFE_AI/Study_B/README.MD
copilot:whole-file-v1
@@ -1,0 +1,182 @@
+# Study B - PPE Detection and Compliance Prototype
+
+## Overview
+
+Study B is the personal protective equipment (PPE) component of **INDUSAFE AI**. It uses YOLOv8 to detect safety helmets and safety vests, with a separate COCO-pretrained person detector and geometric association to estimate PPE status for each detected worker.
+
+The study includes a Kaggle training and evaluation pipeline, exported model weights, frame-level inference code, and a Streamlit demo for images, webcam snapshots, and short videos.
+
+> **Safety notice:** This is a research prototype, not a certified safety system. The person-to-PPE association is heuristic and has not been validated as a ground-truth worker-compliance model. Missing detections do not prove that PPE is absent. Do not use these results for real-world safety decisions or workplace enforcement.
+
+## What It Detects
+
+| Class | Config ID | Purpose |
+|---|---:|---|
+| Helmet | `0` | Detect helmets in frames |
+| Vest | `1` | Detect safety vests in frames |
+
+The app reports:
+
+- `COMPLIANT` - required PPE detections are associated with a person.
+- `VIOLATION` - missing PPE can be verified.
+- `UNVERIFIABLE` - a person or PPE region is too small or cut off to make a reliable decision.
+- `NO_PERSON_DETECTED` - no worker was found in the frame.
+
+## Repository Contents
+
+```text
+Study_B/
+├── study_b_ppe_pipeline.ipynb  # Training, audit, evaluation, export, and benchmark pipeline
+├── ppe_inference.py            # Reusable image and video inference module
+├── streamlit_app.py            # Streamlit interface
+├── config.json                 # Model paths, thresholds, and association settings
+├── ppe_best.pt                 # Exported PPE detector weights
+├── person_detector.pt          # COCO-pretrained person detector weights
+├── requirements.txt            # Python dependencies
+├── packages.txt                # System packages for deployment
+├── gitignore                   # Local ignore rules
+├── image_quality_stats.csv     # Image quality statistics
+├── audit/
+│   ├── dataset_audit.json      # Dataset audit summary
+│   └── image_inventory.csv     # Image inventory
+├── configs/
+│   ├── baseline_yolov8s_640.json
+│   └── improved_yolov8s_960.json
+└── visualizations/
+    ├── audit_overview.png
+    ├── split_samples.png
+    ├── training_baseline_yolov8s_640.png
+    ├── training_improved_yolov8s_960.png
+    ├── robustness_degradation.png
+    ├── inference_demo.png
+    └── error_*.png
+```
+
+## Dataset and Pipeline
+
+The notebook uses the public Safety Helmet and Vest dataset from Kaggle. The pipeline performs:
+
+1. Dataset discovery and format validation.
+2. Label parsing and malformed-label audits.
+3. Exact and near-duplicate detection.
+4. Leakage-aware train, validation, and test splitting.
+5. Baseline YOLOv8s training at 640 px.
+6. Controlled 960 px resolution comparison.
+7. Robustness testing under synthetic image perturbations.
+8. Zero-shot cross-dataset testing where comparable classes exist.
+9. Validation and test error analysis.
+10. Model export and GPU/CPU benchmarking.
+
+The baseline and improved experiment configurations are preserved in `configs/`.
+
+## Model and Association Logic
+
+The exported PPE model is configured in `config.json`:
+
+- PPE model: `ppe_best.pt`
+- Person model: `person_detector.pt`
+- PPE inference size: `640`
+- PPE confidence threshold: `0.203`
+- NMS IoU threshold: `0.6`
+- Person confidence threshold: `0.35`
+
+The person and PPE boxes are linked using this geometric heuristic:
+
+- PPE boxes must overlap at least 50% with a person box.
+- Helmet detections must fall in the upper region of the person box.
+- Vest detections must fall in the torso region.
+- A PPE item is assigned to at most one person.
+- Tiny people and people cut off at the image border are marked unverifiable where appropriate.
+
+This is not a trained compliance classification model. It is only an experimental association heuristic.
+
+## Run the Streamlit App Locally
+
+From this directory:
+
+```bash
+python -m venv .venv
+source .venv/bin/activate
+pip install -r requirements.txt
+streamlit run streamlit_app.py
+```
+
+On Windows, activate the environment with:
+
+```powershell
+.venv\Scripts\activate
+```
+
+The app supports:
+
+- Image upload
+- Webcam snapshot
+- Short video upload
+- Confidence threshold adjustment
+- Optional person-detector use
+
+Keep model weights and `config.json` in the same directory as `ppe_inference.py` and `streamlit_app.py`.
+
+## Run Inference in Python
+
+```python
+import cv2
+from ppe_inference import predict_frame
+
+frame = cv2.imread("sample.jpg")
+annotated_rgb, summary = predict_frame(frame)
+
+print(summary["overall_status"])
+print(summary["persons"])
+```
+
+The input must be an OpenCV `uint8` BGR image. `predict_frame` returns an annotated RGB NumPy image and a JSON-compatible summary dictionary.
+
+## Reproduce the Training Pipeline
+
+The notebook was designed for **Kaggle with a GPU accelerator**. Open `study_b_ppe_pipeline.ipynb` and run the cells in order.
+
+The pipeline uses:
+
+- Python and Jupyter
+- PyTorch
+- Ultralytics YOLO
+- OpenCV
+- NumPy
+- Pandas
+- Matplotlib
+- Scikit-learn
+- KaggleHub
+
+Review the notebook and configuration files before changing paths or dataset settings. GPU training is much faster than CPU training.
+
+## Visualizations
+
+Useful figures include:
+
+- `visualizations/audit_overview.png` - dataset and label audit
+- `visualizations/split_samples.png` - prepared dataset split examples
+- `visualizations/training_baseline_yolov8s_640.png` - baseline training curves
+- `visualizations/training_improved_yolov8s_960.png` - 960 px resolution experiment
+- `visualizations/robustness_degradation.png` - perturbation robustness
+- `visualizations/error_val_*.png` - validation error examples
+- `visualizations/error_test_*.png` - test error examples
+- `visualizations/inference_demo.png` - end-to-end inference example
+
+## Limitations
+
+- The PPE dataset may contain class ambiguity or imperfect labels.
+- Results may not generalise to construction sites or environments outside the training data.
+- Small, partially hidden, or background objects can be missed.
+- Person detection is independent of the PPE detector.
+- PPE-to-person association is geometric and not measured on ground-truth person-PPE pairs.
+- Missing PPE detections cannot distinguish absence from a model or occlusion error.
+- The compliance status is not suitable for safety-critical decisions.
+
+## Team
+
+Study B was implemented by **Tushar Mallick** for the INDUSAFE AI project by Team Vajra.
+
+**INDUSAFE AI | TEAM VAJRA**
+
+*Intelligent Vision for Safer Workplaces and Defect-Free Production.*
