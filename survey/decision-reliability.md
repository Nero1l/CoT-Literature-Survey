# Decision reliability

[Survey home](../README.md) · [All 58 papers](../catalog/README.md)

![Decision reliability reading flowchart. The three paths cover trace faithfulness, uncertainty and abstention, and judges and human decisions. Each path lists its representative papers.](../figures/decision-reliability.svg)

[Trace faithfulness](#trace-faithfulness) · [Uncertainty and abstention](#uncertainty-and-abstention) · [Judges and human decisions](#judges-and-human-decisions)

## Trace faithfulness

These papers study how closely written explanations reflect what shapes an answer and what an observer can learn from them.

<a id="faithfulness-01"></a>

### [Do Models Explain Themselves? Counterfactual Simulatability of Natural Language Explanations](https://proceedings.mlr.press/v235/chen24bl.html)

**ICML 2024** · Yanda Chen et al.

Even a plausible explanation can mislead readers about how a model will answer related questions.

<img src="../figures/papers/faithfulness-01.png" width="708" alt="A sandwich question and a follow-up about pork illustrate how a model’s explanation can mislead a reader about its next answer.">

<sub>Figure 1 · Chen et al., ICML 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.mlr.press/v235/chen24bl.html -->

---

<a id="faithfulness-02"></a>

### [Walk the Talk? Measuring the Faithfulness of Large Language Model Explanations](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b5ec50eb177908f21f78ed0d76ed525c-Abstract-Conference.html)

**ICLR 2025** · Katie Matton et al.

Models can omit influential social cues and misstate the importance of medical evidence.

<img src="../figures/papers/faithfulness-02.png" width="798" alt="Three scatterplots compare explanation-implied effects with measured causal effects of concepts in the BBQ benchmark.">

<sub>Figure 1 · Matton et al., ICLR 2025 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/hash/b5ec50eb177908f21f78ed0d76ed525c-Abstract-Conference.html -->

---

<a id="faithfulness-03"></a>

### [Thought Branches: Interpreting LLM Reasoning Requires Resampling](https://arxiv.org/abs/2510.27484)

**ICLR 2026** · Uzay Macar et al.

Some planning statements strongly influence how the rest of a reasoning trace unfolds.

<img src="../figures/papers/faithfulness-03.png" width="798" alt="A branching tree of resampled continuations shows how alternative planning statements change the distribution of subsequent behavior.">

<sub>Figure 1 · arXiv 2510.27484 · Macar et al., ICLR 2026 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://arxiv.org/abs/2510.27484 -->

---

<a id="faithfulness-04"></a>

### [Measuring Chain of Thought Faithfulness by Unlearning Reasoning Steps](https://aclanthology.org/2025.emnlp-main.504/)

**EMNLP 2025** · Martin Tutek et al.

The paper asks whether knowledge mentioned in a step actually supports the model’s prediction.

<img src="../figures/papers/faithfulness-04.png" width="730" alt="A worked example about a flooded pond compares answer probabilities before and after unlearning a reasoning step.">

<sub>Figure 1 · Tutek et al., EMNLP 2025 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://aclanthology.org/2025.emnlp-main.504/ -->

---

<a id="faithfulness-05"></a>

### [Making Reasoning Matter: Measuring and Improving Faithfulness of Chain-of-Thought Reasoning](https://aclanthology.org/2024.findings-emnlp.882/)

**Findings of EMNLP 2024** · Debjit Paul et al.

Training can strengthen the connection between intermediate conclusions and the answers that follow.

<img src="../figures/papers/faithfulness-05.png" width="739" alt="Two versions of a travel-risk rationale reverse an intermediate comparison while the model gives the same final answer.">

<sub>Figure 1 · Paul et al., Findings of EMNLP 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://aclanthology.org/2024.findings-emnlp.882/ -->

---

<a id="faithfulness-06"></a>

### [Faithfulness Metrics Don't Measure Faithfulness: A Meta-Evaluation with Ground Truth](https://arxiv.org/abs/2605.25052)

**NeurIPS 2026** · Yoav Gur-Arieh et al.

BonaFide finds that common faithfulness measures struggle to evaluate both individual steps and complete traces.

<img src="../figures/papers/faithfulness-06.png" width="798" alt="The BonaFide overview shows example tasks, annotated reasoning steps, and the resulting ground-truth trace labels.">

<sub>Figure 1 · arXiv 2605.25052 · Gur-Arieh et al., author preprint (2026) · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://arxiv.org/abs/2605.25052 -->

---

<a id="faithfulness-07"></a>

### [Monitoring Monitorability](https://proceedings.mlr.press/v306/guan26h.html)

**ICML 2026** · Melody Y. Guan et al.

Observers can often detect behavior from a reasoning trace that they would miss from actions alone.

<img src="../figures/papers/faithfulness-07.png" width="798" alt="Three panels compare monitorability by reasoning length, information available to the monitor, and model family.">

<sub>Figure 1 · Guan et al., ICML 2026 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.mlr.press/v306/guan26h.html -->

---

## Uncertainty and abstention

These papers ask how reliably language models recognize uncertainty, communicate confidence, and withhold answers.

<a id="uncertainty-01"></a>

### [Detecting hallucinations in large language models using semantic entropy](https://www.nature.com/articles/s41586-024-07421-0)

**Nature 2024** · Farquhar et al.

Disagreement in meaning across repeated answers can reveal a particular kind of factual error.

<img src="../figures/papers/uncertainty-01.png" width="730" alt="Examples about a location and a biography show how equivalent answers can be grouped by meaning to estimate uncertainty.">

<sub>Figure 1 · Farquhar et al., Nature 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://www.nature.com/articles/s41586-024-07421-0 -->

---

<a id="uncertainty-02"></a>

### [Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6733cf15e10e2cd1d59af033c3bb8507-Abstract-Conference.html)

**ICLR 2024** · Xiong et al.

Models often overstate the likelihood that their own answers are correct.

<img src="../figures/papers/uncertainty-02.png" width="798" alt="A flow diagram uses a prime-number question to illustrate the comparison of confidence estimates from multiple answers.">

<sub>Figure 1 · Xiong et al., ICLR 2024.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/hash/6733cf15e10e2cd1d59af033c3bb8507-Abstract-Conference.html -->

---

<a id="uncertainty-03"></a>

### [Linguistic Calibration of Long-Form Generations](https://proceedings.mlr.press/v235/band24a.html)

**ICML 2024** · Band et al.

Long-form explanations can help readers put more accurate probabilities on related claims.

<img src="../figures/papers/uncertainty-03.png" width="798" alt="A hypothetical clinical example contrasts the decisions a reader might make after a confident explanation or one that communicates uncertainty.">

<sub>Figure 1 · Band et al., ICML 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.mlr.press/v235/band24a.html -->

---

<a id="uncertainty-04"></a>

### [Beyond Binary Rewards: Training LMs to Reason About Their Uncertainty](https://proceedings.iclr.cc/paper_files/paper/2026/hash/615675cc6e94ddb1a783904fb178b5f6-Abstract-Conference.html)

**ICLR 2026** · Damani et al.

Reasoning models can learn to express confidence more accurately while preserving answer quality.

<img src="../figures/papers/uncertainty-04.png" width="798" alt="An example output appears beside plots of accuracy and calibration under different rewards on in-distribution and out-of-distribution tasks.">

<sub>Figure 1 · Damani et al., ICLR 2026 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2026/hash/615675cc6e94ddb1a783904fb178b5f6-Abstract-Conference.html -->

---

<a id="uncertainty-05"></a>

### [Conformal Language Modeling](https://proceedings.iclr.cc/paper_files/paper/2024/hash/31421b112e5f7faf4fc577b74e45dab2-Abstract-Conference.html)

**ICLR 2024** · Quach et al.

The authors study how to assemble a set of generated responses that includes an acceptable answer with a specified probability.

<img src="../figures/papers/uncertainty-05.png" width="798" alt="Nine plots show loss, excess samples, and output-set size across target risk levels for radiology reports, news summaries, and trivia questions.">

<sub>Figure 2 · Quach et al., ICLR 2024 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2024/hash/31421b112e5f7faf4fc577b74e45dab2-Abstract-Conference.html -->

---

<a id="uncertainty-06"></a>

### [AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fb122bfc3f0127a94ded048b5b03496f-Abstract-Datasets_and_Benchmarks_Track.html)

**NeurIPS 2025, Datasets and Benchmarks** · Kirichenko et al.

Reasoning models struggle to withhold answers to questions with missing information or false premises.

<img src="../figures/papers/uncertainty-06.png" width="798" alt="A taxonomy of unanswerable prompts and an example of abstention accompany a chart of abstention recall in two model families.">

<sub>Figure 1 · Kirichenko et al., NeurIPS 2025 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.neurips.cc/paper_files/paper/2025/hash/fb122bfc3f0127a94ded048b5b03496f-Abstract-Datasets_and_Benchmarks_Track.html -->

---

## Judges and human decisions

These studies examine how model judges compare responses, agents work with users, and people use AI advice.

<a id="judges-and-decisions-01"></a>

### [JudgeBench: A Benchmark for Evaluating LLM-Based Judges](https://proceedings.iclr.cc/paper_files/paper/2025/hash/9e720fce64f91114c49cfd640d821da3-Abstract-Conference.html)

**ICLR 2025** · Tan et al.

JudgeBench tests whether model judges can distinguish correct responses from plausible errors on difficult questions.

<img src="../figures/papers/judges-and-decisions-01.png" width="798" alt="A communications question illustrates the construction of graded answer pairs and their presentation to a judge in two orders.">

<sub>Figure 2 · Tan et al., ICLR 2025.</sub>
<!-- Figure source: https://proceedings.iclr.cc/paper_files/paper/2025/hash/9e720fce64f91114c49cfd640d821da3-Abstract-Conference.html -->

---

<a id="judges-and-decisions-02"></a>

### [Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge](https://aclanthology.org/2025.ijcnlp-long.18/)

**IJCNLP-AACL 2025** · Shi et al.

The order of candidate answers can change a model judge’s verdict.

<img src="../figures/papers/judges-and-decisions-02.png" width="798" alt="Diagrams show how swapping answer order or repeating a comparison exposes positional preferences in pairwise and listwise judges.">

<sub>Figure 1 · Shi et al., IJCNLP–AACL 2025 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://aclanthology.org/2025.ijcnlp-long.18/ -->

---

<a id="judges-and-decisions-03"></a>

### [Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models](https://doi.org/10.1093/jla/laae003)

**Journal of Legal Analysis 2024** · Dahl et al.

The authors document factual errors in model answers about cases from different levels of the US federal judiciary.

<img src="../figures/papers/judges-and-decisions-03.png" width="798" alt="Grouped bars compare mean legal hallucination rates for four models on low-, medium-, and high-complexity questions.">

<sub>Figure 1 · Dahl et al., Journal of Legal Analysis 2024 · <a href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a>.</sub>
<!-- Figure source: https://doi.org/10.1093/jla/laae003 -->

---

<a id="judges-and-decisions-04"></a>

### [τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment](https://proceedings.mlr.press/v306/barres26a.html)

**ICML 2026** · Barres et al.

This benchmark evaluates conversational agents on service tasks that require both the agent and the user to act.

<img src="../figures/papers/judges-and-decisions-04.png" width="798" alt="A telecom agent and a user each have tools that change different parts of a shared service environment.">

<sub>Figure 1 · Barres et al., ICML 2026 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://proceedings.mlr.press/v306/barres26a.html -->

---

<a id="judges-and-decisions-05"></a>

### [Fostering Appropriate Reliance on Large Language Models: The Role of Explanations, Sources, and Inconsistencies](https://arxiv.org/abs/2502.08554)

**CHI 2025** · Kim et al.

A user study tests how explanations, cited sources, and inconsistencies affect readers’ willingness to rely on model answers.

<img src="../figures/papers/judges-and-decisions-05.png" width="798" alt="A diagram links observations from the think-aloud study to the response features manipulated in the controlled experiment.">

<sub>Figure 1 · arXiv 2502.08554 · Kim et al., authors’ CHI 2025 preprint · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://arxiv.org/abs/2502.08554 -->

---

<a id="judges-and-decisions-06"></a>

### [Large Language Model Influence on Diagnostic Reasoning: A Randomized Clinical Trial](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2825395)

**JAMA Network Open 2024** · Goh et al.

Access to GPT-4 yielded no clear improvement in physicians’ diagnostic reasoning on written cases.

<img src="../figures/papers/judges-and-decisions-06.png" width="516" alt="Boxplots show diagnostic performance scores for GPT-4 alone, physicians using GPT-4, and physicians using conventional resources.">

<sub>eFigure 1, Supplement 2 · Goh et al., JAMA Network Open 2024 · <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11519755/">Article and supplement</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
<!-- Figure source: https://pmc.ncbi.nlm.nih.gov/articles/PMC11519755/ -->

---

<a id="judges-and-decisions-07"></a>

### [GPT-4 assistance for improvement of physician performance on patient care tasks: a randomized controlled trial](https://www.nature.com/articles/s41591-024-03456-y)

**Nature Medicine 2025** · Goh et al.

Physicians using GPT-4 scored higher on simulated patient management tasks and spent longer per case.

<img src="../figures/papers/judges-and-decisions-07.png" width="720" alt="Boxplots and individual observations show standardized management-reasoning scores for physicians using GPT-4 versus conventional resources.">

<sub>Figure 2 · Goh et al., medRxiv 2024 (preprint of the Nature Medicine 2025 trial) · <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11326321/#F2">Preprint figure</a> · <a href="https://creativecommons.org/licenses/by-nd/4.0/">CC BY-ND 4.0</a>.</sub>
<!-- Figure source: https://pmc.ncbi.nlm.nih.gov/articles/PMC11326321/#F2 -->

[Back to the survey](../README.md) · [Browse all paper titles](../catalog/README.md)
