# TakeMeter Planning Document

## 1. Community
LessWrong is a community blog focused on rationalism, AI safety, and epistemics where researchers, engineers, and intellectuals discuss ideas ranging from AI alignment to personal philosophy. I chose it because the discourse varies enormously — a single day's posts can include rigorous technical arguments, open-ended philosophical speculation, and personal reflections — making it ideal for a classification task.

## 2. Labels

### `argument`
A post that makes a structured claim supported by evidence, data, citations, or formal logic. Removing the evidence would collapse the post's entire point.
- Example 1: Guardian Angels (gwern)
- Example 2: Agentic Frameworks (astle dsa)

### `speculation`
A post that openly explores a hypothesis or thought experiment without claiming to prove it. The author acknowledges the idea is unverified or unfalsifiable.
- Example 1: What the Shadow Feels (Winry)
- Example 2: The AI Box Box (Donovan)

### `personal_reflection`
A post primarily driven by personal experience or emotion. Any data cited is secondary support, not the structural core.
- Example 1: Women Should Be Able to Open Things (KatjaGrace)
- Example 2: I Grade Every NBA Game (proshowersinger)


## 3. Hard Edge Cases

### Edge Case 1: Emotion + Data Mix
Posts that open with personal frustration or experience but cite real data or statistics.

Could belong to: `personal_reflection` OR `argument`

Decision rule: Ask "what came first — the feeling or the evidence?" If emotion drives the post and data is secondary support → `personal_reflection`. If data leads to a conclusion → `argument`.

Real example: "Women Should Be Able to Open Things" → labeled `personal_reflection` because frustration drives the post, data just validates the feeling.

### Edge Case 2: Structured Thought Experiment
Posts that are logically structured like an argument but contain zero empirical evidence — pure hypothetical reasoning.

Could belong to: `speculation` OR `argument`

Decision rule: Ask "would this collapse without evidence?" If the post uses only logic to explore a hypothetical with no falsifiable claims → `speculation`. If it builds toward a provable conclusion with real evidence → `argument`.

Real example: "The AI Box Box" → labeled `speculation` because it's entirely hypothetical with no empirical backing.

### Edge Case 3: The "Reason for Existing" Test

Use when a post has elements of all three labels (data, hedged hypothesis, and personal stakes) and Rules 1–2 don't resolve it cleanly.
Decision: "If I removed the author's personal emotional stake entirely, would the post still have a reason to exist?"
Yes → the personal frame is just a data source; classify by what's left (argument or speculation)
No → the analysis is in service of processing an experience; classify as personal_reflection
Example: Father's-memory-as-reconstruction post → personal_reflection (the theory has no reason to exist on the page without his decline motivating it, even though it cites real literature and proposes a falsifiable mechanism)

## 4. Data Collection Plan

### Source
LessWrong public GraphQL API (lesswrong.com/graphiql)
- Public posts only, no authentication required
- Collecting from: Latest Posts, Frontpage, 
  and Personal Blog sections

### Target Distribution
- `argument` → 70 posts
- `speculation` → 70 posts  
- `personal_reflection` → 70 posts
- Total: 210 posts (buffer for unlabelable posts)

### Collection Strategy
- Argument: scrape from Frontpage and AI/rationality tags
- Speculation: scrape from Philosophy and Futurism tags
- Personal Reflection: scrape from Personal Blog tag

### If A Label Is Underrepresented
If after 200 examples any label falls below 60 posts,actively search LessWrong using tag filters to find more examples of that specific type before moving to annotation.

### Labeling Process
1. Read each post fully — no skimming
2. Apply decision rules from Section 3
3. Flag difficult cases in notes column
4. Document at least 3 genuinely hard cases


## 5. Evaluation Metrics

### Primary Metrics

**Overall Accuracy**
Fraction of test examples correctly classified. Useful as a headline number but insufficient alone — a model predicting only `argument` would score 33% which looks better than random but is useless.

**Per-Class F1 Score**
Harmonic mean of precision and recall per label.
This is the most important metric because:
- Precision: "when the model predicts this label, is it right?"
- Recall: "of all posts with this label, how many did the model catch?"
- F1 balances both — a model can't cheat by being overly conservative or overly aggressive

**Macro F1**
Average F1 across all 3 classes equally weighted. This is our single most important number because it treats all classes equally regardless of size — critical since our dataset is balanced.

### Secondary Metrics

**Confusion Matrix**
Shows exactly which labels the model confuses and in which direction. For example if speculation → argument errors are high, the model hasn't learned that boundary.

**Baseline Comparison**
Compare fine-tuned DistilBERT against zero-shot Groq llama-3.3-70b-versatile on the same test set. Fine-tuning should meaningfully outperform baseline especially on the harder speculation vs argument boundary.

### What I'm Watching For
The hardest boundary is `speculation` vs `argument` — both are intellectual posts but one has evidence and one doesn't. Per-class F1 will reveal if the model learned this distinction or collapsed them into one category.

## 6. Definition of Success

### Minimum Bar (Acceptable)
- Overall accuracy ≥ 70% on test set
- Macro F1 ≥ 0.65 across all 3 classes
- Fine-tuned model beats zero-shot baseline by at least 10 percentage points
- No single class F1 below 0.50 — meaning the model has learned something meaningful about every label, not just the easy ones.

### Strong Performance (Good)
- Overall accuracy ≥ 75%
- Macro F1 ≥ 0.72
- Per-class F1 ≥ 0.65 for all labels including 
  the hardest boundary (speculation vs argument)

### Deployment Ready (Excellent)
- Overall accuracy ≥ 80%
- Macro F1 ≥ 0.75
- Confusion matrix shows no single off-diagonal cell dominating errors
- Model confidence scores are meaningful — high confidence predictions are more accurate than low confidence ones

### Red Flags To Watch For
- Fine-tuned model performs worse than baseline 
  → check for label leakage or class imbalance
- Accuracy > 95% on a subjective task 
  → check for test set contamination
- One class F1 ≈ 0 
  → annotation inconsistency or boundary problem

### Real World Usefulness Bar
This classifier would be genuinely useful as a LessWrong post tagger if it achieves ≥ 75% accuracy
— meaning it gets 3 out of 4 posts right, which is good enough to assist human moderators without replacing their judgment entirely.

## 7. AI Tool Plan

### 1. Label Stress-Testing
Before annotating 200 examples I will give Claude my 3 label definitions and edge case rules and ask it to generate 10 posts that sit right at the boundary between two labels — specifically:
- Between `argument` and `speculation` 
  (structured but no evidence)
- Between `speculation` and `personal_reflection`
  (personal but also exploratory)

If Claude produces posts I cannot cleanly classify,I will tighten my definitions before annotating.This happens BEFORE data collection begins.


### 2. Annotation Assistance
I will use Claude to pre-label batches of 20-30 posts at a time by providing:
- My exact label definitions from Section 2
- My edge case rules from Section 3
- The raw post text

I will then manually review and correct every single pre-assigned label — no skimming. I will track which examples were pre-labeled by adding 
a `prelabeled` column to my CSV with True/False. This will be disclosed in the README AI usage section.

### 3. Failure Analysis
After fine-tuning, I will paste all wrong predictions into Claude and ask it to identify systematic patterns such as:
- Are errors concentrated in short posts?
- Is one label pair consistently confused?
- Do sarcastic or ironic posts confuse the model?
- Are there topic-specific failure patterns?

I will then verify every pattern Claude identifies by manually re-reading the examples myself before including anything in my evaluation report.

### Tools Being Used
- Claude (Anthropic) — stress testing, annotation assistance, failure analysis
- Groq llama-3.3-70b-versatile — zero-shot baseline classification
- No AI tool will make final labeling decisions — all labels are human verified