# Representations, sparse features, and probes

A probe tests whether a chosen label can be predicted from a model’s activations. A sparse autoencoder (SAE) starts without those labels and learns a dictionary whose features can reconstruct the activations. The papers here evaluate different claims about the resulting features, from the geometry of a calendar concept to the accuracy of a classifier trained under distribution shift.

## Measuring concept geometry

### The Linear Representation Hypothesis and the Geometry of Large Language Models

The authors use word pairs that differ in one concept to define what it means for that concept to have a direction in the output embeddings and in the representation of the input context. They derive an inner product that connects reading the concept with a probe to changing its expression by modifying activations. Experiments with Llama 2 show why the choice of geometry matters when comparing such directions. [Park et al. · ICML 2024](https://proceedings.mlr.press/v235/park24c.html)

### Not All Language Model Features Are One-Dimensionally Linear

The authors group related SAE features and search their joint activations for structure. Days of the week and months of the year form circles in GPT-2 and Mistral 7B. Interventions during calendar arithmetic change the predicted day or month in ways consistent with computation on that circle, giving a functional interpretation to the geometry. [Engels et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d3221cdb27e49d9c1cd35ad254feccfe-Abstract-Conference.html)

## Discovering features and testing their descriptions

### Sparse Autoencoders Find Highly Interpretable Features in Language Models

The autoencoder reconstructs a language model’s activations using a larger dictionary in which only a few entries fire at a time. Automated assessments find that the learned directions often have more coherent triggering examples than alternative decompositions. On indirect-object identification, interventions on selected features narrow down which parts of the activation affect the model’s choice of name. [Huben et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html)

### Revising and Falsifying Sparse Autoencoder Feature Explanations

A plausible feature label can fit every positive example while also describing many inputs where the feature stays silent. The authors search for similar negative sentences, use them to challenge a proposed description, and iteratively split or revise the explanation. These close counterexamples expose overly broad labels that comparisons with unrelated text can miss. [Ma et al. · NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5b6ce2529a79862a2d8ac57ac0e01d90-Abstract-Conference.html)

## Comparing dictionaries on downstream tasks

### SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability

SAEBench evaluates more than 200 autoencoders using eight metrics, including feature disentanglement and selective unlearning. Its comparisons reveal a practical trade-off in model selection. Matryoshka autoencoders score slightly worse on conventional proxies for reconstruction and sparsity, yet separate concepts more successfully on the benchmark’s disentanglement measures. [Karvonen et al. · ICML 2025](https://proceedings.mlr.press/v267/karvonen25a.html)

### Are Sparse Autoencoders Useful? A Case Study in Sparse Probing

The authors train classifiers on SAE features and compare them with classifiers that can use the original activations. They vary the amount of labeled data, class balance, label noise and the shift between training and test distributions. Adding SAE-based probes to an ensemble occasionally helps on individual datasets, but yields no consistent gain over ensembles of baseline probes across these settings. [Kantamneni et al. · ICML 2025](https://proceedings.mlr.press/v267/kantamneni25a.html)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/representations.md)
