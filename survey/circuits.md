# Causal interventions, circuits, and model auditing

To trace a prediction, researchers can replace an activation recorded on one prompt with the activation from another and measure the change in output. Circuit discovery extends this experiment to connections between components. Steering and weight editing test how precisely an intervention can induce a chosen change in behavior. Auditing turns the question around and tests whether activations reveal behavior an evaluator wants to detect.

## Localizing and testing circuits

### Towards Best Practices of Activation Patching in Language Models: Metrics and Methods

Activation patching starts with runs on a clean prompt and a corrupted one. The experiment restores a selected state from the clean run and measures how much of the original prediction returns. By varying both the corruption and the score used to measure recovery, the authors obtain different maps of influential components for the same behavior. [Zhang and Nanda · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/06a52a54c8ee03cd86771136bc91eb1f-Abstract-Conference.html)

### Finding Transformer Circuits With Edge Pruning

The method learns a mask over connections between transformer components, trading off the number of kept edges against agreement with the full model. It recovers the known circuits in two models compiled from programs and identifies small subnetworks in GPT-2. In a CodeLlama-13B case study, the recovered circuits for instructions and in-context examples overlap substantially. [Bhaskar et al. · NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/20fdaf67581e6d7157376d1ed584040a-Abstract-Conference.html)

### Scaling Sparse Feature Circuits For Studying In-Context Learning

The authors use a sparse autoencoder on Gemma 1 2B to identify features related to the task illustrated by a few examples. Adding selected feature vectors can induce the same task without demonstrations. Tracing connections across token positions links features that detect an earlier example to features that execute the task at the answer position. [Kharlapenko et al. · ICML 2025](https://proceedings.mlr.press/v267/kharlapenko25a.html)

## Changing behavior with activation or weight edits

### Steering Llama 2 via Contrastive Activation Addition

The authors compare the activations produced by paired responses that exhibit opposite behaviors, then average the differences to extract a steering direction. Adding a scaled version of this direction during generation alters behavior on multiple-choice and open-ended tasks. Varying its sign and strength tests the degree of control available without retraining the model. [Rimsky et al. · ACL 2024](https://aclanthology.org/2024.acl-long.828/)

### Analysing the Generalisation and Reliability of Steering Vectors

The study breaks down steering effects by input and tests whether the same direction works after changes in the prompt. Prompts targeting the same concept vary substantially in how strongly they respond, and incidental cues can account for some apparent successes. Reporting only a mean effect obscures which kinds of inputs the intervention can control. [Tan et al. · NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/fb3ad59a84799bfb8d700e56d19c231b-Abstract.html)

### AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models

A targeted factual update can interfere with earlier edits when the same parameters support many associations. AlphaEdit projects the proposed weight update into a null space defined by representations of facts selected for preservation. Across sequential edits in GPT-J, GPT-2 XL and Llama 3, the projection improves the balance between writing the requested facts and retaining existing knowledge. [Fang et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/29c8c615b3187ee995029284702d3f43-Abstract-Conference.html)

## Auditing behavior across contexts

### Detecting Strategic Deception with Linear Probes

The authors train activation probes on contrasting honesty instructions or simple role-play responses, then test transfer to Llama 3.3 70B scenarios such as concealing an action or deliberately underperforming on an evaluation. They calibrate a detection threshold on unrelated chat data and measure how many deceptive responses it catches. The reported detection rates apply to these scenarios, where the full conversation often also reveals the deception to a reader. [Goldowsky-Dill et al. · ICML 2025](https://proceedings.mlr.press/v267/goldowsky-dill25a.html)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/circuits.md)
