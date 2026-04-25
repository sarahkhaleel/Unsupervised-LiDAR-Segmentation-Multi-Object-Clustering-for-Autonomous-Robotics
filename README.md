# Unsupervised LiDAR Segmentation Multi-Object Clustering for Autonomous Robotics

This repository demonstrates the implementation of **K-Means Clustering** to segment raw 2D/3D LiDAR sensor data. The project focuses on how a robot can autonomously identify the number of objects in its environment using **Inertia (WCSS)** analysis and the **Elbow Method**.

## The Robotics Problem
A robot’s LiDAR sensor produces thousands of "points" (coordinates) per second. To navigate, the robot must determine:
1. **How many objects** are around it? (Finding the optimal $K$)
2. **Where** is the center of each object? (Calculating Centroids)

## Technical Implementation

### 1. Mathematical Foundation: WCSS
To evaluate cluster compactness, we calculate the **Within-Cluster Sum of Squares (WCSS)**, also known as **Inertia**:

$$WCSS = \sum_{j=1}^{K} \sum_{i \in C_j} \| x_i - \mu_j \|^2$$

### 2. The Elbow Method
By iterating through a range of $K$ values (generally: 1–10 or 1-15 for 1000s of input points), we identify the "Elbow", the point of diminishing returns where adding more clusters no longer significantly reduces the WCSS. This is how the robot dynamically "decides" how many obstacles it sees.

## Numerical Walkthrough
In this project, I validate the algorithm using a 4-point LiDAR sample:
- **Points**: A(1,1), B(1,2), C(5,8), D(6,8)
- **At K=1**: WCSS is high (~63.48) as the robot groups distant points together.
- **At K=2**: WCSS drops sharply to 1.0. This is the **Elbow**, identifying two distinct objects.

## Tech Stack
- **Python 3.x**
- **NumPy**: For coordinate vectorization and distance math.
- **Matplotlib**: For visualizing LiDAR point clouds and Elbow plots.
- **Scikit-Learn**: For the `KMeans` implementation.

## Results
The project generates:
1. A **Scatter Plot** of raw LiDAR points vs. clustered objects.
2. An **Inertia Graph** showing the Elbow at the optimal $K$.

---
*Created as part of my exploration into Machine Learning for Robotics.*
