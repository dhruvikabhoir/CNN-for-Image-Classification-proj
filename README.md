🎯 Project Objective

The objective of this project is to build a Convolutional Neural Network (CNN) capable of classifying images into 10 different categories using the CIFAR-10 dataset.

The model learns image features automatically through convolutional and pooling layers.

📊 Dataset Information

This project uses the CIFAR-10 dataset.

Total images: 60,000
Training images: 50,000
Testing images: 10,000
Image dimensions: 32 × 32 pixels
Number of classes: 10

Classes: Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck.

🧠 Model Architecture

The project uses a 3-layer Convolutional Neural Network.

The architecture includes:

Convolutional layers for feature extraction.
ReLU activation functions.
Max Pooling layers for dimensionality reduction.
Fully Connected layers for classification.
Softmax activation for predicting the 10 classes.

Data augmentation and early stopping are used during training to improve generalization.

🛠️ Technologies Used
Python
TensorFlow
Keras
NumPy
Matplotlib
Google Colab
📈 Model Performance

The model achieves approximately 65–75% test accuracy, as described in the project overview.

Training and validation accuracy and loss graphs are included in this repository to visualize model performance.

🚀 How to Run the Project
Clone this repository:
bash
git clone YOUR_REPOSITORY_URL

Open CNN.ipynb in Google Colab or Jupyter Notebook.
Install the required libraries if needed:
bash
pip install tensorflow numpy matplotlib

Run all notebook cells.
The CIFAR-10 dataset will be loaded automatically through Keras.
🔮 Future Improvements
Experiment with deeper CNN architectures.
Apply batch normalization and dropout.
Tune hyperparameters to improve accuracy.
Experiment with transfer learning.
Improve image preprocessing and data augmentation.
👨‍💻 Author

Created as a Deep Learning and Image Classification project using Python and TensorFlow.
# 🖼️ CNN Image Classifier on CIFAR-10
![Python](https://img.shields.io/badge/Python-3-blue) ![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange) ![Colab](https://img.shields.io/badge/Run%20on-Google%20Colab-F9AB00)

A simple 3-layer CNN that sorts 32×32 images into 10 classes (airplane, cat, dog, ship...), trained with data augmentation and early stopping.

- 📦 **Dataset:** [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html), 60,000 images, loaded automatically through `keras.datasets`
- 📁 **Files:** `CNN.ipynb` (all the code) and `README.md`
- ▶️ **Run in Colab:** upload `CNN.ipynb` → Runtime → Change runtime type → **T4 GPU** → Runtime → **Run all**
- 🎯 **Expected accuracy:** about **65–72%** on the test set (12 epochs, roughly 6–8 minutes)

### 📊 Results
![Training graph](images/training_graph.png) ![Confusion matrix](images/confusion_matrix.png) ![Wrong predictions](images/wrong_predictions.png)
