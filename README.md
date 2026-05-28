# Adversarial Attacks and Robust Training in PyTorch

This repository contains a comprehensive deep learning implementation focused on evaluating and enhancing the robustness of Convolutional Neural Networks (CNNs) against adversarial attacks. The project explores the vulnerability of standard vision models and implements defense mechanisms to mitigate the impact of malicious perturbations using the CIFAR-10 dataset.

*This project was developed as part of the Deep Learning course taught by Dr. Ahmad Kalhor at the University of Tehran (2026).*

## Architecture & Methodology
The pipeline is structured to systematically train, attack, and defend deep learning models:
* **Target Models:** Two distinct architectures are evaluated: a custom `SimpleCNN` and a pre-trained `ResNet-18` (adapted for 10-class classification).
* **Dataset:** All experiments are conducted on the [CIFAR-10 Dataset](https://www.cs.toronto.edu/~kriz/cifar.html), a widely recognized benchmark consisting of 60,000 32x32 color images across 10 distinct classes (50,000 training images and 10,000 test images).
* **Adversarial Attacks:** The vulnerability of the models is tested using White-box attack algorithms, specifically the **Fast Gradient Sign Method (FGSM)** and **Projected Gradient Descent (PGD)** across various perturbation magnitudes.
* **Adversarial Training:** A robust defense mechanism is implemented by augmenting the training loop with PGD-generated adversarial examples, significantly improving the models' resilience to subsequent attacks.

## Dependencies
The model requires a Python environment configured with the following primary libraries[cite: 2]:
* `torch` and `torchvision` (for model building, pre-trained weights, and dataset management)[cite: 2]
* `numpy` and `pandas` (for numerical operations and structured data analysis)[cite: 2]
* `matplotlib` (for plotting training curves and visualizing adversarial effects)[cite: 2]
* `tqdm` (for training loop visualizations)[cite: 2]



----

*This implementation is provided for educational and academic research purposes.*

## 