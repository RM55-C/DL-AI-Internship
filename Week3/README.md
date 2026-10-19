# Week 3: Fashion Item Recognition

## Project Overview
This mini project focuses on building and evaluating a deep learning model for image classification using the Fashion-MNIST dataset.

A Convolutional Neural Network (CNN) and a Fully Connected Neural Network are implemented and compared to understand how different architectures perform on clothing image recognition.

## Objectives
- Load and visualize Fashion-MNIST images.
- Build a CNN for clothing classification.
- Compare the CNN with a fully connected baseline.
- Plot training and validation loss curves.
- Generate a prediction gallery.
- Inspect and explain five misclassified examples.
- Save the trained CNN model.

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Pandas
- Scikit-learn
- Google Colab

## Dataset
The project uses the Fashion-MNIST dataset, which contains grayscale images of clothing and footwear.

Each image is 28 × 28 pixels and belongs to one of ten categories:

- T-shirt/top
- Trouser
- Pullover
- Dress
- Coat
- Sandal
- Shirt
- Sneaker
- Bag
- Ankle boot

## Models Implemented

### 1. Fully Connected Neural Network
A baseline model that flattens image pixels and processes them through dense layers for classification.

### 2. Convolutional Neural Network
A CNN that uses convolutional and pooling layers to learn image features before classifying clothing categories.

## Project Workflow
1. Load the Fashion-MNIST dataset.
2. Visualize sample clothing images.
3. Split the data into training, validation, and testing sets.
4. Implement the fully connected neural network.
5. Implement the CNN architecture.
6. Train both models and record their training and validation losses.
7. Compare model performance using classification metrics.
8. Generate a prediction gallery showing actual and predicted categories.
9. Inspect five misclassified examples.
10. Save the trained CNN model.

## Evaluation
The models are evaluated using classification accuracy, precision, recall, and loss.

The comparison table contains the actual test performance of the fully connected model and CNN.

## Visualizations
- Fashion-MNIST sample images
- Training and validation loss curves
- Model comparison table and graph
- Prediction gallery
- Five misclassified examples

## Saved Model
The trained CNN model is saved as:

`fashion_cnn.pth`

## Conclusion
This project demonstrates the application of convolutional neural networks to image classification using Fashion-MNIST. Comparing the CNN with a fully connected baseline helps understand how convolutional and pooling layers learn spatial features from clothing images.

The prediction gallery and misclassified examples provide insight into the model's classification performance and the clothing categories that may be difficult to distinguish.
