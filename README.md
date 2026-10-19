# Skill Nexis — Deep Learning Internship

## Overview

This repository contains the assignments, mini-projects, and major project completed during the four-week Skill Nexis Deep Learning internship.

The program covered neural network fundamentals, classification, computer vision, Convolutional Neural Networks (CNNs), model evaluation, and the development of an image-classification application using a custom dataset.

The internship projects were implemented primarily using **Python, PyTorch, Google Colab, and Gradio**.

## Internship Objectives

- Understand the fundamentals of deep learning and neural networks.
- Build and train neural network models using PyTorch.
- Apply classification techniques to numerical and image datasets.
- Compare different model architectures and evaluate their performance.
- Understand training, validation, testing, and error analysis.
- Develop an image-classification application using a custom dataset.
- Present project results through notebooks, visualizations, and a demonstration interface.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Programming and model implementation |
| PyTorch | Neural network development and training |
| Google Colab | Cloud-based notebook environment |
| NumPy | Numerical operations and data handling |
| Matplotlib | Data visualization and training graphs |
| Scikit-learn | Evaluation metrics and confusion matrices |
| Torchvision | Image datasets and preprocessing |
| Gradio | Interactive image-classification interface |

## Week 1 — Neural Network Foundations & PyTorch

### Topics Covered

- Introduction to deep learning and its applications
- Neurons, weights, biases, and layers
- Activation functions and tensors
- Forward propagation and loss functions
- Gradient descent and introductory backpropagation
- Training loops and dataset splitting

### Assignment 1: Understanding and Training a Neural Network

The assignment focused on understanding the components of a neural network and training a model on synthetic regression data.

Tasks included:

- Explaining basic neural network concepts.
- Performing tensor creation, reshaping, multiplication, and indexing.
- Training a neural network on synthetic data.
- Plotting training and validation loss.
- Comparing model performance using two learning rates.

### Mini Project 1: Numerical Pattern Predictor

A neural network was developed to learn patterns from generated numerical data and predict outputs for unseen inputs.

The project demonstrated data preparation, model training, prediction, and the comparison of actual and predicted values.

**Project deliverables:** Notebook, actual-versus-predicted graph, loss curve, and a short explanation of the results.

## Week 2 — Classification & Improving Neural Networks

### Topics Covered

- Binary and multiclass classification
- Hidden layers and nonlinear activation functions
- Classification loss functions
- Accuracy, precision, and recall
- Confusion matrices
- Underfitting and overfitting
- Model selection using validation data

### Assignment 2: Neural Network Comparison

A classifier was built using a synthetic two-class dataset.

The assignment involved:

- Comparing a linear model with a neural network using nonlinear activations.
- Experimenting with hidden-layer sizes and learning rates.
- Recording results in a comparison table.
- Identifying the better-performing model based on measured results.

### Mini Project 2: Handwritten Digit Classifier

A fully connected neural network was trained on the MNIST dataset to recognize handwritten digits from 0 to 9.

The project included:

- Loading and preprocessing the MNIST dataset.
- Training a neural network for digit classification.
- Displaying sample predictions.
- Evaluating test accuracy.
- Generating a confusion matrix.
- Inspecting at least five incorrect predictions and discussing possible reasons.

**Project deliverables:** Working notebook, sample predictions, test metrics, confusion matrix, and error analysis.

## Week 3 — Computer Vision & Convolutional Neural Networks

### Topics Covered

- Image representation using tensors
- Image normalization
- Convolution operations and filters
- Padding and pooling
- CNN architecture
- Training and validation curves
- Classification metrics and prediction galleries

### Assignment 3: Build and Evaluate a CNN

A CNN was developed using Fashion-MNIST and compared with a fully connected neural network baseline.

The assignment involved:

- Loading and visualizing clothing images.
- Preprocessing and normalizing image data.
- Building a CNN using convolution, activation, pooling, and classifier layers.
- Training a fully connected baseline.
- Comparing both models using suitable evaluation metrics.
- Plotting training and validation curves.
- Identifying and explaining five misclassified test images.

### Mini Project 3: Fashion Item Recognition

The project focused on recognizing clothing categories such as shirts, trousers, bags, and footwear from Fashion-MNIST images.

**Project deliverables:** Working notebook, prediction gallery, CNN-versus-baseline comparison table, training and validation curves, five misclassified examples with explanations, and a saved model.

## Week 4 — Custom Datasets & Major Project

### Topics Covered

- Organizing custom image datasets
- Image preprocessing and data augmentation
- Preventing duplicate images across dataset splits
- Saving and loading trained models
- Predicting classes for new images
- Building a demonstration interface
- Documenting model limitations

### Assignment 4: Final Model Evaluation

The final evaluation assignment involved:

- Documenting the dataset source, class distribution, and split sizes.
- Comparing at least two model configurations.
- Plotting training and validation graphs.
- Reporting final test accuracy and per-class results.
- Inspecting failure examples and suggesting improvements.

### Major Project: Waste Image Classification System

A
