# Test 5: Entropy Analysis

> **Relevant source files**
> * [Evaluate_model.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py)
> * [Evaluation_Results/test5_entropy_analysis.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test5_entropy_analysis.png)

## Purpose and Scope

Test 5 implements information-theoretic uncertainty quantification by analyzing the entropy of model predictions. This test validates that the model exhibits appropriate uncertainty awareness: confident (low-entropy) predictions should correlate with correctness, while uncertain (high-entropy) predictions should indicate potential misclassifications. This differs from Test 3 (Confidence Calibration, see [4.4](/Codiosityy/Forsaken-Apex/4.4-test-3:-confidence-calibration)), which examines maximum probability values; Test 5 uses Shannon entropy to measure the full probability distribution's uncertainty.

The test answers: **Does the model's internal uncertainty (measured by prediction entropy) align with prediction accuracy?**

**Sources:** [Evaluate_model.py L438-L525](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L438-L525)

---

## Information-Theoretic Foundation

### Entropy as Uncertainty Measure

Test 5 employs Shannon entropy to quantify prediction uncertainty:

```
H(p) = -Σ p_i * log(p_i)
```

Where `p_i` represents the predicted probability for class `i`. Entropy characteristics:

| Entropy Value | Interpretation | Example Distribution |
| --- | --- | --- |
| 0.0 | Perfect certainty | [1.0, 0.0, 0.0, ...] |
| ~0.5 | Moderate uncertainty | [0.7, 0.2, 0.1, ...] |
| log(N) | Maximum uncertainty | [1/N, 1/N, ..., 1/N] |

For the 8-class wafer defect problem, maximum entropy is `log(8) ≈ 2.08`, representing uniform probability across all classes.

**Sources:** [Evaluate_model.py L451-L452](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L451-L452)

---

## Implementation Architecture

```

```

**Sources:** [Evaluate_model.py L438-L525](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L438-L525)

---

## Entropy Calculation Process

### Numerical Implementation

The entropy calculation at [Evaluate_model.py L451-L452](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L451-L452)

 follows this procedure:

```

```

**Key Implementation Details:**

| Component | Value/Purpose | Code Reference |
| --- | --- | --- |
| `epsilon` | `1e-10` | Prevents `log(0)` errors |
| Aggregation axis | `axis=1` | Sum across probability distribution (8 classes) |
| Negation | `-np.sum(...)` | Shannon entropy definition requires negative sign |
| Output shape | `(N,)` | One entropy value per prediction |

**Sources:** [Evaluate_model.py L451-L452](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L451-L452)

---

## Uncertainty Discrimination Analysis

### Correctness-Entropy Correlation

The test stratifies predictions by correctness to measure uncertainty discrimination:

```

```

### Threshold-Based Classification

The `ENTROPY_THRESHOLD` (default `0.5` from [Evaluate_model.py L36](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L36-L36)

) partitions predictions:

| Category | Condition | Expected Behavior |
| --- | --- | --- |
| **High Certainty** | `entropy < 0.5` | Majority should be correct predictions |
| **Low Certainty** | `entropy >= 0.5` | Higher proportion of incorrect predictions |

Metrics calculated at [Evaluate_model.py L461-L473](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L461-L473)

:

* **High-certainty accuracy**: Percentage of correct predictions among low-entropy samples
* **Low-certainty support**: Number of predictions flagged as uncertain
* **Certainty rate**: Proportion of predictions below threshold

**Sources:** [Evaluate_model.py L438-L473](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L438-L473)

 [Evaluate_model.py L36](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L36-L36)

---

## Per-Class Entropy Statistics

### Class-Specific Uncertainty Patterns

The test computes mean entropy for each defect class at [Evaluate_model.py L476-L486](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L476-L486)

:

```

```

This reveals which defect types produce more uncertain predictions:

```

```

**Interpretation Guide:**

| Mean Entropy Range | Interpretation | Action |
| --- | --- | --- |
| < 0.3 | Model highly confident for this class | Validate accuracy matches confidence |
| 0.3 - 0.7 | Moderate uncertainty | Expected for similar defect types |
| > 0.7 | High uncertainty | Investigate class confusion patterns |

**Sources:** [Evaluate_model.py L476-L486](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L476-L486)

---

## Visualization and Reporting

### Dual-Panel Output

Test 5 generates `test5_entropy_analysis.png` with two visualizations (code at [Evaluate_model.py L489-L525](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L489-L525)

):

#### Panel 1: Entropy Distribution by Correctness

```

```

The vertical line at `entropy=0.5` marks the threshold separating high-certainty from low-certainty predictions.

#### Panel 2: Per-Class Entropy Bars

Bar chart showing mean entropy for each of the 8 defect classes, with error bars representing standard deviation. Classes sorted by mean entropy (lowest to highest) to highlight which defect types the model finds most/least certain.

**Sources:** [Evaluate_model.py L489-L525](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L489-L525)

---

## Console Output Format

The test prints structured output to terminal at [Evaluate_model.py L454-L487](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L454-L487)

:

```
================================================================================
TEST 5: ENTROPY-BASED UNCERTAINTY QUANTIFICATION
================================================================================

Entropy Statistics:
  Mean entropy (correct predictions):     0.23 ± 0.15
  Mean entropy (incorrect predictions):   0.67 ± 0.32
  Uncertainty Ratio (incorrect/correct):  2.91

Threshold-Based Analysis (threshold = 0.5):
  High-certainty predictions (< 0.5):     1847 samples
  High-certainty accuracy:                93.4%
  Low-certainty predictions (>= 0.5):     203 samples
  
✓ Model demonstrates strong uncertainty discrimination
  (Incorrect predictions have 191% higher entropy)

Per-Class Entropy:
Class                    Mean Entropy       Std Dev      Samples
------------------------------------------------------------------------
block etch                      0.18          0.12          256
bridge                          0.21          0.14          312
...
```

**Key Metrics Interpretation:**

| Metric | Desirable Range | Significance |
| --- | --- | --- |
| Uncertainty Ratio | > 1.5 | Incorrect predictions show clearly elevated entropy |
| High-certainty accuracy | > 90% | Low-entropy predictions are reliable |
| Mean entropy (correct) | < 0.4 | Model confident on correct classifications |

**Sources:** [Evaluate_model.py L454-L487](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L454-L487)

---

## Integration with Evaluation Framework

### Position in Test Suite Execution

```

```

### Return Value Structure

Test 5 returns a dictionary (line 523-525) containing:

```

```

These metrics contribute to the overall evaluation score calculated at [Evaluate_model.py L669-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L669-L701)

**Sources:** [Evaluate_model.py L661-L665](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L661-L665)

 [Evaluate_model.py L523-L525](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L523-L525)

 [Evaluate_model.py L669-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L669-L701)

---

## Theoretical Justification

### Why Entropy Over Maximum Probability?

| Approach | Formula | Sensitivity |
| --- | --- | --- |
| **Max Probability** (Test 3) | `max(p)` | Only captures dominant class |
| **Entropy** (Test 5) | `-Σ p*log(p)` | Captures full distribution shape |

**Example Comparison:**

| Prediction | Max Prob | Entropy | Interpretation |
| --- | --- | --- | --- |
| `[0.95, 0.05, ...]` | 0.95 | 0.20 | High confidence, low uncertainty |
| `[0.50, 0.30, 0.20]` | 0.50 | 1.03 | Low confidence, high uncertainty |
| `[0.90, 0.08, 0.02]` | 0.90 | 0.42 | Moderate confidence, but entropy reveals some doubt |

Entropy detects cases where probability mass is distributed across multiple classes, indicating the model sees multiple plausible explanations—useful for identifying ambiguous defect patterns.

**Sources:** [Evaluate_model.py L451-L452](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L451-L452)

---

## Configuration Parameters

Test 5 uses one primary configuration constant from the `Config` class:

```

```

**Threshold Tuning Guidance:**

* **Lower threshold (0.3)**: Stricter definition of "high certainty", fewer predictions qualify
* **Higher threshold (0.7)**: More lenient, but may include genuinely uncertain predictions
* **Current value (0.5)**: Balanced, roughly corresponding to 60-70% probability for top class

**Sources:** [Evaluate_model.py L36](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L36-L36)

 [Evaluate_model.py L463](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L463-L463)

 [Evaluate_model.py L502](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L502-L502)

---

## Relationship to Other Tests

```

```

**Test Synergies:**

* **Test 1 (Confusion Matrix)**: Entropy analysis can identify which class pairs cause high-uncertainty confusions
* **Test 3 (Confidence)**: Entropy provides complementary view—can catch overconfident but uncertain predictions
* **Test 4 (Robustness)**: Expected behavior is increased entropy under noise perturbation

**Sources:** [Evaluate_model.py L295-L390](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L295-L390)

 (Test 3), [Evaluate_model.py L438-L525](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L438-L525)

 (Test 5)

---

## Output Artifacts Summary

Test 5 produces the following files in `OUTPUT_DIR`:

| Artifact | Path | Content |
| --- | --- | --- |
| **Visualization** | `test5_entropy_analysis.png` | 2-panel figure: entropy distributions + per-class bars |
| **Metrics** | `validation_report.json` | Contains `test5_entropy_analysis` key with metrics dict |
| **Console Log** | Terminal output | Formatted statistical summary with interpretation |

The PNG file is saved at [Evaluate_model.py L523](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L523-L523)

 and referenced in Diagram 4 of the high-level system overview.

**Sources:** [Evaluate_model.py L523](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L523-L523)

 [Evaluate_model.py L669-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L669-L701)