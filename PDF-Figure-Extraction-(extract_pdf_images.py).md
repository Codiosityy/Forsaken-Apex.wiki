# PDF Figure Extraction (extract_pdf_images.py)

> **Relevant source files**
> * [Utility_Scripts/extract_pdf_images.py](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py)

## Purpose and Scope

This document describes the `extract_pdf_images.py` utility, which automates the extraction of figures from research papers in PDF format. The tool uses PyMuPDF (fitz) to parse PDF documents, identifies figure captions through regex pattern matching, performs spatial analysis to associate captions with their corresponding images, and exports the extracted figures with standardized filenames.

This is a standalone utility tool for research workflows and is not part of the main training/evaluation pipeline. For other utility scripts, see [Utility Tools](/Codiosityy/Forsaken-Apex/6-utility-tools). For dataset inspection tools, see [Dataset Inspection Tool](/Codiosityy/Forsaken-Apex/6.1-dataset-inspection-tool-(load_dataset.py)).

**Sources:** [Utility_Scripts/extract_pdf_images.py L1-L128](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L1-L128)

---

## System Context

The PDF extraction tool operates independently of the core training system, serving as a research assistant for acquiring visual data from academic papers. It processes PDFs from a designated input directory and outputs organized figures suitable for dataset augmentation or literature review.

```

```

**Sources:** [Utility_Scripts/extract_pdf_images.py L1-L128](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L1-L128)

---

## Configuration Parameters

The script defines configuration constants at the module level that control extraction behavior:

| Parameter | Value | Purpose |
| --- | --- | --- |
| `INPUT_DIR` | `"pdfs"` | Source directory containing PDF files |
| `OUTPUT_DIR` | `"figures"` | Destination directory for extracted images |
| `MAX_VERTICAL_DISTANCE` | `250` px | Maximum distance between image bottom and caption top |
| `MIN_IMAGE_AREA` | `10,000` px² | Minimum area threshold to filter out icons/logos |
| `BBOX_TOLERANCE` | `5` px | Overlap tolerance for bounding box matching |

### Caption Detection Pattern

The `FIGURE_REGEX` pattern [Utility_Scripts/extract_pdf_images.py L9-L12](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L9-L12)

 matches the following caption formats:

```

```

**Supported Formats:**

* `Figure 1`
* `Fig. 2`
* `Figure 3a`
* `Figure 4 (b)`
* `Fig. 5[c]`

The pattern captures:

1. Figure keyword (case-insensitive)
2. Figure number (required)
3. Subfigure letter (optional, group 3)

**Sources:** [Utility_Scripts/extract_pdf_images.py L5-L17](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L5-L17)

---

## Processing Pipeline

The extraction pipeline processes PDFs sequentially, analyzing each page for figure-caption pairs:

```

```

**Key Data Structures:**

* `text_blocks`: List of type=0 blocks from `page.get_text("dict")`
* `image_blocks`: List of type=1 blocks with area ≥ `MIN_IMAGE_AREA`
* `seen_xrefs`: Set tracking extracted image cross-references for deduplication
* `candidates`: Images passing spatial proximity tests for a given caption

**Sources:** [Utility_Scripts/extract_pdf_images.py L40-L126](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L40-L126)

---

## Caption Detection Algorithm

The caption detection phase scans text blocks for figure references using regex matching:

### Text Extraction

For each text block (type=0), the script concatenates text from nested spans:

```

```

This flattens the hierarchical text structure into a single searchable string.

### Pattern Matching

The `FIGURE_REGEX` is applied with `re.IGNORECASE` flag [Utility_Scripts/extract_pdf_images.py L73-L75](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L73-L75)

:

```

```

**Captured Groups:**

* Group 1: "fig" or "figure" keyword (discarded)
* Group 2: Numeric identifier (used in filename)
* Group 3: Optional subfigure letter (used in multi-part figures)

**Sources:** [Utility_Scripts/extract_pdf_images.py L66-L78](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L66-L78)

---

## Spatial Matching Strategy

Once a caption is detected, the script performs spatial analysis to locate associated images using a two-stage process:

### Stage 1: Vertical Proximity Filtering

Images must satisfy two geometric constraints [Utility_Scripts/extract_pdf_images.py L80-L91](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L80-L91)

:

1. **Above Caption**: `bbox_above(img_bbox, caption_bbox)` verifies `img_bbox[3] <= text_bbox[1]`
2. **Within Distance**: `caption_bbox[1] - img_bbox[3] <= MAX_VERTICAL_DISTANCE`

```

```

### Stage 2: Horizontal Sorting

Candidate images are sorted left-to-right by x-coordinate [Utility_Scripts/extract_pdf_images.py L93](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L93-L93)

:

```

```

This ordering supports multi-part figures (e.g., "Figure 1a" on the left, "Figure 1b" on the right).

**Sources:** [Utility_Scripts/extract_pdf_images.py L80-L94](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L80-L94)

---

## Bounding Box Overlap Detection

The script must map abstract layout blocks (from `get_text("dict")`) to concrete image objects (from `get_images()`). This requires the `bboxes_overlap` function:

### Overlap Algorithm

```

```

The function implements a negated separation test [Utility_Scripts/extract_pdf_images.py L27-L33](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L27-L33)

:

**Separation Conditions** (if any are true, boxes don't overlap):

* `b1[2] < b2[0] - tol`: b1 is left of b2
* `b1[0] > b2[2] + tol`: b1 is right of b2
* `b1[3] < b2[1] - tol`: b1 is above b2
* `b1[1] > b2[3] + tol`: b1 is below b2

The `BBOX_TOLERANCE` adds a 5-pixel margin to account for rounding errors in PDF coordinate systems.

**Sources:** [Utility_Scripts/extract_pdf_images.py L23-L33](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L23-L33)

---

## Image Extraction and Deduplication

After matching layout blocks to image xrefs, the script extracts and saves the actual image data:

### Extraction Workflow

```

```

### Filename Convention

The output filename format depends on the number of candidate images:

| Scenario | Example Input | Output Filename |
| --- | --- | --- |
| Single image | "Figure 3" | `Figure_3.png` |
| Multiple images | "Figure 5" (2 images) | `Figure_5a.jpg`, `Figure_5b.jpg` |
| With subfigure | "Figure 2a" | `Figure_2a.pdf` (retains original extension) |

The `chr(ord('a') + idx)` expression [Utility_Scripts/extract_pdf_images.py L119](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L119-L119)

 generates sequential letters (a, b, c, ...) for multi-part figures.

### Deduplication Mechanism

The `seen_xrefs` set [Utility_Scripts/extract_pdf_images.py L50-L113](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L50-L113)

 prevents duplicate extraction when:

* The same image appears multiple times in the PDF
* Multiple captions reference the same image
* An image is reused across pages

**Sources:** [Utility_Scripts/extract_pdf_images.py L95-L124](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L95-L124)

---

## Helper Functions

The script defines three utility functions for geometric computations:

### Function Reference Table

| Function | Signature | Returns | Purpose |
| --- | --- | --- | --- |
| `image_area` | `(bbox) -> float` | `(x2-x1) * (y2-y1)` | Calculate bounding box area for filtering |
| `bboxes_overlap` | `(b1, b2, tol=5) -> bool` | True if overlap exists | Match layout blocks to image xrefs |
| `bbox_above` | `(img_bbox, text_bbox) -> bool` | True if image is above text | Verify spatial relationship |

### Coordinate System

All bounding boxes use the format `(x1, y1, x2, y2)` where:

* `(x1, y1)`: Top-left corner
* `(x2, y2)`: Bottom-right corner
* Origin: Top-left of page
* Units: Points (1/72 inch)

```

```

**Sources:** [Utility_Scripts/extract_pdf_images.py L23-L38](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L23-L38)

---

## Output Directory Structure

The script organizes extracted figures by source PDF:

```
figures/
├── paper_A/
│   ├── Figure_1.png
│   ├── Figure_2a.jpg
│   ├── Figure_2b.jpg
│   └── Figure_3.pdf
├── paper_B/
│   ├── Figure_1.png
│   └── Figure_2.png
└── paper_C/
    └── Figure_1.jpg
```

**Directory Creation:**

* Root `OUTPUT_DIR` created at script startup [Utility_Scripts/extract_pdf_images.py L20](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L20-L20)
* Per-PDF subdirectories created during processing [Utility_Scripts/extract_pdf_images.py L46-L47](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L46-L47)

**Filename Preservation:**

* Original image format (PNG, JPG, PDF) is preserved via `base_image["ext"]`
* Embedded image metadata may include resolution, color space, and compression settings

**Sources:** [Utility_Scripts/extract_pdf_images.py L20-L123](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L20-L123)

---

## Execution Workflow

The script follows a single-pass, batch processing model:

```

```

**Completion Message:** [Utility_Scripts/extract_pdf_images.py L127](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L127-L127)

**Sources:** [Utility_Scripts/extract_pdf_images.py L40-L127](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L40-L127)

---

## Limitations and Edge Cases

### Known Limitations

| Limitation | Impact | Workaround |
| --- | --- | --- |
| Caption below image | No detection | Captions must appear below figures |
| Multi-column layouts | May associate wrong images | `MAX_VERTICAL_DISTANCE` may need adjustment |
| Non-standard numbering | No extraction | Only detects "Figure N" or "Fig. N" patterns |
| Rotated images | Bounding box mismatch | PyMuPDF may not report correct coordinates |
| Image captions split across blocks | Incomplete text | May fail regex match |

### Filtering Behavior

**Small Image Filtering:** [Utility_Scripts/extract_pdf_images.py L63-L64](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L63-L64)

* Images with area < 10,000 px² are excluded
* Typical icons: 32×32 = 1,024 px² (excluded)
* Minimum accepted: ~100×100 px

**Vertical Distance Threshold:**

* 250 px ≈ 3.5 inches at 72 DPI
* May include unrelated images in dense layouts
* May exclude images with large vertical gaps

**Sources:** [Utility_Scripts/extract_pdf_images.py L1-L128](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L1-L128)

---

## Dependencies

The script requires a single external library:

```

```

**PyMuPDF Installation:**

```

```

**Version Compatibility:**

* Tested with PyMuPDF 1.18+ (uses `get_image_bbox` API)
* Python 3.6+ required for f-strings

**Standard Library Dependencies:**

* `os`: Directory and file operations
* `re`: Regular expression matching

**Sources:** [Utility_Scripts/extract_pdf_images.py L1-L3](https://github.com/Codiosityy/Forsaken-Apex/blob/936f681d/Utility_Scripts/extract_pdf_images.py#L1-L3)