<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Forsaken-Apex Documentation</h1>
<p>Welcome to the official wiki for <strong>Forsaken-Apex</strong> — a production-ready deep learning system for automated semiconductor wafer defect detection and classification.</p>
<p>This wiki is the deep-dive companion to the <a href="https://github.com/Codiosityy/Forsaken-Apex/blob/main/README.md">README</a>. The README gives you the big picture and gets you running quickly. The wiki explains <em>why</em> things are designed the way they are, and documents every component in detail.</p>
<hr>
<h2>Where to Start</h2>
<p>If you're new, read these in order:</p>
<ol>
<li><strong><a href="https://claude.ai/chat/Overview">Overview</a></strong> — system architecture, data flow diagram, and key design decisions</li>
<li><strong><a href="https://claude.ai/chat/Core-Training-System">Core Training System</a></strong> — how the progressive training pipeline works</li>
<li><strong><a href="https://claude.ai/chat/Model-Evaluation-Framework">Model Evaluation Framework</a></strong> — understanding the 5-test validation suite</li>
</ol>
<p>If you're looking for something specific, use the sidebar navigation or the index below.</p>
<hr>
<h2>Documentation Index</h2>
<h3>🏗️ Core System</h3>

Page | Description
-- | --
Overview | Full system architecture, component map, data flow, and design rationale
Core Training System | ProgressiveTrainer, DataPipeline, FocalLoss, and SEBlock in depth
Model Architecture | MobileNetV2 backbone, SE attention, and classification head design
Progressive Training Strategy | Curriculum learning: 128→160→224px stage breakdown
Data Pipeline and Augmentation | tf.data pipeline, MixUp, normalization, and batching


<hr>
<h2>System at a Glance</h2>
<pre><code>Raw Images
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
</code></pre>
<hr>
<p><em>For setup and quick-start instructions, see the <a href="https://github.com/Codiosityy/Forsaken-Apex/blob/main/README.md">README</a>.</em></p></body></html><!--EndFragment-->
</body>
</html># Forsaken-Apex Documentation

Welcome to the official wiki for **Forsaken-Apex** — a production-ready deep learning system for automated semiconductor wafer defect detection and classification.

This wiki is the deep-dive companion to the [[README](https://github.com/Codiosityy/Forsaken-Apex/blob/main/README.md)](https://github.com/Codiosityy/Forsaken-Apex/blob/main/README.md). The README gives you the big picture and gets you running quickly. The wiki explains *why* things are designed the way they are, and documents every component in detail.

---

## Where to Start

If you're new, read these in order:

1. **[[Overview](https://claude.ai/chat/Overview)](Overview)** — system architecture, data flow diagram, and key design decisions
2. **[[Core Training System](https://claude.ai/chat/Core-Training-System)](Core-Training-System)** — how the progressive training pipeline works
3. **[[Model Evaluation Framework](https://claude.ai/chat/Model-Evaluation-Framework)](Model-Evaluation-Framework)** — understanding the 5-test validation suite

If you're looking for something specific, use the sidebar navigation or the index below.

---

## Documentation Index

### 🏗️ Core System

| Page | Description |
|---|---|
| [[Overview](https://claude.ai/chat/Overview)](Overview) | Full system architecture, component map, data flow, and design rationale |
| [[Core Training System](https://claude.ai/chat/Core-Training-System)](Core-Training-System) | `ProgressiveTrainer`, `DataPipeline`, `FocalLoss`, and `SEBlock` in depth |
| [[Model Architecture](https://claude.ai/chat/Model-Architecture)](Model-Architecture) | MobileNetV2 backbone, SE attention, and classification head design |
| [[Progressive Training Strategy](https://claude.ai/chat/Progressive-Training-Strategy)](Progressive-Training-Strategy) | Curriculum learning: 128→160→224px stage breakdown |
| [[Data Pipeline and Augmentation](https://claude.ai/chat/Data-Pipeline-and-Augmentation)](Data-Pipeline-and-Augmentation) | `tf.data` pipeline, MixUp, normalization, and batching |

### 🔬 Model Evaluation

| Page | Description |
|---|---|
| [[Model Evaluation Framework](https://claude.ai/chat/Model_Evaluation_Framework)](Model_Evaluation_Framework) | Overview of the 5-test suite and how the final verdict is calculated |
| [[Test 1: Feature Learning Validation](https://claude.ai/chat/Test_1_Feature_Learning_Validation)](Test_1_Feature_Learning_Validation) | Confusion matrix and per-class accuracy analysis |
| [[Test 2: Cross-Validation Performance](https://claude.ai/chat/Test_2_Cross-Validation_Performance)](Test_2_Cross-Validation_Performance) | Generalization gap — detecting overfitting |
| [[Test 3: Confidence Calibration](https://claude.ai/chat/TEST_3_CONFIDENCE_CALIBRATION_ANALYSIS)](TEST_3_CONFIDENCE_CALIBRATION_ANALYSIS) | Are the model's confidence scores actually reliable? |
| [[Test 4: Perturbation Robustness](https://claude.ai/chat/Test-4-Perturbation-Robustness)](Test-4-Perturbation-Robustness) | Accuracy under Gaussian noise at multiple levels |
| [[Test 5: Entropy Analysis](https://claude.ai/chat/TEST_5_ENTROPY-BASED_UNCERTAINTY_QUANTIFICATION)](TEST_5_ENTROPY-BASED_UNCERTAINTY_QUANTIFICATION) | Uncertainty quantification — entropy of incorrect vs. correct predictions |

### 🗂️ Data Preprocessing

| Page | Description |
|---|---|
| [[Data Preprocessing Pipeline](https://claude.ai/chat/Data-Preprocessing-Pipeline)](Data-Preprocessing-Pipeline) | End-to-end preprocessing walkthrough |
| [[Dataset Organization](https://claude.ai/chat/Dataset_Organization_Seggregate_Dataset.py)](Dataset_Organization_Seggregate_Dataset.py) | 70/15/15 stratified train/val/test split |
| [[Grayscale Conversion](https://claude.ai/chat/Grayscale_Conversion)](Grayscale_Conversion) | Converting color wafer images to single-channel grayscale |
| [[Metadata Generation](https://claude.ai/chat/Metadata_Generation)](Metadata_Generation) | Class distribution statistics and `metadata.json` output |

### 🛠️ [Utility Tools](https://claude.ai/chat/Utility_Tools)

| Page | Description |
|---|---|
| [Utility Tools](Utility_Tools) | Overview of all supporting scripts |
| [[Dataset Inspection Tool](https://claude.ai/chat/Dataset-Inspection-Tool-load_dataset.py)](Dataset-Inspection-Tool-load_dataset.py) | Inspecting `LSWMD.pkl` raw dataset files |
| [[Dataset Sampling Tool](https://claude.ai/chat/Dataset-Sampling-Tool)](Dataset-Sampling-Tool) | Random file picker for quick dataset checks |
| [[File Management Utilities](https://claude.ai/chat/File-Management-Utilities-batch_rename.py)](File-Management-Utilities-batch_rename.py) | Bulk renaming for filename standardization |
| [[PDF Figure Extraction](https://claude.ai/chat/PDF-Figure-Extraction-extract_pdf_images.py)](PDF-Figure-Extraction-extract_pdf_images.py) | Extracting figures from research papers |

### 🔁 Alternative Approaches (Archived)

These are earlier training methods, kept for reference. The current production system (`train.py`) supersedes both.

| Page | Description |
|---|---|
| [[Alternative Training Approaches](https://claude.ai/chat/Alternative-Training-Approaches)](Alternative-Training-Approaches) | Summary of deprecated approaches and why they were replaced |
| [[CNN-SVM Ensemble Approach](https://claude.ai/chat/CNN-SVM_Ensemble_Approach_train1.py)](CNN-SVM_Ensemble_Approach_train1.py) | `train1.py` — hybrid CNN feature extraction + SVM classifier |
| [[Two-Phase Training with Class Balancing](https://claude.ai/chat/Two-Phase_Training_with_Class_Balancing_train2.py)](Two-Phase_Training_with_Class_Balancing_train2.py) | `train2.py` — class-balanced two-phase training |
| [[Kaggle Notebook Implementation](https://claude.ai/chat/Kaggle-Notebook-Implementation)](Kaggle-Notebook-Implementation) | Notes on the interactive Kaggle notebook workflow |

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

*For setup and quick-start instructions, see the [[README](https://github.com/Codiosityy/Forsaken-Apex/blob/main/README.md)](https://github.com/Codiosityy/Forsaken-Apex/blob/main/README.md).*