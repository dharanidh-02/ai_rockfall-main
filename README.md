# 🪨 AI-Based Rockfall Prediction and Alert System

## Overview

The **AI-Based Rockfall Prediction and Alert System** is a machine learning project designed to predict potential rockfall events using historical landslide data. The system analyzes environmental and geological factors from the Global Landslide Dataset and generates alerts when the probability of a rockfall event exceeds a predefined threshold.

This project demonstrates an end-to-end ML workflow including data preprocessing, model training, evaluation, prediction, and alert generation.

---

## Features

* Automated data preprocessing and cleaning
* Rockfall event classification using Machine Learning
* Random Forest and Logistic Regression support
* Model evaluation with multiple performance metrics
* Alert generation based on prediction probability
* Automatic dataset download via Kaggle CLI (optional)
* Saved model and diagnostic reports for future use

---

## Dataset

**Global Landslide Data Dataset**

Source:
https://www.kaggle.com/datasets/kazushiadachi/global-landslide-data

The dataset contains historical landslide records with attributes such as location, trigger type, fatalities, coordinates, and landslide classifications.

---

## Target Variable

The target variable is derived from the `landslide_type` column:

```python
rockfall_event = 1 if landslide_type == "Rockfall" else 0
```

---

## Features Used

| Feature        | Description                 |
| -------------- | --------------------------- |
| date           | Date of the landslide event |
| location       | Geographic location         |
| landslide_size | Estimated size category     |
| trigger        | Cause of the landslide      |
| longitude      | Longitude coordinate        |
| latitude       | Latitude coordinate         |
| fatalities     | Number of fatalities        |

---

## Project Structure

```text
.
├── data/
│   └── landslides.csv
│
├── src/
│   └── rockfall_pipeline.py
│
├── outputs/
│   ├── metrics.json
│   ├── confusion_matrix.json
│   ├── classification_report.txt
│   ├── proba_train.png
│   ├── proba_test.png
│   └── model.joblib
│
├── run_rockfall.py
├── requirements.txt
└── README.md
```

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/dharanidh-02/ai_rockfall-main.git
cd ai_rockfall-main
```

### 2. Create a Virtual Environment

#### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

#### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Project

Execute:

```bash
python run_rockfall.py
```

The application will:

1. Load and preprocess the dataset
2. Generate engineered date features
3. Split data into training and testing sets
4. Train a Random Forest model
5. Evaluate model performance
6. Save metrics and reports
7. Perform sample predictions
8. Generate rockfall alerts when risk exceeds threshold

---

## Sample Alert

```text
Prediction Probability: 0.82

⚠️ ALERT: High Rockfall Risk Detected!
Immediate monitoring is recommended.
```

---

## Model Evaluation Metrics

The system reports:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report

Example:

```text
Accuracy : 0.91
Precision: 0.88
Recall   : 0.85
F1 Score : 0.86
```

---

## Output Files

After execution, the following files are generated inside the `outputs/` directory:

| File                      | Description                       |
| ------------------------- | --------------------------------- |
| metrics.json              | Performance metrics               |
| confusion_matrix.json     | Confusion matrix values           |
| classification_report.txt | Detailed evaluation report        |
| proba_train.png           | Training probability distribution |
| proba_test.png            | Testing probability distribution  |
| model.joblib              | Saved trained model               |

---

## Automatic Dataset Download

If `data/landslides.csv` is not found, the project can automatically download the dataset using the Kaggle CLI.

### Install Kaggle CLI

```bash
pip install kaggle
```

### Configure Kaggle API

1. Login to Kaggle
2. Open Account Settings
3. Select **Create New API Token**
4. Download `kaggle.json`
5. Place it in:

```text
Windows:
%USERPROFILE%\.kaggle\kaggle.json
```

### Download Dataset

```bash
kaggle datasets download -d kazushiadachi/global-landslide-data -p data --unzip
```

Ensure the CSV file is available as:

```text
data/landslides.csv
```

---

## Data Preprocessing

The pipeline automatically:

* Handles missing values
* Encodes categorical variables using One-Hot Encoding
* Converts date values into:

  * Year
  * Month
  * Day
* Scales and transforms features where necessary

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Joblib
* Matplotlib
* Kaggle API

---

## Future Enhancements

* Real-time sensor integration
* Weather data incorporation
* Deep Learning-based prediction models
* GIS visualization dashboard
* SMS and Email alert notifications
* IoT-based monitoring systems

---

## Authors

Developed as part of a Hackathon Project for intelligent geological hazard monitoring and early warning systems.

### Team RockSense

* Dharanidharan
* Team Members

---

## License

This project is intended for educational, research, and hackathon purposes.
