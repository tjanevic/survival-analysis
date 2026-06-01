---
name: document-reading
description: Use when reading, extracting, or processing documents — PDF, Word, Excel, CSV, or plain text
---

## Overview

Python-based document processing patterns. Use these for reading and extracting content from files.

## PDF Reading

### pdfplumber — best for structured text and tables
```python
import pdfplumber

# All text
with pdfplumber.open("document.pdf") as pdf:
    full_text = "\n".join(page.extract_text() or "" for page in pdf.pages)

# Tables (returns list of lists)
with pdfplumber.open("document.pdf") as pdf:
    for page in pdf.pages:
        for table in page.extract_tables():
            for row in table:
                print(row)
```

### pypdf — best for metadata and simple extraction
```python
from pypdf import PdfReader

reader = PdfReader("document.pdf")
metadata = reader.metadata
text = "\n".join(page.extract_text() for page in reader.pages)
```

## Word Documents
```python
from docx import Document

doc = Document("file.docx")

# Paragraphs
text = "\n".join(p.text for p in doc.paragraphs if p.text.strip())

# Tables
for table in doc.tables:
    for row in table.rows:
        cells = [cell.text.strip() for cell in row.cells]
        print(cells)

# Headings
headings = [p.text for p in doc.paragraphs if p.style.name.startswith("Heading")]
```

## Excel
```python
import pandas as pd

# Single sheet
df = pd.read_excel("file.xlsx")

# All sheets
sheets = pd.read_excel("file.xlsx", sheet_name=None)  # dict of DataFrames
for name, df in sheets.items():
    print(f"{name}: {df.shape}")
```

## CSV
```python
import pandas as pd

df = pd.read_csv("file.csv")
# With encoding fallback
try:
    df = pd.read_csv("file.csv", encoding="utf-8")
except UnicodeDecodeError:
    df = pd.read_csv("file.csv", encoding="latin-1")
```

## Batch Processing
```python
from pathlib import Path
import pdfplumber

def read_pdf(path: Path) -> str:
    with pdfplumber.open(path) as pdf:
        pages = [page.extract_text() or "" for page in pdf.pages]
    return "\n\n".join(p for p in pages if p.strip())

docs_dir = Path("documents")
results = {p.stem: read_pdf(p) for p in docs_dir.glob("*.pdf")}
```

## Handling Scanned / Image PDFs

If `extract_text()` returns empty strings, the PDF is image-based and needs OCR:
```python
# Option 1: pytesseract (requires Tesseract installed)
from pdf2image import convert_from_path
import pytesseract

images = convert_from_path("scanned.pdf")
text = "\n".join(pytesseract.image_to_string(img) for img in images)

# Option 2: pymupdf (faster, built-in OCR via Tesseract)
import fitz  # pymupdf
doc = fitz.open("scanned.pdf")
text = "\n".join(page.get_text() for page in doc)
```

## Required Packages

```bash
pip install pdfplumber pypdf python-docx pandas openpyxl
# For OCR: pip install pdf2image pytesseract pymupdf
```

| Package | Use for |
|---------|---------|
| `pdfplumber` | PDF text + table extraction |
| `pypdf` | PDF metadata + simple text |
| `python-docx` | Word (.docx) documents |
| `pandas` | CSV and Excel |
| `openpyxl` | Excel (.xlsx) engine for pandas |
| `pymupdf` (fitz) | Fast PDF + OCR fallback |
