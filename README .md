# 🩺 Skin Cancer Detection Using Deep Learning

A deep learning-based image classification project that analyses dermoscopic skin-lesion images and classifies them into **Benign** or **Malignant** categories using Convolutional Neural Networks and Transfer Learning.

---

## 📌 Project Overview

Skin cancer is one of the major health concerns worldwide. Early identification of potentially malignant skin lesions is important for timely medical evaluation.

This project explores deep learning techniques for automated skin-lesion image classification. It uses a MobileNetV2-based transfer learning approach to extract visual features and classify dermoscopic images into two categories.

The project also explores image enhancement, preprocessing and data augmentation techniques to improve image quality and model generalization.

> ⚠️ **Disclaimer:** This is an academic project developed for learning and experimentation. It is not a clinically validated medical diagnostic tool and cannot replace professional medical assessment.

---

## 🎯 Objectives

- Develop a deep learning model for binary skin-lesion classification.
- Apply transfer learning using pretrained CNN architectures.
- Improve image consistency through preprocessing and augmentation.
- Compare different image resolutions and dropout configurations.
- Evaluate model performance using standard classification metrics.

---

## 📂 Dataset

The project uses a Kaggle Skin Data collection derived from the **ISIC 2018 skin-lesion dataset**.

| Dataset Details | Information |
|---|---:|
| Total Images | Approximately 3,533 |
| Benign Images | 1,760 |
| Malignant Images | 1,773 |
| Training Split | 80% |
| Validation Split | 20% |
| Classification | Binary |

### Dataset Structure

```text
Skin_Data/
│
├── Benign/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
│
└── Malignant/
    ├── image1.jpg
    ├── image2.jpg
    └── ...
```

**Dataset Resources:**
- [ISIC Challenge Data Portal](https://challenge.isic-archive.com/data/)
- [Kaggle Datasets](https://www.kaggle.com/datasets)

The dataset is not included in this repository and must be downloaded separately.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| TensorFlow | Deep learning framework |
| Keras | Neural network implementation |
| MobileNetV2 | Transfer learning and feature extraction |
| OpenCV | Image processing |
| NumPy | Numerical computations |
| Matplotlib | Training visualization |
| Seaborn | Confusion matrix visualization |
| Scikit-learn | Model evaluation |
| Google Colab | Model training and experimentation |

---

## ⚙️ Project Methodology

The project follows a sequence of image-processing and deep-learning operations.

### 1. Dataset Preparation

- Download and extract the dermoscopic image dataset.
- Organize images into Benign and Malignant categories.
- Divide the dataset into training and validation subsets.

### 2. Image Preprocessing

The following preprocessing operations are explored:

- **Resizing:** Images are resized to a consistent input resolution.
- **Normalization:** Pixel values are scaled from 0–255 to 0–1.
- **Data Augmentation:** Rotation, zoom and horizontal flipping are applied to introduce image variations and help reduce overfitting.

### 3. Transfer Learning

MobileNetV2 pretrained on ImageNet is used as the feature extraction backbone.

The pretrained classification head is removed and replaced with custom classification layers for the binary skin-lesion classification task.

### 4. Model Training

The model is trained using the Adam optimizer and categorical cross-entropy loss function.

Different configurations are explored by changing input image resolution and dropout regularization.

### 5. Model Evaluation

The trained models are evaluated using accuracy, precision, recall, F1-score and confusion matrices.

---

## 🧪 Experimental Configurations

Two experimental configurations are described in the project report.

| Parameters | Methodology 1 | Methodology 2 |
|---|---:|---:|
| Architecture | MobileNetV2 | MobileNetV2 |
| Input Resolution | 224 × 224 | 128 × 128 |
| Dropout Rate | 0.3 | 0.6 |
| Optimizer | Adam | Adam |
| Learning Rate | 0.0002 | 0.0001 |
| Epochs | 100 | 100 |
| Batch Size | 16 | 16 |
| Training Split | 80% | 80% |
| Validation Split | 20% | 20% |

These experiments explore the trade-off between image resolution, computational requirements and model regularization.

---

## 📊 Evaluation Metrics

The project uses the following metrics to evaluate classification performance:

- **Accuracy:** Overall percentage of correctly classified images.
- **Precision:** Measures how many images predicted as malignant are actually malignant.
- **Recall:** Measures how many actual malignant images are correctly identified.
- **F1-score:** Harmonic mean of precision and recall.
- **Confusion Matrix:** Displays correct and incorrect predictions for both classes.

Training and validation accuracy and loss curves are also used to understand model learning and potential overfitting.

### Reported Experimental Results

The detailed experimental sections of the project report describe validation accuracy figures of approximately 84.5% for Methodology 1 and 85.8% for Methodology 2.

**Note:** The report contains inconsistent accuracy values in its overall comparison section. These figures should therefore be treated as reported experimental results rather than independently verified final performance.

---

## ✨ Image Enhancement Exploration

The project report also explores ESRGAN (Enhanced Super-Resolution Generative Adversarial Network) as an image-enhancement concept.

The objective is to improve lesion image clarity and make visual details such as texture and boundaries easier to distinguish.

This is an exploratory methodology described in the report, not a claim of a fully implemented or independently evaluated ESRGAN pipeline.

---

## 🚀 Running the Project

The notebook is designed to run using Google Colab.

### Step 1: Clone the Repository

```bash
git clone https://github.com/sathwik2006-i/Skin_cancer_detection.git

cd Skin_cancer_detection
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Open the Notebook

Open the following notebook:

```text
notebooks/skin_cancer_detection.ipynb
```

You can upload it to [Google Colab](https://colab.research.google.com/).

### Step 4: Prepare the Dataset

Download the dataset and prepare the folder structure described above.

Upload the dataset ZIP when prompted by the notebook.

### Step 5: Execute the Notebook

Run the notebook cells in sequence to execute dataset preparation, training and evaluation.

---

## 📁 Repository Structure

```text
Skin_cancer_detection/
│
├── notebooks/
│   └── skin_cancer_detection.ipynb
│
├── results/
│   ├── report_figures/
│   ├── reported_metrics.csv
│   └── README.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

**Implementation note:** The current notebook in this repository does not yet fully reproduce the MobileNetV2 experiments described in the project report. The methodology and experimental configurations above document the report; the notebook requires alignment before it can be considered a complete reproduction.

---

## 🔮 Future Improvements

- Expand the dataset with more diverse skin-lesion images.
- Explore multiclass skin-lesion classification.
- Experiment with architectures such as ResNet50 and InceptionV3.
- Investigate lesion segmentation using U-Net.
- Explore explainable AI techniques to understand model predictions.
- Evaluate model generalization using independent datasets.
- Develop a user-friendly interface for image-based experimentation.

---

## 👨‍💻 Author

**Sathwik Immadi**

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Machine Learning

- GitHub: [sathwik2006-i](https://github.com/sathwik2006-i)

---

⭐ If you find this project interesting, feel free to explore the repository and its methodology.
