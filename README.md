# ANN Deep Learning

A comprehensive collection of Artificial Neural Network and Deep Learning implementations using Python, TensorFlow/Keras, and PyTorch.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Models Implemented](#models-implemented)
- [Datasets](#datasets)
- [Usage Examples](#usage-examples)
- [Results](#results)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## 🔍 Overview

This repository contains implementations of various artificial neural networks and deep learning algorithms. The project focuses on building models from scratch as well as using popular frameworks to solve real-world problems in computer vision, natural language processing, and other domains.

## ✨ Features

- **Multiple Framework Support**: Implementations using TensorFlow/Keras, PyTorch, and NumPy
- **Comprehensive Examples**: Step-by-step tutorials and code examples
- **Visualization Tools**: Model architecture visualization and training metrics plotting
- **Well-Documented Code**: Clear documentation and comments for educational purposes
- **Performance Metrics**: Detailed analysis of model performance and comparisons
- **Data Preprocessing**: Complete data pipeline implementations

## 🛠️ Installation

### Prerequisites

- Python 3.7+
- pip or conda package manager

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Thiyanesh07/ANN_Deep_Learning.git
   cd ANN_Deep_Learning
   ```

2. Create a virtual environment:
   ```bash
   python -m venv ann_env
   source ann_env/bin/activate  # On Windows: ann_env\Scripts\activate
   ```

3. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```

## 📁 Project Structure

```
ANN_Deep_Learning/
├── src/
│   ├── models/
│   │   ├── neural_networks/
│   │   ├── cnn/
│   │   ├── rnn/
│   │   └── transformers/
│   ├── data/
│   │   ├── preprocessing/
│   │   └── loaders/
│   ├── utils/
│   │   ├── visualization/
│   │   ├── metrics/
│   │   └── helpers/
│   └── experiments/
├── notebooks/
│   ├── tutorials/
│   └── examples/
├── data/
├── results/
├── docs/
├── tests/
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### Quick Start Example

```python
# Example: Simple Neural Network for Classification
from src.models.neural_networks import SimpleANN
from src.data.loaders import load_dataset

# Load data
X_train, X_test, y_train, y_test = load_dataset('iris')

# Create and train model
model = SimpleANN(input_dim=4, hidden_layers=[10, 5], output_dim=3)
model.compile(optimizer='adam', loss='categorical_crossentropy')
model.fit(X_train, y_train, epochs=100, validation_split=0.2)

# Evaluate
accuracy = model.evaluate(X_test, y_test)
print(f'Test Accuracy: {accuracy:.4f}')
```

## 🧠 Models Implemented

### Neural Networks
- [x] Perceptron
- [x] Multi-Layer Perceptron (MLP)
- [x] Backpropagation Algorithm
- [ ] Radial Basis Function Networks

### Convolutional Neural Networks
- [x] Basic CNN
- [x] LeNet-5
- [x] AlexNet
- [ ] VGG
- [ ] ResNet
- [ ] DenseNet

### Recurrent Neural Networks
- [x] Vanilla RNN
- [x] LSTM
- [x] GRU
- [ ] Bidirectional LSTM

### Advanced Architectures
- [ ] Autoencoders
- [ ] GANs
- [ ] Transformer Networks
- [ ] Vision Transformer (ViT)

## 📊 Datasets

- **Classification**: Iris, MNIST, CIFAR-10, Fashion-MNIST
- **Regression**: Boston Housing, California Housing
- **NLP**: IMDB Reviews, Reuters News
- **Custom**: Support for custom dataset integration

## 💡 Usage Examples

Detailed examples are available in the `notebooks/` directory:

- [Basic Neural Network Tutorial](notebooks/tutorials/01_basic_neural_network.ipynb)
- [CNN for Image Classification](notebooks/tutorials/02_cnn_image_classification.ipynb)
- [RNN for Text Processing](notebooks/tutorials/03_rnn_text_processing.ipynb)
- [Transfer Learning Examples](notebooks/examples/transfer_learning.ipynb)

## 📈 Results

| Model | Dataset | Accuracy | Training Time |
|-------|---------|----------|---------------|
| Simple ANN | Iris | 98.67% | 2.3s |
| CNN | CIFAR-10 | 87.45% | 15.2min |
| LSTM | IMDB | 89.23% | 8.7min |

*Detailed results and model comparisons are available in the `results/` directory.*

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Development Setup

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style

- Follow PEP 8 style guidelines
- Add docstrings to all functions and classes
- Include unit tests for new features
- Update documentation as needed

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

**Thiyanesh** - [@Thiyanesh07](https://github.com/Thiyanesh07)

Project Link: [https://github.com/Thiyanesh07/ANN_Deep_Learning](https://github.com/Thiyanesh07/ANN_Deep_Learning)

## 🙏 Acknowledgments

- Thanks to the open-source community for the amazing libraries
- Inspiration from various research papers and educational resources
- Contributors who have helped improve this project

---

⭐ If you found this project helpful, please consider giving it a star!

📚 For more detailed documentation, visit our [Wiki](https://github.com/Thiyanesh07/ANN_Deep_Learning/wiki)
