# Customer-Segmentation-using-KMeans-Clustering
📌 Project Overview

This project applies KMeans Clustering to segment customers based on behavioral features such as Annual Income and Spending Score. The main goal is to identify distinct customer groups that can be used for targeted marketing strategies.
📁 Dataset

    The dataset used includes features such as:

        Gender

        Age

        Annual Income

        Spending Score

    Data was preprocessed using label encoding (for categorical data) and feature scaling.

🔍 Objectives

    Understand customer behaviors and purchasing patterns.

    Use the Elbow Method to determine the optimal number of clusters.

    Visualize customer segments in 2D space using key features.

🧪 Technologies & Tools

    Python

    pandas, numpy

    scikit-learn

    matplotlib

    seaborn (optional)

📊 Methodology

    Data Cleaning:

        Handled missing values and encoded categorical features.

    Feature Scaling:

        StandardScaler was used to normalize numerical features.

    KMeans Clustering:

        Clustering performed for k = 1 to 10.

        Optimal k determined using the Elbow Method.

    Visualization:

        Scatter plot used to visualize customer segments.

🖼️ Sample Output
<img src="elbow_plot.png" alt="Elbow Method" width="400"> <img src="customer_segments.png" alt="Customer Segments" width="400">
📈 Results

    The Elbow Method suggested k = 5 as the optimal number of clusters.

    Distinct clusters were observed, representing different customer groups.
