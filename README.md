# Fruit Classification Using Machine Learning

## Project Description

This project focuses on Fruit Classification using Machine Learning techniques. A Random Forest Classifier is used to predict different fruit types based on their physical characteristics such as weight, width, height, and color score.

The project uses a fruit dataset to train the machine learning model and a Streamlit web application to provide an interactive interface for predicting fruit names.

## Technologies Used

- Python
- Machine Learning
- Random Forest Classifier
- Scikit-learn
- Pandas
- Streamlit

## Project Files

- `app.py` – Streamlit application for fruit classification and prediction.
- `fruit.csv` – Dataset containing fruit details and characteristics.
- `train_model.py` – Python script for training and evaluating the Random Forest model.
- `README.md` – Project documentation.

## Input Features

The model uses 4 input features:

1. Weight
2. Width
3. Height
4. Color Score

## Fruit Categories

The model predicts three types of fruits:

- Apple
- Orange
- Banana

## Machine Learning Algorithm

Random Forest Classifier is used to train the model and predict fruit names based on the given input features.

## Installation

Install the required libraries:

```bash
pip install streamlit pandas scikit-learn
```

## How to Run

Run the Streamlit application:

```bash
streamlit run app.py
```

To train and evaluate the model using the Python script:

```bash
python train_model.py
```

## Application

The Streamlit application allows users to enter fruit characteristics such as weight, width, height, and color score to predict the fruit name.

## Conclusion

This project demonstrates the use of Machine Learning techniques for fruit classification using the Random Forest algorithm and an interactive Streamlit application.
