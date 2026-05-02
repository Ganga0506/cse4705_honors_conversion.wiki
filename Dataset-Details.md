<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dataset Details</h1>
<p>This project uses two separate datasets — one for the neural network (intent classification) and one for the decision tree (advising label classification). They serve different roles in the pipeline.</p>
<hr>
<h2>Neural Network Dataset — <code>intents.json</code></h2>
<p>The NN is trained on a manually authored intent dataset. Each entry is a short natural language pattern paired with an intent tag.</p>
<h3>Structure</h3>
<pre><code class="language-json">{
  "intents": [
    {
      "tag": "course_recommendation",
      "patterns": [
        "what classes should I take",
        "recommend courses",
        ...
      ]
    }
  ]
}
</code></pre>
<h3>Intent Classes</h3>

Tag | Patterns | Purpose
-- | -- | --
course_recommendation | 63 | Student wants course suggestions
study_habits | 60 | Student wants GPA or study advice
unknown | 49 | Off-topic or out-of-scope input

</body></html><!--EndFragment-->
</body>
</html># Dataset Details

This project uses two separate datasets — one for the neural network (intent classification) and one for the decision tree (advising label classification). They serve different roles in the pipeline.

---

## Neural Network Dataset — `intents.json`

The NN is trained on a manually authored intent dataset. Each entry is a short natural language pattern paired with an intent tag.

### Structure

```json
{
  "intents": [
    {
      "tag": "course_recommendation",
      "patterns": [
        "what classes should I take",
        "recommend courses",
        ...
      ]
    }
  ]
}
```

### Intent Classes

| Tag | Patterns | Purpose |
|-----|----------|---------|
| `course_recommendation` | 63 | Student wants course suggestions |
| `study_habits` | 60 | Student wants GPA or study advice |
| `unknown` | 49 | Off-topic or out-of-scope input |

**Total training patterns: 172**

### Coverage per intent

**`course_recommendation`** covers a wide range of phrasings including direct requests ("recommend courses", "what should I take"), load-based requests ("classes with low workload", "something manageable"), concentration-specific requests ("courses for AI concentration", "what classes for cybersecurity"), and year-specific requests ("what should a sophomore take", "what classes should seniors take").

**`study_habits`** covers GPA improvement requests, study method questions, procrastination help, exam prep, cramming patterns, and general academic struggle language ("I am failing", "why are my grades low", "I always cram the night before").

**`unknown`** covers greetings, off-topic questions, social small talk, and anything outside the chatbot's scope (weather, jokes, cooking, gaming, sleep schedules, finance).

### Design notes

- Patterns are written to cover both formal ("how do I improve my GPA") and informal ("help my grades", "im doing bad") phrasings
- The `unknown` class acts as a catch-all safety net — anything the model isn't confident about falls here
- Patterns deliberately do NOT include slot values (GPA numbers, years, majors) — those are extracted separately by the slot extractor after intent is classified

---

## Decision Tree Dataset — Training Data

The decision tree uses two JSON files generated synthetically. These are used to train the Random Forest classifiers that produce advising recommendations once the NN has identified intent and extracted slots.

### GPA dataset — `gpa_data.json`

| Property | Value |
|----------|-------|
| Total records | 3,286 |
| Features | GPA, YEAR, MAJOR, CONCENTRATION |
| Labels | 5 |

**Label distribution:**

| Label | Count | GPA Range |
|-------|-------|-----------|
| URGENT_INTERVENTION | 725 | 1.00 – 1.99 |
| FOUNDATIONAL_HABIT_BUILDING | 638 | 2.00 – 2.49 |
| TARGETED_COURSE_RECOVERY | 639 | 2.50 – 2.99 |
| SUSTAIN_AND_OPTIMIZE | 656 | 3.00 – 3.49 |
| ACCELERATE_TO_OPPORTUNITIES | 628 | 3.50 – 3.99 |

GPA ranges are non-overlapping by design — labels are assigned by hard thresholds. This is a known limitation and the primary reason the decision tree achieves artificially perfect metrics (see [[Performance Comparison](https://claude.ai/chat/Performance-Comparison)](Performance-Comparison)).

### Course dataset — `course_data.json`

| Property | Value |
|----------|-------|
| Total records | 9,720 |
| Features | YEAR, MAJOR, CONCENTRATION, LOAD, COURSE_TYPE |
| Labels | 16 |
| Extra field | COURSES — 3 expected course codes per record, used for overlap evaluation |

**Label distribution:**

| Label | Count |
|-------|-------|
| REBALANCE_LOAD | 1,620 |
| FOLLOW_CORE_SEQUENCE | 1,260 |
| SENIOR_DESIGN_MODE | 870 |
| CHALLENGE_HEAVY_SEMESTER | 810 |
| CONCENTRATION_* (×8) | 540 each |
| PREREQ_CATCH_UP | 540 |
| ELECTIVE_EXPLORATION | 120 |
| MAJOR_DATA_SCIENCE | 120 |
| ENGINEERING_CORE | 60 |

Concentration labels are deterministically assigned from the CONCENTRATION field — every student with `Artificial Intelligence` always gets `CONCENTRATION_AI`. This makes the course model essentially a lookup table, which is intentional for a prototype but means metrics are not representative of real-world performance.

---

## Key Differences Between the Two Datasets

| Property | NN dataset | DT dataset |
|----------|-----------|------------|
| Source | Hand-authored | Synthetically generated |
| Format | Natural language patterns | Structured feature vectors |
| Purpose | Intent detection | Advising label classification |
| Labels | 3 (coarse) | 5 GPA + 16 course (fine-grained) |
| Real-world validity | Moderate — patterns written to reflect real phrasings | Low — deterministic rules, no noise |
| Size | 172 patterns | 13,006 total records |