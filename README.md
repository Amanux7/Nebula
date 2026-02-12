# 🌌 Nebula Browser

> **An AI-powered browser engine that understands and generates UI components using deep learning.**

Nebula Browser is an ambitious research project that combines **computer vision** (CNN) with **generative adversarial networks** (WGAN-GP) to recognize existing UI elements and synthesize entirely new ones. The long-term vision is a browser that can intelligently understand, adapt, and even auto-generate user interfaces.

---

## 🎯 What We're Building

Nebula Browser aims to be a next-generation, AI-native browser with two core capabilities:

| Capability | Model | Purpose |
|---|---|---|
| **UI Recognition** | CNN (Convolutional Neural Network) | Classify and understand 21 types of UI elements from screenshots |
| **UI Generation** | WGAN-GP (Wasserstein GAN with Gradient Penalty) | Generate novel, realistic UI component images from noise |

### The Vision

```
   Sketch / Prompt ──▶ AI Engine ──▶ Functional UI
```

Imagine describing a UI or sketching it — Nebula generates the components, recognizes patterns, and assembles a working interface. That's where we're headed.

---

## 🧠 Architecture

### 1. UI Element Classifier (CNN)

A custom convolutional neural network trained on the **UISketch dataset** to recognize 21 classes of UI elements (buttons, text fields, checkboxes, sliders, etc.).

- **Input:** 224×224 RGB images
- **Architecture:** 2 Conv layers → MaxPool → 2 Fully Connected layers
- **Optimizer:** Adam (lr=0.001)
- **Training:** 5 epochs, batch size 64, 80/20 train-test split

### 2. UI Component Generator (WGAN-GP)

A Wasserstein GAN with Gradient Penalty for stable, high-quality generation of synthetic UI element images.

- **Generator:** Latent vector (100-dim) → 4 Transposed Conv layers → 64×64 RGB output
- **Discriminator (Critic):** 3 Conv layers → Linear layer (no sigmoid — Wasserstein loss)
- **Training:** 20 epochs, batch size 128, 5 critic updates per generator update
- **Gradient Penalty:** λ = 10

```
Noise (z) ──▶ Generator ──▶ Fake UI Image
                                  │
                          Discriminator ◀── Real UI Image
                                  │
                          Wasserstein Loss + GP
```

---

## 📁 Project Structure

```
Nebula/
├── nebula_browser.py          # Core ML pipeline (CNN + WGAN-GP)
├── data/                      # UISketch dataset (not included, see setup)
├── fine_tuned_cnn_ui_model.pth   # Saved CNN weights (after training)
├── wgan_gp_generator.pth        # Saved Generator weights (after training)
├── wgan_gp_discriminator.pth    # Saved Discriminator weights (after training)
├── wgan_ui_samples.png          # Generated UI samples (after training)
└── README.md                    # This file
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.8+**
- **CUDA-compatible GPU** (recommended, CPU fallback supported)
- **PyTorch** with CUDA support

### Installation

```bash
# Clone the repo
git clone https://github.com/yourusername/nebula-browser.git
cd nebula-browser

# Install dependencies
pip install torch torchvision Pillow
```

### Dataset Setup

1. Download the **UISketch dataset** (21 UI element classes)
2. Extract it into a `data/` directory so the structure looks like:
   ```
   data/
   ├── button/
   ├── checkbox/
   ├── slider/
   ├── text_field/
   └── ... (21 class folders)
   ```

### Run Training

```bash
python nebula_browser.py
```

This will:
1. ✅ Train the CNN classifier (~5 epochs)
2. ✅ Save model to `fine_tuned_cnn_ui_model.pth`
3. ✅ Train the WGAN-GP generator (~20 epochs)
4. ✅ Save generator & discriminator weights
5. ✅ Generate sample UI images → `wgan_ui_samples.png`

---

## 📊 Progress Tracker

### Phase 1: Core AI Engine `██████████ 100%`
- [x] CNN model architecture for UI classification
- [x] Dataset loading with error-resilient image loader
- [x] CNN training pipeline with Adam optimizer
- [x] WGAN-GP generator architecture
- [x] WGAN-GP discriminator (critic) architecture
- [x] Gradient penalty implementation
- [x] Full WGAN-GP training loop (5:1 critic-to-generator ratio)
- [x] Model checkpointing (save/load `.pth` files)
- [x] Sample image generation utility
- [x] GPU/CUDA auto-detection and fallback

### Phase 2: Evaluation & Refinement `░░░░░░░░░░ 0%`
- [ ] CNN accuracy evaluation on test set
- [ ] FID / IS score for generated images
- [ ] Hyperparameter tuning
- [ ] Data augmentation for CNN training
- [ ] Class-conditional generation (generate specific UI elements)
- [ ] Progressive growing for higher-resolution output

### Phase 3: Browser Integration `░░░░░░░░░░ 0%`
- [ ] UI element detection in live web pages
- [ ] Layout understanding and spatial relationships
- [ ] Text-to-UI generation pipeline
- [ ] Sketch-to-UI conversion
- [ ] Interactive browser prototype
- [ ] Real-time rendering of generated components

### Phase 4: Production & Polish `░░░░░░░░░░ 0%`
- [ ] Web-based demo / Gradio interface
- [ ] REST API for generation
- [ ] Model optimization (ONNX / TorchScript)
- [ ] Comprehensive documentation
- [ ] Pre-trained model weights release

---

## 🔧 Tech Stack

| Technology | Purpose |
|---|---|
| **PyTorch** | Deep learning framework |
| **TorchVision** | Image transforms, dataset loading, image utilities |
| **PIL/Pillow** | Image processing and error handling |
| **CUDA** | GPU acceleration |

---

## ⚠️ Known Issues

1. `transform_gan` is referenced before its definition on line 100 — this will cause a `NameError` at runtime. The `transform_gan` definition (lines 108-114) should be moved above line 100.
2. The `safe_loader` returns `None` for broken images, but `ImageFolder` expects a valid PIL Image — this may cause downstream errors if not filtered properly.

---

## 🤝 Contributing

This project is in its early stages. Contributions, ideas, and feedback are welcome!

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/amazing-idea`)
3. Commit your changes (`git commit -m 'Add amazing idea'`)
4. Push to the branch (`git push origin feature/amazing-idea`)
5. Open a Pull Request

---

## 📜 License

This project is currently unlicensed. A license will be added as the project matures.

---

## 🌟 Acknowledgments

- **UISketch Dataset** — for UI element training data
- **WGAN-GP Paper** — Gulrajani et al., "Improved Training of Wasserstein GANs"
- **PyTorch** — for making deep learning accessible

---

<p align="center">
  <b>Nebula Browser</b> — Teaching AI to see, understand, and create user interfaces.<br>
  <i>Built with 🧠 and ⚡ by the Nebula team</i>
</p>
