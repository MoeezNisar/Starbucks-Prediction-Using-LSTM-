# ☕ Starbucks Prediction Using LSTM

This project uses a Long Short-Term Memory (LSTM) model to analyze Starbucks menu data and predict calorie categories (Low, Medium, High) based on nutritional features.

The model helps identify which food or beverage items have **high calories** and which have **low calories**, making it useful for basic nutrition analysis and machine learning practice.

---

## 📊 Dataset

The dataset (`starbucks.csv`) contains nutritional information of Starbucks items, including:

* Calories
* Sugar
* Protein
* Fat
* Carbohydrates
* Sodium

A target variable **`calorie_category`** is created to classify items into:

* Low Calories
* Medium Calories
* High Calories

---

## 🧠 Model (LSTM)

This project uses an **LSTM (Long Short-Term Memory)** model to perform classification.

### Why LSTM?

LSTM is a type of deep learning model that can learn patterns and relationships in data. In this project, it is used to predict calorie categories based on input nutritional features.

---

## ⚙️ Project Structure

```
Starbucks-Prediction-Using-LSTM/
│
├── data/
│   └── starbucks.csv
│
├── notebooks/
│   └── starbucks.ipynb
│
├── model/
│   └── calorie_category_classifier.joblib
│
├── README.md
└── requirements.txt
```

---

## 🚀 How to Use

### 1. Clone the Repository

```
git clone https://github.com/your-username/your-repo-name.git
```

### 2. Install Dependencies

```
pip install -r requirements.txt
```

### 3. Run the Notebook

Open:

```
notebooks/starbucks.ipynb
```

### 4. Load Trained Model

```python
import joblib

model = joblib.load("model/calorie_category_classifier.joblib")

prediction = model.predict(X_sample)
print(prediction)
```

---

## 📈 Features

* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* LSTM Model Training
* Model Evaluation
* Pre-trained Model for reuse

---

## 🎯 Use Cases

* Calorie classification
* Nutrition analysis
* Machine learning learning projects
* Deep learning practice

---

## 📊 Results

The model classifies Starbucks items into calorie categories and helps identify:

* High calorie items
* Medium calorie items
* Low calorie items

---

## 🔮 Future Improvements

* Compare with other models (Random Forest, XGBoost)
* Improve feature engineering
* Deploy as a web app (Streamlit)
* Increase model accuracy

---

## ⚠️ Note

LSTM is typically used for sequential data. In this project, it is applied on structured nutritional data for learning and experimentation purposes.

---

## ⭐ Support

If you found this project useful, consider giving it a star ⭐ on GitHub!
