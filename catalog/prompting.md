# Prompting and task decomposition

66 works, grouped by year and alphabetized within each year. [Read the featured papers](../survey/prompting.md) · [Browse all categories](README.md)

[2026 (41)](#2026) · [2025 (19)](#2025) · [2024 (6)](#2024)

## 2026

| Paper | Publication or source | Research focus |
| --- | --- | --- |
| [A Fano-Style Accuracy Upper Bound for LLM Single-Pass Reasoning in Multi-Hop QA](https://iclr.cc/virtual/2026/poster/10008414) | ICLR 2026 | Multi-hop questions can exceed what a model can resolve in a single pass. |
| [A Formal Comparison Between Chain of Thought and Latent Thought](https://proceedings.mlr.press/v306/xu26ar.html) | ICML 2026 | Textual and latent reasoning have different computational strengths. |
| [A Tight Hierarchy for Chain of Thought](https://neurips.cc/virtual/2026/poster/152637) | NeurIPS 2026 | Additional reasoning steps can strictly increase a transformer's computational capabilities. |
| [An Asymptotic Theory of Chain-of-Thought in In-Context Learning](https://neurips.cc/virtual/2026/poster/154777) | NeurIPS 2026 Spotlight | The best reasoning depth depends on pretraining data and available context. |
| [Benefits and Limitations of Communication in Multi-Agent Reasoning](https://iclr.cc/virtual/2026/poster/10011921) | ICLR 2026 | The value of communication among agents depends on the task and available bandwidth. |
| [Bounds of Chain-of-Thought Robustness: Reasoning Steps, Embed Norms, and Beyond](https://iclr.cc/virtual/2026/poster/10008458) | ICLR 2026 | The stability of a reasoning chain depends on input changes and chain length. |
| [Can Reasoning Help Large Language Models Capture Human Annotator Disagreement?](https://aclanthology.org/2026.eacl-long.3/) | EACL 2026 | Reasoning changes how well models reproduce disagreement among human annotators. |
| [Chain-of-Thought Hurts When the Answer Speaks for Itself](https://aclanthology.org/2026.findings-emnlp.1277/) | Findings of EMNLP 2026 | The benefit of intermediate reasoning depends on how much the answer itself reveals. |
| [Compositional Generalization from Learned Skills via CoT Training: A Theoretical and Structural Analysis for Reasoning](https://iclr.cc/virtual/2026/poster/10009144) | ICLR 2026 | Step supervision supports combining familiar skills in previously unseen ways. |
| [Decomposed Prompting Does Not Fix Knowledge Gaps, But Helps Models Say “I Don’t Know”](https://aclanthology.org/2026.findings-acl.1829/) | Findings of ACL 2026 | Disagreement across prompts helps identify questions a model should decline to answer. |
| [Demystifying Scientific Problem-Solving in LLMs by Probing Knowledge and Reasoning](https://proceedings.mlr.press/v306/li26dm.html) | ICML 2026 | Retrieving relevant facts can be a bottleneck in scientific problem solving. |
| [Does Chain-of-Thought Reasoning Help Mobile GUI Agents? An Empirical Study](https://aclanthology.org/2026.findings-acl.392/) | Findings of ACL 2026 | Explicit reasoning has mixed effects on agents using mobile interfaces. |
| [Does Reasoning Improve Seeing? Understanding When Vision-Language Models Benefit from Thinking](https://proceedings.mlr.press/v306/bi26d.html) | ICML 2026 | Visual questions differ in whether they benefit from extended reasoning. |
| [Does Reasoning Preserve Alignment? On the Trustworthiness of Large Reasoning Models](https://aclanthology.org/2026.findings-emnlp.1607/) | Findings of EMNLP 2026 | Post-training for reasoning can change safety, privacy, and robustness alongside mathematics performance. |
| [Does task decomposition improve automatic NLG evaluation?](https://aclanthology.org/2026.emnlp-main.447/) | EMNLP 2026 | Decomposing evaluation criteria alone offers limited benefit for judging generated text. |
| [Does Thinking Help Fairness? Reasoning Tokens Resolve Some Biases but Create More](https://aclanthology.org/2026.findings-emnlp.1466/) | Findings of EMNLP 2026 | Reasoning can introduce new demographic biases while resolving others. |
| [Effective Reasoning Chains Reduce Intrinsic Dimensionality](https://proceedings.mlr.press/v306/prasad26a.html) | ICML 2026 Spotlight | Useful reasoning strategies can reduce the model capacity required for a task. |
| [Empty Shelves or Lost Keys? Recall Is the Bottleneck for Parametric Factuality](https://proceedings.mlr.press/v306/calderon26a.html) | ICML 2026 | Failures to recall stored facts account for many factual errors. |
| [Evaluating Robustness of Reasoning Models on Parameterized Logical Problems](https://proceedings.mlr.press/v306/es-sebbani26a.html) | ICML 2026 Spotlight | Similar-looking logic problems can differ sharply in difficulty for reasoning models. |
| [How does Chain of Thought decompose complex tasks?](https://proceedings.mlr.press/v306/nadgir26a.html) | ICML 2026 | Splitting a large choice into smaller decisions can help until errors accumulate. |
| [LLA MADRS: Evaluating Open-Source LLMs on Real Clinical Interviews—To Reason or Not to Reason?](https://aclanthology.org/2026.tacl-1.71/) | TACL 2026 | Itemized scoring can improve model assessments of recorded clinical interviews. |
| [LongCoT: Benchmarking Long-Horizon Chain-of-Thought Reasoning](https://proceedings.mlr.press/v306/motwani26a.html) | ICML 2026 | Models struggle when many individually manageable steps must fit together. |
| [On the Thinking-Language Modeling Gap in Large Language Models](https://iclr.cc/virtual/2026/poster/10007678) | ICLR 2026 | Models can overlook information that a speaker leaves implicit. |
| [Outcome-Based RL Provably Leads Transformers to Reason, but Only With the Right Data](https://neurips.cc/virtual/2026/poster/151111) | NeurIPS 2026 | Learning a general reasoning strategy from final answers depends on the training examples. |
| [R-Horizon: How Far Can Your Large Reasoning Model Really Go in Breadth and Depth?](https://iclr.cc/virtual/2026/poster/10007149) | ICLR 2026 | Reasoning performance drops when questions contain many interdependent subproblems. |
| [Reasoning about Reasoning: BAPO Bounds on Chain-of-Thought Token Complexity in LLMs](https://proceedings.mlr.press/v306/tomlinson26a.html) | ICML 2026 | Some problems require reasoning length to grow with input size. |
| [Reasoning Models Are Test Exploiters: Rethinking Multiple Choice](https://proceedings.mlr.press/v306/raman26a.html) | ICML 2026 | Multiple-choice questions can overstate a reasoning model's free-response ability. |
| [Reasoning’s Razor: Reasoning Improves Accuracy but Hurts Recall at Critical Operating Points in Safety and Hallucination Detection](https://aclanthology.org/2026.eacl-long.190/) | EACL 2026 | Reasoning can improve overall detection accuracy while missing cases at low false-alarm rates. |
| [Rethinking Reasoning in Document Ranking: Why Chain-of-Thought Falls Short](https://iclr.cc/virtual/2026/poster/10006933) | ICLR 2026 | Written reasoning can hurt document ranking while increasing inference costs. |
| [Scaling Reasoning, Losing Control: Evaluating Instruction Following in Large Reasoning Models](https://aclanthology.org/2026.acl-long.1878/) | ACL 2026 | Mathematical reasoning ability and adherence to task constraints can diverge. |
| [Test-Time Scaling in Reasoning Models Is Not Effective for Knowledge-Intensive Tasks Yet](https://proceedings.colm.cc/paper_files/paper/2026/hash/ba8693524d979041281633a8c3d21d29-Abstract-Conference.html) | COLM 2026 | More deliberation can increase willingness to answer without improving factual accuracy. |
| [The Deterministic Horizon: When Extended Reasoning Fails and Tool Delegation Becomes Necessary](https://proceedings.mlr.press/v306/guo26ab.html) | ICML 2026 | External tools can extend reliable performance on long state-tracking tasks. |
| [The Serial Scaling Hypothesis](https://iclr.cc/virtual/2026/poster/10009766) | ICLR 2026 | Some problems place fundamental limits on how much computation can run in parallel. |
| [Thinking to Recall: How Reasoning Unlocks Parametric Knowledge in LLMs](https://proceedings.colm.cc/paper_files/paper/2026/hash/554e056fe2b6d9fd27ffcd3367ae1267-Abstract-Conference.html) | COLM 2026 | Reasoning can bring stored facts back to mind while also introducing errors. |
| [Time-for-Accuracy: Formalizing Chain-of-Thought as an Expansion of Logical Depth](https://aclanthology.org/2026.findings-acl.1938/) | Findings of ACL 2026 | Only some steps in a written chain contribute substantially to solving the problem. |
| [To Think or Not To Think, That is The Question for Large Reasoning Models in Theory of Mind Tasks](https://arxiv.org/abs/2602.10625) | Preprint · 2026 | Longer deliberation does not consistently improve judgments about other people's beliefs. |
| [Understanding the Out-of-Distribution Generalization of Chain-of-Thought Reasoning in LLMs](https://neurips.cc/virtual/2026/poster/154527) | NeurIPS 2026 | Generalizing to new reasoning problems depends on reliable composition of familiar steps. |
| [Unveiling the Statistical Foundations of Chain-of-Thought Prompting Methods](https://jmlr.org/papers/v27/25-2240.html) | JMLR 2026 | The paper relates the benefits of reasoning examples to statistical learning from context. |
| [What Factors Affect LLMs and RLLMs in Financial Question Answering?](https://aclanthology.org/2026.findings-acl.752/) | Findings of ACL 2026 | Conventional and reasoning models respond differently to prompting in financial question answering. |
| [When Does Reasoning Help in Machine Translation? A Hierarchical Analysis of LRM Reasoning Traces](https://aclanthology.org/2026.emnlp-main.2499/) | EMNLP 2026 | Translation quality depends on the model, reasoning language, and length of deliberation. |
| [Why Thinking Hurts: Diagnosing and Rectifying Linguistic Inertia in Large Language Models for Recommendation](https://aclanthology.org/2026.emnlp-main.2424/) | EMNLP 2026 | Written reasoning can distract recommendation models from a user's item history. |

## 2025

| Paper | Publication or source | Research focus |
| --- | --- | --- |
| [Are Reasoning Models More Prone to Hallucination?](https://arxiv.org/abs/2505.23646) | Preprint · 2025 | The factual reliability of reasoning models depends on their post-training regime. |
| [DeLLMa: Decision Making Under Uncertainty with Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2025/file/6cd3ac24cdb789beeaa9f7145670fcae-Paper-Conference.pdf) | ICLR 2025 | Structured reasoning supports choices among uncertain outcomes in agriculture and investing. |
| [Evaluating the Inductive Abilities of Large Language Models: Why Chain-of-Thought Reasoning Sometimes Hurts More Than Helps](https://neurips.cc/virtual/2025/poster/115140) | NeurIPS 2025 | Explicit reasoning can hurt the discovery of hidden game rules. |
| [From Sparse Dependence to Sparse Attention: Unveiling How Chain-of-Thought Enhances Transformer Sample Efficiency](https://iclr.cc/virtual/2025/poster/30616) | ICLR 2025 | Intermediate supervision can reduce how many examples a transformer needs to learn a pattern. |
| [Larger Language Models Don't Care How You Think: Why Chain-of-Thought Prompting Fails in Subjective Tasks](https://doi.org/10.1109/ICASSP49660.2025.10887804) | ICASSP 2025 | Expert-written explanations have limited influence on some subjective judgments. |
| [Let Me Think! A Long Chain of Thought Can Be Worth Exponentially Many Short Ones](https://neurips.cc/virtual/2025/poster/118926) | NeurIPS 2025 | Some connectivity problems favor one long reasoning chain over many short attempts. |
| [m1: Unleash the Potential of Test-Time Scaling for Medical Reasoning in Large Language Models](https://neurips.cc/virtual/2025/124931) | NeurIPS 2025 Workshop | Medical question answering shows diminishing returns from longer reasoning. |
| [Mind Your Step (by Step): Chain-of-Thought can Reduce Performance on Tasks where Thinking Makes Humans Worse](https://proceedings.mlr.press/v267/liu25t.html) | ICML 2025 | Verbalizing a solution can hinder pattern learning, recognition, and classification with exceptions. |
| [On the Bias of Next-Token Predictors Toward Systematically Inefficient Reasoning: A Shortest-Path Case Study](https://neurips.cc/virtual/2025/poster/116309) | NeurIPS 2025 | Training on paths that include backtracking can improve generalization to unfamiliar graphs. |
| [Pause Tokens Strictly Increase the Expressivity of Constant-Depth Transformers](https://neurips.cc/virtual/2025/poster/116941) | NeurIPS 2025 | Pause tokens can expand the problems a shallow transformer can represent. |
| [Prompting Science Report 2: The Decreasing Value of Chain of Thought in Prompting](https://arxiv.org/abs/2506.07142) | Wharton GAIL · Report 2025 | The value of explicitly requesting a reasoning trace differs across model families. |
| [The Curse of CoT: On the Limitations of Chain-of-Thought in In-Context Learning](https://mlanthology.org/tmlr/2025/zheng2025tmlr-curse) | TMLR 2025 | Direct answers can outperform written reasoning when learning patterns from examples. |
| [The Illusion of Thinking: Understanding the Strengths and Limitations of Reasoning Models via the Lens of Problem Complexity](https://neurips.cc/virtual/2025/poster/117403) | NeurIPS 2025 | The benefits of deliberation vary with puzzle complexity. |
| [To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ead542f13a38179d1b55b88610f959a1-Abstract-Conference.html) | ICLR 2025 | Step-by-step prompting yields its clearest benefits on mathematics and symbolic tasks. |
| [Token Signature: Predicting Chain-of-Thought Gains with Token Decoding Feature in Large Language Models](https://proceedings.mlr.press/v267/liu25ci.html) | ICML 2025 | Token probabilities help predict which questions benefit from written reasoning. |
| [Transformers Provably Learn Chain-of-Thought Reasoning with Length Generalization](https://neurips.cc/virtual/2025/poster/117286) | NeurIPS 2025 | Transformers trained on short sequences can generalize to longer state-tracking problems. |
| [Unveiling Confirmation Bias in Chain-of-Thought Reasoning](https://aclanthology.org/2025.findings-acl.195/) | Findings of ACL 2025 | A model's initial preference can shape both its explanation and its answer. |
| [When Thinking Fails: The Pitfalls of Reasoning for Instruction-Following in LLMs](https://papers.neurips.cc/paper_files/paper/2025/hash/706338a08f9378b708f21cbf5686e617-Abstract-Conference.html) | NeurIPS 2025 | Explicit reasoning can make models less attentive to instructions. |
| [Why Chain of Thought Fails in Clinical Text Understanding](https://arxiv.org/abs/2509.21933) | Preprint · 2025 | Step-by-step prompting can reduce accuracy on multilingual clinical text tasks. |

## 2024

| Paper | Publication or source | Research focus |
| --- | --- | --- |
| [Chain of Thought Empowers Transformers to Solve Inherently Serial Problems](https://proceedings.iclr.cc/paper_files/paper/2024/hash/3309b4112c9f04a993f2bbdd0274bba1-Abstract-Conference.html) | ICLR 2024 | Intermediate text helps shallow transformers solve problems with sequential dependencies. |
| [Chain of Thoughtlessness? An Analysis of CoT in Planning](https://neurips.cc/virtual/2024/poster/93898) | NeurIPS 2024 | Planning gains depend on how closely examples resemble the problem at hand. |
| [How Far Can Transformers Reason? The Globality Barrier and Inductive Scratchpad](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3107e4bdb658c79053d7ef59cbc804dd-Abstract.html) | NeurIPS 2024 | The organization of a scratchpad affects whether arithmetic skills transfer to longer inputs. |
| [Let's Think Dot by Dot: Hidden Computation in Transformer Language Models](https://openreview.net/forum?id=NikbrdtYvG) | COLM 2024 | Even meaningless filler tokens can support computation on some algorithmic tasks. |
| [SELF-DISCOVER: Large Language Models Self-Compose Reasoning Structures](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e41efb03e20ca3c231940a3c6917ef6f-Abstract.html) | NeurIPS 2024 | Task-specific reasoning structures can transfer across problems and model families. |
| [The Expressive Power of Transformers with Chain of Thought](https://proceedings.iclr.cc/paper_files/paper/2024/hash/1f59721c106ea80f613299039112f651-Abstract-Conference.html) | ICLR 2024 | The range of problems a transformer can solve depends on its reasoning budget. |
