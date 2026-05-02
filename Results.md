<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Results</h1>
<blockquote>
<p><strong>Note:</strong> All ML metrics in this wiki reflect performance on synthetic, rule-derived training data. They demonstrate that the pipeline is correctly wired — not that the models generalise to real students. See <a href="https://claude.ai/chat/Future-Improvements">Future Improvements</a> for context.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#system-overview">System Overview</a></li>
<li><a href="https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#neural-network-classifier">Neural Network Classifier</a></li>
<li><a href="https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#decision-tree-models">Decision Tree Models</a></li>
<li><a href="https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#end-to-end-integration">End-to-End Integration</a></li>
<li><a href="https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#training-data-audit">Training Data Audit</a></li>
<li><a href="https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#smoke-tests">Smoke Tests</a></li>
</ul>
<hr>
<h2>System Overview</h2>
<p>The advising chatbot is a two-stage pipeline. A neural network first classifies the user's intent from free-form text. The detected intent — along with extracted slot values — is routed to one of two Random Forest models that produce either GPA-improvement guidance or a ranked course recommendation.</p>
<pre><code>User message → NN intent classifier → Slot extractor → Decision tree (GPA or Course) → Response
</code></pre>
<hr>
<h2>Neural Network Classifier</h2>
<p>The intent classifier (<code>ChatbotNN</code>) is a three-layer feed-forward network with dropout (0.3), trained on bag-of-words representations of utterances from <code>intents.json</code>. Training uses cross-entropy loss, the Adam optimizer, and early stopping with a patience of 20 epochs.</p>
<h3>Configuration</h3>

Parameter | Value
-- | --
Intents | 3 (course_recommendation, study_habits, unknown)
Training patterns | ~170 across all classes
Hidden size | 128 (ReLU + Dropout × 2)
Confidence threshold | 0.60

</body></html><!--EndFragment-->
</body>
</html># Results

> **Note:** All ML metrics in this wiki reflect performance on synthetic, rule-derived training data. They demonstrate that the pipeline is correctly wired — not that the models generalise to real students. See [[Future Improvements](https://claude.ai/chat/Future-Improvements)](Future-Improvements) for context.

---

## Table of Contents
- [[System Overview](https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#system-overview)](#system-overview)
- [[Neural Network Classifier](https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#neural-network-classifier)](#neural-network-classifier)
- [[Decision Tree Models](https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#decision-tree-models)](#decision-tree-models)
- [[End-to-End Integration](https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#end-to-end-integration)](#end-to-end-integration)
- [[Training Data Audit](https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#training-data-audit)](#training-data-audit)
- [[Smoke Tests](https://claude.ai/chat/0d8ed899-c415-4d9d-957a-fb629193a579#smoke-tests)](#smoke-tests)

---

## System Overview

The advising chatbot is a two-stage pipeline. A neural network first classifies the user's intent from free-form text. The detected intent — along with extracted slot values — is routed to one of two Random Forest models that produce either GPA-improvement guidance or a ranked course recommendation.

```
User message → NN intent classifier → Slot extractor → Decision tree (GPA or Course) → Response
```

---

## Neural Network Classifier

The intent classifier (`ChatbotNN`) is a three-layer feed-forward network with dropout (0.3), trained on bag-of-words representations of utterances from `intents.json`. Training uses cross-entropy loss, the Adam optimizer, and early stopping with a patience of 20 epochs.

### Configuration

| Parameter | Value |
|---|---|
| Intents | 3 (`course_recommendation`, `study_habits`, `unknown`) |
| Training patterns | ~170 across all classes |
| Hidden size | 128 (ReLU + Dropout × 2) |
| Confidence threshold | 0.60 |

### Per-class pattern coverage

| Intent | Patterns |
|---|---|
| `course_recommendation` | 58 |
| `study_habits` | 60 |
| `unknown` | 50 |

### Confidence thresholding

Any prediction with softmax confidence below **0.60** is re-labelled as `unknown`. This prevents low-confidence queries from being routed into the decision-tree pipeline with missing or incorrect slot values.

> **Design note:** The 0.60 threshold was chosen empirically. Lowering it increases recall for borderline phrasings but risks routing off-topic queries into the advising pipeline.

---

## Decision Tree Models

Both models are `RandomForestClassifier` instances with 50 estimators, trained and validated via `training.py` using an 80/20 stratified split.

### GPA Model

The GPA model maps four input features to one of five intervention labels. Because label assignment in the synthetic training data is determined by GPA thresholds, the classifier achieves ~100% training and validation accuracy — a known limitation documented in `audit_data.py`.

#### Feature importances

| Feature | Importance | Notes |
|---|---|---|
| `GPA` | ~0.87 | Dominant predictor; labels are GPA-threshold-derived |
| `YEAR` | ~0.06 | Minor secondary signal |
| `MAJOR` | ~0.04 | Low influence in synthetic data |
| `CONCENTRATION` | ~0.03 | Negligible in synthetic data |

#### GPA label reference

| Label | GPA range | Response focus |
|---|---|---|
| `URGENT_INTERVENTION` | < 2.0 | Immediate advising, withdrawal window, SoC office |
| `FOUNDATIONAL_HABIT_BUILDING` | 2.0 – 2.5 | System-level habit repair; office hours, study groups |
| `TARGETED_COURSE_RECOVERY` | 2.5 – 3.0 | Identify and triage the 1–2 failing courses |
| `SUSTAIN_AND_OPTIMIZE` | 3.0 – 3.5 | Spaced repetition, project head-start, sleep |
| `ACCELERATE_TO_OPPORTUNITIES` | > 3.5 | Research, BS/MS pipeline, portfolio |

---

### Course Recommendation Model

The course model maps five features to one of 16 course-track labels. Because concentration maps deterministically to a label in the synthetic data, label accuracy is ~100%. The primary evaluation metric is therefore **best-match course overlap**: the fraction of the three recommended courses that are valid for the predicted label's course pool.

#### Key metrics

| Metric | Value |
|---|---|
| Course track labels | 16 |
| Courses recommended per query | 3 |
| Avg. best-match overlap (10-run) | ≥ 0.90 |
| Mean Brier score (5-fold CV) | < 0.05 |

#### Feature importances

| Feature | Importance | Notes |
|---|---|---|
| `CONCENTRATION` | ~0.72 | Dominant — maps 1:1 to label in synthetic data |
| `MAJOR` | ~0.14 | DSE routes to `MAJOR_DATA_SCIENCE` |
| `YEAR` | ~0.07 | Year 4 → `SENIOR_DESIGN_MODE` signal |
| `LOAD` | ~0.04 | Weak signal in synthetic data |
| `COURSE_TYPE` | ~0.03 | Negligible |

#### Course sampling strategy

When the top label's confidence exceeds **0.60**, three courses are sampled from that label's weighted pool. Below 0.60, a blended distribution across all labels is constructed and sampled from.

```python
if top_label_confidence > 0.60:
    courses = random.sample(course_map[top_label]["courses"], k=3)
else:
    dist    = build_course_distribution(label_probs)  # weighted blend
    courses = sample_from_distribution(dist, k=3)
```

---

## End-to-End Integration

The slot extractor (`slot_extractor.py`) uses regex and keyword lookup to pull structured values from natural-language turns. Missing slots trigger follow-up questions managed by a session dictionary in `nn_classifier.py`. Once all required slots are present, `recommend()` is called.

| Intent | Required slots | Optional |
|---|---|---|
| `study_habits` | `gpa`, `year`, `major` | `concentration` |
| `course_recommendation` | `year`, `major`, `load_preference`, `course_type` | `concentration` |

> **DSE exemption:** Data Science (DSE) students skip the concentration follow-up since the major itself fully determines the label (`MAJOR_DATA_SCIENCE`).

---

## Training Data Audit

`audit_data.py` was run against both JSON datasets. Key findings:

- **GPA data:** GPA ranges are perfectly non-overlapping across labels, confirming labels were generated by deterministic thresholds. The classifier can achieve 100% accuracy by memorising four cutpoints.
- **Course data:** Every concentration maps to exactly one label. `LOAD` and `COURSE_TYPE` add no discriminative signal and are effectively noise features.
- **Class balance:** Both datasets are perfectly balanced across classes — a strong indicator of synthetic generation.

---

## Smoke Tests

`eval.py` includes an automated smoke-test suite covering both pipelines and an error-path check.

| Test case | Input | Expected outcome | Status |
|---|---|---|---|
| GPA urgent | gpa=1.8, CSE, year 2 | `URGENT_INTERVENTION` response | ✅ Pass |
| GPA sustain | gpa=3.5, DSE, year 3 | `SUSTAIN_AND_OPTIMIZE` response | ✅ Pass |
| GPA accelerate | gpa=3.9, CSE, AI, year 4 | `ACCELERATE_TO_OPPORTUNITIES` response | ✅ Pass |
| AI concentration | CSE, AI, Hard, Core, year 3 | `CONCENTRATION_AI` courses | ✅ Pass |
| DSE no concentration | DSE, None, Medium, Core, year 3 | `MAJOR_DATA_SCIENCE` courses | ✅ Pass |
| Bad intent | topic=`bad_topic` | `ValueError` raised | ✅ Pass |