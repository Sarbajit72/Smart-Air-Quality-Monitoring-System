# Air Quality Index (AQI) Classification and Prediction

## 📌 Project Overview

This project focuses on Air Quality Index (AQI) classification using Machine Learning algorithms.

The main objective is to analyze air pollution data and classify air quality into different categories based on the Overall AQI value.

The project uses multiple Machine Learning algorithms to train, evaluate, and compare classification performance.

## 🎯 Project Objectives

- Analyze air pollution and environmental data.
- Perform data cleaning and preprocessing.
- Classify AQI into different air quality categories.
- Implement multiple Machine Learning algorithms.
- Evaluate model performance using different metrics.
- Compare model accuracy and training time.

## 📊 Dataset Information

The dataset contains approximately 7,207 records and the following features:

- NH3
- CO
- O3
- NO2
- NOx
- Overall AQI
- Temperature
- Pressure
- Altitude
- Real Altitude

### AQI Categories

1. Good
2. Satisfactory
3. Moderate
4. Poor
5. Very Poor
6. Severe
7. Hazardous

## 🧠 Machine Learning Algorithms

The following algorithms are implemented:

1. Random Forest Classifier
2. Decision Tree Classifier
3. Support Vector Machine (SVM)
4. K-Nearest Neighbors (KNN)
5. Gradient Boosting Classifier
6. Gaussian Naive Bayes
7. XGBoost Classifier

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## ⚙️ Data Preprocessing

The project includes:

- Handling missing values
- AQI category generation
- Data cleaning
- Feature selection
- Label encoding
- Train-test splitting

## 📈 Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- ROC-AUC Score
- Confusion Matrix
- Training Time

## 📊 Results

The implemented models achieved high classification accuracy on the test dataset.

The best reported test accuracy in the notebook is approximately 99.93%.

Note: Results are based on the current dataset and experimental setup.

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Prepare the dataset

Place `air_gases_data_7000.csv` in the same directory as the notebook.

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the notebook

Open the `.ipynb` file and execute the cells sequentially.

## 🔮 Future Improvements

- Improve model generalization.
- Perform hyperparameter tuning.
- Apply feature scaling and feature selection.
- Test models on additional AQI datasets.
- Develop a real-time AQI prediction application.

## 👨‍💻 Author

**Sarbajit**

GitHub: https://github.com/Sarbajit72

---

⭐ If you find this project useful, consider giving it a star!
