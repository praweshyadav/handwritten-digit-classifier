#  Handwritten Digit Classification using Machine Learning

This project focuses on building a Machine Learning model that can recognize handwritten digits (0–9) from image data. Multiple classification algorithms were implemented, compared, and evaluated to determine the best-performing model.

The project demonstrates the complete ML workflow including data preprocessing, visualization, model training, evaluation, and real-world testing with custom images.

---

##  Project Overview

Handwritten digit recognition is a classic problem in computer vision and machine learning. In this project:

 Cleaned and preprocessed image dataset  
 Visualized digit distribution  
 Trained multiple ML models  
 Evaluated performance using key metrics  
 Tested models on real handwritten images  

The goal was to identify the most accurate and reliable classifier for digit recognition.

---

##  Algorithms Implemented

The following models were trained and compared:

- Decision Tree Classifier  
- Support Vector Machine (SVM)  
- Logistic Regression  
- Random Forest Classifier  

 After evaluation, **Logistic Regression performed the most consistently on real-world image data.**

---

##  Tech Stack

**Languages & Libraries:**
- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- OpenCV  

**Concepts Used:**
- Data Preprocessing  
- Feature Scaling  
- Train-Test Split  
- Model Evaluation  
- Confusion Matrix  
- Precision, Recall, F1 Score  
- ROC Curve  

---

##  Dataset

The model was trained on a CSV dataset containing:

- **784 pixel values** representing a 28×28 grayscale image  
- **1 label column** representing the digit (0–9)

---

##  Project Workflow

### 1️ Data Preprocessing
- Loaded dataset using Pandas  
- Checked for missing values  
- Filled null values  
- Split features and labels  

### 2️ Train-Test Split
- 80% training data  
- 20% testing data  

### 3️ Visualization
- Displayed sample digits  
- Checked class distribution  

### 4️ Feature Scaling
Applied StandardScaler for algorithms sensitive to feature magnitude (SVM, Logistic Regression).

### 5️ Model Training
Each classifier was trained on the dataset and evaluated using accuracy and other metrics.

### 6️ Model Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1 Score  
- Confusion Matrix  

### 7️ Real Image Testing
Custom handwritten digit images were processed using OpenCV and passed to the trained model for prediction.

---

## 📈 Results Summary

| Model | Performance |
|--------|------------|
| Decision Tree | Good baseline but prone to overfitting |
| SVM | High accuracy but struggled with real images |
| Logistic Regression |  Best overall performance |
| Random Forest | Strong accuracy but heavier computation |

**Conclusion:** Logistic Regression provided the best balance of accuracy and real-world prediction capability.

---

##  How to Run This Project

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/digit-classifier.git
cd digit-classifier
```

### 2. Install Dependencies
```bash
pip install numpy pandas matplotlib seaborn scikit-learn opencv-python
```

### 3. Run the Notebook
```bash
jupyter notebook
```
Open the notebook and run all cells.

---

##  Future Improvements

- Implement Deep Learning (CNN) for higher accuracy  
- Deploy as a web application  
- Convert model into an API  
- Optimize hyperparameters  
- Use larger datasets  

---

##  What I Learned

This project strengthened my understanding of:

- End-to-end Machine Learning pipeline  
- Model comparison  
- Feature scaling importance  
- Performance metrics  
- Real-world prediction challenges  

---
