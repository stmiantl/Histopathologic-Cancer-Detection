# 🧬 Histopathologic Cancer Detection — CNN Classification Project

This repository contains my implementation for the **Histopathologic Cancer Detection** task, a binary image classification problem from Kaggle. The goal of the project is to build convolutional neural networks (CNNs) that can identify whether a 96×96 histopathology image patch contains metastatic cancer.

The project follows a full machine-learning workflow: exploratory data analysis (EDA), model development, hyperparameter tuning, evaluation, and submission to the Kaggle competition leaderboard.

---

## 📁 Repository Structure

```
├── notebooks/
│   ├── eda_and_training.ipynb
│   ├── model_results.ipynb
│
├── models/
│   ├── best_model.h5
│
├── submissions/
│   ├── submission.csv
│
├── README.md
```

---

## 📘 Project Overview

This mini-project focuses on detecting cancerous tissue from small image patches extracted from larger digital pathology slides. Each image is labeled either:

- **1** → metastatic cancer present  
- **0** → no cancer present  

The dataset contains **over 220,000 images**, each sized **96×96×3**, stored as `.tif` files.

To keep the analysis computationally manageable, I sampled **5% of the full training set** for EDA and model experimentation, while keeping the distribution roughly **40% positive / 60% negative**.

---

## 🔍 Exploratory Data Analysis (EDA)

Key steps in EDA included:

- Inspecting image dimensions, channels, and file integrity  
- Visualizing cancer vs. non-cancer images  
- Checking class distribution  
- Plotting pixel intensity histograms  
- Verifying missing or corrupted samples  

Data augmentation was applied to improve generalization, including flips, rotations, and zoom transformations.

---

## 🧠 Model Architectures

Three CNN architectures were developed and compared:

### **Model A — Baseline CNN**
A simple architecture with three convolutional layers and a fully connected classifier.

### **Model B — Deeper CNN with Dropout (Final Model)**
A deeper architecture with multiple convolutional layers and dropout for regularization.  
**Best validation performance.**

### **Model C — CNN with Batch Normalization**
Explores normalization-based stabilization. Training was unstable on this dataset subset.

---

## 📊 Results Summary

| Model | Val Accuracy | Val AUC | Notes |
|-------|--------------|---------|-------|
| **A (Baseline)** | ~0.74–0.76 | ~0.82–0.84 | Underfits |
| **B (Deeper + Dropout)** | **~0.82** | **0.89** | Best performance |
| **C (BatchNorm)** | Unstable | <0.75 | Did not converge |

---

## 📝 Kaggle Submission

Final predictions were generated using Model B and saved as `submission.csv`, then uploaded to Kaggle.

---

## 🧩 Conclusion

- Model B achieved the strongest results and was chosen for final submission.  
- Model A lacked capacity, while Model C was unstable due to batch normalization sensitivity.  
- Future improvements include larger training subsets, more tuning, and experimenting with more advanced architectures.

---

## 🚀 How to Run

```bash
git clone https://github.com/yourusername/histopathologic-cancer-detection.git
```

Open the notebook in Colab or Jupyter, load the Kaggle dataset, and run the training pipeline.

---

## 📄 License

This project is for educational purposes as part of a machine learning coursework assignment.
