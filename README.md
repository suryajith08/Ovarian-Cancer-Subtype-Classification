# A Dual-Branch Neural Network for Automated Subtype Classification of Ovarian Cancer Using Histopathological Images

## Overview

Ovarian cancer is one of the leading causes of cancer-related deaths among women worldwide. Accurate subtype classification is essential for diagnosis, treatment planning, and prognosis.

This project presents a Dual-Branch Neural Network architecture designed for automated ovarian cancer subtype classification using histopathological images. The model learns complementary feature representations through two parallel branches and improves classification performance compared to conventional single-branch architectures.

## Objectives

- Automate ovarian cancer subtype classification
- Reduce dependency on manual histopathological analysis
- Improve diagnostic accuracy using deep learning
- Extract robust features from histopathological images
- Compare model performance using evaluation metrics

## Dataset

The project uses histopathological ovarian cancer image datasets containing multiple ovarian cancer subtypes.

### Classes

- High Grade Serous Carcinoma (HGSC)
- Endometrioid Carcinoma (EC)
- Clear Cell Carcinoma (CC)
- Mucinous Carcinoma (MC)
- Low Grade Serous Carcinoma (LGSC)

## Methodology

1. Image Collection
2. Image Preprocessing
3. Data Augmentation
4. Feature Extraction
5. Dual-Branch Neural Network Training
6. Classification
7. Performance Evaluation

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Scikit-Learn
- Google Colab

## Model Architecture

The proposed architecture consists of:

- Branch 1: Local Feature Extraction
- Branch 2: Global Feature Extraction
- Feature Fusion Layer
- Dense Classification Layers
- Softmax Output Layer

## Performance Metrics

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
