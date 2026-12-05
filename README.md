# ESlip-GAN

**Dataset Preparation for GAN-Based Thai Electronic Payment Slip Forgery Detection**

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Status](https://img.shields.io/badge/Status-Research%20in%20Progress-orange)
![Dataset](https://img.shields.io/badge/Authentic%20Slips-197-green)
![ROIs](https://img.shields.io/badge/ROI%20Crops-1169-blue)

## Overview

ESlip-GAN is a research project focused on preparing a structured Thai electronic payment slip (e-slip) dataset for future forgery detection using Generative Adversarial Networks (GANs).

The current phase focuses on authentic data collection, region-level annotation, image preprocessing, metadata generation, and dataset validation. Slip-level splitting is used to reduce data leakage between training, validation, and testing sets.

**Current status (December 5, 2026):** Authentic dataset preparation and region cropping are complete. Additional quality checks, manipulated dataset preparation, GAN development, and model evaluation remain pending.

## Dataset Overview

| Bank | Authentic slips |
| --- | ---: |
| BBL | 40 |
| KBANK | 31 |
| KTB | 42 |
| GSB (MyMo) | 30 |
| SCB | 28 |
| TTB | 26 |
| **Total** | **197** |

Each original slip is assigned a unique identifier, such as `BBL_001` or `SCB_001`, which is retained throughout the preparation pipeline.

## Dataset Splitting

Original slips are assigned to a split **before cropping**. All regions derived from the same original slip must remain in the same split.

| Split | Original slips | Proportion | ROI crops |
| --- | ---: | ---: | ---: |
| Train | 137 | 69.54% | 814 |
| Validation | 30 | 15.23% | 177 |
| Test | 30 | 15.23% | 178 |
| **Total** | **197** | **100%** | **1,169** |

## Regions of Interest (ROIs)

| ID | Region | Description | Train | Valid | Test | Total |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| R01 | amount | Transaction amount | 137 | 30 | 30 | 197 |
| R02 | datetime | Transaction date and time | 137 | 30 | 30 | 197 |
| R03 | recipient | Recipient information | 137 | 30 | 30 | 197 |
| R04 | transaction_reference | Transaction reference | 137 | 30 | 30 | 197 |
| R05 | qr_code_area | QR code region | 129 | 27 | 28 | 184 |
| R06 | full_slip | Full slip region | 137 | 30 | 30 | 197 |
| **Total** | | | **814** | **177** | **178** | **1,169** |

R05 is absent from 13 slips. These cases require review to distinguish genuinely absent QR codes from missing annotations.

## Data Preparation Workflow

```mermaid
flowchart TD
    A[Collect authentic e-slips] --> B[Assign original slip IDs]
    B --> C[Split by original slip ID]
    C --> D[Annotate six ROIs in Roboflow]
    D --> E[Export COCO JSON and 512 x 512 images]
    E --> F[Generate annotation CSV and metadata]
    F --> G[Validate image paths and bounding boxes]
    G --> H[Crop ROIs using Pillow]
    H --> I[Generate crop metadata]
    I --> J[Quality control and leakage checks]
    J --> K[Future GAN-based detection research]
```

### Preprocessing and annotation

- Bounding boxes were annotated using Roboflow and exported in COCO JSON format.
- Processed images were resized using Stretch to 512 × 512 pixels.
- Bounding boxes are recorded as `x1, y1, x2, y2` in pixel coordinates.
- The current cropping pipeline uses processed images and their matching coordinates.
- Original images are retained separately without resizing or overwriting.
- Crops are saved as PNG files without additional resizing.

## Dataset Directory Structure

The following describes the local research workspace, not a claim that all files are publicly available in this repository.

```text
ESLIP_GAN_DATASET/
├── original/
│   ├── authentic/
│   │   ├── BBL/
│   │   ├── KBANK/
│   │   ├── KTB/
│   │   ├── Mymo/
│   │   ├── SCB/
│   │   └── TTB/
│   └── manipulated/          # Planned; currently empty
├── processed/
│   ├── train/
│   ├── valid/
│   └── test/
├── splits/
│   ├── train.txt
│   ├── validation.txt
│   └── test.txt
├── crops/
│   ├── train/authentic/
│   │   ├── R01_amount/
│   │   ├── R02_datetime/
│   │   ├── R03_recipient/
│   │   ├── R04_transaction_reference/
│   │   ├── R05_qr_code_area/
│   │   └── R06_full_slip/
│   ├── valid/authentic/      # Same ROI structure
│   └── test/authentic/       # Same ROI structure
├── annotations.xlsx.csv
├── annotations_original.csv
├── annotations_processed.csv
├── metadata.xlsx
├── crops_metadata.csv
├── create_metadata.py
├── check_dataset.py
├── convert_coordinates.py
├── prepare_processed.py
├── verify_bbox.py
└── crop_regions.py
```

## Annotation and Metadata

| File | Purpose |
| --- | --- |
| `annotations.xlsx.csv` | Initial bounding box annotations exported from Roboflow |
| `annotations_original.csv` | Coordinates mapped to original image dimensions |
| `annotations_processed.csv` | Bounding boxes and paths for processed images used in cropping |
| `metadata.xlsx` | Slip-level metadata (197 records) |
| `crops_metadata.csv` | Region-level metadata (1,169 records) |

**Annotation schema:** `slip_id`, `image_path`, `bank`, `label`, `split`, `region_id`, `region_name`, `image_width`, `image_height`, `x1`, `y1`, `x2`, `y2`, `has_qr`.

**Slip metadata schema:** `image_path`, `slip_id`, `bank`, `label`, `split`.

**Crop metadata schema:** `slip_id`, `bank`, `label`, `split`, `region_id`, `region_name`, `image_path`, `source_image_path`, `crop_width`, `crop_height`, `has_qr`.

The label column supports `authentic` and `manipulated`; all current samples are authentic.

## Data Leakage Prevention and Validation

- Assign splits at the original slip level before region extraction.
- Preserve the original slip ID in every derived crop.
- Verify that no slip ID appears in multiple splits.
- Validate image availability, dimensions, and bounding box boundaries.
- Review duplicate or highly similar samples across splits before model evaluation.

Previous validation reported 1,169 readable crop files, no size mismatches, no out-of-bounds bounding boxes, and no original slip ID shared across splits. One pixel-identical recipient crop pair across splits requires further review. These checks reduce leakage risk but do not establish that every possible form of leakage has been eliminated.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Python | Data preparation and validation |
| Roboflow | ROI annotation and image preprocessing |
| Pandas | CSV and metadata processing |
| Pillow | Image cropping and validation |
| openpyxl | Excel metadata export |
| COCO JSON | Annotation exchange format |
| VS Code | Development environment |

## Research Roadmap

- [x] Authentic slip collection and unique ID assignment
- [x] Slip-level dataset splitting
- [x] ROI annotation and preprocessing
- [x] Region cropping and metadata generation
- [x] Structural dataset validation
- [ ] Final visual quality review and duplicate investigation
- [ ] Resolve outstanding metadata path inconsistencies
- [ ] Prepare authorized manipulated research data
- [ ] GAN architecture selection and model development
- [ ] Training, validation, and independent test evaluation

## Data Privacy and Responsible Use

This project is intended for academic research on payment slip forgery detection. Authentic slips and cropped regions may contain personal information and financial transaction details. Raw images, QR codes, transaction identifiers, and sensitive metadata should not be published without appropriate authorization and effective de-identification.

Dataset statistics describe the local research collection. They do not imply that the underlying data is publicly available. No trained model or detection performance metrics are claimed at this stage.
