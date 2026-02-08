# Alternative Training Approaches

> **Relevant source files**
> * [Previous_training_scripts/train1.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py)
> * [Previous_training_scripts/train2.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py)

## Purpose and Scope

This document describes experimental training methodologies developed prior to the current production system. These approaches explored different strategies for handling extreme class imbalance and defect classification in wafer imagery. While not currently used in production, they informed the architectural decisions in the final system.

For information about the current production training approach, see [Core Training System](/Codiosityy/Forsaken-Apex/2-core-training-system). For evaluation methodology applied to these models, see [Model Evaluation Framework](/Codiosityy/Forsaken-Apex/4-model-evaluation-framework).

---

## Overview

The repository contains two alternative training implementations in `Previous_training_scripts/`:

| Script | Approach | Key Innovation | Status |
| --- | --- | --- | --- |
| `train2.py` | Two-Phase Training | ClassBalancedLoss + oversampling | Archived |
| `train1.py` | CNN-SVM Ensemble | Hybrid deep learning + classical ML | Archived |

Both approaches were designed to address the severe class imbalance in the wafer defect dataset, particularly the scarcity of "good" (defect-free) samples. The evolution from these methods to the current progressive resizing + FocalLoss approach represents a shift toward curriculum learning and better loss functions rather than synthetic data generation or ensemble architectures.

**Sources:** [Previous_training_scripts/train2.py L1-L535](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L1-L535)

 [Previous_training_scripts/train1.py L1-L220](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L1-L220)

---

## System Architecture Comparison

```

```

**Diagram: Architectural Evolution**

The diagram shows how both alternative approaches contributed insights to the current system: `train2.py` demonstrated the effectiveness of specialized loss functions for imbalanced data, while `train1.py` validated the need for robust feature extraction but revealed that pure neural approaches with proper loss functions outperform hybrid ensembles.

**Sources:** [Previous_training_scripts/train2.py L51-L95](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L51-L95)

 [Previous_training_scripts/train1.py L82-L96](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L82-L96)

---

## Two-Phase Training with Class Balancing (train2.py)

### Architecture Overview

The `train2.py` approach tackles extreme class imbalance through a three-pronged strategy:

1. **Synthetic oversampling** to balance training data
2. **Class-Balanced Loss** (CVPR 2019) based on effective number of samples
3. **Two-phase training**: balanced dataset → full dataset

**Configuration Parameters:**

| Parameter | Value | Purpose |
| --- | --- | --- |
| `IMG_SIZE` | 224 | Input resolution |
| `BATCH_SIZE` | 32 | Training batch size |
| `EPOCHS_PHASE1` | 30 | Balanced training epochs |
| `EPOCHS_PHASE2` | 20 | Fine-tuning epochs |
| Target samples/class | 500 | Oversampling target |

**Sources:** [Previous_training_scripts/train2.py L7-L16](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L7-L16)

---

### Class-Balanced Loss Implementation

```

```

**Diagram: ClassBalancedLoss Computation Pipeline**

The `ClassBalancedLoss` class implements the CVPR 2019 paper's approach for handling imbalanced datasets. The loss reweights each sample based on the effective number of samples in its class, where β controls the degree of reweighting.

**Key Implementation Details:**

* **Formula**: `CB(p, y) = (1-β)/(1-β^n_y) * L(p, y)`
* **β=0.9999**: High value makes weights closer to inverse frequency
* **Loss types**: Supports both `"crossentropy"` and `"focal"` (γ=2.0)
* **Normalization**: Weights sum to number of classes for stability

**Class Definition:**

The `ClassBalancedLoss` class [Previous_training_scripts/train2.py L51-L95](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L51-L95)

 extends `tf.keras.losses.Loss` with the following key methods:

* `__init__(samples_per_class, beta, loss_type, gamma)`: Computes and stores class weights
* `call(y_true, y_pred)`: Applies weights to cross-entropy or focal loss

**Weight Calculation Example:**

For a class with 5 samples (like "good" wafers) and β=0.9999:

* `effective_num = (1 - 0.9999^5) / (1 - 0.9999) ≈ 5.0`
* For a class with 1000 samples: `effective_num ≈ 632.1`
* This gives the minority class ~126x higher weight after normalization

**Sources:** [Previous_training_scripts/train2.py L51-L95](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L51-L95)

---

### Data Balancing Pipeline

```

```

**Diagram: Oversampling and Augmentation Flow**

**Balancing Strategy:**

The `create_balanced_dataset()` function [Previous_training_scripts/train2.py L100-L141](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L100-L141)

 creates a training set where all classes have approximately equal representation:

1. **Analysis Phase**: `analyze_class_distribution()` [Previous_training_scripts/train2.py L21-L46](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L21-L46)  computes class counts
2. **Repeat Factor Calculation**: Each class is repeated `max(1, target / n_samples)` times
3. **File List Expansion**: Image paths are duplicated in the dataset

**Augmentation Differentiation:**

The `create_augmentation_pipeline()` function [Previous_training_scripts/train2.py L146-L169](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L146-L169)

 applies different augmentation strategies based on class size:

| Augmentation | Minority Classes | Majority Classes |
| --- | --- | --- |
| RandomFlip | horizontal_and_vertical | horizontal only |
| RandomRotation | 0.5 (180°) | 0.25 (90°) |
| RandomZoom | 0.2 | N/A |
| RandomTranslation | 0.2, 0.2 | N/A |
| RandomBrightness | 0.3 | 0.1 |
| RandomContrast | 0.3 | 0.1 |

**Rationale**: Minority classes need more aggressive augmentation to create diverse synthetic samples, while majority classes preserve defect patterns with conservative transforms.

**Sources:** [Previous_training_scripts/train2.py L21-L46](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L21-L46)

 [Previous_training_scripts/train2.py L100-L141](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L100-L141)

 [Previous_training_scripts/train2.py L146-L169](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L146-L169)

---

### Two-Phase Training Strategy

```

```

**Diagram: Two-Phase Training Workflow**

**Phase 1: Balanced Training**

The first phase [Previous_training_scripts/train2.py L192-L243](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L192-L243)

 trains on the artificially balanced dataset:

* **Objective**: Learn to recognize all classes equally
* **Learning Rate**: 1e-3 (standard initial rate)
* **Callbacks**: * `EarlyStopping`: patience=10, monitor `val_f1` * `ReduceLROnPlateau`: factor=0.5, patience=5 * `ModelCheckpoint`: saves `best_balanced.keras`
* **Metrics**: Accuracy, Precision, Recall, F1 (weighted)

**Phase 2: Fine-Tuning**

The second phase [Previous_training_scripts/train2.py L245-L289](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L245-L289)

 adapts to real-world class distribution:

* **Objective**: Adjust decision boundaries to actual class frequencies
* **Learning Rate**: 1e-5 (100x lower for gentle adaptation)
* **Dataset**: Original imbalanced training data
* **Callbacks**: * `EarlyStopping`: patience=15 (longer for stability) * `ReduceLROnPlateau`: factor=0.3, patience=7 * `ModelCheckpoint`: saves `best_finetuned.keras`

**Key Function: `two_phase_training()`**

The orchestrator function [Previous_training_scripts/train2.py L186-L291](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L186-L291)

 accepts:

* `model`: Keras model to train
* `train_ds_balanced`: Oversampled dataset
* `train_ds_full`: Original imbalanced dataset
* `val_ds`: Validation dataset
* `class_counts`: Dictionary of class frequencies

**Sources:** [Previous_training_scripts/train2.py L174-L291](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L174-L291)

---

### Optimal Threshold Finding

```

```

**Diagram: Threshold Optimization Process**

**Motivation:**

Standard classification uses a fixed 0.5 threshold for all classes. For imbalanced datasets, optimal thresholds vary by class. A minority class might require a lower threshold to improve recall.

**Algorithm:**

The `find_optimal_threshold()` function [Previous_training_scripts/train2.py L296-L345](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L296-L345)

 implements a grid search:

1. **Prediction Collection**: Gather all validation predictions
2. **Per-Class Search**: For each class, treat as binary classification problem
3. **Grid Search**: Test thresholds from 0.1 to 0.9 in steps of 0.05
4. **F1 Maximization**: Select threshold that maximizes F1 score
5. **Return Dictionary**: Maps class names to optimal thresholds

**Example Output:**

```
good                : threshold=0.30, F1=0.847
Center             : threshold=0.55, F1=0.921
Donut              : threshold=0.50, F1=0.889
```

**Application in Inference:**

The `evaluate_with_proper_metrics()` function [Previous_training_scripts/train2.py L350-L435](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L350-L435)

 applies these thresholds:

```

```

This replaces the standard `np.argmax()` with threshold-aware prediction.

**Sources:** [Previous_training_scripts/train2.py L296-L345](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L296-L345)

 [Previous_training_scripts/train2.py L350-L435](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L350-L435)

---

### SyntheticDataGenerator

The `SyntheticDataGenerator` class [Previous_training_scripts/train2.py L440-L498](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L440-L498)

 implements SMOTE-style augmentation for images:

**Architecture:**

```

```

**Key Features:**

1. **Expansion**: Repeats each sample `repeat_factor` times in memory
2. **Per-Epoch Variation**: Applies different augmentation each epoch
3. **Heavy Augmentation**: More aggressive than standard pipelines
4. **Memory Efficient**: Generates augmented images on-the-fly during training

**Usage Pattern:**

```

```

**Sources:** [Previous_training_scripts/train2.py L440-L498](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L440-L498)

---

### Evaluation Methodology

The `evaluate_with_proper_metrics()` function [Previous_training_scripts/train2.py L350-L435](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L350-L435)

 implements imbalance-aware evaluation:

**Metrics Reported:**

| Metric | Type | Purpose |
| --- | --- | --- |
| Precision | Per-class | Fraction of correct positive predictions |
| Recall | Per-class | Fraction of actual positives found |
| F1-Score | Per-class | Harmonic mean of precision/recall |
| Support | Per-class | Number of actual samples |
| Confusion Matrix | Overall | Detailed misclassification pattern |

**Special Handling for "good" Class:**

```

```

This check [Previous_training_scripts/train2.py L427-L428](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L427-L428)

 alerts if the minority class is being missed, which is critical for production deployment where false negatives (missing defect-free wafers) are costly.

**Differences from Standard Evaluation:**

* Prioritizes **F1 score** over accuracy (accuracy is misleading for imbalanced data)
* Reports **per-class metrics** with support counts
* Uses **optimal thresholds** instead of 0.5
* Provides **weighted averages** accounting for class sizes

**Sources:** [Previous_training_scripts/train2.py L350-L435](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L350-L435)

---

## CNN-SVM Ensemble Approach (train1.py)

### Architecture Overview

The `train1.py` approach combines deep learning feature extraction with classical machine learning classification:

```

```

**Diagram: CNN-SVM Ensemble Architecture**

**Design Philosophy:**

This approach reflects **distrust in pure neural networks** for critical wafer inspection. The 60% weight on SVM suggests that traditional ML with proper kernel selection was considered more reliable than softmax classification alone.

**Sources:** [Previous_training_scripts/train1.py L82-L96](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L82-L96)

 [Previous_training_scripts/train1.py L156-L195](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L156-L195)

---

### Configuration and Data Pipeline

**Config Class:**

The `Config` class [Previous_training_scripts/train1.py L26-L41](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L26-L41)

 defines system parameters:

| Parameter | Value | Notes |
| --- | --- | --- |
| `INPUT_SHAPE` | (224, 224, 3) | Full RGB input (not grayscale) |
| `BATCH_SIZE` | 32 | Standard batch size |
| `EPOCHS` | 20 | CNN training epochs |
| `LR` | 1e-3 | Initial learning rate |
| `RANDOM_SEED` | 42 | Reproducibility |

**Data Augmentation:**

The `create_dataset()` function [Previous_training_scripts/train1.py L47-L76](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L47-L76)

 applies **geometric-only augmentation**:

```

```

**Rationale**: Avoids color/brightness augmentation that might distort defect signatures. This conservative approach is appropriate when defect appearance is critical for diagnosis.

**Sources:** [Previous_training_scripts/train1.py L26-L76](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L26-L76)

---

### CNN Component

**Model Construction:**

The `build_cnn()` function [Previous_training_scripts/train1.py L82-L96](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L82-L96)

 creates a frozen feature extractor:

```

```

**Diagram: CNN Architecture Components**

**Key Design Decisions:**

1. **Frozen Base**: `base.trainable = False` prevents fine-tuning EfficientNet
2. **High Dropout**: 0.5 rate prevents overfitting on limited data
3. **BatchNorm**: Stabilizes training with frozen features
4. **Softmax Output**: Standard classification head

**Training Configuration:**

```

```

The CNN trains for 20 epochs with early stopping (patience=5) monitoring validation accuracy.

**Sources:** [Previous_training_scripts/train1.py L82-L151](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L82-L151)

---

### SVM Component

**Feature Extraction:**

The SVM head requires dense feature vectors. The code [Previous_training_scripts/train1.py L156-L171](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L156-L171)

 extracts features from the layer before softmax:

```

```

**Output Shape**: `(batch_size, feature_dim)` where `feature_dim` depends on the Dense layer before softmax.

**SVM Configuration:**

```

```

**Key Parameters:**

| Parameter | Value | Purpose |
| --- | --- | --- |
| `kernel='rbf'` | Radial Basis Function | Non-linear decision boundaries |
| `C=10.0` | Regularization | Balances margin vs violations |
| `probability=True` | Enables probabilistic output | Required for ensemble voting |
| `class_weight='balanced'` | Inverse frequency weighting | Handles class imbalance |

**StandardScaler**: Normalizes features to zero mean and unit variance, critical for SVM performance.

**Sources:** [Previous_training_scripts/train1.py L154-L182](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L154-L182)

---

### Ensemble Voting Strategy

```

```

**Diagram: Ensemble Voting Flow**

**Implementation:**

The ensemble logic [Previous_training_scripts/train1.py L184-L195](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L184-L195)

 combines predictions:

```

```

**Weight Rationale:**

The 60/40 split favoring SVM suggests:

* **SVM reliability**: RBF kernel with balanced weights handles imbalance better
* **CNN uncertainty**: Frozen features may not capture defect nuances
* **Empirical tuning**: These weights likely optimized validation performance

**Alternative Approaches Considered:**

* **Max voting**: Take argmax from each head, majority wins (discarded - loses probability information)
* **Stacking**: Train meta-classifier on concatenated probabilities (adds complexity)
* **Dynamic weighting**: Per-class weights (not implemented)

**Sources:** [Previous_training_scripts/train1.py L184-L204](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L184-L204)

---

### Evaluation and Reporting

The final evaluation [Previous_training_scripts/train1.py L197-L216](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L197-L216)

 generates comprehensive reports:

**Metrics Computed:**

1. **Accuracy Score**: `metrics.accuracy_score(y_val, y_pred)`
2. **Classification Report**: Per-class precision, recall, F1
3. **Confusion Matrix**: Heatmap visualization saved to `ensemble_matrix.png`

**Confusion Matrix Visualization:**

```

```

**Saved Artifacts:**

| File | Type | Content |
| --- | --- | --- |
| `cnn_best.keras` | Model | Best CNN checkpoint |
| `svm_head.pkl` | Pickle | Trained SVM classifier |
| `ensemble_matrix.png` | Image | Confusion matrix heatmap |

**Sources:** [Previous_training_scripts/train1.py L197-L216](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L197-L216)

---

## Comparison and Lessons Learned

### Performance Characteristics

| Aspect | train2.py | train1.py | Current System |
| --- | --- | --- | --- |
| **Class Imbalance Handling** | Excellent (CB Loss + oversampling) | Good (SVM balanced weights) | Excellent (FocalLoss) |
| **Training Complexity** | High (two phases) | Medium (dual training) | Medium (progressive) |
| **Inference Speed** | Fast (single model) | Slow (feature extraction + SVM) | Fast (single model) |
| **Memory Requirements** | High (expanded dataset) | Medium | Low (progressive loading) |
| **Minority Class Recall** | High (aggressive aug) | Medium | High (focal loss) |

### Key Insights

**From train2.py:**

1. **Loss Functions Matter**: Class-Balanced Loss effectively handles imbalance without synthetic data
2. **Threshold Tuning**: Per-class thresholds significantly improve minority class performance
3. **Oversampling Limitations**: Synthetic data helps but doesn't replace better loss functions
4. **Two-Phase Complexity**: Separate balanced/imbalanced phases add training overhead

**From train1.py:**

1. **Ensemble Overhead**: Two-stage prediction (CNN → features → SVM) is slow for production
2. **Frozen Features**: EfficientNet without fine-tuning may miss domain-specific patterns
3. **SVM Strengths**: Classical ML with proper kernels handles small datasets well
4. **Weighted Voting**: Hardcoded weights (60/40) require manual tuning

### Evolution to Current System

The current production system combines the best insights:

```

```

**Diagram: Knowledge Transfer to Current System**

**Current System Advantages:**

1. **FocalLoss**: Inherently handles imbalance without synthetic data
2. **SEBlock**: Attention mechanism improves feature extraction without SVM
3. **Progressive Resizing**: Curriculum learning replaces two-phase training
4. **Single Model**: No ensemble complexity, faster inference
5. **MixUp**: Data augmentation during training, no dataset expansion needed

**Sources:** [Previous_training_scripts/train2.py L1-L535](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L1-L535)

 [Previous_training_scripts/train1.py L1-L220](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L1-L220)

---

## Usage and Reproduction

### Running train2.py

**Prerequisites:**

* Dataset in `/kaggle/input/data1423/Segregated_defects_grayscale/`
* TensorFlow 2.x with F1Score metric support

**Execution:**

```

```

**Expected Outputs:**

* `best_balanced.keras`: Phase 1 checkpoint
* `best_finetuned.keras`: Phase 2 checkpoint
* `wafer_classifier_imbalanced.keras`: Final model
* Console output with class distribution analysis and per-class metrics

**Key Configuration Points:**

To modify behavior, edit constants at [Previous_training_scripts/train2.py L7-L16](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L7-L16)

:

* `IMG_SIZE`: Change input resolution
* `EPOCHS_PHASE1` / `EPOCHS_PHASE2`: Adjust training duration
* Target samples in `create_balanced_dataset()` call

### Running train1.py

**Prerequisites:**

* Dataset in `/kaggle/input/dataset/dataset/`
* scikit-learn, joblib for SVM training

**Execution:**

```

```

**Expected Outputs:**

* `cnn_best.keras`: CNN checkpoint
* `svm_head.pkl`: Trained SVM classifier
* `ensemble_matrix.png`: Confusion matrix visualization
* `combined_validation_server/`: Merged val+test directory

**Important Note:**

The script creates `combined_validation_server/` by merging validation and test sets [Previous_training_scripts/train1.py L108-L119](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L108-L119)

 for more robust evaluation. This is a **data leakage risk** in true validation scenarios but acceptable for final system comparison.

**Sources:** [Previous_training_scripts/train2.py L503-L534](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train2.py#L503-L534)

 [Previous_training_scripts/train1.py L102-L219](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Previous_training_scripts/train1.py#L102-L219)