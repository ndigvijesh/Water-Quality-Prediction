# Water Quality Prediction and Analysis

## 1. Project Overview
This project uses Machine Learning algorithms to predict water potability based on different water-quality parameters.

The objective is to analyze water-quality data and classify water samples as potable or non-potable.

## 2. Dataset
The dataset contains 3276 records and 9 input features.

Features:
- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity

Target:
- Potability (0 = Non-Potable, 1 = Potable)

## 3. Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## 4. Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree
3. Random Forest

## 5. Model Performance

| Algorithm | Accuracy |
|---|---:|
| Logistic Regression | 60.98% |
| Decision Tree | 60.52% |
| Random Forest | 64.33% |

Random Forest achieved the highest accuracy among the three models.

## 6. Project Workflow
1. Dataset loading
2. Data exploration
3. Missing-value analysis
4. Data visualization
5. Data preprocessing
6. Train-test splitting
7. Model training
8. Model evaluation
9. Feature importance analysis
10. Sample prediction
11. Model saving

## 7. How to Run
1. Clone or download this repository.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Open `Water_Quality_Analysis.ipynb` in Jupyter Notebook or VS Code.
4. Run the notebook cells.

## 8. Project Limitations
The model's accuracy is limited by the dataset and selected algorithms. Predictions should not be treated as proof that drinking water is safe.

## 9. Disclaimer
This project is developed for educational purposes. Actual drinking-water safety must be verified through certified laboratory testing.