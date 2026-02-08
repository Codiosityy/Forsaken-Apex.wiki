# Dataset Inspection Tool (load_dataset.py)

> **Relevant source files**
> * [Utility_Scripts/load_dataset.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py)

## Purpose and Scope

The `load_dataset.py` script is a standalone utility for loading, inspecting, and visualizing the legacy **LSWMD.pkl** (Labeled Semiconductor Wafer Map Dataset) pickle file. This tool addresses compatibility issues between older pandas serialization formats and modern Python environments by implementing a custom unpickler. It provides basic dataset statistics and generates a sample wafer map visualization.

This page documents the inspection tool only. For preprocessing the canonical train/val/test dataset structure used by training scripts, see [Dataset Organization](/Codiosityy/Forsaken-Apex/3.1-dataset-organization-(seggregate_dataset.py)). For sampling tools that work with organized image directories, see [Dataset Sampling Tool](/Codiosityy/Forsaken-Apex/3.4-dataset-sampling-tool).

**Sources:** [Utility_Scripts/load_dataset.py L1-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L1-L61)

---

## LSWMD.pkl Dataset Format

The **LSWMD.pkl** file is a serialized pandas DataFrame or list structure containing wafer defect maps. Each record in the dataset represents a single semiconductor wafer with associated metadata and a 2D array representing the spatial defect pattern.

### Dataset Structure

| Field | Type | Description |
| --- | --- | --- |
| `waferMap` | 2D numpy array | Spatial grid showing defect locations on wafer surface |
| `failureType` | String | Classification label indicating the type of defect pattern |
| Additional metadata | Various | May include lot information, timestamps, or process parameters |

The dataset was serialized using an older version of pandas, causing incompatibility with modern pandas versions due to internal module restructuring. Specifically, the `pandas.indexes` module was relocated to `pandas.core.indexes`, requiring remapping during unpickling.

**Sources:** [Utility_Scripts/load_dataset.py L38-L45](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L38-L45)

---

## Script Architecture

The script follows a linear execution flow with three primary phases: **loading**, **inspection**, and **visualization**. Error handling is implemented with a fail-fast approach, terminating execution if the pickle file cannot be loaded.

### Execution Flow Diagram

```

```

**Sources:** [Utility_Scripts/load_dataset.py L1-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L1-L61)

---

## CustomUnpickler Implementation

The `CustomUnpickler` class extends `pickle.Unpickler` to handle pandas module path changes between versions. This is the core compatibility fix that enables loading of legacy serialized objects.

### Class Definition

```python
CustomUnpickler(pickle.Unpickler)
├── __init__: Inherited from pickle.Unpickler
└── find_class(module, name): Module remapping logic
```

The `find_class` method intercepts class resolution during unpickling and remaps `pandas.indexes.*` module paths to `pandas.core.indexes.*`. This method is called by the pickle protocol whenever it needs to resolve a class reference in the serialized data.

**Implementation Details:**

* **Line 10-15**: The `find_class` method checks if `'pandas.indexes'` appears in the module path
* **Line 14**: String replacement remaps to `'pandas.core.indexes'`
* **Line 15**: Delegates to parent class for actual class loading
* **Line 19**: Instantiated with `encoding='latin-1'` for compatibility with Python 2 pickles

**Sources:** [Utility_Scripts/load_dataset.py L10-L15](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L10-L15)

 [Utility_Scripts/load_dataset.py L18-L20](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L18-L20)

---

## Dataset Loading Process

The loading process uses a try-except block to capture detailed error information if unpickling fails. This provides diagnostic information for troubleshooting dataset compatibility issues.

### Loading Sequence

```

```

### Error Handling

* **Line 17-26**: Try-except block wraps entire loading operation
* **Line 23**: Captures both exception type and message
* **Line 24-25**: Prints full traceback for debugging
* **Line 26**: Exits with status code 1 to signal failure

**Sources:** [Utility_Scripts/load_dataset.py L17-L26](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L17-L26)

---

## Data Inspection Features

After successful loading, the script performs automatic inspection to determine dataset structure and extract the first sample for visualization.

### Inspection Operations Table

| Operation | Code Location | Output |
| --- | --- | --- |
| Type detection | Line 29 | Prints Python type (DataFrame, list, tuple, etc.) |
| Length computation | Lines 30-31 | Prints number of records if `__len__` available |
| First row extraction | Line 35 | Accesses first element via indexing or `.iloc[0]` |
| Data structure detection | Lines 39-45 | Determines dict vs pandas Series access pattern |
| Wafer map extraction | Lines 40-45 | Retrieves `waferMap` field using appropriate accessor |
| Failure type extraction | Lines 41, 45 | Retrieves `failureType` label |
| Shape computation | Line 48 | Converts to numpy array and prints dimensions |

### Dual Access Pattern

The script implements a conditional access pattern to handle both dictionary-based and pandas Series-based records:

```

```

This dual pattern ensures compatibility whether the pickle contains a list of dictionaries or a pandas DataFrame (where `.iloc[0]` returns a Series).

**Sources:** [Utility_Scripts/load_dataset.py L28-L48](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L28-L48)

---

## Visualization Output

The script generates a grayscale heatmap visualization of the first wafer map, saving it as **`wafermap_visualization.png`**. This provides visual confirmation of successful data loading and allows manual inspection of defect patterns.

### Matplotlib Configuration

| Parameter | Value | Purpose |
| --- | --- | --- |
| `figsize` | `(8, 8)` | Square aspect ratio matches typical wafer shape |
| `cmap` | `'gray'` | Grayscale colormap for defect intensity |
| `colorbar` | Enabled | Shows mapping of pixel values to colors |
| `title` | Includes `failure_type` | Labels visualization with defect class |
| `dpi` | `100` | Resolution of saved image |
| `bbox_inches` | `'tight'` | Removes excess whitespace |

### Visualization Pipeline

```

```

The `plt.close()` call ensures proper resource cleanup and prevents memory leaks when running the script multiple times in a session.

**Sources:** [Utility_Scripts/load_dataset.py L50-L60](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L50-L60)

---

## Usage and Output

### Execution Requirements

1. **LSWMD.pkl must exist** in the same directory as the script
2. **Dependencies**: `pickle`, `matplotlib`, `numpy`, `sys`, `warnings`
3. **Python version**: Compatible with Python 3.6+ (pandas compatibility layer handles legacy format)

### Command Line Invocation

```

```

### Expected Console Output

```python
Dataset loaded successfully
Dataset type: <class 'pandas.core.frame.DataFrame'>
Dataset length: 811457

First row:
waferMap     [[0, 0, 0, 0, 0, ...], [0, 0, 0, 0, 0, ...], ...]
failureType                                               Center
Name: 0, dtype: object

Wafer map type: <class 'numpy.ndarray'>
Wafer map shape: (26, 26)

Visualization saved as 'wafermap_visualization.png'
```

### Output Artifacts

* **Console output**: Dataset metadata and first record information
* **wafermap_visualization.png**: Grayscale heatmap of first wafer's defect pattern

### Common Use Cases

| Use Case | Workflow |
| --- | --- |
| **Dataset validation** | Verify LSWMD.pkl loads correctly after downloading |
| **Format inspection** | Determine whether dataset is DataFrame or list format |
| **Shape verification** | Check wafer map dimensions (typically 26x26 or similar) |
| **Sample visualization** | Preview defect pattern appearance before processing |
| **Debugging pickle errors** | Use traceback output to diagnose compatibility issues |

**Sources:** [Utility_Scripts/load_dataset.py L21-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L21-L61)

---

## Relationship to Training Pipeline

The `load_dataset.py` tool is **not integrated** into the main training workflow. The primary training systems ([Core Training System](/Codiosityy/Forsaken-Apex/2-core-training-system), [Alternative Training Approaches](/Codiosityy/Forsaken-Apex/5-alternative-training-approaches)) consume preprocessed image directories created by [Dataset Organization](/Codiosityy/Forsaken-Apex/3.1-dataset-organization-(seggregate_dataset.py)), not the raw LSWMD.pkl file.

### Dataset Source Comparison

```

```

The LSWMD.pkl dataset represents an **alternative data source** that is not currently used in production training. Its primary value is historical or for researchers comparing different dataset formats.

**Sources:** [Utility_Scripts/load_dataset.py L1-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L1-L61)