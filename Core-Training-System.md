# Core Training System

> **Relevant source files**
> * [kaggle-notebook.ipynb](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb)
> * [train.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py)

## Purpose and Scope

The Core Training System implements the production-ready approach for training wafer defect classification models using **progressive resizing**, **focal loss**, and **SE attention blocks**. This system represents the current state-of-the-art implementation, as opposed to the experimental approaches documented in [Alternative Training Approaches](/Codiosityy/Forsaken-Apex/5-alternative-training-approaches).

This document provides an overview of the training architecture, key components, and workflow orchestration. For detailed information about specific subsystems, see:

* [Model Architecture](/Codiosityy/Forsaken-Apex/2.1-model-architecture) - MobileNetV2 backbone, SE attention, and classification head
* [Progressive Training Strategy](/Codiosityy/Forsaken-Apex/2.2-progressive-training-strategy) - Curriculum learning through staged resizing
* [Data Pipeline and Augmentation](/Codiosityy/Forsaken-Apex/2.3-data-pipeline-and-augmentation) - DataPipeline class and augmentation techniques
* [Kaggle Notebook Implementation](/Codiosityy/Forsaken-Apex/2.4-kaggle-notebook-implementation) - Interactive development environment
* [Production Training Script](/Codiosityy/Forsaken-Apex/2.5-production-training-script-(train.py)) - Standalone train.py execution

**Sources:** [kaggle-notebook.ipynb L1-L700](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L1-L700)

 [train.py L1-L702](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L1-L702)

---

## System Architecture

The Core Training System follows a modular architecture with five primary components that work together to train robust wafer defect classifiers:

```

```

**Component Locations:**

| Component | Purpose | Implementation |
| --- | --- | --- |
| `Config` | Centralized hyperparameters | [kaggle-notebook.ipynb L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L28-L65) <br>  [train.py L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L28-L65) |
| `SEBlock` | Squeeze-and-Excitation attention | [kaggle-notebook.ipynb L131-L149](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L131-L149) <br>  [train.py L131-L149](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L131-L149) |
| `DataPipeline` | tf.data pipeline with augmentation | [kaggle-notebook.ipynb L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L156-L286) <br>  [train.py L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L156-L286) |
| `FocalLoss` | Class-imbalance-aware loss | [kaggle-notebook.ipynb L293-L321](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L293-L321) <br>  [train.py L293-L321](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L293-L321) |
| `build_model()` | MobileNetV2 + SE + head | [kaggle-notebook.ipynb L328-L366](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L328-L366) <br>  [train.py L328-L366](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L328-L366) |
| `ProgressiveTrainer` | Multi-stage training orchestration | [kaggle-notebook.ipynb L384-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L384-L627) <br>  [train.py L384-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L384-L627) |
| `warmup_gpu()` | GPU initialization | [kaggle-notebook.ipynb L373-L377](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L373-L377) <br>  [train.py L373-L377](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L373-L377) |
| `combine_validation_sets()` | Val+Test combination | [kaggle-notebook.ipynb L72-L124](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L72-L124) <br>  [train.py L72-L124](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L72-L124) |

**Sources:** [kaggle-notebook.ipynb L1-L700](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L1-L700)

 [train.py L1-L702](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L1-L702)

---

## Configuration System

The `Config` class centralizes all hyperparameters, paths, and training settings. It uses class attributes (not instance attributes) to act as a global configuration namespace:

```

```

**Key Configuration Parameters:**

| Parameter | Value | Purpose |
| --- | --- | --- |
| `PROGRESSIVE_SIZES` | `[128, 160, 224]` | Image resolutions for curriculum learning |
| `PROGRESSIVE_EPOCHS` | `[20, 25, 35]` | Epochs per stage (total 80 epochs) |
| `INITIAL_LR` | `1e-3` | Starting learning rate |
| `FINE_TUNE_LR` | `5e-5` | Learning rate for final fine-tuning |
| `BACKBONE` | `"MobileNetV2"` | Base architecture |
| `ALPHA` | `0.75` | MobileNetV2 width multiplier |
| `BATCH_SIZE` | `32` | Training batch size |
| `FOCAL_GAMMA` | `1.5` | Focal loss focusing parameter |
| `MIXUP_ALPHA` | `0.2` | MixUp augmentation strength |
| `USE_CLASS_WEIGHTS` | `True` | Enable inverse frequency weighting |

**Sources:** [kaggle-notebook.ipynb L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L28-L65)

 [train.py L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L28-L65)

---

## Progressive Training Workflow

The `ProgressiveTrainer` class orchestrates the multi-stage training process. Training progresses through three resolution stages with increasing model capacity and decreasing learning rates:

```

```

**Training Stage Configuration:**

| Stage | Resolution | Epochs | Learning Rate | Backbone | Unfrozen Layers |
| --- | --- | --- | --- | --- | --- |
| 1 | 128×128 | 20 | 1e-3 | Frozen | None (feature extraction) |
| 2 | 160×160 | 25 | 5e-4 | Frozen | None (feature extraction) |
| 3 | 224×224 | 35 | 2e-4 | Partially | Top 54 layers (fine-tuning) |
| Final | 224×224 | 20 | 5e-6 | Partially | Top 20 layers (fine-tuning) |

**Sources:** [kaggle-notebook.ipynb L384-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L384-L627)

 [train.py L384-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L384-L627)

---

## Class Weighting Strategy

The `ProgressiveTrainer` automatically calculates inverse frequency class weights to address dataset imbalance:

**Weight Calculation:**

```

```

**Implementation:** [kaggle-notebook.ipynb L391-L397](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L391-L397)

 [train.py L391-L397](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L391-L397)

This ensures that minority classes receive higher loss contribution during training. The weights are applied through weighted sampling in `DataPipeline.create_dataset()` when `Config.USE_CLASS_WEIGHTS=True` [kaggle-notebook.ipynb L227-L253](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L227-L253)

**Sources:** [kaggle-notebook.ipynb L384-L397](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L384-L397)

 [train.py L384-L397](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L384-L397)

---

## Model Building Process

The `build_model()` function constructs the complete architecture by assembling MobileNetV2 backbone, SE attention, and classification head:

```

```

**Architecture Specifications:**

| Component | Configuration | Location |
| --- | --- | --- |
| Input | (H, H, 1) grayscale | [kaggle-notebook.ipynb L331](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L331-L331) <br>  [train.py L331](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L331-L331) |
| Channel replication | Concatenate 3× | [kaggle-notebook.ipynb L334](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L334-L334) <br>  [train.py L334](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L334-L334) |
| Backbone | MobileNetV2(α=0.75) | [kaggle-notebook.ipynb L337-L342](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L337-L342) <br>  [train.py L337-L342](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L337-L342) |
| SE Attention | SEBlock(ratio=16) | [kaggle-notebook.ipynb L352-L353](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L352-L353) <br>  [train.py L352-L353](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L352-L353) |
| Head | GAP → FC(256) → FC(128) → FC(classes) | [kaggle-notebook.ipynb L356-L362](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L356-L362) <br>  [train.py L356-L362](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L356-L362) |
| Regularization | Dropout(0.3), L2(1e-4) | [kaggle-notebook.ipynb L357-L360](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L357-L360) <br>  [train.py L357-L360](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L357-L360) |

**Sources:** [kaggle-notebook.ipynb L328-L366](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L328-L366)

 [train.py L328-L366](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L328-L366)

---

## Data Pipeline Architecture

The `DataPipeline` class implements efficient data loading using `tf.keras.utils.image_dataset_from_directory` with custom augmentation and preprocessing:

```

```

**Pipeline Stages:**

| Stage | Operation | Training Only | Location |
| --- | --- | --- | --- |
| Loading | `image_dataset_from_directory()` | No | [kaggle-notebook.ipynb L216-L224](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L216-L224) |
| Weighted Sampling | Inverse frequency sampling | Yes | [kaggle-notebook.ipynb L227-L253](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L227-L253) |
| Normalization | Rescale to [-1, 1] | No | [kaggle-notebook.ipynb L256-L258](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L256-L258) |
| Horizontal Flip | 50% probability | Yes | [kaggle-notebook.ipynb L262-L265](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L262-L265) |
| Rotation | Random 0°/90°/180°/270° | Yes | [kaggle-notebook.ipynb L268-L272](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L268-L272) |
| MixUp | Linear interpolation (α=0.2) | Yes | [kaggle-notebook.ipynb L275-L279](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L275-L279) |
| Shuffling | Buffer size 1000 | Yes | [kaggle-notebook.ipynb L281](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L281-L281) |
| Repeat | Infinite loop | Yes | [kaggle-notebook.ipynb L282](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L282-L282) |
| Prefetch | Asynchronous loading | No | [kaggle-notebook.ipynb L284](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L284-L284) |

**Sources:** [kaggle-notebook.ipynb L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L156-L286)

 [train.py L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L156-L286)

---

## Loss Function and Metrics

The system uses `FocalLoss` with label smoothing to handle class imbalance and prevent overconfidence:

**FocalLoss Formula:**

```python
FL(p_t) = -α * (1 - p_t)^γ * log(p_t)

where:
  p_t = model's predicted probability for true class
  γ = 1.5 (focusing parameter)
  α = 0.25 (class balance weight)
  label_smoothing = 0.1
```

**Implementation Details:**

| Aspect | Value | Purpose |
| --- | --- | --- |
| Gamma (γ) | 1.5 | Down-weight easy examples |
| Alpha (α) | 0.25 | Class balance factor |
| Label Smoothing | 0.1 | Prevent overconfidence |
| Clipping | [1e-7, 1-1e-7] | Numerical stability |

**Training Metrics:**

The model is compiled with three metrics [kaggle-notebook.ipynb L499-L507](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L499-L507)

:

* `accuracy`: Categorical accuracy
* `keras.metrics.Precision(name='prec')`: Per-class precision
* `keras.metrics.Recall(name='rec')`: Per-class recall

**Sources:** [kaggle-notebook.ipynb L293-L321](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L293-L321)

 [train.py L293-L321](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L293-L321)

---

## Callbacks and Checkpointing

The training loop uses three Keras callbacks for adaptive learning and model persistence:

**Callback Configuration:**

| Callback | Monitor | Parameters | Purpose |
| --- | --- | --- | --- |
| `ModelCheckpoint` | `val_accuracy` | `save_best_only=True` | Save best model per stage |
| `EarlyStopping` | `val_accuracy` | `patience=10, restore_best_weights=True` | Prevent overfitting |
| `ReduceLROnPlateau` | `val_loss` | `factor=0.5, patience=5, min_lr=1e-7` | Adaptive learning rate |

**Implementation:** [kaggle-notebook.ipynb L510-L530](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L510-L530)

 [train.py L510-L530](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L510-L530)

**Saved Model Artifacts:**

| File | Stage | Description |
| --- | --- | --- |
| `stage_128.keras` | 1 | After 128×128 training |
| `stage_160.keras` | 2 | After 160×160 training |
| `stage_224.keras` | 3 | After 224×224 training |
| `checkpoint_128.keras` | 1 | Checkpoint copy |
| `checkpoint_160.keras` | 2 | Checkpoint copy |
| `checkpoint_224.keras` | 3 | Checkpoint copy |
| `final_best.keras` | Final | After fine-tuning |
| `final_model.keras` | Final | Production model |

**Sources:** [kaggle-notebook.ipynb L510-L569](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L510-L569)

 [train.py L510-L569](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L510-L569)

---

## Implementation Variants

The Core Training System exists in two forms: an interactive Jupyter notebook for development and a standalone Python script for production execution.

**Comparison:**

| Aspect | kaggle-notebook.ipynb | train.py |
| --- | --- | --- |
| **Purpose** | Development, experimentation, visualization | Production training, automation |
| **Environment** | Kaggle Notebooks (interactive) | Any Python 3.x environment |
| **Execution** | Cell-by-cell | Single `python train.py` command |
| **GPU Detection** | Automatic (Kaggle T4) | Manual TF GPU setup |
| **Outputs** | Inline plots, printed metrics | File-based logs, saved models |
| **Debugging** | Interactive inspection | Print statements, logs |
| **Code Structure** | Identical core logic | Identical core logic |
| **Dependencies** | Pre-installed in Kaggle | Requires manual installation |

**Code Duplication:**

Both implementations contain **identical** implementations of:

* `Config` class [kaggle-notebook.ipynb L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L28-L65)  [train.py L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L28-L65)
* `SEBlock` class [kaggle-notebook.ipynb L131-L149](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L131-L149)  [train.py L131-L149](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L131-L149)
* `DataPipeline` class [kaggle-notebook.ipynb L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L156-L286)  [train.py L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L156-L286)
* `FocalLoss` class [kaggle-notebook.ipynb L293-L321](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L293-L321)  [train.py L293-L321](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L293-L321)
* `build_model()` function [kaggle-notebook.ipynb L328-L366](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L328-L366)  [train.py L328-L366](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L328-L366)
* `ProgressiveTrainer` class [kaggle-notebook.ipynb L384-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L384-L627)  [train.py L384-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L384-L627)

This duplication suggests a notebook-first development workflow where prototyping occurs in Jupyter, then code is copied to the production script.

**Sources:** [kaggle-notebook.ipynb L1-L700](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L1-L700)

 [train.py L1-L702](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L1-L702)

---

## Execution Entry Points

Both implementations follow the same main execution flow:

**Main Execution Sequence:**

1. **Setup** [kaggle-notebook.ipynb L636-L639](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L636-L639)  [train.py L636-L639](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L636-L639) * Combine validation and test sets * Create output directories
2. **Initialization** [kaggle-notebook.ipynb L648-L664](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L648-L664)  [train.py L648-L664](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L648-L664) * Load class names from dataset * Count samples per class * Calculate class weights
3. **Training** [kaggle-notebook.ipynb L667-L668](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L667-L668)  [train.py L667-L668](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L667-L668) * Instantiate `ProgressiveTrainer` * Execute `train_progressive()` for all stages
4. **Evaluation** [kaggle-notebook.ipynb L671-L685](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L671-L685)  [train.py L671-L685](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L671-L685) * Evaluate on combined validation set * Print final metrics (accuracy, precision, recall)
5. **Persistence** [kaggle-notebook.ipynb L687-L696](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L687-L696)  [train.py L687-L696](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L687-L696) * Save `final_model.keras` * Write `metrics.json` with results

**Entry Point Code Pattern:**

```

```

**Location:** [kaggle-notebook.ipynb L700](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L700-L700)

 [train.py L700-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L700-L701)

**Sources:** [kaggle-notebook.ipynb L634-L700](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L634-L700)

 [train.py L634-L702](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L634-L702)

---

## GPU Optimization

The system includes several optimizations for Kaggle T4 GPU stability:

**GPU Configuration:**

| Setting | Value | Purpose | Location |
| --- | --- | --- | --- |
| `TF_CPP_MIN_LOG_LEVEL` | `'3'` | Suppress TensorFlow warnings | [kaggle-notebook.ipynb L17](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L17-L17) |
| `TF_XLA_FLAGS` | `'--tf_xla_enable_xla_devices=false'` | Disable XLA to avoid timeouts | [kaggle-notebook.ipynb L18](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L18-L18) |
| `tf.config.optimizer.set_jit(False)` | N/A | Disable JIT compilation | [kaggle-notebook.ipynb L22](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L22-L22) |

**GPU Warmup:**

The `warmup_gpu()` function performs a dummy forward pass to initialize CUDA kernels before training [kaggle-notebook.ipynb L373-L377](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L373-L377)

:

```

```

This prevents timeout errors during the first training batch.

**Sources:** [kaggle-notebook.ipynb L16-L22](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L16-L22)

 [kaggle-notebook.ipynb L373-L377](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L373-L377)

 [train.py L16-L22](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L16-L22)

 [train.py L373-L377](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L373-L377)

---

## Weight Transfer Between Stages

The progressive training strategy transfers learned weights from smaller to larger resolutions to accelerate convergence:

**Transfer Logic:**

```

```

**Implementation:** [kaggle-notebook.ipynb L430-L457](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L430-L457)

 [train.py L430-L457](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L430-L457)

Weight transfer succeeds when:

1. Previous model exists (`prev_model is not None`)
2. Layer count matches between models
3. All weight tensor shapes are identical

If transfer fails, the model initializes with ImageNet weights.

**Sources:** [kaggle-notebook.ipynb L406-L460](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L406-L460)

 [train.py L406-L460](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L406-L460)

---

## Output Artifacts

The training system produces multiple output files for model deployment and analysis:

**Directory Structure:**

```markdown
{OUTPUT_DIR}/
├── models/
│   ├── stage_128.keras           # Stage 1 best model
│   ├── stage_160.keras           # Stage 2 best model
│   ├── stage_224.keras           # Stage 3 best model
│   ├── checkpoint_128.keras      # Stage 1 checkpoint
│   ├── checkpoint_160.keras      # Stage 2 checkpoint
│   ├── checkpoint_224.keras      # Stage 3 checkpoint
│   ├── final_best.keras          # Fine-tuning best model
│   └── final_model.keras         # Final production model
└── results/
    └── metrics.json              # Final evaluation metrics
```

**metrics.json Schema:**

```

```

**Sources:** [kaggle-notebook.ipynb L34-L35](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L34-L35)

 [kaggle-notebook.ipynb L688-L696](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L688-L696)

 [train.py L34-L35](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L34-L35)

 [train.py L688-L696](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L688-L696)