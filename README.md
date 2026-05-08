# Part 2: Computer Vision Problem Formulation and CNN Prototype

## Problem Identification

### Selected Problem Type:
Image Classification

### Explanation

The dataset represents an image classification problem because each image belongs to one specific class.

The dataset contains four categories:

- normal
- scratch
- dent
- stain

The goal of the CNN model is to analyze an input image and predict which category it belongs to.

This is not object detection because the model does not draw bounding boxes around defects.

This is not semantic or instance segmentation because the model does not classify individual pixels.

Instead, the model assigns one label to the entire image, which makes this an image classification task.

---

## Project Objective

The objective of this project is to build a Convolutional Neural Network (CNN) model that can automatically identify manufacturing defects from product surface images.

The CNN learns visual patterns such as scratches, dents, and stains using convolution layers, pooling layers, activation functions, and dense layers.

---

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib