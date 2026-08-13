# Iris Flower Classification Using Perceptron & ANN

## 📌 Project Overview

This project implements both a **Perceptron** and an **Artificial Neural Network (ANN)** to classify Iris flower species using the famous Iris Dataset.

The Iris dataset contains measurements of flower characteristics including:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Using these features, the models learn patterns and classify flowers into one of three species.

This project demonstrates the practical application of **Machine Learning** and **Deep Learning** for Multi-Class Classification using Scikit-Learn and TensorFlow/Keras.

---

## 🎯 Objective

The primary objective of this project is to compare the performance of a traditional Perceptron model and an Artificial Neural Network (ANN) on the Iris dataset.

The project covers:

- Data Exploration
- Feature Scaling
- Label Encoding
- Train-Test Split
- Perceptron Implementation
- ANN Implementation
- Model Training
- Model Evaluation
- Species Prediction

---

## 📊 Dataset

The project uses the **Iris Dataset** available through Seaborn.

### Dataset Source

```python
df = sns.load_dataset("iris")
```

### Dataset Statistics

| Item | Value |
|--------|--------|
| Total Samples | 150 |
| Features | 4 |
| Classes | 3 |

### Features

| Feature |
|----------|
| Sepal Length |
| Sepal Width |
| Petal Length |
| Petal Width |

### Target Classes

```text
Setosa
Versicolor
Virginica
```

---

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- Scikit-Learn
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📈 Exploratory Data Analysis

The dataset was explored using visualizations and statistical analysis.

### Pair Plot

```python
sns.pairplot(df, hue="species")
```

This visualization helps understand the relationships between features and species.

---

## ⚙️ Data Preprocessing

### Label Encoding

The target variable was converted into numerical format using LabelEncoder.

```python
le = LabelEncoder()
y_encoded = le.fit_transform(y)
```

### Feature Scaling

StandardScaler was used to standardize the feature values.

```python
scaler = StandardScaler()

x_train_scaled = scaler.fit_transform(x_train)
x_test_scaled = scaler.transform(x_test)
```

### One-Hot Encoding

For ANN training, labels were converted into categorical format.

```python
y_train_cat = to_categorical(y_train, num_classes=3)
y_test_cat = to_categorical(y_test, num_classes=3)
```

---

## 🧠 Perceptron Model

A Perceptron classifier was implemented using Scikit-Learn.

```python
per = Perceptron(
    max_iter=1000,
    random_state=42
)
```

### Workflow

```text
Input Features
      ↓
Perceptron
      ↓
Class Prediction
```

---

## 🧠 ANN Architecture

The Artificial Neural Network consists of two hidden layers and dropout regularization.

```text
Input Layer (4 Features)
        ↓
Dense (16 Neurons, ReLU)
        ↓
Dropout (0.2)
        ↓
Dense (8 Neurons, ReLU)
        ↓
Dropout (0.2)
        ↓
Dense (3 Neurons, Softmax)
        ↓
Output Layer
```

### Model Summary

| Layer | Purpose |
|---------|---------|
| Dense (16) | Learn feature relationships |
| Dropout (0.2) | Reduce overfitting |
| Dense (8) | Learn higher-level patterns |
| Dropout (0.2) | Additional regularization |
| Dense (3) | Multi-class classification |
| Softmax | Generate class probabilities |

---

## 📈 Model Training

The ANN model was compiled using:

```python
model.compile(
    optimizer="adam",
    loss="categorical_crossentropy",
    metrics=["accuracy"]
)
```

### Training Configuration

- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Metric: Accuracy
- Validation Split Used
- Batch Training

---

## 🔄 Project Workflow

```text
Iris Dataset
      ↓
Data Exploration
      ↓
Label Encoding
      ↓
Train-Test Split
      ↓
Feature Scaling
      ↓
Perceptron Model
      ↓
ANN Model
      ↓
Model Training
      ↓
Evaluation
      ↓
Species Prediction
```

---

## 📊 Model Evaluation

The models were evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

Training history was visualized using:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss

---

## 💡 Key Learning Outcomes

Through this project, I practiced:

- Machine Learning Fundamentals
- Perceptron Algorithm
- Artificial Neural Networks
- Deep Learning Basics
- Multi-Class Classification
- Feature Scaling
- Label Encoding
- One-Hot Encoding
- Softmax Activation
- TensorFlow/Keras
- Model Evaluation Techniques

---

## 📁 Project Structure

```text
Iris-Flower-Classification-Using-ANN/
│
├── Iris_ANN_PROJECT.ipynb
└── README.md
```

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/Iris-Flower-Classification-Using-ANN.git
```

### Install Dependencies

```bash
pip install tensorflow scikit-learn pandas numpy matplotlib seaborn
```

### Open Notebook

```text
Iris_ANN_PROJECT.ipynb
```

### Run the Project

1. Load the Iris dataset
2. Explore the data
3. Encode labels
4. Scale features
5. Train Perceptron model
6. Train ANN model
7. Evaluate performance
8. Predict flower species

---

## 📌 Conclusion

This project demonstrates the implementation of both a Perceptron and an Artificial Neural Network (ANN) for Iris flower classification.

By applying feature scaling, label encoding, dropout regularization, and softmax classification, the ANN successfully learns patterns from flower measurements and accurately predicts the species of Iris flowers.

The project provides practical experience in Machine Learning, Deep Learning, and Multi-Class Classification using TensorFlow/Keras.

---

## 👨‍💻 Author

**Hiren Vaghela**

M.Sc. CA & IT | Data Science Enthusiast

### Skills Demonstrated

`Python` `TensorFlow` `Keras` `ANN` `Perceptron` `Deep Learning` `Classification` `Machine Learning` `Softmax` `Scikit-Learn` `Seaborn` `NumPy`
