# Chain-of-Thought Reasoning in Large Language Models

![Survey map highlighting two papers per topic across three directions. The reasoning strategies branch covers prompting, adaptive inference, and verification. The decision reliability branch covers trace faithfulness, abstention, and human or model judgments. The model internals branch covers latent reasoning, representations, and circuits.](figures/survey-overview.svg)

This survey groups **58 papers** on chain-of-thought (CoT) reasoning into nine topics. The map highlights two papers per topic. Browse the full collection by topic below or use the [title index](catalog/README.md).

## Contents

| Direction | Topics | Papers |
| --- | --- | ---: |
| [Reasoning strategies](#reasoning-strategies) | [Prompting and decomposition](#prompting-and-decomposition) · [Adaptive inference](#adaptive-inference) · [Verification and selection](#verification-and-selection) | 19 |
| [Decision reliability](#decision-reliability) | [Trace faithfulness](#trace-faithfulness) · [Uncertainty and abstention](#uncertainty-and-abstention) · [Judges and human decisions](#judges-and-human-decisions) | 20 |
| [Model internals](#model-internals) | [Latent reasoning](#latent-reasoning) · [Learned representations](#learned-representations) · [Circuits and interventions](#circuits-and-interventions) | 19 |

## Reasoning strategies

![Reasoning strategies reading flowchart. The three paths cover prompting and decomposition, adaptive inference, and verification and selection. Each path lists its representative papers.](figures/reasoning-strategies.svg)

[Prompting and decomposition](#prompting-and-decomposition) · [Adaptive inference](#adaptive-inference) · [Verification and selection](#verification-and-selection)

[View paper figures in the illustrated reasoning strategies chapter](survey/reasoning-strategies.md)

### Prompting and decomposition

These papers ask which tasks benefit from written reasoning and how dividing a question into parts changes the answer.

<a id="prompting-01"></a>

#### [To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ead542f13a38179d1b55b88610f959a1-Abstract-Conference.html)

**ICLR 2025** · Zayne Sprague et al.

Across benchmarks, step-by-step answers show their clearest advantage on problems involving symbolic operations.

---

<a id="prompting-02"></a>

#### [Mind Your Step (by Step): Chain-of-Thought can Reduce Performance on Tasks where Thinking Makes Humans Worse](https://proceedings.mlr.press/v267/liu25t.html)

**ICML 2025** · Ryan Liu et al.

Verbal reasoning can hurt performance on artificial grammar learning, face recognition, and classification with exceptions.

---

<a id="prompting-03"></a>

#### [Chain of Thought Empowers Transformers to Solve Inherently Serial Problems](https://proceedings.iclr.cc/paper_files/paper/2024/hash/3309b4112c9f04a993f2bbdd0274bba1-Abstract-Conference.html)

**ICLR 2024** · Zhiyuan Li et al.

Tasks such as permutation composition illustrate when carrying a result into the next step matters.

---

<a id="prompting-04"></a>

#### [How does Chain of Thought decompose complex tasks?](https://proceedings.mlr.press/v306/nadgir26a.html)

**ICML 2026** · Amrut Nadgir et al.

Dividing a choice into simpler decisions helps only up to a task-dependent depth.

---

<a id="prompting-05"></a>

#### [SELF-DISCOVER: Large Language Models Self-Compose Reasoning Structures](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e41efb03e20ca3c231940a3c6917ef6f-Abstract.html)

**NeurIPS 2024** · Pei Zhou et al.

Reasoning structures tailored to a task can transfer across problems and model families.

---

<a id="prompting-06"></a>

#### [DeLLMa: Decision Making Under Uncertainty with Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6cd3ac24cdb789beeaa9f7145670fcae-Abstract-Conference.html)

**ICLR 2025** · Ollie Liu et al.

DeLLMa compares possible actions under uncertain conditions in historical farming and investment scenarios.

---

<a id="prompting-07"></a>

#### [Decomposed Prompting Does Not Fix Knowledge Gaps, But Helps Models Say “I Don’t Know”](https://aclanthology.org/2026.findings-acl.1829/)

**Findings of ACL 2026** · Dhruv Madhwal et al.

On closed-book questions, disagreements across prompts can flag answers a model should withhold.

---

### Adaptive inference

These papers examine how much effort a model spends on a question and when extra deliberation improves its answer.

<a id="adaptive-compute-01"></a>

#### [Do NOT Think That Much for 2+3=? On the Overthinking of Long Reasoning Models](https://proceedings.mlr.press/v267/chen25bx.html)

**ICML 2025** · Xingyu Chen et al.

On simple questions, long responses often revisit a solution the model already found.

---

<a id="adaptive-compute-02"></a>

#### [When More is Less: Understanding Chain-of-Thought Length in LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ce916251b4fe04f54f99c8d304d68877-Abstract-Conference.html)

**ICLR 2026** · Yuyang Wu et al.

Harder tasks and more capable models can have different optimal reasoning lengths.

---

<a id="adaptive-compute-03"></a>

#### [s1: Simple test-time scaling](https://aclanthology.org/2025.emnlp-main.1025/)

**EMNLP 2025** · Niklas Muennighoff et al.

Additional thinking time can improve performance on competition mathematics.

---

<a id="adaptive-compute-04"></a>

#### [Thinkless: LLM Learns When to Think](https://proceedings.neurips.cc/paper_files/paper/2025/hash/de2ad3ed44ee4e675b3be42aa0b615d0-Abstract-Conference.html)

**NeurIPS 2025** · Gongfan Fang et al.

Selective deliberation reduces how often models need long responses on mathematics benchmarks.

---

<a id="adaptive-compute-05"></a>

#### [Dynamic Early Exit in Reasoning Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8df90a1440ce782d1f5607b7a38f2531-Abstract-Conference.html)

**ICLR 2026** · Chenxu Yang et al.

Models often reach reliable answers well before finishing their generated traces.

---

<a id="adaptive-compute-06"></a>

#### [Conformal Thinking: Risk Control for Reasoning on a Compute Budget](https://proceedings.mlr.press/v306/wang26hd.html)

**ICML 2026** · Xi Wang et al.

Stopping early balances computation saved against the risk of abandoning a solvable problem.

---

### Verification and selection

These papers study how language models check reasoning steps, correct previous attempts, and choose between competing answers.

<a id="verification-01"></a>

#### [Let's Verify Step by Step](https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html)

**ICLR 2024** · Lightman et al.

Human judgments of intermediate steps improved the selection of mathematical solutions.

---

<a id="verification-02"></a>

#### [Math-Shepherd: Verify and Reinforce LLMs Step-by-step without Human Annotations](https://aclanthology.org/2024.acl-long.510/)

**ACL 2024** · Wang et al.

Math-Shepherd uses the outcomes of completed solutions to assess individual math steps without human annotations.

---

<a id="verification-03"></a>

#### [ProcessBench: Identifying Process Errors in Mathematical Reasoning](https://aclanthology.org/2025.acl-long.50/)

**ACL 2025** · Zheng et al.

ProcessBench tests whether a model can locate the first error in a worked math solution or recognize that every step is correct.

---

<a id="verification-04"></a>

#### [Training Language Models to Self-Correct via Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/871ac99fdc5282d0301934d23945ebaa-Abstract-Conference.html)

**ICLR 2025** · Kumar et al.

The authors study whether a model can learn from its own attempts to correct math and coding errors.

---

<a id="verification-05"></a>

#### [ROC-n-reroll: How verifier imperfection affects test-time scaling](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f4d943fad13060f97dee47e5200367a8-Abstract-Conference.html)

**ICLR 2026** · Dorner et al.

The authors show how a verifier’s errors can limit the value of generating more candidate solutions.

---

<a id="verification-06"></a>

#### [Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html)

**NeurIPS 2025** · Choi et al.

Voting accounted for most of the gains attributed to debate on the benchmarks studied.

[Back to contents](#contents)

## Decision reliability

![Decision reliability reading flowchart. The three paths cover trace faithfulness, uncertainty and abstention, and judges and human decisions. Each path lists its representative papers.](figures/decision-reliability.svg)

[Trace faithfulness](#trace-faithfulness) · [Uncertainty and abstention](#uncertainty-and-abstention) · [Judges and human decisions](#judges-and-human-decisions)

[View paper figures in the illustrated decision reliability chapter](survey/decision-reliability.md)

### Trace faithfulness

These papers study how closely written explanations reflect what shapes an answer and what an observer can learn from them.

<a id="faithfulness-01"></a>

#### [Do Models Explain Themselves? Counterfactual Simulatability of Natural Language Explanations](https://proceedings.mlr.press/v235/chen24bl.html)

**ICML 2024** · Yanda Chen et al.

Even a plausible explanation can mislead readers about how a model will answer related questions.

---

<a id="faithfulness-02"></a>

#### [Walk the Talk? Measuring the Faithfulness of Large Language Model Explanations](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b5ec50eb177908f21f78ed0d76ed525c-Abstract-Conference.html)

**ICLR 2025** · Katie Matton et al.

Models can omit influential social cues and misstate the importance of medical evidence.

---

<a id="faithfulness-03"></a>

#### [Thought Branches: Interpreting LLM Reasoning Requires Resampling](https://arxiv.org/abs/2510.27484)

**ICLR 2026** · Uzay Macar et al.

Some planning statements strongly influence how the rest of a reasoning trace unfolds.

---

<a id="faithfulness-04"></a>

#### [Measuring Chain of Thought Faithfulness by Unlearning Reasoning Steps](https://aclanthology.org/2025.emnlp-main.504/)

**EMNLP 2025** · Martin Tutek et al.

The paper asks whether knowledge mentioned in a step actually supports the model’s prediction.

---

<a id="faithfulness-05"></a>

#### [Making Reasoning Matter: Measuring and Improving Faithfulness of Chain-of-Thought Reasoning](https://aclanthology.org/2024.findings-emnlp.882/)

**Findings of EMNLP 2024** · Debjit Paul et al.

Training can strengthen the connection between intermediate conclusions and the answers that follow.

---

<a id="faithfulness-06"></a>

#### [Faithfulness Metrics Don't Measure Faithfulness: A Meta-Evaluation with Ground Truth](https://arxiv.org/abs/2605.25052)

**NeurIPS 2026** · Yoav Gur-Arieh et al.

BonaFide finds that common faithfulness measures struggle to evaluate both individual steps and complete traces.

---

<a id="faithfulness-07"></a>

#### [Monitoring Monitorability](https://proceedings.mlr.press/v306/guan26h.html)

**ICML 2026** · Melody Y. Guan et al.

Observers can often detect behavior from a reasoning trace that they would miss from actions alone.

---

### Uncertainty and abstention

These papers ask how reliably language models recognize uncertainty, communicate confidence, and withhold answers.

<a id="uncertainty-01"></a>

#### [Detecting hallucinations in large language models using semantic entropy](https://www.nature.com/articles/s41586-024-07421-0)

**Nature 2024** · Farquhar et al.

Disagreement in meaning across repeated answers can reveal a particular kind of factual error.

---

<a id="uncertainty-02"></a>

#### [Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6733cf15e10e2cd1d59af033c3bb8507-Abstract-Conference.html)

**ICLR 2024** · Xiong et al.

Models often overstate the likelihood that their own answers are correct.

---

<a id="uncertainty-03"></a>

#### [Linguistic Calibration of Long-Form Generations](https://proceedings.mlr.press/v235/band24a.html)

**ICML 2024** · Band et al.

Long-form explanations can help readers put more accurate probabilities on related claims.

---

<a id="uncertainty-04"></a>

#### [Beyond Binary Rewards: Training LMs to Reason About Their Uncertainty](https://proceedings.iclr.cc/paper_files/paper/2026/hash/615675cc6e94ddb1a783904fb178b5f6-Abstract-Conference.html)

**ICLR 2026** · Damani et al.

Reasoning models can learn to express confidence more accurately while preserving answer quality.

---

<a id="uncertainty-05"></a>

#### [Conformal Language Modeling](https://proceedings.iclr.cc/paper_files/paper/2024/hash/31421b112e5f7faf4fc577b74e45dab2-Abstract-Conference.html)

**ICLR 2024** · Quach et al.

The authors study how to assemble a set of generated responses that includes an acceptable answer with a specified probability.

---

<a id="uncertainty-06"></a>

#### [AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fb122bfc3f0127a94ded048b5b03496f-Abstract-Datasets_and_Benchmarks_Track.html)

**NeurIPS 2025, Datasets and Benchmarks** · Kirichenko et al.

Reasoning models struggle to withhold answers to questions with missing information or false premises.

---

### Judges and human decisions

These studies examine how model judges compare responses, agents work with users, and people use AI advice.

<a id="judges-and-decisions-01"></a>

#### [JudgeBench: A Benchmark for Evaluating LLM-Based Judges](https://proceedings.iclr.cc/paper_files/paper/2025/hash/9e720fce64f91114c49cfd640d821da3-Abstract-Conference.html)

**ICLR 2025** · Tan et al.

JudgeBench tests whether model judges can distinguish correct responses from plausible errors on difficult questions.

---

<a id="judges-and-decisions-02"></a>

#### [Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge](https://aclanthology.org/2025.ijcnlp-long.18/)

**IJCNLP-AACL 2025** · Shi et al.

The order of candidate answers can change a model judge’s verdict.

---

<a id="judges-and-decisions-03"></a>

#### [Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models](https://doi.org/10.1093/jla/laae003)

**Journal of Legal Analysis 2024** · Dahl et al.

The authors document factual errors in model answers about cases from different levels of the US federal judiciary.

---

<a id="judges-and-decisions-04"></a>

#### [τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment](https://proceedings.mlr.press/v306/barres26a.html)

**ICML 2026** · Barres et al.

This benchmark evaluates conversational agents on service tasks that require both the agent and the user to act.

---

<a id="judges-and-decisions-05"></a>

#### [Fostering Appropriate Reliance on Large Language Models: The Role of Explanations, Sources, and Inconsistencies](https://arxiv.org/abs/2502.08554)

**CHI 2025** · Kim et al.

A user study tests how explanations, cited sources, and inconsistencies affect readers’ willingness to rely on model answers.

---

<a id="judges-and-decisions-06"></a>

#### [Large Language Model Influence on Diagnostic Reasoning: A Randomized Clinical Trial](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2825395)

**JAMA Network Open 2024** · Goh et al.

Access to GPT-4 yielded no clear improvement in physicians’ diagnostic reasoning on written cases.

---

<a id="judges-and-decisions-07"></a>

#### [GPT-4 assistance for improvement of physician performance on patient care tasks: a randomized controlled trial](https://www.nature.com/articles/s41591-024-03456-y)

**Nature Medicine 2025** · Goh et al.

Physicians using GPT-4 scored higher on simulated patient management tasks and spent longer per case.

[Back to contents](#contents)

## Model internals

![Model internals reading flowchart. The three paths cover latent reasoning, learned representations, and circuits and interventions. Each path lists its representative papers.](figures/model-internals.svg)

[Latent reasoning](#latent-reasoning) · [Learned representations](#learned-representations) · [Circuits and interventions](#circuits-and-interventions)

[View paper figures in the illustrated model internals chapter](survey/model-internals.md)

### Latent reasoning

These papers ask when an answer takes shape inside a model and whether the written explanation reflects that process.

<a id="internal-reasoning-01"></a>

#### [Do Large Language Models Perform Latent Multi-Hop Reasoning without Exploiting Shortcuts?](https://aclanthology.org/2025.findings-acl.205/)

**Findings of ACL 2025** · Yang et al.

Composing two known facts proves much easier for some kinds of intermediate information than for others.

---

<a id="internal-reasoning-02"></a>

#### [Arithmetic Without Algorithms: Language Models Solve Math with a Bag of Heuristics](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8c5f30296296d2ae402ebbd09aaa9c12-Abstract-Conference.html)

**ICLR 2025** · Nikankin et al.

Several language models answer basic arithmetic questions by combining simple numerical patterns.

---

<a id="internal-reasoning-03"></a>

#### [Reasoning Theater: Disentangling Model Beliefs from Chain-of-Thought](https://proceedings.mlr.press/v306/boppana26a.html)

**ICML 2026** · Boppana et al.

On easy recall questions, the eventual answer often becomes readable before the written explanation reveals it.

---

<a id="internal-reasoning-04"></a>

#### [LLMs Faithfully and Iteratively Compute Answers During CoT: A Systematic Analysis With Multi-step Arithmetics](https://aclanthology.org/2026.findings-eacl.59/)

**Findings of EACL 2026** · Kudo et al.

On controlled arithmetic tasks, intermediate answers emerge as the model writes its reasoning.

---

<a id="internal-reasoning-05"></a>

#### [Internal Planning in Language Models: Characterizing Horizon and Branch Awareness](https://proceedings.iclr.cc/paper_files/paper/2026/hash/da004051ce3fb70898f12395fc0c1fc3-Abstract-Conference.html)

**ICLR 2026** · Ustaomeroglu et al.

Models can retain evidence of valid continuations they ultimately leave unexplored.

---

<a id="internal-reasoning-06"></a>

#### [Training Large Language Models to Reason in a Continuous Latent Space](https://arxiv.org/abs/2412.06769v4)

**COLM 2025** · Hao et al.

Continuous hidden states can preserve several candidate paths on logical search tasks.

---

### Learned representations

This chapter covers how concepts appear in model activations, how researchers describe them, and how well the descriptions hold up.

<a id="representations-01"></a>

#### [The Linear Representation Hypothesis and the Geometry of Large Language Models](https://proceedings.mlr.press/v235/park24c.html)

**ICML 2024** · Park et al.

The paper connects the geometry of concepts with the ability to read and influence them.

---

<a id="representations-02"></a>

#### [Not All Language Model Features Are One-Dimensionally Linear](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d3221cdb27e49d9c1cd35ad254feccfe-Abstract-Conference.html)

**ICLR 2025** · Engels et al.

Weekdays and months form circles that some models use to answer calendar questions.

---

<a id="representations-03"></a>

#### [Sparse Autoencoders Find Highly Interpretable Features in Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html)

**ICLR 2024** · Huben et al.

Sparse features reveal recurring contexts that are difficult to recognize in individual neurons.

---

<a id="representations-04"></a>

#### [Revising and Falsifying Sparse Autoencoder Feature Explanations](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5b6ce2529a79862a2d8ac57ac0e01d90-Abstract-Conference.html)

**NeurIPS 2025** · Ma et al.

Seemingly coherent feature descriptions often include examples in which the feature stays silent.

---

<a id="representations-05"></a>

#### [SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability](https://proceedings.mlr.press/v267/karvonen25a.html)

**ICML 2025** · Karvonen et al.

The benchmark compares how well different feature dictionaries separate concepts and support downstream tasks.

---

<a id="representations-06"></a>

#### [Are Sparse Autoencoders Useful? A Case Study in Sparse Probing](https://proceedings.mlr.press/v267/kantamneni25a.html)

**ICML 2025** · Kantamneni et al.

Sparse features offer inconsistent gains when labeled examples are scarce, imbalanced or noisy.

---

### Circuits and interventions

These papers examine which internal components shape a prediction, how precisely behavior can be changed, and what model audits detect.

<a id="circuits-01"></a>

#### [Towards Best Practices of Activation Patching in Language Models: Metrics and Methods](https://proceedings.iclr.cc/paper_files/paper/2024/hash/06a52a54c8ee03cd86771136bc91eb1f-Abstract-Conference.html)

**ICLR 2024** · Zhang and Nanda

The components identified as important can change with the choice of evaluation.

---

<a id="circuits-02"></a>

#### [Finding Transformer Circuits With Edge Pruning](https://proceedings.neurips.cc/paper_files/paper/2024/hash/20fdaf67581e6d7157376d1ed584040a-Abstract-Conference.html)

**NeurIPS 2024** · Bhaskar et al.

Small sets of connections can reproduce specific behaviors of a much larger model.

---

<a id="circuits-03"></a>

#### [Scaling Sparse Feature Circuits For Studying In-Context Learning](https://proceedings.mlr.press/v267/kharlapenko25a.html)

**ICML 2025** · Kharlapenko et al.

Some features recognize a task from examples, while others help carry it out.

---

<a id="circuits-04"></a>

#### [Steering Llama 2 via Contrastive Activation Addition](https://aclanthology.org/2024.acl-long.828/)

**ACL 2024** · Rimsky et al.

The study tracks how consistently targeted conversational behaviors can be changed in Llama 2.

---

<a id="circuits-05"></a>

#### [Analysing the Generalisation and Reliability of Steering Vectors](https://proceedings.neurips.cc/paper_files/paper/2024/hash/fb3ad59a84799bfb8d700e56d19c231b-Abstract.html)

**NeurIPS 2024** · Tan et al.

The same steering direction can produce markedly different effects across prompts.

---

<a id="circuits-06"></a>

#### [AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models](https://proceedings.iclr.cc/paper_files/paper/2025/hash/29c8c615b3187ee995029284702d3f43-Abstract-Conference.html)

**ICLR 2025** · Fang et al.

The paper examines how factual updates can coexist with knowledge a model should retain.

---

<a id="circuits-07"></a>

#### [Detecting Strategic Deception with Linear Probes](https://proceedings.mlr.press/v267/goldowsky-dill25a.html)

**ICML 2025** · Goldowsky-Dill et al.

Signals learned from simple role-play can reveal deceptive behavior in selected decision scenarios.

[Back to contents](#contents)

The survey map and three direction diagrams are original illustrations. The illustrated chapters credit each figure to its source paper. The layout draws on the [Compositional Visual Reasoning Survey](https://github.com/pokerme7777/Compositional-Visual-Reasoning-Survey/blob/main/README.md).
