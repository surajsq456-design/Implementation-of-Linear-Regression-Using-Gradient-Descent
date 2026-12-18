# Implementation-of-Linear-Regression-Using-Gradient-Descent

## AIM:
To write a program to predict the profit of a city using the linear regression model with gradient descent.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
### Algorithm: Linear Regression Using Gradient Descent

1. Start the program and import the required libraries.
2. Initialize the dataset, slope, intercept, learning rate, and number of epochs.
3. Calculate predicted values and compute the gradients for slope and intercept.
4. Update the slope and intercept iteratively using gradient descent.
5. Predict the output values, display the results, and plot the regression line. 

## Program:
```
Program to implement the linear regression using gradient descent.
Developed by: Suraj R
RegisterNumber: 212225220112  
import numpy as np
import matplotlib.pyplot as plt

# Dataset
X = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 5, 4, 5])

# Initialize parameters
m = 0
b = 0
learning_rate = 0.01
epochs = 1000
n = len(X)

# Gradient Descent
for i in range(epochs):
    y_pred = m * X + b

    dm = (-2 / n) * np.sum(X * (y - y_pred))
    db = (-2 / n) * np.sum(y - y_pred)

    m = m - learning_rate * dm
    b = b - learning_rate * db

# Predict values
y_pred = m * X + b

print("Slope (m):", round(m, 2))
print("Intercept (b):", round(b, 2))
print("Predicted values:", np.round(y_pred, 2))

# Plot the regression line
plt.scatter(X, y, color="blue", label="Actual Data")
plt.plot(X, y_pred, color="red", label="Regression Line")
plt.xlabel("X")
plt.ylabel("Y")
plt.title("Linear Regression Using Gradient Descent")
plt.legend()
plt.show()

```

## Output:
<img width="740" height="520" alt="image" src="https://github.com/user-attachments/assets/37db563f-9706-48c5-ba2e-f3975e6f0a4a" />


## Result:
Thus the program to implement the linear regression using gradient descent is written and verified using python programming.
