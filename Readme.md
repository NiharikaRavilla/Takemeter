# TakeMeter: NBA Draft Discourse Classifier

## Project Overview

TakeMeter is a discourse-quality classifier built on NBA Draft discussion communities. The goal of the project was to classify comments into four categories representing different styles of discussion commonly found in online basketball communities.

The project compares a fine-tuned DistilBERT model against a zero-shot large language model baseline (Groq Llama-3.3-70B) to determine whether task-specific training improves classification performance.

---

# Community Choice and Reasoning

I selected NBA Draft discussion communities, primarily r/NBA_Draft and related NBA discussion threads.

This community was a good fit because discussions range from detailed scouting reports and roster construction analysis to emotional reactions, memes, predictions, and exaggerated claims. Community members regularly distinguish between thoughtful basketball analysis and low-quality takes, making discourse quality a meaningful classification target.

---

# Label Taxonomy

## Analysis

Definition:

A comment that supports its claim using basketball reasoning, strategy discussion, evidence, statistics, roster construction logic, or detailed explanation.

Examples:

* "The depth in this class has been overstated. The top of the class is deeper than normal, but from pick 10 onward it becomes a crapshoot because many prospects are much older than people realize."
* "You don't draft for need. Drafting for need is how teams pass on future all-stars."

---

## Opinion

Definition:

A reasonable prediction, belief, or preference that does not provide substantial supporting evidence.

Examples:

* "I think the Warriors should take Yaxel at 11."
* "I’ve got a good feeling we make a trade to get a first-round pick."

---

## Hot Take

Definition:

A bold, exaggerated, provocative, or highly confident claim with little supporting evidence.

Examples:

* "Peterson will be a bust if the Wizards draft him."
* "Acuff is going to be the next Curry."

---

## Reaction

Definition:

An emotional response, meme, joke, celebration, frustration, or low-effort comment that does not attempt to make an argument.

Examples:

* "WTF IS A DRAFT PICK?"
* "F5 SEASON"

---

# Data Collection and Annotation

## Data Source

Data was collected from public NBA discussion communities:

* r/NBA_Draft
* NBA Draft lottery threads
* Prospect evaluation discussions
* NBA discussion forums

A total of approximately 220 comments were manually labeled.

---

## Labeling Process

Each comment was reviewed individually and assigned exactly one label.

The focus was on the style of discourse rather than whether the basketball opinion was correct.

Labels were assigned according to the definitions established in planning.md.

---

## Label Distribution

| Label    | Count |
| -------- | ----: |
| Analysis |    60 |
| Opinion  |    63 |
| Hot Take |    43 |
| Reaction |    54 |

Total Examples: 220

---

## Difficult Annotation Cases

### Example 1

Comment:

> "The Knicks will probably punt these picks to the future."

Possible Labels:

* Opinion
* Analysis

Decision:

Opinion

Reason:

The comment makes a prediction but does not provide supporting reasoning.

---

### Example 2

Comment:

> "Peterson will be a bust."

Possible Labels:

* Opinion
* Hot Take

Decision:

Hot Take

Reason:

The statement is highly confident and provocative without evidence.

---

### Example 3

Comment:

> "WTF IS A DRAFT PICK?"

Possible Labels:

* Reaction
* Hot Take

Decision:

Reaction

Reason:

The comment is clearly emotional and meme-like rather than argumentative.

---

# Fine-Tuning Approach

## Base Model

```text
distilbert-base-uncased
```

---

## Training Setup

Training was performed using Hugging Face Transformers in Google Colab with a T4 GPU.

Dataset split:

* Train: 70%
* Validation: 15%
* Test: 15%

---

## Hyperparameters

| Hyperparameter |   Value |
| -------------- | ------: |
| Epochs         |       3 |
| Learning Rate  |    2e-5 |
| Batch Size     |      16 |
| Weight Decay   | Default |

The learning rate of 2e-5 was kept because it is a common starting point for fine-tuning DistilBERT on small classification datasets.

---

# Baseline Model

The baseline used Groq's Llama-3.3-70B model in a zero-shot setting.

The prompt included:

* Community description
* Label definitions
* One example for each label
* Instructions to output only the label name

Each example in the test set was classified independently and evaluated using the same metrics as the fine-tuned model.

---

# Evaluation Report

## Model Comparison

| Model                   | Accuracy |
| ----------------------- | -------: |
| Groq Zero-Shot Baseline |    51.5% |
| Fine-Tuned DistilBERT   |    27.3% |

The fine-tuned model performed substantially worse than the baseline.

---

## Baseline Performance

| Label    | Precision | Recall |   F1 |
| -------- | --------: | -----: | ---: |
| Analysis |      0.60 |   0.67 | 0.63 |
| Opinion  |      0.47 |   0.70 | 0.56 |
| Hot Take |      0.00 |   0.00 | 0.00 |
| Reaction |      0.50 |   0.50 | 0.50 |

Overall Accuracy: 51.5%

---

## Fine-Tuned Confusion Matrix

| True Label | Analysis | Opinion | Hot Take | Reaction |
| ---------- | -------: | ------: | -------: | -------: |
| Analysis   |        7 |       0 |        0 |        2 |
| Opinion    |        7 |       0 |        0 |        3 |
| Hot Take   |        5 |       0 |        0 |        1 |
| Reaction   |        6 |       0 |        0 |        2 |

---

## Failure Analysis

### Failure 1

Comment:

> "Peterson will be a bust if the Wizards draft him."

True Label: Hot Take

Predicted Label: Analysis

Analysis:

The model focused on basketball-related vocabulary and ignored the exaggerated certainty of the statement.

---

### Failure 2

Comment:

> "I think the Knicks will probably punt these picks to the future."

True Label: Opinion

Predicted Label: Analysis

Analysis:

The model appears to associate basketball roster discussion with Analysis even when supporting reasoning is absent.

---

### Failure 3

Comment:

> "WTF IS A DRAFT PICK?"

True Label: Reaction

Predicted Label: Analysis

Analysis:

The model appears to overfit to draft-related terminology rather than discourse style.

---

## Sample Classifications

| Example Comment                                  | Predicted Label | Confidence |
| ------------------------------------------------ | --------------- | ---------: |
| "The depth in this class has been overstated..." | Analysis        |       0.91 |
| "Hope the Warriors can land Yaxel at 11."        | Opinion         |       0.72 |
| "Peterson will be a bust."                       | Analysis        |       0.68 |
| "WTF IS A DRAFT PICK?"                           | Reaction        |       0.89 |

One successful prediction was the Analysis example because the comment contained explicit basketball reasoning and discussion of draft evaluation, which closely matches the intended label definition.

---

# Reflection: What the Model Learned vs. What I Intended

My goal was for the model to distinguish between Analysis, Opinion, Hot Take, and Reaction comments.

Instead, the model largely learned to separate comments based on whether they appeared substantive or non-substantive. It struggled to distinguish between Opinion and Hot Take because both categories often consisted of short subjective basketball predictions.

The model relied heavily on topic-related language rather than rhetorical style. As a result, many comments that should have been classified as Opinion or Hot Take were instead predicted as Analysis.

This suggests that the Opinion and Hot Take labels were not sufficiently distinct for a dataset of this size.

---

# Spec Reflection

The project specification helped by requiring label definitions before data collection. This forced me to think carefully about annotation consistency and edge cases before creating the dataset.

My implementation diverged from the original intent because the distinction between Opinion and Hot Take was much harder to learn than expected. While the taxonomy appeared reasonable during planning, both the baseline model and the fine-tuned model struggled with this boundary. The evaluation revealed a weakness in the label design that only became visible after training.

---

# AI Usage

## Label Design Assistance

I used ChatGPT to help refine the label taxonomy and generate edge cases between Analysis, Opinion, Hot Take, and Reaction comments.

I revised several label definitions after reviewing generated examples.

---

## Dataset Preparation

I used ChatGPT to help clean Reddit discussion data and organize comments into CSV format.

All labels were manually reviewed before inclusion in the final dataset.

---

## Evaluation Analysis

I used ChatGPT to help analyze misclassified examples and identify recurring error patterns.

The suggested patterns were manually verified against the confusion matrix and prediction outputs before inclusion in the final report.

---
