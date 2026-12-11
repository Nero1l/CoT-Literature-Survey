# Uncertainty, calibration, and abstention

A confidence of 80% is calibrated if answers given that confidence are correct about four times in five. Error detection asks how well a score ranks errors above correct answers. A model can rank responses well while exaggerating every probability. The methods below measure disagreement, train models to communicate probabilities, or evaluate what the system does when evidence is weak.

## Estimating uncertainty from answers

### Detecting hallucinations in large language models using semantic entropy

Farquhar and colleagues sample several answers to a question and use bidirectional entailment to group answers that mean the same thing. Entropy over these groups gives little weight to changes in wording and rises when samples express competing claims. It detects a particular failure mode, *confabulation*, in which the model supplies unstable answers. A confidently repeated factual error can yield low semantic entropy. [Farquhar et al. · Nature 2024](https://www.nature.com/articles/s41586-024-07421-0)

### Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs

Xiong and colleagues vary how a black-box model is prompted for confidence, how its responses are sampled, and how their agreement is aggregated. They score both calibration and the ability to identify individual failures. Across five models, numerical self-reports tended toward overconfidence. Aggregating repeated answers helped on some tasks, while specialized knowledge questions remained difficult. [Xiong et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6733cf15e10e2cd1d59af033c3bb8507-Abstract-Conference.html)

## Training models to communicate confidence

### Linguistic Calibration of Long-Form Generations

Band and colleagues ask whether a reader can assign accurate probabilities to *follow-up* questions after reading a passage. They first fine-tune a model on text containing uncertainty statements, then reward passages by how well a simulated reader answers those questions. Human and automated evaluations found better calibration than factuality-tuned baselines at comparable accuracy, including on held-out biography generation. [Band et al. · ICML 2024](https://proceedings.mlr.press/v235/band24a.html)

### Beyond Binary Rewards: Training LMs to Reason About Their Uncertainty

Damani and colleagues train a reasoning model to emit an answer and a numerical confidence. Their RLCR reward combines credit for correctness with a penalty for the squared error between confidence and the correctness indicator. This gives the model a reason to report 60% when it is right roughly six times in ten. In their in-domain and transfer evaluations, RLCR improved calibration while preserving accuracy. [Damani et al. · ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/615675cc6e94ddb1a783904fb178b5f6-Abstract-Conference.html)

## Deciding what to return

### Conformal Language Modeling

Quach and colleagues use labeled calibration examples to tune rules for when to stop sampling and which weak candidates to remove. The resulting set has a statistical guarantee on the risk that *every* candidate is unacceptable, under the paper's assumptions about calibration and test prompts. The guarantee applies to the set as a whole. Choosing one item from it is a separate decision. [Quach et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/31421b112e5f7faf4fc577b74e45dab2-Abstract-Conference.html)

### AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions

Kirichenko and colleagues bring together 20 datasets where a definitive answer may be unwarranted for different reasons, including missing details, a false premise, or outdated information. They test whether 20 LLMs withhold an answer when appropriate. Reasoning fine-tuning degraded abstention on average in their comparisons, including on math and science questions. The benchmark makes a model's willingness to guess measurable separately from its ability to solve answerable items. [Kirichenko et al. · NeurIPS 2025, Datasets and Benchmarks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fb122bfc3f0127a94ded048b5b03496f-Abstract-Datasets_and_Benchmarks_Track.html)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/uncertainty.md)
