# Titanic-Data-Visualization-Dashboard
📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) and data visualization using the Titanic dataset.

The main objective is to analyze passenger survival patterns through data cleaning, feature engineering, and different types of visualizations using Python.

🎯 Project Objectives

Load and explore the Titanic dataset.
Handle missing values and clean the data.
Perform simple feature engineering.
Analyze passenger survival patterns.
Create multiple visualizations.
Communicate important insights through charts.

🛠️ Technologies Used

Python
Pandas
NumPy
Matplotlib
Seaborn
Jupyter Notebook

🧹 Data Cleaning

The following preprocessing steps were performed:

Handled missing Age values using median.
Filled missing Embarked values using mode.
Removed the Deck column due to excessive missing values.
Checked the dataset for remaining missing values.

⚙️ Feature Engineering

Created two new features:

FamilySize: Calculated using SibSp + Parch + 1.
AgeGroup: Categorized passengers into Child, Teenager, Adult, Middle Age, and Senior.

📊 Data Visualizations

The project includes the following charts:

Overall Survival Distribution – Shows survived and non-survived passengers.
Survival by Gender – Compares male and female survival rates.
Survival by Passenger Class – Analyzes survival rates across passenger classes.
Age Distribution – Shows the age distribution of passengers.
Survival by Age Group – Compares survival rates across age categories.
Survival by Family Size – Examines the relationship between family size and survival.
Correlation Heatmap – Displays correlations between numerical variables.
Combined Dashboard – Presents important visualizations together.

💡 Key Insights

Female passengers had a higher survival rate than male passengers.
First-class passengers had better survival chances.
Children generally had relatively higher survival rates.
Family size was associated with passenger survival.
Fare and passenger class showed relationships with survival.

▶️ How to Run This Project

Clone this repository:
bash
git clone YOUR_GITHUB_REPOSITORY_URL

Navigate to the project folder:
bash
cd Titanic-Data-Visualization

Install the required libraries:
bash
pip install pandas numpy matplotlib seaborn jupyter

Start Jupyter Notebook:
bash
jupyter notebook

Open Titanic_Data_Visualization_Dashboard.ipynb and run all cells.

📈 Project Outcome

This project demonstrates practical skills in data cleaning, feature engineering, exploratory data analysis, and data visualization using Python.

It helps understand how data visualization can be used to discover patterns and communicate meaningful insights.

👨‍💻 Author

SUSHMA
