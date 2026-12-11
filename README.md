# Chain-of-Thought Reasoning in Large Language Models

An illustrated literature survey of **58 representative papers** on chain-of-thought (CoT) reasoning, decision reliability, and model internals. Follow a question in one of the three flowcharts to its reading list, or browse the papers by title. [Index of all 58 papers](catalog/README.md)

## [Reasoning strategies](survey/reasoning-strategies.md)

When do step-by-step answers help, how much time should a model spend on a problem, and how can it choose among candidate solutions?

[![Reasoning strategies reading flowchart. The three paths cover prompting and decomposition, adaptive inference, and verification and selection. Each path lists its representative papers.](figures/reasoning-strategies.svg)](survey/reasoning-strategies.md)

[Prompting and decomposition](survey/reasoning-strategies.md#prompting-and-decomposition) · [Adaptive inference](survey/reasoning-strategies.md#adaptive-inference) · [Verification and selection](survey/reasoning-strategies.md#verification-and-selection)

## [Decision reliability](survey/decision-reliability.md)

Can a reader trust the explanation, tell when the model should abstain, or use its answer to make a better decision?

[![Decision reliability reading flowchart. The three paths cover trace faithfulness, uncertainty and abstention, and judges and human decisions. Each path lists its representative papers.](figures/decision-reliability.svg)](survey/decision-reliability.md)

[Trace faithfulness](survey/decision-reliability.md#trace-faithfulness) · [Uncertainty and abstention](survey/decision-reliability.md#uncertainty-and-abstention) · [Judges and human decisions](survey/decision-reliability.md#judges-and-human-decisions)

## [Model internals](survey/model-internals.md)

When does an answer take shape inside a model, how are concepts represented, and which components influence the final choice?

[![Model internals reading flowchart. The three paths cover latent reasoning, learned representations, and circuits and interventions. Each path lists its representative papers.](figures/model-internals.svg)](survey/model-internals.md)

[Latent reasoning](survey/model-internals.md#latent-reasoning) · [Learned representations](survey/model-internals.md#learned-representations) · [Circuits and interventions](survey/model-internals.md#circuits-and-interventions)

The three flowcharts are original reading guides. The individual entries identify each figure and its source. The layout draws on the [Compositional Visual Reasoning Survey](https://github.com/pokerme7777/Compositional-Visual-Reasoning-Survey/blob/main/README.md).
