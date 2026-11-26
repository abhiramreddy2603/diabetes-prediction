# Diabetes Prediction Using Logistic Regression

A machine learning project that predicts the likelihood of diabetes based on patient health-related attributes. The model is integrated into a simple interactive web application built using Streamlit.

## Live Application

[**Try the Diabetes Prediction App**](https://diabetes-prediction-kyt2pr7nudhcnhbb2wewnc.streamlit.app/)

## Features
- Interactive interface for entering patient details.
- Uses eight health-related input features.
- Predicts diabetes likelihood using a trained Logistic Regression model.
- Displays prediction results through Streamlit.

## Technologies Used
- Python
- Scikit-learn
- Streamlit
- Pickle

## Run Locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Project Structure

```text
diabetes-prediction/
├── app.py
├── logistic_model.pkl
├── requirements.txt
└── README.md
```

**Note:** This project is developed for educational purposes and is not intended to replace professional medical diagnosis.
