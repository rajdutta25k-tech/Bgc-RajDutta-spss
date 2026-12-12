Gym Membership Renewal Prediction Using IBM SPSS Modeler
⸻
1.	Project Overview
This project focuses on predicting gym membership renewal using IBM SPSS Modeler. It uses data analysis and machine learning techniques to understand member behaviour and identify whether a gym member is likely to renew their membership.
The project uses the C5.0 Decision Tree algorithm to build a predictive model.
2.	Business Problem and Objective
Business Problem
Gym businesses often face difficulties retaining existing members. Some members renew their memberships, while others discontinue them. Identifying members who may not renew can help gym management improve customer retention.
Objective
The main objective is to analyse gym membership data and predict membership renewal based on different member-related factors.
3.	Key Objectives
•	Analyse gym membership data.
•	Understand member characteristics and behaviour.
•	Identify factors affecting membership renewal.
•	Visualise membership patterns using charts and graphs.
•	Develop a prediction model using the C5.0 algorithm.
•	Evaluate the performance of the prediction model.
4.	Repository Structure
The GitHub repository contains the following files:
Gym-Membership-Renewal-Prediction/ │ ├── Dataset/ │ └── Gym_Membership_Dataset.csv │ ├── Problem_Statement.pdf │ ├── IBM_Modeler_Stream.str │ ├── Documentation/ │ └── IBM_SPSS_Process_Report.pdf │ └── README.md
5.	Dataset and Data Quality Challenges
The project uses a CSV dataset containing 500 gym membership records and 16 fields.
The dataset includes information about gym members, such as age, gender, membership type, attendance percentage and membership renewal status.
The target variable is Renewed_Membership.
Data Quality Checks
Data quality is an important part of the project. The following aspects are considered during data preparation:
•	Checking missing or incomplete values.
•	Verifying data types and field formats.
•	Identifying duplicate records.
•	Checking unusual or inconsistent values.
•	Ensuring the target variable is correctly defined.
The Data Audit node in IBM SPSS Modeler is used to examine the dataset.
6.	SPSS Modeler Stream Architecture (CRISP-DM)
The project follows the CRISP-DM (Cross-Industry Standard Process for Data Mining) methodology.
Main Phases
1.	Business Understanding: Understanding the problem of gym membership renewal.
2.	Data Understanding: Exploring the dataset using the Data Audit node.
3.	Data Preparation: Selecting fields, defining roles and preparing the data.
4.	Modelling: Applying the C5.0 Decision Tree algorithm.
5.	Evaluation: Evaluating model performance using accuracy, confusion matrix, AUC and Gini.
6.	Deployment: Presenting the results and documenting the project.
Stream Architecture
The IBM SPSS Modeler stream includes:
•	Var. File – Imports the CSV dataset.
•	Type – Defines field types and roles.
•	Data Audit – Examines data quality.
•	Partition – Divides data into training and testing sets.
•	C5.0 – Builds the decision tree prediction model.
•	Analysis – Evaluates model performance.
•	Matrix – Displays actual and predicted classifications.
•	Distribution – Shows the distribution of membership renewal.
•	Histogram – Visualises age distribution.
•	Graphboard – Creates visual comparisons of membership and renewal patterns.
7.	Documentation
The project documentation PDF includes:
•	Dataset introduction.
•	Data import and preparation.
•	Explanation of each IBM SPSS Modeler node.
•	Stream architecture.
•	Graphs and visualisations.
•	Decision Tree model.
•	Model evaluation and results.
•	Final conclusion.
8.	How to Run the Project
9.	Install and open IBM SPSS Modeler.
10.	Download the project dataset and stream from this repository.
11.	Open the .str stream file in IBM SPSS Modeler.
12.	Ensure the dataset file path is correctly connected.
13.	Run the required nodes in the stream.
14.	Generate the C5.0 model.
15.	Review the graphs, confusion matrix and evaluation results.
16.	Conclusion
This project demonstrates how IBM SPSS Modeler can be used to analyse gym membership data and predict membership renewal.
The C5.0 Decision Tree algorithm helps identify patterns in member behaviour. The findings can support gym management in understanding membership trends and improving member retention strategies.
⸻
Author Details
•	RAJ DUTTA BBA General The Bhawanipur Global Campus

