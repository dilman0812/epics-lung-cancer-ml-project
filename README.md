# Lung Cancer Prediction using Machine Learning

This repository contains an academic Machine Learning project focused on early-stage lung cancer prediction from CT scan images. The project was developed during my 3rd year as part of the **EPICS program at VIT Bhopal University**, while exploring applied machine learning in the healthcare domain.

> **Project Status**: Academic / Reference Project  
> This project is not actively maintained and is shared for learning and documentation purposes.

---

## Overview

Lung cancer remains one of the leading causes of cancer-related mortality worldwide. Early detection plays a critical role in improving survival rates. This project explores the application of classical and deep learning techniques to assist in lung cancer prediction using CT scan imagery.

The goal of the project was to understand:
- Medical image preprocessing
- Feature extraction techniques
- Comparative performance of multiple ML models
- End-to-end ML workflow from data to inference

---

## Key Features

- CT scan image upload and preprocessing
- Lung cancer prediction with confidence scores
- Comparative evaluation of multiple ML models
- Graphical visualization of prediction confidence

---

## Dataset

The models were trained and evaluated using publicly available lung CT scan datasets sourced from **Kaggle**. The dataset includes labeled lung images suitable for binary classification tasks.

> Note: Dataset licensing and usage follow Kaggle’s public dataset terms.

---

## Tech Stack

**Machine Learning & Backend**
- Python
- TensorFlow, Keras
- Scikit-learn
- OpenCV

**Data Processing & Visualization**
- NumPy
- Matplotlib

**Web Interface (Experimental)**
- Flask

---

## Methodology

### 1. Data Preprocessing
- Image denoising and enhancement using OpenCV filters
- Normalization and resizing of CT scan images

### 2. Feature Extraction
- Lightweight feature extraction using GhostNet
- Manual and automated Region of Interest (ROI) identification

### 3. Modeling
The following models were experimented with:
- Convolutional Neural Networks (CNN)
- Support Vector Machines (SVM)
- Artificial Neural Networks (ANN)
- Random Forest
- XGBoost

Hyperparameter tuning techniques such as Adaptive Firefly Algorithm (AFA) were explored for experimental optimization.

### 4. Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix analysis

---

## Experimental Results

The following results were obtained on the selected dataset during experimentation:

- **SVM**: ~99% accuracy
- **CNN**: ~98% accuracy
- **XGBoost**: ~97% accuracy
- **ANN**: ~58% accuracy (requires further tuning)

> These results are dataset-specific and intended for academic comparison rather than clinical use.

---

## Web Application (Inactive)

An experimental Flask-based web interface was created to allow image uploads and prediction visualization.  
The application was previously deployed on Hugging Face Spaces as part of academic experimentation.

> **Current Status**: Deployment is no longer active and not maintained.

---

## Team

This project was developed collaboratively as part of the EPICS initiative:

- Dilman  
- Aditi  
- Vairag  
- Rachit  

---

## Disclaimer

This project is intended strictly for educational and research purposes.  
It is **not** a medical diagnostic tool and should not be used for clinical decision-making.
