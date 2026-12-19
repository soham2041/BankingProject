**Project Overview**

The purpose of this project was to identify the demographics of customers involved in a bank's marketing campaign and determine whether the bank was successful in convincing customers to subscribe to term deposits.

**Project Objectives**
- Understand customer demographics and characteristics.
- Identify different customer segments.
- Evaluate the effectiveness of the bank's marketing campaign.
- Identify key factors influencing customer subscriptions.
- Visualise customer metrics through an interactive dashboard.
  
**Project Background**
The objective was to build a sample dashboard displaying key customer metrics and insights using Decision Tree and K-Means Clustering algorithms. The Python code involves multiple steps, including data preprocessing, exploratory data analysis, model development, evaluation and dashboard development.

**Machine Learning Algorithms**

**K-Means Clustering**
- Used the Elbow Method and Average Silhouette Score to determine the optimal number of clusters.
- Adjusted the number of clusters based on the evaluation results.
- Identified different customer segments based on their characteristics.
- In hindsight, I could have assigned meaningful names to each cluster to improve the interpretation of customer segments.

**Decision Tree**
- Used the Classification and Regression Trees (CART) algorithm.
- Applied a classification tree as the target variable indicates whether a customer subscribed to a term deposit.
- The algorithm captures relationships between different customer characteristics and their likelihood of subscribing.
- Identified key factors influencing customer subscription decisions.

**Live Application**
The application is deployed using AWS Elastic Beanstalk.
