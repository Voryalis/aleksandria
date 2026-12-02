# Chapter 04: Handwritten-Digit Recognition (Pages 20–22)

## 4.1 Preparing a Digit Scan for the Network (Page 20)
- **The MNIST Dataset:**
  - `70,000` labelled grayscale digit images (`28 × 28` pixels each).
  - Published split: `60,000` training images and `10,000` test images (with a validation subset carved out of the training portion during development).
- **Three-Step Scan Workflow ("Follow one scan"):**
  1. Verify image shape (`28 × 28`) and label; rescan clipped digits from the original parcel when possible.
  2. Divide each 8-bit pixel (`0–255`) by `255` and flatten row by row, applying identical preprocessing across training, validation, test, and fresh inputs.
  3. Feed the numerical vector into the network while keeping the checked label separate for loss calculation or evaluation.
- **Classroom 2 × 2 Pixel Crop Example:**
  - Pixels `[[0, 255], [128, 0]]` ÷ `255` → model input vector `[0, 1, 0.502, 0]`, with checked target `5` stored separately.
  - A full dense baseline network takes `784` inputs (`28 × 28`), passes through hidden layers, and outputs `10` class scores; a CNN operates directly on the 2D grid.
- **Quick Check:** The network does **not** need the checked label to make a prediction on a new scan; it uses only the prepared pixels, while the label is used afterward for evaluation.
- **Sources:** TensorFlow Datasets (MNIST), LeCun et al. (1998), *Gradient-Based Learning Applied to Document Recognition*.

## 4.2 Two Predictions for a Checked 5 & Post-Prediction Decisions (Page 21)
- **Comparative Prediction Table (Checked Target = `5`):**
  - *Case A (Incorrect):* `P(3) = 0.60`, `P(5) = 0.30`, other digits `0.10` → Predicted digit `3` → Single-example cross-entropy `−ln(0.30) ≈ 1.204`. (Matches the slides and Tutorial 2.)
  - *Case B (Correct):* `P(3) = 0.12`, `P(5) = 0.82`, other digits `0.06` → Predicted digit `5` → Single-example cross-entropy `−ln(0.82) ≈ 0.198`.
- **Cross-Entropy Formula:** For a single checked class, `loss = −ln(p_target)`. Higher probability on the true target yields lower loss.
- **Post-Prediction Actions:**
  - *Training image:* Loss drives gradient computation and parameter updates.
  - *Held-out test image:* Parameters stay fixed; correctness is recorded and error patterns are tabulated in a **confusion matrix** (checked vs. predicted digits).
- **Parcel Routing Escalation Rule (Human-in-the-Loop):**
  - Sample policy flags any scan whose highest predicted probability falls below `0.80` for operator review.
  - Case A (`0.60 < 0.80`) is escalated; the operator inspects the scan, checks the destination, and has authority to correct or escalate the route.
  - Real-world thresholds must be validated against the costs and rates of both false-positive and false-negative errors.
- **Practice Link:** Activity C.
- **Source:** NIST AI Risk Management Framework.

## 4.3 Chapter Summary (Page 22)
- **Core Progression:** Integrates data preparation, model architecture, loss calculation, and human oversight into an end-to-end digit-classification workflow.
- **Key Principles:**
  - Consistent numerical pixel preparation is mandatory; checked labels remain separate from inference inputs.
  - Predicted class (highest probability) and target-class probability (for cross-entropy loss) answer different questions.
  - After updating parameters, a fresh forward pass is required to know the new prediction.
  - Uncertain or consequential decisions require a documented human-review process with access to the source image and authority to act.
