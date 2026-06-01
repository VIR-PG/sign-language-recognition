# Sign Language Recognition using CNN

A deep learning project that classifies American Sign Language (ASL) hand signs from grayscale images using a Convolutional Neural Network (CNN) built with TensorFlow/Keras.

Built as a final project for the **Voice and Image Recognition (VIR)** course — Master of Science in Information Technology, President University.

---

## Overview

This project trains a CNN model to recognize **24 ASL alphabet letters** (A–Y, excluding J and Z which require motion) from 28×28 pixel grayscale images. The model achieves strong classification performance across all 24 classes using data augmentation and regularization techniques.

---

## Dataset

**Sign Language MNIST** — available on Kaggle:
[https://www.kaggle.com/datasets/datamunge/sign-language-mnist](https://www.kaggle.com/datasets/datamunge/sign-language-mnist)

| Split | Samples |
|-------|---------|
| Training | 27,455 images |
| Testing | 7,172 images |

- **Format:** CSV files where each row is a flattened 28×28 grayscale image (784 pixel values) with a label column
- **Classes:** 24 letters (A–Y, no J or Z)
- **Image size:** 28 × 28 pixels, grayscale

> The dataset files (`sign_mnist_train.csv` and `sign_mnist_test.csv`) are not included in this repository. Please download them directly from Kaggle and upload them when prompted in the notebook.

---

## Model Architecture

A sequential CNN with the following structure:

| Block | Layers |
|-------|--------|
| Block 1 | Conv2D(32) → BatchNorm → Conv2D(32) → BatchNorm → MaxPool → Dropout(0.25) |
| Block 2 | Conv2D(64) → BatchNorm → Conv2D(64) → BatchNorm → MaxPool → Dropout(0.25) |
| Block 3 | Conv2D(128) → BatchNorm → MaxPool → Dropout(0.25) |
| Classifier | Flatten → Dense(256) → BatchNorm → Dropout(0.5) → Dense(128) → BatchNorm → Dropout(0.5) → Dense(24, softmax) |

- **Optimizer:** Adam
- **Loss:** Categorical Crossentropy
- **Callbacks:** EarlyStopping (patience=10), ReduceLROnPlateau (patience=3)

---

## Data Augmentation

To improve generalization, the following augmentations were applied during training:

- Rotation: ±10°
- Width/Height shift: 10%
- Zoom: 10%
- Shear: 10%

---

## Results

| Metric | Value |
|--------|-------|
| Training Accuracy | See notebook output |
| Validation Accuracy | See notebook output |
| Test Accuracy | See notebook output |

> Full results including confusion matrix, classification report, and misclassification analysis are available in the notebook.

---

## Project Structure

```
sign-language-recognition/
│
├── Sign_Language_Recognition_Final.ipynb   # Main notebook
├── requirements.txt                        # Python dependencies
└── README.md                               # This file
```

---

## How to Run

This notebook is designed to run on **Google Colab**.

1. Open the notebook in Google Colab
2. Download the dataset from Kaggle (link above)
3. When prompted by the notebook, upload `sign_mnist_train.csv` and `sign_mnist_test.csv`
4. Run all cells sequentially

> A GPU runtime is recommended. In Colab: `Runtime` → `Change runtime type` → `T4 GPU`

---

## Dependencies

See `requirements.txt` for the full list. Key libraries:

- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib, Seaborn
- Scikit-learn
- Gradio (for the demo interface)

---

## Author

Ariantika P. Permana PG
Febryantika R. Permana PG
Master of Science in Information Technology
President University, Indonesia
