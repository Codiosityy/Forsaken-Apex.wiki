# Data Pipeline and Augmentation

> **Relevant source files**
> * [kaggle-notebook.ipynb](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb)
> * [train.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py)

## Purpose and Scope

This document details the `DataPipeline` class and associated augmentation strategies used in the core training system. The pipeline transforms preprocessed grayscale wafer images into optimized `tf.data.Dataset` objects with configurable augmentation, class weighting, and performance optimizations. This covers training-time transformations only; for permanent preprocessing steps (grayscale conversion, dataset splitting), see [Dataset Organization](/Codiosityy/Forsaken-Apex/3.1-dataset-organization-(seggregate_dataset.py)) and [Grayscale Conversion](/Codiosityy/Forsaken-Apex/3.2-grayscale-conversion).

**Sources:** [kaggle-notebook.ipynb L1-L701](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L1-L701)

 [train.py L1-L702](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L1-L702)

---

## DataPipeline Class Architecture

The `DataPipeline` class ([kaggle-notebook.ipynb L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L156-L286)

 [train.py L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L156-L286)

) encapsulates all dataset creation logic, providing a unified interface for both training and validation data loading.

```

```

**Key Design Principles:**

* **Stateless operations**: All methods are pure functions operating on TensorFlow tensors
* **Lazy evaluation**: Transformations are graph-compiled with `@tf.function` where applicable
* **Conditional augmentation**: Training and validation pipelines use the same class with `is_training` flag

**Sources:** [kaggle-notebook.ipynb L156-L159](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L156-L159)

 [train.py L156-L159](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L156-L159)

---

## Image Loading and Normalization

### Loading Pipeline

The `create_dataset` method ([kaggle-notebook.ipynb L212-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L212-L286)

 [train.py L212-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L212-L286)

) uses `tf.keras.utils.image_dataset_from_directory` for efficient batch loading:

```

```

**Parameters:**

| Parameter | Value | Purpose |
| --- | --- | --- |
| `image_size` | (128, 128), (160, 160), or (224, 224) | Progressive resizing stages |
| `batch_size` | 32 (default) | Memory-stable batch size for T4 GPU |
| `label_mode` | `'categorical'` | One-hot encoded labels for 8 classes |
| `color_mode` | `'grayscale'` | Single-channel input (already preprocessed) |
| `shuffle` | `is_training` | Shuffle only during training |
| `seed` | 42 | Reproducible shuffling |

**Sources:** [kaggle-notebook.ipynb L216-L224](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L216-L224)

 [train.py L216-L224](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L216-L224)

### Normalization Strategy

Images are normalized to the `[-1, 1]` range to match MobileNetV2's expected input distribution:

```

```

**Normalization Steps:**

1. Input: uint8 images from `image_dataset_from_directory` (range 0-255)
2. Scale: Divide by 127.5 → range [0, 2]
3. Offset: Subtract 1 → range [-1, 1]

This differs from the deprecated `load_and_preprocess` method ([kaggle-notebook.ipynb L161-L177](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L161-L177)

 [train.py L161-L177](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L161-L177)

), which manually normalized with `(image / 255.0 - 0.5) / 0.5`. The current approach leverages built-in Keras preprocessing for better performance.

**Sources:** [kaggle-notebook.ipynb L255-L258](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L255-L258)

 [train.py L255-L258](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L255-L258)

---

## Augmentation Strategies

### Training Augmentations

When `is_training=True`, the pipeline applies three geometric augmentations sequentially:

```

```

#### 1. Random Horizontal Flip

```

```

* **Rationale**: Wafer defects exhibit horizontal symmetry
* **Probability**: 50% (TensorFlow default)

**Sources:** [kaggle-notebook.ipynb L262-L265](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L262-L265)

 [train.py L262-L265](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L262-L265)

#### 2. Random 90° Rotation

```

```

* **Rotation angles**: 0°, 90°, 180°, 270° (equal probability)
* **Rationale**: Wafer orientation is arbitrary during fabrication

**Sources:** [kaggle-notebook.ipynb L267-L272](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L267-L272)

 [train.py L267-L272](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L267-L272)

#### 3. MixUp Augmentation

MixUp ([kaggle-notebook.ipynb L194-L210](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L194-L210)

 [train.py L194-L210](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L194-L210)

) is applied at the batch level with `α=0.2`:

```

```

**MixUp Formula:**

* Mixed image: `x̃ = λ·xᵢ + (1-λ)·xⱼ`
* Mixed label: `ỹ = λ·yᵢ + (1-λ)·yⱼ`
* λ ~ Uniform(0.2, 0.8) (per-sample in batch)

**Key Implementation Details:**

* **Vectorized**: Operates on entire batch for GPU efficiency
* **Limited range**: λ ∈ [0.2, 0.8] avoids extreme blending
* **Graph compilation**: `@tf.function` decorator for optimized execution

**Sources:** [kaggle-notebook.ipynb L194-L210](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L194-L210)

 [train.py L194-L210](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L194-L210)

 [kaggle-notebook.ipynb L274-L279](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L274-L279)

 [train.py L274-L279](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L274-L279)

### Deprecated Augmentation Method

The `augment` method ([kaggle-notebook.ipynb L179-L192](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L179-L192)

 [train.py L179-L192](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L179-L192)

) includes random brightness adjustment but is **not currently used** in the pipeline:

```

```

**Reason for deprecation**: Brightness augmentation was found to be unnecessary for grayscale wafer images where intensity values encode critical defect information.

**Sources:** [kaggle-notebook.ipynb L179-L192](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L179-L192)

 [train.py L179-L192](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L179-L192)

---

## Class Weighting Mechanism

To handle class imbalance, the pipeline implements weighted sampling when `USE_CLASS_WEIGHTS=True` ([kaggle-notebook.ipynb L227-L253](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L227-L253)

 [train.py L227-L253](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L227-L253)

).

### Weight Calculation

Class weights are computed by `ProgressiveTrainer.__init__` ([kaggle-notebook.ipynb L391-L397](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L391-L397)

 [train.py L391-L397](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L391-L397)

):

```

```

**Formula:** `weight_i = N / (C × n_i)`

* N = total training samples
* C = number of classes (8)
* n_i = samples in class i

**Example (typical distribution):**

| Class | Count | Weight |
| --- | --- | --- |
| clean | 159 | 1.03 |
| scratch | 163 | 1.00 |
| foreign material | 27 | 6.06 |
| voids dents | 54 | 3.03 |

**Sources:** [kaggle-notebook.ipynb L391-L397](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L391-L397)

 [train.py L391-L397](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L391-L397)

### Weighted Sampling Implementation

```

```

The implementation ([kaggle-notebook.ipynb L227-L253](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L227-L253)

 [train.py L227-L253](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L227-L253)

) performs these steps:

1. **Load entire dataset into memory**: ``` ```
2. **Calculate per-sample weights**: ``` ```
3. **Weighted sampling with 2× oversampling**: ``` ```
4. **Recreate dataset**: ``` ```

**Trade-offs:**

* ✅ **Benefit**: Minority classes receive ~6× more exposure
* ⚠️ **Cost**: Entire dataset loaded into GPU memory (manageable for ~1300 images)
* ⚠️ **Implication**: Training set effectively doubled to ~2600 samples per epoch

**Sources:** [kaggle-notebook.ipynb L227-L253](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L227-L253)

 [train.py L227-L253](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L227-L253)

---

## tf.data Performance Optimization

The pipeline employs several optimization techniques to maximize GPU utilization:

### Optimization Techniques

| Technique | Implementation | Impact |
| --- | --- | --- |
| **Parallel mapping** | `num_parallel_calls=tf.data.AUTOTUNE` | CPU preprocessing parallelized |
| **Prefetching** | `dataset.prefetch(tf.data.AUTOTUNE)` | Next batch prepared during training |
| **Repeat** | `dataset.repeat()` (training only) | Eliminate epoch boundaries |
| **Shuffle** | `dataset.shuffle(1000)` | 1000-sample shuffle buffer |
| **Graph compilation** | `@tf.function` on `apply_mixup` | GPU kernel optimization |

### Pipeline Execution Flow

```

```

### AUTOTUNE Behavior

`tf.data.AUTOTUNE` ([kaggle-notebook.ipynb L258](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L258-L258)

 [kaggle-notebook.ipynb L264](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L264-L264)

 [kaggle-notebook.ipynb L272](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L272-L272)

 [kaggle-notebook.ipynb L278](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L278-L278)

 [kaggle-notebook.ipynb L284](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L284-L284)

) dynamically adjusts:

* Number of parallel CPU threads
* Prefetch buffer size (typically 2-5 batches)
* Memory allocation for shuffle buffer

**Sources:** [kaggle-notebook.ipynb L255-L284](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L255-L284)

 [train.py L255-L284](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L255-L284)

---

## Training vs Validation Pipelines

The `create_dataset` method produces different pipelines based on the `is_training` flag:

### Configuration Differences

| Feature | Training (`is_training=True`) | Validation (`is_training=False`) |
| --- | --- | --- |
| **Shuffle** | ✅ Yes (1000-sample buffer) | ❌ No |
| **Repeat** | ✅ Yes (infinite epochs) | ❌ No |
| **Augmentation** | ✅ Flip + Rotate + MixUp | ❌ None |
| **Class weighting** | ✅ Weighted sampling (2× data) | ❌ Natural distribution |
| **Seed** | 42 (reproducible shuffle) | None |

### Pipeline Comparison Diagram

```

```

**Sources:** [kaggle-notebook.ipynb L212-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L212-L286)

 [train.py L212-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L212-L286)

---

## Steps Per Epoch Calculation

The `ProgressiveTrainer.train_stage` method ([kaggle-notebook.ipynb L493-L494](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L493-L494)

 [train.py L493-L494](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L493-L494)

) calculates training steps:

```

```

**Example Calculation:**

* Original training samples: 1309
* After 2× weighted sampling: 2618
* Batch size: 32
* **Steps per epoch: 81**

This ensures each epoch sees the full resampled dataset, including all minority class duplicates.

**Sources:** [kaggle-notebook.ipynb L493-L494](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L493-L494)

 [train.py L493-L494](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L493-L494)

---

## Configuration Parameters

All augmentation behavior is controlled by the `Config` class ([kaggle-notebook.ipynb L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L28-L65)

 [train.py L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L28-L65)

):

### Augmentation Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `BATCH_SIZE` | 32 | Batch size (reduced for T4 GPU stability) |
| `USE_CLASS_WEIGHTS` | `True` | Enable weighted sampling |
| `USE_MIXUP` | `True` | Enable MixUp augmentation |
| `MIXUP_ALPHA` | 0.2 | MixUp blending range [0.2, 0.8] |
| `RANDOM_SEED` | 42 | Reproducible dataset shuffling |

### Progressive Resizing Interaction

The `DataPipeline` is instantiated separately for each progressive stage:

```

```

This allows image loading to occur at the correct resolution for each stage, minimizing interpolation artifacts.

**Sources:** [kaggle-notebook.ipynb L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L28-L65)

 [train.py L28-L65](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L28-L65)

 [kaggle-notebook.ipynb L479](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L479-L479)

 [train.py L479](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L479-L479)

---

## Summary of Pipeline Components

```

```

**Key Architectural Points:**

1. **Single class, dual modes**: Training and validation use the same `DataPipeline` class with conditional logic
2. **Memory trade-off**: Weighted sampling loads full dataset into GPU memory for better class balance
3. **Optimization-first design**: Heavy use of `AUTOTUNE`, `@tf.function`, and `prefetch` for maximum throughput
4. **MixUp at batch level**: Applied after geometric augmentations for efficient GPU execution
5. **Progressive-aware**: Image size is a constructor parameter, allowing easy integration with curriculum learning

**Sources:** [kaggle-notebook.ipynb L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/kaggle-notebook.ipynb#L156-L286)

 [train.py L156-L286](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/train.py#L156-L286)