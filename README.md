# Chain-of-Thought Reasoning in Large Language Models

An illustrated literature survey of chain-of-thought (CoT) reasoning, decision reliability, and interpretability. The collection spans **nine topics** and **964 works from 2024–2026**, with **58 representative papers** highlighted in the reading lists.

[Foundational papers](#foundational-papers) · [Reasoning strategies](#reasoning-strategies) · [Decision reliability](#decision-reliability) · [Model internals](#model-internals) · [Full catalog](catalog/README.md)

![Three branches of CoT research, with three topics in each group.](figures/literature-map.svg)

## Foundational papers

- **Chain-of-Thought Prompting Elicits Reasoning in Large Language Models**<br>
  An early account of when showing intermediate steps improves language-model reasoning. [Wei et al. · NeurIPS 2022](https://proceedings.neurips.cc/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract-Conference.html)
- **Self-Consistency Improves Chain of Thought Reasoning in Language Models**<br>
  Studies the agreement among different reasoning paths that lead to the same answer. [Wang et al. · ICLR 2023](https://arxiv.org/abs/2203.11171)
- **Least-to-Most Prompting Enables Complex Reasoning in Large Language Models**<br>
  Examines whether simpler subproblems help models solve unfamiliar, more complex questions. [Zhou et al. · ICLR 2023](https://arxiv.org/abs/2205.10625)

## Reasoning strategies

Work on generating, extending, and selecting reasoning traces.

### Prompting and task decomposition

- **To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning**<br>
  Across benchmarks, step-by-step answers show their clearest advantage on problems involving symbolic operations. [Zayne Sprague et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ead542f13a38179d1b55b88610f959a1-Abstract-Conference.html)
- **SELF-DISCOVER: Large Language Models Self-Compose Reasoning Structures**<br>
  Reasoning structures tailored to a task can transfer across problems and model families. [Pei Zhou et al. · NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e41efb03e20ca3c231940a3c6917ef6f-Abstract.html)

[Featured reading list · 7 papers](survey/prompting.md) · [Topic catalog · 66 works](catalog/prompting.md)

### Adaptive inference and stopping

- **s1: Simple test-time scaling**<br>
  Additional thinking time can improve performance on competition mathematics. [Niklas Muennighoff et al. · EMNLP 2025](https://aclanthology.org/2025.emnlp-main.1025/) · [Code and data](https://github.com/simplescaling/s1)
- **Thinkless: LLM Learns When to Think**<br>
  Selective deliberation reduces how often models need long responses on mathematics benchmarks. [Gongfan Fang et al. · NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/de2ad3ed44ee4e675b3be42aa0b615d0-Abstract-Conference.html)

[Featured reading list · 6 papers](survey/adaptive-compute.md) · [Topic catalog · 70 works](catalog/adaptive-compute.md)

### Verification, self-correction, and answer selection

- **Let's Verify Step by Step**<br>
  Human judgments of intermediate steps improved the selection of mathematical solutions. [Lightman et al. · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html)
- **ProcessBench: Identifying Process Errors in Mathematical Reasoning**<br>
  Tests whether models recognize the earliest error in a worked math solution. [Zheng et al. · ACL 2025](https://aclanthology.org/2025.acl-long.50/) · [Code and data](https://github.com/QwenLM/ProcessBench)

[Featured reading list · 6 papers](survey/verification.md) · [Topic catalog · 106 works](catalog/verification.md)

## Decision reliability

Studies of what reasoning traces reveal, how reliable answers are, and how people or models judge them.

### Faithfulness of reasoning traces

- **Thought Branches: Interpreting LLM Reasoning Requires Resampling**<br>
  Some planning statements strongly influence how the rest of a reasoning trace unfolds. [Uzay Macar et al. · ICLR 2026](https://arxiv.org/abs/2510.27484)
- **Walk the Talk? Measuring the Faithfulness of Large Language Model Explanations**<br>
  Models can omit influential social cues and misstate the importance of medical evidence. [Katie Matton et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b5ec50eb177908f21f78ed0d76ed525c-Abstract-Conference.html) · [Code](https://github.com/kmatton/walk-the-talk)

[Featured reading list · 7 papers](survey/faithfulness.md) · [Topic catalog · 101 works](catalog/faithfulness.md)

### Uncertainty, calibration, and abstention

- **Detecting hallucinations in large language models using semantic entropy**<br>
  Disagreement in meaning across repeated answers can reveal a particular kind of factual error. [Farquhar et al. · Nature 2024](https://www.nature.com/articles/s41586-024-07421-0) · [Project](https://oatml.cs.ox.ac.uk/blog/2024/06/19/detecting_hallucinations_2024.html)
- **AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions**<br>
  Reasoning models struggle to withhold answers to questions with missing information or false premises. [Kirichenko et al. · NeurIPS 2025, Datasets and Benchmarks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fb122bfc3f0127a94ded048b5b03496f-Abstract-Datasets_and_Benchmarks_Track.html)

[Featured reading list · 6 papers](survey/uncertainty.md) · [Topic catalog · 127 works](catalog/uncertainty.md)

### Model judges and decisions in practice

- **JudgeBench: A Benchmark for Evaluating LLM-Based Judges**<br>
  Tests whether model judges can distinguish correct responses from plausible errors on difficult questions. [Tan et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/9e720fce64f91114c49cfd640d821da3-Abstract-Conference.html) · [Code and data](https://github.com/ScalerLab/JudgeBench)
- **Large Language Model Influence on Diagnostic Reasoning: A Randomized Clinical Trial**<br>
  Access to GPT-4 yielded no clear improvement in physicians’ diagnostic reasoning on written cases. [Goh et al. · JAMA Network Open 2024](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2825395)

[Featured reading list · 7 papers](survey/judges-and-decisions.md) · [Topic catalog · 142 works](catalog/judges-and-decisions.md)

## Model internals

Work on the information models represent while reasoning and how it relates to the answers they give.

### Internal reasoning and latent computation

- **Reasoning Theater: Disentangling Model Beliefs from Chain-of-Thought**<br>
  On easy recall questions, the eventual answer often becomes readable before the written explanation reveals it. [Boppana et al. · ICML 2026](https://proceedings.mlr.press/v306/boppana26a.html)
- **Training Large Language Models to Reason in a Continuous Latent Space**<br>
  Continuous hidden states can preserve several candidate paths on logical search tasks. [Hao et al. · COLM 2025](https://arxiv.org/abs/2412.06769) · [Code](https://github.com/facebookresearch/coconut)

[Featured reading list · 6 papers](survey/internal-reasoning.md) · [Topic catalog · 104 works](catalog/internal-reasoning.md)

### Representations, sparse features, and probes

- **Not All Language Model Features Are One-Dimensionally Linear**<br>
  Weekdays and months form circles that some models use to answer calendar questions. [Engels et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d3221cdb27e49d9c1cd35ad254feccfe-Abstract-Conference.html)
- **SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability**<br>
  The benchmark compares how well different feature dictionaries separate concepts and support downstream tasks. [Karvonen et al. · ICML 2025](https://proceedings.mlr.press/v267/karvonen25a.html) · [Benchmark](https://github.com/adamkarvonen/SAEBench)

[Featured reading list · 6 papers](survey/representations.md) · [Topic catalog · 116 works](catalog/representations.md)

### Causal interventions, circuits, and model auditing

- **Towards Best Practices of Activation Patching in Language Models: Metrics and Methods**<br>
  The components identified as important can change with the choice of evaluation. [Zhang and Nanda · ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/06a52a54c8ee03cd86771136bc91eb1f-Abstract-Conference.html)
- **Steering Llama 2 via Contrastive Activation Addition**<br>
  The study tracks how consistently targeted conversational behaviors can be changed in Llama 2. [Rimsky et al. · ACL 2024](https://aclanthology.org/2024.acl-long.828/)

[Featured reading list · 7 papers](survey/circuits.md) · [Topic catalog · 132 works](catalog/circuits.md)

## Collection coverage

![Heatmap of catalog counts for each topic in 2024, 2025 and 2026. Annual totals are 134, 284 and 546.](figures/catalog-coverage.svg)

The counts describe the works included in this collection through December 9, 2026. The three foundational readings predate the catalog. [Browse the full catalog](catalog/README.md)

The visual organization and annotated lists draw on two survey repositories. [Compositional Visual Reasoning Survey](https://github.com/pokerme7777/Compositional-Visual-Reasoning-Survey) · [Visual Question Answering academic survey](https://github.com/BDBC-KG-NLP/QA-Survey-CN/blob/master/%E8%A7%86%E8%A7%89%E9%97%AE%E7%AD%94%28Visual_Question_Answering%2CVQA%29-%E5%AD%A6%E6%9C%AF%E7%95%8C.md)
