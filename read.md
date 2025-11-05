Plant Disease Detection

This project implements a Plant Disease Detection system using computer vision and deep learning techniques. The workflow includes image preprocessing, clustering, feature extraction, and training a classification model to identify plant leaf diseases.

Project Overview

The notebook performs the following major steps:

1. Load and Visualize Images

Reads plant leaf images from dataset

Displays original images for inspection

2. Image Pre-processing

Techniques applied to enhance disease features:

K-Means Clustering for segmenting diseased leaf areas

RGB Adjustment

HSV Color Space Separation

Edge Detection Filters

3. Model Training

Loads training dataset of diseased and healthy plant leaves

Trains a deep learning model using:

TensorFlow / Keras

Convolutional Neural Networks (CNN)

4. Validation & Evaluation

Tests model performance on validation data

Visualizes accuracy/loss metrics

Displays predictions on sample images

5. Dataset

The dataset used in this project:

Plant Disease Recognition Dataset
Link:
https://www.kaggle.com/datasets/rashikrahmanpritom/plant-disease-recognition-dataset

Dependencies

This project uses the following key libraries:

Python

TensorFlow / Keras

NumPy

OpenCV

Scikit-learn

Matplotlib

Seaborn

OS library

Install required libraries:

pip install tensorflow numpy opencv-python scikit-learn matplotlib seaborn

Usage

Download dataset from Kaggle link above

Place the dataset into your working directory

Run the Jupyter Notebook (Plant_Disease_Detection.ipynb)

Follow the step-by-step code execution cells

Output

The notebook outputs:

Segmented leaf images

Edge-detected and color-space processed images

Model training graphs

Disease prediction results

Future Improvements

Deploy model via web UI / mobile app

Increase dataset size for higher accuracy

Use transfer learning (e.g., EfficientNet, ResNet)