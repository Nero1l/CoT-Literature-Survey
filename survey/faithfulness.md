# Faithfulness of reasoning traces

A model may give the right answer and still misidentify the evidence behind it. Faithfulness studies therefore need an observable comparison. Some change an input and ask whether the explanation predicts the new answer. Others change a reasoning step, or the knowledge behind that step, and measure what happens downstream. Monitoring studies ask a related question about what a reader can detect from the trace.

## Testing explanations on counterfactual inputs

### Do Models Explain Themselves? Counterfactual Simulatability of Natural Language Explanations

The researchers generate variations of an input and ask whether a reader who sees the original explanation can predict the model’s behavior on those variations. They score both the precision of these predictions and the range of changes the explanation covers. Across multi-hop factual reasoning and reward modeling, explanations that readers found plausible could still yield inaccurate predictions of model behavior. [Yanda Chen et al. · ICML 2024](https://proceedings.mlr.press/v235/chen24bl.html)

### Walk the Talk? Measuring the Faithfulness of Large Language Model Explanations

An auxiliary model rewrites the input to vary a concept, such as a job candidate’s gender, while retaining the other relevant details. A hierarchical Bayesian model estimates how the edit changes the answer across individual questions and the dataset. Comparing these effects with the explanations reveals influential concepts a model omits, as well as medical evidence whose importance it misstates. [Katie Matton et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b5ec50eb177908f21f78ed0d76ed525c-Abstract-Conference.html) · [Code](https://github.com/kmatton/walk-the-talk)

## Intervening on steps and the knowledge behind them

### Thought Branches: Interpreting LLM Reasoning Requires Resampling

Starting from a shared prefix, the authors sample alternative continuations and measure how often the final decision changes. Because a deleted idea can reappear later, they also repeatedly resample to keep equivalent content out of the continuation. Some planning statements were difficult to remove, yet their successful removal substantially changed outcomes, a dependence a single edit could miss. [Uzay Macar et al. · ICLR 2026](https://arxiv.org/abs/2510.27484)

### Measuring Chain of Thought Faithfulness by Unlearning Reasoning Steps

Faithfulness by Unlearning Reasoning steps (FUR) targets the information expressed by an individual step in the model weights, then measures the effect on the model’s prediction for the same question. Across four models and five multiple-choice question-answering datasets, unlearning selected steps could change the answer. The interpretation depends on how selectively the parameter update removes the targeted information. [Martin Tutek et al. · EMNLP 2025](https://aclanthology.org/2025.emnlp-main.504/)

### Making Reasoning Matter: Measuring and Improving Faithfulness of Chain-of-Thought Reasoning

After testing how strongly intermediate steps mediate the answers of twelve models, the authors train two components. One learns to generate intermediate inferences, and the other learns from counterfactual preferences to condition the answer on those inferences. Their FRODO models showed greater dependence on the generated rationales than models trained with standard supervised fine-tuning. [Debjit Paul et al. · Findings of EMNLP 2024](https://aclanthology.org/2024.findings-emnlp.882/)

## Evaluating the metrics and the monitors

### Faithfulness Metrics Don't Measure Faithfulness: A Meta-Evaluation with Ground Truth

BonaFide uses tasks constructed so that the output reveals a required intermediate computation. These constraints provide reference labels for individual steps and whole traces, enabling direct comparisons between metrics. Across thirteen tasks, the best metric for whole traces transferred poorly to individual steps. The benchmark tests aspects of computation recoverable from those task designs. [Yoav Gur-Arieh et al. · NeurIPS 2026](https://arxiv.org/abs/2605.25052) · [Benchmark](https://huggingface.co/collections/yoavgurarieh/bonafide)

### Monitoring Monitorability

The authors compare monitors that see only actions with monitors that also see the reasoning trace. Their evaluation suite asks whether a monitor can detect an intervention, a property of the reasoning process or a property of the outcome. Access to the trace generally improved detection, and longer traces were often easier to monitor. This experiment measures the information available to an observer, even when the causal role of a particular sentence is unknown. [Melody Y. Guan et al. · ICML 2026](https://proceedings.mlr.press/v306/guan26h.html)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/faithfulness.md)
