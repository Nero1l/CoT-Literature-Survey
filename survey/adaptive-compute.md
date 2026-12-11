# Adaptive inference and stopping

These papers examine how much effort a model spends on a question and when extra deliberation improves its answer.

## Overthinking and task difficulty

- **Do NOT Think That Much for 2+3=? On the Overthinking of Long Reasoning Models**<br>
  On simple questions, long responses often revisit a solution the model already found. [Xingyu Chen et al. · ICML 2025](https://proceedings.mlr.press/v267/chen25bx.html) · [Code](https://github.com/galaxyChen/overthinking)
- **When More is Less: Understanding Chain-of-Thought Length in LLMs**<br>
  Harder tasks and more capable models can have different optimal reasoning lengths. [Yuyang Wu et al. · ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ce916251b4fe04f54f99c8d304d68877-Abstract-Conference.html)

## Reasoning budgets and modes

- **s1: Simple test-time scaling**<br>
  Additional thinking time can improve performance on competition mathematics. [Niklas Muennighoff et al. · EMNLP 2025](https://aclanthology.org/2025.emnlp-main.1025/) · [Code and data](https://github.com/simplescaling/s1)
- **Thinkless: LLM Learns When to Think**<br>
  Selective deliberation reduces how often models need long responses on mathematics benchmarks. [Gongfan Fang et al. · NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/de2ad3ed44ee4e675b3be42aa0b615d0-Abstract-Conference.html)

## Early stopping

- **Dynamic Early Exit in Reasoning Models**<br>
  Models often reach reliable answers well before finishing their generated traces. [Chenxu Yang et al. · ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8df90a1440ce782d1f5607b7a38f2531-Abstract-Conference.html)
- **Conformal Thinking: Risk Control for Reasoning on a Compute Budget**<br>
  Stopping early balances computation saved against the risk of abandoning a solvable problem. [Xi Wang et al. · ICML 2026](https://proceedings.mlr.press/v306/wang26hd.html)

[Survey home](../README.md) · [Full catalog for this topic](../catalog/adaptive-compute.md)
