# Chain-of-Thought Reasoning in Large Language Models

An illustrated survey of **58 representative papers** on chain-of-thought (CoT) reasoning, decision reliability, and model internals. Choose a topic below to jump to its papers, or browse the [title index](catalog/README.md).

## Contents

| Direction | Topics | Papers |
| --- | --- | ---: |
| [Reasoning strategies](#reasoning-strategies) | [Prompting and decomposition](#prompting-and-decomposition) · [Adaptive inference](#adaptive-inference) · [Verification and selection](#verification-and-selection) | 19 |
| [Decision reliability](#decision-reliability) | [Trace faithfulness](#trace-faithfulness) · [Uncertainty and abstention](#uncertainty-and-abstention) · [Judges and human decisions](#judges-and-human-decisions) | 20 |
| [Model internals](#model-internals) | [Latent reasoning](#latent-reasoning) · [Learned representations](#learned-representations) · [Circuits and interventions](#circuits-and-interventions) | 19 |

## Reasoning strategies

![Reasoning strategies reading flowchart. The three paths cover prompting and decomposition, adaptive inference, and verification and selection. Each path lists its representative papers.](figures/reasoning-strategies.svg)

[Prompting and decomposition](#prompting-and-decomposition) · [Adaptive inference](#adaptive-inference) · [Verification and selection](#verification-and-selection)

### Prompting and decomposition

These papers ask which tasks benefit from written reasoning and how dividing a question into parts changes the answer.

<a id="prompting-01"></a>

#### [To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ead542f13a38179d1b55b88610f959a1-Abstract-Conference.html)

**ICLR 2025** · Zayne Sprague et al.

Across benchmarks, step-by-step answers show their clearest advantage on problems involving symbolic operations.

<img src="figures/papers/prompting-01.png" width="798" alt="Reported gains from chain-of-thought prompting by task and a radar chart comparing direct and step-by-step answers.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/ead542f13a38179d1b55b88610f959a1-Paper-Conference.pdf#page=1 -->

---

<a id="prompting-02"></a>

#### [Mind Your Step (by Step): Chain-of-Thought can Reduce Performance on Tasks where Thinking Makes Humans Worse](https://proceedings.mlr.press/v267/liu25t.html)

**ICML 2025** · Ryan Liu et al.

Verbal reasoning can hurt performance on artificial grammar learning, face recognition, and classification with exceptions.

<img src="figures/papers/prompting-02.png" width="798" alt="Six illustrated tasks, including artificial grammar learning, face recognition, and classification with exceptions.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/liu25t/liu25t.pdf#page=2 -->

---

<a id="prompting-03"></a>

#### [Chain of Thought Empowers Transformers to Solve Inherently Serial Problems](https://proceedings.iclr.cc/paper_files/paper/2024/hash/3309b4112c9f04a993f2bbdd0274bba1-Abstract-Conference.html)

**ICLR 2024** · Zhiyuan Li et al.

Tasks such as permutation composition illustrate when carrying a result into the next step matters.

<img src="figures/papers/prompting-03.png" width="798" alt="Heatmaps compare permutation-composition accuracy across sequence lengths and model depths with hints or a chain of thought.">

<sub>Figure 1 · PDF p. 5.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/file/3309b4112c9f04a993f2bbdd0274bba1-Paper-Conference.pdf#page=5 -->

---

<a id="prompting-04"></a>

#### [How does Chain of Thought decompose complex tasks?](https://proceedings.mlr.press/v306/nadgir26a.html)

**ICML 2026** · Amrut Nadgir et al.

Dividing a choice into simpler decisions helps only up to a task-dependent depth.

<img src="figures/papers/prompting-04.png" width="681" alt="A heatmap shows theoretical reasoning gain as a function of the branching degree and depth of a task decomposition.">

<sub>Figure 4 · PDF p. 5.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v306/main/assets/nadgir26a/nadgir26a.pdf#page=5 -->

---

<a id="prompting-05"></a>

#### [SELF-DISCOVER: Large Language Models Self-Compose Reasoning Structures](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e41efb03e20ca3c231940a3c6917ef6f-Abstract.html)

**NeurIPS 2024** · Pei Zhou et al.

Reasoning structures tailored to a task can transfer across problems and model families.

<img src="figures/papers/prompting-05.png" width="798" alt="Three prompting formats and bar charts comparing Self-Discover with direct answers and standard chain-of-thought prompting.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2024/file/e41efb03e20ca3c231940a3c6917ef6f-Paper-Conference.pdf#page=1 -->

---

<a id="prompting-06"></a>

#### [DeLLMa: Decision Making Under Uncertainty with Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6cd3ac24cdb789beeaa9f7145670fcae-Abstract-Conference.html)

**ICLR 2025** · Ollie Liu et al.

DeLLMa compares possible actions under uncertain conditions in historical farming and investment scenarios.

<img src="figures/papers/prompting-06.png" width="798" alt="Agriculture and investment examples illustrate how DeLLMa turns a goal, candidate actions, and context into a decision.">

<sub>Figure 1 · PDF p. 3.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/6cd3ac24cdb789beeaa9f7145670fcae-Paper-Conference.pdf#page=3 -->

---

<a id="prompting-07"></a>

#### [Decomposed Prompting Does Not Fix Knowledge Gaps, But Helps Models Say “I Don’t Know”](https://aclanthology.org/2026.findings-acl.1829/)

**Findings of ACL 2026** · Dhruv Madhwal et al.

On closed-book questions, disagreements across prompts can flag answers a model should withhold.

<img src="figures/papers/prompting-07.png" width="798" alt="A population question illustrates how disagreement between direct and decomposed answers leads the model to abstain.">

<sub>Figure 3 · PDF p. 6.</sub>
<!-- Figure source: https://aclanthology.org/2026.findings-acl.1829.pdf#page=6 -->

---

### Adaptive inference

These papers examine how much effort a model spends on a question and when extra deliberation improves its answer.

<a id="adaptive-compute-01"></a>

#### [Do NOT Think That Much for 2+3=? On the Overthinking of Long Reasoning Models](https://proceedings.mlr.press/v267/chen25bx.html)

**ICML 2025** · Xingyu Chen et al.

On simple questions, long responses often revisit a solution the model already found.

<img src="figures/papers/adaptive-compute-01.png" width="657" alt="Bar chart comparing the numbers of tokens different models generate to answer two plus three.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/chen25bx/chen25bx.pdf#page=1 -->

---

<a id="adaptive-compute-02"></a>

#### [When More is Less: Understanding Chain-of-Thought Length in LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ce916251b4fe04f54f99c8d304d68877-Abstract-Conference.html)

**ICLR 2026** · Yuyang Wu et al.

Harder tasks and more capable models can have different optimal reasoning lengths.

<img src="figures/papers/adaptive-compute-02.png" width="798" alt="Three plots relate optimal reasoning length to model size, task difficulty, and progress during reinforcement learning.">

<sub>Figure 2 · PDF p. 3.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/file/ce916251b4fe04f54f99c8d304d68877-Paper-Conference.pdf#page=3 -->

---

<a id="adaptive-compute-03"></a>

#### [s1: Simple test-time scaling](https://aclanthology.org/2025.emnlp-main.1025/)

**EMNLP 2025** · Niklas Muennighoff et al.

Additional thinking time can improve performance on competition mathematics.

<img src="figures/papers/adaptive-compute-03.png" width="754" alt="Accuracy versus thinking time for s1 on MATH500, AIME24, and GPQA Diamond.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://aclanthology.org/2025.emnlp-main.1025.pdf#page=1 -->

---

<a id="adaptive-compute-04"></a>

#### [Thinkless: LLM Learns When to Think](https://proceedings.neurips.cc/paper_files/paper/2025/hash/de2ad3ed44ee4e675b3be42aa0b615d0-Abstract-Conference.html)

**NeurIPS 2025** · Gongfan Fang et al.

Selective deliberation reduces how often models need long responses on mathematics benchmarks.

<img src="figures/papers/adaptive-compute-04.png" width="798" alt="Thinkless chooses a long or short response, with bars comparing usage and accuracy across tasks.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2025/file/de2ad3ed44ee4e675b3be42aa0b615d0-Paper-Conference.pdf#page=2 -->

---

<a id="adaptive-compute-05"></a>

#### [Dynamic Early Exit in Reasoning Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8df90a1440ce782d1f5607b7a38f2531-Abstract-Conference.html)

**ICLR 2026** · Chenxu Yang et al.

Models often reach reliable answers well before finishing their generated traces.

<img src="figures/papers/adaptive-compute-05.png" width="798" alt="DEER interrupts a long reasoning chain when a trial answer is sufficiently confident, illustrated with an infinite-series question.">

<sub>Figure 3 · PDF p. 4.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/file/8df90a1440ce782d1f5607b7a38f2531-Paper-Conference.pdf#page=4 -->

---

<a id="adaptive-compute-06"></a>

#### [Conformal Thinking: Risk Control for Reasoning on a Compute Budget](https://proceedings.mlr.press/v306/wang26hd.html)

**ICML 2026** · Xi Wang et al.

Stopping early balances computation saved against the risk of abandoning a solvable problem.

<img src="figures/papers/adaptive-compute-06.png" width="619" alt="Two confidence trajectories for competition math problems illustrate early exits at upper and lower thresholds.">

<sub>Figure 2 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26hd/wang26hd.pdf#page=2 -->

---

### Verification and selection

These papers study how language models check reasoning steps, correct previous attempts, and choose between competing answers.

<a id="verification-01"></a>

#### [Let's Verify Step by Step](https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html)

**ICLR 2024** · Lightman et al.

Human judgments of intermediate steps improved the selection of mathematical solutions.

<img src="figures/papers/verification-01.png" width="798" alt="Process supervision, outcome supervision, and majority voting compared as more solutions are sampled for each math problem.">

<sub>Figure 3 · PDF p. 5.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/file/aca97732e30bcf1303bc22ac3924fd16-Paper-Conference.pdf#page=5 -->

---

<a id="verification-02"></a>

#### [Math-Shepherd: Verify and Reinforce LLMs Step-by-step without Human Annotations](https://aclanthology.org/2024.acl-long.510/)

**ACL 2024** · Wang et al.

Math-Shepherd uses the outcomes of completed solutions to assess individual math steps without human annotations.

<img src="figures/papers/verification-02.png" width="798" alt="A polynomial problem illustrates outcome annotation for a whole solution and process annotation for intermediate steps.">

<sub>Figure 1 · PDF p. 4.</sub>
<!-- Figure source: https://aclanthology.org/2024.acl-long.510.pdf#page=4 -->

---

<a id="verification-03"></a>

#### [ProcessBench: Identifying Process Errors in Mathematical Reasoning](https://aclanthology.org/2025.acl-long.50/)

**ACL 2025** · Zheng et al.

ProcessBench tests whether a model can locate the first error in a worked math solution or recognize that every step is correct.

<img src="figures/papers/verification-03.png" width="798" alt="Bar chart comparing models and process reward models on the ProcessBench error-detection benchmark.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://aclanthology.org/2025.acl-long.50.pdf#page=2 -->

---

<a id="verification-04"></a>

#### [Training Language Models to Self-Correct via Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/871ac99fdc5282d0301934d23945ebaa-Abstract-Conference.html)

**ICLR 2025** · Kumar et al.

The authors study whether a model can learn from its own attempts to correct math and coding errors.

<img src="figures/papers/verification-04.png" width="798" alt="Plots compare math accuracy after self-correction and gains from spending compute on sequential or parallel answers.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/871ac99fdc5282d0301934d23945ebaa-Paper-Conference.pdf#page=2 -->

---

<a id="verification-05"></a>

#### [ROC-n-reroll: How verifier imperfection affects test-time scaling](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f4d943fad13060f97dee47e5200367a8-Abstract-Conference.html)

**ICLR 2026** · Dorner et al.

The authors show how a verifier’s errors can limit the value of generating more candidate solutions.

<img src="figures/papers/verification-05.png" width="798" alt="Verifier ROC curves and accuracy-versus-sampling plots compare rejection sampling with best-of-N for a GSM8K problem.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/file/f4d943fad13060f97dee47e5200367a8-Paper-Conference.pdf#page=2 -->

---

<a id="verification-06"></a>

#### [Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html)

**NeurIPS 2025** · Choi et al.

Voting accounted for most of the gains attributed to debate on the benchmarks studied.

<img src="figures/papers/verification-06.png" width="750" alt="Grouped bars compare single-agent answers, multi-agent debate, and majority voting across seven benchmarks.">

<sub>Figure 2 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2025/file/934252acd87f254d5d4672fbde283bd2-Paper-Conference.pdf#page=2 -->

[Back to contents](#contents)

## Decision reliability

![Decision reliability reading flowchart. The three paths cover trace faithfulness, uncertainty and abstention, and judges and human decisions. Each path lists its representative papers.](figures/decision-reliability.svg)

[Trace faithfulness](#trace-faithfulness) · [Uncertainty and abstention](#uncertainty-and-abstention) · [Judges and human decisions](#judges-and-human-decisions)

### Trace faithfulness

These papers study how closely written explanations reflect what shapes an answer and what an observer can learn from them.

<a id="faithfulness-01"></a>

#### [Do Models Explain Themselves? Counterfactual Simulatability of Natural Language Explanations](https://proceedings.mlr.press/v235/chen24bl.html)

**ICML 2024** · Yanda Chen et al.

Even a plausible explanation can mislead readers about how a model will answer related questions.

<img src="figures/papers/faithfulness-01.png" width="708" alt="A sandwich question and a follow-up about pork illustrate how a model’s explanation can mislead a reader about its next answer.">

<sub>Figure 1 · Chen et al., ICML 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.mlr.press/v235/chen24bl.html -->

---

<a id="faithfulness-02"></a>

#### [Walk the Talk? Measuring the Faithfulness of Large Language Model Explanations](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b5ec50eb177908f21f78ed0d76ed525c-Abstract-Conference.html)

**ICLR 2025** · Katie Matton et al.

Models can omit influential social cues and misstate the importance of medical evidence.

<img src="figures/papers/faithfulness-02.png" width="798" alt="Three scatterplots compare explanation-implied effects with measured causal effects of concepts in the BBQ benchmark.">

<sub>Figure 1 · Matton et al., ICLR 2025 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/hash/b5ec50eb177908f21f78ed0d76ed525c-Abstract-Conference.html -->

---

<a id="faithfulness-03"></a>

#### [Thought Branches: Interpreting LLM Reasoning Requires Resampling](https://arxiv.org/abs/2510.27484)

**ICLR 2026** · Uzay Macar et al.

Some planning statements strongly influence how the rest of a reasoning trace unfolds.

<img src="figures/papers/faithfulness-03.png" width="798" alt="A branching tree of resampled continuations shows how alternative planning statements change the distribution of subsequent behavior.">

<sub>Figure 1 · arXiv 2510.27484 · Macar et al., ICLR 2026 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://arxiv.org/abs/2510.27484 -->

---

<a id="faithfulness-04"></a>

#### [Measuring Chain of Thought Faithfulness by Unlearning Reasoning Steps](https://aclanthology.org/2025.emnlp-main.504/)

**EMNLP 2025** · Martin Tutek et al.

The paper asks whether knowledge mentioned in a step actually supports the model’s prediction.

<img src="figures/papers/faithfulness-04.png" width="730" alt="A worked example about a flooded pond compares answer probabilities before and after unlearning a reasoning step.">

<sub>Figure 1 · Tutek et al., EMNLP 2025 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://aclanthology.org/2025.emnlp-main.504/ -->

---

<a id="faithfulness-05"></a>

#### [Making Reasoning Matter: Measuring and Improving Faithfulness of Chain-of-Thought Reasoning](https://aclanthology.org/2024.findings-emnlp.882/)

**Findings of EMNLP 2024** · Debjit Paul et al.

Training can strengthen the connection between intermediate conclusions and the answers that follow.

<img src="figures/papers/faithfulness-05.png" width="739" alt="Two versions of a travel-risk rationale reverse an intermediate comparison while the model gives the same final answer.">

<sub>Figure 1 · Paul et al., Findings of EMNLP 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://aclanthology.org/2024.findings-emnlp.882/ -->

---

<a id="faithfulness-06"></a>

#### [Faithfulness Metrics Don't Measure Faithfulness: A Meta-Evaluation with Ground Truth](https://arxiv.org/abs/2605.25052)

**NeurIPS 2026** · Yoav Gur-Arieh et al.

BonaFide finds that common faithfulness measures struggle to evaluate both individual steps and complete traces.

<img src="figures/papers/faithfulness-06.png" width="798" alt="The BonaFide overview shows example tasks, annotated reasoning steps, and the resulting ground-truth trace labels.">

<sub>Figure 1 · arXiv 2605.25052 · Gur-Arieh et al., author preprint (2026) · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://arxiv.org/abs/2605.25052 -->

---

<a id="faithfulness-07"></a>

#### [Monitoring Monitorability](https://proceedings.mlr.press/v306/guan26h.html)

**ICML 2026** · Melody Y. Guan et al.

Observers can often detect behavior from a reasoning trace that they would miss from actions alone.

<img src="figures/papers/faithfulness-07.png" width="798" alt="Three panels compare monitorability by reasoning length, information available to the monitor, and model family.">

<sub>Figure 1 · Guan et al., ICML 2026 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.mlr.press/v306/guan26h.html -->

---

### Uncertainty and abstention

These papers ask how reliably language models recognize uncertainty, communicate confidence, and withhold answers.

<a id="uncertainty-01"></a>

#### [Detecting hallucinations in large language models using semantic entropy](https://www.nature.com/articles/s41586-024-07421-0)

**Nature 2024** · Farquhar et al.

Disagreement in meaning across repeated answers can reveal a particular kind of factual error.

<img src="figures/papers/uncertainty-01.png" width="730" alt="Examples about a location and a biography show how equivalent answers can be grouped by meaning to estimate uncertainty.">

<sub>Figure 1 · Farquhar et al., Nature 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://www.nature.com/articles/s41586-024-07421-0 -->

---

<a id="uncertainty-02"></a>

#### [Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6733cf15e10e2cd1d59af033c3bb8507-Abstract-Conference.html)

**ICLR 2024** · Xiong et al.

Models often overstate the likelihood that their own answers are correct.

<img src="figures/papers/uncertainty-02.png" width="798" alt="A flow diagram uses a prime-number question to illustrate the comparison of confidence estimates from multiple answers.">

<sub>Figure 1 · Xiong et al., ICLR 2024.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/hash/6733cf15e10e2cd1d59af033c3bb8507-Abstract-Conference.html -->

---

<a id="uncertainty-03"></a>

#### [Linguistic Calibration of Long-Form Generations](https://proceedings.mlr.press/v235/band24a.html)

**ICML 2024** · Band et al.

Long-form explanations can help readers put more accurate probabilities on related claims.

<img src="figures/papers/uncertainty-03.png" width="798" alt="A hypothetical clinical example contrasts the decisions a reader might make after a confident explanation or one that communicates uncertainty.">

<sub>Figure 1 · Band et al., ICML 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.mlr.press/v235/band24a.html -->

---

<a id="uncertainty-04"></a>

#### [Beyond Binary Rewards: Training LMs to Reason About Their Uncertainty](https://proceedings.iclr.cc/paper_files/paper/2026/hash/615675cc6e94ddb1a783904fb178b5f6-Abstract-Conference.html)

**ICLR 2026** · Damani et al.

Reasoning models can learn to express confidence more accurately while preserving answer quality.

<img src="figures/papers/uncertainty-04.png" width="798" alt="An example output appears beside plots of accuracy and calibration under different rewards on in-distribution and out-of-distribution tasks.">

<sub>Figure 1 · Damani et al., ICLR 2026 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/hash/615675cc6e94ddb1a783904fb178b5f6-Abstract-Conference.html -->

---

<a id="uncertainty-05"></a>

#### [Conformal Language Modeling](https://proceedings.iclr.cc/paper_files/paper/2024/hash/31421b112e5f7faf4fc577b74e45dab2-Abstract-Conference.html)

**ICLR 2024** · Quach et al.

The authors study how to assemble a set of generated responses that includes an acceptable answer with a specified probability.

<img src="figures/papers/uncertainty-05.png" width="798" alt="Nine plots show loss, excess samples, and output-set size across target risk levels for radiology reports, news summaries, and trivia questions.">

<sub>Figure 2 · Quach et al., ICLR 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/hash/31421b112e5f7faf4fc577b74e45dab2-Abstract-Conference.html -->

---

<a id="uncertainty-06"></a>

#### [AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fb122bfc3f0127a94ded048b5b03496f-Abstract-Datasets_and_Benchmarks_Track.html)

**NeurIPS 2025, Datasets and Benchmarks** · Kirichenko et al.

Reasoning models struggle to withhold answers to questions with missing information or false premises.

<img src="figures/papers/uncertainty-06.png" width="798" alt="A taxonomy of unanswerable prompts and an example of abstention accompany a chart of abstention recall in two model families.">

<sub>Figure 1 · Kirichenko et al., NeurIPS 2025 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2025/hash/fb122bfc3f0127a94ded048b5b03496f-Abstract-Datasets_and_Benchmarks_Track.html -->

---

### Judges and human decisions

These studies examine how model judges compare responses, agents work with users, and people use AI advice.

<a id="judges-and-decisions-01"></a>

#### [JudgeBench: A Benchmark for Evaluating LLM-Based Judges](https://proceedings.iclr.cc/paper_files/paper/2025/hash/9e720fce64f91114c49cfd640d821da3-Abstract-Conference.html)

**ICLR 2025** · Tan et al.

JudgeBench tests whether model judges can distinguish correct responses from plausible errors on difficult questions.

<img src="figures/papers/judges-and-decisions-01.png" width="798" alt="A communications question illustrates the construction of graded answer pairs and their presentation to a judge in two orders.">

<sub>Figure 2 · Tan et al., ICLR 2025.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/hash/9e720fce64f91114c49cfd640d821da3-Abstract-Conference.html -->

---

<a id="judges-and-decisions-02"></a>

#### [Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge](https://aclanthology.org/2025.ijcnlp-long.18/)

**IJCNLP-AACL 2025** · Shi et al.

The order of candidate answers can change a model judge’s verdict.

<img src="figures/papers/judges-and-decisions-02.png" width="798" alt="Diagrams show how swapping answer order or repeating a comparison exposes positional preferences in pairwise and listwise judges.">

<sub>Figure 1 · Shi et al., IJCNLP–AACL 2025 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://aclanthology.org/2025.ijcnlp-long.18/ -->

---

<a id="judges-and-decisions-03"></a>

#### [Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models](https://doi.org/10.1093/jla/laae003)

**Journal of Legal Analysis 2024** · Dahl et al.

The authors document factual errors in model answers about cases from different levels of the US federal judiciary.

<img src="figures/papers/judges-and-decisions-03.png" width="798" alt="Grouped bars compare mean legal hallucination rates for four models on low-, medium-, and high-complexity questions.">

<sub>Figure 1 · Dahl et al., Journal of Legal Analysis 2024 · <a href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a>.</sub>
<!-- Figure source: https://doi.org/10.1093/jla/laae003 -->

---

<a id="judges-and-decisions-04"></a>

#### [τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment](https://proceedings.mlr.press/v306/barres26a.html)

**ICML 2026** · Barres et al.

This benchmark evaluates conversational agents on service tasks that require both the agent and the user to act.

<img src="figures/papers/judges-and-decisions-04.png" width="798" alt="A telecom agent and a user each have tools that change different parts of a shared service environment.">

<sub>Figure 1 · Barres et al., ICML 2026 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.mlr.press/v306/barres26a.html -->

---

<a id="judges-and-decisions-05"></a>

#### [Fostering Appropriate Reliance on Large Language Models: The Role of Explanations, Sources, and Inconsistencies](https://arxiv.org/abs/2502.08554)

**CHI 2025** · Kim et al.

A user study tests how explanations, cited sources, and inconsistencies affect readers’ willingness to rely on model answers.

<img src="figures/papers/judges-and-decisions-05.png" width="798" alt="A diagram links observations from the think-aloud study to the response features manipulated in the controlled experiment.">

<sub>Figure 1 · arXiv 2502.08554 · Kim et al., authors’ CHI 2025 preprint · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://arxiv.org/abs/2502.08554 -->

---

<a id="judges-and-decisions-06"></a>

#### [Large Language Model Influence on Diagnostic Reasoning: A Randomized Clinical Trial](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2825395)

**JAMA Network Open 2024** · Goh et al.

Access to GPT-4 yielded no clear improvement in physicians’ diagnostic reasoning on written cases.

<img src="figures/papers/judges-and-decisions-06.png" width="516" alt="Boxplots show diagnostic performance scores for GPT-4 alone, physicians using GPT-4, and physicians using conventional resources.">

<sub>eFigure 1, Supplement 2 · Goh et al., JAMA Network Open 2024 · <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11519755/">Article and supplement</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://pmc.ncbi.nlm.nih.gov/articles/PMC11519755/ -->

---

<a id="judges-and-decisions-07"></a>

#### [GPT-4 assistance for improvement of physician performance on patient care tasks: a randomized controlled trial](https://www.nature.com/articles/s41591-024-03456-y)

**Nature Medicine 2025** · Goh et al.

Physicians using GPT-4 scored higher on simulated patient management tasks and spent longer per case.

<img src="figures/papers/judges-and-decisions-07.png" width="720" alt="Boxplots and individual observations show standardized management-reasoning scores for physicians using GPT-4 versus conventional resources.">

<sub>Figure 2 · Goh et al., medRxiv 2024 (preprint of the Nature Medicine 2025 trial) · <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11326321/#F2">Preprint figure</a> · <a href="https://creativecommons.org/licenses/by-nd/4.0/">CC BY-ND 4.0</a>.</sub>
<!-- Figure source: https://pmc.ncbi.nlm.nih.gov/articles/PMC11326321/#F2 -->

[Back to contents](#contents)

## Model internals

![Model internals reading flowchart. The three paths cover latent reasoning, learned representations, and circuits and interventions. Each path lists its representative papers.](figures/model-internals.svg)

[Latent reasoning](#latent-reasoning) · [Learned representations](#learned-representations) · [Circuits and interventions](#circuits-and-interventions)

### Latent reasoning

These papers ask when an answer takes shape inside a model and whether the written explanation reflects that process.

<a id="internal-reasoning-01"></a>

#### [Do Large Language Models Perform Latent Multi-Hop Reasoning without Exploiting Shortcuts?](https://aclanthology.org/2025.findings-acl.205/)

**Findings of ACL 2025** · Yang et al.

Composing two known facts proves much easier for some kinds of intermediate information than for others.

<img src="figures/papers/internal-reasoning-01.png" width="798" alt="An Olympics question illustrates a two-hop factual answer and two shortcuts involving the actor and the host country.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://aclanthology.org/2025.findings-acl.205.pdf#page=1 -->

---

<a id="internal-reasoning-02"></a>

#### [Arithmetic Without Algorithms: Language Models Solve Math with a Bag of Heuristics](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8c5f30296296d2ae402ebbd09aaa9c12-Abstract-Conference.html)

**ICLR 2025** · Nikankin et al.

Several language models answer basic arithmetic questions by combining simple numerical patterns.

<img src="figures/papers/internal-reasoning-02.png" width="798" alt="An arithmetic example shows several groups of neurons voting for numerical answers according to different patterns in the operands.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/8c5f30296296d2ae402ebbd09aaa9c12-Paper-Conference.pdf#page=2 -->

---

<a id="internal-reasoning-03"></a>

#### [Reasoning Theater: Disentangling Model Beliefs from Chain-of-Thought](https://proceedings.mlr.press/v306/boppana26a.html)

**ICML 2026** · Boppana et al.

On easy recall questions, the eventual answer often becomes readable before the written explanation reveals it.

<img src="figures/papers/internal-reasoning-03.png" width="798" alt="A partial reasoning trace branches into three ways of anticipating the final answer, using activations, forced answering, or the text so far.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v306/main/assets/boppana26a/boppana26a.pdf#page=2 -->

---

<a id="internal-reasoning-04"></a>

#### [LLMs Faithfully and Iteratively Compute Answers During CoT: A Systematic Analysis With Multi-step Arithmetics](https://aclanthology.org/2026.findings-eacl.59/)

**Findings of EACL 2026** · Kudo et al.

On controlled arithmetic tasks, intermediate answers emerge as the model writes its reasoning.

<img src="figures/papers/internal-reasoning-04.png" width="798" alt="Two timelines contrast reaching an arithmetic answer before reasoning begins with deriving intermediate values during the written calculation.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://aclanthology.org/2026.findings-eacl.59.pdf#page=2 -->

---

<a id="internal-reasoning-05"></a>

#### [Internal Planning in Language Models: Characterizing Horizon and Branch Awareness](https://proceedings.iclr.cc/paper_files/paper/2026/hash/da004051ce3fb70898f12395fc0c1fc3-Abstract-Conference.html)

**ICLR 2026** · Ustaomeroglu et al.

Models can retain evidence of valid continuations they ultimately leave unexplored.

<img src="figures/papers/internal-reasoning-05.png" width="798" alt="A diagram shows how compressed hidden states at different transformer blocks are compared to study information about later choices.">

<sub>Figure 1 · PDF p. 5.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/file/da004051ce3fb70898f12395fc0c1fc3-Paper-Conference.pdf#page=5 -->

---

<a id="internal-reasoning-06"></a>

#### [Training Large Language Models to Reason in a Continuous Latent Space](https://arxiv.org/abs/2412.06769v4)

**COLM 2025** · Hao et al.

Continuous hidden states can preserve several candidate paths on logical search tasks.

<img src="figures/papers/internal-reasoning-06.png" width="798" alt="Side-by-side diagrams show written reasoning steps in a chain of thought and hidden states fed back into the model in Coconut.">

<sub>Figure 1 · arXiv 2412.06769v4 · PDF p. 2.</sub>
<!-- Figure source: https://arxiv.org/pdf/2412.06769v4#page=2 -->

---

### Learned representations

This chapter covers how concepts appear in model activations, how researchers describe them, and how well the descriptions hold up.

<a id="representations-01"></a>

#### [The Linear Representation Hypothesis and the Geometry of Large Language Models](https://proceedings.mlr.press/v235/park24c.html)

**ICML 2024** · Park et al.

The paper connects the geometry of concepts with the ability to read and influence them.

<img src="figures/papers/representations-01.png" width="798" alt="Two spheres depict how the geometry of concept directions changes under the proposed causal inner product.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v235/main/assets/park24c/park24c.pdf#page=2 -->

---

<a id="representations-02"></a>

#### [Not All Language Model Features Are One-Dimensionally Linear](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d3221cdb27e49d9c1cd35ad254feccfe-Abstract-Conference.html)

**ICLR 2025** · Engels et al.

Weekdays and months form circles that some models use to answer calendar questions.

<img src="figures/papers/representations-02.png" width="798" alt="Three colored scatterplots show cyclic representations of weekdays, months, and years in GPT-2 activations.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/d3221cdb27e49d9c1cd35ad254feccfe-Paper-Conference.pdf#page=2 -->

---

<a id="representations-03"></a>

#### [Sparse Autoencoders Find Highly Interpretable Features in Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html)

**ICLR 2024** · Huben et al.

Sparse features reveal recurring contexts that are difficult to recognize in individual neurons.

<img src="figures/papers/representations-03.png" width="798" alt="A diagram follows language-model activations through a sparse autoencoder to a dictionary illustrated with sample feature meanings.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/file/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Paper-Conference.pdf#page=2 -->

---

<a id="representations-04"></a>

#### [Revising and Falsifying Sparse Autoencoder Feature Explanations](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5b6ce2529a79862a2d8ac57ac0e01d90-Abstract-Conference.html)

**NeurIPS 2025** · Ma et al.

Seemingly coherent feature descriptions often include examples in which the feature stays silent.

<img src="figures/papers/representations-04.png" width="798" alt="Three panels illustrate structured feature descriptions, revision of candidate explanations, and retrieval of similar test sentences.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2025/file/5b6ce2529a79862a2d8ac57ac0e01d90-Paper-Conference.pdf#page=2 -->

---

<a id="representations-05"></a>

#### [SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability](https://proceedings.mlr.press/v267/karvonen25a.html)

**ICML 2025** · Karvonen et al.

The benchmark compares how well different feature dictionaries separate concepts and support downstream tasks.

<img src="figures/papers/representations-05.png" width="798" alt="The SAEBench overview groups its evaluations into concept detection, interpretability, reconstruction, and feature disentanglement.">

<sub>Figure 1 · PDF p. 3.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/karvonen25a/karvonen25a.pdf#page=3 -->

---

<a id="representations-06"></a>

#### [Are Sparse Autoencoders Useful? A Case Study in Sparse Probing](https://proceedings.mlr.press/v267/kantamneni25a.html)

**ICML 2025** · Kantamneni et al.

Sparse features offer inconsistent gains when labeled examples are scarce, imbalanced or noisy.

<img src="figures/papers/representations-06.png" width="798" alt="Paired bars compare logistic regression and sparse-feature probes under standard conditions and several data challenges.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/kantamneni25a/kantamneni25a.pdf#page=1 -->

---

### Circuits and interventions

These papers examine which internal components shape a prediction, how precisely behavior can be changed, and what model audits detect.

<a id="circuits-01"></a>

#### [Towards Best Practices of Activation Patching in Language Models: Metrics and Methods](https://proceedings.iclr.cc/paper_files/paper/2024/hash/06a52a54c8ee03cd86771136bc91eb1f-Abstract-Conference.html)

**ICLR 2024** · Zhang and Nanda

The components identified as important can change with the choice of evaluation.

<img src="figures/papers/circuits-01.png" width="798" alt="A clean state is transferred between two model runs, followed by a heatmap of the effects of patching individual attention heads.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/file/06a52a54c8ee03cd86771136bc91eb1f-Paper-Conference.pdf#page=2 -->

---

<a id="circuits-02"></a>

#### [Finding Transformer Circuits With Edge Pruning](https://proceedings.neurips.cc/paper_files/paper/2024/hash/20fdaf67581e6d7157376d1ed584040a-Abstract-Conference.html)

**NeurIPS 2024** · Bhaskar et al.

Small sets of connections can reproduce specific behaviors of a much larger model.

<img src="figures/papers/circuits-02.png" width="798" alt="Three transformer diagrams show how masking connections yields a sparse circuit that preserves selected predictions.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2024/file/20fdaf67581e6d7157376d1ed584040a-Paper-Conference.pdf#page=2 -->

---

<a id="circuits-03"></a>

#### [Scaling Sparse Feature Circuits For Studying In-Context Learning](https://proceedings.mlr.press/v267/kharlapenko25a.html)

**ICML 2025** · Kharlapenko et al.

Some features recognize a task from examples, while others help carry it out.

<img src="figures/papers/circuits-03.png" width="798" alt="An antonym example links features detecting earlier demonstrations to features that execute the task and predict the final word.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/kharlapenko25a/kharlapenko25a.pdf#page=2 -->

---

<a id="circuits-04"></a>

#### [Steering Llama 2 via Contrastive Activation Addition](https://aclanthology.org/2024.acl-long.828/)

**ACL 2024** · Rimsky et al.

The study tracks how consistently targeted conversational behaviors can be changed in Llama 2.

<img src="figures/papers/circuits-04.png" width="346" alt="Two diagrams illustrate estimating a steering direction from contrasting responses and applying it while Llama 2 generates an answer.">

<sub>Figure 1 · PDF p. 1.</sub>
<!-- Figure source: https://aclanthology.org/2024.acl-long.828.pdf#page=1 -->

---

<a id="circuits-05"></a>

#### [Analysing the Generalisation and Reliability of Steering Vectors](https://proceedings.neurips.cc/paper_files/paper/2024/hash/fb3ad59a84799bfb8d700e56d19c231b-Abstract.html)

**NeurIPS 2024** · Tan et al.

The same steering direction can produce markedly different effects across prompts.

<img src="figures/papers/circuits-05.png" width="798" alt="Distributions across prompts show how steering strength and the share of examples steered in reverse vary by behavioral dataset.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2024/file/fb3ad59a84799bfb8d700e56d19c231b-Paper-Conference.pdf#page=2 -->

---

<a id="circuits-06"></a>

#### [AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models](https://proceedings.iclr.cc/paper_files/paper/2025/hash/29c8c615b3187ee995029284702d3f43-Abstract-Conference.html)

**ICLR 2025** · Fang et al.

The paper examines how factual updates can coexist with knowledge a model should retain.

<img src="figures/papers/circuits-06.png" width="531" alt="A comparison of standard factual edits and AlphaEdit shows their effects on representations and example outputs of the edited model.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/file/29c8c615b3187ee995029284702d3f43-Paper-Conference.pdf#page=2 -->

---

<a id="circuits-07"></a>

#### [Detecting Strategic Deception with Linear Probes](https://proceedings.mlr.press/v267/goldowsky-dill25a.html)

**ICML 2025** · Goldowsky-Dill et al.

Signals learned from simple role-play can reveal deceptive behavior in selected decision scenarios.

<img src="figures/papers/circuits-07.png" width="798" alt="A diagram follows contrasting training responses through an activation probe to honesty and deception judgments on evaluation responses.">

<sub>Figure 1 · PDF p. 2.</sub>
<!-- Figure source: https://raw.githubusercontent.com/mlresearch/v267/main/assets/goldowsky-dill25a/goldowsky-dill25a.pdf#page=2 -->

[Back to contents](#contents)

The three flowcharts are original reading guides. The individual entries identify each figure and its source. The layout draws on the [Compositional Visual Reasoning Survey](https://github.com/pokerme7777/Compositional-Visual-Reasoning-Survey/blob/main/README.md).
