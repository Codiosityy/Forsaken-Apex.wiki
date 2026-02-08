# Test 4: Perturbation Robustness

> **Relevant source files**
> * [Evaluate_model.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py)
> * [Evaluation_Results/test4_perturbation_stability.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test4_perturbation_stability.png)

## Purpose and Scope

Test 4 validates model stability under realistic input variations by measuring accuracy retention when test images are perturbed with additive Gaussian noise. This test ensures the model's learned features are robust to sensor noise, image compression artifacts, and other real-world degradations that may occur in production wafer inspection systems.

For overall evaluation framework architecture, see [Evaluation Script Architecture](/Codiosityy/Forsaken-Apex/4.1-evaluation-script-architecture). For other robustness-related validation, see [Test 5: Entropy Analysis](/Codiosityy/Forsaken-Apex/4.6-test-5:-entropy-analysis) which measures uncertainty quantification for difficult predictions.

---

## Test Methodology

The perturbation robustness test applies controlled noise to test set images and measures the degradation in classification accuracy. Unlike adversarial robustness testing, this test focuses on realistic, naturally-occurring perturbations that would be encountered in manufacturing environments.

### Noise Perturbation Process

```

```

**Sources:** [Evaluate_model.py L396-L484](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L396-L484)

### Noise Level Configuration

The test evaluates robustness at multiple perturbation intensities defined in the configuration:

| Noise Level (σ) | Semantic Meaning | Purpose |
| --- | --- | --- |
| 0.0 | Baseline (no noise) | Reference accuracy |
| 0.01 | Low perturbation | Sensor noise, minor compression |
| 0.05 | Moderate perturbation | Significant degradation scenarios |

**Sources:** [Evaluate_model.py L32-L34](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L32-L34)

---

## Implementation Architecture

### Function Signature and Flow

```

```

The test function defined at [Evaluate_model.py L396-L484](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L396-L484)

 orchestrates the entire perturbation testing workflow.

**Sources:** [Evaluate_model.py L396-L400](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L396-L400)

### Baseline Accuracy Calculation

Before applying perturbations, the test establishes baseline performance on clean images:

```

```

This baseline is computed at [Evaluate_model.py L406-L421](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L406-L421)

 and serves as the reference for calculating accuracy retention percentages.

**Sources:** [Evaluate_model.py L406-L421](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L406-L421)

---

## Perturbation Generation

### Additive Gaussian Noise

For each configured noise level σ, the test generates perturbations using TensorFlow's random number generation:

```

```

The clipping operation at [Evaluate_model.py L435](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L435-L435)

 ensures perturbed images remain within the normalized range expected by the model ([-1, 1] after Rescaling normalization).

**Sources:** [Evaluate_model.py L433-L435](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L433-L435)

### Evaluation Loop Structure

```

```

**Sources:** [Evaluate_model.py L426-L453](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L426-L453)

---

## Metrics and Analysis

### Accuracy Retention Calculation

The primary metric is **accuracy retention**, which quantifies how much performance is preserved under perturbation:

```
retention = (noisy_accuracy / clean_accuracy) × 100%
```

This is a more interpretable metric than absolute accuracy drop, as it accounts for the baseline performance level. Implementation at [Evaluate_model.py L444](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L444-L444)

**Sources:** [Evaluate_model.py L444](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L444-L444)

### Results Data Structure

Each noise level produces a dictionary entry with three fields:

```

```

The `noise_results` list returned at [Evaluate_model.py L484](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L484-L484)

 contains all perturbation test outcomes.

**Sources:** [Evaluate_model.py L446-L450](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L446-L450)

### Console Output Format

The test prints structured results showing stability characteristics:

| Output Component | Purpose | Line Reference |
| --- | --- | --- |
| Baseline Accuracy | Clean test set performance | [Evaluate_model.py L421](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L421-L421) |
| Per-level accuracy | Accuracy at each σ value | [Evaluate_model.py L452](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L452-L452) |
| Retention percentage | Performance preservation | [Evaluate_model.py L452](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L452-L452) |
| Stability summary | Low-perturbation retention | [Evaluate_model.py L455-L460](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L455-L460) |

**Sources:** [Evaluate_model.py L421](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L421-L421)

 [Evaluate_model.py L452](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L452-L452)

 [Evaluate_model.py L455-L460](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L455-L460)

---

## Visualization Output

### Test 4 Plot: Perturbation Stability Curve

The test generates a line plot saved as `test4_perturbation_stability.png` showing accuracy retention across noise levels:

```

```

The visualization code at [Evaluate_model.py L463-L482](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L463-L482)

 emphasizes the stability region (>90% retention) and uses reference lines to contextualize performance degradation.

**Sources:** [Evaluate_model.py L463-L482](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L463-L482)

### Plot Components

| Visual Element | Implementation | Purpose |
| --- | --- | --- |
| Green line plot | `ax.plot(noise_levels, retentions, 'go-')` | Primary retention curve |
| 95% threshold line | `ax.axhline(y=95, color='green', linestyle='--')` | Excellent retention benchmark |
| 90% threshold line | `ax.axhline(y=90, color='orange', linestyle='--')` | Good retention benchmark |
| Shaded region | `ax.fill_between(noise_levels, 90, 100)` | Acceptable performance zone |
| Y-axis limits | `ax.set_ylim(85, 102)` | Focus on high-retention region |

**Sources:** [Evaluate_model.py L468-L478](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L468-L478)

---

## Integration with Evaluation Framework

### Data Flow Context

```

```

Test 4 is invoked after Tests 1-3 have completed their analysis on clean test data. The function receives:

* The loaded `model` object with custom `SEBlock` and `FocalLoss` layers
* The `test_ds` dataset already normalized and batched
* `class_names` extracted from the dataset
* `output_dir` for saving visualizations

**Sources:** [Evaluate_model.py L396-L400](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L396-L400)

### Custom Object Requirements

The model loading at the beginning of evaluation requires custom object registration for perturbation testing to work:

```

```

The `SEBlock` class at [Evaluate_model.py L43-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L43-L61)

 and `FocalLoss` class at [Evaluate_model.py L64-L77](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L64-L77)

 must be available for model deserialization before perturbation testing can proceed.

**Sources:** [Evaluate_model.py L43-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L43-L61)

 [Evaluate_model.py L64-L77](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L64-L77)

---

## Configuration Parameters

### Test-Specific Settings

The `Config` class at [Evaluate_model.py L21-L36](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L21-L36)

 defines Test 4 parameters:

| Parameter | Value | Purpose |
| --- | --- | --- |
| `NOISE_LEVELS` | `[0.0, 0.01, 0.05]` | Gaussian noise standard deviations |
| `IMAGE_SIZE` | `224` | Input dimensions (inherited from training) |
| `BATCH_SIZE` | `32` | Batch size for perturbation testing |

The noise levels are intentionally conservative (σ ≤ 0.05) to focus on realistic perturbations rather than extreme adversarial scenarios.

**Sources:** [Evaluate_model.py L21-L36](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L21-L36)

### Relationship to Training Configuration

Perturbation testing parameters must align with training-time specifications:

```

```

Mismatched configurations would invalidate perturbation test results by introducing distribution shift.

**Sources:** [Evaluate_model.py L28-L29](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L28-L29)

 [Evaluate_model.py L99-L100](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L99-L100)

---

## Interpretation Guidelines

### Retention Thresholds

The test output includes interpretive thresholds for retention metrics:

| Retention Level | Threshold | Interpretation |
| --- | --- | --- |
| Excellent | > 95% | Minimal sensitivity to realistic noise |
| Good | > 90% | Acceptable degradation under perturbation |
| Concerning | < 90% | Potential production reliability issues |

These thresholds are applied in the stability summary at [Evaluate_model.py L459-L460](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L459-L460)

**Sources:** [Evaluate_model.py L459-L460](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L459-L460)

### Low-Perturbation Emphasis

The test specifically highlights retention at σ=0.01 (the first non-zero noise level) as the most relevant metric:

```

```

This reflects the practical reality that most production variations correspond to low-magnitude perturbations.

**Sources:** [Evaluate_model.py L455-L456](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L455-L456)

### Comparison with Other Tests

Test 4 complements other validation dimensions:

| Test | Focus | Perturbation Relevance |
| --- | --- | --- |
| Test 1 (Confusion) | Class discrimination | Baseline feature quality |
| Test 2 (Generalization) | Train/test consistency | Dataset-level stability |
| Test 3 (Confidence) | Uncertainty quantification | Prediction-level reliability |
| **Test 4 (Perturbation)** | **Input stability** | **Noise-level robustness** |
| Test 5 (Entropy) | Information content | Uncertainty characterization |

Test 4 uniquely validates that learned features are not overly sensitive to pixel-level variations.

**Sources:** [Evaluate_model.py L396-L484](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L396-L484)

---

## Expected Output Artifacts

### File System Output

When Test 4 completes, it produces one visualization file:

```
{OUTPUT_DIR}/
└── test4_perturbation_stability.png
```

The output directory is configured at [Evaluate_model.py L26](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L26-L26)

 and typically points to `/kaggle/working/evaluation_results/`.

**Sources:** [Evaluate_model.py L26](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L26-L26)

 [Evaluate_model.py L481](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L481-L481)

### Returned Data Structure

The function returns a list of dictionaries for programmatic access:

```

```

This data is incorporated into the final validation report by the calling code in `main()`.

**Sources:** [Evaluate_model.py L446-L450](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L446-L450)

 [Evaluate_model.py L484](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L484-L484)

---

## Sources Summary

Primary implementation: [Evaluate_model.py L396-L484](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L396-L484)

  

Configuration: [Evaluate_model.py L21-L36](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L21-L36)

  

Custom objects: [Evaluate_model.py L43-L77](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluate_model.py#L43-L77)

  

Visualization output: [Evaluation_Results/test4_perturbation_stability.png](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Evaluation_Results/test4_perturbation_stability.png)