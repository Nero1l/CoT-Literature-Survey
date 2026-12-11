# Prompting and task decomposition

A chain of thought (CoT) gives a model space to generate intermediate text before answering. What goes into that space matters. A scratchpad can carry a partial calculation forward, a template can specify the quantities a decision requires, and a verbal description can discard details that mattered in the original input. The studies below distinguish these uses through direct-answer baselines, formal models and structured prompting experiments.

## Comparing direct and step-by-step answers

### To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning

The authors combine a meta-analysis of more than 100 papers with direct-versus-CoT evaluations on 20 datasets and 14 models. On MMLU, the two prompts performed similarly for questions and responses without an equals sign. Separating the plan from its execution showed that much of the gain on symbolic tasks came from executing intermediate operations, where a symbolic solver could improve on the model. [Zayne Sprague et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ead542f13a38179d1b55b88610f959a1-Abstract-Conference.html)

### Mind Your Step (by Step): Chain-of-Thought can Reduce Performance on Tasks where Thinking Makes Humans Worse

The authors adapt six experiments from cognitive psychology, including learning an artificial grammar, recognizing faces and learning a category with exceptions. Asking for intermediate reasoning reduced performance on these three task types. In the category task, a verbal rule can capture the regularity across examples while losing the exception needed for the next prediction. [Ryan Liu et al. · ICML 2025](https://proceedings.mlr.press/v267/liu25t.html)

## Modeling the computation between steps

### Chain of Thought Empowers Transformers to Solve Inherently Serial Problems

For a constant-depth transformer with constant-bit precision, the authors construct a sequence of intermediate outputs that simulates a Boolean circuit, using one generation step per gate. Experiments on permutation composition, iterated squaring and circuit evaluation show why the construction matters. A later step can reuse a partial result in tasks where the next operation depends on it. [Zhiyuan Li et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/3309b4112c9f04a993f2bbdd0274bba1-Abstract-Conference.html)

### How does Chain of Thought decompose complex tasks?

The paper models a many-way choice as a tree of smaller classification problems and estimates how classification error changes with the number of alternatives. Smaller choices can be easier, but each additional decision creates another opportunity to go wrong. Under the model's assumptions, the number of branches per node determines whether decomposition helps and which depth minimizes error. [Amrut Nadgir et al. · ICML 2026](https://proceedings.mlr.press/v306/nadgir26a.html)

## Specifying what each step should produce

### SELF-DISCOVER: Large Language Models Self-Compose Reasoning Structures

Given examples from a task, the model selects reasoning operations from a supplied list, adapts them to the task and assembles a reusable template. It fills that template for each new instance. Task-specific structures improved on ordinary CoT on benchmarks including BIG-Bench Hard and MATH, and some structures transferred between model families. [Pei Zhou et al. · NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e41efb03e20ca3c231940a3c6917ef6f-Abstract.html)

### DeLLMa: Decision Making Under Uncertainty with Large Language Models

DeLLMa identifies uncertain states of the world, forecasts their probabilities and asks the model to rank outcomes for action–state pairs. The rankings supply preferences for fitting a utility function, which allows actions to be compared by expected utility. The authors test the resulting choices in historical agricultural and stock-investment scenarios, where forecast error and preference estimation can be inspected separately. [Ollie Liu et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/6cd3ac24cdb789beeaa9f7145670fcae-Paper-Conference.pdf)

### Decomposed Prompting Does Not Fix Knowledge Gaps, But Helps Models Say “I Don’t Know”

On closed-book multi-hop questions, the authors compare a direct response with two ways to answer through subquestions. Accuracy gains from decomposition shrank on frontier models, yet disagreement between the three responses remained informative about errors. Using that disagreement to withhold an answer improved error detection against the uncertainty baselines tested. [Dhruv Madhwal et al. · Findings of ACL 2026](https://aclanthology.org/2026.findings-acl.1829/)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/prompting.md)
