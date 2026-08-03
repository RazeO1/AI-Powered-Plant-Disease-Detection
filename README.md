# 🌿 Plant Disease Classification using Deep Learning

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge\&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red?style=for-the-badge\&logo=pytorch)
![Torchvision](https://img.shields.io/badge/Torchvision-Transfer%20Learning-orange?style=for-the-badge)
![ResNet34](https://img.shields.io/badge/Model-ResNet34-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

*A deep learning pipeline for automated plant disease classification using transfer learning and computer vision.*

</div>

---

## 📖 Overview

This repository presents a PyTorch-based deep learning pipeline for plant disease classification from leaf images. The project leverages transfer learning with **ResNet34** to build an efficient image classification model capable of recognizing plant diseases from visual symptoms.

The notebook demonstrates a complete machine learning workflow including dataset preparation, preprocessing, model training, validation, evaluation, and inference.

This repository focuses on the **research and model development**. The deployment and web application are maintained separately.

---

## ✨ Features

* Modern PyTorch training pipeline
* Transfer Learning using **ResNet34**
* Configurable training through a centralized configuration class
* GPU/CPU automatic device selection
* Reproducible experiments with fixed random seeds
* Data preprocessing and augmentation
* Training and validation loops
* Model evaluation
* Single-image inference
* Model checkpoint saving

---

## 🛠️ Tech Stack

| Category        | Technologies     |
| --------------- | ---------------- |
| Language        | Python           |
| Framework       | PyTorch          |
| Vision Library  | Torchvision      |
| Data Processing | NumPy, Pandas    |
| Visualization   | Matplotlib       |
| Notebook        | Jupyter Notebook |

---

## 📂 Repository Structure

```text
.
├── notebooks/
│   └── plant-disease-pytorch-modern-pipeline-resnet.ipynb
│
├── models/
│   └── best_model.pth
│
├── results/
│
├── sample_images/
│
├── requirements.txt
│
├── LICENSE
│
└── README.md
```

---

## 🧠 Model

The project uses **ResNet34** as the backbone CNN.

Instead of training from scratch, transfer learning is used to leverage features learned from large-scale image datasets, enabling faster convergence and improved performance on plant disease classification.

---

## ⚙️ Training Pipeline

The workflow consists of:

1. Dataset loading
2. Image preprocessing
3. Data augmentation
4. Training/Validation split
5. Transfer Learning with ResNet34
6. Model optimization
7. Performance evaluation
8. Model checkpoint saving
9. Prediction on unseen images

---

## 📊 Dataset

The model is trained on a publicly available plant disease image dataset containing healthy and diseased leaf images from multiple plant species.

The notebook expects the dataset to be organized into class-wise folders compatible with `torchvision.datasets.ImageFolder`.

Example:

```text
dataset/
│
├── Train/
│   ├── Apple___Healthy
│   ├── Apple___Black_rot
│   ├── Tomato___Early_Blight
│   └── ...
│
└── Validation/
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/<your-username>/Plant-Disease-Classification-Research.git
```

Move into the project

```bash
cd Plant-Disease-Classification-Research
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Notebook

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```text
plant-disease-pytorch-modern-pipeline-resnet.ipynb
```

Run the notebook from top to bottom.

---

## 📈 Results

The notebook includes:

* Training
* Validation
* Model evaluation
* Prediction examples

Additional visualizations such as confusion matrices, accuracy curves, and loss curves can be added to the `results/` directory.

---

## 🔍 Inference

Once trained, the saved model can be loaded to classify unseen plant leaf images.

Typical workflow:

* Load model weights
* Preprocess input image
* Run forward pass
* Predict disease class
* Display prediction

---

## 🌱 Future Improvements

* EfficientNet and ConvNeXt backbones
* Vision Transformer (ViT)
* Mobile deployment
* Quantization for edge devices
* Explainability using Grad-CAM
* Hyperparameter optimization
* ONNX/TensorRT export

---

## 🤝 Applications

* Smart Agriculture
* Precision Farming
* Disease Monitoring
* Crop Health Analysis
* Agricultural Decision Support Systems
* AI-powered Plant Disease Detection

---

## 📜 License

This project is released under the MIT License.

---

## 👨‍💻 Author

**Yash Raj**

AI/ML Researcher | Computer Vision | Deep Learning | PyTorch

If you find this project useful, consider giving the repository a ⭐.
