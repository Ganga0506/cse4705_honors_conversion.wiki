# Results

> **Note:** All ML metrics in this wiki reflect performance on synthetic, rule-derived training data. They demonstrate that the pipeline is correctly wired — not that the models generalise to real students. See [Future Improvements](Future-Improvements) for context.

---

## Table of Contents
- [System Overview](#system-overview)
- [Neural Network Classifier](#neural-network-classifier)
- [Decision Tree Models](#decision-tree-models)
- [End-to-End Integration](#end-to-end-integration)
- [Training Data Audit](#training-data-audit)
- [Smoke Tests](#smoke-tests)

---

## System Overview

The advising chatbot is a two-stage pipeline. A neural network first classifies the user's intent from free-form text. The detected intent — along with extracted slot values — is routed to one of two Random Forest models that produce either GPA-improvement guidance or a ranked course recommendation.