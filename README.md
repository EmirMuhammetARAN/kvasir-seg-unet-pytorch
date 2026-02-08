# Kvasir-SEG Polyp Segmentation with U-Net

Medical image segmentation for gastrointestinal polyps using U-Net architecture with ResNet18 encoder.

## 📊 Results

| Metric | Value |
|--------|-------|
| Dataset | Kvasir-SEG (1000 images) |
| Model | U-Net (ResNet18 encoder) |
| Test IoU | 72% |
| Epochs | 20 |

## 📸 Sample Predictions

| Input | Ground Truth | Prediction |
|-------|--------------|------------|
| Colonoscopy image | Expert annotation | Model output |

## 🛠️ Tech Stack

- **Model:** U-Net with ResNet18 encoder (segmentation_models_pytorch)
- **Loss:** BCE + Dice Loss
- **Optimizer:** Adam (lr=1e-4)
- **Scheduler:** CosineAnnealingLR
- **Training:** Mixed Precision (AMP)

## 📁 Dataset

**Kvasir-SEG:** [https://datasets.simula.no/kvasir-seg/](https://datasets.simula.no/kvasir-seg/)

- 1000 polyp images with ground truth masks
- Resolution: Variable (resized to 256x256)

## 🚀 Usage

1. Download the dataset from the link above
2. Extract images to `images/` and masks to `masks/`
3. Run the notebook

## 📦 Requirements

torch torchvision segmentation-models-pytorch tqdm matplotlib

## 👤 Author

Emir - 2026