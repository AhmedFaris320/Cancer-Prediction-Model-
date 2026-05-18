# Cancer Diagnosis Prediction

A machine learning project that predicts cancer diagnosis (Malignant/Benign) using Support Vector Classifier (SVC) based on the Wisconsin Breast Cancer Dataset.

## Project Overview

This project implements a complete machine learning pipeline including:
- **Data Loading & Preprocessing**: Handles missing values, encodes categorical variables, and prepares data for modeling
- **Exploratory Data Analysis (EDA)**: Performs univariate and bivariate analysis with various visualization techniques
- **Feature Engineering**: Scales features using StandardScaler for optimal model performance
- **Model Training**: Trains an SVM classifier with linear kernel
- **Model Evaluation**: Evaluates model accuracy and generates classification reports
- **Model Persistence**: Saves and loads trained models for future predictions

## Dataset

- **Source**: Wisconsin Breast Cancer Dataset (`cancer.csv`)
- **Features**: 30 numeric features derived from digitized images of breast mass
- **Target**: Diagnosis (M: Malignant, B: Benign)

## Project Structure

```
├── cancermodel[1].ipynb        # Main Jupyter Notebook
├── cancer.csv                   # Dataset file
├── svm_cancer_diagnosis_model.pkl  # Trained model (generated after execution)
├── README.md                    # This file
└── requirements.txt             # Python dependencies
```

## Installation

1. Clone or download the project directory
2. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Ensure `cancer.csv` is in the same directory as the notebook
2. Open and run the Jupyter notebook:
   ```bash
   jupyter notebook cancermodel[1].ipynb
   ```
3. Execute all cells to:
   - Load and preprocess the data
   - Visualize data distributions
   - Train the SVM model
   - Evaluate model performance
   - Save the trained model

## Classes & Components

### Data Processing
- **DataLoader**: Loads the CSV dataset and provides data information
- **DataPreprocessor**: Cleans data, drops irrelevant columns, encodes categorical variables

### Visualization
- **Graph**: Base class for various plotting methods
- **Univariate**: Histogram, box plots, and KDE plots for individual features
- **Bivariate**: Scatter plots, regression plots, correlation heatmaps

### Machine Learning
- **DataSplitter**: Splits data into training (80%) and testing (20%) sets
- **ModelTrainer**: Trains and evaluates the SVM classifier
- **ModelStorage**: Saves and loads trained models

## Model Performance

The trained SVM model evaluates on:
- **Accuracy Score**: Overall prediction accuracy
- **Classification Report**: Precision, Recall, and F1-score for each class

## Requirements

- Python 3.7+
- See `requirements.txt` for detailed package versions

## Output Files

- `svm_cancer_diagnosis_model.pkl`: Serialized trained model for future predictions

## Notes

- Features are automatically scaled using StandardScaler for better SVM performance
- Stratified train-test split ensures balanced class distribution
- Model uses linear kernel for interpretability and good performance

## License

Open source project for educational purposes.
