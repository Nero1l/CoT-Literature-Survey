# Reasoning strategies

[Survey home](../README.md) · [All 58 papers](../catalog/README.md)

![Reasoning strategies reading flowchart. The three paths cover prompting and decomposition, adaptive inference, and verification and selection. Each path lists its representative papers.](../figures/reasoning-strategies.svg)

[Prompting and decomposition](#prompting-and-decomposition) · [Adaptive inference](#adaptive-inference) · [Verification and selection](#verification-and-selection)

## Prompting and decomposition

These papers ask which tasks benefit from written reasoning and how dividing a question into parts changes the answer.

<a id="prompting-01"></a>

### [To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ead542f13a38179d1b55b88610f959a1-Abstract-Conference.html)

**ICLR 2025** · Zayne Sprague et al.

Across benchmarks, step-by-step answers show their clearest advantage on problems involving symbolic operations.

<img src="../figures/papers/prompting-01.png" width="798" alt="Reported gains from chain-of-thought prompting by task and a radar chart comparing direct and step-by-step answers.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/ead542f13a38179d1b55b88610f959a1-Paper-Conference.pdf#page=1 -->

---

<a id="prompting-02"></a>

### [Mind Your Step (by Step): Chain-of-Thought can Reduce Performance on Tasks where Thinking Makes Humans Worse](https://proceedings.mlr.press/v267/liu25t.html)

**ICML 2025** · Ryan Liu et al.

Verbal reasoning can hurt performance on artificial grammar learning, face recognition, and classification with exceptions.

<img src="../figures/papers/prompting-02.png" width="798" alt="Six illustrated tasks, including artificial grammar learning, face recognition, and classification with exceptions.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/liu25t/liu25t.pdf#page=2 -->

---

<a id="prompting-03"></a>

### [Chain of Thought Empowers Transformers to Solve Inherently Serial Problems](https://proceedings.iclr.cc/paper_files/paper/2024/hash/3309b4112c9f04a993f2bbdd0274bba1-Abstract-Conference.html)

**ICLR 2024** · Zhiyuan Li et al.

Tasks such as permutation composition illustrate when carrying a result into the next step matters.

<img src="../figures/papers/prompting-03.png" width="798" alt="Heatmaps compare permutation-composition accuracy across sequence lengths and model depths with hints or a chain of thought.">

<sub>Figure 1 · PDF p. 5.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/file/3309b4112c9f04a993f2bbdd0274bba1-Paper-Conference.pdf#page=5 -->

---

<a id="prompting-04"></a>

### [How does Chain of Thought decompose complex tasks?](https://proceedings.mlr.press/v306/nadgir26a.html)

**ICML 2026** · Amrut Nadgir et al.

Dividing a choice into simpler decisions helps only up to a task-dependent depth.

<img src="../figures/papers/prompting-04.png" width="681" alt="A heatmap shows theoretical reasoning gain as a function of the branching degree and depth of a task decomposition.">

<sub>Figure 4 · PDF p. 5.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v306/main/assets/nadgir26a/nadgir26a.pdf#page=5 -->

---

<a id="prompting-05"></a>

### [SELF-DISCOVER: Large Language Models Self-Compose Reasoning Structures](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e41efb03e20ca3c231940a3c6917ef6f-Abstract.html)

**NeurIPS 2024** · Pei Zhou et al.

Reasoning structures tailored to a task can transfer across problems and model families.

<img src="../figures/papers/prompting-05.png" width="798" alt="Three prompting formats and bar charts comparing Self-Discover with direct answers and standard chain-of-thought prompting.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2024/file/e41efb03e20ca3c231940a3c6917ef6f-Paper-Conference.pdf#page=1 -->

---

<a id="prompting-06"></a>

### [DeLLMa: Decision Making Under Uncertainty with Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6cd3ac24cdb789beeaa9f7145670fcae-Abstract-Conference.html)

**ICLR 2025** · Ollie Liu et al.

DeLLMa compares possible actions under uncertain conditions in historical farming and investment scenarios.

<img src="../figures/papers/prompting-06.png" width="798" alt="Agriculture and investment examples illustrate how DeLLMa turns a goal, candidate actions, and context into a decision.">

<sub>Figure 1 · PDF p. 3.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/6cd3ac24cdb789beeaa9f7145670fcae-Paper-Conference.pdf#page=3 -->

---

<a id="prompting-07"></a>

### [Decomposed Prompting Does Not Fix Knowledge Gaps, But Helps Models Say “I Don’t Know”](https://aclanthology.org/2026.findings-acl.1829/)

**Findings of ACL 2026** · Dhruv Madhwal et al.

On closed-book questions, disagreements across prompts can flag answers a model should withhold.

<img src="../figures/papers/prompting-07.png" width="798" alt="A population question illustrates how disagreement between direct and decomposed answers leads the model to abstain.">

<sub>Figure 3 · PDF p. 6.</sub>
<!-- Figure source: https://aclanthology.org/2026.findings-acl.1829.pdf#page=6 -->

---

## Adaptive inference

These papers examine how much effort a model spends on a question and when extra deliberation improves its answer.

<a id="adaptive-compute-01"></a>

### [Do NOT Think That Much for 2+3=? On the Overthinking of Long Reasoning Models](https://proceedings.mlr.press/v267/chen25bx.html)

**ICML 2025** · Xingyu Chen et al.

On simple questions, long responses often revisit a solution the model already found.

<img src="../figures/papers/adaptive-compute-01.png" width="657" alt="Bar chart comparing the numbers of tokens different models generate to answer two plus three.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/chen25bx/chen25bx.pdf#page=1 -->

---

<a id="adaptive-compute-02"></a>

### [When More is Less: Understanding Chain-of-Thought Length in LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ce916251b4fe04f54f99c8d304d68877-Abstract-Conference.html)

**ICLR 2026** · Yuyang Wu et al.

Harder tasks and more capable models can have different optimal reasoning lengths.

<img src="../figures/papers/adaptive-compute-02.png" width="798" alt="Three plots relate optimal reasoning length to model size, task difficulty, and progress during reinforcement learning.">

<sub>Figure 2 · PDF p. 3.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/file/ce916251b4fe04f54f99c8d304d68877-Paper-Conference.pdf#page=3 -->

---

<a id="adaptive-compute-03"></a>

### [s1: Simple test-time scaling](https://aclanthology.org/2025.emnlp-main.1025/)

**EMNLP 2025** · Niklas Muennighoff et al.

Additional thinking time can improve performance on competition mathematics.

<img src="../figures/papers/adaptive-compute-03.png" width="754" alt="Accuracy versus thinking time for s1 on MATH500, AIME24, and GPQA Diamond.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://aclanthology.org/2025.emnlp-main.1025.pdf#page=1 -->

---

<a id="adaptive-compute-04"></a>

### [Thinkless: LLM Learns When to Think](https://proceedings.neurips.cc/paper_files/paper/2025/hash/de2ad3ed44ee4e675b3be42aa0b615d0-Abstract-Conference.html)

**NeurIPS 2025** · Gongfan Fang et al.

Selective deliberation reduces how often models need long responses on mathematics benchmarks.

<img src="../figures/papers/adaptive-compute-04.png" width="798" alt="Thinkless chooses a long or short response, with bars comparing usage and accuracy across tasks.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2025/file/de2ad3ed44ee4e675b3be42aa0b615d0-Paper-Conference.pdf#page=2 -->

---

<a id="adaptive-compute-05"></a>

### [Dynamic Early Exit in Reasoning Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8df90a1440ce782d1f5607b7a38f2531-Abstract-Conference.html)

**ICLR 2026** · Chenxu Yang et al.

Models often reach reliable answers well before finishing their generated traces.

<img src="../figures/papers/adaptive-compute-05.png" width="798" alt="DEER interrupts a long reasoning chain when a trial answer is sufficiently confident, illustrated with an infinite-series question.">

<sub>Figure 3 · PDF p. 4.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/file/8df90a1440ce782d1f5607b7a38f2531-Paper-Conference.pdf#page=4 -->

---

<a id="adaptive-compute-06"></a>

### [Conformal Thinking: Risk Control for Reasoning on a Compute Budget](https://proceedings.mlr.press/v306/wang26hd.html)

**ICML 2026** · Xi Wang et al.

Stopping early balances computation saved against the risk of abandoning a solvable problem.

<img src="../figures/papers/adaptive-compute-06.png" width="619" alt="Two confidence trajectories for competition math problems illustrate early exits at upper and lower thresholds.">

<sub>Figure 2 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26hd/wang26hd.pdf#page=2 -->

---

## Verification and selection

These papers study how language models check reasoning steps, correct previous attempts, and choose between competing answers.

<a id="verification-01"></a>

### [Let's Verify Step by Step](https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html)

**ICLR 2024** · Lightman et al.

Human judgments of intermediate steps improved the selection of mathematical solutions.

<img src="../figures/papers/verification-01.png" width="798" alt="Process supervision, outcome supervision, and majority voting compared as more solutions are sampled for each math problem.">

<sub>Figure 3 · PDF p. 5.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/file/aca97732e30bcf1303bc22ac3924fd16-Paper-Conference.pdf#page=5 -->

---

<a id="verification-02"></a>

### [Math-Shepherd: Verify and Reinforce LLMs Step-by-step without Human Annotations](https://aclanthology.org/2024.acl-long.510/)

**ACL 2024** · Wang et al.

Math-Shepherd uses the outcomes of completed solutions to assess individual math steps without human annotations.

<img src="../figures/papers/verification-02.png" width="798" alt="A polynomial problem illustrates outcome annotation for a whole solution and process annotation for intermediate steps.">

<sub>Figure 1 · PDF p. 4.</sub>
<!-- Figure source: https://aclanthology.org/2024.acl-long.510.pdf#page=4 -->

---

<a id="verification-03"></a>

### [ProcessBench: Identifying Process Errors in Mathematical Reasoning](https://aclanthology.org/2025.acl-long.50/)

**ACL 2025** · Zheng et al.

ProcessBench tests whether a model can locate the first error in a worked math solution or recognize that every step is correct.

<img src="../figures/papers/verification-03.png" width="798" alt="Bar chart comparing models and process reward models on the ProcessBench error-detection benchmark.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://aclanthology.org/2025.acl-long.50.pdf#page=2 -->

---

<a id="verification-04"></a>

### [Training Language Models to Self-Correct via Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/871ac99fdc5282d0301934d23945ebaa-Abstract-Conference.html)

**ICLR 2025** · Kumar et al.

The authors study whether a model can learn from its own attempts to correct math and coding errors.

<img src="../figures/papers/verification-04.png" width="798" alt="Plots compare math accuracy after self-correction and gains from spending compute on sequential or parallel answers.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/871ac99fdc5282d0301934d23945ebaa-Paper-Conference.pdf#page=2 -->

---

<a id="verification-05"></a>

### [ROC-n-reroll: How verifier imperfection affects test-time scaling](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f4d943fad13060f97dee47e5200367a8-Abstract-Conference.html)

**ICLR 2026** · Dorner et al.

The authors show how a verifier’s errors can limit the value of generating more candidate solutions.

<img src="../figures/papers/verification-05.png" width="798" alt="Verifier ROC curves and accuracy-versus-sampling plots compare rejection sampling with best-of-N for a GSM8K problem.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/file/f4d943fad13060f97dee47e5200367a8-Paper-Conference.pdf#page=2 -->

---

<a id="verification-06"></a>

### [Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html)

**NeurIPS 2025** · Choi et al.

Voting accounted for most of the gains attributed to debate on the benchmarks studied.

<img src="../figures/papers/verification-06.png" width="750" alt="Grouped bars compare single-agent answers, multi-agent debate, and majority voting across seven benchmarks.">

<sub>Figure 2 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2025/file/934252acd87f254d5d4672fbde283bd2-Paper-Conference.pdf#page=2 -->

[Back to the survey](../README.md) · [Browse all paper titles](../catalog/README.md)
