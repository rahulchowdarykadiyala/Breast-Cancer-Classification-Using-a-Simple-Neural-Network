# Breast Cancer Classification Using a Simple Neural Network

## 1. Introduction
Breast Cancer Classification is a Machine Learning project that uses a simple Artificial Neural Network (ANN) to classify breast tumors into two categories: Benign and Malignant.

## 2. Objective
The main objective is to develop a Neural Network model that learns from tumor measurement data and predicts whether a tumor is benign or malignant.

## 3. Technologies Used
- Python
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Google Colab

## 4. Dataset
The project uses the built-in Breast Cancer Wisconsin dataset from Scikit-learn.

- Total samples: 569
- Input features: 30
- Output classes: Benign and Malignant

## 5. Methodology
1. Imported the required Python libraries.
2. Loaded the breast cancer dataset.
3. Divided the dataset into training (80%) and testing (20%).
4. Standardized the input features.
5. Created a Neural Network with two hidden layers.
6. Compiled the model using Adam optimizer and Binary Crossentropy loss.
7. Trained the model for 20 epochs.
8. Evaluated model performance.
9. Predicted tumor classifications.

## 6. Neural Network Architecture
- Input layer: 30 features
- Hidden layer 1: 16 neurons (ReLU)
- Hidden layer 2: 8 neurons (ReLU)
- Output layer: 1 neuron (Sigmoid)

## 7. Evaluation
The model was evaluated using test data. Accuracy was calculated to measure classification performance.

**Test Accuracy:** [Insert your actual Step 8 accuracy here]

## 8. Conclusion
This project demonstrates how a simple Artificial Neural Network can be used for binary classification. It provides practical experience in data preprocessing, Neural Network development, model training, and evaluation.

**Note:** This project is for educational purposes and is not intended for medical diagnosis.
