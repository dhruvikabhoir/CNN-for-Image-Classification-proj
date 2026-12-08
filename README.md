# 🖼️ CNN Image Classifier on CIFAR-10
![Python](https://img.shields.io/badge/Python-3-blue) ![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange) ![Colab](https://img.shields.io/badge/Run%20on-Google%20Colab-F9AB00)

A simple 3-layer CNN that sorts 32×32 images into 10 classes (airplane, cat, dog, ship...), trained with data augmentation and early stopping.

- 📦 **Dataset:** [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html), 60,000 images, loaded automatically through `keras.datasets`
- 📁 **Files:** `CNN.ipynb` (all the code) and `README.md`
- ▶️ **Run in Colab:** upload `CNN.ipynb` → Runtime → Change runtime type → **T4 GPU** → Runtime → **Run all**
- 🎯 **Expected accuracy:** about **65–72%** on the test set (12 epochs, roughly 6–8 minutes)

### 📊 Results
![Training graph](images/training_graph.png) ![Confusion matrix](images/confusion_matrix.png) ![Wrong predictions](images/wrong_predictions.png)