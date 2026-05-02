<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Decision Tree Model — Full Wiki</h1>
<blockquote>
<p>Academic advising chatbot component built with Random Forest classifiers.
Two separate models handle two distinct advising tasks: GPA intervention and course recommendation.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#1-system-overview">System Overview</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#2-input-features">Input Features</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#3-gpa-model">GPA Model</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#4-course-model">Course Model</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#5-all-labels--gpa">All Labels — GPA</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#6-all-labels--course">All Labels — Course</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#7-all-courses-by-label">All Courses by Label</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#8-encoding-maps">Encoding Maps</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#9-how-prediction-works">How Prediction Works</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#10-training-data-summary">Training Data Summary</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#11-file-reference">File Reference</a></li>
<li><a href="https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#12-how-to-run">How to Run</a></li>
</ol>
<hr>
<h2>1. System Overview</h2>
<p>The system exposes a single entry point: <code>recommend(inputs)</code> in <code>decision_tree.py</code>. It routes to one of two pipelines based on the topic string passed as the first argument.</p>
<pre><code>recommend(["gpa_help", gpa, major, concentration, year])
    → GPA pipeline → label → GPA_RESPONSES[label]

recommend(["course_recommendation", major, concentration, load, course_type, year])
    → Course pipeline → label + probabilistic sampling → course_response(label, courses)
</code></pre>
<p>Both models are Random Forest classifiers (<code>sklearn.ensemble.RandomForestClassifier</code>, 50 trees) trained on synthetic data and saved as <code>.pkl</code> files.</p>
<hr>
<h2>2. Input Features</h2>
<h3>GPA model inputs</h3>

Field | Type | Valid values | Encoded as
-- | -- | -- | --
GPA | float | 1.00 – 3.99 | raw float
YEAR | int | 1, 2, 3, 4 | raw int
MAJOR | string | CS, CSE, DSE | 0, 1, 2
CONCENTRATION | string | see concentration list below, or None | 0–8 (see §8)


<hr>
<h2>12. How to Run</h2>
<h3>Train both models</h3>
<pre><code class="language-bash">python training.py
</code></pre>
<p>Reads from <code>d_data/</code>, trains both models, prints validation metrics and feature importances, saves <code>gpa_model.pkl</code> and <code>course_model.pkl</code>.</p>
<h3>Run manual tests</h3>
<pre><code class="language-bash">python testing.py
</code></pre>
<p>Runs a set of hardcoded test inputs through both pipelines and prints the full response for each.</p>
<h3>Audit training data</h3>
<pre><code class="language-bash">python audit_data.py
</code></pre>
<p>Checks for synthetic data patterns: non-overlapping GPA ranges, perfectly balanced class counts, deterministic concentration→label mappings, duplicate rows.</p>
<h3>Run full ML evaluation</h3>
<pre><code class="language-bash">cd eval
python eval.py

# Custom data directory
python eval.py --data-dir /path/to/d_data
</code></pre>
<p>Generates confusion matrices, ROC curves, PR curves, calibration diagrams, and feature importance plots to <code>eval/eval_output/</code>.</p>
<h3>Call <code>recommend()</code> directly</h3>
<pre><code class="language-python">from decision_tree import recommend

# GPA help
recommend(["gpa_help", 2.3, "CS", "None", 2])

# Course recommendation
recommend(["course_recommendation", "CSE", "Artificial Intelligence", "Hard", "Core", 3])
</code></pre></body></html><!--EndFragment-->
</body>
</html># Decision Tree Model — Full Wiki

> Academic advising chatbot component built with Random Forest classifiers.
> Two separate models handle two distinct advising tasks: GPA intervention and course recommendation.

---

## Table of Contents

1. [[System Overview](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#1-system-overview)](#1-system-overview)
2. [[Input Features](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#2-input-features)](#2-input-features)
3. [[GPA Model](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#3-gpa-model)](#3-gpa-model)
4. [[Course Model](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#4-course-model)](#4-course-model)
5. [[All Labels — GPA](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#5-all-labels--gpa)](#5-all-labels--gpa)
6. [[All Labels — Course](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#6-all-labels--course)](#6-all-labels--course)
7. [[All Courses by Label](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#7-all-courses-by-label)](#7-all-courses-by-label)
8. [[Encoding Maps](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#8-encoding-maps)](#8-encoding-maps)
9. [[How Prediction Works](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#9-how-prediction-works)](#9-how-prediction-works)
10. [[Training Data Summary](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#10-training-data-summary)](#10-training-data-summary)
11. [[File Reference](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#11-file-reference)](#11-file-reference)
12. [[How to Run](https://claude.ai/chat/8baeb7cc-4563-473b-ad76-db431053ea4e#12-how-to-run)](#12-how-to-run)

---

## 1. System Overview

The system exposes a single entry point: `recommend(inputs)` in `decision_tree.py`. It routes to one of two pipelines based on the topic string passed as the first argument.

```
recommend(["gpa_help", gpa, major, concentration, year])
    → GPA pipeline → label → GPA_RESPONSES[label]

recommend(["course_recommendation", major, concentration, load, course_type, year])
    → Course pipeline → label + probabilistic sampling → course_response(label, courses)
```

Both models are Random Forest classifiers (`sklearn.ensemble.RandomForestClassifier`, 50 trees) trained on synthetic data and saved as `.pkl` files.

---

## 2. Input Features

### GPA model inputs

| Field         | Type    | Valid values                                      | Encoded as      |
|---------------|---------|---------------------------------------------------|-----------------|
| GPA           | float   | 1.00 – 3.99                                       | raw float       |
| YEAR          | int     | 1, 2, 3, 4                                        | raw int         |
| MAJOR         | string  | `CS`, `CSE`, `DSE`                                | 0, 1, 2         |
| CONCENTRATION | string  | see concentration list below, or `None`           | 0–8 (see §8)    |

### Course model inputs

| Field       | Type   | Valid values                            | Encoded as   |
|-------------|--------|-----------------------------------------|--------------|
| YEAR        | int    | 1, 2, 3, 4                              | raw int      |
| MAJOR       | string | `CS`, `CSE`, `DSE`                      | 0, 1, 2      |
| CONCENTRATION | string | see concentration list, or `None`     | 0–8 (see §8) |
| LOAD        | string | `Light`, `Medium`, `Hard`               | 0, 1, 2      |
| COURSE_TYPE | string | `Core`, `Elective`                      | 0, 1         |

---

## 3. GPA Model

**Purpose:** Classify a student's GPA situation into one of 5 intervention tiers and return targeted advising text.

**Model file:** `gpa_model.pkl`  
**Algorithm:** Random Forest, 50 estimators  
**Training data:** `d_data/gpa_data.json` — 3,286 records  
**Output:** One of 5 string labels → looked up in `GPA_RESPONSES` dict

**Feature vector:** `[GPA, YEAR, MAJOR_encoded, CONCENTRATION_encoded]`

**Feature importance (from training):**

| Feature       | Importance |
|---------------|------------|
| GPA           | ~0.99      |
| CONCENTRATION | ~0.01      |
| YEAR          | ~0.00      |
| MAJOR         | ~0.00      |

GPA alone drives nearly all predictions — the other features contribute essentially nothing. This is expected given how the training data was generated (hard GPA thresholds).

---

## 4. Course Model

**Purpose:** Classify a student's profile into one of 16 course strategy labels, then sample 3 course recommendations weighted by that label's course pool.

**Model file:** `course_model.pkl`  
**Algorithm:** Random Forest, 50 estimators  
**Training data:** `d_data/course_data.json` — 9,720 records  
**Output:** Label + 3 sampled course codes → formatted advising response string

**Feature vector:** `[YEAR, MAJOR_encoded, CONCENTRATION_encoded, LOAD_encoded, COURSE_TYPE_encoded]`

**Feature importance (from training):**

| Feature       | Importance |
|---------------|------------|
| CONCENTRATION | ~0.45      |
| YEAR          | ~0.30      |
| LOAD          | ~0.18      |
| MAJOR         | ~0.07      |
| COURSE_TYPE   | ~0.00      |

### Confidence-based sampling logic

When the model returns a probability distribution over 16 labels, the pipeline uses a threshold to decide how to sample courses:

- **Top label confidence > 0.6** → sample 3 courses directly from that label's pool (weighted)
- **Top label confidence ≤ 0.6** → blend all label pools weighted by their predicted probability, then sample from the blended distribution

This means uncertain predictions produce course suggestions drawn from multiple relevant labels rather than committing to a single wrong one.

---

## 5. All Labels — GPA

There are 5 GPA labels. Each maps to a fixed GPA range in the training data.

### `URGENT_INTERVENTION`
- **GPA range:** 1.00 – 1.99
- **Training count:** 725
- **Advising message:** Student is at academic risk. Directed to go to SoC advising office immediately. Told to consider dropping their hardest course if still in the withdrawal window.

---

### `FOUNDATIONAL_HABIT_BUILDING`
- **GPA range:** 2.00 – 2.49
- **Training count:** 638
- **Advising message:** Diagnosed as a system/habit problem, not a knowledge problem. Advice focuses on going to office hours weekly, doing practice problems the same day as lecture, and finding a study partner.

---

### `TARGETED_COURSE_RECOVERY`
- **GPA range:** 2.50 – 2.99
- **Training count:** 639
- **Advising message:** One or two specific courses are dragging the GPA. Advised to identify those courses, get a tutor, and treat them as emergencies without letting the problem spread.

---

### `SUSTAIN_AND_OPTIMIZE`
- **GPA range:** 3.00 – 3.49
- **Training count:** 656
- **Advising message:** Student is doing well. Advice pivots to sustainability: spaced repetition, starting projects early, protecting sleep. Framed around moving from a 3.2 to a 3.6 over time.

---

### `ACCELERATE_TO_OPPORTUNITIES`
- **GPA range:** 3.50 – 3.99
- **Training count:** 628
- **Advising message:** GPA is strong. Pushed to capitalize: undergraduate research, the 5-Year BS/MS option, building a project portfolio. Told that grades without experiences is a missed opportunity.

---

## 6. All Labels — Course

There are 16 course labels. Each maps to a specific advising strategy and a pool of weighted courses.

### `FOLLOW_CORE_SEQUENCE`
- **Training count:** 1,260
- **Triggered by:** Year 1–2 students, no concentration, any major
- **Strategy:** Student should not jump ahead. Foundations first, follow the ordered core sequence.

### `REBALANCE_LOAD`
- **Training count:** 1,620
- **Triggered by:** Heavy load profiles
- **Strategy:** Current course mix is too heavy. Swap one hard technical course for something lighter to protect GPA.

### `CONCENTRATION_AI`
- **Training count:** 540
- **Triggered by:** Concentration = Artificial Intelligence
- **Strategy:** AI/ML track courses should get the student's best energy. Defined as career and grad-program-defining coursework.

### `CONCENTRATION_SOFTWARE`
- **Training count:** 540
- **Triggered by:** Concentration = Software Design and Development
- **Strategy:** Software Engineering track courses are the transcript priority. Directly relevant to SWE employer screening.

### `CONCENTRATION_SECURITY`
- **Training count:** 540
- **Triggered by:** Concentration = Cybersecurity
- **Strategy:** Cryptography, network security, and lab courses are career-relevant. Framed as competitive resume items.

### `CONCENTRATION_SYSTEMS`
- **Training count:** 540
- **Triggered by:** Concentration = Systems and Networks
- **Strategy:** OS and architecture are the anchors. Networks and embedded systems round out the track for systems-focused employers.

### `CONCENTRATION_MOBILE`
- **Training count:** 540
- **Triggered by:** Concentration = Software Design for Mobile Computing
- **Strategy:** Courses should build toward deployable apps. Every lab treated as a portfolio piece.

### `CONCENTRATION_NAVAL`
- **Training count:** 540
- **Triggered by:** Concentration = Naval Science and Technology
- **Strategy:** Intersection of systems, networks, and mission-critical software. Reliability and security fundamentals prioritized.

### `CONCENTRATION_ALGORITHMS`
- **Training count:** 540
- **Triggered by:** Concentration = Algorithms and Theory
- **Strategy:** Hardest and most respected concentration. Proof-based thinking emphasized. Directly tied to top-tier technical interview performance.

### `CONCENTRATION_BIOINFORMATICS`
- **Training count:** 540
- **Triggered by:** Concentration = Bioinformatics
- **Strategy:** Rare intersection of CS and life sciences. Cross-disciplinary depth framed as a differentiator for research roles and grad school.

### `MAJOR_DATA_SCIENCE`
- **Training count:** 120
- **Triggered by:** Major = DSE (Data Science Engineering)
- **Strategy:** Analytics, ML, and end-to-end dataset work. Statistical foundations emphasized as equally important to coding skills.

### `PREREQ_CATCH_UP`
- **Training count:** 540
- **Triggered by:** Year 1, no concentration, CS or DSE major
- **Strategy:** Missing prerequisites will create blocking dependencies. Both CSE core and math chain (calc, linear algebra, diff eq, probability) flagged.

### `ENGINEERING_CORE`
- **Training count:** 60
- **Triggered by:** Major = CSE (BSE track), year 2
- **Strategy:** BSE-specific engineering requirements that CS and DSE students don't take. Tight prereq chains mean missing one pushes everything back.

### `ELECTIVE_EXPLORATION`
- **Training count:** 120
- **Triggered by:** Elective course type, lighter load
- **Strategy:** Student has room to explore. Encouraged to pick something genuinely outside their comfort zone for interview differentiation.

### `SENIOR_DESIGN_MODE`
- **Training count:** 870
- **Triggered by:** Year 4 students
- **Strategy:** Senior Design runs both semesters and is underestimated. Schedule built around it. Project framed as the best portfolio piece for job applications.

### `CHALLENGE_HEAVY_SEMESTER`
- **Training count:** 810
- **Triggered by:** Hard load, year 3–4, core courses
- **Strategy:** Student has the profile to go hard. Loading up on difficult core courses now compounds technical depth quickly.

---

## 7. All Courses by Label

Each label has a weighted pool. Weights control sampling probability. All weights within a label sum to 1.0.

### GPA labels
GPA labels do not have course pools — they return fixed text responses only.

### Course label pools

#### `FOLLOW_CORE_SEQUENCE`
| Course   | Weight |
|----------|--------|
| CSE1729  | 0.25   |
| CSE2050  | 0.25   |
| CSE2301  | 0.20   |
| CSE2500  | 0.15   |
| CSE3500  | 0.10   |
| CSE3666  | 0.05   |

#### `REBALANCE_LOAD`
| Course   | Weight |
|----------|--------|
| CSE2102  | 0.20   |
| CSE2600  | 0.20   |
| CSE3000  | 0.15   |
| CSE3160  | 0.15   |
| CSE2550  | 0.15   |
| CSE3200  | 0.10   |
| CSE3250  | 0.05   |

#### `CONCENTRATION_AI`
| Course   | Weight |
|----------|--------|
| CSE4705  | 0.25   |
| CSE4820  | 0.25   |
| CSE4830  | 0.20   |
| CSE4502  | 0.10   |
| CSE3500  | 0.08   |
| CSE4704  | 0.07   |
| CSE4701  | 0.05   |

#### `CONCENTRATION_SOFTWARE`
| Course   | Weight |
|----------|--------|
| CSE4102  | 0.25   |
| CSE4100  | 0.20   |
| CSE3100  | 0.20   |
| CSE4300  | 0.15   |
| CSE4701  | 0.10   |
| CSE3160  | 0.05   |
| CSE2102  | 0.05   |

#### `CONCENTRATION_SECURITY`
| Course   | Weight |
|----------|--------|
| CSE4400  | 0.25   |
| CSE4402  | 0.20   |
| CSE3400  | 0.20   |
| CSE3140  | 0.15   |
| CSE4702  | 0.10   |
| CSE4412  | 0.05   |
| CSE3300  | 0.05   |

#### `CONCENTRATION_SYSTEMS`
| Course   | Weight |
|----------|--------|
| CSE4300  | 0.25   |
| CSE4302  | 0.20   |
| CSE3300  | 0.20   |
| CSE3100  | 0.15   |
| CSE3666  | 0.10   |
| CSE4709  | 0.05   |
| CSE3504  | 0.05   |

#### `CONCENTRATION_MOBILE`
| Course    | Weight |
|-----------|--------|
| CSE4939W  | 0.25   |
| CSE3200   | 0.20   |
| CSE3250   | 0.20   |
| CSE4100   | 0.15   |
| CSE3150   | 0.10   |
| CSE4102   | 0.05   |
| CSE3160   | 0.05   |

#### `CONCENTRATION_NAVAL`
| Course   | Weight |
|----------|--------|
| CSE3300  | 0.25   |
| CSE3666  | 0.20   |
| CSE4300  | 0.20   |
| CSE4302  | 0.15   |
| CSE3504  | 0.10   |
| CSE3140  | 0.05   |
| CSE4709  | 0.05   |

#### `CONCENTRATION_ALGORITHMS`
| Course   | Weight |
|----------|--------|
| CSE3500  | 0.25   |
| CSE4502  | 0.20   |
| CSE4701  | 0.20   |
| CSE3502  | 0.15   |
| CSE4705  | 0.10   |
| CSE3000  | 0.05   |
| CSE4830  | 0.05   |

#### `CONCENTRATION_BIOINFORMATICS`
| Course   | Weight |
|----------|--------|
| CSE3802  | 0.25   |
| CSE3800  | 0.20   |
| CSE3810  | 0.20   |
| CSE4502  | 0.15   |
| CSE4820  | 0.10   |
| CSE4830  | 0.05   |
| CSE4701  | 0.05   |

#### `MAJOR_DATA_SCIENCE`
| Course   | Weight |
|----------|--------|
| CSE4502  | 0.25   |
| CSE4701  | 0.20   |
| CSE2600  | 0.20   |
| CSE4820  | 0.15   |
| CSE3800  | 0.10   |
| CSE3810  | 0.05   |
| CSE3802  | 0.05   |

#### `PREREQ_CATCH_UP`
| Course     | Weight |
|------------|--------|
| CSE1729    | 0.15   |
| CSE2050    | 0.13   |
| CSE2500    | 0.10   |
| CSE3500    | 0.08   |
| MATH1131Q  | 0.12   |
| MATH1132Q  | 0.10   |
| MATH2110Q  | 0.09   |
| MATH2210Q  | 0.09   |
| MATH2410Q  | 0.07   |
| MATH3160   | 0.04   |
| STAT3025Q  | 0.02   |
| STAT3345Q  | 0.01   |

#### `ENGINEERING_CORE`
| Course    | Weight |
|-----------|--------|
| CSE2301   | 0.18   |
| CSE3504   | 0.15   |
| CSE3666   | 0.12   |
| CSE3302   | 0.10   |
| ECE2001   | 0.13   |
| PHYS1501Q | 0.09   |
| PHYS1502Q | 0.09   |
| MATH2210Q | 0.06   |
| MATH2410Q | 0.04   |
| MATH3160  | 0.02   |
| STAT3345Q | 0.02   |

#### `ELECTIVE_EXPLORATION`
| Course   | Weight |
|----------|--------|
| CSE3800  | 0.18   |
| CSE3810  | 0.15   |
| CSE3550  | 0.13   |
| CSE3200  | 0.13   |
| CSE3250  | 0.13   |
| CSE3160  | 0.12   |
| CSE3802  | 0.08   |
| CSE3150  | 0.08   |

#### `SENIOR_DESIGN_MODE`
| Course    | Weight |
|-----------|--------|
| CSE4939W  | 0.25   |
| CSE4940   | 0.25   |
| CSE4950   | 0.20   |
| CSE4951   | 0.15   |
| CSE4997   | 0.10   |
| CSE4900   | 0.05   |

#### `CHALLENGE_HEAVY_SEMESTER`
| Course   | Weight |
|----------|--------|
| CSE3500  | 0.22   |
| CSE4300  | 0.20   |
| CSE4705  | 0.18   |
| CSE3666  | 0.15   |
| CSE4302  | 0.12   |
| CSE4102  | 0.08   |
| CSE3502  | 0.05   |

---

## 8. Encoding Maps

All categorical inputs are integer-encoded before hitting the model.

### Major
| Value | Encoded |
|-------|---------|
| CS    | 0       |
| CSE   | 1       |
| DSE   | 2       |

### Concentration
| Value                               | Encoded |
|-------------------------------------|---------|
| Artificial Intelligence             | 0       |
| Software Design and Development     | 1       |
| Cybersecurity                       | 2       |
| Systems and Networks                | 3       |
| Software Design for Mobile Computing| 4       |
| Naval Science and Technology        | 5       |
| Algorithms and Theory               | 6       |
| Bioinformatics                      | 7       |
| None                                | 8       |

Any unrecognized concentration defaults to 8 (same as None).

### Load
| Value  | Encoded |
|--------|---------|
| Light  | 0       |
| Medium | 1       |
| Hard   | 2       |

Any unrecognized load defaults to 1 (Medium).

### Course Type
| Value   | Encoded |
|---------|---------|
| Core    | 0       |
| Elective| 1       |

---

## 9. How Prediction Works

### GPA pipeline (step by step)

```
Input: ["gpa_help", 2.3, "CS", "None", 2]
         ↓
encode_gpa_input() → [2.3, 2, 0, 8]
         ↓
gpa_model.predict_proba() → {
    "URGENT_INTERVENTION": 0.02,
    "FOUNDATIONAL_HABIT_BUILDING": 0.88,
    "TARGETED_COURSE_RECOVERY": 0.08,
    "SUSTAIN_AND_OPTIMIZE": 0.02,
    "ACCELERATE_TO_OPPORTUNITIES": 0.00
}
         ↓
top_label = "FOUNDATIONAL_HABIT_BUILDING"
         ↓
return GPA_RESPONSES["FOUNDATIONAL_HABIT_BUILDING"]
```

### Course pipeline (step by step)

```
Input: ["course_recommendation", "CSE", "Artificial Intelligence", "Hard", "Core", 3]
         ↓
encode_course_input() → [3, 1, 0, 2, 0]
         ↓
course_model.predict_proba() → {
    "CONCENTRATION_AI": 0.82,
    "CHALLENGE_HEAVY_SEMESTER": 0.12,
    ... (14 other labels near 0)
}
         ↓
top label confidence 0.82 > 0.6 threshold
         ↓
sample 3 from CONCENTRATION_AI pool using weights:
    → ["CSE4705", "CSE4820", "CSE4502"]
         ↓
return course_response("CONCENTRATION_AI", ["CSE4705", "CSE4820", "CSE4502"])
```

If confidence ≤ 0.6, `build_course_distribution()` blends all label pools weighted by their predicted probability, then `sample_from_distribution()` draws 3 from the blended pool.

---

## 10. Training Data Summary

### GPA data (`gpa_data.json`)

- **Total records:** 3,286
- **Features:** GPA, YEAR, MAJOR, CONCENTRATION, LABEL
- **GPA ranges are non-overlapping by design** (synthetic data)

| Label                        | Count | GPA Range       |
|------------------------------|-------|-----------------|
| URGENT_INTERVENTION          | 725   | 1.00 – 1.99     |
| FOUNDATIONAL_HABIT_BUILDING  | 638   | 2.00 – 2.49     |
| TARGETED_COURSE_RECOVERY     | 639   | 2.50 – 2.99     |
| SUSTAIN_AND_OPTIMIZE         | 656   | 3.00 – 3.49     |
| ACCELERATE_TO_OPPORTUNITIES  | 628   | 3.50 – 3.99     |

### Course data (`course_data.json`)

- **Total records:** 9,720
- **Features:** YEAR, MAJOR, CONCENTRATION, LOAD, COURSE_TYPE, LABEL, COURSES
- Each record includes a `COURSES` field — a list of 3 expected course codes used for overlap evaluation during training

| Label                       | Count |
|-----------------------------|-------|
| REBALANCE_LOAD              | 1,620 |
| FOLLOW_CORE_SEQUENCE        | 1,260 |
| SENIOR_DESIGN_MODE          | 870   |
| CHALLENGE_HEAVY_SEMESTER    | 810   |
| CONCENTRATION_AI            | 540   |
| CONCENTRATION_ALGORITHMS    | 540   |
| CONCENTRATION_BIOINFORMATICS| 540   |
| CONCENTRATION_MOBILE        | 540   |
| CONCENTRATION_NAVAL         | 540   |
| CONCENTRATION_SECURITY      | 540   |
| CONCENTRATION_SOFTWARE      | 540   |
| CONCENTRATION_SYSTEMS       | 540   |
| PREREQ_CATCH_UP             | 540   |
| ELECTIVE_EXPLORATION        | 120   |
| MAJOR_DATA_SCIENCE          | 120   |
| ENGINEERING_CORE            | 60    |

---

## 11. File Reference

| File               | Purpose                                                                 |
|--------------------|-------------------------------------------------------------------------|
| `decision_tree.py` | Core module: encoding, model loading, prediction, `recommend()` entry point |
| `training.py`      | Trains both models, validates, saves `.pkl` files                       |
| `labels.py`        | All label definitions, course pools with weights, response text         |
| `testing.py`       | Manual smoke tests for both pipelines                                   |
| `audit_data.py`    | Diagnoses synthetic/rule-based patterns in training data                |
| `eval/eval.py`     | Full ML evaluation: CV metrics, confusion matrix, ROC, PR, calibration, feature importance |
| `gpa_model.pkl`    | Trained GPA classifier (Random Forest, 50 trees)                        |
| `course_model.pkl` | Trained course classifier (Random Forest, 50 trees)                     |
| `d_data/gpa_data.json`    | GPA training data (3,286 records)                              |
| `d_data/course_data.json` | Course training data (9,720 records)                           |

---

## 12. How to Run

### Train both models
```bash
python training.py
```
Reads from `d_data/`, trains both models, prints validation metrics and feature importances, saves `gpa_model.pkl` and `course_model.pkl`.

### Run manual tests
```bash
python testing.py
```
Runs a set of hardcoded test inputs through both pipelines and prints the full response for each.

### Audit training data
```bash
python audit_data.py
```
Checks for synthetic data patterns: non-overlapping GPA ranges, perfectly balanced class counts, deterministic concentration→label mappings, duplicate rows.

### Run full ML evaluation
```bash
cd eval
python eval.py

# Custom data directory
python eval.py --data-dir /path/to/d_data
```
Generates confusion matrices, ROC curves, PR curves, calibration diagrams, and feature importance plots to `eval/eval_output/`.

### Call `recommend()` directly
```python
from decision_tree import recommend

# GPA help
recommend(["gpa_help", 2.3, "CS", "None", 2])

# Course recommendation
recommend(["course_recommendation", "CSE", "Artificial Intelligence", "Hard", "Core", 3])
```