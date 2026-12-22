# ML-From-Scratch 🤖

> A public learning journal documenting my journey from zero to ML practitioner.
> Using **FreeCodeCamp** as the primary resource, with hands-on Jupyter Notebooks.

[![Progress](https://img.shields.io/badge/Progress-In%20Progress-yellow)]()
[![Python](https://img.shields.io/badge/Python-3.x-blue)]()
[![Jupyter](https://img.shields.io/badge/Tools-Jupyter%20Notebook-orange)]()

---

## 🎯 Mission
To build a solid foundation in Machine Learning through consistent daily practice, focusing on **understanding concepts** and **writing clean code**.

## 📚 Course Source
- **Platform:** freeCodeCamp (YouTube)
- **Course:** Machine Learning for Everybody – Full Course (Kylie Ying)
- **Status:** 🔄 In Progress

## 🗺️ Learning Roadmap & Progress

- [x] **Day 1: Introduction**
    - [x] AI vs ML vs DS concepts
    - [x] Environment setup (Git + Jupyter + NumPy/Pandas)
    - [x] First EDA on Magic dataset
- [x] **Day 2: Core ML Concepts**
    - [x] Supervised vs Unsupervised Learning
    - [x] Intro to Naive Bayes (Bayes' Theorem intuition)
- [x] **Day 3: Naive Bayes Implementation**
    - [x] Train/test split (stratified)
    - [x] GaussianNB training and evaluation
    - [x] Inspecting learned means/variances
- [x] **Day 4: K-Nearest Neighbors (KNN)**
    - [x] KNN intuition and distance metric
    - [x] Feature scaling with StandardScaler
    - [x] Testing different K values and evaluating accuracy
- [x] **Day 5: Logistic Regression**
    - [x] Sigmoid function and probability output
    - [x] Training and evaluating LogisticRegression
    - [x] Inspecting learned weights and predicted probabilities
- [x] **Day 6: Neural Networks**
    - [x] Neural network building blocks (neurons, layers, activation)
    - [x] Built and trained a simple Keras Sequential model
    - [x] Evaluated accuracy and plotted training history
- [ ] **Phase 2: Core ML Concepts (Continued)**
    - [ ] Compare all models and start mini project

---

## 📅 Daily Learning Log

### Day 1: 2026-12-17
- **Topic:** Introduction to Machine Learning
- **What I did:** Watched the freeCodeCamp intro, set up Jupyter locally, created `Day_01_Intro_to_ML.ipynb`, verified NumPy/Pandas/Matplotlib, and made my first scatter plot.
- **Key Takeaway:** AI is the broad umbrella, ML is a subset that learns from data, and Data Science uses ML to extract insights.

### Day 2: 2026-12-18
- **Topic:** Supervised vs. Unsupervised Learning + Intro to Naive Bayes
- **What I did:** Wrote in-depth notes comparing labeled vs. unlabeled learning, explored Naive Bayes intuition, ran a small labeled/unlabeled demo, and checked feature distributions on the Magic dataset.
- **Key Takeaway:** Supervised learning needs labels; unsupervised discovers structure. Naive Bayes is a fast supervised classifier that assumes feature independence and Gaussian distributions.

### Day 3: 2026-12-19
- **Topic:** Implementing Gaussian Naive Bayes on the Magic dataset
- **What I did:** Loaded and converted `g`/`h` to `1`/`0`, split data 80/20 with stratification (`X_train, X_test, y_train, y_test`), trained a `GaussianNB` model, evaluated accuracy, classification report, and confusion matrix, then inspected learned means and variances.
- **Key Takeaway:** GaussianNB only stores feature means and variances per class — that's why it's fast. Achieved ~72–74% accuracy on a first try without scaling.

### Day 4: 2026-12-20
- **Topic:** K-Nearest Neighbors (KNN) implementation on the Magic dataset
- **What I did:** Learned KNN intuition (majority vote of K nearest neighbors), standardized features with `StandardScaler`, trained `KNeighborsClassifier` with K=5, tested multiple K values, and compared accuracy with GaussianNB.
- **Key Takeaway:** KNN is a lazy learner — training is instant but prediction is slow. Feature scaling is essential because distance is sensitive to feature ranges. Accuracy improved over GaussianNB.

### Day 5: 2026-12-21
- **Topic:** Logistic Regression on the Magic dataset
- **What I did:** Learned how the sigmoid function maps linear outputs to probabilities (0–1), trained `LogisticRegression` with scaled features, evaluated accuracy/confusion matrix, inspected learned feature weights, and examined predicted probabilities.
- **Key Takeaway:** Logistic Regression outputs probabilities and has interpretable weights (positive → gamma, negative → hadron). Accuracy improved significantly over Naive Bayes and is competitive with KNN.

### Day 6: 2026-12-22
- **Topic:** Neural Networks — first TensorFlow/Keras model
- **What I did:** Learned neural network building blocks, built a 3-layer Sequential model (16 → 8 → 1) with ReLU/sigmoid activations, trained for 20 epochs, evaluated accuracy, and plotted training/validation accuracy and loss.
- **Key Takeaway:** Neural networks are easy to build with Keras but need tuning. Validation curves help spot overfitting.

---

## 📂 Repository Structure
```text
ML-From-Scratch/
├── Day_01_Intro_to_ML.ipynb
├── Day_02_Supervised_vs_Unsupervised.ipynb
├── Day_03_Naive_Bayes_Implementation.ipynb
├── Day_04_KNN_Implementation.ipynb
├── Day_05_Logistic_Regression.ipynb
├── Day_06_Neural_Networks.ipynb
├── magic04.data
├── magic04.names
├── README.md
└── LICENSE