# Prompting and task decomposition

These papers ask which tasks benefit from written reasoning and how dividing a question into parts changes the answer.

## When step-by-step prompts help

- **To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning**<br>
  Across benchmarks, step-by-step answers show their clearest advantage on problems involving symbolic operations. [Zayne Sprague et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ead542f13a38179d1b55b88610f959a1-Abstract-Conference.html)
- **Mind Your Step (by Step): Chain-of-Thought can Reduce Performance on Tasks where Thinking Makes Humans Worse**<br>
  Verbal reasoning can hurt performance on artificial grammar learning, face recognition, and classification with exceptions. [Ryan Liu et al. · ICML 2025](https://proceedings.mlr.press/v267/liu25t.html)

## Sequential problems and task complexity

- **Chain of Thought Empowers Transformers to Solve Inherently Serial Problems**<br>
  Tasks such as permutation composition illustrate when carrying a result into the next step matters. [Zhiyuan Li et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/3309b4112c9f04a993f2bbdd0274bba1-Abstract-Conference.html)
- **How does Chain of Thought decompose complex tasks?**<br>
  Dividing a choice into simpler decisions helps only up to a task-dependent depth. [Amrut Nadgir et al. · ICML 2026](https://proceedings.mlr.press/v306/nadgir26a.html)

## Structured reasoning and decision support

- **SELF-DISCOVER: Large Language Models Self-Compose Reasoning Structures**<br>
  Reasoning structures tailored to a task can transfer across problems and model families. [Pei Zhou et al. · NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e41efb03e20ca3c231940a3c6917ef6f-Abstract.html)
- **DeLLMa: Decision Making Under Uncertainty with Large Language Models**<br>
  The paper studies decisions under uncertainty in historical agricultural and investment scenarios. [Ollie Liu et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/6cd3ac24cdb789beeaa9f7145670fcae-Paper-Conference.pdf)
- **Decomposed Prompting Does Not Fix Knowledge Gaps, But Helps Models Say “I Don’t Know”**<br>
  On closed-book questions, disagreements across prompts can flag answers a model should withhold. [Dhruv Madhwal et al. · Findings of ACL 2026](https://aclanthology.org/2026.findings-acl.1829/)

[Survey home](../README.md) · [Full catalog for this topic](../catalog/prompting.md)
