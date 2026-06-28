# TakeMeter

**TakeMeter** is a text classifier that labels LessWrong posts as `argument`, `speculation`, or `personal_reflection`, built as part of the AI201 course project.

## What it does

Given a post from LessWrong (a community blog focused on rationalism, AI safety, and epistemics), TakeMeter assigns it one of three labels:

| Label | Definition |
|---|---|
| **argument** | A structured claim supported by evidence, data, citations, or formal logic. Removing the evidence would collapse the post's entire point. |
| **speculation** | A post that openly explores a hypothesis or thought experiment without claiming to prove it. The author acknowledges the idea is unverified or unfalsifiable. |
| **personal_reflection** | A post primarily driven by personal experience or emotion. Any cited data is secondary support, not the structural core. |

### Edge case rules

Some posts blend categories. Three rules resolve the ambiguous cases:

1. **Emotion + Data Mix** — *What came first, the feeling or the evidence?* If a feeling drove the post and data is secondary support, it's `personal_reflection`. If data leads to the conclusion, it's `argument`.
2. **Structured Thought Experiment** — *Would this collapse without the evidence?* Pure logic/hypothetical with no falsifiable claims → `speculation`. Real evidence building toward a conclusion → `argument`.
3. **Reason for Existing Test** — *If the author's personal emotional stake were removed, would the post still have a reason to exist?* If yes, classify by what's left (`argument` or `speculation`). If no, it's `personal_reflection`.

## Data

- **55 labeled posts** scraped from LessWrong's public GraphQL API, cleaned (HTML/widget content stripped) and manually labeled following the taxonomy above.
- **Label distribution:** argument 35 (64%) · speculation 14 (25%) · personal_reflection 6 (11%)
- **Known limitation:** the original plan targeted 210 posts (70 per class); due to time constraints, the final dataset is 55 posts, skewed toward `argument` (a reflection of LessWrong's front page, which is dominated by research writeups). This limits how confidently the results below generalize, particularly for the underrepresented `speculation` and `personal_reflection` classes.
- 10 additional scraped posts were excluded as off-topic (no clear fit to any of the three labels — e.g. recipes, newsletters, unrelated hobby posts), which also serves as an informal "coverage check": the taxonomy cleanly captured every post that *was* in scope.
- Split: 44 train / 8 validation / 9 test (no fixed 70/15/15 ratio was forced, given the small overall sample).

## Results

Two approaches were compared on the same 9-post held-out test set.

### Baseline: Groq zero-shot (`llama-3.3-70b-versatile`)

No training — the model was given the taxonomy and edge case rules directly in the prompt and asked to classify each test post cold.

- **Accuracy: 0.889** (8/9)
- **Macro F1: 0.86**

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| argument | 0.86 | 1.00 | 0.92 | 6 |
| speculation | 1.00 | 0.50 | 0.67 | 2 |
| personal_reflection | 1.00 | 1.00 | 1.00 | 1 |

### Fine-tuned DistilBERT

`distilbert-base-uncased` fine-tuned on the 44 training posts, 10 epochs (extended from the default 3 after the initial run showed no improvement across epochs).

- **Accuracy: 0.778** (7/9)
- **Macro F1: 0.62**

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| argument | 0.75 | 1.00 | 0.86 | 6 |
| speculation | 0.00 | 0.00 | 0.00 | 2 |
| personal_reflection | 1.00 | 1.00 | 1.00 | 1 |

**Confusion matrix (fine-tuned model, test set):**

![Confusion matrix](confusion_matrix.png)

### Comparison

| | Groq (zero-shot) | DistilBERT (fine-tuned) |
|---|---|---|
| Accuracy | 0.889 | 0.778 |
| Macro F1 | 0.86 | 0.62 |

**The zero-shot baseline outperformed the fine-tuned model** on both overall accuracy and macro F1.

## Discussion

The fine-tuned model never once predicted `speculation` on the test set — every real speculation post was misclassified as `argument`, and no post (real or otherwise) was ever assigned the speculation label. This is visible directly in the confusion matrix: the entire `speculation` column is zero.

The most likely cause is data scarcity: only ~10 of the 44 training examples were labeled `speculation`, compared to ~28 labeled `argument`. With so few examples of the minority class and only 3–10 epochs of training (44 examples produces just ~9–30 total optimizer steps), DistilBERT likely never received enough signal to learn what distinguishes `speculation` from `argument`, and defaulted to the majority class under uncertainty.

This was checked twice: training for 3 epochs and again for 10 epochs produced the same flat validation accuracy (~0.625) and the same complete failure on the `speculation` class, suggesting the issue is the size and class balance of the training data rather than insufficient training time.

**Takeaway:** with this dataset size, a large pretrained model used zero-shot outperforms a small model fine-tuned from scratch on the same task. This is a legitimate and informative finding, not a failure of the pipeline — it directly demonstrates the practical tradeoff between model size/pretraining and the amount of task-specific labeled data required for fine-tuning to pay off.

## How to reproduce

1. Clone this repo and open `takemeter_colab.ipynb` in Google Colab.
2. Set the runtime to a T4 GPU (`Runtime → Change runtime type → GPU`).
3. Add your Groq API key via Colab Secrets (key name: `GROQ_API_KEY`).
4. Run Section 1 (upload `takemeter_annotation_clean.csv`), Section 2 (split), Section 5 (Groq baseline), Section 3 (fine-tune DistilBERT), and Section 4 (evaluate fine-tuned model) in order.

## Files

- `takemeter_annotation_clean.csv` — the labeled dataset (55 posts)
- `takemeter_colab.ipynb` — the notebook used for baseline + fine-tuning
- `confusion_matrix.png` — confusion matrix for the fine-tuned model on the test set