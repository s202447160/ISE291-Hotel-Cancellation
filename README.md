Predicting Hotel Booking Cancellations

Course: ISE-291 – Introduction to Data Science
Term: 261

Project Overview

This project focuses on predicting hotel booking cancellations using data analytics and machine learning. Understanding cancellation patterns can help hotels improve their planning, manage reservations, and reduce potential revenue losses.

Project Objectives

* Identify factors associated with hotel booking cancellations.
* Analyze and visualize booking patterns.
* Develop a classification model to predict cancellations.
* Evaluate the model using appropriate performance metrics.

Methodology

The project follows the data analytics lifecycle, including:

1. Data discovery and understanding.
2. Data quality assessment and cleaning.
3. Data preparation and feature encoding.
4. Exploratory Data Analysis (EDA).
5. Machine learning and model evaluation.
6. Interpretation and communication of results.

The final Random Forest model was optimized using grid search and balanced class weights.

Dataset

The Hotel Booking Demand dataset contains 119,390 original records and 32 variables. After data cleaning, 84,832 records were retained for analysis and modelling.

Key Findings

Random Forest was selected as the final prediction model and achieved the following test results:

Evaluation Metric	Result
Recall	75.7%
F1 Score	0.584
ROC-AUC	0.790

The model successfully identified approximately 75.7% of actual cancellations. These results demonstrate the potential of machine learning to support hotel reservation management and business decision-making.

Repository Contents

* ISE291_Project_Report.ipynb: Project code and analysis.
* ISE291_Project_Report.html: Executed project report.
* data/: Original and processed datasets.
* requirements.txt: Required Python libraries.
* Project presentation files.

How to Run

Install the required libraries:

pip install -r requirements.txt

Open the Jupyter Notebook and run all cells.

The random seed is fixed at 42 for reproducibility.

Team Members

* Dalya Maqbool Alalyani – Part A
* Lara Alamri – Part B

Data Source

Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. Data in Brief, 22, 41–49.

DOI: 10.1016/j.dib.2018.11.126
