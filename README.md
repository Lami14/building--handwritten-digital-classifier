MNIST Character Recognition (PyTorch)
Overview
This project implements a handwritten digit recognition system using the MNIST dataset and PyTorch. A fully connected neural network is trained to classify digits (0–9), achieving over 97% test accuracy.
Dataset
MNIST Handwritten Digits
Training samples: 60,000
Test samples: 10,000
Image size: 28×28 (grayscale)
Preprocessing
Convert images to tensors
Normalize using MNIST mean and standard deviation
Flatten images into 784-dimensional vectors
Model
Fully connected neural network (MLP)
Hidden layers: 512 → 256 (tuned to 1024 → 512)
Activation: ReLU
Loss: CrossEntropyLoss
Optimizer: Adam
Epochs: 5
Results
Test Accuracy: ~97.4%
Precision, Recall, and F1-score confirm strong classification performance
Model Saving
The trained model is saved and reloaded using PyTorch:
Copy code

./data/trained_model.pth
How to Run
Copy code
Bash
pip install torch torchvision matplotlib scikit-learn
python main.py
Technologies
Python · PyTorch · Torchvision · NumPy · Matplotlib · Scikit-learn
Author
Lamla Mhlana
