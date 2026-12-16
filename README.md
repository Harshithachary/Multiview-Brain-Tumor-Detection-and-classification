# Brain MRI Multi-View Research Platform (`mvb`)

[![Research Prototype](https://img.shields.io/badge/Status-Research_Prototype-blue.svg)](https://github.com)
[![Framework](https://img.shields.io/badge/Frontend-Next.js_15-black.svg)](https://nextjs.org)
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688.svg)](https://fastapi.tiangolo.com)
[![Model](https://img.shields.io/badge/Models-TensorFlow_2_Keras-FF6F00.svg)](https://tensorflow.org)

## Project Purpose

The **Brain MRI Multi-View Research Platform** (`mvb`) is a research-oriented AI platform engineered for analyzing brain Magnetic Resonance Imaging (MRI) scans across multiple acquisition planes (Axial, Coronal, and Sagittal). Utilizing two pre-trained EfficientNet-B0 deep learning models, the platform performs independent view detection and tumor classification on 1 to 3 uploaded scans while summarizing cross-image prediction agreement.

---

## Medical & Research Disclaimer

> **IMPORTANT MEDICAL NOTICE:**
>
> **This is a research prototype and is not a medical diagnostic system. Predictions should not be used as a substitute for evaluation by a qualified medical professional.**

---

## Scientific Limitations & Patient Fusion Policy

- **BRISC Dataset Metadata Constraints**: The BRISC dataset does not provide patient identification numbers (Patient IDs) that link multi-view image slices to specific individuals.
- **Independent Scan Processing**: Uploaded images cannot be scientifically confirmed as originating from the same physical patient.
- **No Diagnostic Fusion**: Majority voting across uploaded scans is **never** termed a "patient-level diagnosis".
- **Standardized Terminology**: When multiple images are analyzed, agreement metrics are strictly labeled as:
  > *"Prediction agreement across uploaded images"*

---

## System Architecture

The repository is organized into a clean micro-service layout separating frontend UI, backend inference API, pretrained model artifacts, research documentation, and evaluation assets.

```
mvb/
├── frontend/             # Next.js 15, TypeScript, Tailwind CSS
├── backend/              # Python FastAPI, TensorFlow/Keras inference engine
│   ├── app/
│   │   ├── config.py         # Global settings & disclaimer strings
│   │   ├── schemas.py        # Pydantic JSON response schemas
│   │   ├── preprocessing.py  # 512x512 float32 [0-255] grayscale-3ch pipeline
│   │   ├── inference.py      # TensorFlow inference engine & batch analyzer
│   │   └── main.py           # FastAPI app & POST /api/analyze endpoint
│   └── requirements.txt
├── models/               # Pretrained .keras model storage
│   └── README.md
├── research/             # Research evaluation scripts, notebooks, & results
│   ├── evaluation/
│   ├── notebooks/
│   └── results/
├── docs/                 # Detailed system & scientific documentation
│   ├── architecture.md
│   ├── models.md
│   ├── dataset.md
│   ├── scientific_limitations.md
│   └── api_design.md
└── README.md
```

---

## Model Roles & Input Specifications

Both models are treated as **finalized, pretrained Keras artifacts**. No weights are retrained or modified during application execution.

### 1. MRI View Detector (`view_detector_512_b0_best.keras`)
- **Input**: `512 × 512 × 3` grayscale-replicated tensor, `float32`, pixel values in `[0, 255]`
- **Classes**: `['Axial', 'Coronal', 'Sagittal']`
- **Role**: Automatically detects the acquisition plane of each MRI slice.

### 2. Multi-View Tumor Classifier (`multiview_tumor_512_b0_finetuned_best.keras`)
- **Input**: `512 × 512 × 3` grayscale-replicated tensor, `float32`, pixel values in `[0, 255]`
- **Classes**: `['Glioma', 'Meningioma', 'No Tumor', 'Pituitary']`
- **Role**: Predicts pathological tumor presence and category.

---

## Input & Output Specification

### Input
- Upload count: 1 to 3 MRI images (`.png`, `.jpg`, `.jpeg`, `.dcm`, `.tif`)

### Endpoint: `POST /api/analyze`
Returns structured JSON containing:
- `number_of_images`: Integer count (1–3)
- `individual_results`: Per-image object containing `detected_view`, `view_confidence`, `tumor_prediction`, `tumor_confidence`, and full probability dictionaries.
- `detected_views`, `present_views`, `missing_views`, `duplicate_views`: Categorized plane inventory.
- `predictions`: List of predictions per image in order.
- `agreement_count`, `agreement_percentage`, `all_predictions_agree`: Multi-scan consensus statistics.
- `medical_disclaimer` & `scientific_limitation`: Mandatory compliance statements.

---

## Development Roadmap

- [x] **Phase 1: Project Foundation**
  - [x] Scaffolding directory hierarchy (`frontend/`, `backend/`, `models/`, `research/`, `docs/`)
  - [x] FastAPI backend architecture, preprocessing pipeline, and mock-safe inference service
  - [x] Next.js 15 + TypeScript + Tailwind CSS initial foundation
  - [x] System, API, dataset, and scientific limitation documentation
- [ ] **Phase 2: Model Artifact Deployment**
  - [ ] Copy finalized `.keras` model files into `models/` directory
- [ ] **Phase 3: Frontend Interface & Visualization**
  - [ ] Build interactive 1–3 MRI upload component
  - [ ] Implement dual-confidence gauges and multi-view plane comparison cards
- [ ] **Phase 4: Research Benchmarking**
  - [ ] Add evaluation notebooks and performance confusion matrices under `research/`

---

## Model Artifact Status Check

| Model Artifact File | Purpose | Location | Status |
| :--- | :--- | :--- | :--- |
| `view_detector_512_b0_best.keras` | MRI View Classification | `models/` | **Requires Placement** |
| `multiview_tumor_512_b0_finetuned_best.keras` | Tumor Type Classification | `models/` | **Requires Placement** |
