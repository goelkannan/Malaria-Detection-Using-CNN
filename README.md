# 🦠 Malaria Detection Using Deep Learning

A deep learning-based approach to automatically detect malaria-infected cells from microscopic images using Convolutional Neural Networks (CNNs).

## 📘 Project Overview

Malaria is a life-threatening disease caused by parasites transmitted through the bites of infected female Anopheles mosquitoes. Accurate and timely diagnosis is crucial for effective treatment and control. This project builds a binary image classification model using CNNs to distinguish between parasitized and uninfected cell images.

## 📁 Repository Structure
├── Malaria_Detection.ipynb # Jupyter notebook with full data pipeline and model
├── README.md # Project documentation
└── datasets/ # (Optional) Folder for malaria cell images

## 🧠 Model Architecture

- Convolutional Neural Network (CNN) built using TensorFlow/Keras
- Typical Layers:
  - Multiple Conv2D + MaxPooling layers
  - Dense + Dropout layers for regularization
  - Final Sigmoid output layer for binary classification

## 📊 Evaluation Metrics

- **Accuracy**
- **Precision, Recall, F1-Score**
- **Confusion Matrix**
- **Training & Validation Curves**

## 🚀 How to Run

   git clone https://github.com/goelkannan/Malaria-Detection-Using-CNN.git
   cd malaria-detection
