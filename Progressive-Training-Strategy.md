# Progressive Training Strategy

> **Relevant source files**
> * [kaggle-notebook.ipynb](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb)
> * [train.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py)

## Purpose and Scope

This document describes the progressive resizing curriculum learning approach implemented in the core training system. Progressive training is a staged training strategy where the model is trained sequentially at increasing image resolutions (128×128 → 160×160 → 224×224), with controlled learning rate decay and selective layer unfreezing at later stages. This technique enables faster convergence, better generalization, and more stable training compared to training directly at full resolution.

For details on the overall model architecture including MobileNetV2 backbone and SE attention, see [Model Architecture](/Codiosityy/Forsaken-Apex/2.1-model-architecture). For data augmentation and pipeline implementation, see [Data Pipeline and Augmentation](/Codiosityy/Forsaken-Apex/2.3-data-pipeline-and-augmentation).

---

## Progressive Resizing Overview

Progressive resizing is a curriculum learning technique where the model starts training on low-resolution images and gradually increases resolution. This approach provides several benefits:

1. **Faster initial convergence**: Low-resolution images require less computation, enabling faster epoch times during early training
2. **Regularization effect**: Starting with coarse features prevents overfitting to high-frequency noise
3. **Transfer learning**: Features learned at lower resolutions transfer to higher resolutions, providing warm-start initialization
4. **Memory efficiency**: Smaller images allow larger batch sizes or reduced memory pressure

The Forsaken-Apex implementation uses three resolution stages followed by a final fine-tuning phase, as specified in [train.py L39-L41](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L39-L41)

 and [kaggle-notebook.ipynb L40-L41](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L40-L41)

:

```

```

**Sources:** [train.py L28-L66](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L28-L66)

 [kaggle-notebook.ipynb L28-L66](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L28-L66)

---

## Three-Stage Training Pipeline

The `ProgressiveTrainer` class orchestrates the multi-stage training process through its `train_progressive()` method. The pipeline progresses through three resolution stages, transferring weights between stages, with each stage training a new model at increased resolution.

```

```

**Sources:** [train.py L554-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L554-L627)

 [kaggle-notebook.ipynb L554-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L554-L627)

---

## Stage Configuration Matrix

Each training stage has distinct hyperparameters optimized for its resolution and position in the curriculum. The following table summarizes the configuration for each stage:

| Stage | Resolution | Epochs | Learning Rate | Backbone Status | Batch Size | Purpose |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | 128×128 | 20 | 1e-3 (`INITIAL_LR`) | Fully frozen | 32 | Fast initial feature learning on coarse patterns |
| **2** | 160×160 | 25 | 5e-4 (`INITIAL_LR / 2`) | Fully frozen | 32 | Refinement with moderate resolution |
| **3** | 224×224 | 35 | 2e-4 (`INITIAL_LR / 5`) | Top layers unfrozen (>100) | 32 | High-resolution feature extraction |
| **Fine-tune** | 224×224 | 20 | 5e-6 (`FINE_TUNE_LR / 10`) | Top 20 layers unfrozen | 16 | Final calibration with minimal updates |

The learning rate schedule implements a conservative decay strategy to prevent instability as training progresses. The stage-specific learning rates are computed in [train.py L416-L427](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L416-L427)

:

```

```

**Sources:** [train.py L39-L45](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L39-L45)

 [train.py L416-L427](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L416-L427)

 [train.py L589](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L589-L589)

---

## Weight Transfer Mechanism

Between stages, the trainer attempts to transfer learned weights from the previous model to the new model. This warm-start initialization accelerates convergence and preserves learned features. The transfer logic is implemented in [train.py L430-L457](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L430-L457)

:

```

```

The weight transfer attempts to reuse the entire model's weights when possible. However, if weight counts or shapes differ between stages (which typically happens due to different input resolutions affecting the backbone's feature map dimensions), the system falls back to fresh initialization with ImageNet pretrained weights.

**Key implementation details:**

1. **Weight extraction**: `prev_weights = prev_model.get_weights()` extracts all layer weights as NumPy arrays
2. **Shape validation**: The system checks both weight count and individual tensor shapes before transfer
3. **Fallback strategy**: On mismatch, the new model uses ImageNet initialization rather than risking shape incompatibility errors
4. **Logging**: Explicit console output indicates whether transfer succeeded or failed

**Sources:** [train.py L430-L460](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L430-L460)

 [kaggle-notebook.ipynb L430-L460](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L430-L460)

---

## Layer Unfreezing Strategy

The backbone (MobileNetV2) remains frozen during the first two stages to prevent catastrophic forgetting of ImageNet features. In Stage 3 (224×224), the top layers are selectively unfrozen to allow fine-tuning for defect-specific features.

### Stage 1 and 2: Fully Frozen Backbone

During the first two stages, the entire MobileNetV2 backbone is frozen via [train.py L347](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L347-L347)

:

```

```

This ensures that only the custom classification head (SEBlock + Dense layers) is trained, preserving the general-purpose feature extraction capabilities learned from ImageNet.

### Stage 3: Selective Unfreezing

At the final 224×224 resolution stage, the system unfreezes the top layers while keeping early layers frozen. The unfreezing logic in [train.py L463-L473](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L463-L473)

 targets layers beyond index 100:

```

```

**MobileNetV2 α=0.75 layer structure:**

* Total layers: ~154 layers
* Frozen layers: First 100 (early feature extraction blocks)
* Trainable layers: Last 54 (high-level semantic features)

This selective unfreezing allows the model to adapt high-level features to wafer defect patterns while preserving low-level edge and texture detectors.

**Sources:** [train.py L347](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L347-L347)

 [train.py L463-L473](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L463-L473)

 [kaggle-notebook.ipynb L463-L473](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L463-L473)

---

## Final Fine-Tuning Phase

After completing the three progressive stages, an additional fine-tuning phase performs minimal updates to the top 20 layers of the backbone. This phase uses an extremely low learning rate to calibrate predictions without disrupting learned features.

```

```

**Configuration details** from [train.py L583-L623](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L583-L623)

:

| Parameter | Value | Rationale |
| --- | --- | --- |
| Unfrozen layers | Top 20 (out of ~154) | Minimal updates to highest-level features only |
| Learning rate | 5e-6 (`FINE_TUNE_LR / 10`) | Extremely conservative to avoid disruption |
| Batch size | 16 (vs 32 in stages) | Reduced for more frequent updates with low LR |
| Steps per epoch | 100 | Fixed step count for consistent training duration |
| Epochs | 20 | With early stopping (patience=10) |

The fine-tuning phase targets layers identified by iterating over the model and finding the backbone:

```

```

**Sources:** [train.py L571-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L571-L627)

 [kaggle-notebook.ipynb L571-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L571-L627)

---

## Training Callbacks and Optimization

Each stage employs three Keras callbacks to optimize training efficiency and prevent overfitting:

### Callback Configuration Table

| Callback | Monitor | Parameters | Purpose |
| --- | --- | --- | --- |
| **ModelCheckpoint** | `val_accuracy` | `save_best_only=True` | Saves only the best-performing model per stage to `stage_{size}.keras` |
| **EarlyStopping** | `val_accuracy` | `patience=10`, `restore_best_weights=True` | Halts training after 10 epochs without improvement, reverts to best weights |
| **ReduceLROnPlateau** | `val_loss` | `factor=0.5`, `patience=5`, `min_lr=1e-7` | Reduces learning rate by 50% after 5 epochs of stagnant validation loss |

These callbacks are configured in [train.py L509-L530](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L509-L530)

:

```

```

### GPU Warmup

Before each stage begins training, the system performs GPU warmup to initialize CUDA kernels and avoid compilation overhead during the first training batch. The `warmup_gpu()` function ([train.py L373-L377](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L373-L377)

) runs a dummy forward pass:

```

```

This is called in [train.py L476](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L476-L476)

 before creating datasets for each stage.

### Steps Per Epoch Calculation

The number of training steps per epoch accounts for class-weight-based oversampling applied by the `DataPipeline`. Since minority classes are oversampled (approximately 2× the original dataset size), steps per epoch is calculated as:

```

```

This ensures each epoch sees a representative sample of the oversampled training distribution.

**Sources:** [train.py L373-L377](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L373-L377)

 [train.py L476](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L476-L476)

 [train.py L493-L494](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L493-L494)

 [train.py L509-L530](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L509-L530)

---

## Training Execution Flow

The complete progressive training workflow is orchestrated by the `ProgressiveTrainer.train_progressive()` method, which iterates through stages and manages weight transfer:

```

```

**Key method invocations:**

1. **Main entry**: `trainer.train_progressive(train_dir, val_dir)` ([train.py L668](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L668-L668) )
2. **Stage iteration**: Loop over `zip(PROGRESSIVE_SIZES, PROGRESSIVE_EPOCHS)` ([train.py L559-L561](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L559-L561) )
3. **Stage execution**: `self.train_stage(train_dir, val_dir, size, epochs, batch_size, stage, model)` ([train.py L563-L565](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L563-L565) )
4. **Weight persistence**: `model.save(f"{MODEL_DIR}/checkpoint_{size}.keras")` ([train.py L569](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L569-L569) )
5. **Fine-tuning**: Conditional block starting at [train.py L583](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L583-L583)

**Sources:** [train.py L384-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L384-L627)

 [train.py L554-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L554-L627)

 [kaggle-notebook.ipynb L384-L627](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L384-L627)