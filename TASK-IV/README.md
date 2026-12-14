    *PROBLEM STATEMENT:* 

Customer retention is an important factor in the success of a real estate agency. Losing existing customers can affect business revenue, long-term relationships, and overall growth.
The objective of this project is to develop a Machine Learning-based Customer Churn Prediction System that identifies customers who are likely to discontinue their relationship with a real estate agency.
The system uses historical customer information, including demographics, property details, financial records, service interactions, and customer satisfaction, to identify patterns associated with customer churn.
The primary goal is to predict whether a customer will stay with or leave the agency, helping the business identify potential risks and take proactive retention measures.

    *SOLUTION:*

To address this problem, a supervised machine learning approach is used to develop a binary classification model.
The project follows these steps:
1. Data Understanding:Examine the dataset, understand its features, identify the target variable, and study the available customer information.
2. Data Cleaning:Handle duplicate records, missing values, inconsistent categories, incorrect values, and data type issues.
3. Exploratory Data Analysis (EDA):Analyse customer characteristics and identify patterns and relationships between customer attributes and churn.
4. Data Preprocessing:Separate numerical and categorical features, apply appropriate encoding, handle missing values, and scale numerical features.
5. Model Development:Implement a K-Nearest Neighbors (KNN) Classifier to predict customer churn using historical customer data.
6. Model Evaluation:Evaluate the model using Accuracy, Precision, Recall, F1-score, and a Confusion Matrix.
7. Model Optimization:Experiment with different K values to identify a suitable configuration based on validation performance.
8. Business Recommendations:Use the model's predictions and identified churn patterns to suggest customer retention strategies.
The final objective is to provide the agency with a data-driven approach to identifying customers at risk of leaving and improving customer retention.

    *BUSINESS RECOMMENDATION:*

Based on the analysis, the real estate agency should focus on the following actions to improve customer retention:
1. Improve Customer Satisfaction:Prioritize customers reporting dissatisfaction by collecting feedback, understanding their concerns, and providing personalized support.
2. Resolve Complaints Faster:Customers with more complaints and longer issue-resolution times show higher churn rates. Improve maintenance response times and establish a proper complaint-resolution process.
3. Strengthen Customer Relationships:Regularly follow up with customers, especially those who have not been contacted recently, to understand their needs and maintain engagement.
4. Improve Payment Experience:Identify customers with repeated late payments and provide timely reminders, flexible payment options, or appropriate assistance.
5. Review Basic Service Plans:The Basic plan has a higher observed churn rate than Standard and Premium plans. Review its services, pricing, and customer benefits to identify possible improvements.
6. Introduce Early Retention Measures:Identify customers showing signs of dissatisfaction or exploring alternative properties and contact them before they decide to leave.
7. Monitor Customer Retention:Track churn rates, customer feedback, complaint resolution times, and the effectiveness of retention campaigns regularly.

    *CONCLUSION:*

The agency should shift from a reactive approach to a proactive customer retention strategy.
- Use customer data to identify potential churn risks.
- Prioritize dissatisfied customers and unresolved complaints.
- Improve service quality and customer communication.
- Introduce targeted retention strategies instead of offering discounts to everyone.
- Regularly monitor retention performance and refine business strategies based on results.

    **NOTE:**

The current KNN model achieves approximately 68% accuracy and 34% recall on validation data. It requires further improvement before being relied upon for actual retention decisions. Business recommendations should therefore be supported by customer feedback and continued data analysis.