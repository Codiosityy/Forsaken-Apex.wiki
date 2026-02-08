# File Management Utilities (batch_rename.py)

> **Relevant source files**
> * [Utility_Scripts/batch_rename.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py)

## Purpose and Scope

The `batch_rename.py` script is a simple file management utility that standardizes image filenames into a consistent sequential format (`c_1.jpg`, `c_2.jpg`, etc.). This tool is used during dataset organization to ensure uniform naming conventions before images enter the preprocessing pipeline. It operates in-place on JPG files in the same directory as the script.

For dataset splitting and directory organization, see [Dataset Organization (Seggregate_Dataset.py)](/Codiosityy/Forsaken-Apex/3.1-dataset-organization-(seggregate_dataset.py)). For dataset inspection tools, see [Dataset Inspection Tool (load_dataset.py)](/Codiosityy/Forsaken-Apex/6.1-dataset-inspection-tool-(load_dataset.py)).

---

## Script Overview

The script is a self-contained utility with no external dependencies beyond Python's standard library. It operates on the principle of processing all JPG files in its current directory and renaming them to a standardized sequential format.

### Key Characteristics

| Characteristic | Details |
| --- | --- |
| **File Type** | Standalone Python script |
| **Target Files** | `.jpg` (case-insensitive) |
| **Naming Format** | `c_N.jpg` where N is sequential starting from 1 |
| **Directory Scope** | Script's own directory only |
| **Dependencies** | `os` (standard library) |
| **Error Handling** | Try-except with descriptive messages |

**Sources:** [Utility_Scripts/batch_rename.py L1-L28](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L1-L28)

---

## Script Architecture

### Execution Flow

```

```

**Sources:** [Utility_Scripts/batch_rename.py L3-L27](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L3-L27)

---

## File Selection Logic

### Selection Criteria

The script implements a three-step filtering process to identify candidate files for renaming:

```

```

**Implementation Details:**

1. **Extension Filtering** [Utility_Scripts/batch_rename.py L10](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L10-L10) * Uses `f.lower().endswith('.jpg')` for case-insensitive matching * Accepts: `image.jpg`, `Image.JPG`, `PHOTO.Jpg` * Rejects: `.png`, `.jpeg`, `.gif`, etc.
2. **File Type Verification** [Utility_Scripts/batch_rename.py L10](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L10-L10) * Uses `os.path.isfile(os.path.join(script_dir, f))` to exclude directories * Prevents attempting to rename folders that might have `.jpg` in their name
3. **Sorting** [Utility_Scripts/batch_rename.py L13](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L13-L13) * Applies `jpg_files.sort()` for deterministic ordering * Ensures consistent numbering across multiple script executions

**Sources:** [Utility_Scripts/batch_rename.py L6-L13](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L6-L13)

---

## Naming Convention and Transformation

### Standardized Format

The script applies the naming pattern `c_N.jpg` where:

* `c_` is a fixed prefix (possibly indicating "class" or "category")
* `N` is a sequential integer starting from 1
* `.jpg` is the preserved extension

### Transformation Example

| Original Filename | Sorted Order | New Filename | Index |
| --- | --- | --- | --- |
| `IMG_2045.jpg` | 1 | `c_1.jpg` | 1 |
| `defect_sample.jpg` | 2 | `c_2.jpg` | 2 |
| `photo_003.JPG` | 3 | `c_3.jpg` | 3 |
| `wafer_001.jpg` | 4 | `c_4.jpg` | 4 |

### Filename Construction

```

```

**Code Reference:** The enumeration starts at 1 using `enumerate(jpg_files, start=1)` [Utility_Scripts/batch_rename.py L16](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L16-L16)

 and the filename is constructed using an f-string: `f"c_{index}.jpg"` [Utility_Scripts/batch_rename.py L18](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L18-L18)

**Sources:** [Utility_Scripts/batch_rename.py L16-L19](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L16-L19)

---

## Error Handling and Logging

### Exception Management

The script wraps the `os.rename()` operation in a try-except block to handle potential failures gracefully:

```

```

### Potential Error Scenarios

| Error Type | Cause | Handling |
| --- | --- | --- |
| **PermissionError** | Insufficient file permissions | Caught by except block, error printed |
| **FileExistsError** | Target filename already exists | Caught by except block, error printed |
| **OSError** | File locked by another process | Caught by except block, error printed |
| **Path too long** | Filesystem path length limits | Caught by except block, error printed |

### Logging Output

The script provides two types of log messages:

1. **Success Messages** [Utility_Scripts/batch_rename.py L23](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L23-L23) * Format: `"Renamed: {old_filename} -> {new_filename}"` * Example: `Renamed: IMG_2045.jpg -> c_1.jpg`
2. **Error Messages** [Utility_Scripts/batch_rename.py L25](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L25-L25) * Format: `"Error renaming {filename}: {exception_message}"` * Example: `Error renaming locked.jpg: [Errno 13] Permission denied`
3. **Summary** [Utility_Scripts/batch_rename.py L27](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L27-L27) * Format: `"Total files renamed: {count}"` * Example: `Total files renamed: 47`

**Sources:** [Utility_Scripts/batch_rename.py L21-L27](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L21-L27)

---

## Usage Patterns and Workflow Integration

### Standalone Execution

The script is designed for standalone execution:

1. **Placement**: Copy `batch_rename.py` into the directory containing images to rename
2. **Execution**: Run `python batch_rename.py`
3. **Result**: All JPG files in that directory are renamed sequentially

### Integration with Data Pipeline

Based on the high-level system architecture, this utility operates at the "Organization Layer" before dataset segregation:

```

```

### Typical Use Cases

1. **Pre-preprocessing Organization** * Raw images from different sources have inconsistent naming * Run `batch_rename.py` to standardize before entering the pipeline
2. **Class Directory Preparation** * Before running `Seggregate_Dataset.py`, ensure each class folder has standardized names * Example: Run once in each class subdirectory
3. **Dataset Cleanup** * After extracting images from research papers with `extract_pdf_images.py` (see [PDF Figure Extraction](/Codiosityy/Forsaken-Apex/6.3-pdf-figure-extraction-(extract_pdf_images.py))) * Standardize extracted filenames for consistency

**Sources:** [Utility_Scripts/batch_rename.py L1-L28](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L1-L28)

---

## Script Limitations

| Limitation | Description | Workaround |
| --- | --- | --- |
| **Single Directory** | Only processes files in script's own directory | Copy script to each target directory or modify `script_dir` variable |
| **JPG Only** | Does not handle `.jpeg`, `.png`, or other formats | Modify line 10 to include additional extensions |
| **No Undo** | Renames are permanent with no backup | Manual backup before running |
| **Overwrite Risk** | If `c_1.jpg` already exists, causes FileExistsError | Clear target naming pattern before running |
| **No Class Prefix** | All files get generic `c_` prefix | Modify line 18 to use class-specific prefix |

**Sources:** [Utility_Scripts/batch_rename.py L10-L18](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L10-L18)

---

## Code Entity Reference

### Key Functions and Constructs

```

```

### Variable Lifecycle

| Variable | Defined At | Purpose | Type |
| --- | --- | --- | --- |
| `script_dir` | Line 4 | Store script's directory path | `str` |
| `files` | Line 7 | All items in directory | `list[str]` |
| `jpg_files` | Line 10 | Filtered JPG files only | `list[str]` |
| `index` | Line 16 | Sequential counter (1, 2, 3...) | `int` |
| `filename` | Line 16 | Current original filename | `str` |
| `old_path` | Line 17 | Full path to original file | `str` |
| `new_filename` | Line 18 | Generated new filename | `str` |
| `new_path` | Line 19 | Full path for renamed file | `str` |

**Sources:** [Utility_Scripts/batch_rename.py L4-L19](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/batch_rename.py#L4-L19)