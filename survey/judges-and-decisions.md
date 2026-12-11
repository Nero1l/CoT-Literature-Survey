# Model judges and decisions in practice

Who makes the final decision determines what an evaluation can establish. A judge can choose between two written answers, an agent can change a shared environment, and a person can consult an assistant before acting. Their corresponding outcomes are a correct preference, a completed task, and the quality of the person's decision.

## Testing a model that grades other models

### JudgeBench: A Benchmark for Evaluating LLM-Based Judges

Tan and colleagues turn difficult knowledge, reasoning, math, and coding questions into pairs of candidate responses with an objectively checkable preference. A judge must identify the correct response even when the error in its competitor is subtle. Several strong judges scored close to chance, making this a demanding test of correctness judgments on deliberately difficult pairs. [Tan et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/9e720fce64f91114c49cfd640d821da3-Abstract-Conference.html)

### Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge

Shi and colleagues repeat judgments and change the order of the same candidate answers. Comparing repeated and reordered decisions separates ordinary variability from systematic preference for a position. Across 15 judges, the effect varied with the judge, the task, and the quality gap between candidates. [Shi et al. · IJCNLP-AACL 2025](https://aclanthology.org/2025.ijcnlp-long.18/)

## Checking legal knowledge and interactive actions

### Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models

Dahl and colleagues sample decisions from all three levels of the US federal judiciary and pose questions with checkable answers, such as which judge wrote an opinion or which precedent it cites. The authors compare responses from four models against court records and examine variation by court and case. Even direct questions about randomly selected cases produced frequent fabrications, and models sometimes accepted a question's incorrect premise. [Dahl et al. · Journal of Legal Analysis 2024](https://doi.org/10.1093/jla/laae003)

### τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment

Barres and colleagues build a simulated telecom environment in which both a service agent and its user can change the shared state through tools. Programmatically composed tasks have verifiable outcomes, so the same setup can test an agent acting alone or guiding a simulated user through steps only that user can perform. Success fell under shared control, exposing communication and coordination demands that single-agent tests miss. [Barres et al. · ICML 2026](https://proceedings.mlr.press/v306/barres26a.html)

## Measuring decisions people make with assistance

### Fostering Appropriate Reliance on Large Language Models: The Role of Explanations, Sources, and Inconsistencies

Kim and colleagues used a think-aloud study to identify visible features of an answer that people use to decide whether to trust it. A preregistered experiment with 308 participants then varied those features on objective questions. Explanations increased reliance on both correct and incorrect answers. Providing sources or showing an inconsistency reduced reliance on incorrect answers in the tested interface. [Kim et al. · CHI 2025](https://doi.org/10.1145/3706598.3714020)

### Large Language Model Influence on Diagnostic Reasoning: A Randomized Clinical Trial

Goh and colleagues randomly assigned 50 physicians solving written diagnostic cases to conventional resources with or without GPT-4 access. Blinded graders assessed the reasoning behind their diagnoses. The estimated difference was 2 percentage points, with a 95% confidence interval from −4 to 8. GPT-4 scored higher when tested alone, showing how the model-only score and the effect of giving clinicians access can diverge on the same cases. [Goh et al. · JAMA Network Open 2024](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2825395)

### GPT-4 assistance for improvement of physician performance on patient care tasks: a randomized controlled trial

Goh and colleagues randomized 92 physicians to work through five simulated management cases, which asked about decisions such as which tests to order and how to balance treatment options. Physicians with GPT-4 access scored an estimated 6.5 percentage points higher on the expert rubric and spent about two additional minutes per case. Compared with the diagnostic-reasoning trial above, this experiment illustrates how the measured benefit can differ with the task and its scoring criteria. Both trials measured responses to vignettes. [Goh et al. · Nature Medicine 2025](https://www.nature.com/articles/s41591-024-03456-y)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/judges-and-decisions.md)
