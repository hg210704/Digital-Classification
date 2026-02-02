# Digit Classification
About:
A neural network built from scratch using NumPy to classify handwritten digits from the MNIST dataset, without any ML/DL frameworks.
This project implements a fully connected neural network using only NumPy.
Its purpose is to understand the internal workings of neural networks by manually coding forward propagation, backpropagation, and gradient descent.

Project Overview
Dataset: MNIST handwritten digits
Input: 28×28 grayscale images (flattened to 784 features)
Output: Digit classes (0–9)
Method: Custom neural network trained using gradient descent

Result
The model achieves strong classification accuracy on the MNIST test set and produces stable predictions using Softmax output probabilities.
Results may vary slightly due to random weight initialization.
