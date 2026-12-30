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
    - [x] Built and trained a 2-hidden-layer MLP with scikit-learn
    - [x] Evaluated accuracy and plotted the loss curve
- [x] **Day 7: Model Comparison**
    - [x] Trained all 4 models on the same split
    - [x] Compared accuracy, training time, and prediction time
    - [x] Visualized results with a bar chart
- [x] **Day 8: Cross-Validation & Hyperparameter Tuning**
    - [x] K-Fold cross-validation setup
    - [x] Tuning K in KNN using cross-validation
    - [x] Understanding why validation beats a single test split
- [x] **Day 9: GridSearchCV & Stratified K-Fold**
    - [x] Automated hyperparameter tuning for KNN, Logistic Regression, MLP
    - [x] Stratified K-Fold to keep class balance in every fold
    - [x] Planned the end-to-end mini project
- [ ] **Phase 3: Mini Project**
    - [ ] Data audit and feature engineering
    - [ ] Final model comparison & report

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
- **Topic:** Neural Networks — using Scikit-learn's MLPClassifier
- **What I did:** Learned neural network building blocks, built a 2-hidden-layer MLP (16 → 8 neurons) with ReLU and Adam using scikit-learn, trained for up to 50 epochs, evaluated accuracy, and plotted the loss curve. (Used MLPClassifier instead of TensorFlow due to installation issues.)
- **Key Takeaway:** Neural networks can be built without heavy frameworks for tabular data. Scikit-learn's MLP gives the same fundamental concepts.

### Day 7: 2026-12-23
- **Topic:** Comparing All Models Side-by-Side
- **What I did:** Trained Naive Bayes, KNN, Logistic Regression, and MLP Neural Network on the exact same 80/20 stratified split. Measured accuracy, training time, and prediction time for each, and plotted a bar chart comparison.
- **Key Takeaway:** Fair comparison requires identical splits and scaling. Simpler models are often competitive with neural networks on small tabular datasets, and training/prediction time is an important trade-off.

> 🎄 **Holiday Break:** No study sessions from 2026-12-24 to 2026-12-28 (Christmas holiday). Back on 2026-12-29.

### Day 8: 2026-12-29
- **Topic:** Cross-Validation and Hyperparameter Tuning
- **What I did:** Learned why a single train/test split can be misleading, used K-Fold cross-validation to get more reliable accuracy estimates, and tuned K in KNN using cross-validation.
- **Key Takeaway:** Cross-validation gives a more robust estimate of model performance than a single split and helps pick hyperparameters without overfitting to the test set.

### Day 9: 2026-12-30
- **Topic:** GridSearchCV, Stratified K-Fold & Mini Project Plan
- **What I did:** Used `GridSearchCV` with `StratifiedKFold` to automatically tune KNN, Logistic Regression, and MLP Neural Network. Evaluated the best estimators on the untouched test set and planned the end-to-end mini project.
- **Key Takeaway:** `GridSearchCV` automates hyperparameter tuning across full parameter grids using stratified folds. Tuning must happen on the training set only; the test set is reserved for the final evaluation.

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
├── Day_07_Model_Comparison.ipynb
├── Day_08_Cross_Validation.ipynb
├── Day_09_GridSearch_and_StratifiedKFold.ipynb
├── magic04.data
├── magic04.names
├── README.md
└── LICENSE