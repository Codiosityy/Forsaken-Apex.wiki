# Forsaken-Apex Documentation

Welcome to the official wiki for **Forsaken-Apex** — a production-ready deep learning system for automated semiconductor wafer defect detection and classification.

This wiki is the deep-dive companion to the [README](https://github.com/Codiosityy/Forsaken-Apex/blob/main/README.md). The README gives you the big picture and gets you running quickly. The wiki explains *why* things are designed the way they are, and documents every component in detail.

---

## Where to Start

If you're new, read these in order:

1. **[Overview](Overview)** — system architecture, data flow diagram, and key design decisions
2. **[Core Training System](Core_Training_System)** — how the progressive training pipeline works
3. **[Model Evaluation Framework](Model_Evaluation_Framework)** — understanding the 5-test validation suite

If you're looking for something specific, use the sidebar navigation or the index below.

---

## Documentation Index

### 🏗️ Core System

| Page | Description |
|---|---|
| [Overview](Overview) | Full system architecture, component map, data flow, and design rationale |
| [Core Training System](Core_Training_System) | `ProgressiveTrainer`, `DataPipeline`, `FocalLoss`, and `SEBlock` in depth |
| [Model Architecture](Model_Architecture) | MobileNetV2 backbone, SE attention, and classification head design |
| [Progressive Training Strategy](Progressive_Training_Strategy) | Curriculum learning: 128→160→224px stage breakdown |
| [Data Pipeline and Augmentation](Data_Pipeline_and_Augmentation) | `tf.data` pipeline, MixUp, normalization, and batching |

### 🔬 Model Evaluation

| Page | Description |
|---|---|
| [Model Evaluation Framework](Model_Evaluation_Framework) | Overview of the 5-test suite and how the final verdict is calculated |
| [Test 1: Feature Learning Validation](Test_1_Feature_Learning_Validation) | Confusion matrix and per-class accuracy analysis |
| [Test 2: Cross-Validation Performance](Test_2_Cross-Validation_Performance) | Generalization gap — detecting overfitting |
| [Test 3: Confidence Calibration](TEST_3_CONFIDENCE_CALIBRATION_ANALYSIS) | Are the model's confidence scores actually reliable? |
| [Test 4: Perturbation Robustness](Test-4-Perturbation-Robustness) | Accuracy under Gaussian noise at multiple levels |
| [Test 5: Entropy Analysis](TEST_5_ENTROPY-BASED_UNCERTAINTY_QUANTIFICATION) | Uncertainty quantification — entropy of incorrect vs. correct predictions |

### 🗂️ Data Preprocessing

| Page | Description |
|---|---|
| [Data Preprocessing Pipeline](Data-Preprocessing-Pipeline) | End-to-end preprocessing walkthrough |
| [Dataset Organization](Dataset_Organization_Seggregate_Dataset.py) | 70/15/15 stratified train/val/test split |
| [Grayscale Conversion](Grayscale_Conversion) | Converting color wafer images to single-channel grayscale |
| [Metadata Generation](Metadata_Generation) | Class distribution statistics and `metadata.json` output |

### 🛠️ Utility Tools

| Page | Description |
|---|---|
| [Utility Tools](Utility_Tools) | Overview of all supporting scripts |
| [Dataset Inspection Tool](Dataset-Inspection-Tool-load_dataset.py) | Inspecting `LSWMD.pkl` raw dataset files |
| [Dataset Sampling Tool](Dataset-Sampling-Tool) | Random file picker for quick dataset checks |
| [File Management Utilities](File-Management-Utilities-batch_rename.py) | Bulk renaming for filename standardization |
| [PDF Figure Extraction](PDF-Figure-Extraction-extract_pdf_images.py) | Extracting figures from research papers |

### 🔁 Alternative Approaches (Archived)

These are earlier training methods, kept for reference. The current production system (`train.py`) supersedes both.

| Page | Description |
|---|---|
| [Alternative Training Approaches](Alternative-Training-Approaches) | Summary of deprecated approaches and why they were replaced |
| [CNN-SVM Ensemble Approach](CNN-SVM_Ensemble_Approach_train1.py) | `train1.py` — hybrid CNN feature extraction + SVM classifier |
| [Two-Phase Training with Class Balancing](Two-Phase_Training_with_Class_Balancing_train2.py) | `train2.py` — class-balanced two-phase training |
| [Kaggle Notebook Implementation](Kaggle-Notebook-Implementation) | Notes on the interactive Kaggle notebook workflow |

---

## System at a Glance

```
Raw Images
    │
    ▼
Preprocessing (one-time)
  ├─ Seggregate_Dataset.py   →  70/15/15 split
  └─ grayscale_conversion.py →  single-channel PNG
    │
    ▼
Training  (train.py / kaggle-notebook.ipynb)
  ├─ Stage 1: 128×128 (20 epochs, frozen backbone)
  ├─ Stage 2: 160×160 (25 epochs, frozen backbone)
  └─ Stage 3: 224×224 (35 epochs, partial unfreeze)
    │
    ▼
Evaluation  (Evaluate_model.py)
  ├─ Test 1: Confusion Matrix
  ├─ Test 2: Generalization Gap
  ├─ Test 3: Confidence Calibration
  ├─ Test 4: Perturbation Robustness
  └─ Test 5: Entropy Analysis
    │
    ▼
validation_report.json  →  Verdict: VALIDATED / NOT VALIDATED
```

---

*For setup and quick-start instructions, see the [README](https://github.com/Codiosityy/Forsaken-Apex/blob/main/README.md).*
