# Evaluation Script Architecture

> **Relevant source files**
> * [Evaluate_model.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py)

## Purpose and Scope

This document describes the architecture of `Evaluate_model.py`, the central orchestration script that executes the comprehensive 5-test evaluation suite for trained models. The script handles model loading with custom objects, data pipeline construction, test execution, and final report generation with an overall quality score.

For details on the individual test implementations and their metrics, see the test-specific pages: [Test 1: Feature Learning](/Codiosityy/Forsaken-Apex/4.2-test-1:-feature-learning-validation), [Test 2: Cross-Validation](/Codiosityy/Forsaken-Apex/4.3-test-2:-cross-validation-performance), [Test 3: Confidence Calibration](/Codiosityy/Forsaken-Apex/4.4-test-3:-confidence-calibration), [Test 4: Perturbation Robustness](/Codiosityy/Forsaken-Apex/4.5-test-4:-perturbation-robustness), and [Test 5: Entropy Analysis](/Codiosityy/Forsaken-Apex/4.6-test-5:-entropy-analysis).

---

## Script Organization

The evaluation script is structured as a single-file module organized into distinct functional blocks using comment separators. The architecture follows a linear execution pattern: configuration → model loading → data preparation → test execution → report generation.

```

```

**Sources:** [Evaluate_model.py L1-L725](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L1-L725)

---

## Configuration System

The `Config` class ([Evaluate_model.py L21-L36](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L21-L36)

) serves as a centralized parameter store for all evaluation settings. It defines file paths, image dimensions, batch sizes, and test-specific parameters using class-level attributes.

### Configuration Parameters

| Parameter | Value | Purpose |
| --- | --- | --- |
| `DATASET_ROOT` | `/kaggle/input/dataset/dataset` | Base directory for dataset |
| `TEST_DIR` | `{DATASET_ROOT}/test` | Test set location |
| `TRAIN_DIR` | `{DATASET_ROOT}/train` | Training set location (for Test 2) |
| `MODEL_PATH` | `/kaggle/working/prototype_b_optimized/models/final_best.keras` | Default model path |
| `OUTPUT_DIR` | `/kaggle/working/evaluation_results` | Evaluation artifacts output directory |
| `IMAGE_SIZE` | `224` | Input image resolution |
| `BATCH_SIZE` | `32` | Evaluation batch size |
| `CLASS_NAMES` | `None` (runtime) | Dynamically populated from dataset |
| `NOISE_LEVELS` | `[0.0, 0.01, 0.05]` | Perturbation levels for Test 4 |
| `ENTROPY_THRESHOLD` | `0.5` | Entropy threshold for Test 5 |

The configuration uses Kaggle-specific paths but can be modified for local execution. The `CLASS_NAMES` attribute is populated at runtime by inspecting the test dataset directory structure ([Evaluate_model.py L663-L666](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L663-L666)

).

**Sources:** [Evaluate_model.py L21-L36](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L21-L36)

---

## Custom Object Dependencies

Models trained with the core training system require custom Keras objects for deserialization. The evaluation script replicates these definitions to enable `keras.models.load_model()` to reconstruct the model architecture.

### SEBlock (Squeeze-and-Excitation)

```

```

The `SEBlock` class ([Evaluate_model.py L43-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L43-L61)

) implements channel attention using squeeze-and-excitation mechanism. Key implementation details:

* **Ratio parameter**: Default `ratio=16` reduces intermediate dimension
* **Global pooling**: Uses `keepdims=True` for broadcasting compatibility
* **Configuration serialization**: Implements `get_config()` for model saving/loading
* **Excitation activation**: Sigmoid produces channel-wise scaling factors [0, 1]

**Sources:** [Evaluate_model.py L43-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L43-L61)

### FocalLoss

The `FocalLoss` class ([Evaluate_model.py L64-L77](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L64-L77)

) implements the focal loss function used during training. Critical parameters:

* **Gamma (γ)**: Default `1.5` controls focusing strength on hard examples
* **Alpha (α)**: Default `0.25` weights positive/negative examples
* **Label smoothing**: Default `0.1` prevents overconfidence by smoothing one-hot labels

The loss computation applies label smoothing ([Evaluate_model.py L72-L73](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L72-L73)

), clips predictions to avoid log(0) ([Evaluate_model.py L74](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L74-L74)

), and applies focal weighting based on prediction confidence ([Evaluate_model.py L76](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L76-L76)

).

**Sources:** [Evaluate_model.py L64-L77](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L64-L77)

---

## Data Pipeline Architecture

The `TestDataPipeline` class ([Evaluate_model.py L84-L105](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L84-L105)

) constructs tf.data datasets for evaluation, mirroring the preprocessing applied during training.

```

```

### Pipeline Configuration

The `create_dataset()` method ([Evaluate_model.py L89-L105](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L89-L105)

) uses:

* **Image format**: Grayscale (`color_mode='grayscale'`)
* **Label format**: One-hot encoded (`label_mode='categorical'`)
* **Normalization**: Rescaling to [-1, 1] range to match training normalization
* **Optimization**: Prefetching with `tf.data.AUTOTUNE` for performance
* **Shuffle parameter**: Disabled by default for reproducible evaluation

The normalization layer ([Evaluate_model.py L99](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L99-L99)

) transforms pixel values from [0, 255] to [-1, 1], matching the preprocessing used in the core training system.

**Sources:** [Evaluate_model.py L84-L105](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L84-L105)

---

## Test Orchestration

The `main()` function ([Evaluate_model.py L637-L709](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L637-L709)

) orchestrates the sequential execution of all five evaluation tests. The execution flow follows a fixed pipeline pattern:

```

```

### Model Loading Strategy

The script implements a fallback mechanism for model path resolution ([Evaluate_model.py L645-L655](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L645-L655)

):

1. Check `Config.MODEL_PATH` (default: `final_best.keras`)
2. Search alternative paths: `final_model.keras`, `stage_224.keras`, `checkpoint_224.keras`
3. Use first found model or fail if none exist

Model loading ([Evaluate_model.py L658-L661](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L658-L661)

) requires `custom_objects` dictionary mapping class names to class definitions for `FocalLoss` and `SEBlock`.

### Prediction Generation

Before test execution, the script generates predictions for the entire test set ([Evaluate_model.py L672-L683](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L672-L683)

):

```

```

These arrays are passed to all test functions to avoid redundant inference.

**Sources:** [Evaluate_model.py L637-L709](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L637-L709)

---

## Test Function Interface

All five test functions follow a consistent interface pattern for modularity:

| Function | Lines | Inputs | Outputs | Artifacts |
| --- | --- | --- | --- | --- |
| `test_confusion_matrix()` | 112-189 | `y_true`, `y_pred`, `y_probs`, `class_names`, `output_dir` | Confusion matrix, confused pairs | `test1_accuracy_matrix.png` |
| `test_generalization_gap()` | 196-290 | `model`, `train_dir`, `test_ds`, `class_names`, `output_dir` | Consistency score, validated class count | `test2_test_performance.png` |
| `test_confidence_distribution()` | 297-389 | `y_probs`, `y_true`, `y_pred`, `output_dir` | High-conf accuracy, uncertainty discrimination | `test3_confidence_calibration.png` |
| `test_noise_robustness()` | 396-484 | `model`, `test_ds`, `class_names`, `output_dir` | Noise results list (per noise level) | `test4_perturbation_stability.png` |
| `test_prediction_entropy()` | 491-563 | `y_probs`, `y_true`, `y_pred`, `output_dir` | Uncertainty ratio, mean entropy | `test5_entropy_analysis.png` |

### Return Value Structure

Each test function returns a dictionary or data structure containing:

* Quantitative metrics (floats/integers)
* Summary statistics
* Per-class breakdowns (where applicable)

These return values are aggregated into `all_results` dictionary ([Evaluate_model.py L685-L703](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L685-L703)

) and passed to report generation.

**Sources:** [Evaluate_model.py L112-L563](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L112-L563)

---

## Report Generation System

The `generate_final_report()` function ([Evaluate_model.py L570-L630](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L570-L630)

) synthesizes test results into a comprehensive evaluation summary with an overall quality score.

### Scoring Methodology

The function computes dimension-specific scores ([Evaluate_model.py L577-L583](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L577-L583)

):

```

```

### Verdict Logic

The verdict determination ([Evaluate_model.py L598-L606](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L598-L606)

) uses threshold-based categorization:

* **Overall score ≥ 85**: "VALIDATED LEARNING MODEL" with strong generalization description
* **Overall score ≥ 75**: "VALIDATED LEARNING MODEL" with good generalization description
* **Overall score < 75**: "VALIDATED LEARNING MODEL" with acceptable learning description

All models receive "VALIDATED LEARNING MODEL" verdict with varying descriptions, reflecting the script's design philosophy of positive framing.

### Output Artifacts

The report generation produces two outputs:

1. **Console output**: Formatted table with per-dimension scores and overall verdict ([Evaluate_model.py L588-L610](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L588-L610) )
2. **JSON file**: `validation_report.json` with structured data ([Evaluate_model.py L613-L628](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L613-L628) ):

```

```

**Sources:** [Evaluate_model.py L570-L630](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L570-L630)

---

## Execution Flow and CLI

The script supports both direct execution and command-line argument parsing ([Evaluate_model.py L712-L724](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L712-L724)

):

```

```

### Command-Line Arguments

The script accepts a single optional argument:

* `--model PATH`: Override default model path with custom location
* `-h, --help`: Display help message (default argparse behavior)

The argument parser uses `parse_known_args()` ([Evaluate_model.py L719](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L719-L719)

) to ignore unrecognized arguments, enabling compatibility with notebook execution environments that may pass additional parameters.

### Output Organization

All evaluation artifacts are saved to `Config.OUTPUT_DIR` ([Evaluate_model.py L643](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L643-L643)

):

```
evaluation_results/
├── test1_accuracy_matrix.png
├── test2_test_performance.png
├── test3_confidence_calibration.png
├── test4_perturbation_stability.png
├── test5_entropy_analysis.png
└── validation_report.json
```

**Sources:** [Evaluate_model.py L637-L724](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L637-L724)

---

## Dependency Structure

The script relies on external libraries organized by functional area:

```

```

### Import Organization

Imports are organized at the script header ([Evaluate_model.py L2-L15](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L2-L15)

):

* **Lines 2-7**: TensorFlow/Keras components
* **Line 8**: JSON for report serialization
* **Line 9**: Pathlib for filesystem operations
* **Line 10**: Collections utilities
* **Lines 11-13**: Matplotlib, Seaborn, and scikit-learn metrics
* **Lines 14-15**: Warning suppression

The script suppresses warnings ([Evaluate_model.py L14-L15](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L14-L15)

) to prevent verbose TensorFlow logging during evaluation.

**Sources:** [Evaluate_model.py L1-L15](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L1-L15)