# Causal interventions, circuits, and model auditing

These papers examine which internal components shape a prediction, how precisely behavior can be changed, and what model audits detect.

## Circuits behind predictions

- **Towards Best Practices of Activation Patching in Language Models: Metrics and Methods**<br>
  The components identified as important can change with the choice of evaluation. [Zhang and Nanda · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/06a52a54c8ee03cd86771136bc91eb1f-Abstract-Conference.html)
- **Finding Transformer Circuits With Edge Pruning**<br>
  Small sets of connections can reproduce specific behaviors of a much larger model. [Bhaskar et al. · NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/20fdaf67581e6d7157376d1ed584040a-Abstract-Conference.html)
- **Scaling Sparse Feature Circuits For Studying In-Context Learning**<br>
  Some features recognize a task from examples, while others help carry it out. [Kharlapenko et al. · ICML 2025](https://proceedings.mlr.press/v267/kharlapenko25a.html)

## Steering behavior and editing facts

- **Steering Llama 2 via Contrastive Activation Addition**<br>
  The study tracks how consistently targeted conversational behaviors can be changed in Llama 2. [Rimsky et al. · ACL 2024](https://aclanthology.org/2024.acl-long.828/)
- **Analysing the Generalisation and Reliability of Steering Vectors**<br>
  The same steering direction can produce markedly different effects across prompts. [Tan et al. · NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/fb3ad59a84799bfb8d700e56d19c231b-Abstract.html)
- **AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models**<br>
  The paper examines how factual updates can coexist with knowledge a model should retain. [Fang et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/29c8c615b3187ee995029284702d3f43-Abstract-Conference.html)

## Detecting deceptive behavior

- **Detecting Strategic Deception with Linear Probes**<br>
  Signals learned from simple role-play can reveal deceptive behavior in selected decision scenarios. [Goldowsky-Dill et al. · ICML 2025](https://proceedings.mlr.press/v267/goldowsky-dill25a.html)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/circuits.md)
