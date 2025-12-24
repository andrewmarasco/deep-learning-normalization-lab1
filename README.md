# Deep Learning with Normalization & Regularization

Thanks for reading!

This project demonstrates the use of normalization and regularization techniques for deep learning, which improve the model's training stability, reduce overfitting, and enhance generalization performance. The work was completed as part of a hands-on lab focused on building and evaluating neural networks using TensorFlow/Keras.

The task exemplifies a binary classification problem and it uses scikit-learn's Breast Cancer dataset.

---

##  Objectives

- Build a baseline neural network for binary classification
- Apply **feature scaling** to input data
- Integrate **Batch Normalization** to stabilize training
- Add **L2 regularization** and **Dropout** to reduce overfitting
- Compare training, validation, and test performance
- Visualize learning curves to assess generalization

---

## Techniques Covered

- Feature Scaling (`StandardScaler`)
- Dense Neural Networks (Keras Sequential API)
- Batch Normalization
- L2 (weight decay) Regularization
- Dropout Regularization
- Model evaluation using training, validation, and test sets

---

## Dataset

- **Breast Cancer Wisconsin Dataset**
- Source: `sklearn.datasets.load_breast_cancer`
- Samples: 569
- Features: 30 numeric features
- Target: Binary classification (malignant vs benign)

---

## Project Workflow

1. **Data Loading & Preprocessing**
   - Split data into training, validation, and test sets
   - Apply feature scaling using training data only (to prevent data leakage)

2. **Baseline Model**
   - Simple feedforward neural network
   - ReLU activations, sigmoid output
   - Establishes a performance benchmark

3. **Batch Normalization Model**
   - Separates linear layers from activation layers
   - Adds Batch Normalization to stabilize intermediate activations

4. **Regularized Model**
   - Applies L2 regularization to Dense layers
   - Adds Dropout layers to reduce over-reliance on individual neurons

5. **Evaluation & Visualization**
   - Evaluate best-performing model on the test set
   - Plot training vs validation accuracy over epochs
   - Confirm strong generalization performance

---

## Results

- Validation accuracy consistently exceeded 90%
- Test accuracy exceeded 90% and indicated a strong model generalization
- Training and validation curves were consistently close, which suggests success in controlling overfitting
- The demonstrated regularization techniques improved the model's robustness without sacrificing its performance

---

## Tools & Libraries

- Python
- NumPy
- pandas
- scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn

---

## Repository Contents

- Jupyter Notebook, containing:
  - Data preprocessing
  - Model definitions
  - Training and evaluation
  - Performance visualizations
- This README file

---

## Key Takeaways

- Feature scaling is essential for efficient neural network training
- Batch Normalization improves training stability and convergence
- L2 regularization and dropout help prevent overfitting
- Evaluating both validation and test performance is critical for assessing real-world model reliability

---

## By Andrew Marasco

---

## Notes

This project is for educational purposes & demonstrates foundational deep learning concepts related to normalization and regularization.
