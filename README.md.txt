BoomBikes Linear Regression Project
Objective
This project aims to build a Multiple Linear Regression model to predict the daily demand for shared bikes in the US market for BoomBikes. The goal is to understand which factors influence demand and how these can help optimize business strategies after the COVID-19 pandemic.

Dataset Description
The dataset contains information on:
	•	Weather conditions (temperature, humidity, windspeed, etc.)
	•	Calendar features (season, month, weekday, year)
	•	Total daily bike rentals (cnt), which serves as the target variable.
Data Source: Provided as part of the course assignment.

Business Goal
To help BoomBikes:
	•	Identify key factors affecting bike rental demand.
	•	Predict future demand for better resource planning.
	•	Develop targeted marketing and operational strategies.

Steps Performed
	1	Data Understanding & Cleaning
	◦	Checked for null values and data inconsistencies.
	◦	Converted categorical codes (season, weathersit) to labels.
	◦	Created dummy variables for categorical columns.
	2	Exploratory Data Analysis (EDA)
	◦	Analyzed correlations between variables.
	◦	Visualized demand trends across seasons, months, and weekdays.
	3	Model Building
	◦	Built a Multiple Linear Regression model using scikit-learn.
	◦	Checked for multicollinearity using VIF.
	◦	Performed residual analysis to validate model assumptions.
	4	Model Evaluation
	◦	Evaluated model performance using R² score on the test set.
	◦	Final R² Score on Test Data: 0.832 (indicating a strong fit).

Key Insights
	•	Demand is higher during spring and fall seasons.
	•	Weekends and Fridays show increased rentals.
	•	Yearly growth trend is evident, reflecting rising popularity.
	•	Temperature positively impacts demand, while humidity and windspeed reduce it.

Files Submitted
	1	BoomBikes_Linear_Regression.ipynb – Model building and evaluation notebook.
	2	Linear_Regression_Subjective_Answers_SiddharthPonkshe.pdf – Subjective question answers.
	3	README.md – Project overview and submission guide.

Tools Used
	•	Python (Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, statsmodels)
	•	Jupyter Notebook
	•	GitHub (for submission)

Author
Siddharth Ponkshe MBA in Product Management | Specialization in AI & ML
