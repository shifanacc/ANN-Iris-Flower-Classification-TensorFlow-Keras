# Iris Flower Classification using Artificial Neural Network (ANN)

## Overview

This project demonstrates the implementation of an Artificial Neural Network (ANN) using TensorFlow/Keras to classify Iris flowers into three species:

- Setosa
- Versicolor
- Virginica

The model is trained using four flower measurements and achieves high classification accuracy through feature scaling, one-hot encoding, and deep learning techniques.

---

## Objective

To develop an Artificial Neural Network (ANN) using TensorFlow/Keras to accurately classify Iris flowers into Setosa, Versicolor, and Virginica based on their flower measurements.

---

## Dataset

- **Dataset:** Iris Dataset
- **Source:** Scikit-Learn (`sklearn.datasets.load_iris`)
- **Samples:** 150
- **Features:** 4
- **Classes:** 3

### Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

---

## Technologies Used

- Python
- TensorFlow
- Keras
- Pandas
- NumPy
- Scikit-Learn
- Joblib
- Jupyter Notebook

---

## Project Workflow

- Import required libraries
- Load the Iris dataset
- Create a DataFrame
- Check null and duplicate values
- Perform Label Encoding and One-Hot Encoding
- Normalize features using StandardScaler
- Split the dataset into training and testing sets
- Build an ANN model
- Train the model
- Evaluate model performance
- Generate predictions
- Calculate Accuracy Score
- Generate Classification Report
- Save the trained model and scaler
- Predict an unseen Iris flower sample

---

## ANN Architecture

| Layer | Neurons | Activation |
|--------|---------|------------|
| Input Layer | 4 Features | - |
| Hidden Layer 1 | 10 | ReLU |
| Hidden Layer 2 | 8 | ReLU |
| Output Layer | 3 | Softmax |

---

## Model Configuration

- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Metric: Accuracy
- Epochs: 50
- Batch Size: 8

---

## Results

- Classification Accuracy: **96.67%**
- Successfully classified all three Iris flower species.
- Generated Classification Report for detailed evaluation.
- Successfully predicted unseen flower samples.

---


## Repository Structure


```
ANN-Iris-Flower-Classification-TensorFlow-Keras/
│
├── Iris Classification.ipynb
├── iris_ann_model.keras
├── scaler.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/ANN-Iris-Flower-Classification-TensorFlow-Keras.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook

```bash
jupyter notebook
```

4. Run all notebook cells.

---

## Conclusion

An Artificial Neural Network (ANN) was successfully developed using TensorFlow/Keras to classify Iris flowers into three species. The model achieved **96.67% accuracy**, demonstrating the effectiveness of deep learning for multiclass classification tasks.

---
