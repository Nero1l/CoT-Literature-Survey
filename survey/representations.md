# Representations, sparse features, and probes

This chapter covers how concepts appear in model activations, how researchers describe them, and how well the descriptions hold up.

## Concept geometry

- **The Linear Representation Hypothesis and the Geometry of Large Language Models**<br>
  The paper connects the geometry of concepts with the ability to read and influence them. [Park et al. · ICML 2024](https://proceedings.mlr.press/v235/park24c.html)
- **Not All Language Model Features Are One-Dimensionally Linear**<br>
  Weekdays and months form circles that some models use to answer calendar questions. [Engels et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d3221cdb27e49d9c1cd35ad254feccfe-Abstract-Conference.html)

## Sparse features and their meanings

- **Sparse Autoencoders Find Highly Interpretable Features in Language Models**<br>
  Sparse features reveal recurring contexts that are difficult to recognize in individual neurons. [Huben et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html)
- **Revising and Falsifying Sparse Autoencoder Feature Explanations**<br>
  Seemingly coherent feature descriptions often include examples in which the feature stays silent. [Ma et al. · NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5b6ce2529a79862a2d8ac57ac0e01d90-Abstract-Conference.html)

## How useful are sparse features?

- **SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability**<br>
  The benchmark compares how well different feature dictionaries separate concepts and support downstream tasks. [Karvonen et al. · ICML 2025](https://proceedings.mlr.press/v267/karvonen25a.html) · [Benchmark](https://github.com/adamkarvonen/SAEBench)
- **Are Sparse Autoencoders Useful? A Case Study in Sparse Probing**<br>
  Sparse features offer inconsistent gains when labeled examples are scarce, imbalanced or noisy. [Kantamneni et al. · ICML 2025](https://proceedings.mlr.press/v267/kantamneni25a.html)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/representations.md)
