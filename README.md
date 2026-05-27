# cnn-cifar10-attention-comparison
Comparison between a Simple CNN and a CNN with Spatial Attention on the CIFAR-10 dataset, including training, evaluation, and image-level prediction.
---
# CNN vs CNN with Spatial Attention (CIFAR-10)

## 📌 Project Overview
This project compares a **Simple Convolutional Neural Network (CNN)** with a **CNN enhanced with Spatial Attention** for image classification using the **CIFAR-10 dataset**.

The goal is to analyze how spatial attention improves feature learning and classification performance compared to a baseline CNN model.

---

## 📊 Dataset
We use the **CIFAR-10 dataset**, which contains:
- 60,000 color images (32x32)
- 10 classes:
  - airplane
  - automobile
  - bird
  - cat
  - deer
  - dog
  - frog
  - horse
  - ship
  - truck

---

## 🧠 Models

### 1. Simple CNN
A basic convolutional neural network with:
- 3 Conv layers
- MaxPooling layers
- Fully connected layers
- Softmax output (10 classes)

---

### 2. CNN with Spatial Attention
An improved CNN that includes:
- Convolutional feature extraction
- Spatial attention mechanism (1x1 conv + sigmoid mask)
- Feature weighting before classification

This helps the model focus on the most important regions in the image.

---

## ⚙️ Training Details
- Optimizer: Adam
- Loss function: Categorical Crossentropy
- Epochs: 50
- Batch size: 64
- Evaluation: Accuracy & Loss on test set

---

## 📈 Results
The models are compared using:
- Training accuracy
- Validation accuracy
- Training loss
- Validation loss

Visualization graphs are generated using Matplotlib.

---

## 🖼️ Prediction
The trained models are saved and used to predict new images.

Features:
- Load saved models (`.h5`)
- Preprocess input images (resize to 32x32)
- Predict class probabilities
- Display image with predictions

---

## 📂 Project Structure
cnn_project/
│── train.py
│── test_data
│── simple_cnn.h5
│── attention_cnn.h5


