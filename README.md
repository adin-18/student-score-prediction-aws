## Predictive Performance Analytics Pipeline
An end-to-end machine learning pipeline that predicts a student's maths score from demographic and academic input features, deployed as a live web application on AWS.

## What it does

Takes student inputs like gender, ethnicity, parental education level, lunch type, test preparation course, reading score, and writing score and predicts their likely maths exam score using a trained regression model.

## Pipeline structure

| Stage | File | What it does |
|---|---|---|
| Data Ingestion | `src/components/data_ingestion.py` | Loads the raw dataset and splits into train/test sets |
| Data Transformation | `src/components/data_transformation.py` | Handles encoding and scaling, saves the preprocessor as an artifact |
| Model Training | `src/components/model_trainer.py` | Trains and benchmarks multiple regressors, saves the best performer |
| Prediction | `src/pipeline/predict_pipeline.py` | Loads saved model and preprocessor, runs inference on new inputs |
| Web App | `application.py` | Flask app serving the prediction form |

## Models compared

| Model | Test-set R² |
|---|---|
| Linear Regression | **0.8804** (selected) |
| Gradient Boosting | 0.8731 |
| CatBoosting Regressor | 0.8614 |
| Random Forest | 0.8506 |
| AdaBoost Regressor | 0.8506 |
| XGBRegressor | 0.8492 |
| Decision Tree | 0.7456 |

All models were benchmarked on the same test set. Linear Regression achieved the best R² of 0.88 and was selected for deployment.

## Deployment

- Deployed to **AWS Elastic Beanstalk** using `.ebextensions` for environment configuration
- **AWS CodePipeline** connected to the GitHub repo — any push triggers an automatic redeploy
- Takes the model from raw data to a live, auto-updating web application

## Tech stack
Python · scikit-learn · XGBoost · CatBoost · Flask · AWS Elastic Beanstalk · AWS CodePipeline

## How to run locally

# Install dependencies
pip install -r requirements.txt

# Run the Flask app
python application.py


Then open `http://localhost:5000` in your browser.

## Project structure
```plaintext
├── src/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   ├── pipeline/
│   │   ├── train_pipeline.py
│   │   └── predict_pipeline.py
│   ├── exception.py
│   ├── logger.py
│   └── utils.py
├── artifacts/
│   ├── model.pkl
│   └── preprocessor.pkl
├── templates/
├── application.py
└── requirements.txt
```


## Dataset
Uses the Students Performance in Exams dataset. Features include gender, race/ethnicity, parental level of education, lunch type, test preparation course, reading score, and writing score.

## Acknowledgements
Built with reference to [Krish Naik's end-to-end machine learning project tutorial. Pipeline structure and project architecture adapted from the tutorial; model benchmarking, hyperparameter tuning and AWS deployment developed and extended independently.


