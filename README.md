# AI Manga Splitter

An intelligent manga volume splitter powered by Qwen3-VL that automatically detects chapter boundaries, identifies missing chapters, separates bonus content and credits, and exports individual CBZ files.

## Overview

Traditional manga splitting tools rely on filenames, metadata or OCR. These approaches can struggle with decorative chapter headings, missing metadata and complex manga layouts.

AI Manga Splitter uses a Vision Language Model (VLM) to understand manga pages visually and identify chapter boundaries.

## Features

- Multiple CBZ volume processing
- AI-powered chapter and scene detection
- Automatic missing chapter recovery
- High-resolution chapter verification
- Duplicate and continuation-page filtering
- Table of contents filtering
- Separate extras and credits extraction
- Interactive chapter review and correction
- Save and resume processing
- Lossless CBZ extraction
- Google Colab GPU support
- No paid inference API or API key required

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application |
| Qwen3-VL-8B-Instruct | Visual chapter detection |
| Hugging Face Transformers | Model inference |
| PyTorch | Deep learning framework |
| BitsAndBytes | 4-bit quantization |
| Pillow | Image processing |
| ZIPFile | Lossless CBZ extraction |
| Google Colab | GPU computing |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/keshav0675/AI-Manga-Splitter/blob/main/Manga_Splitter.ipynb)

## System Architecture

CBZ Volumes → Image Extraction → Qwen Vision Analysis → Chapter Detection → Sequence Validation → Missing Chapter Recovery → End-Matter Detection → Human Review → CBZ Export

## Getting Started

1. Open Manga_Splitter.ipynb in Google Colab.
2. Select Runtime → Change runtime type → T4 GPU.
3. Install the required dependencies.
4. Load the Qwen3-VL model.
5. Upload one or multiple CBZ volumes.
6. Run chapter detection and verification.
7. Review and approve the detected chapter boundaries.
8. Export and download the generated ZIP archive.

## Experimental Results

Initial chapter detection benchmark on Veil Volume 1 using the earlier Qwen-based version:

| Metric | Result |
|---|---:|
| Total manga pages | 137 |
| Actual numbered chapters | 14 |
| Correctly detected chapters | 14 |
| False-positive boundaries | 1 |
| Recall | 100% |
| Precision | 93.33% |
| F1-score | 96.55% |

Subsequent versions introduce additional filtering and chapter recovery mechanisms to address observed failure cases.

These results represent a single-volume experiment and do not guarantee equivalent performance across all manga titles.

## Limitations

- Chapters without visible headings may require manual review.
- Vision model predictions may occasionally miss or incorrectly identify chapter boundaries.
- Google Colab GPU availability and runtime limits may vary.
- Live detection performance of the latest version requires further evaluation across different manga titles.

## Future Improvements

- Fully automated chapter sequence validation
- Improved multilingual heading detection
- Support for additional comic archive formats
- Local desktop application
- Larger multi-manga evaluation dataset
- Improved inference speed

## Disclaimer

This project is intended for educational purposes and personal organization of legally obtained manga files. It does not distribute copyrighted manga content.

Users are responsible for complying with applicable copyright laws and model licenses.
