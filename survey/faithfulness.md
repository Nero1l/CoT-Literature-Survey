# Faithfulness of reasoning traces

These papers study how closely written explanations reflect what shapes an answer and what an observer can learn from them.

## Explanations under changes to the input

- **Do Models Explain Themselves? Counterfactual Simulatability of Natural Language Explanations**<br>
  Even a plausible explanation can mislead readers about how a model will answer related questions. [Yanda Chen et al. · ICML 2024](https://proceedings.mlr.press/v235/chen24bl.html)
- **Walk the Talk? Measuring the Faithfulness of Large Language Model Explanations**<br>
  Models can omit influential social cues and misstate the importance of medical evidence. [Katie Matton et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b5ec50eb177908f21f78ed0d76ed525c-Abstract-Conference.html) · [Code](https://github.com/kmatton/walk-the-talk)

## Which steps influence an answer?

- **Thought Branches: Interpreting LLM Reasoning Requires Resampling**<br>
  Some planning statements strongly influence how the rest of a reasoning trace unfolds. [Uzay Macar et al. · ICLR 2026](https://arxiv.org/abs/2510.27484)
- **Measuring Chain of Thought Faithfulness by Unlearning Reasoning Steps**<br>
  The paper asks whether knowledge mentioned in a step actually supports the model’s prediction. [Martin Tutek et al. · EMNLP 2025](https://aclanthology.org/2025.emnlp-main.504/)
- **Making Reasoning Matter: Measuring and Improving Faithfulness of Chain-of-Thought Reasoning**<br>
  Training can strengthen the connection between intermediate conclusions and the answers that follow. [Debjit Paul et al. · Findings of EMNLP 2024](https://aclanthology.org/2024.findings-emnlp.882/)

## Evaluating faithfulness and monitorability

- **Faithfulness Metrics Don't Measure Faithfulness: A Meta-Evaluation with Ground Truth**<br>
  BonaFide finds that common faithfulness measures struggle to evaluate both individual steps and complete traces. [Yoav Gur-Arieh et al. · NeurIPS 2026](https://arxiv.org/abs/2605.25052) · [Benchmark](https://huggingface.co/collections/yoavgurarieh/bonafide)
- **Monitoring Monitorability**<br>
  Observers can often detect behavior from a reasoning trace that they would miss from actions alone. [Melody Y. Guan et al. · ICML 2026](https://proceedings.mlr.press/v306/guan26h.html)

[Survey home](../README.md) · [Full catalog for this topic](../catalog/faithfulness.md)
