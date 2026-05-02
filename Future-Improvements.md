

Improvement | Priority | Description
-- | -- | --
Ordinal encoding for labels | High | The five labels have a natural ordering. Ordinal regression would respect it; Random Forest treats them as unordered.
Calibrated probabilities | Medium | Wrap classifier in CalibratedClassifierCV so predict_proba outputs are meaningful confidence scores.
Additional features | Medium | Semester-over-semester GPA trend, units in progress, and prior course grades would all improve predictive power.
Hyperparameter search | Low | Replace fixed n_estimators=50 with GridSearchCV once real data is in place.


<hr>
<h2>Slot Extraction</h2>
<p>The current extractor (<code>slot_extractor.py</code>) uses string matching and regex, which is brittle to abbreviations, typos, and multi-turn references.</p>
<p><strong>Example failure:</strong> <code>"I'm in my third year studying comp sci, AI track"</code> — extracts year correctly but misses major (<code>"comp sci"</code> is not in the <code>MAJORS</code> lookup) and may miss concentration depending on exact phrasing.</p>
<h3>Recommended improvements</h3>
<ul>
<li><strong>Fuzzy string matching</strong> — use <code>rapidfuzz</code> to handle typos and abbreviations. <code>"cse"</code>, <code>"cse major"</code>, <code>"computer engineering"</code> should all resolve to <code>CSE</code>.</li>
<li><strong>LLM-assisted extraction</strong> — replace the regex pipeline with a structured prompt that returns a JSON slot dict. Handles arbitrary paraphrasing without maintaining lookup tables.</li>
<li><strong>Anaphora resolution across turns</strong> — <code>"I said I was a junior"</code> in a follow-up should allow the system to reference prior turns rather than asking again.</li>
<li><strong>Slot confirmation before routing</strong> — before calling <code>recommend()</code>, summarise extracted slots and ask the user to confirm: <em>"Just to confirm: CS major, junior, AI concentration, medium load, core courses — is that right?"</em></li>
</ul>
<hr>
<h2>Evaluation Infrastructure</h2>
<p><code>eval.py</code> already produces confusion matrices, ROC curves, PR curves, calibration plots, and feature importance charts. Remaining gaps:</p>
<ul>
<li><strong>CI integration</strong> — run <code>eval.py</code> automatically on every merge to <code>main</code> and fail the build if 5-fold CV accuracy drops below a defined floor.</li>
<li><strong>Human evaluation rubric</strong> — define a 1–5 rubric for response quality (relevance, actionability, accuracy) and have a domain expert rate a random sample of 50 responses per model version.</li>
<li><strong>Regression test suite</strong> — formalise the smoke tests in <code>eval.py</code> as a <code>pytest</code> suite with expected-output assertions so slot-extraction and routing regressions are caught automatically.</li>
<li><strong>A/B framework</strong> — once deployed, run A/B tests between model versions using implicit feedback signals (e.g. whether the user follows up with a correction).</li>
</ul>
<hr>
<h2>User Experience</h2>
<ul>
<li><strong>Persistent user profile</strong> — store major, concentration, year, and completed courses across sessions so repeat users don't re-answer the same slot questions.</li>
<li><strong>Course detail lookup</strong> — link each recommended course number to its catalog description, credit hours, and current semester offering.</li>
<li><strong>Explanation mode</strong> — on request, explain why a course or GPA label was recommended (e.g. <em>"You're a junior in the AI concentration with a 3.8 GPA, so CSE4705 and CSE4820 are the natural next steps"</em>).</li>
<li><strong>Graceful degradation</strong> — when confidence is low or slot values are ambiguous, surface the top two recommendations with confidence scores rather than forcing a single answer.</li>
</ul>
<hr>
<h2>Phased Roadmap</h2>
<h3>Phase 1 — Foundation (data &amp; correctness)</h3>
<ul>
<li>Noise injection into GPA and course data generators</li>
<li>Prerequisite graph + eligibility filter</li>
<li>Fuzzy slot matching</li>
<li>CI eval pipeline</li>
</ul>
<h3>Phase 2 — Coverage (scope expansion)</h3>
<ul>
<li>2–3 new intent classes with augmented patterns</li>
<li>Semester availability filter</li>
<li>Slot confirmation prompt before routing</li>
</ul>
<h3>Phase 3 — Quality (real data &amp; UX)</h3>
<ul>
<li>IRB data collection pilot with SoC advising office</li>
<li>Embedding-based intent classifier</li>
<li>Persistent user profile</li>
<li>Human evaluation rubric</li>
</ul>
<blockquote>
<p><strong>Note:</strong> Phase 1 improvements are achievable within the existing codebase without structural changes. Phase 3 requires institutional data-sharing agreements and is a longer-term goal.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Future Improvements



## Training Data

As documented in `audit_data.py`, both training datasets are synthetically generated with deterministic label assignment. All reported accuracies measure how well the model has memorised the generation rules — not how well it generalises to real students.

**Root cause:**
- GPA labels are assigned by four non-overlapping threshold ranges.
- Concentration labels map one-to-one with course tracks.
- A simple lookup table would achieve identical accuracy with zero generalisation.

### Option 1 — Collect real advising data

The most impactful fix. Even 300–500 anonymised advising records with real GPA, major, year, and the recommendation actually given would produce meaningful metrics. Requires IRB approval and a data-sharing agreement with the SoC advising office.

### Option 2 — Noise injection into the synthetic generator

If real data is unavailable, allow GPA ranges to overlap between adjacent labels (±0.3 GPA) and assign labels probabilistically near boundaries.

```python
# BEFORE — hard threshold
if gpa >= 3.5:
    label = "ACCELERATE_TO_OPPORTUNITIES"

# AFTER — soft probabilistic assignment near boundaries
boundary = 3.5
if abs(gpa - boundary) < 0.2:       # overlap zone
    flip = random.random() < 0.15   # 15% chance of adjacent label
    label = adjacent_label if flip else primary_label
else:
    label = primary_label
```

### Option 3 — Instructor-validated annotation

Have a domain expert annotate a held-out set of synthetic cases, correcting labels where the rule-based assignment disagrees with real advising practice.

---

## GPA Model

| Improvement | Priority | Description |
|---|---|---|
| Ordinal encoding for labels | High | The five labels have a natural ordering. Ordinal regression would respect it; Random Forest treats them as unordered. |
| Calibrated probabilities | Medium | Wrap classifier in `CalibratedClassifierCV` so `predict_proba` outputs are meaningful confidence scores. |
| Additional features | Medium | Semester-over-semester GPA trend, units in progress, and prior course grades would all improve predictive power. |
| Hyperparameter search | Low | Replace fixed `n_estimators=50` with `GridSearchCV` once real data is in place. |

---

## Course Recommendation Model

### Prerequisite graph enforcement

The recommender currently has no awareness of which courses a student is eligible to take — it can suggest upper-division courses to a first-year student who hasn't completed the foundations.

**Required components:**

1. A prerequisite graph — encode the SoC course dependency tree as a directed acyclic graph (e.g. a JSON adjacency list keyed on course number).
2. A filter step in `run_course_selection()` — after sampling, remove any course whose prerequisites are not in the student's completed-courses set, then re-sample from the eligible pool.

```python
def filter_eligible(courses, completed_set, prereq_graph):
    eligible = []
    for course in courses:
        prereqs = prereq_graph.get(course, [])
        if all(p in completed_set for p in prereqs):
            eligible.append(course)
    return eligible
```

The student's completed-courses list would be collected as a new slot during the `course_recommendation` intent flow.

### Other course model improvements

| Improvement | Priority | Description |
|---|---|---|
| Semester availability filtering | High | Some courses are fall/spring only. Filter against a course-schedule table to avoid recommending unavailable courses. |
| Load-aware sampling | Medium | `LOAD` has near-zero feature importance. Encoding credit-hour estimates per course and computing predicted total workload would make the `Light/Medium/Hard` slot meaningful. |
| Weighted label blending | Low | The current blended sampling (confidence < 0.60) treats all label weights equally. Scaling by GPA and year compatibility would improve low-confidence recommendations. |

---

## Neural Network Classifier

| Improvement | Priority | Description |
|---|---|---|
| Expand intent taxonomy | High | Add `graduation_planning`, `internship_prep`, `schedule_conflict` intents with 30–50 patterns each. |
| Augment training patterns | High | Use back-translation or LLM paraphrase generation to expand the pattern set 5–10× without manual labelling. |
| Replace BoW with embeddings | Medium | Swap bag-of-words for sentence embeddings (e.g. `sentence-transformers`) to handle paraphrasing and out-of-vocabulary words. |
| Tune confidence threshold | Medium | Run a threshold sweep on a held-out paraphrase set. The current 0.60 is empirical and may be suboptimal for an expanded intent set. |
| Add a validation split to training | Low | `train.py` currently has no held-out split — add one to catch overfitting given the small pattern set. |
| Log intent distribution in production | Low | Record which intents are triggered in real sessions; surface `unknown` queries for pattern augmentation. |

---

## Slot Extraction

The current extractor (`slot_extractor.py`) uses string matching and regex, which is brittle to abbreviations, typos, and multi-turn references.

**Example failure:** `"I'm in my third year studying comp sci, AI track"` — extracts year correctly but misses major (`"comp sci"` is not in the `MAJORS` lookup) and may miss concentration depending on exact phrasing.

### Recommended improvements

- **Fuzzy string matching** — use `rapidfuzz` to handle typos and abbreviations. `"cse"`, `"cse major"`, `"computer engineering"` should all resolve to `CSE`.
- **LLM-assisted extraction** — replace the regex pipeline with a structured prompt that returns a JSON slot dict. Handles arbitrary paraphrasing without maintaining lookup tables.
- **Anaphora resolution across turns** — `"I said I was a junior"` in a follow-up should allow the system to reference prior turns rather than asking again.
- **Slot confirmation before routing** — before calling `recommend()`, summarise extracted slots and ask the user to confirm: *"Just to confirm: CS major, junior, AI concentration, medium load, core courses — is that right?"*

---

## Evaluation Infrastructure

`eval.py` already produces confusion matrices, ROC curves, PR curves, calibration plots, and feature importance charts. Remaining gaps:

- **CI integration** — run `eval.py` automatically on every merge to `main` and fail the build if 5-fold CV accuracy drops below a defined floor.
- **Human evaluation rubric** — define a 1–5 rubric for response quality (relevance, actionability, accuracy) and have a domain expert rate a random sample of 50 responses per model version.
- **Regression test suite** — formalise the smoke tests in `eval.py` as a `pytest` suite with expected-output assertions so slot-extraction and routing regressions are caught automatically.
- **A/B framework** — once deployed, run A/B tests between model versions using implicit feedback signals (e.g. whether the user follows up with a correction).

---

## User Experience

- **Persistent user profile** — store major, concentration, year, and completed courses across sessions so repeat users don't re-answer the same slot questions.
- **Course detail lookup** — link each recommended course number to its catalog description, credit hours, and current semester offering.
- **Explanation mode** — on request, explain why a course or GPA label was recommended (e.g. *"You're a junior in the AI concentration with a 3.8 GPA, so CSE4705 and CSE4820 are the natural next steps"*).
- **Graceful degradation** — when confidence is low or slot values are ambiguous, surface the top two recommendations with confidence scores rather than forcing a single answer.

---

## Phased Roadmap

### Phase 1 — Foundation (data & correctness)
- Noise injection into GPA and course data generators
- Prerequisite graph + eligibility filter
- Fuzzy slot matching
- CI eval pipeline

### Phase 2 — Coverage (scope expansion)
- 2–3 new intent classes with augmented patterns
- Semester availability filter
- Slot confirmation prompt before routing

### Phase 3 — Quality (real data & UX)
- IRB data collection pilot with SoC advising office
- Embedding-based intent classifier
- Persistent user profile
- Human evaluation rubric

> **Note:** Phase 1 improvements are achievable within the existing codebase without structural changes. Phase 3 requires institutional data-sharing agreements and is a longer-term goal.