# Uncertainty, calibration, and abstention

These papers ask how reliably language models recognize uncertainty, communicate confidence, and withhold answers.

## Signals of uncertainty

- **Detecting hallucinations in large language models using semantic entropy**<br>
  Disagreement in meaning across repeated answers can reveal a particular kind of factual error. [Farquhar et al. · Nature 2024](https://www.nature.com/articles/s41586-024-07421-0) · [Project](https://oatml.cs.ox.ac.uk/blog/2024/06/19/detecting_hallucinations_2024.html)
- **Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs**<br>
  Models often overstate the likelihood that their own answers are correct. [Xiong et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6733cf15e10e2cd1d59af033c3bb8507-Abstract-Conference.html)

## Communicating confidence

- **Linguistic Calibration of Long-Form Generations**<br>
  Long-form explanations can help readers put more accurate probabilities on related claims. [Band et al. · ICML 2024](https://proceedings.mlr.press/v235/band24a.html)
- **Beyond Binary Rewards: Training LMs to Reason About Their Uncertainty**<br>
  Reasoning models can learn to express confidence more accurately while preserving answer quality. [Damani et al. · ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/615675cc6e94ddb1a783904fb178b5f6-Abstract-Conference.html)

## Answer sets and abstention

- **Conformal Language Modeling**<br>
  Studies when a set of generated responses is likely to include an acceptable answer. [Quach et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/31421b112e5f7faf4fc577b74e45dab2-Abstract-Conference.html)
- **AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions**<br>
  Reasoning models struggle to withhold answers to questions with missing information or false premises. [Kirichenko et al. · NeurIPS 2025, Datasets and Benchmarks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fb122bfc3f0127a94ded048b5b03496f-Abstract-Datasets_and_Benchmarks_Track.html)

[Survey home](../README.md) · [Full chapter catalog](../catalog/uncertainty.md)
