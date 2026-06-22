# TakeMeter Planning Document

## Community

For this project, I chose the NBA Reddit community, specifically discussion threads related to the NBA Draft. This community is a good fit for a classification task because comments range from detailed basketball analysis and roster construction discussions to emotional reactions, predictions, memes, and exaggerated claims. The variation in discourse quality makes it possible to define meaningful labels that reflect how NBA fans communicate and evaluate takes.

---

# Labels

## Analysis

**Definition:** A comment that supports its claim using basketball reasoning, strategic discussion, evidence, roster construction logic, or detailed explanation.

### Examples

> "The depth in this class has been overstated. I think the top of the class is deeper than normal... from like 9 or 10 on, it's gonna be a real crap shoot..."

> "You don't draft for need in the NBA draft. Just take the best guy there and figure it out later. Drafting for need is how teams end up taking a shitty center and passing on a future all star wing or guard."

### Uncertain Example

> "The Knicks will probably just punt these picks to the future but I wouldn’t hate a defensive/rebounding type big who can also shoot FT at a respectable rate."

This contains basketball reasoning but is also partially a personal preference.

---

## Opinion

**Definition:** A reasonable prediction, belief, or preference that does not provide substantial supporting evidence.

### Examples

> "I’ve got a good feeling we make a trade to get a spot in the first round in the draft."

> "Hope the Warriors can land Yaxel at 11. With Jimmy out they need a player that can contribute right away."

### Uncertain Example

> "The Knicks will probably just punt these picks to the future."

This is a prediction but may also involve basketball reasoning.

---

## Hot Take

**Definition:** A bold, exaggerated, provocative, or highly confident claim that provides little meaningful justification.

### Examples

> "Peterson will be a bust if Wizards will draft him."

> "Aday fs getting picked by Bulls if he falls to 15."

### Uncertain Example

> "Jokic is clearly the best player in the world."

The statement is strong but may also be a reasonable opinion depending on context.

---

## Reaction

**Definition:** An emotional response, meme, joke, celebration, frustration, or low-effort comment that does not attempt to make an argument.

### Examples

> "WTF IS A DRAFT PICK?"

> "F5 SEASON"

### Uncertain Example

> "We have 3 picks?!"

This is mostly a reaction but also expresses surprise about team circumstances.

---

# Hard Edge Cases

The most difficult distinction is between Analysis and Opinion.

Example:

> "The Knicks will probably just punt these picks to the future but I wouldn’t hate a defensive/rebounding type big who can also shoot FT at a respectable rate."

This comment includes both personal preference and basketball reasoning.

### Decision Rule

If the comment primarily explains why a claim is true using basketball reasoning, strategy, or evidence, it will be labeled Analysis.

If the comment mainly expresses a preference, prediction, or belief without substantial support, it will be labeled Opinion.

A secondary edge case exists between Opinion and Hot Take.

### Decision Rule

Reasonable and commonly defensible claims will be labeled Opinion.

Exaggerated, absolute, or intentionally provocative claims will be labeled Hot Take.

---

# Data Collection Plan

Data will be collected from public NBA Reddit discussion threads, with a focus on NBA Draft discussions.

Sources include:

* Draft discussion threads
* Team-specific draft threads
* Prospect discussions
* Trade speculation discussions

Target dataset size: at least 220 comments.

Target distribution:

| Label    | Target Count |
| -------- | -----------: |
| Analysis |        50–60 |
| Opinion  |        50–60 |
| Hot Take |        50–60 |
| Reaction |        50–60 |

If one label is underrepresented, I will intentionally sample additional comments from thread types where that label appears more frequently. For example, reaction comments are common in live discussion threads while analysis comments are more common in prospect and roster discussions.

The dataset will be split using stratified sampling into training, validation, and test sets.

---

# Evaluation Metrics

Accuracy will be reported because it measures overall classification performance.

However, accuracy alone is not sufficient because some labels may be easier to predict than others.

Additional metrics:

* Precision per class
* Recall per class
* F1 score per class
* Macro F1 score
* Confusion Matrix

These metrics will help identify whether the model consistently confuses certain labels, such as Opinion and Analysis or Opinion and Hot Take.

The same evaluation metrics will be used for both the fine-tuned DistilBERT model and the Groq zero-shot baseline.

---

# Definition of Success

The classifier will be considered successful if:

* Test accuracy is at least 75%
* Macro F1 score is at least 0.70
* The fine-tuned DistilBERT model outperforms the Groq zero-shot baseline
* No individual class has an F1 score below 0.60

For a real community moderation or discourse-quality tool, these thresholds would indicate that the model provides useful signal while still acknowledging that subjective discourse classification is inherently imperfect.

---

# AI Tool Plan

## Label Stress-Testing

Before annotation begins, I will use ChatGPT to generate comments that intentionally sit between two labels.

If I cannot confidently classify those examples using my definitions, I will revise the definitions before beginning large-scale annotation.

---

## Annotation Assistance

I may use ChatGPT to suggest labels for comments before reviewing them manually.

All labels included in the final dataset will be verified by me.

Any AI-assisted labels will be documented in the final report for transparency.

---

## Failure Analysis

After evaluating the model, I will provide misclassified examples to ChatGPT and ask it to identify possible patterns.

Potential error patterns include:

* Confusion between Opinion and Analysis
* Confusion between Opinion and Hot Take
* Difficulty handling sarcasm
* Difficulty handling very short comments
* Overreliance on specific keywords

Any pattern suggested by the AI will be verified manually using the actual misclassified examples before being included in the evaluation report.
