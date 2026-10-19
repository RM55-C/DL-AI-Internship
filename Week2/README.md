# Week 2: Neural Network Comparison

## Project Overview
This mini project compares different neural network architectures and learning rates to understand their effect on classification performance.

The project uses the Two Moons dataset to train and evaluate a linear classifier and multiple multilayer perceptrons (MLPs). Different model configurations are tested to identify which performs best on the classification task.

## Objectives
- Understand the difference between a linear classifier and an MLP.
- Experiment with different hidden layer sizes.
- Compare the effect of different learning rates.
- Evaluate models using classification metrics.
- Visualize model performance and decision boundaries.

## Technologies Used
- Python
- PyTorch
- NumPy
- Matplotlib
- Pandas
- Scikit-learn
- Google Colab

## Dataset
The project uses the **Two Moons dataset**, generated using Scikit-learn's `make_moons()` function.

The dataset contains two classes arranged in a crescent-shaped pattern. It is useful for understanding how neural networks learn nonlinear decision boundaries.

## Models Compared
The following model configurations are evaluated:

1. Linear Classifier with learning rate 0.01
2. MLP with 8 hidden neurons and learning rate 0.01
3. MLP with 16 hidden neurons and learning rate 0.01
4. MLP with 32 hidden neurons and learning rate 0.01
5. MLP with 16 hidden neurons and learning rate 0.1

## Method
