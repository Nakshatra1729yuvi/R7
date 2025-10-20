# R7 - Routed Neural Networks 🧠

A PyTorch implementation of **Routed Neural Networks**, where a routing mechanism selectively activates neurons based on learned importance. The model dynamically routes information through the network using attention-based gating.

## 🎯 Project Overview

This project implements R7 (Routed-7), a neural network architecture that uses a routing mechanism to selectively activate neurons. Instead of processing all neurons in a layer, the network learns to route information through the most relevant neurons for each input.

## ✨ Features

- **Selective Neuron Routing**: Dynamic neuron activation based on input
- **Attention-based Gating**: Learns which neurons are important for each sample
- **Multi-dataset Support**: Trained and tested on FashionMNIST and MNIST
- **Efficient Architecture**: Reduces computational overhead by selective activation
- **Visualization**: Includes routing pattern analysis and performance metrics

## 🏗️ Architecture

The R7 network consists of:
- Input layer: 784 features (28x28 images flattened)
- Hidden layer: 128 neurons with routing mechanism
- Output layer: 10 classes
- Routing gates: Learnable parameters that determine neuron importance

## 🚀 Setup

### Prerequisites
```bash
pip install torch torchvision numpy matplotlib
```

### Installation
```bash
git clone https://github.com/Nakshatra1729yuvi/R7.git
cd R7
```

## 💻 Usage

Open and run the Jupyter notebook:
```bash
jupyter notebook R7.ipynb
```

The notebook contains:
1. Model architecture definition
2. Training loop with routing mechanism
3. Evaluation on FashionMNIST and MNIST
4. Visualization of routing patterns
5. Performance analysis

## 📊 Results

The model demonstrates:
- Effective learning on both FashionMNIST and MNIST datasets
- Dynamic routing patterns that adapt to different input types
- Competitive accuracy while maintaining efficient computation
- Clear visualization of which neurons are activated for different classes

## 📁 Repository Structure

```
R7/
├── R7.ipynb          # Main implementation notebook
├── LICENSE           # Project license
└── README.md         # This file
```

## 🔬 Key Concepts

**Routing Mechanism**: Unlike traditional neural networks where all neurons process every input, R7 uses learned gates to selectively activate neurons, making the network more efficient and interpretable.

**Gating Function**: Each neuron has an associated gate value (0 to 1) that determines its contribution to the output, learned during training.

## 📝 License

This project is available under the license specified in the LICENSE file.

## 👤 Author

**Nakshatra1729yuvi**

---

⭐ If you find this project interesting, please consider giving it a star!
