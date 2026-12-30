📊 Customer Segmentation Using Unsupervised Learning
🎯 1. Project Overview
The Customer Segmentation project focuses on analysing customer purchasing behaviour using machine learning techniques. It uses historical online retail transaction data to identify different groups of customers based on their shopping patterns, purchase frequency and spending habits.
- Uses Unsupervised Machine Learning to discover customer groups.
- Applies RFM Analysis to understand customer behaviour.
- Implements three clustering algorithms: K-Means, Agglomerative Clustering and DBSCAN.
- Compares clustering performance using evaluation metrics.
- Provides customer personas to support business and marketing decisions.
🎯 2. Main Objectives
- To understand customer purchasing patterns from retail transaction data.
- To clean and prepare the dataset for machine learning.
- To calculate Recency, Frequency and Monetary values for each customer.
- To apply different clustering algorithms to group similar customers.
- To compare clustering algorithms and identify suitable segmentation results.
- To develop business strategies based on customer segments.
📁 3. Dataset Description
The project uses the Online Retail II dataset, which contains historical customer transaction information.

Important dataset columns:
Column	Description
Invoice	Unique transaction or invoice number
StockCode	Product identification code
Description	Product name or description
Quantity	Number of products purchased
InvoiceDate	Date and time of transaction
Price	Price per product
Customer ID	Unique customer identification
Country	Customer's country
Dataset preparation includes:
- Selecting transactions from the United Kingdom.
- Removing records with missing Customer IDs.
- Removing cancelled invoices.
- Removing zero or negative quantities and prices.
- Creating a new column called TotalPrice.
Formula:
TotalPrice = Quantity \times UnitPrice


🧹 4. Data Cleaning and Preprocessing
Data cleaning is performed to improve the quality and reliability of the dataset.
- Removed missing and invalid customer records.
- Filtered cancelled transactions.
- Removed incorrect transaction values.
- Converted transaction dates into the appropriate date format.
- Created customer-level data for further analysis.
- Handled outliers using the IQR method.
- Applied log transformation to Frequency and Monetary values.
- Used StandardScaler to standardise the RFM features.
📈 5. Exploratory Data Analysis (EDA)
EDA helps understand the dataset before applying clustering algorithms.

The following analyses are performed:
- Country Analysis: Identifies countries with the highest number of orders.
- Monthly Transactions: Analyses changes in customer transactions over time.
- Customer Spending: Identifies customers based on their total spending.
- Order Analysis: Examines customer purchase frequency.
- Histograms: Understands the distribution of quantity, price and transaction values.
- Pareto Analysis: Studies whether a small percentage of customers contributes a large percentage of total revenue.
👥 6. RFM Analysis
RFM analysis is used to measure customer behaviour through three important factors.
Recency
Number of days since the customer's last purchase. Lower recency generally indicates a more recently active customer.
Frequency
Number of unique invoices or orders placed by a customer. Higher frequency indicates more frequent purchasing.
Monetary
Total amount spent by a customer. Higher monetary value indicates greater customer spending.
The reference date used for calculating Recency is 31 December 2011.
🤖 7. Machine Learning Algorithms
Three unsupervised learning algorithms are applied to segment customers.
A. K-Means Clustering
- Groups customers into a predefined number of clusters.
- Uses similarity and distance between customer RFM values.
- Uses the Elbow Method to examine the suitable number of clusters.
- Uses Silhouette Score to evaluate cluster separation.
- Visualises customer groups using 2D and 3D plots.
- Helps identify different customer purchasing patterns.
B. Agglomerative Hierarchical Clustering
- Creates customer groups using a hierarchical approach.
- Starts with individual customers and progressively combines similar groups.
- Uses a dendrogram to visualise cluster relationships.
- Compares Ward, Complete and Average linkage methods.
- Helps understand the relationship between different customer groups.
C. DBSCAN Clustering
- Groups customers based on density and neighbouring points.
- Does not require a predefined number of clusters.
- Identifies unusual customers as noise or outliers.
- Uses an Epsilon (eps) value and min_samples parameter.
- Uses a k-nearest-neighbour distance plot to help select parameters.
- Compares different parameter combinations using evaluation metrics.
📊 8. Model Evaluation and Comparison
The performance of clustering algorithms is compared using three important evaluation metrics.
Evaluation Metric	Meaning	Better Result
Silhouette Score	Measures how well-separated the clusters are.	Higher
Davies-Bouldin Index	Measures similarity between clusters.	Lower
Calinski-Harabasz Index	Measures cluster separation and compactness.	Higher
Additional analysis:
- Compares the quality of K-Means, Agglomerative and DBSCAN.
- Checks K-Means stability using different random seeds.
- Analyses the cluster profiles.
- Identifies which algorithm provides useful customer segmentation.
🏷️ 9. Customer Segmentation and Personas
After clustering, customers are grouped according to their purchasing behaviour.

Possible customer personas include:
- High-Value Customers: Customers with high spending and frequent purchases.
-  Loyal Customers: Customers who regularly purchase products.
-  Regular Customers: Customers with moderate purchase activity.
- At-Risk Customers: Customers who have not purchased recently.
-  Low-Activity Customers: Customers with low purchase frequency and spending.
These are illustrative persona categories. Final labels should be verified against the actual cluster profiles generated by the notebook.
💼 10. Business Applications
Customer segmentation helps businesses make better marketing and customer management decisions.
-  Provide special rewards and offers to high-value customers.
-  Send personalised promotions to regular customers.
-  Create re-engagement campaigns for inactive customers.
-  Improve customer loyalty and retention.
-  Understand customer spending behaviour.
-  Plan targeted marketing campaigns.
- Improve sales and revenue opportunities.
💾 11. Model Saving and Prediction
The project also includes a basic deployment-oriented workflow.
- Saves the trained K-Means model.
- Saves the fitted StandardScaler.
- Saves the customer persona mapping.
- Creates a prediction function named predict_segment().
- Uses Recency, Frequency and Monetary values as input.
- Tests the prediction function using five hypothetical customers.
This allows new customer records to be assigned to an existing K-Means segment.
🏆 12. Final Conclusion
The Customer Segmentation project demonstrates how unsupervised machine learning can be used to understand customer purchasing behaviour and identify meaningful customer groups.

By combining RFM analysis with K-Means, Agglomerative and DBSCAN clustering, the project provides different approaches to customer segmentation. Model evaluation and customer profiling help identify useful patterns in the retail dataset.

Overall, this project helps businesses understand their customers, improve marketing strategies, increase customer retention and make data-driven business decisions.