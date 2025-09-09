# CIFAR-10 Object Recognition using ResNet50

This repository contains an end-to-end deep learning pipeline for **image classification on the CIFAR-10 dataset** using **ResNet50** with TensorFlow/Keras.

## 📌 Project Overview
- Download CIFAR-10 dataset from **Kaggle**.
- Data preprocessing (image loading, label encoding, normalization).
- Train/Test split (80/20).
- Implement deep learning models:
  - A simple **Fully Connected Neural Network** (baseline).
  - A **ResNet50-based model** with transfer learning (main).
- Train models and evaluate on CIFAR-10.
- Visualize **loss and accuracy curves**.

---

## ⚙️ Requirements
This project was implemented in **Google Colab**.  
Dependencies:
```bash
pip install tensorflow keras matplotlib pandas scikit-learn kaggle

🚀 Usage
1. Download Dataset

# Install kaggle API
pip install kaggle

# Setup kaggle.json (API key from your Kaggle account)
mkdir -p ~/.kaggle
cp kaggle.json ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json

# Download CIFAR-10 dataset
kaggle competitions download -c cifar-10
unzip cifar-10.zip

2. Run the Notebook

Open the Colab notebook and run all cells:
jupyter notebook notebook.ipynb

📊 Results

Baseline Neural Net (FC layers):

Achieved modest accuracy.

ResNet50 (Transfer Learning):

Improved performance with deeper features.

Plots of training vs validation loss/accuracy included.

Example accuracy/loss plots:
