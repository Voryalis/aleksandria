# Chapter 02: Artificial Neurons (Pages 13–15)

## 2.1 Mechanics of an Artificial Neuron (Page 13)
- **Scenario Context:** Kurisu constructs a single artificial neuron with two adjustable weights, a bias, and an activation function.
- **Mathematical Formulation:**
  - Weighted sum plus bias: `z = x₁ × w₁ + x₂ × w₂ + b`
  - Neuron output: `a = activation(z)`
- **Worked Numerical Comparison (Fixed Inputs & Weights):**
  - Given `x₁ = 0.8`, `x₂ = 0.2`, `w₁ = 0.5`, `w₂ = −0.25`:
    - First product: `0.8 × 0.5 = 0.40`
    - Second product: `0.2 × (−0.25) = −0.05`
  - *Case 1 (`b = +0.10`):* `z = 0.40 − 0.05 + 0.10 = 0.45` → `ReLU(0.45) = 0.45`.
  - *Case 2 (`b = −0.50`):* `z = 0.40 − 0.05 − 0.50 = −0.15` → `ReLU(−0.15) = 0`.
- **Activation Functions:**
  - *ReLU (Rectified Linear Unit):* `max(0, z)` — preserves positive values and clips negative values to `0`.
  - *Sigmoid:* Maps values to `(0, 1)`.
  - *Tanh:* Maps values to `(−1, 1)`.
- **Why Nonlinear Activations Matter:** Stacking only affine operations (rescale, combine, shift) collapses into a single affine operation. Nonlinear activations allow a network to combine features flexibly and represent complex boundaries.
- **Quick Check:** If `x₂ = 0`, changing `w₂` cannot affect the weighted sum `z` because `0 × w₂ = 0` regardless of `w₂`.
- **Practice Link:** Activity B.

## 2.2 How Layers Make a Prediction (Page 14)
- **Connectionist vs. Symbolic Approaches:**
  - *Connectionist model:* Interconnected units whose numerical parameters are adjusted during training to detect patterns.
  - *Symbolic system:* Explicit rules applied directly to facts (e.g., rejecting invalid image dimensions).
  - *Hybrid Lab Workflow:* A symbolic rule filters invalid image sizes; a neural network classifies valid digit images.
- **Three-Layer Architecture:**
  - *Input layer:* Supplies prepared numerical features.
  - *Hidden layers:* Transform features and pass learned activations forward.
  - *Output layer:* Produces raw class scores; the largest score selects the predicted digit. Raw scores may require a transformation such as *softmax* to be interpreted as class probabilities.
- **Common Architectures:**
  - *Multilayer Perceptron (MLP):* Operates on fixed-length feature vectors; a dense image baseline reads pixels in a fixed order and learns global relationships.
  - *Convolutional Neural Network (CNN):* Operates on 2D image grids; shared filter weights scan across positions to detect local features (such as edges or strokes) anywhere in the image.
- **Optional Architecture Comparisons:**
  - *RNNs:* Process sequential data using information from earlier steps.
  - *LSTMs:* Use gating mechanisms to regulate sequential memory.
  - *Diffusion models:* Generate data through an iterative denoising process.
  - *(Guide activities focus on dense networks and digit classification.)*
- **Sources:** Google Neural Networks, Connectionism (Stanford Encyclopedia of Philosophy), LSTM, Diffusion.

## 2.3 Chapter Summary (Page 15)
- **Core Progression:** Transitions from prepared data to internal model calculations.
- **Summary Points:**
  - Inputs are multiplied by weights, combined with a bias, and passed through an activation function.
  - Worked ReLU examples illustrate how bias shifts a weighted sum above or below zero.
  - Input, hidden, and output layers, nonlinear activations, and the distinction between MLPs and CNNs establish the structural foundation for training in Chapter 3.
