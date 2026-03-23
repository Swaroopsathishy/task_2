# 🔬 Deep Learning — CNN, RNN & GAN

> **Exploring Convolutional, Recurrent, and Generative Adversarial Networks in a single notebook**

<p align="center">
  <img src="https://img.shields.io/badge/Author-Swaroop%20Sathish%20Y-blueviolet?style=for-the-badge" alt="Author"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white"/>
  <img src="https://img.shields.io/badge/NVIDIA_T4-76B900?style=flat-square&logo=nvidia&logoColor=white"/>
</p>

---

## ⚡ Quick Summary

A practical deep learning project that implements and compares **three fundamental neural network architectures** using PyTorch:

- 🖼️ **Convolutional Neural Networks** — Image classification on CIFAR-10
- 📝 **Recurrent Neural Networks** — Sentiment analysis on IMDB reviews
- 🎨 **Generative Adversarial Networks** — Image generation using DCGAN

> 📓 **Notebook:** [`cnn_rnn_gan_project.ipynb`](./cnn_rnn_gan_project.ipynb)

---

## 📂 Repository Layout

```
├── 📓 cnn_rnn_gan_project.ipynb   →  All model implementations
├── 📖 README.md                    →  Documentation
└── 🖼️ output/                     →  GAN-generated samples
    ├── epoch_1.png
    ├── epoch_5.png
    ├── epoch_10.png
    ├── epoch_15.png
    └── epoch_20.png
```

---

## 1️⃣ CNN — Image Classification

**Dataset:** CIFAR-10 (60K images, 10 classes)  
**Training:** 3 epochs · Adam optimizer · CrossEntropyLoss

#### Models Compared

| Model | Architecture | Test Accuracy |
|:------|:------------|:------------:|
| **SimpleCNN** | 3× Conv + BatchNorm + MaxPool + FC | **70.89%** |
| **ResNet18** | Pretrained (frozen) + custom FC head | ~42% |

> ⚠️ ResNet18 underperforms because the backbone is frozen — unfreezing layers would significantly improve results.

**Outputs:** Training/Validation loss curves, Confusion matrix

---

## 2️⃣ RNN — Sentiment Analysis

**Dataset:** IMDB Movie Reviews (50K reviews, binary classification)  
**Training:** 3 epochs · Adam optimizer · BCELoss

#### Model Architecture
```
Input → Embedding(10000, 64) → RNN Layer(64, 64) → Linear(64, 1) → Sigmoid
```

#### Performance Comparison

| Variant | Final Loss | Verdict |
|:--------|:---------:|:--------|
| Vanilla RNN | 0.516 | ❌ Struggles with long sequences |
| LSTM | 0.365 | ✅ Strong gating mechanism |
| **GRU** | **0.344** | ✅ Best — efficient and accurate |

> 📊 Both LSTM and GRU significantly outperform vanilla RNN, validating the importance of gating mechanisms for sequence modeling.

---

## 3️⃣ DCGAN — Image Generation

**Dataset:** CIFAR-10 (full dataset)  
**Training:** 20 epochs · Adam (lr=0.0002) · BCELoss

#### Network Design

| | Input | Layers | Output |
|:--|:------|:-------|:-------|
| **Generator** | Noise `z(100)` | 4× ConvTranspose2d + BN + ReLU | `3×32×32` (Tanh) |
| **Discriminator** | Image `3×32×32` | 4× Conv2d + LeakyReLU + Dropout | Probability (Sigmoid) |

#### Loss Over Training

| Epoch | D Loss | G Loss |
|:-----:|:------:|:------:|
| 1 | 0.049 | 12.636 |
| 10 | 0.201 | 5.900 |
| 20 | 0.763 | 4.616 |

#### 🖼️ Generated Samples Across Epochs

<p align="center">
  <img src="output/epoch_1.png" width="180" title="Epoch 1"/>
  <img src="output/epoch_5.png" width="180" title="Epoch 5"/>
  <img src="output/epoch_10.png" width="180" title="Epoch 10"/>
</p>
<p align="center">
  <img src="output/epoch_15.png" width="180" title="Epoch 15"/>
  <img src="output/epoch_20.png" width="180" title="Epoch 20"/>
</p>
<p align="center"><em>Epoch 1 → 5 → 10 → 15 → 20 (left to right, top to bottom)</em></p>

---

## 🛠️ Setup & Installation

### ☁️ Google Colab (Recommended)
1. Open [Google Colab](https://colab.research.google.com/)
2. Upload the notebook
3. Go to `Runtime → Change runtime type → T4 GPU`
4. Run all cells

### 💻 Local Environment
```bash
# Clone
git clone https://github.com/Swaroopsathishy/task_2.git
cd task_2

# Virtual environment
python -m venv .venv
source .venv/bin/activate       # Linux/macOS
.venv\Scripts\Activate.ps1      # Windows

# Dependencies
pip install torch torchvision scikit-learn matplotlib seaborn tensorflow

# Run
jupyter notebook
```

---

## 📊 Results at a Glance

| Model | Task | Dataset | Best Metric |
|:------|:-----|:--------|:----------:|
| SimpleCNN | Classification | CIFAR-10 | **70.89% acc** |
| GRU | Sentiment | IMDB | **0.344 loss** |
| DCGAN | Generation | CIFAR-10 | 20 epochs |

---

## 💡 Recommendations

| Area | Suggestion |
|:-----|:-----------|
| CNN | Unfreeze ResNet backbone layers for better CIFAR-10 transfer learning |
| RNN | Experiment with bidirectional layers and attention mechanisms |
| GAN | Train for 100+ epochs; try spectral normalization or WGAN-GP |
| General | Use random seeds and learning rate schedulers for reproducibility |

---

## 🧰 Tech Stack

<table>
  <tr>
    <td><strong>Category</strong></td>
    <td><strong>Tools</strong></td>
  </tr>
  <tr>
    <td>🐍 Language</td>
    <td><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/></td>
  </tr>
  <tr>
    <td>🔥 Deep Learning</td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
      <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td>📐 Scientific</td>
    <td>
      <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td>📊 Visualization</td>
    <td>
      <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"/>
      <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td>📦 Datasets</td>
    <td>
      <img src="https://img.shields.io/badge/CIFAR--10-60K_images-success?style=flat-square"/>
      <img src="https://img.shields.io/badge/IMDB-50K_reviews-informational?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td>☁️ Platform</td>
    <td>
      <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white"/>
      <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td>⚙️ Hardware</td>
    <td><img src="https://img.shields.io/badge/NVIDIA_T4_GPU-76B900?style=flat-square&logo=nvidia&logoColor=white"/></td>
  </tr>
</table>

---

## 👤 Author

**Swaroop Sathish Y**

---

<p align="center"><sub>Made with ❤️ using PyTorch & TensorFlow</sub></p>
