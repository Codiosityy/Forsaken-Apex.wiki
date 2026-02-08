# Model Evaluation Framework

> **Relevant source files**
> * [Evaluate_model.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py)
> * [Evaluation_Results/test1_confusion_matrix.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test1_confusion_matrix.png)
> * [Evaluation_Results/test2_test_performance.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test2_test_performance.png)
> * [Evaluation_Results/test3_confidence_distribution.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test3_confidence_distribution.png)
> * [Evaluation_Results/test4_perturbation_stability.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test4_perturbation_stability.png)
> * [Evaluation_Results/test5_entropy_analysis.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test5_entropy_analysis.png)

## Purpose and Scope

This document provides an overview of the comprehensive model evaluation framework that validates trained wafer defect classification models through a rigorous 5-test suite. The framework operates as a post-hoc validation step, independent of the training pipeline, and generates both visual diagnostics and a structured JSON report with an overall quality score.

For details on the training systems that produce models for evaluation, see [Core Training System](/Codiosityy/Forsaken-Apex/2-core-training-system). For information on individual test methodologies, see subsections [4.1](/Codiosityy/Forsaken-Apex/4.1-evaluation-script-architecture) through [4.6](/Codiosityy/Forsaken-Apex/4.6-test-5:-entropy-analysis).

**Sources:** [Evaluate_model.py L1-L900](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L1-L900)

---

## System Architecture

The evaluation framework is implemented in a single orchestration script that loads trained models, applies five distinct validation tests, and aggregates results into a production-readiness assessment.

### Evaluation Pipeline Architecture

```

```

**Sources:** [Evaluate_model.py L17-L37](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L17-L37)

 [Evaluate_model.py L850-L900](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L850-L900)

### Core Components

#### Configuration Class

The `Config` class centralizes all evaluation parameters and paths:

| Parameter | Purpose | Default Value |
| --- | --- | --- |
| `DATASET_ROOT` | Root directory for dataset | `/kaggle/input/dataset/dataset` |
| `TEST_DIR` | Test split directory | `{DATASET_ROOT}/test` |
| `TRAIN_DIR` | Training split directory (for comparison) | `{DATASET_ROOT}/train` |
| `MODEL_PATH` | Path to trained model | `/kaggle/working/prototype_b_optimized/models/final_best.keras` |
| `OUTPUT_DIR` | Directory for evaluation outputs | `/kaggle/working/evaluation_results` |
| `IMAGE_SIZE` | Input image dimensions | 224 |
| `BATCH_SIZE` | Batch size for inference | 32 |
| `NOISE_LEVELS` | Perturbation levels for Test 4 | [0.0, 0.01, 0.05] |
| `ENTROPY_THRESHOLD` | High uncertainty threshold for Test 5 | 0.5 |

**Sources:** [Evaluate_model.py L21-L37](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L21-L37)

#### Custom Objects for Model Loading

The framework requires two custom Keras objects that were used during training:

**SEBlock** - Squeeze-and-Excitation attention module:

```

```

**FocalLoss** - Custom loss function with label smoothing:

```

```

These classes must be registered with Keras when loading models to prevent deserialization errors.

**Sources:** [Evaluate_model.py L43-L78](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L43-L78)

#### TestDataPipeline

The `TestDataPipeline` class handles data loading for evaluation:

```

```

Key methods:

* `create_dataset(directory, shuffle)` - Builds `tf.data.Dataset` from image directory
* `parse_image(filepath)` - Loads and preprocesses individual images
* `preprocess(image, label)` - Applies normalization

Unlike the training pipeline, this does **not** apply data augmentation, ensuring consistent evaluation conditions.

**Sources:** [Evaluate_model.py L84-L150](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L84-L150)

---

## Five-Test Validation Suite

The framework validates models across five complementary dimensions:

### Test Suite Overview

```

```

**Sources:** [Evaluate_model.py L153-L790](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L153-L790)

### Test Execution Flow

Each test follows a standard pattern:

1. **Setup** - Load model and data
2. **Computation** - Run predictions and calculate metrics
3. **Visualization** - Generate diagnostic plot
4. **Metrics Return** - Return structured results dictionary

The `main()` function orchestrates execution:

```

```

**Sources:** [Evaluate_model.py L850-L900](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L850-L900)

### Test Outputs

Each test produces:

* **PNG visualization** - Saved to `OUTPUT_DIR/testN_*.png`
* **Metrics dictionary** - Contains scores, statistics, and metadata

| Test | Output File | Key Metrics |
| --- | --- | --- |
| Test 1 | `test1_confusion_matrix.png` | `overall_accuracy`, `per_class_accuracy`, `f1_weighted` |
| Test 2 | `test2_test_performance.png` | `train_accuracy`, `test_accuracy`, `generalization_gap`, `consistency_score` |
| Test 3 | `test3_confidence_distribution.png` | `avg_confidence`, `overconfidence_errors`, `uncertainty_discrimination` |
| Test 4 | `test4_perturbation_stability.png` | `noise_levels`, `accuracies`, `stability_score` |
| Test 5 | `test5_entropy_analysis.png` | `avg_entropy_correct`, `avg_entropy_incorrect`, `uncertainty_ratio` |

**Sources:** [Evaluation_Results/test1_confusion_matrix.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test1_confusion_matrix.png)

 [Evaluation_Results/test2_test_performance.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test2_test_performance.png)

 [Evaluation_Results/test3_confidence_distribution.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test3_confidence_distribution.png)

 [Evaluation_Results/test4_perturbation_stability.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test4_perturbation_stability.png)

 [Evaluation_Results/test5_entropy_analysis.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test5_entropy_analysis.png)

---

## Scoring and Report Generation

### Score Aggregation Logic

The `generate_final_report()` function combines individual test scores into an overall quality assessment:

```

```

**Scoring Formula:**

```
Overall Score = 0.30 * test1_score + 
                0.25 * test2_score + 
                0.15 * test3_score + 
                0.15 * test4_score + 
                0.15 * test5_score
```

Feature learning (Test 1) receives the highest weight (30%) because accurate class discrimination is the foundation of model performance. Generalization (Test 2) is second-highest (25%) as it directly measures real-world applicability.

**Sources:** [Evaluate_model.py L792-L848](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L792-L848)

### Report Structure

The final report is saved as `validation_report.json`:

```

```

**Sources:** [Evaluate_model.py L792-L848](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L792-L848)

---

## Model Compatibility Requirements

The evaluation framework expects models trained with the current architecture:

### Required Model Properties

1. **Custom Layers**: Must include `SEBlock` layers
2. **Custom Loss**: Trained with `FocalLoss` (required for proper loading)
3. **Input Shape**: (224, 224, 3) RGB images
4. **Output**: Softmax probabilities over defect classes

### Compatible Training Scripts

The framework is compatible with models trained using:

* **kaggle-notebook.ipynb** (primary development environment)
* **train.py** (production training script)

Both scripts use identical architectures (MobileNetV2 + SEBlock + FocalLoss + Progressive Training).

**Incompatible** with models from:

* `train1.py` (CNN+SVM ensemble - different architecture)
* `train2.py` (ClassBalancedLoss - different loss function)

**Sources:** [Evaluate_model.py L43-L78](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L43-L78)

 Diagram 1 (High-Level System Architecture)

---

## Usage Patterns

### Typical Execution Workflow

```

```

### Command-Line Execution

```

```

### Integration with Training Pipeline

The evaluation framework is designed as a **decoupled post-training step**:

```

```

This design allows:

* **Independent execution** - Can evaluate any compatible model
* **Iterative refinement** - Easy to re-evaluate after retraining
* **Quality gates** - Automated pass/fail based on score thresholds

**Sources:** [Evaluate_model.py L850-L900](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L850-L900)

 Diagram 4 (Model Evaluation and Validation Framework)

---

## Key Design Principles

1. **Reproducibility** - No data augmentation during evaluation; fixed random seeds
2. **Comprehensive Coverage** - Tests span semantic, generalization, calibration, robustness, and uncertainty
3. **Visual Diagnostics** - Each test generates human-readable plots for qualitative assessment
4. **Automated Scoring** - JSON report enables programmatic quality gates
5. **Production-Focused** - Tests simulate real-world conditions (noise, uncertainty)

**Sources:** [Evaluate_model.py L1-L900](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L1-L900)