# Model internals

[Survey home](../README.md) · [All 58 papers](../catalog/README.md)

![Model internals reading flowchart. The three paths cover latent reasoning, learned representations, and circuits and interventions. Each path lists its representative papers.](../figures/model-internals.svg)

[Latent reasoning](#latent-reasoning) · [Learned representations](#learned-representations) · [Circuits and interventions](#circuits-and-interventions)

## Latent reasoning

These papers ask when an answer takes shape inside a model and whether the written explanation reflects that process.

<a id="internal-reasoning-01"></a>

### [Do Large Language Models Perform Latent Multi-Hop Reasoning without Exploiting Shortcuts?](https://aclanthology.org/2025.findings-acl.205/)

**Findings of ACL 2025** · Yang et al.

Composing two known facts proves much easier for some kinds of intermediate information than for others.

<img src="../figures/papers/internal-reasoning-01.png" width="798" alt="An Olympics question illustrates a two-hop factual answer and two shortcuts involving the actor and the host country.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://aclanthology.org/2025.findings-acl.205.pdf#page=1 -->

---

<a id="internal-reasoning-02"></a>

### [Arithmetic Without Algorithms: Language Models Solve Math with a Bag of Heuristics](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8c5f30296296d2ae402ebbd09aaa9c12-Abstract-Conference.html)

**ICLR 2025** · Nikankin et al.

Several language models answer basic arithmetic questions by combining simple numerical patterns.

<img src="../figures/papers/internal-reasoning-02.png" width="798" alt="An arithmetic example shows several groups of neurons voting for numerical answers according to different patterns in the operands.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/8c5f30296296d2ae402ebbd09aaa9c12-Paper-Conference.pdf#page=2 -->

---

<a id="internal-reasoning-03"></a>

### [Reasoning Theater: Disentangling Model Beliefs from Chain-of-Thought](https://proceedings.mlr.press/v306/boppana26a.html)

**ICML 2026** · Boppana et al.

On easy recall questions, the eventual answer often becomes readable before the written explanation reveals it.

<img src="../figures/papers/internal-reasoning-03.png" width="798" alt="A partial reasoning trace branches into three ways of anticipating the final answer, using activations, forced answering, or the text so far.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v306/main/assets/boppana26a/boppana26a.pdf#page=2 -->

---

<a id="internal-reasoning-04"></a>

### [LLMs Faithfully and Iteratively Compute Answers During CoT: A Systematic Analysis With Multi-step Arithmetics](https://aclanthology.org/2026.findings-eacl.59/)

**Findings of EACL 2026** · Kudo et al.

On controlled arithmetic tasks, intermediate answers emerge as the model writes its reasoning.

<img src="../figures/papers/internal-reasoning-04.png" width="798" alt="Two timelines contrast reaching an arithmetic answer before reasoning begins with deriving intermediate values during the written calculation.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://aclanthology.org/2026.findings-eacl.59.pdf#page=2 -->

---

<a id="internal-reasoning-05"></a>

### [Internal Planning in Language Models: Characterizing Horizon and Branch Awareness](https://proceedings.iclr.cc/paper_files/paper/2026/hash/da004051ce3fb70898f12395fc0c1fc3-Abstract-Conference.html)

**ICLR 2026** · Ustaomeroglu et al.

Models can retain evidence of valid continuations they ultimately leave unexplored.

<img src="../figures/papers/internal-reasoning-05.png" width="798" alt="A diagram shows how compressed hidden states at different transformer blocks are compared to study information about later choices.">

<sub>Figure 1 · PDF p. 5.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/file/da004051ce3fb70898f12395fc0c1fc3-Paper-Conference.pdf#page=5 -->

---

<a id="internal-reasoning-06"></a>

### [Training Large Language Models to Reason in a Continuous Latent Space](https://arxiv.org/abs/2412.06769v4)

**COLM 2025** · Hao et al.

Continuous hidden states can preserve several candidate paths on logical search tasks.

<img src="../figures/papers/internal-reasoning-06.png" width="798" alt="Side-by-side diagrams show written reasoning steps in a chain of thought and hidden states fed back into the model in Coconut.">

<sub>Figure 1 · arXiv 2412.06769v4 · PDF p. 2.</sub>
<!-- Figure source: https://arxiv.org/pdf/2412.06769v4#page=2 -->

---

## Learned representations

This chapter covers how concepts appear in model activations, how researchers describe them, and how well the descriptions hold up.

<a id="representations-01"></a>

### [The Linear Representation Hypothesis and the Geometry of Large Language Models](https://proceedings.mlr.press/v235/park24c.html)

**ICML 2024** · Park et al.

The paper connects the geometry of concepts with the ability to read and influence them.

<img src="../figures/papers/representations-01.png" width="798" alt="Two spheres depict how the geometry of concept directions changes under the proposed causal inner product.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v235/main/assets/park24c/park24c.pdf#page=2 -->

---

<a id="representations-02"></a>

### [Not All Language Model Features Are One-Dimensionally Linear](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d3221cdb27e49d9c1cd35ad254feccfe-Abstract-Conference.html)

**ICLR 2025** · Engels et al.

Weekdays and months form circles that some models use to answer calendar questions.

<img src="../figures/papers/representations-02.png" width="798" alt="Three colored scatterplots show cyclic representations of weekdays, months, and years in GPT-2 activations.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/d3221cdb27e49d9c1cd35ad254feccfe-Paper-Conference.pdf#page=2 -->

---

<a id="representations-03"></a>

### [Sparse Autoencoders Find Highly Interpretable Features in Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html)

**ICLR 2024** · Huben et al.

Sparse features reveal recurring contexts that are difficult to recognize in individual neurons.

<img src="../figures/papers/representations-03.png" width="798" alt="A diagram follows language-model activations through a sparse autoencoder to a dictionary illustrated with sample feature meanings.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/file/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Paper-Conference.pdf#page=2 -->

---

<a id="representations-04"></a>

### [Revising and Falsifying Sparse Autoencoder Feature Explanations](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5b6ce2529a79862a2d8ac57ac0e01d90-Abstract-Conference.html)

**NeurIPS 2025** · Ma et al.

Seemingly coherent feature descriptions often include examples in which the feature stays silent.

<img src="../figures/papers/representations-04.png" width="798" alt="Three panels illustrate structured feature descriptions, revision of candidate explanations, and retrieval of similar test sentences.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2025/file/5b6ce2529a79862a2d8ac57ac0e01d90-Paper-Conference.pdf#page=2 -->

---

<a id="representations-05"></a>

### [SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability](https://proceedings.mlr.press/v267/karvonen25a.html)

**ICML 2025** · Karvonen et al.

The benchmark compares how well different feature dictionaries separate concepts and support downstream tasks.

<img src="../figures/papers/representations-05.png" width="798" alt="The SAEBench overview groups its evaluations into concept detection, interpretability, reconstruction, and feature disentanglement.">

<sub>Figure 1 · PDF p. 3.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/karvonen25a/karvonen25a.pdf#page=3 -->

---

<a id="representations-06"></a>

### [Are Sparse Autoencoders Useful? A Case Study in Sparse Probing](https://proceedings.mlr.press/v267/kantamneni25a.html)

**ICML 2025** · Kantamneni et al.

Sparse features offer inconsistent gains when labeled examples are scarce, imbalanced or noisy.

<img src="../figures/papers/representations-06.png" width="798" alt="Paired bars compare logistic regression and sparse-feature probes under standard conditions and several data challenges.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/kantamneni25a/kantamneni25a.pdf#page=1 -->

---

## Circuits and interventions

These papers examine which internal components shape a prediction, how precisely behavior can be changed, and what model audits detect.

<a id="circuits-01"></a>

### [Towards Best Practices of Activation Patching in Language Models: Metrics and Methods](https://proceedings.iclr.cc/paper_files/paper/2024/hash/06a52a54c8ee03cd86771136bc91eb1f-Abstract-Conference.html)

**ICLR 2024** · Zhang and Nanda

The components identified as important can change with the choice of evaluation.

<img src="../figures/papers/circuits-01.png" width="798" alt="A clean state is transferred between two model runs, followed by a heatmap of the effects of patching individual attention heads.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/file/06a52a54c8ee03cd86771136bc91eb1f-Paper-Conference.pdf#page=2 -->

---

<a id="circuits-02"></a>

### [Finding Transformer Circuits With Edge Pruning](https://proceedings.neurips.cc/paper_files/paper/2024/hash/20fdaf67581e6d7157376d1ed584040a-Abstract-Conference.html)

**NeurIPS 2024** · Bhaskar et al.

Small sets of connections can reproduce specific behaviors of a much larger model.

<img src="../figures/papers/circuits-02.png" width="798" alt="Three transformer diagrams show how masking connections yields a sparse circuit that preserves selected predictions.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2024/file/20fdaf67581e6d7157376d1ed584040a-Paper-Conference.pdf#page=2 -->

---

<a id="circuits-03"></a>

### [Scaling Sparse Feature Circuits For Studying In-Context Learning](https://proceedings.mlr.press/v267/kharlapenko25a.html)

**ICML 2025** · Kharlapenko et al.

Some features recognize a task from examples, while others help carry it out.

<img src="../figures/papers/circuits-03.png" width="798" alt="An antonym example links features detecting earlier demonstrations to features that execute the task and predict the final word.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/kharlapenko25a/kharlapenko25a.pdf#page=2 -->

---

<a id="circuits-04"></a>

### [Steering Llama 2 via Contrastive Activation Addition](https://aclanthology.org/2024.acl-long.828/)

**ACL 2024** · Rimsky et al.

The study tracks how consistently targeted conversational behaviors can be changed in Llama 2.

<img src="../figures/papers/circuits-04.png" width="346" alt="Two diagrams illustrate estimating a steering direction from contrasting responses and applying it while Llama 2 generates an answer.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://aclanthology.org/2024.acl-long.828.pdf#page=1 -->

---

<a id="circuits-05"></a>

### [Analysing the Generalisation and Reliability of Steering Vectors](https://proceedings.neurips.cc/paper_files/paper/2024/hash/fb3ad59a84799bfb8d700e56d19c231b-Abstract.html)

**NeurIPS 2024** · Tan et al.

The same steering direction can produce markedly different effects across prompts.

<img src="../figures/papers/circuits-05.png" width="798" alt="Distributions across prompts show how steering strength and the share of examples steered in reverse vary by behavioral dataset.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2024/file/fb3ad59a84799bfb8d700e56d19c231b-Paper-Conference.pdf#page=2 -->

---

<a id="circuits-06"></a>

### [AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models](https://proceedings.iclr.cc/paper_files/paper/2025/hash/29c8c615b3187ee995029284702d3f43-Abstract-Conference.html)

**ICLR 2025** · Fang et al.

The paper examines how factual updates can coexist with knowledge a model should retain.

<img src="../figures/papers/circuits-06.png" width="531" alt="A comparison of standard factual edits and AlphaEdit shows their effects on representations and example outputs of the edited model.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/29c8c615b3187ee995029284702d3f43-Paper-Conference.pdf#page=2 -->

---

<a id="circuits-07"></a>

### [Detecting Strategic Deception with Linear Probes](https://proceedings.mlr.press/v267/goldowsky-dill25a.html)

**ICML 2025** · Goldowsky-Dill et al.

Signals learned from simple role-play can reveal deceptive behavior in selected decision scenarios.

<img src="../figures/papers/circuits-07.png" width="798" alt="A diagram follows contrasting training responses through an activation probe to honesty and deception judgments on evaluation responses.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/goldowsky-dill25a/goldowsky-dill25a.pdf#page=2 -->

[Back to the survey](../README.md) · [Browse all paper titles](../catalog/README.md)
