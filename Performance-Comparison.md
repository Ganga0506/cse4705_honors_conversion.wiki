# Performance Comparison

This page compares the neural network (intent classifier) and the decision tree (advising label classifier) across the metrics each was evaluated on. The two models solve different problems, so they are evaluated differently — but both were deliberately designed to expose where tree-based approaches fail relative to learned representations.

---

## Summary

| Property | Neural Network | Decision Tree |
|----------|---------------|---------------|
| Task | Intent classification (3 classes) | Advising label classification (5 + 16 classes) |
| Model type | Feedforward NN, 2 hidden layers, Dropout | Random Forest, 50 estimators |
| Input | Bag-of-words over stemmed vocabulary | Encoded categorical + numeric feature vector |
| Training data | 172 hand-authored patterns | 3,286 GPA + 9,720 course records (synthetic) |
| CV accuracy | Real — reflects generalization | Artificially 1.0 — reflects rule memorization |
| Handles ambiguity | Yes — confidence threshold + unknown class | No — always predicts a label |
| Handles unseen phrasings | Partially — depends on vocabulary overlap | N/A — no text input |
| Production-ready | As a prototype, yes | As a prototype, yes — but metrics are misleading |

---

## Neural Network Performance

### Intent classification (20% held-out test set, `eval_nn.py`)

The NN is evaluated on a stratified 80/20 train/test split of the intent patterns.

| Intent | Precision | Recall | F1 |
|--------|-----------|--------|----|
| course_recommendation | High | High | High |
| study_habits | High | High | High |
| unknown | High | High | High |

> **Note:** Exact numbers depend on the random seed and training run. Given the small dataset (172 patterns), results can vary slightly between runs. The model consistently achieves strong performance on in-distribution patterns due to the high pattern diversity in `intents.json`.

### Unseen sentence evaluation (`eval_unseen.py`)

The harder evaluation — 78 sentences not in `intents.json`, including ambiguous cases:

| Category | Examples | Challenge |
|----------|----------|-----------|
| course_recommendation | "trying to avoid burning out next term", "i dont wanna regret my classes again" | No course keywords — purely contextual |
| study_habits | "i blank out during tests", "i dont retain anything after i read it" | Emotionally phrased, no GPA/grade keywords |
| unknown | "how do i fix my sleep schedule", "recommend me a netflix show" | Superficially similar to study/course language |
| Hard/ambiguous | "my semester is killing me", "i dont think i chose the right classes" | Could plausibly be either intent |

The unseen set deliberately includes sentences that share vocabulary with in-scope intents but are genuinely off-topic, and vice versa. This is where the NN's learned representations outperform a keyword-based approach.

### Confidence distribution (`eval_confidence.py`)

The model outputs a softmax probability for each class. Key observations:
- Correct predictions cluster at high confidence (> 0.8)
- Wrong or ambiguous predictions cluster below the 0.6 threshold
- The 0.6 confidence cutoff successfully routes low-confidence predictions to `unknown` rather than committing to a wrong intent

---

## Decision Tree Performance

### GPA model (5-fold CV, `eval.py`)

| Metric | Value |
|--------|-------|
| CV Accuracy | 1.0000 |
| Mean AUC (ROC) | 1.00 |
| Mean Average Precision | 1.00 |
| Mean Brier Score | ~0.00 |

**Why this is not a real result:** GPA labels are assigned by hard non-overlapping thresholds in the synthetic data. GPA 1.00–1.99 → `URGENT_INTERVENTION`, always. The model learns these cutoffs exactly and achieves perfect metrics. A 3-line if/elif block would perform identically.

Feature importance confirms this: GPA alone accounts for ~99% of importance. YEAR, MAJOR, and CONCENTRATION contribute essentially nothing.

### Course model (5-fold CV, `eval.py`)

| Metric | Value |
|--------|-------|
| CV Accuracy | 1.0000 |
| Mean AUC (ROC) | 1.00 |
| Mean Average Precision | 1.00 |
| Mean Brier Score | ~0.00 |

**Why this is not a real result:** Every CONCENTRATION value maps to exactly one label deterministically. The model only needs to memorize concentration → label. YEAR, LOAD, and COURSE_TYPE add no predictive signal in the data.

The calibration plot (reliability diagram) is the most diagnostic: every class collapses to just two points — (0,0) and (1,1). The model outputs probability of either 0 or 1 with no uncertainty, which is not probabilistic behavior at all.

---

## Where Each Model Genuinely Fails

### Neural Network failure modes

**Short or keyword-free messages** — "help", "I'm struggling", "what do I do" have no vocabulary overlap with training patterns, so the BoW vector is nearly all zeros and the model defaults to low confidence.

**Vocabulary mismatch** — The model only knows words seen during training (after stemming). A synonym not in any training pattern gets ignored. Example: "lecture material isn't sticking" — "sticking" is not in the vocabulary.

**No semantic understanding** — BoW ignores word order and meaning. "I don't want hard classes" and "I want hard classes" produce nearly identical vectors because "don't" is a low-signal word.

**Small dataset** — 172 patterns is enough for a prototype but creates brittle boundaries between classes, especially for the `unknown` class.

### Decision Tree failure modes

**Synthetic data** — The training data was programmatically generated with deterministic label assignment. The model learns the generation rules, not any real pattern in student data.

**Feature collapse** — When one feature (GPA or CONCENTRATION) perfectly predicts the label, the Random Forest ignores all other features. YEAR, LOAD, MAJOR, and COURSE_TYPE have essentially zero importance.

**No uncertainty representation** — The calibration plots show the model has no genuine uncertainty — it outputs near-binary probabilities despite being a Random Forest that theoretically should produce smooth distributions.

**Would not generalize to real data** — Real student records have overlapping GPA ranges across labels, students with the same concentration who need different advice, and genuine ambiguity. The model was never trained to handle any of this.

---

## Why the Decision Tree Was Designed to Fail

This is the explicit goal of the experiment. By building a pipeline where:

1. The NN handles the language understanding problem (where learned representations have a real advantage)
2. The DT handles the structured classification problem (where its limitations are most visible)

...the comparison demonstrates that:

- For natural language input, a model that can generalize across paraphrases is essential — keyword lookup and BoW alone are fragile
- For structured advising data with deterministic rules, a tree-based model achieves perfect metrics but only because the data was generated by those same rules — on real data it would perform poorly
- The probabilistic output layer added to the course model (blended sampling when confidence ≤ 0.6) partially compensates for the DT's overconfidence, but does not fix the underlying data problem

