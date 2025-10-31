# 🧠 Fashion MNIST Classifier (TensorFlow Keras)

This project builds a simple Neural Network to classify images from the **Fashion MNIST** dataset.

## 📂 Project Structure
```
fashionmnistnn/
├── fashion_mnist_nn.ipynb
├── requirements.txt
├── README.md
└── results/
```

## 🧱 Model Architecture
- Flatten layer (28x28 input)
- Dense (256, ReLU)
- Dropout (0.3)
- Dense (128, ReLU)
- Dense (10, Softmax)

## 🚀 How to Run
```bash
pip install -r requirements.txt
jupyter notebook fashion_mnist_nn.ipynb
```

## 📊 Results
Model achieves around **88–90% accuracy** on the test set.
