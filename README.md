🛒 SmartCart Segmentation System

Machine Learning-Based Customer Segmentation & Behavioral Analysis

📌 Project Overview

SmartCart Segmentation System is a Machine Learning project designed to analyze customer purchasing behavior and identify meaningful customer segments.

The project uses customer demographic information, purchasing history, and shopping activity to group customers based on their similarities and behavioral patterns.

By applying clustering algorithms, this project helps businesses understand different types of customers, identify purchasing trends, and make data-driven marketing decisions.

🎯 Project Objectives

* Analyze customer demographics and purchasing behavior.
* Identify patterns in customer shopping activities.
* Perform data cleaning and preprocessing.
* Create meaningful features from existing customer data.
* Apply dimensionality reduction using PCA.
* Identify optimal clusters using the Elbow Method and Silhouette Score.
* Segment customers using clustering algorithms.
* Analyze and characterize customer groups.
* Generate cluster summaries for better customer profiling.

🗂️ Dataset Information

The project uses customer shopping and marketing campaign data.

Dataset Details:

* Initial Records: 2,240
* Initial Features: 23
* Records After Outlier Removal: 2,236
* Features After Data Cleaning: 15

The dataset contains information such as:

* Customer Income
* Year of Birth
* Education
* Marital Status
* Purchase History
* Website Visits
* Store Purchases
* Customer Recency
* Marketing Campaign Response

🛠️ Technologies & Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

⚙️ Project Workflow

1. Data Loading & Exploration

* Imported the dataset using Pandas.
* Explored the dataset using head(), shape(), and info().
* Analyzed data types and missing values.

2. Data Preprocessing

* Handled missing values in the Income column.
* Cleaned inconsistent categorical values.
* Removed unnecessary columns.
* Checked and removed outliers.

3. Feature Engineering

Created meaningful features to improve customer analysis:

* Age
* Customer Tenure (Days)
* Total Spending
* Total Children

Also standardized categorical values for better analysis.

4. Exploratory Data Analysis (EDA)

Performed exploratory analysis using:

* Pair Plots
* Correlation Heatmap
* Data Visualization

These visualizations helped identify relationships and patterns among customer features.

5. Categorical Encoding

Applied One-Hot Encoding using OneHotEncoder to convert categorical variables into numerical representations.

6. Feature Scaling

Used StandardScaler to standardize numerical features before applying dimensionality reduction and clustering.

7. Dimensionality Reduction (PCA)

Applied Principal Component Analysis (PCA) to reduce the feature dimensions to three principal components.

Created a 3D visualization to understand customer data distribution.

8. Optimal Cluster Selection

Used two techniques to evaluate the number of clusters:

* Elbow Method
* Silhouette Score

The Elbow Method identified K = 4 as the selected cluster count.

9. Customer Clustering

Implemented two clustering algorithms:

K-Means Clustering

* Applied K-Means with four clusters.
* Assigned cluster labels to customers.
* Visualized customer groups in 3D.

Agglomerative Clustering

* Implemented hierarchical clustering.
* Used Ward linkage.
* Generated four customer clusters.
* Visualized the resulting customer groups.

10. Cluster Characterization

Analyzed customer groups using cluster labels and customer-related features to understand differences in purchasing behavior and customer characteristics.

11. Cluster Summary & Customer Segmentation Analysis

Generated a cluster summary using Pandas GroupBy and Mean operations to calculate the average values of customer features within each cluster.

Code:

cluster_summary = X.groupby("cluster").mean()
print(cluster_summary)

This analysis helps:

* Understand the characteristics of each customer segment.
* Compare average purchasing behavior across clusters.
* Identify differences between customer groups.
* Perform customer profiling.
* Generate insights for data-driven business strategies.

📊 Key Project Highlights

* Complete customer data preprocessing pipeline.
* Feature engineering for customer behavior analysis.
* Outlier detection and removal.
* Correlation analysis using Heatmap.
* Dimensionality reduction using PCA.
* Optimal cluster selection using the Elbow Method.
* Customer segmentation using K-Means.
* Hierarchical clustering using Agglomerative Clustering.
* 3D visualization of customer clusters.
* Cluster characterization and summary analysis.

💡 Business Applications

This project can help businesses:

* Understand customer purchasing patterns.
* Identify different customer groups.
* Improve targeted marketing strategies.
* Develop customer retention strategies.
* Make better business decisions using customer data.

📁 Project Structure

SmartCart-Segmentation-System/
│
├── README.md
├── SmartCart.ipynb
└── smartcart_customers.csv

Note: The dataset file should be placed in the project directory to run the notebook.

🚀 How to Run the Project

Step 1: Clone the repository

git clone https://github.com/shivnok/SmartCart-Segmentation-System.git

Step 2: Navigate to the project directory

cd SmartCart-Segmentation-System

Step 3: Install the required libraries

pip install pandas numpy matplotlib seaborn scikit-learn kneed jupyter

Step 4: Launch Jupyter Notebook

jupyter notebook

Step 5: Open SmartCart.ipynb and execute the cells.

👨‍💻 Author

Shivam Kumar

Machine Learning & AI Enthusiast

GitHub: https://github.com/shivnok

⸻

⭐ If you find this project interesting, feel free to explore the repository!
