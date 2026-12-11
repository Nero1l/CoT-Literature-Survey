# Verification, self-correction, and answer selection

These papers study how language models check reasoning steps, correct previous attempts, and choose between competing answers.

## Step-level verification

- **Let's Verify Step by Step**<br>
  Human judgments of intermediate steps improved the selection of mathematical solutions. [Lightman et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html)
- **Math-Shepherd: Verify and Reinforce LLMs Step-by-step without Human Annotations**<br>
  Studies whether feedback on individual math steps can be learned without human annotations. [Wang et al. · ACL 2024](https://aclanthology.org/2024.acl-long.510/)
- **ProcessBench: Identifying Process Errors in Mathematical Reasoning**<br>
  Tests whether models recognize the earliest error in a worked math solution. [Zheng et al. · ACL 2025](https://aclanthology.org/2025.acl-long.50/) · [Code and data](https://github.com/QwenLM/ProcessBench)

## Self-correction

- **Training Language Models to Self-Correct via Reinforcement Learning**<br>
  Investigates whether models can learn to repair their own math and coding errors. [Kumar et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/871ac99fdc5282d0301934d23945ebaa-Abstract-Conference.html)

## Answer selection and debate

- **ROC-n-reroll: How verifier imperfection affects test-time scaling**<br>
  Examines how verifier mistakes limit the benefits of generating more candidate solutions. [Dorner et al. · ICLR 2026](https://iclr.cc/virtual/2026/poster/10011656)
- **Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?**<br>
  Voting accounted for most of the gains attributed to debate on the benchmarks studied. [Choi et al. · NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html)

[Survey home](../README.md) · [Full chapter catalog](../catalog/verification.md)
