# Heart Disease Prediction using Machine Learning

## Overview

This project predicts whether a patient is at risk of heart disease using clinical parameters. A Random Forest Classifier is trained using the Heart Disease dataset and deployed using Flask and Render.

---

## Dataset

The dataset can be downloaded from:

https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- Joblib
- GitHub
- Render

---

## Model

Random Forest Classifier

---

## Accuracy

Accuracy: 0.9853658536585366

---

## Project Structure

```text
HeartDiseaseDeployment/
│
├── app.py
├── train_model.py
├── model.pkl
├── requirements.txt
├── README.md
├── templates/
│   └── index.html
└── static/
    └── style.css
```

---

## API Endpoint

### POST /predict

Example Input

```json
{
"age":63,
"sex":1,
"cp":3,
"trestbps":145,
"chol":233,
"fbs":1,
"restecg":0,
"thalach":150,
"exang":0,
"oldpeak":2.3,
"slope":0,
"ca":0,
"thal":1
}
```

Example Output

```json
{
"prediction":"Heart Disease Detected"
}
```

---

## Render Deployment

https://ai-ml-assignment-10-wpwo.onrender.com/

---

## Conclusion

This project successfully demonstrated the complete machine learning deployment workflow, from data preprocessing and model training to API development and cloud deployment. The Random Forest classifier achieved good accuracy on the test dataset, indicating its effectiveness in predicting the risk of heart disease based on clinical parameters. During deployment, challenges included managing project dependencies, configuring the Flask application, organizing the required project structure, and ensuring compatibility with the cloud hosting environment. These issues were resolved through proper dependency management and deployment configuration. The project also highlights the significance of MLOps in real-world machine learning applications. By combining model serialization, version control with GitHub, REST API development using Flask, and cloud deployment on Render, MLOps enables machine learning models to be deployed, maintained, scaled, and served reliably for practical use.
