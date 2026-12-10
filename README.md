# EuroSAT Image Classification with Biophysical Index Stacking

An optimized deep learning and feature engineering pipeline for satellite image classification on the **EuroSAT** dataset. Developed in Google Colab, this project demonstrates how stacking biophysical spectral indices onto satellite imagery enables higher classification accuracy while reducing compute resource requirements.

---

## Overview

Land-use and land-cover (LULC) satellite image classification often incurs high computational costs when processing multi-spectral imagery. This repository introduces an efficient approach by calculating and stacking biophysical indices directly onto the image channels. By enriching the input representation with domain-specific biophysical signals, classification models can achieve superior performance and accuracy while consuming lower compute resources.

### Key Features
- **Biophysical Index Stacking**: Enriches satellite image bands with derived biophysical indices for enhanced feature representation.
- **Compute Efficiency**: Optimized to achieve higher classification accuracy with lower GPU/CPU resource utilization.
- **Google Colab Native**: Built as a self-contained Jupyter Notebook (`EuroSAT_with_biophysical_index_stack.ipynb`) ready for cloud execution.

---

## Repository Structure

```
EuroSAT-Image-Classification/
├── EuroSAT_with_biophysical_index_stack.ipynb
└── README.md
```

| File | Description |
| :--- | :--- |
| `EuroSAT_with_biophysical_index_stack.ipynb` | Core Jupyter Notebook containing data loading, biophysical index stacking logic, model architecture setup, training loops, and accuracy evaluation. |
| `README.md` | Documentation and usage guide for the repository. |

---

## Getting Started

### Prerequisites

To execute the notebook, you will need a Jupyter environment (such as Google Colab) with Python 3 and standard data science / computer vision packages:

- Python 3.x
- Jupyter Notebook / Google Colab
- Data processing libraries (NumPy, Pandas)
- Computer vision and deep learning frameworks (PyTorch / Torchvision or TensorFlow / Keras)

### Usage

1. Open `EuroSAT_with_biophysical_index_stack.ipynb` in Google Colab or your local Jupyter environment.
2. Execute the notebook cells sequentially to:
   - Ingest EuroSAT image patches.
   - Compute and stack biophysical index features onto the image arrays.
   - Train the image classification model.
   - Evaluate classification accuracy and compute performance.

---

## Workflow & Methodology

1. **Data Ingestion**: Loading EuroSAT land-cover satellite patch imagery.
2. **Index Stacking**: Extracting biophysical indices to construct stacked multi-channel feature tensors.
3. **Model Training & Evaluation**: Training classifiers on the index-stacked data to achieve higher accuracy with lower compute overhead.

---

## Repository Information

- **Author / Maintainer**: SheenaAy
- **Repository**: EuroSAT-Image-Classification
- **Primary Language**: Jupyter Notebook (100%)
