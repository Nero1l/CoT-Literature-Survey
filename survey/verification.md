# Verification, self-correction, and answer selection

A model can generate a correct solution somewhere among many attempts and still return an incorrect one. These studies examine how to score an intermediate step, revise a particular answer, or select among competing answers. Each requires a different reference point for measuring success.

## Learning and evaluating step-level verifiers

### Let's Verify Step by Step

Lightman and colleagues collect 800,000 human labels on intermediate steps in generated math solutions. They compare reward models trained on these judgments with models trained on final outcomes, then use the learned scores to rank sampled solutions. On a held-out subset of MATH, step supervision improved selection. The outcome measured is whether the chosen solution reaches a correct answer. [Lightman et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html)

### Math-Shepherd: Verify and Reinforce LLMs Step-by-step without Human Annotations

Wang and colleagues estimate the value of a partial solution by sampling continuations and checking their final answers against a known result. These automatic labels train a step scorer that can rank full solutions or provide intermediate rewards during reinforcement learning. Both uses improved math accuracy in the reported experiments. A prefix's score depends in part on the model that completes it. [Wang et al. · ACL 2024](https://aclanthology.org/2024.acl-long.510/)

### ProcessBench: Identifying Process Errors in Mathematical Reasoning

Zheng and colleagues ask expert annotators to identify the earliest erroneous step in each of 3,400 worked solutions, or mark the solution correct throughout. This supplies a direct target for testing error localization, including on competition and Olympiad problems. Several existing process reward models transferred poorly to harder problems, where prompting a general language model to critique each step often worked better. [Zheng et al. · ACL 2025](https://aclanthology.org/2025.acl-long.50/)

## Learning to revise an answer

### Training Language Models to Self-Correct via Reinforcement Learning

Kumar and colleagues train a model on two-turn trajectories in which it makes an initial attempt and then revises it. SCoRe first regularizes training to preserve an opportunity for correction, then gives extra reward when a revision fixes an error. Training on the model's own mistakes improved second-attempt performance on MATH and HumanEval, where final answers or code can be checked automatically. [Kumar et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/871ac99fdc5282d0301934d23945ebaa-Abstract-Conference.html)

## Selecting among multiple attempts

### ROC-n-reroll: How verifier imperfection affects test-time scaling

Dorner and colleagues compare taking the highest-scored sample with drawing answers until one passes a verifier threshold. For a fixed question, they derive how accuracy depends on the verifier's receiver operating characteristic, which relates accepted correct solutions to accepted incorrect ones as the threshold varies. Experiments on GSM8K and MATH500 illustrate why verifier performance at a small sampling budget can be a poor guide to behavior at larger budgets. [Dorner et al. · ICLR 2026](https://iclr.cc/virtual/2026/poster/10011656)

### Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?

Choi and colleagues isolate the contribution of debate by collecting several initial answers and testing what changes when agents read one another's arguments before voting. Across seven benchmarks, a majority vote without discussion captured most of the reported gains. Their stochastic model explains how agents can revise their beliefs over several rounds while average expected correctness stays fixed under the model's update assumptions. [Choi et al. · NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/verification.md)
