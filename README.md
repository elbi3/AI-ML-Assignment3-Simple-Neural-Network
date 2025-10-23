# 🧠 Handwritten Digit Classification with a Feedforward Neural Network 

- Author: El Brewster
- Framework: Tensorflow/Keras

---

## 🧭 Project Overview
This project builds and trains a simple FNN to classify handwritten numbers 0-9 using the MNIST dataset.
Each image is a 28x28 grayscale digit (0-9). The model learns to recognize the individual digit patterns and to predict the correct class label (0-9).

---

## 📋 Model Architecture Summary

This project's model is composed of four layers: an input layer, two hidden dense layers, and an output layer. The input layer consists of 784 neurons, each representing one pixel from the flattened 28x28 image. Both hidden dense layers contain 64 neurons and use the ReLU activation function. ReLU (Rectified Linear Unit) introduces non-linearity and helps the network learn complex relationships. The final output layer is 10 neurons (one for each digit class 0-9) and uses the Softmax activation function. Softmax converts output values into probabilities across the 10 digit classes.

---

## ⚙️ Model Training

To train the model, this project uses Categorical Cross-Entropy as the Loss Function, and the Adam optimizer. Training was performed for 5 Epochs with a batch size of 32. The M NISTataset Split is 60,000 training images and 10,000 test images.

---

## 🧪 Test Set Accuracy

After training for 5 epochs, the model was able to achieve about 97-98% test accuracy with a test loss of about 0.10. This adequately demonstrates that even a simple fully connected neural network can achieve strong performance on image classification tasks when properly normalized and trained.

---

![Prediction](image.png)

## 🧾 References

- [TensorFlow/Keras Documentation](https://www.tensorflow.org/api_docs/python/tf/keras/)
- [MNIST Dataset](http://yann.lecun.com/exdb/mnist/)
