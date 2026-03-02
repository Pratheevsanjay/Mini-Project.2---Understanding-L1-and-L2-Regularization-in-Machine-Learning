# Mini-Project.2---Understanding-L1-and-L2-Regularization-in-Machine-Learning
This notebook explains the mathematical intuition and practical implementation of L1 (Lasso) and L2 (Ridge) regularization techniques. It compares their effects on model coefficients and overfitting.
📌 Project Overview

This project explains and demonstrates L1 (Lasso) and L2 (Ridge) Regularization techniques in Machine Learning.

Regularization is used to reduce overfitting by adding a penalty term to the loss function. This notebook focuses on understanding the mathematical intuition and practical implementation of L1 and L2 penalties using Python and Scikit-Learn.

🎯 Objectives

Understand the problem of overfitting

Learn the concept of regularization

Differentiate between L1 and L2 penalties

Observe how regularization affects model coefficients

Implement regularization using Scikit-Learn

🧠 Concepts Covered
🔹 What is Overfitting?

Overfitting occurs when a model performs well on training data but poorly on unseen data because it captures noise instead of the true pattern.

🔹 L1 Regularization (Lasso)

L1 adds the absolute value of coefficients to the loss function:


Loss=RSS+λ∑∣w∣

Key Characteristics:

Shrinks coefficients

Can reduce some coefficients to exactly zero

Performs feature selection

🔹 L2 Regularization (Ridge)

L2 adds the squared value of coefficients to the loss function:


Loss=RSS+λ∑w²

Key Characteristics:

Shrinks coefficients

Does NOT make coefficients zero

Reduces model complexity smoothly

⚖️ Key Differences Between L1 and L2
Feature	L1 (Lasso)	L2 (Ridge)
Penalty Type	Absolute value	Squared value
Feature Selection	Yes	No
Coefficient Shrinkage	Can become zero	Never zero
Best For	High dimensional data	Multicollinearity problems
🛠️ Technologies & Libraries Used

Python

NumPy

Pandas

Matplotlib

Seaborn

Scikit-Learn

📊 Project Workflow

Data Loading

Data Preprocessing

Implementing Regularization

Comparing Coefficients

Model Evaluation

Performance Comparison

📉 Evaluation Metrics

Mean Squared Error (MSE)

R² Score

Comparison of coefficient values

🚀 How to Run the Project

Clone the repository:

git clone https://github.com/yourusername/yourrepositoryname.git

Install required libraries:

pip install numpy pandas matplotlib seaborn scikit-learn

Open the notebook:

jupyter notebook

Run all cells sequentially.

📚 Learning Outcomes

After completing this project, you will:

Understand the mathematical intuition behind regularization

Know when to use L1 vs L2

Reduce overfitting using penalty techniques

Interpret the impact of λ (lambda) on model performance

Improve model generalization
