# Neural Network Model

The neural network is the front end of the chatbot pipeline. Its sole job is **intent classification** — given a raw user message, determine whether the student wants course recommendations, study/GPA help, or is asking something out of scope.

---

## Architecture — `model.py`

```python
class ChatbotNN(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        self.net = nn.Sequential(
            nn.Linear(input_size, hidden_size),   # input → hidden
            nn.ReLU(),
            nn.Dropout(0.3),
            nn.Linear(hidden_size, hidden_size),  # hidden → hidden
            nn.ReLU(),
            nn.Dropout(0.3),
            nn.Linear(hidden_size, output_size)   # hidden → output (logits)
        )
```

A feedforward network with two hidden layers. No softmax in the model itself — softmax is applied at inference time in `nn_classifier.py`.

### Layer dimensions

| Layer | Input | Output |
|---|---|---|
| Linear 1 | vocab size (~N) | 128 |
| ReLU + Dropout(0.3) | — | — |
| Linear 2 | 128 | 128 |
| ReLU + Dropout(0.3) | — | — |
| Linear 3 | 128 | 3 (num classes) |

### Training loop

```python
for epoch in range(EPOCHS):
    for X_batch, Y_batch in loader:
        optimizer.zero_grad()
        outputs = model(X_batch)
        loss = criterion(outputs, Y_batch)
        loss.backward()
        optimizer.step()

    # Early stopping: save best model, stop if no improvement
    if avg_loss < best_loss:
        best_loss = avg_loss
        torch.save(checkpoint, "chatbot_model.pth")
    else:
        epochs_no_improve += 1
        if epochs_no_improve >= PATIENCE:
            break
```

Only the **best checkpoint** (lowest training loss) is saved. If training oscillates, the saved model reflects the best point, not the final epoch.

### Saved model format

`chatbot_model.pth` contains:

```python
{
    "model_state": model.state_dict(),   # all weights and biases
    "input_size":  INPUT_SIZE,           # vocabulary size
    "hidden_size": HIDDEN_SIZE,          # 128
    "output_size": OUTPUT_SIZE,          # 3
    "all_words":   all_words,            # vocabulary list (for BoW at inference)
    "tags":        tags                  # sorted intent labels
}
```

The vocabulary and tags are saved with the model so inference does not need to re-read `intents.json`.

---

## Inference — `nn_classifier.py`

### Classification

```python
def classify(sentence):
    tokens = tokenize(sentence)
    bow    = bag_of_words(tokens, all_words)
    x      = torch.tensor(bow, dtype=torch.float32).unsqueeze(0)

    with torch.no_grad():
        output = model(x)
        probs  = torch.softmax(output, dim=1).squeeze()

    confidence, predicted_idx = torch.max(probs, dim=0)
    intent = tags[predicted_idx.item()]

    if confidence < CONFIDENCE_THRESHOLD:  # 0.6
        intent = "unknown"

    return {"intent": intent, "confidence": ..., "probabilities": {...}}
```

### Confidence threshold

If the model's top predicted class has softmax probability below **0.6**, the intent is forced to `"unknown"` regardless of what class was predicted. This prevents the model from confidently acting on ambiguous input.

The threshold of 0.6 was chosen to balance:

- Avoiding false positives on out-of-scope input (set too low → chatbot tries to answer unrelated questions)
- Avoiding false negatives on valid but unusual phrasings (set too high → chatbot rejects legitimate requests)

### Full output

`classify()` returns the top intent, its confidence score, and the full probability distribution over all 3 classes — useful for debugging and evaluation.

---

## Session Management & Slot Filling

After intent classification, `chat()` manages a multi-turn conversation to collect missing slots: