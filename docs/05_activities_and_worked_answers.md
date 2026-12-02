# Activities A–E and Worked Answers (Pages 23–31)

## 5.1 Activity A: Clean the Scan Archive (Page 23 & Page 29)
- **Duration & Goal:** 5–8 min; apply validation, deduplication, and label checks to admit usable records.
- **Input Table (5 Rows):**
  - Row 1: `A17`, Writer Kim, Label `5`, `784` pixels → **Keep** (verified label and expected `784` pixels).
  - Row 2: `A17`, Writer Kim, Label `5`, `784` pixels → **Duplicate** (identical to Row 1; retain one copy in one split).
  - Row 3: `B04`, Writer Lee, Label `Missing`, `784` pixels → **Review** (verify missing label against original scan).
  - Row 4: `C09`, Writer Jo, Label `3`, `784` pixels → **Keep** (verified label and expected `784` pixels).
  - Row 5: `D11`, Writer Sam, Label `8`, `780` pixels → **Review** (inspect missing pixels and rescan if possible).
- **Worked Outcome:** Two usable scans (`A17`, `C09`). Keeping duplicates across splits causes leakage; evaluating new handwriting requires adding or holding out whole writers.

## 5.2 Activity B: Calculate a Neuron (Page 24 & Page 29)
- **Duration & Goal:** 5–8 min; compute weighted sums, apply ReLU, and explain bias effects.
- **Given Parameters:** `x₁ = 0.8`, `x₂ = 0.2`, `w₁ = 0.5`, `w₂ = −0.25`.
- **Worked Calculations:**
  - Weighted products: `0.8 × 0.5 = 0.40` and `0.2 × (−0.25) = −0.05`.
  - Run 1 (`b = +0.10`): `z = 0.45`, `ReLU(0.45) = 0.45`.
  - Run 2 (`b = −0.50`): `z = −0.15`, `ReLU(−0.15) = 0`.
  - Reflection (`x₂ = 0`): Changing `w₂` has no effect because `0 × w₂ = 0`.

## 5.3 Activity C: Trace a Digit Prediction (Page 25 & Page 30)
- **Duration & Goal:** 8–12 min; distinguish input, prediction, target, parameter update, and escalation decisions.
- **Given Data:** Toy crop `[[0, 255], [128, 0]]`; checked label `5`; model probabilities `P(3) = 0.60`, `P(5) = 0.30`, other `0.10`; separate update parameters `w = 0.40`, `gradient = −0.30`, `learning rate = 0.10`.
- **Worked Answers:**
  1. Flattened normalised vector: `[0, 1, 0.502, 0]`.
  2. Predicted digit `3` (`0.60`), checked target `5` (`0.30`), single-example loss `−ln(0.30) ≈ 1.204`.
  3. Separate gradient-descent update: `0.40 − (0.10 × (−0.30)) = 0.43` (held-out test scans keep weights fixed).
  4. Routing decision: Escalate to human operator (`0.60 < 0.80`), providing the scan image and authority to correct/escalate.
  5. Reflection: Knowing the next prediction requires a fresh forward pass through the full updated model.

## 5.4 Activity D: Compare Two Networks & Offline Worksheet (Pages 26–27 & Page 30)
- **Duration & Goal:** 15–20 min; observe how adding a nonlinear hidden layer affects XOR decision boundaries and held-out loss in TensorFlow Playground.
- **Constant Settings:** Classification, Exclusive OR (XOR), seed `0.31415`, `X₁` and `X₂` only, `50%` training, noise `0`, Show test data on, Tanh activation, learning rate `0.1`, batch size `10`, no regularisation.
- **Recorded Outputs (Offline Worksheet, Page 27):**
  - *Run A (0 hidden layers):* Epoch 0 (Train `0.628`, Test `0.614`) → Epoch 12 (Train `0.523`, Test `0.595`; drop `0.019`). Produces one straight boundary unable to separate alternating quadrants.
  - *Run B (1 hidden layer, 4 tanh units):* Epoch 0 (Train `0.667`, Test `0.610`) → Epoch 12 (Train `0.110`, Test `0.113`; drop `0.497`). Combines nonlinear regions to separate alternating XOR quadrants.
- **Reflection & Module Recap:** If Playground Test loss is used to choose settings, it functions as validation; a fresh independent test set is required for final evaluation. Synthetic XOR points provide no evidence of handwritten-digit accuracy.
- **Platform Credit:** Daniel Smilkov and Shan Carter, TensorFlow Playground (Apache 2.0).

## 5.5 Activity E: Plan a Big Data Pipeline (Page 28 & Page 31)
- **Duration & Goal:** 12–15 min; map data flows to the five Vs, processing modes, storage, summary measures, charts, and data minimisation.
- **Three Data Flows & Worked Solutions:**
  - *F1 Clip alerts:* **Velocity** → **Stream** → Event stream feeding alert service (with copy retained for analysis).
  - *F2 Nightly summary:* **Volume** → **Batch** → Raw scans in object storage (data lake); cleaned summary tables in data warehouse.
  - *F3 Device and operator logs:* **Variety** → **Batch** (or stream if alerts needed) → Raw logs in data lake or document database; parse and validate before use.
- **Summary & Charting Tasks:**
  - Handling times (`2, 3, 3, 4, 48` s): Mean = `12 s`, Median = `3 s`; report both so the median shows typical latency and the gap flags the `48 s` outlier.
  - Daily clip rates (`Mon 5%, Tue 6%, Wed 5%, Thu 14%, Fri 6%`): Use a **line chart** (time-ordered, y-axis in `%`). Thursday's `14%` calls for **diagnostic** analysis (scanner-setting change is a lead, not proof).
  - Data minimisation: Keep `scan ID`, `writer ID code`, `checked label`, and `pixel count`; omit full name, mask/crop destination address, and restrict access to original photos. Replacing names with codes is pseudonymisation, not anonymisation.
