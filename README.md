# ML_MODEL_SCRATCH_IMPLEMENTATION
This repository contains from-scratch implementations of two fundamental machine learning algorithms:

Linear Regression

K-Nearest Neighbors (KNN)

The goal of this project is to deeply understand how these algorithms work internally without relying on libraries like scikit-learn.

🚀 Features
🔹 Linear Regression (From Scratch)

Implemented using pure Python + NumPy

Supports:

Gradient Descent

Cost Function (MSE)

Learning rate tuning

Visualizes:

Regression line

Loss convergence

🔹 K-Nearest Neighbors (KNN) (From Scratch)

Distance metrics implemented:

Euclidean Distance

Manhattan Distance

Supports:

Classification

Configurable value of K

Includes:

Accuracy evaluation

Majority voting logic

🧠 What I Learned

While building this project, I gained a deep understanding of:

How gradient descent actually updates weights

The math behind Mean Squared Error (MSE)

How distance metrics affect KNN performance

Bias–variance tradeoff in simple models

Why scaling/normalization is important for KNN

📁 Project Structure
├── linear_regression/
│   ├── linear_regression.py
│   ├── utils.py
│   └── demo.ipynb
│
├── knn/
│   ├── knn.py
│   ├── distance_metrics.py
│   └── demo.ipynb
│
└── README.md

⚙️ Installation & Setup
git clone https://github.com/your-username/ml-from-scratch.git
cd ml-from-scratch
pip install -r requirements.txt

▶️ Usage
📌 Run Linear Regression
from linear_regression.linear_regression import LinearRegression

model = LinearRegression(lr=0.01, epochs=1000)
model.fit(X_train, y_train)

predictions = model.predict(X_test)

📌 Run KNN
from knn.knn import KNN

model = KNN(k=5)
model.fit(X_train, y_train)

predictions = model.predict(X_test)

📈 Sample Output

Linear regression line fitting data points

KNN classification boundaries

Accuracy scores on test dataset

(You can add screenshots/plots here)

🛠 Tech Stack

Python 🐍

NumPy

Matplotlib (for visualization)

🎯 Future Improvements

Add Logistic Regression from scratch

Add Decision Tree implementation

Add cross-validation support

Optimize KNN using KD-Tree

🤝 Contributing

Contributions are welcome!
Feel free to fork the repo and submit a PR.
