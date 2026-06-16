# LeNet-5 for MNIST Handwritten Digit Classification

## Overview

This project implements the LeNet-5 Convolutional Neural Network (CNN) architecture for handwritten digit recognition using the MNIST dataset. The model is built using TensorFlow/Keras and trained to classify grayscale images of digits from 0 to 9.

## Dataset

The project uses the MNIST dataset, which contains:

* 60,000 training images
* 10,000 testing images
* Image size: 28 × 28 pixels
* 10 digit classes (0–9)

## Architecture

LeNet-5 consists of the following layers:

1. Convolution Layer (6 filters, 5×5, tanh)
2. Average Pooling Layer (2×2)
3. Convolution Layer (16 filters, 5×5, tanh)
4. Average Pooling Layer (2×2)
5. Flatten Layer
6. Fully Connected Layer (120 neurons, tanh)
7. Fully Connected Layer (84 neurons, tanh)
8. Output Layer (10 neurons, softmax)

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib

## Project Workflow

### 1. Data Loading

Load the MNIST dataset directly from TensorFlow.

### 2. Data Preprocessing

* Normalize pixel values to the range [0, 1]
* Reshape images for CNN input
* Convert images to the required input dimensions

### 3. Model Building

Construct the LeNet-5 architecture using Keras Sequential API.

### 4. Model Training

Train the model using:

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Evaluation Metric: Accuracy

### 5. Model Evaluation

Evaluate the trained model on the MNIST test dataset.

### 6. Prediction

Predict handwritten digits from test samples and visualize the results.

## Results

| Metric            | Value   |
| ----------------- | ------- |
| Training Accuracy | ~99%    |
| Test Accuracy     | ~98–99% |

*Actual results may vary depending on training parameters and random initialization.*

## Sample Prediction

The trained model can predict handwritten digits and output the most probable class among the ten digit categories.

## How to Run

### Install Dependencies

```bash
pip install tensorflow numpy matplotlib
```

### Run the Project

```bash
python lenet_mnist.py
```

## Folder Structure

```text
LeNet-MNIST/
│
├── lenet_mnist.py
├── README.md
├── requirements.txt
└── outputs/
    ├── training_accuracy.png
    └── sample_predictions.png
```

## Learning Outcomes

* Understanding Convolutional Neural Networks (CNNs)
* Implementing the LeNet-5 architecture
* Image preprocessing for deep learning
* Training and evaluating neural networks
* Performing handwritten digit classification

## Future Enhancements

* Hyperparameter tuning
* Model comparison with modern CNN architectures
* Real-time handwritten digit recognition using a webcam
* Deployment using Flask or Streamlit

## Author

Nandhitha

This project demonstrates the implementation of the classic LeNet-5 architecture for image classification and serves as a foundation for learning deep learning and computer vision concepts.
