# Metadata Generation

> **Relevant source files**
> * [Preprocessing_Scripts/Dataset_Metadata_Generation.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py)

## Purpose and Scope

This document describes the `Dataset_Metadata_Generation.py` script, which generates comprehensive documentation of dataset composition, statistics, and class distribution after preprocessing. The script produces both machine-readable JSON and human-readable text outputs that capture dataset structure, image counts, file sizes, and format information across train/validation/test splits.

For information about the dataset organization that precedes this step, see [Dataset Organization](/Codiosityy/Forsaken-Apex/3.1-dataset-organization-(seggregate_dataset.py)). For details on grayscale preprocessing, see [Grayscale Conversion](/Codiosityy/Forsaken-Apex/3.2-grayscale-conversion).

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L1-L139](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L1-L139)

---

## Functional Overview

The `Dataset_Metadata_Generation.py` script serves as a post-processing documentation tool that analyzes the canonical train/val/test directory structure and generates statistical summaries. Unlike other preprocessing scripts that transform data, this script is **read-only** and non-destructive—it only inspects the dataset and creates documentation artifacts.

The script generates two complementary outputs:

1. **`dataset_metadata.json`** - Structured JSON containing detailed statistics organized by split and class
2. **`DATASET_INFO.txt`** - Human-readable text summary for quick reference

### Diagram: Metadata Generation System Architecture

```

```

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L6-L139](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L6-L139)

---

## Input Requirements

The script expects a specific directory structure matching the output of `Seggregate_Dataset.py`:

| Directory Level | Description | Example |
| --- | --- | --- |
| Root | Script directory | `Preprocessing_Scripts/` |
| Split Level | `train/`, `val/`, `test/` directories | Fixed names |
| Class Level | Subdirectories named by class | `Center/`, `Edge-Loc/`, `good/`, etc. |
| Image Files | Image files with supported extensions | `*.jpg`, `*.png`, `*.gif`, `*.bmp`, `*.tiff`, `*.webp` |

The supported image extensions are defined at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L10](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L10-L10)

:

```

```

The script assumes it is located in the same directory as the train/val/test folders and uses its own location as the dataset root at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L7](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L7-L7)

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L7-L26](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L7-L26)

---

## Processing Workflow

### Diagram: Metadata Collection Process Flow

```

```

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L30-L139](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L30-L139)

---

## Metadata Structure

The script maintains a nested dictionary structure that captures dataset information at multiple levels of granularity.

### Root Metadata Schema

The root metadata object is initialized at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L13-L23](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L13-L23)

:

| Field | Type | Description |
| --- | --- | --- |
| `generated_at` | ISO timestamp | Metadata generation time |
| `dataset_root` | String | Absolute path to dataset root |
| `splits` | Object | Per-split statistics (train/val/test) |
| `classes` | Object | Cross-split class totals |
| `statistics` | Object | Global statistics |

### Split-Level Structure

Each entry in the `splits` object follows the structure defined at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L40-L44](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L40-L44)

:

```

```

### Diagram: Metadata JSON Hierarchy

```

```

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L13-L23](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L13-L23)

 [Preprocessing_Scripts/Dataset_Metadata_Generation.py L40-L44](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L40-L44)

 [Preprocessing_Scripts/Dataset_Metadata_Generation.py L72-L76](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L72-L76)

---

## Image Statistics Calculation

For each class within each split, the script calculates three key metrics:

### File Count

The number of images is determined by filtering directory contents for files with supported extensions at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L53-L55](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L53-L55)

:

```

```

### Size Calculation

Total storage size is computed by summing individual file sizes at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L64-L66](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L64-L66)

:

```

```

The size is converted to megabytes and rounded to 2 decimal places at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L74](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L74-L74)

### Format Tracking

Image formats are tallied using a dictionary accumulator at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L68-L69](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L68-L69)

:

```

```

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L53-L76](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L53-L76)

---

## Aggregation Logic

The script maintains running totals across multiple dimensions:

### Per-Split Aggregation

Each split accumulates its own total image count at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L78](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L78-L78)

:

```

```

### Cross-Split Class Totals

The `classes` object tracks how many images of each class exist across all splits at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L87-L89](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L87-L89)

:

```

```

This allows analysis of class distribution independent of split boundaries.

### Global Statistics

Dataset-wide totals are accumulated at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L79-L80](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L79-L80)

 and [Preprocessing_Scripts/Dataset_Metadata_Generation.py L82-L84](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L82-L84)

:

```

```

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L78-L95](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L78-L95)

---

## Output Generation

### JSON Output

The structured metadata is serialized to JSON with 2-space indentation at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L98-L104](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L98-L104)

:

```

```

This file is machine-readable and suitable for programmatic access or integration with automated pipelines.

### Human-Readable Text Output

The `DATASET_INFO.txt` file provides a formatted summary with four sections, generated at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L107-L134](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L107-L134)

:

1. **Header** - Title and timestamp (lines 110-114)
2. **Global Statistics** - Total counts and sizes (lines 116-119)
3. **Class Breakdown** - Per-class totals across all splits (lines 121-124)
4. **Split Details** - Per-split, per-class breakdowns (lines 126-130)

### Diagram: Output File Structure

```

```

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L98-L134](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L98-L134)

---

## Console Output

During execution, the script provides real-time progress feedback:

| Output | Purpose | Location |
| --- | --- | --- |
| `"Generating dataset metadata..."` | Startup message | Line 30 |
| `"✓ {split}: {count} images from {n} classes"` | Per-split summary | Line 91 |
| `"⚠ {split}/ folder not found, skipping..."` | Missing directory warning | Line 37 |
| `"✓ Metadata saved: {filename}"` | JSON save confirmation | Line 102 |
| `"✓ README saved: {filename}"` | TXT save confirmation | Line 132 |
| `"✓ Dataset metadata generation complete!"` | Final status | Line 136 |

Error handling is implemented for file I/O operations at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L103-L104](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L103-L104)

 and [Preprocessing_Scripts/Dataset_Metadata_Generation.py L133-L134](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L133-L134)

 printing exceptions if write operations fail.

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L30-L139](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L30-L139)

---

## Execution Context

The script is designed to be executed from the command line after dataset preprocessing is complete:

```

```

**Prerequisites:**

* Dataset must be organized in train/val/test structure (see [Dataset Organization](/Codiosityy/Forsaken-Apex/3.1-dataset-organization-(seggregate_dataset.py)))
* Script must be located in the same directory as the split folders
* Write permissions required for output files

**No Configuration Required:** The script operates entirely based on directory structure discovery, with no command-line arguments or configuration files.

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L6-L7](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L6-L7)

---

## Implementation Details

### Script Location Handling

The script uses its own location as the dataset root at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L7](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L7-L7)

:

```

```

This allows the script to work regardless of where it's executed from, as long as the train/val/test directories are siblings of the script file.

### Robustness Features

| Feature | Implementation | Purpose |
| --- | --- | --- |
| Missing split handling | Lines 36-38 | Continues if train/val/test missing |
| Empty class filtering | Lines 57-58 | Skips classes with no images |
| Exception handling | Lines 103-104, 133-134 | Graceful degradation on I/O errors |
| Case-insensitive extensions | Line 55, 68 | Handles `.JPG` vs `.jpg` |

### Supported Image Formats

The script recognizes seven common image formats at [Preprocessing_Scripts/Dataset_Metadata_Generation.py L10](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L10-L10)

:

* `.jpg` / `.jpeg` - JPEG compressed images
* `.png` - Portable Network Graphics
* `.gif` - Graphics Interchange Format
* `.bmp` - Bitmap images
* `.tiff` - Tagged Image File Format
* `.webp` - WebP format

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L7](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L7-L7)

 [Preprocessing_Scripts/Dataset_Metadata_Generation.py L10](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L10-L10)

 [Preprocessing_Scripts/Dataset_Metadata_Generation.py L36-L58](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L36-L58)

 [Preprocessing_Scripts/Dataset_Metadata_Generation.py L103-L104](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L103-L104)

 [Preprocessing_Scripts/Dataset_Metadata_Generation.py L133-L134](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L133-L134)

---

## Use Cases

### Dataset Documentation

After running `Seggregate_Dataset.py` and `grayscale_conversion.py`, this script provides comprehensive documentation of the final dataset state for reproducibility and analysis.

### Class Imbalance Analysis

The cross-split class totals in the `classes` object enable identification of severely imbalanced classes that may require special handling during training (e.g., focal loss, class weighting).

### Storage Planning

The size calculations help estimate storage requirements for different dataset configurations and identify large classes that may benefit from compression.

### Format Validation

The format tracking confirms that image preprocessing (e.g., grayscale conversion) completed successfully and all images are in expected formats.

**Sources:** [Preprocessing_Scripts/Dataset_Metadata_Generation.py L1-L139](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Preprocessing_Scripts/Dataset_Metadata_Generation.py#L1-L139)