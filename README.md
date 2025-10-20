# R7 – Routed Neural Networks 🧠

A brain-inspired routed neural network (R7) implemented in PyTorch, where a dynamic routing mechanism selectively activates neurons based on input patterns. The architecture mimics how the brain routes information efficiently, focusing only on relevant neurons for each input.

## 🎯 Project Overview

R7 (Routed-7) selectively routes information through neurons instead of processing all of them. The routing is learned during training, giving the network efficient computation and interpretable activations.

## ✨ Features

- **Brain-inspired Routing**: Dynamic neuron activation based on input.
- **Neuron-level Attention**: Learn which neurons are most important for each sample.
- **Multi-dataset Support**: Train and test on MNIST and FashionMNIST.
- **Efficient Computation**: Processes only a subset of neurons per input.
- **Visualization**: Inspect neuron activation patterns across classes and datasets.

## 🏗️ Architecture

- **Input**: 784 features (28×28 flattened images)
- **Neuron Decider**: Learns which neurons to activate (top-k selection)
- **Head**: Conv layers + fully connected layers to generate features
- **Neural Web**: Multiple neuron modules, each a small feedforward block
- **Projector**: Maps neuron outputs to final class logits

Each input activates only a small subset of neurons, dynamically adapting the computation path, inspired by selective routing in the brain.

## 🚀 Setup

### Prerequisites

```bash
pip install torch torchvision numpy matplotlib seaborn tqdm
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

Notebook contents:

- Model definition and neuron routing mechanism
- Training loop on MNIST and FashionMNIST
- Evaluation and accuracy metrics
- Neuron activation visualization

## 📊 Results

Example accuracies after training:

- **MNIST**: 98.29%
- **FashionMNIST**: 89.76%

The model shows adaptive neuron activation depending on input type, visualized via neuron activation heatmaps.

## 🔄 Comparison: R7 vs Mixture of Experts (MoE)

| Aspect | R7 (Routed Neural Network) | Mixture of Experts (MoE) |
|--------|---------------------------|---------------------------|
| **Routing Level** | Individual neurons | Entire expert sub-networks |
| **Granularity** | Fine-grained, neuron-level | Coarse, expert-level |
| **Routing Decision** | Top-k neurons per input | Top-k experts per input |
| **Architecture Philosophy** | Single network with dynamic activation | Parallel specialized experts |
| **Computation Pattern** | Sparse activation within layer | Input passed through selected experts only |
| **Interpretability** | Visualize which neurons activate | Understand expert allocation across datasets |
| **Brain-Inspired** | Yes, selective routing like neuronal activation | Not directly brain-inspired |

**Intuition**: R7 is like a brain selectively lighting up certain neurons to process only relevant information, while MoE is like consulting specialists to handle different aspects of a problem.

## 📁 Repository Structure

```
R7/
├── R7.ipynb          # Main implementation notebook
├── LICENSE           # Project license
└── README.md         # This file
```

## 🔬 Key Concepts

- **Routing Mechanism**: Input-dependent neuron activation reduces unnecessary computation.
- **Neuron Decider**: Assigns importance scores per neuron and selects top-k.
- **Projector**: Aggregates activated neuron outputs to final prediction.

## 📝 License

Refer to LICENSE file.

## 👤 Author

**Nakshatra1729yuvi**
