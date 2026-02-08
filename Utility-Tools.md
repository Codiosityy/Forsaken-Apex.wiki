# Utility Tools

> **Relevant source files**
> * [Utility_Scripts/batch_rename.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py)
> * [Utility_Scripts/extract_pdf_images.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py)
> * [Utility_Scripts/load_dataset.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py)

## Purpose and Scope

This document covers the standalone utility scripts located in the `Utility_Scripts/` directory. These tools support **dataset inspection**, **file management**, and **research workflows** but operate independently from the main training pipeline. Unlike the preprocessing scripts (see [Data Preprocessing Pipeline](/Codiosityy/Forsaken-Apex/3-data-preprocessing-pipeline)), which are integrated into the production workflow, these utilities serve ad-hoc purposes for data validation, organization, and figure extraction from academic papers.

The three utilities documented here are:

* **Dataset Inspection Tool** (`load_dataset.py`) - for examining the LSWMD.pkl pickle dataset
* **File Management Utility** (`batch_rename.py`) - for standardizing image filenames
* **PDF Figure Extraction** (`extract_pdf_images.py`) - for extracting figures from research papers

For the main data preprocessing pipeline (train/val/test splitting and grayscale conversion), see [Data Preprocessing Pipeline](/Codiosityy/Forsaken-Apex/3-data-preprocessing-pipeline).

---

## Utility Architecture Overview

The utility scripts are independent, single-purpose tools with no shared dependencies or inter-script communication. Each operates on different input sources and produces distinct outputs for manual inspection or downstream use.

```

```

**Sources:** [Utility_Scripts/load_dataset.py L1-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L1-L61)

 [Utility_Scripts/batch_rename.py L1-L28](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L1-L28)

 [Utility_Scripts/extract_pdf_images.py L1-L128](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L1-L128)

---

## Utility Characteristics

| Utility | Primary Purpose | Input Format | Output Format | Integration |
| --- | --- | --- | --- | --- |
| `load_dataset.py` | Inspect pickled wafer data | `.pkl` (pandas DataFrame) | PNG visualization | Standalone |
| `batch_rename.py` | Standardize filenames | `.jpg` files | Renamed `.jpg` files | Standalone |
| `extract_pdf_images.py` | Extract research figures | `.pdf` files | Image files (PNG/JPG) | Standalone |

**Sources:** [Utility_Scripts/load_dataset.py L1-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L1-L61)

 [Utility_Scripts/batch_rename.py L1-L28](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L1-L28)

 [Utility_Scripts/extract_pdf_images.py L1-L128](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L1-L128)

---

## Dataset Inspection Tool

### Purpose

The `load_dataset.py` script loads and visualizes the **LSWMD.pkl** dataset, a pickled pandas DataFrame containing wafer map data. This tool addresses compatibility issues with legacy pickle files created using older pandas versions by implementing a `CustomUnpickler` class that remaps deprecated module paths.

**Sources:** [Utility_Scripts/load_dataset.py L1-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L1-L61)

---

### Implementation Details

#### CustomUnpickler Class

The core functionality relies on a custom unpickler that handles module path remapping for legacy pandas objects:

```

```

The `find_class()` method intercepts module resolution during unpickling and replaces deprecated `pandas.indexes` paths with their modern equivalents [Utility_Scripts/load_dataset.py L11-L15](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L11-L15)

**Sources:** [Utility_Scripts/load_dataset.py L10-L15](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L10-L15)

---

#### Execution Flow

```

```

**Sources:** [Utility_Scripts/load_dataset.py L17-L60](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L17-L60)

---

#### Data Extraction Logic

The script handles two possible data structures returned by the unpickler:

| Data Type | Access Method | waferMap Extraction | failureType Extraction |
| --- | --- | --- | --- |
| `dict` | Direct key access | `first_row.get('waferMap')` | `first_row.get('failureType', 'Unknown')` |
| `pandas.Series` | Column indexing | `first_row['waferMap']` | `first_row['failureType']` |

This dual-mode extraction ensures compatibility regardless of whether the pickle contains a raw dictionary or a pandas DataFrame [Utility_Scripts/load_dataset.py L39-L45](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L39-L45)

**Sources:** [Utility_Scripts/load_dataset.py L38-L45](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L38-L45)

---

#### Output Specifications

* **Console Output**: Dataset type, length, first row contents, wafer map shape
* **Visualization File**: `wafermap_visualization.png` (8x8 inches, 100 DPI)
* **Colormap**: Grayscale (`cmap='gray'`)
* **Metadata**: Title includes failure type from dataset [Utility_Scripts/load_dataset.py L50-L60](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L50-L60)

**Sources:** [Utility_Scripts/load_dataset.py L28-L60](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L28-L60)

---

## File Management Utility

### Purpose

The `batch_rename.py` script standardizes image filenames to the format `c_N.jpg`, where `N` is a sequential integer starting from 1. This utility operates on all JPG files in the directory where the script is located, sorting them alphabetically before applying sequential numbering.

**Sources:** [Utility_Scripts/batch_rename.py L1-L28](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L1-L28)

---

### Renaming Algorithm

```

```

**Sources:** [Utility_Scripts/batch_rename.py L6-L27](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L6-L27)

---

### Implementation Details

| Step | Code Reference | Description |
| --- | --- | --- |
| Directory Resolution | [Utility_Scripts/batch_rename.py L4](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L4-L4) | Uses `os.path.abspath(__file__)` to locate script directory |
| File Filtering | [Utility_Scripts/batch_rename.py L10](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L10-L10) | Applies `.lower().endswith('.jpg')` and `os.path.isfile()` checks |
| Sorting | [Utility_Scripts/batch_rename.py L13](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L13-L13) | Sorts filenames to ensure deterministic ordering |
| Naming Convention | [Utility_Scripts/batch_rename.py L18](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L18-L18) | Formats as `f"c_{index}.jpg"` with 1-based indexing |
| Error Handling | [Utility_Scripts/batch_rename.py L21-L25](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L21-L25) | Try-except block catches `os.rename()` exceptions |

**Sources:** [Utility_Scripts/batch_rename.py L1-L28](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L1-L28)

---

### Execution Behavior

The script:

1. Processes only `.jpg` files (case-insensitive extension matching)
2. Ignores subdirectories and non-JPG files
3. Renames files in-place (no backup created)
4. Prints status for each file operation
5. Reports total count at completion [Utility_Scripts/batch_rename.py L16-L27](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L16-L27)

**Warning**: This script modifies filenames destructively. Original filenames are not preserved unless manually backed up before execution.

**Sources:** [Utility_Scripts/batch_rename.py L15-L27](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L15-L27)

---

## PDF Figure Extraction

### Purpose

The `extract_pdf_images.py` script extracts figures from research papers in PDF format using **PyMuPDF** (imported as `fitz`). It employs regex-based caption detection and spatial proximity matching to associate images with their figure numbers, outputting organized image files named according to their figure labels.

**Sources:** [Utility_Scripts/extract_pdf_images.py L1-L128](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L1-L128)

---

### Configuration Parameters

The script uses compile-time constants for extraction behavior:

| Parameter | Value | Purpose |
| --- | --- | --- |
| `INPUT_DIR` | `"pdfs"` | Source directory for PDF files |
| `OUTPUT_DIR` | `"figures"` | Root output directory |
| `FIGURE_REGEX` | See below | Pattern for caption detection |
| `MAX_VERTICAL_DISTANCE` | `250` pixels | Maximum gap between image and caption |
| `MIN_IMAGE_AREA` | `10,000` px² | Filters out small icons/decorations |
| `BBOX_TOLERANCE` | `5` pixels | Overlap detection tolerance |

The `FIGURE_REGEX` pattern matches variations like "Fig. 1", "Figure 2a", "FIG 3(b)":

```
r'\b(fig\.?|figure)\s*(\d+)\s*(?:[\(\[]?([a-z])[\)\]]?)?'
```

**Sources:** [Utility_Scripts/extract_pdf_images.py L5-L16](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L5-L16)

---

### Extraction Pipeline

```

```

**Sources:** [Utility_Scripts/extract_pdf_images.py L40-L127](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L40-L127)

---

### Spatial Matching Functions

The script implements three geometric helper functions for bbox operations:

#### image_area()

Calculates bounding box area to filter small images [Utility_Scripts/extract_pdf_images.py L23-L24](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L23-L24)

:

```
area = (bbox[2] - bbox[0]) * (bbox[3] - bbox[1])
```

#### bboxes_overlap()

Determines if two bounding boxes overlap with tolerance [Utility_Scripts/extract_pdf_images.py L27-L33](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L27-L33)

:

* Returns `False` if boxes are separated horizontally or vertically beyond tolerance
* Used to match layout image blocks to actual PDF image objects

#### bbox_above()

Checks if image bbox is above text bbox [Utility_Scripts/extract_pdf_images.py L36-L37](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L36-L37)

:

```
return img_bbox[3] <= text_bbox[1]
```

This ensures captions are below their associated figures.

**Sources:** [Utility_Scripts/extract_pdf_images.py L23-L37](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L23-L37)

---

### Caption Detection and Parsing

```

```

The regex extracts:

* **Group 1**: "fig" or "figure" (case-insensitive)
* **Group 2**: Numeric identifier (required)
* **Group 3**: Subfigure letter (optional, e.g., 'a', 'b') [Utility_Scripts/extract_pdf_images.py L73-L77](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L73-L77)

**Sources:** [Utility_Scripts/extract_pdf_images.py L67-L77](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L67-L77)

---

### Multi-Panel Figure Handling

When multiple image candidates are found above a single caption, the script:

1. **Sorts candidates horizontally** by x-coordinate (left to right) [Utility_Scripts/extract_pdf_images.py L93](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L93-L93)
2. **Assigns subfigure letters** using ASCII arithmetic: `chr(ord('a') + idx)` [Utility_Scripts/extract_pdf_images.py L119](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L119-L119)
3. **Names files** as `Figure_N[letter].ext` (e.g., `Figure_2a.png`, `Figure_2b.png`)
4. **Tracks extracted xrefs** via `seen_xrefs` set to prevent duplicates [Utility_Scripts/extract_pdf_images.py L50-L113](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L50-L113)

**Sources:** [Utility_Scripts/extract_pdf_images.py L93-L123](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L93-L123)

---

### Output Structure

```
figures/
├── paper1_name/
│   ├── Figure_1.png
│   ├── Figure_2a.jpg
│   ├── Figure_2b.jpg
│   └── Figure_3.png
└── paper2_name/
    ├── Figure_1.png
    └── Figure_4.jpg
```

Each PDF gets a subdirectory named after the PDF filename (without extension). Images preserve their original format extension (`ext`) as reported by PyMuPDF [Utility_Scripts/extract_pdf_images.py L46-L123](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L46-L123)

**Sources:** [Utility_Scripts/extract_pdf_images.py L46-L123](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L46-L123)

---

## Usage Patterns

### Typical Workflow Contexts

```

```

**Sources:** [Utility_Scripts/load_dataset.py L1-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L1-L61)

 [Utility_Scripts/batch_rename.py L1-L28](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L1-L28)

 [Utility_Scripts/extract_pdf_images.py L1-L128](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L1-L128)

---

### Integration with Main Pipeline

These utilities are **not** part of the automated training pipeline. Their relationship to the core system:

| Utility | Relationship to Core Pipeline | Typical Usage Frequency |
| --- | --- | --- |
| `load_dataset.py` | Independent - inspects alternative dataset format | One-time or occasional |
| `batch_rename.py` | Pre-pipeline - prepares files before `Seggregate_Dataset.py` | As needed for new data |
| `extract_pdf_images.py` | External - supports research and development | Ad-hoc during literature review |

None of these scripts are imported by or import code from the training system ([Core Training System](/Codiosityy/Forsaken-Apex/2-core-training-system)). They operate as standalone command-line tools executed manually.

**Sources:** [Utility_Scripts/load_dataset.py L1-L61](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/load_dataset.py#L1-L61)

 [Utility_Scripts/batch_rename.py L1-L28](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L1-L28)

 [Utility_Scripts/extract_pdf_images.py L1-L128](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L1-L128)