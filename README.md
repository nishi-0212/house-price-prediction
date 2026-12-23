# 🏠 House Price Prediction

![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-orange?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-purple?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-orange?logo=jupyter&logoColor=white)

Predicts median house values in California districts, comparing **Linear Regression** with a tuned **Random Forest**.

---

## ✨ Features

- **Two models compared**: Linear Regression and Random Forest
- **Engineered features** for bedroom ratio and rooms per household
- **Hyperparameter tuning** with 5-fold grid search
- **Visual analysis**, including a price map by latitude and longitude

---

## 🧠 How It Works

1. **Clean**: drop rows with missing values (20,640 → 20,433)
2. **Transform**: log-scale the skewed features (rooms, bedrooms, population, households)
3. **Encode**: one-hot encode `ocean_proximity`
4. **Engineer**: add `bedroom_ratio` and `household_rooms`
5. **Train**: fit Linear Regression and Random Forest on an 80/20 split
6. **Tune**: 5-fold grid search over the Random Forest

---

## 📊 Results

| Model | R² (test set) |
|---|---|
| Linear Regression | 0.650 |
| Random Forest | 0.813 |
| **Random Forest + GridSearchCV** ✅ | **0.816** |

Best parameters: `n_estimators=400`, `min_samples_split=4`

> The train/test split isn't seeded, so scores vary slightly between runs.

---

## 📈 Dataset

**California Housing** (`housing.csv`, included): 20,640 districts with location, housing age, rooms, population, income and distance to the ocean. The target is `median_house_value`.

---

## 🚀 Run Locally

```bash
git clone https://github.com/nishi-0212/house-price-prediction.git
cd house-price-prediction
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook HousePrice.ipynb
```

---

## 🔧 Tech Stack

### 🧩 Languages
![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)

### 🧠 Machine Learning & Deep Learning
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-orange?logo=scikitlearn&logoColor=white)

### 📊 Data & Storage
![Pandas](https://img.shields.io/badge/Pandas-purple?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-yellow)
![Seaborn](https://img.shields.io/badge/Seaborn-lightblue)

### 🧰 Tools & Deployment
![Jupyter](https://img.shields.io/badge/Jupyter-orange?logo=jupyter&logoColor=white)
