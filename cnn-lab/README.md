# 🖼️ Convolutional Neural Networks Lab — TensorFlow & PyTorch on MNIST

[![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange.svg?logo=tensorflow)](https://www.tensorflow.org/) [![PyTorch](https://img.shields.io/badge/PyTorch-lightgrey.svg?logo=pytorch)](https://pytorch.org/) [![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg?logo=jupyter)](https://jupyter.org/)

A lab exploring convolutional neural networks (CNNs) for image classification, implemented in both **TensorFlow/Keras** and **PyTorch**, evaluated on MNIST. Companion lab to *Machine Learning Fundamentals: A Concise Introduction* by H. Jiang (Cambridge University Press).

> **Status:** Reference / study notebook. The worked examples (6.1–6.4) are implemented; the exercises (Problem 6.1 and 6.2) are left as open problems for further practice and are not yet solved in this notebook.

## 📖 Contents

### I. Using TensorFlow
- **Example 6.1** — A CNN built with Keras' Sequential API, benchmarked against a fully-connected network on MNIST (99.08% test accuracy achieved).
- **Example 6.2** — A deeper CNN architecture (per Figure 8.23 in the textbook), also evaluated on MNIST.

### II. Using PyTorch
- **Example 6.3** — The Example 6.2 architecture reimplemented directly in PyTorch (manual `nn.Module` + training loop, with an SGD optimizer and step LR scheduler).
- **Example 6.4** — The same model rebuilt using `torchkeras`, a Keras-style high-level wrapper for PyTorch, including custom accuracy metrics and learning-curve plotting.

### Exercises (not yet completed)
- **Problem 6.1**: Re-run the Example 6.2 (TensorFlow) or Example 6.3 (PyTorch) CNN on CPU instead of GPU and compare training times (1–2 epochs recommended to save time).
- **Problem 6.2**: Implement a CNN per Figure 8.23 and evaluate it on CIFAR-10, experimenting with architecture variations to improve performance.

## 📁 Repository Structure

```
cnn-lab/
│
├── README.md
└── notebooks/
    └── W26_Project6_Convolutional_Neural_Networks.ipynb
```

## 🚀 Running

Designed for Google Colab (uses GPU-accelerated TensorFlow/PyTorch and installs `datasets`, `torchkeras` inline).

```bash
pip install tensorflow torch torchvision torchkeras datasets matplotlib pandas
jupyter notebook notebooks/W26_Project6_Convolutional_Neural_Networks.ipynb
```

If running locally without a GPU, switch `device = torch.device("cuda")` to `torch.device("cpu")` in the PyTorch sections — training will take noticeably longer.

## 📚 Reference

H. Jiang, *Machine Learning Fundamentals: A Concise Introduction*, Cambridge University Press. Lab designed to accompany Chapter 8 (Convolutional Neural Networks) of the textbook.

## 👨‍💻 Author

**Vedansh Patel**
