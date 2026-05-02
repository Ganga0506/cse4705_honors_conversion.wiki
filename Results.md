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

### Evaluation scripts

Four dedicated eval scripts cover the neural network:

**`eval_nn.py` — held-out classification report**
Splits training data 80/20 (stratified), runs the saved model on the held-out 20%, and outputs a per-class precision/recall/F1 report plus a confusion matrix saved to `confusion_matrix.png`.

**`eval_confidence.py` — confidence distribution**
Runs every training sample through the model, collects softmax confidence scores, and plots a histogram saved to `confidence_dist.png`. Reports average confidence overall, for correct predictions, and for wrong predictions. Also counts how many samples fall below the 0.60 threshold.

**`eval_unseen.py` — unseen sentence generalisation**
Tests the classifier on 68 hand-written sentences never seen during training, covering all three intents plus a deliberately hard ambiguous set. Prints PASS/FAIL per sentence with confidence score.

| Category | Sentences |
|---|---|
| `course_recommendation` (diverse) | 15 |
| `study_habits` (diverse) | 15 |
| `unknown` (diverse) | 15 |
| Ambiguous / hard | 8 |

Example hard cases tested:
- `"my semester is killing me"` → expected `study_habits`
- `"this schedule is too much for me"` → expected `course_recommendation`
- `"i regret what i signed up for"` → expected `course_recommendation`
- `"i cant keep up anymore"` → expected `study_habits`

**`eval_slots.py` — slot extraction accuracy**
Runs 6 test sentences through `extract_slots()` and checks that specific slot keys match expected values. Reports per-slot PASS/FAIL.

| Test sentence | Intent | Slots checked |
|---|---|---|
| `"I am a junior CSE student with AI concentration"` | `course_recommendation` | year=3, major=CSE, concentration=Artificial Intelligence |
| `"my GPA is 3.2 and I am a sophomore"` | `study_habits` | gpa=3.2, year=2 |
| `"I want hard electives for data science"` | `course_recommendation` | load_preference=Hard, course_type=Elective |
| `"I am a DSE major"` | `course_recommendation` | major=DSE |
| `"no concentration"` | `course_recommendation` | concentration=None |
| `"my GPA is 3"` | `study_habits` | gpa=3.0 |

**`eval_e2e.py` — end-to-end conversation test**
Simulates 4 complete multi-turn conversations through `chat()`, feeding turns one at a time and checking that the final response contains an expected keyword.

| Conversation | Turns | Expected keyword |
|---|---|---|
| Course rec — junior CSE AI hard elective | 6 turns | `CSE` |
| Study habits — 2.1 GPA sophomore CS | 5 turns | `GPA` |
| Course rec — freshman DSE light core | 5 turns | `CSE` |
| Study habits — 3.0 GPA senior CSE cybersecurity | 5 turns | `GPA` |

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