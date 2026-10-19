# Waste Image Classification System

## Overview

The Waste Image Classification System is a deep learning project developed as part of the Skill Nexis Deep Learning Week 4 program.

The project uses Convolutional Neural Networks (CNNs) to classify waste images into different categories. It includes dataset preprocessing, model training, evaluation, comparison of two CNN configurations, and a Gradio interface for image-based predictions.

## Objectives

- Prepare and preprocess a waste image dataset.
- Train a baseline CNN and an improved CNN.
- Compare the performance of both models.
- Evaluate classification results using test accuracy, a confusion matrix, and a classification report.
- Develop a Gradio interface for uploading waste images and viewing predictions.

## Dataset

The project uses the **RealWaste dataset**, containing 4,752 images across nine categories:

- Cardboard
- Food Organics
- Glass
- Metal
- Miscellaneous Trash
- Paper
- Plastic
- Textile Trash
- Vegetation

### Dataset Split

| Dataset | Number of Images |
|---|---:|
| Training | 3,326 |
| Validation | 712 |
| Testing | 714 |
| **Total** | **4,752** |

The dataset was divided into training, validation, and testing sets using a 70:15:15 split.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- Pandas
- Gradio
- Google Colab

## Model Architecture

### Baseline CNN

The baseline CNN includes:

- Two convolutional layers
- ReLU activation functions
- Max-pooling layers
- Fully connected classification layers

### Improved CNN

The improved CNN includes:

- Three convolutional layers
- ReLU activation functions
- Max-pooling layers
- A dropout layer
- Fully connected classification layers

Both models were trained using the Adam optimizer and Cross Entropy Loss.

## Model Evaluation

The baseline CNN and improved CNN were evaluated using the test dataset.

| Model | Test Accuracy |
|---|---:|
| Baseline CNN | 62.32% |
| Improved CNN | 65.69% |

The improved CNN achieved a higher test accuracy than the baseline CNN.

Additional evaluation includes:

- Confusion matrix
- Classification report
- Precision, recall, and F1-score
- Misclassified image examples
- Training and validation loss and accuracy graphs

## Gradio Interface

The project includes a Gradio interface that allows users to:

1. Upload a waste image.
2. Process the image using the trained CNN.
3. View the predicted waste category.
4. View the model's prediction score.

The interface was tested using sample waste images, including plastic and metal waste.

**Note:** The model's prediction score does not guarantee that the predicted category is correct.

## Project Files

The main project files include:

- `Week_4_Waste_Image_Classification.ipynb` — Complete Google Colab notebook containing dataset preparation, model training, evaluation, and Gradio interface code.
- `waste_classifier.pth` — Saved trained model.
- `README.md` — Project documentation.

The dataset must also be available to run the notebook. The trained model file does not contain the complete original dataset.

## How to Run

### 1. Open the Notebook

Open `Week_4_Waste_Image_Classification.ipynb` in Google Colab.

### 2. Prepare the Dataset

Download and extract the RealWaste dataset. Place the dataset in the directory expected by the notebook.

### 3. Run the Notebook

Execute the notebook cells in order to:

- Load and preprocess the dataset.
- Split the dataset.
- Train the baseline CNN.
- Train the improved CNN.
- Evaluate and compare the models.
- Generate the confusion matrix and classification report.
- Launch the Gradio interface.

### 4. Test the Interface

Upload a waste image through Gradio and examine the predicted category and prediction score.

## Limitations

- Classification performance varies across waste categories.
- Visually similar materials may be misclassified.
- Prediction scores are not guarantees of correctness.
- Model performance depends on the quality and diversity of the dataset.

## Conclusion

The Waste Image Classification System demonstrates how CNNs can be used for waste image classification.

The project includes dataset preprocessing, model training, comparison of two CNN configurations, evaluation, and a Gradio prediction interface.

The improved CNN achieved a test accuracy of 65.69%, compared with 62.32% for the baseline CNN.

The project also highlights the importance of evaluating individual waste categories and analyzing misclassified images.

## Acknowledgment

This project was developed as part of the Skill Nexis Deep Learning Week 4 program using the RealWaste dataset and Python-based deep learning tools.
