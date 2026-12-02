# Chapter 03: Training and Evaluation (Pages 16–19)

## 3.1 The Supervised Training Cycle & Data Splits (Page 16)
- **Supervised Learning Setup:** Each training image carries a checked label; pixel values serve as input features, and the checked digit provides the target for loss calculation.
- **Four-Stage Training Loop:**
  1. *01 Forward pass:* Uses current weights and biases to compute class scores and select a prediction.
  2. *02 Loss calculation:* Compares model outputs against the checked target using a numerical loss measure.
  3. *03 Backpropagation:* Works backward through the calculations to compute how sensitive the loss is to each parameter (gradients).
  4. *04 Optimizer update:* Uses those gradients to adjust weights and biases; repeated across training examples.
- **Data Split Roles:**
  - *Training set:* Fits weights and biases.
  - *Validation set:* Selects hyperparameters, architecture settings, or stopping points during development.
  - *Test set:* Evaluates the final selected model on held-out examples with weights and settings fixed.
- **Preventing Data Leakage:**
  - Exact duplicates must be deduplicated, and all scans from a given writer should be assigned to a single split when testing generalisation to new writers.
  - Repeatedly tuning model choices against the final test set compromises test independence.
- **Source:** Google, *Datasets: Dividing the original dataset*.

## 3.2 Gradient Descent & Training Terminology (Page 17)
- **Gradient & Update Rule:**
  - A *gradient* gives the local direction and magnitude of change in loss with respect to a parameter.
  - Basic gradient descent subtracts the gradient scaled by a positive learning rate:
    `w_new = w_old − learning rate × gradient`
- **Worked Weight-Update Table (`w_old = 0.40`, `learning rate = 0.10`):**
  - *Gradient `+0.20` (Tutorial 2 & slides):* `0.40 − (0.10 × 0.20) = 0.38`
  - *Gradient `−0.30` (Activity C):* `0.40 − (0.10 × (−0.30)) = 0.43`
  - *Gradient `0`:* `0.40 − (0.10 × 0) = 0.40`
  - *(Note: Determining the next digit prediction requires a fresh forward pass through the full model.)*
- **Repeating the Training Step:**
  - *Mini-batch:* Group of training examples used together for one parameter update.
  - *Epoch:* One complete pass through the training set (e.g., `100` examples in batches of `10` = `10` batches per epoch).
  - *Learning-rate trade-off:* Too small causes slow progress; too large causes updates to overshoot or become unstable.
- **Inference vs. Evaluation:**
  - *Inference:* Uses fixed learned parameters to predict on fresh inputs without known labels.
  - *Evaluation:* Also keeps parameters fixed, but compares predictions against reference labels.
- **Quick Check:** At a fixed nonzero gradient, doubling the learning rate **doubles the update magnitude**, while the gradient sign continues to determine direction.
- **Source:** 3Blue1Brown, *Gradient descent, how neural networks learn*.

## 3.3 Reading Training and Validation Loss (Page 18)
- **Generalisation & Overfitting:**
  - *Generalisation:* Performing reliably on unseen examples under intended conditions.
  - *Illustrative Loss Curve (Epochs 1–8):* Training loss falls continuously, whereas validation loss reaches a minimum of `0.43` at **Epoch 4** and rises thereafter—signalling overfitting to training-specific patterns.
- **Try It (Checkpoint Selection):** Under a lowest-validation-loss rule, select **Epoch 4** (`0.43`), then verify that chosen checkpoint once on the separate final test set.
- **Investigating a Training–Validation Gap:**
  - Verify split integrity and label trustworthiness.
  - Compare earlier stopping, simpler models, or regularisation using validation results.
  - Inspect errors across different writers and scan conditions rather than relying on a single overall average.
- **Accuracy vs. Loss:** Accuracy measures the fraction of correct classifications; loss also responds to the probability confidence assigned to the target class. Two models can share identical accuracy while having different losses.
- **Source:** Google, *Overfitting*.

## 3.4 Chapter Summary (Page 19)
- **Core Progression:** Summarises supervised learning as an iterative cycle of forward pass, loss calculation, backpropagation, and optimizer updates.
- **Summary Points:**
  - Establishes distinct roles for training, validation, and test splits.
  - Explains gradient-descent arithmetic, mini-batches, epochs, and inference.
  - Connects training/validation loss curves to generalisation, overfitting, and the complementary roles of accuracy and loss.
