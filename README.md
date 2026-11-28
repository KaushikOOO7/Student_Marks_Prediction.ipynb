# 🎓 Student Marks Prediction using Machine Learning

A beginner-friendly Machine Learning project that predicts students' final examination marks based on study hours, attendance, sleep hours, and previous examination marks.

The project implements and compares three regression algorithms: Linear Regression, Ridge Regression, and Lasso Regression.

## 📌 Project Overview

The objective of this project is to predict a student's final examination marks using academic and lifestyle-related features.

This project demonstrates the complete Machine Learning workflow, from data preparation to model evaluation and prediction.

## 🎯 Features

- Student dataset creation using Pandas.
- Feature and target separation.
- Training and testing data splitting.
- Feature scaling using StandardScaler.
- Linear Regression implementation.
- Ridge Regression (L2 Regularization).
- Lasso Regression (L1 Regularization).
- Model evaluation using MSE and R² Score.
- Comparison of multiple regression models.
- Prediction of marks for a new student.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning algorithms |
| Matplotlib | Data visualization |

## 📊 Dataset Description

The project uses an illustrative dataset containing 20 student records.

### Input Features

| Feature | Description |
|---|---|
| Study Hours | Average hours studied per day |
| Attendance | Student attendance percentage |
| Sleep Hours | Average daily sleep hours |
| Previous Marks | Marks obtained in the previous examination |

### Target Variable

`final_marks` – Predicted final examination marks.

**Note:** The dataset contains illustrative practice values, not real student records.

## 🤖 Machine Learning Algorithms

### 1. Linear Regression
A supervised learning algorithm used to predict continuous numerical values.

### 2. Ridge Regression
Uses L2 regularization to reduce unnecessarily large model coefficients and help control overfitting.

### 3. Lasso Regression
Uses L1 regularization and can make some coefficients exactly zero, enabling feature selection.

## ⚙️ Machine Learning Workflow

1. Create the student dataset.
2. Separate input features (X) and target (y).
3. Split data into training and testing sets.
4. Standardize features for Ridge and Lasso.
5. Train Linear Regression.
6. Train Ridge Regression.
7. Train Lasso Regression.
8. Generate predictions.
9. Evaluate models using MSE and R².
10. Compare model performance.
11. Predict marks for a new student.

## 📈 Model Evaluation

The models are evaluated using:

- **Mean Squared Error (MSE):** Measures the average squared prediction error. Lower values are generally better.
- **R² Score:** Measures how well the model explains variation in the target variable. Higher values are generally better.

The actual evaluation results are available in the Jupyter Notebook.

## 🚀 How to Run the Project

You can run this project directly in Google Colab.

1. Clone or download this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Run the notebook cells sequentially.
4. Observe the model predictions and evaluation results.

### Required Libraries

```bash
pip install numpy pandas scikit-learn matplotlib
```

## 📁 Project Structure

```text
student-marks-prediction/
│
├── Student_Marks_Prediction.ipynb
│
└── README.md
```

## 📚 Learning Outcomes

Through this project, I learned:

- How supervised Machine Learning works.
- How to prepare datasets for model training.
- The importance of feature scaling.
- The difference between Linear, Ridge, and Lasso Regression.
- How regularization helps control model complexity.
- How to evaluate and compare regression models.
- How to generate predictions for unseen data.

## ⚠️ Limitations

- The dataset contains only 20 illustrative records.
- The predictions are intended for educational purposes.
- The model is not suitable for real academic decision-making without a larger, representative dataset and further validation.

## 👨‍💻 Author

**Kaushik Shekar Poojary**

Engineering Student | Aspiring AI Engineer

GitHub: [KaushikOOO7](https://github.com/KaushikOOO7)

---

⭐ If you find this project useful, consider giving the repository a star!
