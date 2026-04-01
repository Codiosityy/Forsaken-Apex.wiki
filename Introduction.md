# Forsaken-Apex

> Wafer defect classification system using deep learning with EfficientNetB3,
> progressive training, focal loss, and a five-test evaluation framework.

---

## What This Project Does

Forsaken-Apex is a computer vision pipeline for **semiconductor wafer defect detection**.
It classifies grayscale wafer images into defect categories using a custom-trained
EfficientNetB3 model. The system is designed to handle real-world class imbalance
(defective wafers are rare) through focal loss and progressive resolution training.

---

## Quick Navigation

| Section | Description |
|---|---|
| [Overview](Overview) | High-level system summary |
| [Core Training System](Core_Training_System) | Main training pipeline (train.py) |
| [Model Architecture](Model_Architecture) | EfficientNetB3 + SEBlock + FocalLoss |
| [Progressive Training Strategy](Progressive_Training_Strategy) | Curriculum learning via resolution stages |
| [Data Pipeline & Augmentation](Data_Pipeline_and_Augmentation) | MixUp, augmentation, class weighting |
| [Evaluation Framework](Model_Evaluation_Framework) | 5-test evaluation methodology |
| [Final Evaluation](FINAL_EVALUATION) | Results summary |

---

## Key Design Decisions

- **Focal Loss** — handles class imbalance without requiring synthetic oversampling
- **Progressive resizing** — trains at 128×128 → 160×160 → 192×192 for curriculum learning
- **SEBlock attention** — improves feature extraction within the CNN backbone
- **MixUp augmentation** — applied during training to improve generalization
- **5-test evaluation suite** — covers feature learning, cross-validation, confidence
  calibration, perturbation robustness, and entropy-based uncertainty quantification

---

## Repository Structure

```
Forsaken-Apex/
├── train.py                      # Production training script
├── evaluate.py                   # Evaluation framework
├── Preprocessing/                # Data prep scripts
│   ├── Seggregate_Dataset.py     # Dataset organization
│   ├── grayscale_convert.py      # Grayscale conversion
│   └── load_dataset.py           # Dataset inspection
├── Utilities/                    # Helper scripts
│   ├── batch_rename.py           # File renaming
│   └── extract_pdf_images.py     # PDF figure extraction
└── Previous_training_scripts/    # Archived approaches
    ├── train1.py                 # CNN-SVM ensemble
    └── train2.py                 # Two-phase class balancing
```

---

## Alternative Approaches

Earlier training scripts were explored before the current system:

- **[CNN-SVM Ensemble](CNN-SVM_Ensemble_Approach_train1.py)** — EfficientNetB0 features
  fed into an SVM classifier with 60/40 ensemble voting
- **[Two-Phase Training](Two-Phase_Training_with_Class_Balancing_train2.py)** — separate
  balanced and imbalanced training phases with class-balanced loss
- **[Kaggle Notebook](Kaggle-Notebook-Implementation)** — prototype implementation

These are preserved in `Previous_training_scripts/` for reference.

---

*Source: [deepwiki.com/Codiosityy/Forsaken-Apex](https://deepwiki.com/Codiosityy/Forsaken-Apex)*