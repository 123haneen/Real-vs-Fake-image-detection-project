# Fake vs Real Image Classification

## Project Overview
This project is a Computer Vision and Deep Learning project for classifying images as Real or Fake using CNN and Transfer Learning.

---

## Dataset
- Dataset Name: RVF10K
- Number of Images: 10,000+
- Classes:
  - Real
  - Fake

---

## Preprocessing
The following preprocessing techniques were applied:

- Image resizing to 224x224
- Pixel normalization
- Data augmentation:
  - Rotation
  - Horizontal Flip
  - Zoom
  - Brightness adjustment
- Train / Validation / Test split
- Corrupted image checking
- Class distribution analysis

---

## Models Used

### 1. CNN From Scratch
Custom CNN architecture using:
- Conv2D
- MaxPooling
- BatchNormalization
- Dense Layers
- Dropout

### 2. Transfer Learning
Using MobileNetV2 with:
- Custom classification head
- Frozen base layers
- Fine tuning

---

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve
- Loss & Accuracy Curves

---

## How to Run

1. Install dependencies:
```bash
pip install -r requirements.txt