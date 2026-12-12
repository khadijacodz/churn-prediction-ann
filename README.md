# Customer Churn Prediction with an ANN

A simple Artificial Neural Network built with TensorFlow/Keras that predicts
whether a telecom customer will leave.

- Dataset: Telco Customer Churn (Kaggle)
- Model: Dense(16, ReLU) -> Dense(8, ReLU) -> Dense(1, Sigmoid)
- Tools: Python, pandas, scikit-learn, TensorFlow/Keras, Google Colab
- Result: about 77.6% accuracy on the test set
- Note: the model catches about 55% of customers who actually leave,
  because the data is imbalanced.

Built as part of my AI course assignment on neural network applications.
