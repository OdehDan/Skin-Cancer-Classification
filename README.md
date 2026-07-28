# 🩺 Skin Cancer Classification using Deep Learning

A deep learning project that classifies dermoscopic skin lesion images as **Benign** or **Malignant** using transfer learning with multiple state-of-the-art Convolutional Neural Network (CNN) architectures.

## 📌 Project Overview

Early detection of skin cancer significantly improves treatment outcomes. This project investigates the effectiveness of several pretrained CNN models for binary skin cancer classification using dermoscopic images. The models are fine-tuned using transfer learning in PyTorch and evaluated using multiple performance metrics.

---

## 🚀 Features

- Binary classification of skin lesions (Benign vs Malignant)
- Transfer learning using pretrained ImageNet weights
- Data augmentation for improved generalization
- Training, validation, and testing pipeline
- Performance evaluation using:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - ROC-AUC
  - Confusion Matrix
- Comparison of multiple CNN architectures

---

## 🧠 CNN Models Evaluated

- EfficientNet-B3
- ResNet50
- VGG16
- DenseNet169
- MobileNetV2
- InceptionV3
- AlexNet
- SqueezeNet

---

## 📂 Dataset

**Dataset:**
Skin Cancer: Malignant vs Benign (Kaggle)

The notebook downloads the dataset automatically using the Kaggle API.

Dataset structure:

```
skin_cancer/
│
├── train/
│   ├── benign/
│   └── malignant/
│
└── test/
    ├── benign/
    └── malignant/
```

---

## 🛠 Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Kaggle API

---

## ⚙️ Data Preprocessing

The following preprocessing techniques were applied:

- Image resizing (224 × 224)
- Random horizontal flip
- Random vertical flip
- Random rotation
- Color jitter
- Random grayscale augmentation
- Image normalization

---

## 🏋️ Training

- Transfer Learning
- Batch Size: **32**
- Epochs: **10**
- Optimizer: Adam
- Loss Function: Cross-Entropy Loss

---

## 📊 Evaluation Metrics

Each model is evaluated using:

- Classification Report
- Confusion Matrix
- ROC-AUC Score
- Validation Loss
- Test Performance

---

## 📁 Repository Structure

```
.
├── Skin_Cancer_Classification.ipynb
├── README.md
└── requirements.txt (optional)
```

---

## ▶️ Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/Skin-Cancer-Classification.git
```

### 2. Install dependencies

```bash
pip install torch torchvision matplotlib seaborn scikit-learn kaggle tqdm
```

### 3. Configure Kaggle API

Place your `kaggle.json` file inside:

```
~/.kaggle/
```

or allow the notebook to prompt for your Kaggle username and API key.

### 4. Run the notebook

Open:

```
Skin_Cancer_Classification.ipynb
```

and execute all cells.

---

## 🎯 Applications

This project demonstrates the application of deep learning in:

- Medical Image Analysis
- Computer Vision
- Skin Cancer Detection
- Clinical Decision Support
- AI-assisted Healthcare

---

## 📈 Future Improvements

- Vision Transformers (ViT)
- ConvNeXt
- Ensemble Learning
- Explainable AI (Grad-CAM)
- Hyperparameter Optimization
- External Dataset Validation
- Model Deployment using Streamlit or Flask

---

## 👨‍💻 Author

**Daniel Odeh**

Mechatronics Engineering Student | Machine Learning | Computer Vision | Data Science

GitHub: https://github.com/OdehDan

LinkedIn: www.linkedin.com/in/daniel-odeh-ba5157382

---

## 📜 License

This project is intended for educational and research purposes.
