# Motorcycle Market Analytics — README

## Overview
This repository contains a concise, reproducible workflow to extract, normalize, explore, and model European motorcycle market data. Notebooks are ordered to reflect the typical end-to-end pipeline from raw tables to analysis and estimation.

## Workflow & Notebooks

1. **`Extract_Text_from_Images.ipynb`**  
   OCR pipeline for converting tabular figures (e.g., PDFs/images) into structured CSV/Parquet.  
   - Cleans headers, fixes merged cells, normalizes number formats, and exports machine-readable tables.

2. **`Final_project_data_structure_mapping.ipynb`**  
   Schema and taxonomy normalization.  
   - Harmonizes country-specific labels to a unified schema (e.g., category/engine-size bins), standardizes brand/model naming, and applies consistent dtypes.

3. **`Germany_df_script.ipynb`**  
   Country-specific ETL for Germany.  
   - Ingests Germany datasets, applies the project mapping rules, resolves duplicates, and outputs a clean country dataframe ready for unification.

4. **`EDA_UK_France_Unified.ipynb`**  
   Exploratory analysis for UK + France under the unified schema.  
   - Merges cleaned country data, computes summary stats, produces diagnostics/plots (by brand, segment, engine size, year), and validates mapping coverage.

5. **`Production_Estimation.ipynb`**  
   Lightweight modeling/estimation.  
   - Builds aggregate indicators and estimation baselines (e.g., trends/seasonality or simple ML) to project production/registrations, with exportable results and figures.

## Getting Started
- Run notebooks in the order above in a Python environment with Jupyter.
- Required libraries typically include: `pandas`, `numpy`, `matplotlib`, `pytesseract`/`tesserocr` (for OCR), and `pdf/image` helpers.  
- Place raw inputs in a `/data/raw` folder; each notebook writes cleaned outputs to `/data/processed`.

## Outputs
- `/data/processed/*.csv|parquet` — cleaned country tables and unified datasets  
- `/figures/*` — EDA and estimation plots  
- `/models/*` (if applicable) — saved estimators or parameters

## Notes
- Keep country ETL logic modular (e.g., Germany in `Germany_df_script.ipynb`) to add new countries with minimal changes.
- Ensure OCR settings (language, DPI) are adjusted to your source documents for best accuracy.
