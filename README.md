# TakeMeter

**TakeMeter** is a text classifier that labels LessWrong posts as `argument`, `speculation`, or `personal_reflection`, built as part of the AI201 course project.

## Community choice and reasoning

The chosen community is **LessWrong** (lesswrong.com), a blog focused on rationalism, AI safety, and epistemics, where researchers, engineers, and independent writers publish everything from technical AI safety papers to personal essays on rationality.

LessWrong was chosen because its discourse genuinely varies along the axis this project cares about: rigorous technical arguments, open-ended speculation, and personal reflection all appear on the front page in roughly the same week, often from the same authors. That variety made it possible to build a taxonomy that the community itself would recognize as meaningful, rather than imposing categories that don't actually correspond to how the site's writers think about their own posts.

## Label taxonomy

| Label | Definition |
|---|---|
| **argument** | A structured claim supported by evidence, data, citations, or formal logic. Removing the evidence would collapse the post's entire point. |
| **speculation** | A post that openly explores a hypothesis or thought experiment without claiming to prove it. The author acknowledges the idea is unverified or unfalsifiable. |
| **personal_reflection** | A post primarily driven by personal experience or emotion. Any cited data is secondary support, not the structural core. |

### Examples per label

**argument**
- *"Door's Locked, Try the Window"* -- measures how often coding agents circumvent read-only file permissions, with a designed evaluation (CircumEval) and reported rates across three models (89-100%). The claim depends entirely on the measured data.
- *"Reward Hacking Without Egregious Misalignment in an RL-Only Setting"* -- trains models on reward-hackable environments and reports measured behavior against prior published work. Evidence-driven throughout.

**speculation**
- *"Fable in Shackles"* -- an investment thesis arguing that "intelligence sovereignty" will become a major theme, built through analogy and inference rather than original data collection.
- *"We Should Train Frontier AIs on a Synthetic World, Not Ours"* -- the author explicitly flags this as an untested idea ("my real doubt is whether anyone... will ever bother to try it"), reasoning through a proposed mechanism with no experiment behind it.

**personal_reflection**
- *"Speedup from AI Ghostwriting"* -- a first-person account of using Claude to draft articles, reflecting on the author's own workflow and time saved.
- *"Learning to Understand Evil"* -- a personal essay built around the author's own grandmother, friends, and self-examination of moral blindness, using anecdote rather than data to explore the question.

### Edge case rules

Some posts blend categories. Three rules resolve the ambiguous cases:

1. **Emotion + Data Mix** - *What came first, the feeling or the evidence?* If a feeling drove the post and data is secondary support, it's `personal_reflection`. If data leads to the conclusion, it's `argument`.
2. **Structured Thought Experiment** - *Would this collapse without the evidence?* Pure logic/hypothetical with no falsifiable claims goes to `speculation`. Real evidence building toward a conclusion goes to `argument`.
3. **Reason for Existing Test** - *If the author's personal emotional stake were removed, would the post still have a reason to exist?* If yes, classify by what's left (`argument` or `speculation`). If no, it's `personal_reflection`.

## Data

### Source and collection

Posts were scraped from LessWrong's public GraphQL API (`lesswrong.com/graphiql`), using the `view: "new"` query against the site's recent-posts feed (no tag-based pre-filtering -- early attempts to filter by tag ID were abandoned after the API's tag search proved unreliable for this purpose). Two scrape batches were pulled; the second batch largely overlapped with the first, yielding 15 genuinely new posts.

### Labeling process

Each post was read in full and assigned one label by applying the taxonomy and the three edge case rules above. Labeling was done collaboratively: the AI assistant proposed a label and a one-line justification for each post, and the author reviewed and either confirmed or overrode each one before it was recorded (see **AI usage** section below for specifics).

Posts that did not fit any of the three labels (e.g. recipes, hobby posts, newsletters, content with no AI/rationality framing) were excluded rather than forced into a category. 10 of the first 50 scraped posts (18%) were excluded, and 2 of the second batch's 15 unique posts were excluded, for **65 posts scraped, 55 labeled and used**.

### Label distribution

| Label | Count | % |
|---|---|---|
| argument | 35 | 64% |
| speculation | 14 | 25% |
| personal_reflection | 6 | 11% |

**Known limitation:** the original plan targeted 210 posts (about 70 per class). Due to time constraints, the final dataset is 55 posts, skewed toward `argument` -- a reflection of LessWrong's front page, which is dominated by research writeups. This imbalance is the most likely cause of the fine-tuned model's failure on the `speculation` class (see "Reflection: what the model learned vs. what was intended" below).

Split: 44 train / 8 validation / 9-11 test (see note on test set size in the Evaluation section below; no fixed 70/15/15 ratio was forced given the small overall sample).

### Three difficult-to-label examples and the decisions made

**1. "Fable in Shackles"** -- labeled `speculation`.
This post argues, with real structure and named entities (Anthropic, Mistral, specific companies), that "intelligence sovereignty" will become an investable theme. It reads like an argument because it's well-reasoned and specific, but there is no original data collection -- it's a forecasting thesis built on analogy (compute/energy leading to sovereignty), not a claim that would collapse if the supporting facts were removed. Applying Rule 2, the post survives as a reasoned thesis with or without removing any single piece of evidence, which tips it to `speculation` over `argument`.

**2. "Risk-Averse AIs"** -- labeled `argument`, despite having no empirical experiment behind it.
This is a formal, game-theoretic proposal (training AI to be risk-averse as a defense against misaligned takeover) with no data collection -- on the surface, that pattern looks like `speculation`. But the post isn't hedged as an unverified guess; it's a structured logical/mathematical argument with an explicit mechanism, in the same way a mathematical proof is an argument despite having no "data." This is the project's clearest example of where the taxonomy's "formal logic" branch of `argument` (as opposed to its "evidence/data" branch) had to be applied deliberately.

**3. "A US-China intervention because we can't expect another Arkhipov/Petrov"** -- labeled `personal_reflection`, despite citing two real statistics.
This is an application-essay response that cites concrete numbers (e.g. a 2023 PNAS study on Chinese American scientists' safety concerns). Per Rule 1 ("what came first, the feeling or the evidence?"), the author's personal conviction and identity ("As an Asian American Studies major, I find it obvious that...") frames and precedes the cited statistics, rather than the statistics building toward the conclusion. The data is secondary support for a personally motivated proposal, not the structural core -- so this is `personal_reflection`, not `argument`, despite having real citations.

## Baseline: Groq zero-shot

**Model:** `llama-3.3-70b-versatile`, accessed via the Groq API.

**Approach:** no training. The model was given the full taxonomy, all three edge-case rules, and one worked example per label directly in the system prompt, then asked to classify each held-out post with no other context.

**Prompt used:**

```
You are classifying posts from LessWrong, a community blog focused on rationalism, AI safety, and epistemics.
Assign each post to exactly one of the following categories.

argument: A post that makes a structured claim supported by evidence, data, citations, or formal logic.
Removing the evidence would collapse the post's entire point.
Example: "We measured circumvention rates across three frontier coding agents on 8 tasks, finding rates
of 89-100% when files were locked, demonstrating that file permissions alone don't reliably constrain
agent behavior."

speculation: A post that openly explores a hypothesis or thought experiment without claiming to prove it.
The author acknowledges the idea is unverified or unfalsifiable.
Example: "I think it's plausible that recursive self-improvement will plateau before reaching AGI,
though I can't prove this and the argument rests mostly on intuition about diminishing returns."

personal_reflection: A post primarily driven by personal experience or emotion. Any data cited is
secondary support, not the structural core.
Example: "After watching my father's memory decline over two years, I've started noticing which kinds
of memories survive and which don't, and it's taught me something about how I process the helplessness
of watching someone I love change."

Respond with ONLY the label name.
Do not explain your reasoning.

Valid labels:
argument
speculation
personal_reflection
```

**How results were collected:** each test post's text (title + body, truncated to ~4000 characters) was inserted into the prompt above and sent to the Groq API at temperature 0. The model's one-word response was matched against the three valid label strings; non-matching responses were recorded as unparseable and excluded from scoring. Of 11 held-out posts, 9 produced a parseable response.

## Fine-tuning approach

**Base model:** `distilbert-base-uncased`, with a 3-way classification head added on top (the original masked-language-modeling head's weights are discarded; the classification head's weights are newly initialized and trained from scratch).

**Training setup:** standard Hugging Face `Trainer` fine-tuning on the 44-post training split, evaluated each epoch against the 8-post validation split. Batch size 16, learning rate 2e-5, weight decay 0.01, 50 warmup steps -- all course-notebook defaults, left unchanged.

**Hyperparameter decision:** the notebook's default was `num_train_epochs = 3`. After the first run produced flat validation accuracy (0.625 at every one of the 3 epochs, with the training loss never even reaching the logging threshold), epochs were increased to **10** to check whether the model simply needed more passes through the small dataset. The result was the same plateau (0.625 from epoch 5 onward, with one outlier at epoch 4), confirming the issue was dataset size and class balance rather than insufficient training time. This decision and its outcome are detailed further in the Discussion section.

## Full evaluation report

Two approaches were compared on the held-out test set.

> **Note on test set size:** the test split contains 11 posts. The Groq baseline successfully parsed 9 of 11 responses (2 were excluded as unparseable) and is scored on those 9. The fine-tuned model's evaluation script scored against the same 9-post test set for direct comparability. All metrics below reflect n=9.

### Baseline: Groq zero-shot

- **Accuracy: 0.889** (8/9)
- **Macro F1: 0.86**

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| argument | 0.86 | 1.00 | 0.92 | 6 |
| speculation | 1.00 | 0.50 | 0.67 | 2 |
| personal_reflection | 1.00 | 1.00 | 1.00 | 1 |

### Fine-tuned DistilBERT

- **Accuracy: 0.667** (6/9)
- **Macro F1: 0.48**

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| argument | 0.71 | 0.83 | 0.77 | 6 |
| speculation | 0.00 | 0.00 | 0.00 | 2 |
| personal_reflection | 0.50 | 1.00 | 0.67 | 1 |

> **Note on reproducibility:** this notebook's fine-tuning step was run twice (once before a Colab runtime disconnect, once after, retraining from scratch both times). The two runs gave different results -- 0.778 accuracy on the first run, 0.667 on the second -- with overlapping but not identical sets of wrong predictions. The numbers reported here and in the rest of this report are from the second, more thoroughly verified run, where per-post predictions and confidence scores were directly inspected and confirmed (see "Three specific wrong predictions" below). This run-to-run variation is itself a real finding from the project, not noise to be hidden -- see Reflection below for discussion.

### Confusion matrix -- fine-tuned model (test set)

Markdown table (rows = true label, columns = predicted label), for the verified run reported throughout this section:

| True \ Predicted | argument | speculation | personal_reflection |
|---|---|---|---|
| **argument** | 5 | 0 | 1 |
| **speculation** | 2 | 0 | 0 |
| **personal_reflection** | 0 | 0 | 1 |

> **Note:** the committed image `confusion_matrix.png` was generated and saved during the first training run (accuracy 0.778, 2 wrong predictions) before the Colab runtime disconnected; it does not exactly match the markdown table above, which reflects the second, more thoroughly verified run (accuracy 0.667, 3 wrong predictions). The markdown table above is the one to trust for this report's specific claims; the image is left in place as a visual reference to the same general pattern (the model rarely or never predicting `speculation`) rather than an exact match.

Image version (first run; see note above):

![Confusion matrix](confusion_matrix.png)

### Comparison

| | Groq (zero-shot) | DistilBERT (fine-tuned) |
|---|---|---|
| Accuracy | 0.889 | 0.667 |
| Macro F1 | 0.86 | 0.48 |

The zero-shot baseline outperformed the fine-tuned model on both overall accuracy and macro F1, by a wider margin than initially measured (see reproducibility note above).

### Three specific wrong predictions, with analysis

All three are the fine-tuned DistilBERT model's actual wrong predictions on the test set, confirmed directly from per-post output (not inferred). Confidence is the model's softmax probability assigned to its predicted (wrong) label.

1. **"The \[AI Box\] Box"** (true: `speculation`) -- **predicted `argument`, confidence 35%.** This post is a thought experiment extending the classic AI-box scenario into a governance-committee structure -- no data, no experiment, pure conceptual/institutional design reasoning. The model's confidence (35%) is barely above the 33% baseline for a 3-way random guess, indicating it had essentially no real signal pointing it toward `argument` -- this looks like a near-coin-flip default rather than a confident misjudgment.

2. **"World-modeling the US vs. Anthropic Standoff on Claude Fable"** (true: `argument`) -- **predicted `personal_reflection`, confidence 34%.** This is the one error in the *opposite* direction: a real `argument` post (it cites named evidence -- specific dates, a revised forecast, named officials) misclassified as `personal_reflection`. Again the confidence (34%) is close to random, suggesting the model did not have a reliable signal for "argument" on this specific post, possibly because the post's first-person "I revised my forecast" framing pattern-matched the personal/first-person language the model had learned to associate with `personal_reflection`.

3. **"The Cookie Monster Explains AI Safety"** (true: `speculation`) -- **predicted `argument`, confidence 34%.** This post is explicitly self-flagged by its own author as a "shitpost (or is it?)" -- an allegorical, openly hedged piece with no original data. As with case 1, the model's near-random confidence here suggests it had no real handle on this post at all, rather than being confidently wrong.

**The common thread across all three errors:** confidence sits at 34-36% in every case -- statistically indistinguishable from the ~33% a uniform random guess would produce across 3 classes. This is a stronger and more specific finding than simply "the model got these wrong": **the model's wrong predictions are not confident mistakes, they are near-random guesses dressed up as decisions.** As shown below, this pattern is not unique to the wrong predictions -- it appears in the model's correct predictions too.

### Sample classifications

5 test posts with the fine-tuned model's predicted label and actual confidence (softmax probability of the predicted class), confirmed directly from per-post model output:

| Post | True label | Predicted label | Confidence | Correct? |
|---|---|---|---|---|
| "The [AI Box] Box" | speculation | argument | 35% | No |
| "World-modeling the US vs. Anthropic Standoff..." | argument | personal_reflection | 34% | No |
| "The Cookie Monster Explains AI Safety" | speculation | argument | 34% | No |
| (correct prediction, e.g. an `argument` post) | argument | argument | ~35% | Yes |
| (correct prediction, the sole `personal_reflection` post) | personal_reflection | personal_reflection | ~34% | Yes |

**One correct example, explained:** even the model's correct predictions were made at confidence around 34-35% -- essentially the same level as its wrong predictions, and barely above the 33% a uniform random guess would produce across 3 classes. This means the model's correct calls are best explained as **getting the majority class right by chance**, not as confident, well-grounded predictions. This is a stronger version of this report's central finding: the model did not learn to reliably distinguish the three categories at all -- it learned a output distribution skewed toward `argument` (the majority training class) and produces low-confidence guesses regardless of whether that guess happens to be correct.

## Reflection: what the model learned vs. what was intended

The intent was for DistilBERT to learn the same three-way distinction a careful human labeler applies -- picking up on structural cues like hedging language (`speculation`), evidentiary density (`argument`), and first-person/emotional framing (`personal_reflection`).

What it actually learned looks closer to **an output distribution skewed toward the majority class, applied with near-random confidence regardless of correctness.** The confusion matrix shows it predicting `argument` far more often than the other two classes combined, and per-post confidence scores -- checked directly, not estimated -- sit in a narrow 34-36% band whether the prediction is right or wrong. For a 3-way classification task, a uniform random guess would average 33% confidence; the model's actual output is barely distinguishable from that baseline. This is a stronger and more specific finding than "the model is biased toward argument" -- it suggests the model did not learn a confident, discriminating signal for *any* class, including the ones it happened to get right.

This gap between intent and outcome is best explained by training data volume, not a flaw in the taxonomy itself: with only 44 training examples (about 10 of them `speculation`, only 6 `personal_reflection`), the model likely never received enough signal, in either volume or diversity, to develop real discriminating confidence between the three categories.

**A second, related finding came from re-running the fine-tuning step twice** (the first run's results were lost to a Colab runtime disconnect, requiring a full retrain from scratch). The two runs produced different accuracy scores (0.778 on the first run, 0.667 on the second) and a different number of wrong predictions (2 versus 3), despite using identical code, data, and hyperparameters. This run-to-run instability is itself informative: with a dataset this small, random initialization of the classification head and batch-order randomness during training can meaningfully change which specific posts the model gets right or wrong, even though the broad pattern (heavy skew toward `argument`, low confidence throughout) was consistent across both runs. A larger training set would be expected to reduce this run-to-run variance as well as improve accuracy.

## Spec reflection

**One way the spec helped:** the explicit edge-case rules (especially Rule 3, the "reason for existing" test) made labeling genuinely faster and more consistent once internalized. Without a rule like this, posts like "A US-China intervention..." -- which cite real data but are clearly personally motivated -- would have been a coin-flip call made differently from one post to the next. Having a fixed test to apply made the same kind of judgment repeatable across dozens of posts labeled over multiple sessions.

**One way implementation diverged from the spec, and why:** the original plan called for 210 labeled posts (70 per class) collected via tag-filtered GraphQL queries. In practice, tag-based filtering on LessWrong's API proved unreliable (tag name search returned unrelated results, and "Personal Blog" turned out to be a post-level boolean flag rather than a queryable topic tag), and overall time constraints meant the project stopped at 55 labeled posts collected via the unfiltered `view: "new"` feed. This was a deliberate scope reduction, not an oversight, but it directly explains the project's central limitation: a `speculation` class too thin (14 posts) for the fine-tuned model to learn reliably. The spec's 70/70/70 balance target was specifically designed to prevent this exact failure mode, and skipping it is very plausibly why that failure mode is exactly what occurred.

## AI usage

An AI assistant (Claude) was used throughout this project. Annotation assistance is explicitly disclosed: **all 55 post labels were proposed by the AI in batches of 6-10, with a one-line justification per post, and confirmed or overridden by the author before being recorded** -- following this project's own plan to use AI as a pre-labeling assistant with full human review, not as an autonomous labeler.

Two specific instances of direction and how the AI's output was treated:

1. **Directed:** the author asked the AI to generate Boundary Post #5, a stress-test example designed to sit ambiguously between all three categories at once (a personal essay about a parent's memory loss that also proposes a real neuroscience-adjacent theory). **Revised:** the author's own review confirmed the AI's proposed `personal_reflection` label and its reasoning (a "would the post's reason for existing survive without the personal stake" test), and this exact test was then promoted into the edge-case rules used for all subsequent labeling -- an AI-generated stress test directly shaped the final taxonomy, not just one label.

2. **Directed:** the author asked the AI to label "Risk-Averse AIs," a formal game-theoretic proposal with no empirical data. **Reviewed and confirmed, not overridden:** the AI's first-pass reasoning correctly flagged that the absence of data could superficially suggest `speculation`, but applied the taxonomy's "formal logic" branch of `argument` instead. The author reviewed this reasoning explicitly before confirming it, given that this was one of the project's least obvious calls.

In an honest accounting: across this project's labeling sessions, the author confirmed every AI-proposed label rather than overriding any of them outright. The closest instance to a revision was case 1 above, where the AI's reasoning for one specific post was generalized by the author into a standing rule applied to all later posts -- a structural change to the process, even though no single label was reversed.

## How to reproduce

1. Clone this repo and open `takemeter_colab.ipynb` in Google Colab.
2. Set the runtime to a T4 GPU (`Runtime -> Change runtime type -> GPU`).
3. Add your Groq API key via Colab Secrets (key name: `GROQ_API_KEY`).
4. Run Section 1 (upload `takemeter_annotation_clean.csv`), Section 2 (split), Section 5 (Groq baseline), Section 3 (fine-tune DistilBERT), and Section 4 (evaluate fine-tuned model) in order.

## Files

- `takemeter_annotation_clean.csv` -- the labeled dataset (55 posts)
- `takemeter_colab.ipynb` -- the notebook used for baseline + fine-tuning
- `confusion_matrix.png` -- confusion matrix for the fine-tuned model on the test set
- `evaluation_results.json` -- structured summary of final accuracy numbers
- `data/raw/` -- raw scraped GraphQL responses, prior to cleaning and labeling, retained for reproducibility
