# 🩺 Diabetes Progression Prediction using ANN

## 📌 Project Overview

This project aims to model the progression of diabetes using an Artificial Neural Network (ANN). The model analyzes various medical features to predict disease progression, helping in understanding key influencing factors.

---

## 📂 Dataset

* Source: `sklearn.datasets.load_diabetes()`
* The dataset contains:

  * 10 baseline variables (features)
  * A quantitative measure of disease progression (target)

---

## ⚙️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* TensorFlow / Keras

---

## 🚀 Project Workflow

### 1️⃣ Data Loading & Preprocessing

* Loaded dataset from sklearn
* Checked for missing values (none found)
* Applied feature scaling using StandardScaler

### 2️⃣ Exploratory Data Analysis (EDA)

* Visualized target distribution
* Analyzed feature relationships using scatter plots
* Generated correlation heatmap

### 3️⃣ Model Building (ANN)

* Built a Sequential Neural Network
* Used:

  * Dense layers
  * ReLU activation
* Output layer for regression

### 4️⃣ Model Training

* Split dataset into training and testing sets
* Trained model using:

  * Optimizer: Adam
  * Loss Function: Mean Squared Error (MSE)

### 5️⃣ Model Evaluation

* Evaluated using:

  * Mean Squared Error (MSE)
  * R² Score

### 6️⃣ Model Improvement

* Added:

  * More hidden layers
  * Dropout layers (to prevent overfitting)
* Increased epochs
* Observed improved performance

---

## 📊 Results

| Model        | MSE           | R² Score      |
| ------------ | ------------- | ------------- |
| Basic ANN    | (your result) | (your result) |
| Improved ANN | (your result) | (your result) |

---

## 📁 Project Structure

```
diabetes-ann-project/
│
├── diabetes_ann_model.ipynb
├── README.md
└── requirements.txt (optional)
```

---

## ▶️ How to Run

1. Clone the repository:

```
git clone <your_repo_link>
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the notebook:

```
jupyter notebook
```

---

## 💡 Key Insights

* Feature scaling significantly improves ANN performance
* ANN captures non-linear relationships effectively
* Regularization (Dropout) helps reduce overfitting

---

## 📌 Conclusion

The ANN model successfully predicts diabetes progression and demonstrates how machine learning can assist in healthcare decision-making.

---

## 🙌 Author

Neethu Thomas

---
