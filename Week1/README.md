# Numerical Pattern Predictor

## Skill Nexis – Deep Learning Internship
### Week 1 Mini Project

## Project Overview

The Numerical Pattern Predictor is a simple deep learning project developed using PyTorch. The objective is to train a neural network to learn a numerical relationship from generated data and predict outputs for unseen inputs.

The model learns the relationship:

\[
y = 3x + 2
\]

Random noise is added to the generated data to make the learning task more realistic.

## Objectives

- Generate a numerical dataset using PyTorch.
- Divide the dataset into training, validation, and testing sets.
- Build and train a feedforward neural network.
- Compare the performance of different learning rates.
- Visualize training and validation loss.
- Evaluate predictions on unseen test data.

## Technologies Used

- Python
- PyTorch
- NumPy
- Matplotlib
- Google Colab

## Model Architecture

The neural network consists of:

1. Input layer with one numerical feature.
2. Hidden layer with 16 neurons and ReLU activation.
3. Output layer with one numerical prediction.

The model is trained using Mean Squared Error (MSE) as the loss function and Stochastic Gradient Descent (SGD) as the optimizer.

## Dataset

The dataset contains 500 generated numerical examples.

The input values are generated between -5 and 5, and the corresponding output values follow the relationship:

`y = 3x + 2 + random noise`

The dataset is divided into:

- Training data: 70%
- Validation data: 15%
- Testing data: 15%

## Learning Rate Comparison

Two learning rates are compared:

- 0.01
- 0.001

The validation loss curves are used to compare the learning behavior and prediction performance of the two models.

In this experiment, the learning rate 0.001 achieved a lower final validation loss than 0.01.

## Results and Visualizations

The project includes the following graphs:

- **Training and Validation Loss:** Shows how the model's loss changes during training.
- **Learning Rate Comparison:** Compares validation loss for the two learning rates.
- **Actual vs Predicted Values:** Visualizes the model's predictions against actual values from the test dataset.

The trained model is also tested using new numerical inputs to examine its ability to predict outputs for unseen examples.

## How to Run

1. Open the `Numerical_Pattern_Predictor.ipynb` notebook in Google Colab.
2. Run the notebook cells in order, starting from the imports and dataset generation.
3. Train the neural network and compare the learning rates.
4. Evaluate the model on the test dataset.
5. View the graphs and test predictions.

## Conclusion

This mini project demonstrates how a feedforward neural network can learn a numerical pattern from generated data and make predictions for unseen inputs.

The experiment also demonstrates the importance of selecting an appropriate learning rate and evaluating model performance using validation and test data.

## Author

Skill Nexis Deep Learning Internship – Week 1 Mini Project
