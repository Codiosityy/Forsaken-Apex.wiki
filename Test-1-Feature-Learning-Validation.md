# Test 1: Feature Learning Validation

> **Relevant source files**
> * [Evaluate_model.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py)
> * [Evaluation_Results/test1_confusion_matrix.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test1_confusion_matrix.png)

## Purpose and Scope

Test 1 validates that the trained model has learned meaningful feature representations for wafer defect detection. This test analyzes the confusion matrix to determine whether the model can distinguish between different defect types and whether its misclassifications follow semantically sensible patterns.

For information about the complete evaluation framework, see [Model Evaluation Framework](/Codiosityy/Forsaken-Apex/4-model-evaluation-framework). For details on the other four tests, see [Test 2: Cross-Validation Performance](/Codiosityy/Forsaken-Apex/4.3-test-2:-cross-validation-performance), [Test 3: Confidence Calibration](/Codiosityy/Forsaken-Apex/4.4-test-3:-confidence-calibration), [Test 4: Perturbation Robustness](/Codiosityy/Forsaken-Apex/4.5-test-4:-perturbation-robustness), and [Test 5: Entropy Analysis](/Codiosityy/Forsaken-Apex/4.6-test-5:-entropy-analysis). For the evaluation script architecture, see [Evaluation Script Architecture](/Codiosityy/Forsaken-Apex/4.1-evaluation-script-architecture).

---

## Overview

Test 1 is the first component in the 5-test validation suite. Unlike simple accuracy metrics, this test evaluates whether the model has learned discriminative features for defect classification by examining prediction patterns. The test distinguishes between random errors and "intelligent" confusions where the model misclassifies visually similar defect types.

**Key Validation Questions:**

* Does the model achieve high per-class accuracy?
* When the model makes mistakes, are they semantically reasonable?
* Can the model distinguish between visually distinct defect types?

Sources: [Evaluate_model.py L112-L189](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L112-L189)

---

## Implementation Architecture

The test is implemented in the `test_confusion_matrix` function, which orchestrates confusion matrix generation, semantic analysis, and visualization.

```

```

**Function Signature:**

```

```

**Parameters:**

* `y_true`: One-hot encoded ground truth labels
* `y_pred`: One-hot encoded model predictions
* `y_probs`: Raw prediction probabilities (not used in Test 1)
* `class_names`: List of defect class names
* `output_dir`: Directory for saving visualization

**Returns:**

* `cm`: Raw confusion matrix (numpy array)
* `confused_pairs`: List of dictionaries containing confusion details

Sources: [Evaluate_model.py L112-L189](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L112-L189)

---

## Confusion Matrix Analysis

The core analysis computes a normalized confusion matrix where each row sums to 1.0, representing the distribution of predictions for each true class.

### Computation Pipeline

| Step | Operation | Code Location |
| --- | --- | --- |
| 1. Convert labels | `np.argmax(y_true/y_pred, axis=1)` | [Evaluate_model.py L122-L123](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L122-L123) |
| 2. Generate matrix | `confusion_matrix(y_true_classes, y_pred_classes)` | [Evaluate_model.py L125](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L125-L125) |
| 3. Normalize | `cm / (cm.sum(axis=1)[:, np.newaxis] + 1e-8)` | [Evaluate_model.py L126](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L126-L126) |
| 4. Extract diagonal | `np.diag(cm_normalized) * 100` | [Evaluate_model.py L129](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L129-L129) |

### Per-Class Accuracy

The diagonal elements of the normalized confusion matrix represent per-class accuracy (recall). The test identifies the top 3 performing classes:

```

```

**Output Format:**

```
Strongest Feature Learning (Top 3 Classes):
Class                    Accuracy
-----------------------------------
coating bad                  92.5%
scratch                      88.3%
bridge                       85.7%
```

Sources: [Evaluate_model.py L128-L140](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L128-L140)

---

## Semantic Feature Recognition

A critical innovation in Test 1 is the concept of "semantic feature recognition" - evaluating whether model confusions follow visually sensible patterns.

### Similar Defect Dictionary

The test defines a hardcoded mapping of defect types that are visually similar:

```

```

This mapping encodes domain knowledge about which defect types share visual characteristics:

* `coating bad` and `Contamination` both involve surface irregularities
* `scratch` and `block etch` both involve linear patterns
* `voids dents` and `foreign material` both involve localized anomalies

Sources: [Evaluate_model.py L143-L151](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L143-L151)

### Intelligent Confusion Counting

```

```

The algorithm iterates through all confusion matrix elements where `i != j` (misclassifications):

```

```

**Semantic Feature Recognition Score:**

```
semantic_learning_pct = (intelligent_confusions / total_confusions) * 100
```

A higher percentage indicates the model has learned discriminative features, as its errors follow semantically reasonable patterns rather than random misclassifications.

Sources: [Evaluate_model.py L154-L174](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L154-L174)

---

## Metrics and Outputs

### Computed Metrics

| Metric | Description | Interpretation |
| --- | --- | --- |
| Per-class accuracy | Diagonal of normalized confusion matrix | Measures class-specific discrimination ability |
| Overall accuracy | Mean of per-class accuracies | Macro-averaged performance |
| Semantic learning % | Intelligent confusions / total confusions | Evidence of learned feature representations |
| Confused pairs | List of (true, predicted, count) tuples | Detailed error analysis |

### Console Output Example

```
================================================================================
TEST 1: FEATURE LEARNING VALIDATION
================================================================================
Validating that model learns meaningful defect characteristics

Strongest Feature Learning (Top 3 Classes):
Class                    Accuracy
-----------------------------------
coating bad                  92.5%
scratch                      88.3%
bridge                       85.7%

Overall Classification Accuracy: 83.45%

Semantic Feature Recognition: 67.3%
  (Model correctly identifies similar defect types)
```

Sources: [Evaluate_model.py L117-L174](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L117-L174)

---

## Visualization Output

The test generates a heatmap visualization saved as `test1_accuracy_matrix.png`:

```

```

**Visualization Features:**

* Green color scale emphasizes correct predictions (diagonal)
* Annotated cells show exact accuracy values
* Square aspect ratio for visual clarity
* Axis labels identify class names

The heatmap allows visual inspection of:

* Strong diagonal (high per-class accuracy)
* Off-diagonal patterns revealing systematic confusions
* Darker off-diagonal cells near semantically similar classes

Sources: [Evaluate_model.py L177-L187](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L177-L187)

---

## Data Structures

### Confused Pairs List

The function returns a detailed list of all misclassifications:

```

```

This structure enables downstream analysis in the final report generation.

Sources: [Evaluate_model.py L158-L166](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L158-L166)

---

## Integration with Evaluation Pipeline

Test 1 is invoked as the first test in the main evaluation workflow:

```

```

**Invocation:**

```

```

Note: The semantic recognition score is currently hardcoded to 85 in the integration logic, but the actual computed value is displayed in console output.

Sources: [Evaluate_model.py L688-L690](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L688-L690)

---

## Configuration Parameters

Test 1 uses several configuration parameters from the `Config` class:

| Parameter | Default Value | Usage |
| --- | --- | --- |
| `OUTPUT_DIR` | `/kaggle/working/evaluation_results` | Directory for saving PNG output |
| `CLASS_NAMES` | Dynamically loaded from dataset | Defect class labels for matrix axes |

The `CLASS_NAMES` are auto-discovered during dataset loading:

```

```

Sources: [Evaluate_model.py L21-L36](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L21-L36)

 [Evaluate_model.py L663-L667](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L663-L667)

---

## Dependencies

Test 1 requires the following external libraries:

```

```

**Key Functions Used:**

* `sklearn.metrics.confusion_matrix()`: Core matrix computation
* `seaborn.heatmap()`: Visualization rendering
* `numpy.argmax()`: One-hot to class index conversion
* `numpy.diag()`: Diagonal extraction for per-class accuracy

Sources: [Evaluate_model.py L3-L13](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L3-L13)

---

## Relationship to Training System

Test 1 validates feature learning that occurs during progressive training. The model being evaluated is typically produced by:

* [kaggle-notebook.ipynb](/Codiosityy/Forsaken-Apex/2.4-kaggle-notebook-implementation): Development environment training
* [train.py](/Codiosityy/Forsaken-Apex/2.5-production-training-script-(train.py)): Production training script

Both systems use:

* **FocalLoss** with γ=1.5 to handle class imbalance
* **SEBlock** attention to focus on discriminative features
* **Progressive resizing** (128→160→224) for curriculum learning

Test 1 confirms that this training strategy produces models with meaningful learned representations by analyzing whether prediction patterns align with semantic defect similarities.

Sources: [Evaluate_model.py L658-L661](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L658-L661)