# Test 3: Confidence Calibration

> **Relevant source files**
> * [Evaluate_model.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py)
> * [Evaluation_Results/test3_confidence_distribution.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test3_confidence_distribution.png)

## Purpose and Scope

This page documents Test 3 of the 5-test evaluation suite, which validates the model's confidence calibration and uncertainty quantification capabilities. This test analyzes whether the model's predicted confidence levels appropriately match its actual accuracy and whether it demonstrates proper uncertainty awareness when making incorrect predictions.

For information about the overall evaluation framework and test orchestration, see [Evaluation Script Architecture](/Codiosityy/Forsaken-Apex/4.1-evaluation-script-architecture). For related uncertainty analysis using information theory, see [Test 5: Entropy Analysis](/Codiosityy/Forsaken-Apex/4.6-test-5:-entropy-analysis).

---

## Overview

Confidence calibration is the alignment between a model's predicted probability (confidence) and its true correctness likelihood. A well-calibrated model should:

* Assign high confidence to correct predictions
* Assign lower confidence to incorrect predictions
* Avoid overconfidence on errors

The test implements this validation by analyzing the probability distributions output by the model's softmax layer, computing discrimination metrics between correct and incorrect predictions, and generating calibration curves.

**Sources:** [Evaluate_model.py L297-L389](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L297-L389)

---

## Test Implementation Architecture

```

```

**Sources:** [Evaluate_model.py L297-L389](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L297-L389)

---

## Function Signature and Parameters

The test is implemented as the `test_confidence_distribution` function:

| Parameter | Type | Description |
| --- | --- | --- |
| `y_probs` | `np.ndarray (N, num_classes)` | Raw softmax probability outputs from model |
| `y_true` | `np.ndarray (N, num_classes)` | One-hot encoded ground truth labels |
| `y_pred` | `np.ndarray (N, num_classes)` | One-hot encoded predictions (for consistency) |
| `output_dir` | `str` | Directory path for saving visualization outputs |

**Returns:** `dict` containing:

* `high_conf_accuracy`: Precision at confidence threshold > 0.8
* `uncertainty_discrimination`: Mean confidence difference (correct - incorrect)

**Sources:** [Evaluate_model.py L297-L300](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L297-L300)

---

## Confidence Extraction Process

```

```

The confidence extraction operates on the raw probability distributions:

1. **Confidence extraction**: Maximum probability across classes represents the model's confidence in its prediction
2. **Correctness determination**: Compare predicted class indices with true class indices
3. **Partitioning**: Split confidence values into correct and incorrect prediction sets

**Sources:** [Evaluate_model.py L307-L313](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L307-L313)

---

## Core Metrics

### High-Confidence Accuracy

Measures the precision of predictions when the model expresses high confidence (>80%):

```
high_conf_correct = count((confidence > 0.8) AND correct)
total_high_conf = count(confidence > 0.8)
precision_at_high_conf = (high_conf_correct / total_high_conf) × 100
```

This metric validates that high confidence correlates with actual correctness.

**Sources:** [Evaluate_model.py L316-L318](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L316-L318)

### Uncertainty Discrimination

Quantifies the model's ability to distinguish between correct and incorrect predictions through confidence levels:

```
uncertainty_diff = mean(correct_conf) - mean(incorrect_conf)
```

Values > 0 indicate the model appropriately assigns higher confidence to correct predictions. Larger positive values demonstrate stronger discrimination capability.

**Sources:** [Evaluate_model.py L327-L329](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L327-L329)

### Calibration Analysis

For confidence thresholds at 0.7, 0.8, and 0.9, the test computes:

| Metric | Description |
| --- | --- |
| Accuracy | Proportion of correct predictions above threshold |
| Support | Number of predictions meeting threshold |

This analysis reveals whether confidence levels align with empirical accuracy at different operating points.

**Sources:** [Evaluate_model.py L333-L340](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L333-L340)

### Overconfidence Detection

Counts predictions with >90% confidence that are incorrect:

```

```

Low counts indicate the model avoids false certainty on errors, a desirable safety property.

**Sources:** [Evaluate_model.py L343-L345](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L343-L345)

---

## Visualization Outputs

The test generates a two-panel figure saved as `test3_confidence_calibration.png`:

### Panel 1: Confidence Distribution by Correctness

```

```

This histogram overlays confidence distributions for correct (green) and incorrect (red) predictions. Well-calibrated models show:

* Correct predictions concentrated at higher confidence values
* Incorrect predictions distributed toward lower confidence values
* Clear visual separation between distributions

**Sources:** [Evaluate_model.py L351-L360](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L351-L360)

### Panel 2: Reliability Diagram

The reliability diagram plots mean predicted confidence vs. actual accuracy in binned intervals:

| Component | Implementation |
| --- | --- |
| Bin edges | `np.linspace(0.5, 1.0, 6)` - 5 bins from 50% to 100% |
| Bin requirement | Minimum 5 predictions per bin for statistical validity |
| Perfect calibration | Diagonal line y=x |
| Model performance | Blue line with markers |

Points near the diagonal indicate good calibration. Points below the diagonal indicate overconfidence; points above indicate underconfidence.

**Sources:** [Evaluate_model.py L363-L380](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L363-L380)

---

## Console Output Format

The test prints a structured analysis report:

```
================================================================================
TEST 3: CONFIDENCE CALIBRATION ANALYSIS
================================================================================
Evaluating model's uncertainty awareness and calibration

Metric                              Value
-------------------------------------------------------
High-confidence accuracy (>80%)              XX.X%
Mean confidence (correct)                     X.XX%
Mean confidence (incorrect)                   X.XX%

Uncertainty Discrimination: X.XX%
  (Higher values indicate better uncertainty awareness)

Calibration Analysis (High-Confidence Predictions):
Confidence Range     Accuracy    Support
---------------------------------------------
>0.7                   XX.XX%        XXX
>0.8                   XX.XX%        XXX
>0.9                   XX.XX%        XXX

Overconfidence Errors (>90% confidence, wrong): X
✓ Model avoids false confidence on incorrect predictions
```

**Sources:** [Evaluate_model.py L320-L345](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L320-L345)

---

## Integration with Evaluation Framework

```

```

Test 3 is invoked from the main evaluation sequence after predictions are generated:

1. **Invocation**: Called with probability arrays from model inference
2. **Execution**: Computes calibration metrics and generates plots
3. **Result storage**: Metrics added to `all_results` dictionary under `'calibration'` key
4. **Final reporting**: Contributes to overall evaluation score with 95% weight in scoring logic

**Sources:** [Evaluate_model.py L696-L697](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L696-L697)

 [Evaluate_model.py L570-L630](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L570-L630)

---

## Output File Structure

| File | Format | Contents |
| --- | --- | --- |
| `test3_confidence_calibration.png` | PNG (1400×500 px, 150 DPI) | Two-panel figure: confidence distributions + reliability diagram |
| `validation_report.json` | JSON | Contains `calibration` field with `high_conf_accuracy` and `uncertainty_discrimination` metrics |

**Sources:** [Evaluate_model.py L383](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L383-L383)

 [Evaluate_model.py L626-L628](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L626-L628)

---

## Mathematical Formulation

### Confidence Score

For a prediction with probability vector **p** = [p₁, p₂, ..., pₖ]:

```
confidence(p) = max(p₁, p₂, ..., pₖ)
```

### Uncertainty Discrimination

```yaml
D = μ_correct - μ_incorrect

where:
  μ_correct = (1/N_c) Σ confidence(pᵢ) for correct predictions
  μ_incorrect = (1/N_i) Σ confidence(pⱼ) for incorrect predictions
```

### Expected Calibration Error (Implicit)

While not explicitly computed, the reliability diagram visualizes:

```
ECE = Σ (|accuracy(Bₘ) - confidence(Bₘ)|) × (|Bₘ| / N)
      m

where Bₘ are confidence bins
```

**Sources:** [Evaluate_model.py L307-L328](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L307-L328)

---

## Code-to-Concept Mapping

| Code Entity | Conceptual Role |
| --- | --- |
| `np.max(y_probs, axis=1)` | Confidence extraction from softmax layer |
| `correct_mask` | Ground truth for calibration analysis |
| `high_conf_correct` / `np.sum(confidences > 0.8)` | Precision at high confidence threshold |
| `np.mean(correct_conf) - np.mean(incorrect_conf)` | Uncertainty discrimination metric |
| `bin_edges = np.linspace(0.5, 1.0, 6)` | Calibration binning strategy |
| `axes[0].hist(...)` | Confidence distribution visualization |
| `axes[1].plot([0.5, 1.0], [0.5, 1.0], 'k--')` | Perfect calibration reference line |

**Sources:** [Evaluate_model.py L307-L380](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L307-L380)

---

## Relationship to Custom Training Components

Test 3 operates on outputs from models trained with specific loss functions and architectures:

| Training Component | Relevance to Calibration |
| --- | --- |
| `FocalLoss` (gamma=1.5) | Affects probability distribution sharpness; higher gamma may increase confidence separation |
| `label_smoothing=0.1` | Prevents overconfidence by softening target distributions |
| `SEBlock` attention | No direct impact on calibration (architectural feature) |

The calibration test validates whether these training mechanisms produce well-calibrated probability outputs at inference time.

**Sources:** [Evaluate_model.py L64-L77](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L64-L77)

---

## Thresholds and Configuration

Calibration analysis parameters are defined in the `Config` class:

```

```

These values define operating points for metric computation and ensure statistical validity of binned analyses.

**Sources:** [Evaluate_model.py L316-L369](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L316-L369)

---

## Execution Context

Test 3 requires:

1. **Loaded model**: Must be loaded with custom objects `FocalLoss` and `SEBlock`
2. **Test dataset**: Predictions generated via `TestDataPipeline.create_dataset()`
3. **Output directory**: `Config.OUTPUT_DIR` must exist for saving visualizations

It is executed after Test 1 (confusion matrix) and Test 2 (generalization gap) in the evaluation sequence, using the same prediction arrays to maintain consistency across tests.

**Sources:** [Evaluate_model.py L637-L710](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L637-L710)