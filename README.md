# Neural Networks & Deep Learning — Coursework Repository

**Institution:** Aristotle University of Thessaloniki (AUTH) — School of Electrical and Computer Engineering (ECE)  
**Course:** Neural Networks & Deep Learning

---

## Overview

This repository contains implementations of Convolutional Neural Networks (CNNs), Support Vector Machines (SVMs), and Radial Basis Function Neural Networks (RBFNNs) applied to image classification tasks, primarily using the CIFAR-10 dataset. Each project includes comparative evaluations against baseline classifiers (K-Nearest Neighbors, Nearest Centroid) and is accompanied by a technical report.

---

## Repository Structure

```
Neural-Networks-Deep-Learning/
│
├── 01-CNN-Image-Classification/
│   ├── train_cnn_cifar10.ipynb
│   └── report_cnn_cifar10.pdf
│
├── 02-SVM-Image-Classification/
│   ├── svm_classifier.ipynb
│   └── report_svm_cifar10.pdf
│
├── 03-RBFNN-Classification/
│   ├── train_rbfnn_classifier.ipynb
│   └── report_rbfnn_classification.pdf
│
└── README.md
```

### Project Descriptions

**01-CNN-Image-Classification**  
Multiclass image classification on CIFAR-10 using Convolutional Neural Networks. Covers architecture design, training procedure, and hyperparameter tuning. Includes baseline performance comparisons with K-Nearest Neighbors (KNN) and Nearest Centroid (NC).

**02-SVM-Image-Classification**  
Binary and multiclass classification on CIFAR-10 using Support Vector Machines with different kernel functions. Includes performance comparisons with a Multilayer Perceptron (MLP), KNN, and Nearest Centroid (NC).

**03-RBFNN-Classification**  
Implementation of a Radial Basis Function Neural Network (RBFNN) for non-linear data classification. Analyzes the effect of hidden layer parameters (number of centers, spread) and compares classification performance against KNN and Nearest Centroid baselines.

---

## Technologies Used

- Python 3.x
- NumPy
- Scikit-Learn
- Matplotlib
- PyTorch / TensorFlow *(retain whichever framework was used)*
- CIFAR-10 dataset (loaded via `torchvision.datasets` or `tensorflow.keras.datasets`)

---

## How to Run

Clone the repository and navigate to the desired project folder:

```bash
git clone https://github.com/eleanazeri/Neural-Networks-Deep-Learning.git
cd Neural-Networks-Deep-Learning
```

Navigate to a specific project and open the notebook:

```bash
# Example: CNN on CIFAR-10
cd 01-CNN-Image-Classification
jupyter notebook train_cnn_cifar10.ipynb

# Example: SVM classifier
cd 02-SVM-Image-Classification
jupyter notebook svm_classifier.ipynb

# Example: RBFNN
cd 03-RBFNN-Classification
jupyter notebook train_rbfnn_classifier.ipynb
```

> Dependencies can be installed via:
> ```bash
> pip install numpy scikit-learn matplotlib torch torchvision
> ```

---

## Reports

Each project directory contains a detailed technical PDF report documenting the methodology, experimental results, and analysis.

| Directory                     | Report File                        |
|-------------------------------|------------------------------------|
| 01-CNN-Image-Classification   | report_cnn_cifar10.pdf          |
| 02-SVM-Image-Classification   | report_svm_cifar10.pdf          |
| 03-RBFNN-Classification       | report_rbfnn_classification.pdf |

---

## License

This repository is submitted as academic coursework for the Neural Networks & Deep Learning course at the Aristotle University of Thessaloniki (ECE AUTH). All code and reports are the original work of the author. Redistribution or reuse for academic submission purposes is not permitted.
