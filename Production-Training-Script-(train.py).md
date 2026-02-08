# Production Training Script (train.py)

> **Relevant source files**
> * [kaggle-notebook.ipynb](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb)
> * [train.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py)

## Purpose and Scope

This document describes the production training script `train.py`, which implements the same architectural approach as the Kaggle notebook but in a standalone, production-ready format. The script orchestrates progressive resizing training using MobileNetV2 with SE attention blocks, FocalLoss, and MixUp augmentation for wafer defect classification.

For the interactive development version and experimentation features, see [Kaggle Notebook Implementation](/Codiosityy/Forsaken-Apex/2.4-kaggle-notebook-implementation). For detailed information on model architecture components, see [Model Architecture](/Codiosityy/Forsaken-Apex/2.1-model-architecture). For the progressive training methodology, see [Progressive Training Strategy](/Codiosityy/Forsaken-Apex/2.2-progressive-training-strategy). For data augmentation details, see [Data Pipeline and Augmentation](/Codiosityy/Forsaken-Apex/2.3-data-pipeline-and-augmentation).

**Sources:** [train.py L1-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L1-L701)

---

## Script Architecture Overview

The production script is organized into functional modules that handle configuration, data processing, model construction, and training orchestration.

```

```

**Sources:** [train.py L1-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L1-L701)

---

## Configuration System

The `Config` class centralizes all hyperparameters, paths, and training settings. It uses hardcoded Kaggle paths as defaults but can be modified for other environments.

### Configuration Parameters

| Parameter | Value | Purpose |
| --- | --- | --- |
| `PROGRESSIVE_SIZES` | `[128, 160, 224]` | Image resolutions for curriculum learning |
| `PROGRESSIVE_EPOCHS` | `[20, 25, 35]` | Training epochs per stage |
| `INITIAL_LR` | `1e-3` | Starting learning rate |
| `FINE_TUNE_LR` | `5e-5` | Fine-tuning learning rate |
| `BACKBONE` | `"MobileNetV2"` | Base architecture |
| `ALPHA` | `0.75` | MobileNetV2 width multiplier |
| `USE_SE_ATTENTION` | `True` | Enable Squeeze-and-Excitation blocks |
| `BATCH_SIZE` | `32` | Batch size (reduced for T4 stability) |
| `USE_CLASS_WEIGHTS` | `True` | Apply inverse frequency weighting |
| `USE_MIXUP` | `True` | Enable MixUp augmentation |
| `MIXUP_ALPHA` | `0.2` | MixUp interpolation parameter |
| `FOCAL_GAMMA` | `1.5` | Focal loss focusing parameter |
| `FOCAL_ALPHA` | `0.25` | Focal loss balancing weight |
| `LABEL_SMOOTHING` | `0.1` | Label smoothing factor |

### Path Configuration

```

```

### Stability Optimizations

The script includes several configuration settings specifically for Kaggle T4 GPU stability:

```

```

**Sources:** [train.py L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L28-L65)

 [train.py L16-L22](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L16-L22)

---

## Validation Set Combination

The `combine_validation_sets()` function merges validation and test sets with stratified sampling to create a unified validation dataset.

```

```

### Implementation Details

| Aspect | Implementation |
| --- | --- |
| **Sampling Strategy** | Stratified with `max_per_class=60` cap |
| **File Naming** | Prefixed with source (`val_` or `test_`) |
| **Class Preservation** | Maintains directory structure for each class |
| **Shuffling** | Random shuffle before capping at max samples |
| **Logging** | Prints per-class counts and total images |

The function creates a combined validation set to maximize validation data while maintaining class balance:

```

```

**Sources:** [train.py L72-L124](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L72-L124)

---

## Custom Neural Network Components

### SEBlock: Squeeze-and-Excitation Attention

The `SEBlock` layer implements channel-wise attention to recalibrate feature maps.

```

```

**Configuration:**

* Default reduction ratio: `16`
* Activation: ReLU → Sigmoid
* Applied after MobileNetV2 backbone features

**Sources:** [train.py L131-L149](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L131-L149)

### FocalLoss: Class-Imbalanced Loss Function

The `FocalLoss` class implements focal loss with label smoothing to handle class imbalance.

**Mathematical Formulation:**

```
FL(p_t) = -α_t * (1 - p_t)^γ * log(p_t)
```

Where:

* `γ = 1.5` (focusing parameter) - down-weights easy examples
* `α = 0.25` (balancing weight) - class weighting factor
* Label smoothing `ε = 0.1` applied before loss calculation

**Implementation Details:**

| Component | Value | Purpose |
| --- | --- | --- |
| `gamma` | `1.5` | Reduces loss contribution from well-classified examples |
| `alpha` | `0.25` | Balances positive/negative examples |
| `label_smoothing` | `0.1` | Prevents overconfident predictions |
| Clipping | `[1e-7, 1-1e-7]` | Numerical stability |

**Sources:** [train.py L293-L321](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L293-L321)

---

## Data Pipeline Architecture

The `DataPipeline` class orchestrates efficient data loading, augmentation, and batching using `tf.data` API optimizations.

```

```

### MixUp Implementation

The `apply_mixup()` method performs vectorized batch-level data augmentation:

```

```

**Key optimization:** Uses `@tf.function` decorator for graph compilation and vectorized operations across entire batch.

### Class Weighting Strategy

When `class_weights` is provided, the pipeline implements weighted resampling:

1. Collects all training data into memory
2. Calculates per-sample weights based on class frequencies
3. Uses `tf.random.categorical()` for weighted sampling
4. Oversamples by 2x to ensure sufficient minority class representation

**Sources:** [train.py L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L156-L286)

 [train.py L194-L210](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L194-L210)

 [train.py L227-L253](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L227-L253)

---

## Model Construction

The `build_model()` function constructs the complete neural network architecture.

```

```

### Architecture Specifications

| Layer Type | Configuration | Purpose |
| --- | --- | --- |
| Input | `(image_size, image_size, 1)` | Single-channel grayscale |
| RGB Conversion | `Concatenate([x, x, x])` | Compatibility with ImageNet weights |
| Backbone | `MobileNetV2(alpha=0.75)` | Efficient feature extraction |
| SE Attention | `channels=base_output_channels, ratio=16` | Channel recalibration |
| Head | `256 → 128 → num_classes` | Classification layers |
| Dropout | `0.3` | Regularization |
| L2 Regularization | `1e-4` | Weight decay on first dense layer |

### Weight Transfer Logic

The function supports optional weight reuse for progressive resizing:

```

```

**Sources:** [train.py L328-L366](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L328-L366)

---

## GPU Warmup Utility

The `warmup_gpu()` function performs a minimal forward pass to initialize CUDA kernels before training begins.

```

```

**Purpose:** Prevents first-batch latency and avoids XLA timeout errors on Kaggle T4 GPUs.

**Sources:** [train.py L373-L377](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L373-L377)

---

## Progressive Training Orchestration

The `ProgressiveTrainer` class implements the core training logic with curriculum learning through progressive resizing.

```

```

### Class Weight Calculation

```

```

This implements balanced class weighting: `weight_i = N / (C × n_i)` where `N` is total samples, `C` is number of classes, and `n_i` is samples in class `i`.

### Stage Training Configuration

Each stage uses different hyperparameters to implement curriculum learning:

| Stage | Resolution | Epochs | Learning Rate | Backbone State |
| --- | --- | --- | --- | --- |
| 1 | 128×128 | 20 | 1e-3 | Frozen |
| 2 | 160×160 | 25 | 5e-4 | Frozen |
| 3 | 224×224 | 35 | 2e-4 | Top layers unfrozen |
| Fine-tune | 224×224 | 20 | 5e-6 | Top 20 layers unfrozen |

### Weight Transfer Logic

Between stages, the trainer attempts to transfer weights from the previous model:

```

```

This enables knowledge transfer across resolutions when architecturally compatible.

### Training Callbacks

Each stage uses three Keras callbacks:

| Callback | Configuration | Purpose |
| --- | --- | --- |
| `ModelCheckpoint` | `monitor='val_accuracy'`, `save_best_only=True` | Saves best model per stage |
| `EarlyStopping` | `patience=10`, `restore_best_weights=True` | Prevents overfitting |
| `ReduceLROnPlateau` | `factor=0.5`, `patience=5`, `min_lr=1e-7` | Adaptive learning rate |

**Sources:** [train.py L384-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L384-L627)

 [train.py L391-L397](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L391-L397)

 [train.py L406-L552](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L406-L552)

 [train.py L554-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L554-L627)

---

## Main Execution Workflow

The `main()` function orchestrates the complete training pipeline.

```

```

### Class Discovery

The script automatically discovers dataset structure:

```

```

### Metrics Persistence

Final metrics are saved to JSON for downstream analysis:

```

```

**Sources:** [train.py L634-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L634-L701)

---

## Comparison with Kaggle Notebook

The production script differs from the notebook implementation in several key aspects:

| Aspect | train.py (Production) | kaggle-notebook.ipynb |
| --- | --- | --- |
| **Format** | Standalone Python script | Interactive Jupyter notebook |
| **Execution** | `python train.py` | Cell-by-cell execution |
| **Code Organization** | Functional modules with clear boundaries | Interleaved with markdown and outputs |
| **Debugging** | Print statements, logging | Interactive inspection, inline plots |
| **Version Control** | Text-diff friendly | JSON format, harder to diff |
| **Automation** | Can be scheduled/orchestrated | Manual execution |
| **Output Capture** | Redirected to files | Displayed inline |
| **Experimentation** | Requires code edits | Live variable inspection |
| **Dependencies** | Explicit imports | Kaggle kernel environment |

### Architectural Equivalence

Both implementations share identical:

* Model architecture (MobileNetV2 + SEBlock)
* Loss function (FocalLoss with γ=1.5)
* Data augmentation (MixUp, geometric transforms)
* Training strategy (progressive resizing)
* Hyperparameters (learning rates, batch size)

### Code Reuse Pattern

The pattern suggests a **notebook-first development** workflow:

1. Prototype and experiment in `kaggle-notebook.ipynb`
2. Extract stable code into `train.py`
3. Version control and deploy `train.py`
4. Return to notebook for new experiments

**Sources:** [train.py L1-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L1-L701)

 [kaggle-notebook.ipynb

1](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L1-LNaN)

---

## Deployment Considerations

### Hardware Requirements

The script is optimized for **Kaggle T4 GPU** with specific configurations:

| Resource | Specification |
| --- | --- |
| GPU | NVIDIA Tesla T4 (16GB VRAM) |
| Batch Size | 32 (reduced from typical 64) |
| Mixed Precision | Not enabled (stability priority) |
| XLA Compilation | Disabled to avoid timeouts |

### Path Configuration

For non-Kaggle environments, update the `Config` class:

```

```

### Output Artifacts

The script produces the following files:

```markdown
prototype_b_optimized/
├── models/
│   ├── stage_128.keras          # Stage 1 best model
│   ├── stage_160.keras          # Stage 2 best model
│   ├── stage_224.keras          # Stage 3 best model
│   ├── checkpoint_128.keras     # Stage 1 final
│   ├── checkpoint_160.keras     # Stage 2 final
│   ├── checkpoint_224.keras     # Stage 3 final
│   ├── final_best.keras         # Fine-tuned best model
│   └── final_model.keras        # Final trained model
└── results/
    └── metrics.json             # Final evaluation metrics
```

### Memory Management

The script implements several memory optimizations:

1. **Stratified sampling** limits combined validation set to `max_per_class=60`
2. **Dataset prefetching** with `tf.data.AUTOTUNE` for pipeline efficiency
3. **Batch size reduction** to 32 for T4 GPU stability
4. **No gradient accumulation** - direct batch processing

### Error Handling

The script includes defensive error handling for weight transfer:

```

```

This ensures training continues even if shape mismatches occur between stages.

**Sources:** [train.py L16-L22](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L16-L22)

 [train.py L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L28-L65)

 [train.py L430-L457](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L430-L457)

 [train.py L687-L698](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L687-L698)

---

## Execution Example

To run the production training script:

```

```

Expected console output structure:

```python
================================================================================
COMBINING VALIDATION DATASETS
================================================================================
  ✓ Contamination: 35 images
  ✓ block etch: 40 images
  ...

================================================================================
STAGE 1: 128×128
================================================================================
✓ Built new model: 1,234,567 parameters
✓ GPU warmup complete
Training with 163 steps per epoch...
Epoch 1/20: loss: 1.234, accuracy: 0.456, val_loss: 1.123, val_accuracy: 0.567
...

================================================================================
STAGE 2: 160×160
================================================================================
✓ Transferred all weights from previous stage
...

================================================================================
FINAL EVALUATION
================================================================================
Final Accuracy: 85.21%
Precision: 84.35%
Recall: 83.91%

✓ Complete! Saved to /kaggle/working/prototype_b_optimized
```

**Sources:** [train.py L634-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L634-L701)