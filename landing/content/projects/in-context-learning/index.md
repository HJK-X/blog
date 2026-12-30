---
title: "In-context learning"
summary: "Can a transformer learn polynomial regression just from examples in its prompt?"
weight: 5
---

**August – December 2023** · Python, PyTorch, transformers · UC Berkeley team project

Earlier research showed that a transformer can learn simple functions, such as linear regression, from examples in its prompt. Our team of five tested whether that extends to polynomials.

![Five graphs of the model's error against the number of examples. Error falls to near zero for degrees 1 to 3, and stays erratic for degree 5.](results.png)

## What we did

- **Extended the original code** with new polynomial tasks, and trained GPT-2 style models on them.
- **Compared the transformer** with standard methods such as least squares and XGBoost.
- **Wrote a paper** and presented it to a panel.

## What we found

- With 10 to 15 examples, the model could predict polynomials of degree 1 to 3.
- At degrees 5 and 10 it did little better than always guessing zero, even with more examples.

[Code and paper on GitHub](https://github.com/HJK-X/in-context-learning)
