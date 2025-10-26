🩺 Breast Cancer Classification

A machine learning project for classifying breast cancer tumors as benign (non-cancerous) or malignant (cancerous) using the Breast Cancer Wisconsin Dataset from scikit-learn.

📘 Overview

This project demonstrates how machine learning can be used to assist in early cancer diagnosis.
The goal is to build a predictive system that can analyze a patient’s tumor features and predict whether the tumor is likely benign or malignant.

The notebook walks through:

Data loading and exploration

Feature analysis and preprocessing

Model training and evaluation

Building a predictive system

🧩 Dataset

Source: Breast Cancer Wisconsin (Diagnostic) Dataset (available in sklearn.datasets)

Classes:

0 — Benign

1 — Malignant

Features: 30 numerical features computed from a digitized image of a fine needle aspirate (FNA) of a breast mass.

⚙️ Technologies Used

Python 3

NumPy, Pandas — Data handling

Matplotlib, Seaborn — Data visualization

Scikit-learn — Machine Learning (train-test split, models, metrics)

🧠 Machine Learning Pipeline

Load and explore the dataset

Split into training and testing sets

Train models (e.g., Logistic Regression, SVM, or other classifiers)

Evaluate model accuracy and performance metrics

Build a simple predictive system to classify new data

📊 Results

The trained model achieves high accuracy in distinguishing between benign and malignant tumors, demonstrating the effectiveness of classical ML methods for structured medical data.

(You can add your actual accuracy score here, e.g., “Model achieved 97.4% accuracy on the test set.”)

🚀 How to Run
# Clone the repository
git clone https://github.com/<your-username>/breast-cancer-classification.git

# Navigate to project folder
cd breast-cancer-classification

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook breast_Cancer_classfication.ipynb

🧾 Requirements
numpy
pandas
matplotlib
scikit-learn

📈 Future Improvements

Add feature importance analysis

Try deep learning models (e.g., simple ANN)

Deploy as a web app using Streamlit or Flask

👨‍💻 Author

Vivek Kumar
B.Tech in Computer Science and Engineering
