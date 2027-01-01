# Wine Quality Estimation Using Machine Learning
What makes a wine good in terms of quality? Does alcohol content play a role? What about acidity and other chemical properties?
I explored these questions through my Wine Quality Estimation project.
The project uses a red wine dataset containing different physicochemical properties of wine. Using these properties, I explored patterns in the data and built Machine Learning models to estimate wine quality.
This project was also an opportunity for me to understand how Machine Learning works through practical implementation.

## Dataset
The project uses the Red Wine Quality dataset and White Wine dataset.
Red wine dataset:
- Original records: 1,599
- Features: 11 physicochemical properties
- Target variable: Quality
- Duplicate records were removed during data cleaning.
- Records after removing duplicates: 1,359
White wine dataset:
- Original records: 4898
- Features: 11 physicochemical properties
- Target variable: Quality
- Duplicate records were removed during data cleaning.
- Records after removing duplicates: 3961


## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow
1. Data loading and understanding
2. Data cleaning and duplicate removal
3. Exploratory Data Analysis (EDA)
4. Data visualisation
5. Correlation analysis
6. Model building
7. Model evaluation and comparison
8. Feature importance and explainability
9. Data drift demonstration

## Machine Learning Models
Three regression algorithms were implemented:
- Linear Regression
- Ridge Regression
- Lasso Regression
The models were evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Results
The Linear Regression model achieved the following results:
- MAE: 0.5041
- MSE: 0.4310
- RMSE: 0.6565
- R² Score: 0.3915
The Ridge and Lasso models were also trained and compared with Linear Regression.

## What I Learned
Through this project, I got hands-on experience with data cleaning, exploratory data analysis, visualisation and regression-based Machine Learning.
I also learned how to evaluate different models, understand feature importance and explore the concept of data drift.

## Project Files
- `Wine_Quality_Estimation_Project.ipynb` – Complete notebook with code and outputs.
- `Wine_Quality_Estimation_Project.py` – Python script.
- `winequality-red.csv` – Dataset used for the project.
- `winequality-white.csv` – Dataset used for the project.

## Conclusion
This project helped me understand how data analysis and Machine Learning can be applied to a real-world dataset.
It was a practical learning experience where I got to work through the complete process, from understanding the data to building and evaluating predictive models.
