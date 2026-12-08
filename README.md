# Indian Sign Language Recognition (IndiSignLang)

## Project Overview

Indian Sign Language Recognition is a deep learning project that recognizes Indian Sign Language alphabet gestures from images using a Convolutional Neural Network (CNN).

The project aims to demonstrate how computer vision and deep learning can support communication accessibility for the deaf and hard-of-hearing community in India.

## Project Objectives

- Perform image preprocessing.
- Explore and analyze the image dataset.
- Develop a CNN-based image classification model.
- Recognize Indian Sign Language alphabet gestures.
- Evaluate model performance using classification metrics.
- Predict alphabet signs from individual images.

## Dataset Information

- Total Images: 4,972
- Total Classes: 24
- Image Format: JPG
- Image Size: 128 × 128 × 3 (after preprocessing)
- Classes: A, B, C, D, E, F, G, H, I, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y

Note: The dataset does not contain the J and Z classes.

## Technologies Used

- Python 3.11
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow
- Jupyter Notebook

## Project Workflow

1. Dataset loading and exploration
2. Exploratory Data Analysis (EDA)
3. Image preprocessing
4. Image resizing and normalization
5. Label encoding
6. Training, validation and testing split
7. CNN model development
8. Model training
9. Model evaluation
10. Individual image prediction
11. Model saving

## Model Architecture

The CNN architecture consists of:

- Input layer: 128 × 128 × 3
- Convolutional layer: 32 filters
- Max Pooling layer
- Convolutional layer: 64 filters
- Max Pooling layer
- Convolutional layer: 128 filters
- Max Pooling layer
- Global Average Pooling
- Dense layer: 128 neurons
- Dropout: 0.4
- Output layer: 24 classes with Softmax activation

## Dataset Split

| Dataset | Images |
|---|---:|
| Training | 3,181 |
| Validation | 796 |
| Testing | 995 |
| Total | 4,972 |

## Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 87% |
| Weighted Precision | 87% |
| Weighted Recall | 87% |
| Weighted F1-score | 86% |

The model was evaluated using a classification report and confusion matrix.

## Individual Image Prediction

The trained model accepts an individual sign-language image and predicts its corresponding alphabet class along with a confidence score.

## Project Structure

```text
IndiSignLang/
│
├── dataset/
│   └── Data/
│       ├── A/
│       ├── B/
│       └── ...
│
├── notebooks/
│   └── IndiSignLang.ipynb
│
├── models/
│   ├── best_indisign_model.keras
│   ├── indisign_final_model.keras
│   └── class_names.json
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd IndiSignLang
```

### 2. Create virtual environment

```bash
uv venv --python 3.11
```

### 3. Activate environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
uv pip install -r requirements.txt
```

### 5. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/IndiSignLang.ipynb` and select the project environment as the kernel.

Note: Download and extract the dataset separately into `dataset/Data/` before running the notebook. The trained model files are available in the `models/` directory if included in the repository.

## Future Improvements

- Improve recognition accuracy for challenging alphabet classes.
- Apply data augmentation.
- Experiment with transfer learning architectures.
- Develop a real-time sign recognition application using a webcam.
- Extend recognition beyond alphabet gestures.

## Conclusion

This project demonstrates the application of Convolutional Neural Networks for Indian Sign Language alphabet image classification. The developed model achieved 87% test accuracy across 24 alphabet classes.