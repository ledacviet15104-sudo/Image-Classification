# Image Classification using CNN and Vision Transformer

## Overview

This project explores deep learning models for image classification using Convolutional Neural Network (CNN) and Vision Transformer (ViT).

The experiments are implemented using Python and PyTorch on Google Colab with GPU acceleration.

## Project Structure

```text
Image-Classification/
├── CNN_ViT_CIFAR.ipynb
└── README.md
```

## Datasets

### CIFAR-10

- Training images: 50,000
- Test images: 10,000
- Number of classes: 10
- Image size: 32 × 32

### CIFAR-100

- Training images: 50,000
- Test images: 10,000
- Number of classes: 100
- Image size: 32 × 32

## Models

### 1. CNN – CIFAR-10

A Convolutional Neural Network with three convolutional layers, ReLU activation, max pooling, dropout and fully connected layers.

The model was trained for 10 epochs using the Adam optimizer.

### 2. Vision Transformer – CIFAR-100

The pretrained model `google/vit-base-patch16-224` was loaded from Hugging Face.

The ViT backbone was frozen and the classification head was trained on a subset of CIFAR-100.

- Training subset: 10,000 images
- Test subset: 2,000 images
- Epochs: 1
- Batch size: 64

## Experimental Results

| Model | Dataset | Test Accuracy |
|---|---|---:|
| CNN | CIFAR-10 | 73.44% |
| ViT | CIFAR-100 | 91.15% |

Note: The two models were evaluated on different datasets and different test set sizes. Therefore, their accuracy values should not be directly compared.

## Technologies

- Python
- PyTorch
- Google Colab
- Hugging Face Transformers
- CIFAR-10
- CIFAR-100

## How to Run

Open the notebook using Google Colab:

[Open CNN and ViT Notebook](https://colab.research.google.com/)

Upload `CNN_ViT_CIFAR.ipynb` to Colab, select a GPU runtime, and run the notebook cells.

## Author

Lê Đắc Việt
