# California Housing Price Prediction

## Project Overview

This project focuses on training a Machine Learning model to predict median house prices in California using the California Housing dataset provided by Scikit-learn.

The goal is to explore housing data, preprocess the features, and build a Linear Regression model to estimate house values based on different characteristics of California districts.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook
- Linear Regression
- StandardScaler

## Dataset

The California Housing dataset contains **20,640 samples** and **8 numerical features** collected from the 1990 U.S. Census.

The features include:

| Feature | Description |
|---|---|
| MedInc | Median income in the district |
| HouseAge | Median house age |
| AveRooms | Average number of rooms per household |
| AveBedrms | Average number of bedrooms per household |
| Population | District population |
| AveOccup | Average number of household members |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |

The target variable is `MedHouseVal`, representing the median house value in units of $100,000.

## Project Workflow

1. **Data Loading:** Imported the California Housing dataset using Scikit-learn.
2. **Data Exploration:** Converted the dataset into Pandas DataFrames and explored its features.
3. **Data Splitting:** Divided the dataset into training (80%) and testing (20%) sets.
4. **Feature Scaling:** Applied StandardScaler to standardize the input features.
5. **Model Training:** Trained a Linear Regression model using the training dataset.
6. **Prediction:** Generated house price predictions using the test dataset.
7. **Model Evaluation:** Evaluated model performance using the R² score.

## Model Performance

The Linear Regression model achieved an R² score of approximately **0.61** on the test dataset.

This means the model explains approximately 61% of the variance in median house values.

## How to Run

Clone this repository:

```bash
git clone https://github.com/paulanader/california-housing-ai.git
```

Navigate to the project directory:

```bash
cd california-housing-ai
```

Install the required libraries:

```bash
pip install pandas scikit-learn jupyter
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `aimodel.ipynb` to explore the project and run the code.

## Repository Structure

```text
california-housing-ai/
│
├── aimodel.ipynb
└── README.md
```

## Author

Paula Nader

[GitHub](https://github.com/paulanader)
