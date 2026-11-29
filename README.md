# PneumoniaMNIST
# Pneumonia Classification Using a Convolutional Neural Network

This repository contains a Python-based convolutional neural network (CNN) model for classification of chest X-ray images using the PneumoniaMNIST dataset.

The workflow demonstrates foundational concepts in deep learning and biomedical image analysis, including image preprocessing, convolutional feature extraction, supervised learning, and model performance evaluation.

## Biological Background

Pneumonia is an infection of the lungs that can cause inflammation and abnormalities visible in chest X-ray images.

Convolutional neural networks are used in biomedical image analysis to identify spatial patterns associated with disease. This project demonstrates foundational concepts in automated feature extraction and medical image classification using chest X-ray images.

## Workflow Overview

The workflow performs the following steps:

1. Download the PneumoniaMNIST dataset
2. Apply image transformations and normalization
3. Load the training, validation, and test datasets
4. Examine the distribution of normal and pneumonia cases
5. Develop a convolutional neural network for binary classification
6. Train the model using cross-entropy loss and the Adam optimizer
7. Evaluate model performance using the validation dataset
8. Compute classification accuracy and loss using the test dataset

## Dataset

The PneumoniaMNIST dataset contains 28 × 28 grayscale chest X-ray images classified as normal or pneumonia.

The predefined dataset partitions include:

- Training dataset: 4,708 images
- Validation dataset: 524 images
- Test dataset: 624 images


## Files

### `PneumoniaMNIST.ipynb`

Python notebook containing dataset preparation, CNN development, model training, validation, and classification performance evaluation.

## Tools and Technologies

- Python
- PyTorch
- Torchvision
- MedMNIST
- NumPy
- Google Colab
- Git and GitHub
- Convolutional neural networks (CNNs)

## Example Results

The baseline CNN was trained over five epochs using a batch size of 128 and a learning rate of 0.001.

Model evaluation produced the following results:

- Final training loss: 0.1043
- Final validation loss: 0.1117
- Test loss: 0.4295
- Test classification accuracy: 85.42%

Results may vary between training runs.

## Usage

Open `PneumoniaMNIST.ipynb` in Google Colab.

Install the required dataset dependency:

`pip install medmnist`

Execute the notebook cells sequentially to prepare the dataset, train the model, and evaluate classification performance.

## References

- Géron, A. (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly Media.
- MedMNIST: https://medmnist.com/
- PyTorch: https://pytorch.org/




























