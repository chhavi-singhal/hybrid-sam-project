# Lung Segmentation using Hybrid SAM

This repository contains a hybrid implementation of the Segment Anything Model (SAM) for lung segmentation on CT scans and X-rays.

## 🚀 Features
- **Hybrid SAM Architecture:** Uses pre-trained weights with custom fine-tuning.
- **Automated Data Pipeline:** Notebooks automatically download and setup the SIIM-ACR and COVID-19 CT datasets from Kaggle.
- **Pre-trained Weights:** Includes `hybrid_sam_prompted_weights.pth` and `hybrid_sam_phase25_weights.pth` via Git LFS.

## 🛠️ Setup
1. Clone this repo.
2. Ensure you have your `kaggle.json` API token.
3. Run the notebooks; they will handle data downloading and base model (`sam_vit_b_01ec64.pth`) fetching automatically.
