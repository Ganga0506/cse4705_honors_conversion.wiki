<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Neural Network Model</h1>
<p>The neural network is the front end of the chatbot pipeline. Its sole job is <strong>intent classification</strong> — given a raw user message, determine whether the student wants course recommendations, study/GPA help, or is asking something out of scope.</p>
<hr>
<h2>Architecture — <code>model.py</code></h2>
<pre><code class="language-python">class ChatbotNN(nn.Module):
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
</code></pre>
<p>A feedforward network with two hidden layers. No softmax in the model itself — softmax is applied at inference time in <code>nn_classifier.py</code>.</p>
<h3>Layer dimensions</h3>

Layer | Input | Output
-- | -- | --
Linear 1 | vocab size (~N) | 128
ReLU + Dropout(0.3) | — | —
Linear 2 | 128 | 128
ReLU + Dropout(0.3) | — | —
Linear 3 | 128 | 3 (num classes)


<h3>Training loop</h3>
<pre><code class="language-python">for epoch in range(EPOCHS):
    for X_batch, Y_batch in loader:
        optimizer.zero_grad()
        outputs = model(X_batch)
        loss = criterion(outputs, Y_batch)
        loss.backward()
        optimizer.step()

    # Early stopping: save best model, stop if no improvement
    if avg_loss &lt; best_loss:
        best_loss = avg_loss
        torch.save(checkpoint, "chatbot_model.pth")
    else:
        epochs_no_improve += 1
        if epochs_no_improve &gt;= PATIENCE:
            break
</code></pre>
<p>Only the <strong>best checkpoint</strong> (lowest training loss) is saved. If training oscillates, the saved model reflects the best point, not the final epoch.</p>
<h3>Saved model format</h3>
<p><code>chatbot_model.pth</code> contains:</p>
<pre><code class="language-python">{
    "model_state": model.state_dict(),   # all weights and biases
    "input_size":  INPUT_SIZE,           # vocabulary size
    "hidden_size": HIDDEN_SIZE,          # 128
    "output_size": OUTPUT_SIZE,          # 3
    "all_words":   all_words,            # vocabulary list (for BoW at inference)
    "tags":        tags                  # sorted intent labels
}
</code></pre>
<p>The vocabulary and tags are saved with the model so inference does not need to re-read <code>intents.json</code>.</p>
<hr>
<h2>Inference — <code>nn_classifier.py</code></h2>
<h3>Classification</h3>
<pre><code class="language-python">def classify(sentence):
    tokens = tokenize(sentence)
    bow    = bag_of_words(tokens, all_words)
    x      = torch.tensor(bow, dtype=torch.float32).unsqueeze(0)

    with torch.no_grad():
        output = model(x)
        probs  = torch.softmax(output, dim=1).squeeze()

    confidence, predicted_idx = torch.max(probs, dim=0)
    intent = tags[predicted_idx.item()]

    if confidence &lt; CONFIDENCE_THRESHOLD:  # 0.6
        intent = "unknown"

    return {"intent": intent, "confidence": ..., "probabilities": {...}}
</code></pre>
<h3>Confidence threshold</h3>
<p>If the model's top predicted class has softmax probability below <strong>0.6</strong>, the intent is forced to <code>"unknown"</code> regardless of what class was predicted. This prevents the model from confidently acting on ambiguous input.</p>
<p>The threshold of 0.6 was chosen to balance:</p>
<ul>
<li>Avoiding false positives on out-of-scope input (set too low → chatbot tries to answer unrelated questions)</li>
<li>Avoiding false negatives on valid but unusual phrasings (set too high → chatbot rejects legitimate requests)</li>
</ul>
<h3>Full output</h3>
<p><code>classify()</code> returns the top intent, its confidence score, and the full probability distribution over all 3 classes — useful for debugging and evaluation.</p>
<hr>
<h2>Session Management &amp; Slot Filling</h2>
<p>After intent classification, <code>chat()</code> manages a multi-turn conversation to collect missing slots:</p>
<pre><code>State machine:
  pending_intent = None
  slots = {}

Turn 1: user message → classify intent → extract slots → store in session
  → if slots missing → ask follow-up question → return

Turn 2: follow-up answer → extract new slots → merge into session
  → if slots missing → ask another follow-up → return

Turn N: all slots filled → call recommend(inputs) → return response → reset session
</code></pre>
<p>The session is a module-level dict — it persists across turns within the same conversation but resets after a complete recommendation is returned.</p>
<h3>Missing slot priority order</h3>
<p><strong><code>course_recommendation</code>:</strong> year → major → load_preference → concentration → course_type</p>
<p><strong><code>study_habits</code>:</strong> gpa → year → major → concentration</p>
<p>Concentration is skipped entirely for DSE students (their major implies Data Science — no concentration applies).</p>
<hr>
<h2>How the NN Connects to the Decision Tree</h2>
<p>The NN and decision tree are two separate models that run in sequence. The NN never touches course recommendations or GPA labels — it only classifies intent. The decision tree never sees raw text — it only receives encoded slot vectors.</p>
<pre><code>User message
    ↓
[NN] classify() → intent label + confidence
    ↓
[slot_extractor] extract_slots() → structured slot dict
    ↓
[session] get_missing_followup() → follow-up questions until complete
    ↓
[DT] recommend(inputs) → advising text + course list
    ↓
Response to user
</code></pre>
<p>This separation means the two models can be evaluated and improved independently.</p></body></html><!--EndFragment-->
</body>
</html>