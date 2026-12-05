# AI Insurance Premium Calculator (Health)

## Project Information

- **Course:** Fundamentals of Artificial Intelligence (FUNDAI)
- **Section:** 09282-FUNDAI
- **Group:** 10
- **Topic:** 10 - Insurance Premium Calculator
- **Instructor:** Mr. Wilson Gayo

## Group Members

- Angeline Grace Joy Apolinar
- Erick Lyndon Redondo
- Christian Paul Villarin

## Project Overview

The Insurance Premium Calculator is a machine learning application that estimates medical costs based on age, sex, BMI, number of children, smoking status, and region.

The project compares three regression models and uses the best-performing model to provide estimated monthly costs, annual medical charges, and cost-based risk categories through a Gradio web interface.

## System Features

- Dataset quality validation
- Exploratory data analysis
- Data preprocessing
- Machine learning model training
- Hyperparameter tuning
- Model performance comparison
- Feature importance analysis
- Prediction input validation
- Monthly and annual cost estimation
- Cost-based risk classification
- Interactive Gradio interface
- Automated functional testing

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Gradio
- Joblib
- GitHub

## Dataset

Medical Cost Personal Dataset

- Total records: 1,338
- Total columns: 7
- Missing values: 0
- Duplicate records detected: 1
- Target variable: Medical charges

[Dataset Source](https://www.kaggle.com/datasets/mirichoi0218/insurance)

Kaggle lists the dataset under the [Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/) and [Database Contents License (DbCL) v1.0](https://opendatacommons.org/licenses/dbcl/1-0/). We use the dataset for educational purposes, subject to the license terms and source attribution. The original data ownership and collection history have not been independently verified.

## Model Performance

| Model | MAE (USD) | RMSE (USD) | R² |
|---|---:|---:|---:|
| Linear Regression | 4,181.19 | 5,796.28 | 0.7836 |
| Random Forest | 2,533.65 | 4,499.91 | 0.8696 |
| MLP Regressor | 5,683.79 | 7,347.22 | 0.6523 |

Random Forest was selected because it achieved the highest R² score and the lowest prediction errors among the three evaluated models.

## Functional Testing

| Testing Summary | Result |
|---|---:|
| Total test cases | 12 |
| Passed | 12 |
| Failed | 0 |
| Test success rate | 100% |

The success rate refers to the selected functional test cases, not the overall prediction accuracy of the model.

## Cost-Based Risk Categories

| Category | Estimated Annual Charges (USD) |
|---|---|
| Low Risk | Below 5,000 |
| Moderate Risk | 5,000 to below 15,000 |
| High Risk | 15,000 and above |

## How to Run the Application

### Option 1: Google Colab

1. Open the notebook using the Google Colab link below.
2. Select Runtime.
3. Click Restart session and run all.
4. Allow the notebook to complete model training.
5. Locate Section 11: Gradio Interactive Demo.
6. Open the generated public URL.
7. Enter sample information and click Submit.

[Open in Google Colab](https://colab.research.google.com/github/angieapol33-bot/FUNDAI-Final-Insurance-Premium-Calculator-10/blob/main/Insurance_Premium_Calculator.ipynb)

### Option 2: Standalone Gradio application (Windows)

Download `Insurance-Premium-Calculator.zip` from the group submission folder and extract it. Open PowerShell in the extracted folder. Python 3.12.10 was successfully tested on Windows.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m unittest test_model -v
.\.venv\Scripts\python.exe check_model.py
.\.venv\Scripts\python.exe app.py
```

Open the local URL printed in PowerShell (normally http://127.0.0.1:7860). Use fictional sample profiles only. Keep the terminal open while using the app; press Ctrl+C to stop it. The ZIP includes the exported trained pipeline, so retraining and downloading the dataset are not required. Internet access is needed for the initial dependency installation. Only load the trusted model exported by the group. The Flag button may save sample inputs locally.

Core dependencies pinned in the ZIP: scikit-learn 1.6.1, NumPy 2.4.6, Pandas 2.2.3, Joblib 1.6.0 and Gradio 6.32.0. Colab used Python 3.13.18; the local application was tested with Python 3.12.10.

## Local Testing Results

| Profile | Monthly (USD) | Annual (USD) | Category | Colab comparison |
|---|---:|---:|---|---|
| Normal | 676.58 | 8,118.98 | Moderate | Match |
| Minimum | 210.18 | 2,522.17 | Low | Match |
| Maximum | 4,127.36 | 49,528.35 | High | Match |

Both local unit test methods passed (2/2). Submit, Clear and the first example profile were tested successfully in the local browser. Matching outputs for three profiles do not establish overall model accuracy.

## Task Distribution

| Member | Responsibilities |
|---|---|
| Angeline Grace Joy Apolinar | Data preparation, preprocessing, EDA, and repository management |
| Erick Lyndon Redondo | Input validation, interface improvements, software testing, standalone Gradio verification, and documentation |
| Christian Paul Villarin | Model development, hyperparameter tuning, and performance evaluation |

## Ethics and Limitations

The application is intended for educational purposes only. Predictions do not represent official insurance quotations or medical risk assessments.

Users should provide sample or fictional information when accessing the public demonstration. Additional fairness evaluation and representative datasets are recommended before real-world implementation.

## AI-Use Disclosure

AI-assisted tools were used for coding assistance, debugging, documentation improvements, and test case preparation and standalone Gradio packaging. The project members are responsible for reviewing, testing, and understanding the implementation.

## Academic Year

2026-2027
