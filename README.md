# 🚗 CarPriceMA — Used Car Price Prediction in Morocco

\<p align="center">
&#x20; \<strong>An End-to-End Machine Learning Web Application for Moroccan Used-Car Price Estimation\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python](https://img.shields.io/badge/Python-3.x-blue?logo=python)" alt="Python"/>
&#x20; \<img src="[https://img.shields.io/badge/Machine_Learning-Scikit--learn-orange?logo=scikitlearn](https://img.shields.io/badge/Machine_Learning-Scikit--learn-orange?logo=scikitlearn)" alt="Machine Learning"/>
&#x20; \<img src="[https://img.shields.io/badge/XGBoost-Model-red](https://img.shields.io/badge/XGBoost-Model-red)" alt="XGBoost"/>
&#x20; \<img src="[https://img.shields.io/badge/Flask-Web_Framework-black?logo=flask](https://img.shields.io/badge/Flask-Web_Framework-black?logo=flask)" alt="Flask"/>
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)" alt="Status"/>
\</p>

---

## 📌 Overview

**CarPriceMA** is a Machine Learning-powered web application designed to estimate the resale price of used cars in the Moroccan automotive market.

The project addresses a practical challenge: estimating a vehicle's market value based on its characteristics. Users can provide information such as the car's make, model, year, mileage, fuel type, and other attributes to obtain an estimated selling price.

The application combines **Data Science, predictive modeling, and web development** to transform data into an accessible decision-support tool.

This project demonstrates an end-to-end Machine Learning workflow, from data preparation and model experimentation to the integration of a trained predictive model into a web application.

## 🎯 Project Objectives

- Develop a predictive model for estimating used-car prices in Morocco.
- Explore and prepare vehicle data for Machine Learning.
- Experiment with and compare several regression algorithms.
- Evaluate model performance using appropriate metrics.
- Select a predictive model based on experimental results.
- Integrate the trained model into a Flask web application.
- Provide users with an intuitive interface for price estimation.

## 🕸️ Web Scraping & Data Collection

Web scraping is an important part of the CarPriceMA project. It was used to collect used-car listing information from online sources related to the Moroccan automotive market, providing data for the price-estimation task.

The collected information is organized into a dataset that can be explored and prepared for Machine Learning.

### Data Collection Process

- **Web Data Extraction:** Collect information from online used-car listings.
- **Dataset Construction:** Structure the extracted listing information into a usable dataset.
- **Data Quality Preparation:** Prepare the collected data for subsequent analysis and preprocessing.
- **Machine Learning Input:** Use the prepared vehicle data as input for regression experiments.

This step highlights practical experience in **web scraping, data acquisition, dataset preparation, and the use of real-world data for Machine Learning**.

> The scraping source and exact Python libraries are not specified in this README; they should be added once verified from the scraping script or notebook.

## ✨ Key Features

- **Vehicle Price Estimation:** Predict the estimated resale value of a used car.
- **Interactive Web Interface:** Enter vehicle characteristics through a user-friendly form.
- **Machine Learning Prediction:** Generate price estimates using a trained regression model.
- **Model Comparison:** Evaluate several algorithms to identify a suitable predictive model.
- **Web Integration:** Connect the Machine Learning pipeline to a Flask backend.
- **Prediction Results:** Display the estimated price through the application interface.

## 🧠 Machine Learning Workflow

The project follows a structured Data Science workflow:

```mermaid
flowchart TD
    A["Online Used-Car Listings"] --> B["Web Scraping & Data Collection"]
    B --> C["Dataset Construction"]
    C --> D["Data Exploration & Analysis"]
    D --> E["Data Preprocessing"]
    E --> F["Feature Engineering & Encoding"]
    F --> G["Train-Test Split"]
    G --> H["Regression Model Training"]
    H --> I["Model Evaluation & Comparison"]
    I --> J["Model Selection: XGBoost"]
    J --> K["Model Serialization with Joblib"]
    K --> L["Flask Backend Integration"]
    L --> M["Web Application"]
    M --> N["Used-Car Price Prediction"]
```

### 1. Data Exploration and Preparation

The initial stage focuses on understanding the dataset and preparing it for predictive modeling.

Main activities include:

- Exploring vehicle characteristics and target variable distribution.
- Analyzing data quality and identifying potential inconsistencies.
- Preparing features for model training.
- Transforming categorical and numerical variables into suitable representations.
- Preparing the data for regression experiments.

### 2. Regression Modeling

Several regression algorithms were experimented with and compared:

| Algorithm                   | Role                                   |
| --------------------------- | -------------------------------------- |
| Linear Regression           | Baseline regression model              |
| Ridge Regression            | Linear model with L2 regularization    |
| Lasso Regression            | Linear model with L1 regularization    |
| Random Forest Regressor     | Ensemble learning using decision trees |
| Gradient Boosting Regressor | Sequential boosting-based regression   |
| XGBoost Regressor           | Optimized gradient boosting algorithm  |

The objective is to compare different modeling approaches and identify the most suitable model for used-car price estimation.

### 3. Model Evaluation

Model performance is evaluated using:

- **R² Score:** Measures the proportion of variance explained by the model.
- **Train-Test Evaluation:** Assesses model performance on training and unseen test data.
- **Cross-Validation:** Evaluates model consistency across multiple data splits.

The comparison helps assess predictive performance and potential overfitting.

### 4. Model Selection and Integration

XGBoost was selected as the final candidate based on the reported cross-validation results.

The trained model is serialized using Joblib and integrated into the Flask application to generate predictions from user-provided vehicle attributes.

## 📊 Model Performance

The following results are reported from the project's model comparison experiments.

| Model             | R² Train |  R² Test | Cross-Validation |
| ----------------- | -------: | -------: | ---------------: |
| Linear Regression |     0.34 |     0.44 |             0.34 |
| Ridge / Lasso     |     0.34 |     0.44 |             0.34 |
| Random Forest     |     0.51 |     0.55 |             0.51 |
| Gradient Boosting |     1.00 |     0.90 |             0.73 |
| **XGBoost**       | **0.99** | **0.86** |         **0.80** |

### Key Observations

- XGBoost achieved the highest reported cross-validation score among the evaluated models.
- Gradient Boosting obtained a higher test R², but its training score of 1.00 suggests a potential overfitting issue.
- XGBoost was retained as the final candidate based on the reported cross-validation performance.

> **Note:** These scores represent the experiments documented in the project. Further validation, including MAE, RMSE, and a detailed analysis of prediction errors, would strengthen the evaluation.

## 🛠️ Technologies & Tools

### Programming & Data Science

| Technology   | Usage                                                |
| ------------ | ---------------------------------------------------- |
| Python       | Main programming language                            |
| Pandas       | Data manipulation and preparation                    |
| NumPy        | Numerical computing                                  |
| Scikit-learn | Regression algorithms, preprocessing, and evaluation |
| XGBoost      | Final candidate regression model                     |
| Joblib       | Model serialization and loading                      |

### Data Collection

| Method | Usage |
|---|---|
| Web Scraping | Extract used-car listing data from online sources |
| Data Structuring | Organize extracted information for analysis and modeling |

### Web Development

| Technology | Usage                            |
| ---------- | -------------------------------- |
| Flask      | Backend and prediction endpoints |
| HTML5      | Web page structure               |
| CSS3       | User interface styling           |
| JavaScript | Frontend interactions            |
| Jinja2     | Dynamic HTML rendering           |

### Development Tools

- Git & GitHub — Version control and project management
- VS Code — Development environment
- JSON — Data mappings and configuration
- Virtual Environment (`venv`) — Python dependency isolation

## 🖥️ Application Preview

### Home Page



### Vehicle Estimation Form





### Prediction Result



## ⚙️ Installation & Setup

Follow these steps to run CarPriceMA locally.

### Prerequisites

- Python 3.x
- Git
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/Rhaoufalkhadija/CarPriceMA.git
cd CarPriceMA
```

### 2. Create a Virtual Environment

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the Application

```bash
cd app
python main.py
```

Open the local URL displayed in the terminal to access the application.

## 📂 Project Structure

```text
CarPriceMA/
│
├── Data/
│   └── Dataset and data-related files
│
├── app/
│   ├── main.py
│   └── Flask application files
│
├── notebooks/
│   └── Data exploration and Machine Learning experiments
│
├── reports/
│   └── Project reports and evaluation outputs
│
├── image.png
├── image-1.png
├── image-2.png
├── image-4.png
│
├── requirements.txt
└── README.md
```

## 🔬 Skills Demonstrated

This project highlights practical skills in:

- Web Scraping and Data Acquisition\n- Dataset Construction from Online Listings\n- Data Analysis and Data Preprocessing
- Feature Engineering
- Supervised Machine Learning
- Regression Modeling
- Model Comparison and Evaluation
- Ensemble Learning
- XGBoost
- Model Serialization
- Flask Application Development
- Machine Learning Model Deployment and Integration
- Git and GitHub

## 🚀 Future Improvements

Potential enhancements to further improve the project:

- Add MAE, RMSE, and additional evaluation metrics.
- Perform systematic hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
- Improve model interpretability using SHAP.
- Analyze prediction errors across different car brands and price ranges.
- Develop a more advanced and responsive user interface.
- Deploy the application to a cloud platform.
- Add automated tests for the prediction pipeline.
- Implement a model monitoring and retraining strategy.

## 👩‍💻 Authors

**Khadija Rhaoufal** & **Layla Ouarrak**

Machine Learning & Full Stack Development

Morocco

- GitHub: [@Rhaoufalkhadija](https://github.com/Rhaoufalkhadija)
- LinkedIn: [Khadija Rhaoufal](https://www.linkedin.com/in/rhaoufal-khadija-6a3571265/)

---

\<p align="center">   \<strong>CarPriceMA — Turning Vehicle Data into Intelligent Price Estimations 🚗\</strong> \</p>
