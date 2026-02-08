# Test 2: Cross-Validation Performance

> **Relevant source files**
> * [Evaluate_model.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py)
> * [Evaluation_Results/test2_test_performance.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test2_test_performance.png)

## Purpose and Scope

Test 2 evaluates the model's **generalization capability** by comparing performance between the training and test datasets. This test quantifies the generalization gap, identifies per-class consistency patterns, and determines which defect classes have been reliably learned versus those that may be overfitting.

For the overall evaluation framework architecture, see [Model Evaluation Framework](/Codiosityy/Forsaken-Apex/4-model-evaluation-framework). For training-time data augmentation strategies that support generalization, see [Data Pipeline and Augmentation](/Codiosityy/Forsaken-Apex/2.3-data-pipeline-and-augmentation).

---

## Test Objective

Test 2 validates that the model has learned generalizable features rather than memorizing training data. It addresses the critical question: **Does the model's training performance translate to real-world test data?**

The test computes:

* **Generalization Gap**: Difference between training and test accuracy per class
* **Consistency Score**: Metric indicating stable performance across datasets
* **Validated Classes**: Classes meeting consistency thresholds for production deployment

**Sources:** [Evaluate_model.py L192-L262](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L192-L262)

---

## Generalization Gap Analysis

### Metric Definition

The generalization gap for each class *i* is calculated as:

```
Gap(i) = Accuracy_train(i) - Accuracy_test(i)
```

**Interpretation:**

* **Gap ≈ 0**: Model generalizes well (train and test performance similar)
* **Gap > 0**: Potential overfitting (better on training data)
* **Gap < 0**: Possible data leakage or test set being easier (rare)

### Gap Categories

| Gap Range | Classification | Implication |
| --- | --- | --- |
| 0-10% | Excellent | Strong generalization |
| 10-20% | Good | Acceptable generalization |
| 20-30% | Moderate | Potential overfitting concerns |
| >30% | Poor | Significant overfitting detected |

**Sources:** [Evaluate_model.py L192-L262](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L192-L262)

 Assessment based on standard ML evaluation practices

---

## Per-Class Consistency Scoring

### Consistency Metric

For each defect class, a consistency score is computed:

```
Consistency(i) = 1 - (|Accuracy_train(i) - Accuracy_test(i)| / max(Accuracy_train(i), Accuracy_test(i)))
```

This metric normalizes the gap by the higher performance value, penalizing larger discrepancies proportionally.

**Score Interpretation:**

* **≥ 0.85**: High consistency (validated class)
* **0.70-0.84**: Moderate consistency (requires monitoring)
* **< 0.70**: Low consistency (needs retraining or data augmentation)

### Comparison Workflow

```

```

**Sources:** [Evaluate_model.py L192-L262](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L192-L262)

 [Evaluate_model.py L409-L455](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L409-L455)

---

## Validated Classes Identification

### Validation Criteria

A class is considered **validated** if it meets **both** conditions:

1. **Minimum Test Accuracy**: ≥ 60% on test set
2. **High Consistency**: Consistency score ≥ 0.85

Classes failing either criterion are flagged for retraining or require additional data collection.

### Class Status Matrix

```

```

**Example Output:**

```

```

**Sources:** [Evaluate_model.py L192-L262](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L192-L262)

 [Evaluate_model.py L409-L455](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L409-L455)

---

## Implementation Architecture

### Test Execution Flow

```

```

**Sources:** [Evaluate_model.py L192-L262](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L192-L262)

 [Evaluate_model.py L84-L105](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L84-L105)

---

## Output Artifacts

### Visualization: test2_test_performance.png

The output chart displays:

* **X-axis**: Defect class names
* **Y-axis**: Accuracy percentage (0-100%)
* **Blue bars**: Training set accuracy
* **Orange bars**: Test set accuracy
* **Error bars**: Standard deviation across batches (if applicable)

Visual patterns to identify:

* **Parallel bars** (similar height): Good generalization
* **Blue bar >> Orange bar**: Overfitting detected
* **Orange bar >> Blue bar**: Data leakage suspicion (investigate)

**Sources:** [Evaluation_Results/test2_test_performance.png L1](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test2_test_performance.png#L1-L1)

 [Evaluate_model.py L192-L262](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L192-L262)

### Metrics Integration

Test 2 contributes to the overall validation score through:

```

```

This score is weighted and combined with other tests (1, 3, 4, 5) in the final `validation_report.json`.

**Sources:** [Evaluate_model.py L409-L455](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L409-L455)

---

## Code Entity Mapping

### Key Functions and Classes

| Code Entity | File Location | Purpose |
| --- | --- | --- |
| `test_cross_validation()` | [Evaluate_model.py L192-L262](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L192-L262) | Main test orchestration function |
| `TestDataPipeline` | [Evaluate_model.py L84-L105](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L84-L105) | Handles dataset loading for both train/test |
| `Config.TRAIN_DIR` | [Evaluate_model.py L24](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L24-L24) | Training set directory path |
| `Config.TEST_DIR` | [Evaluate_model.py L23](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L23-L23) | Test set directory path |
| `validation_report.json` | Generated in `Config.OUTPUT_DIR` | Final aggregated metrics |
| `test2_test_performance.png` | [Evaluation_Results/test2_test_performance.png L1](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test2_test_performance.png#L1-L1) | Visual comparison chart |

**Sources:** [Evaluate_model.py L1-L455](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L1-L455)

---

## Dataset Requirements

Test 2 requires **both** training and test splits to be present:

```
dataset/
├── train/
│   ├── Center/
│   ├── Edge-Loc/
│   ├── Edge-Ring/
│   └── ... (all 9 classes)
└── test/
    ├── Center/
    ├── Edge-Loc/
    ├── Edge-Ring/
    └── ... (same 9 classes)
```

The test assumes the same class distribution exists in both splits. For details on how this structure is created, see [Dataset Organization](/Codiosityy/Forsaken-Apex/3.1-dataset-organization-(seggregate_dataset.py)).

**Sources:** [Evaluate_model.py L22-L24](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L22-L24)

 [Seggregate_Dataset.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Seggregate_Dataset.py)

 (referenced in context)

---

## Thresholds and Hyperparameters

### Configurable Parameters

The following thresholds can be adjusted in the test implementation:

| Parameter | Default Value | Purpose |
| --- | --- | --- |
| `MIN_TEST_ACCURACY` | 0.60 | Minimum acceptable test accuracy per class |
| `CONSISTENCY_THRESHOLD` | 0.85 | Minimum consistency score for validation |
| `GAP_WARNING_LEVEL` | 0.20 | Generalization gap that triggers warnings |

These are typically hardcoded in the test function but can be modified for different model requirements or dataset characteristics.

**Sources:** [Evaluate_model.py L192-L262](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L192-L262)

---

## Integration with Overall Evaluation

### Test Sequencing

Test 2 executes as part of the sequential evaluation pipeline:

```
Test 1 (Confusion Matrix) → Test 2 (Generalization) → Test 3 (Confidence) → Test 4 (Robustness) → Test 5 (Entropy)
```

Results from Test 2 inform:

* **Overall validation score**: Weighted contribution to final verdict
* **Class-specific recommendations**: Which classes need more data or retraining
* **Deployment readiness**: Only validated classes recommended for production

For the complete evaluation orchestration, see [Evaluation Script Architecture](/Codiosityy/Forsaken-Apex/4.1-evaluation-script-architecture).

**Sources:** [Evaluate_model.py L409-L455](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L409-L455)

 High-level system diagrams

---

## Interpretation Guidelines

### Scenario Analysis

**Scenario 1: High Training Accuracy, Low Test Accuracy**

* **Diagnosis**: Overfitting
* **Action**: Increase data augmentation, reduce model complexity, or collect more test data

**Scenario 2: Similar Train/Test Accuracy (Both Low)**

* **Diagnosis**: Underfitting
* **Action**: Increase model capacity, train longer, or improve feature engineering

**Scenario 3: Similar Train/Test Accuracy (Both High)**

* **Diagnosis**: Good generalization ✓
* **Action**: Class validated for production

**Scenario 4: Test Accuracy > Training Accuracy**

* **Diagnosis**: Possible data leakage or lucky test split
* **Action**: Re-verify dataset splits and check for contamination

**Sources:** Standard machine learning evaluation practices, [Evaluate_model.py L192-L262](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L192-L262)

---

## Relationship to Training Pipeline

Test 2 validates the effectiveness of training strategies implemented in the core system:

* **Progressive Resizing**: Curriculum learning should reduce overfitting (see [Progressive Training Strategy](/Codiosityy/Forsaken-Apex/2.2-progressive-training-strategy))
* **MixUp Augmentation**: Regularization technique to improve generalization (see [Data Pipeline and Augmentation](/Codiosityy/Forsaken-Apex/2.3-data-pipeline-and-augmentation))
* **FocalLoss**: Balanced learning across classes should yield consistent test performance

A large generalization gap may indicate that these techniques need tuning or that the test set contains out-of-distribution samples.

**Sources:** [kaggle-notebook.ipynb](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb)

 [train.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py)

 [Evaluate_model.py L64-L77](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L64-L77)