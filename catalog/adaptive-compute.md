# Adaptive inference and stopping

70 works, grouped by year and alphabetized within each year. [Read the featured papers](../survey/adaptive-compute.md) · [Browse all categories](README.md)

[2026 (47)](#2026) · [2025 (23)](#2025)

## 2026

| Paper | Publication or source | Research focus |
| --- | --- | --- |
| [&lt;/think&gt; Doesn’t Stop Reasoning: Analysis of Spurious CoT Termination](https://aclanthology.org/2026.emnlp-main.2065/) | EMNLP 2026 | Reasoning can continue in the visible answer after the thinking block ends. |
| [Adaptive Thinking: Large Language Models Know When to Think in Latent Space](https://iclr.cc/virtual/2026/poster/10011708) | ICLR 2026 | Early signals of disagreement indicate which questions deserve more deliberation. |
| [Anytime Safe PAC Efficient Reasoning](https://proceedings.mlr.press/v306/yu26bm.html) | ICML 2026 | The paper studies how to limit performance losses when skipping unnecessary reasoning. |
| [Are Large Reasoning Models Interruptible?](https://proceedings.mlr.press/v306/wu26ao.html) | ICML 2026 | Late interruptions and new information expose weaknesses in ongoing mathematical and coding tasks. |
| [Ares: Adaptive Reasoning Effort Selection for Efficient LLM Agents](https://neurips.cc/virtual/2026/poster/152084) | NeurIPS 2026 | The reasoning effort useful to an agent varies across successive actions. |
| [Conformal Thinking: Risk Control for Reasoning on a Compute Budget](https://proceedings.mlr.press/v306/wang26hd.html) | ICML 2026 | Early stopping trades computation against the risk of abandoning a solvable problem. |
| [Demystifying Hybrid Thinking: Can LLMs Truly Switch Between Think and No-Think?](https://aclanthology.org/2026.emnlp-main.151/) | EMNLP 2026 | Hybrid models can retain visible reasoning even in direct-answer mode. |
| [DiffAdapt: Difficulty-Adaptive Reasoning for Token-Efficient LLM Inference](https://iclr.cc/virtual/2026/poster/10011403) | ICLR 2026 | Matching reasoning effort to difficulty can reduce unnecessary generation. |
| [Do LLMs Overthink Basic Math Reasoning? Benchmarking the Accuracy-Efficiency Tradeoff in Language Models](https://aclanthology.org/2026.findings-acl.1285/) | Findings of ACL 2026 | Elementary mathematics reveals trade-offs between accuracy and the cost of extended reasoning. |
| [Do LLMs Really Need 10+ Thoughts for “Find the Time 1000 Days Later”? Towards Structural Understanding of LLM Overthinking](https://aclanthology.org/2026.acl-long.773/) | ACL 2026 | Excessive verification and exploration contribute differently to overthinking on simple tasks. |
| [Does Your Reasoning Model Implicitly Know When to Stop Thinking?](https://proceedings.mlr.press/v306/huang26bn.html) | ICML 2026 | Models sometimes know enough to finish earlier than their normal decoding behavior suggests. |
| [Dynamic Early Exit in Reasoning Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8df90a1440ce782d1f5607b7a38f2531-Abstract-Conference.html) | ICLR 2026 | Reasoning models can often finish early without sacrificing answer quality. |
| [Efficient Reasoning with Balanced Thinking](https://iclr.cc/virtual/2026/poster/10008522) | ICLR 2026 | Changes in confidence help distinguish excessive deliberation from insufficient exploration. |
| [Entropy After &lt;/Think&gt; for reasoning model early exiting](https://openreview.net/forum?id=c2BdpwMKzD) | TMLR 2026 | Confidence near a tentative stopping point can reveal when further thinking is redundant. |
| [Inducing Overthink: Hierarchical Genetic Algorithm-based DoS Attack on Black-Box Large Language Reasoning Models](https://proceedings.mlr.press/v306/wang26q.html) | ICML 2026 | Problem wording can cause unexpectedly long responses and strain inference services. |
| [Making Slow Thinking Faster: Compressing LLM Chain-of-Thought via Step Entropy](https://iclr.cc/virtual/2026/poster/10008526) | ICLR 2026 | Reasoning steps differ in how much useful information they contribute. |
| [MixReasoning: Switching Modes to Think](https://proceedings.mlr.press/v306/lu26e.html) | ICML 2026 | Different steps within one response can require different amounts of deliberation. |
| [OptimalThinkingBench: Evaluating Over and Underthinking in LLMs](https://iclr.cc/virtual/2026/poster/10009890) | ICLR 2026 | Simple and difficult questions expose distinct failures in how models allocate effort. |
| [Overthinking Reduction with Decoupled Rewards and Curriculum Data Scheduling](https://iclr.cc/virtual/2026/oral/10007766) | ICLR 2026 Oral | Shorter responses can preserve productive exploration while reducing redundant reasoning. |
| [PAC Reasoning: Controlling the Performance Loss for Efficient Reasoning](https://neurips.cc/virtual/2026/poster/155512) | NeurIPS 2026 | Selective reasoning can save computation under a specified tolerance for performance loss. |
| [Quantized Reasoning Models Think They Need to Think Longer, but They Do Not](https://neurips.cc/virtual/2026/poster/151668) | NeurIPS 2026 Oral | Quantized reasoning models can keep deliberating after already finding a correct answer. |
| [RADAR: Reasoning-Ability and Difficulty-Aware Routing for Reasoning LLMs](https://iclr.cc/virtual/2026/poster/10010882) | ICLR 2026 | Routing can account for both question difficulty and capability at different budgets. |
| [Sample More to Think Less: Group Filtered Policy Optimization for Concise Reasoning](https://iclr.cc/virtual/2026/poster/10009238) | ICLR 2026 | Concise examples can counteract the tendency of reinforcement training to lengthen responses. |
| [Scalable Chain of Thoughts via Elastic Reasoning](https://iclr.cc/virtual/2026/poster/10010726) | ICLR 2026 | Reserving enough time to finish an answer matters under tight budgets. |
| [Shorter, but Still Trustworthy? An Empirical Study of Chain-of-Thought Compression](https://proceedings.colm.cc/paper_files/paper/2026/hash/baaa7b5b5bbaadca5023e1ab909b8af5-Abstract-Conference.html) | COLM 2026 | Shortening reasoning traces can affect safety, factuality, and multilingual robustness. |
| [Statistical Early Stopping for Reasoning Models](https://proceedings.mlr.press/v306/xie26z.html) | ICML 2026 | Continuing to deliberate on ambiguous questions can waste computation. |
| [Stop Before You Fail: Operational Capability Boundaries for Mitigating Unproductive Reasoning in Large Reasoning Models](https://aclanthology.org/2026.emnlp-main.1252/) | EMNLP 2026 | Models often deliberate unproductively on questions beyond their capabilities. |
| [Stop or Restart? Principled Inference Control for Large Reasoning Models via the Pandora's Box](https://neurips.cc/virtual/2026/poster/149605) | NeurIPS 2026 | Starting afresh can be more useful than extending an unproductive reasoning trace. |
| [Stop When Further Reasoning Won’t Help: Attention-State Adaptive Generation in Reasoning Models](https://proceedings.mlr.press/v306/li26ev.html) | ICML 2026 Spotlight | Attention patterns can indicate when further reasoning is unlikely to help. |
| [TERMINATOR: Learning Optimal Exit Points for Early Stopping in Chain-of-Thought Reasoning](https://neurips.cc/virtual/2026/poster/148583) | NeurIPS 2026 | Reasoning traces often contain useful stopping points before their natural conclusion. |
| [The Evolution of Thought: Tracking LLM Overthinking via Reasoning Dynamics Analysis](https://aclanthology.org/2026.acl-long.1239/) | ACL 2026 | Individual problems have distinct points where the model's answer stabilizes. |
| [The First Impression Problem: Internal Bias Triggers Overthinking in Reasoning Models](https://iclr.cc/virtual/2026/poster/10011746) | ICLR 2026 | Conflict with an initial answer can trigger prolonged reflection. |
| [The Markovian Thinker: Architecture-Agnostic Linear Scaling of Reasoning](https://iclr.cc/virtual/2026/poster/10011666) | ICLR 2026 | Long reasoning can remain effective with limited access to earlier context. |
| [Think Deep, Not Just Long: Measuring LLM Reasoning Effort via Deep-Thinking Tokens](https://proceedings.mlr.press/v306/chen26di.html) | ICML 2026 | Late changes in token predictions can reveal effort overlooked by reasoning length alone. |
| [Thinking Inertia: LLMs Keep Thinking When Told Not To](https://neurips.cc/virtual/2026/poster/154758) | NeurIPS 2026 | Models sometimes continue to show reasoning despite explicit requests for an immediate answer. |
| [Thinking Traps in Long Chain-of-Thought: A Measurable Study and Trap-Aware Adaptive Restart](https://aclanthology.org/2026.findings-acl.1930/) | Findings of ACL 2026 | Early mistaken commitments can trap later reasoning despite extensive reflection. |
| [Training Quality Determines Efficiency Boundaries in Test-Time Reasoning](https://neurips.cc/virtual/2026/poster/150721) | NeurIPS 2026 | Training differences affect how efficiently models turn additional tokens into accurate answers. |
| [TrimR: Verifier-based Training-Free Thinking Trimming for Efficient Test-Time Scaling](https://iclr.cc/virtual/2026/poster/10007390) | ICLR 2026 | External checks can identify redundant deliberation while a model is still answering. |
| [Unveiling the Entropy Dynamics of Chain-of-Thought Reasoning](https://proceedings.mlr.press/v306/xu26r.html) | ICML 2026 | Changes in uncertainty can mark the transition from exploration to a settled answer. |
| [Valid ≠ Necessary: Diagnosing Latent Inefficiency in Chain-of-Thought](https://aclanthology.org/2026.findings-acl.1942/) | Findings of ACL 2026 | Some correct intermediate steps add little value to a solution. |
| [Wait, Wait, Wait... Why Do Reasoning Models Loop?](https://proceedings.mlr.press/v306/pipis26a.html) | ICML 2026 Spotlight | The paper investigates why some models repeatedly revisit the same reasoning steps. |
| [What Characterizes Effective Reasoning? Revisiting Length, Review, and Structure of CoT](https://proceedings.mlr.press/v306/feng26e.html) | ICML 2026 | Abandoned branches can be more informative about correctness than a trace's length. |
| [When Does Reasoning Age? Survival Analysis of Step-Level Error Hazard in LLM Chains](https://aclanthology.org/2026.emnlp-main.1976/) | EMNLP 2026 | The risk of an error can increase as a reasoning chain progresses. |
| [When More is Less: Understanding Chain-of-Thought Length in LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ce916251b4fe04f54f99c8d304d68877-Abstract-Conference.html) | ICLR 2026 | The best reasoning length depends on problem difficulty and model capability. |
| [When More Thinking Hurts: Overthinking in LLM Test-Time Compute Scaling](https://aclanthology.org/2026.findings-acl.1199/) | Findings of ACL 2026 | Longer reasoning sometimes overturns correct answers after useful progress has stalled. |
| [When Simple Problems Wear Complex Costumes: Improving Efficiency in LRM’s Adaptive Reasoning](https://proceedings.mlr.press/v306/ren26u.html) | ICML 2026 | Wordy formulations can make easy questions look deceptively difficult to reasoning models. |
| [Your Models Have Thought Enough: Training Large Reasoning Models to Stop Overthinking](https://iclr.cc/virtual/2026/poster/10011695) | ICLR 2026 | Models often accumulate sufficient evidence before their reasoning trace ends. |

## 2025

| Paper | Publication or source | Research focus |
| --- | --- | --- |
| [AdaptThink: Reasoning Models Can Learn When to Think](https://aclanthology.org/2025.emnlp-main.184) | EMNLP 2025 | Models can learn which questions warrant explicit deliberation. |
| [Answer Convergence as a Signal for Early Stopping in Reasoning](https://aclanthology.org/2025.emnlp-main.904/) | EMNLP 2025 (main) | A stable intermediate answer can indicate that further reasoning has little value. |
| [ARM: Adaptive Reasoning Model](https://neurips.cc/virtual/2025/poster/115075) | NeurIPS 2025 | Different tasks favor direct answers, code, or written reasoning of varying lengths. |
| [Demystifying Long Chain-of-Thought Reasoning](https://proceedings.mlr.press/v267/yang25ae.html) | ICML 2025 | Long traces depend on how models are trained and rewarded. |
| [Do NOT Think That Much for 2+3=? On the Overthinking of Long Reasoning Models](https://proceedings.mlr.press/v267/chen25bx.html) | ICML 2025 | Long responses to simple questions often repeat solutions the model has already found. |
| [Does Thinking More Always Help? Mirage of Test-Time Scaling in Reasoning Models](https://neurips.cc/virtual/2025/poster/115605) | NeurIPS 2025 | Extending one trace and sampling several answers offer different returns on computation. |
| [Inverse Scaling in Test-Time Compute](https://iclr.cc/virtual/2026/poster/10014059) | TMLR 2025 | Additional deliberation can make models more vulnerable to distractors or misleading patterns. |
| [L1: Controlling How Long A Reasoning Model Thinks With Reinforcement Learning](https://colm.cc/virtual/2025/poster/810) | COLM 2025 | Reasoning models can learn to respect a user-specified budget. |
| [Learning When to Think: Shaping Adaptive Reasoning in R1-Style Models via Multi-Stage RL (AutoThink)](https://papers.nips.cc/paper_files/paper/2025/hash/16371a9d5fed65d6d78ca3a7fa6e598c-Abstract-Conference.html) | NeurIPS 2025 | Selective use of explicit reasoning can reduce the cost of answering questions. |
| [Let LRMs Break Free from Overthinking via Self-Braking Tuning](https://neurips.cc/virtual/2025/poster/115532) | NeurIPS 2025 | Recognizing redundant steps helps reasoning models finish sooner on mathematics tasks. |
| [Mitigating Overthinking in Large Reasoning Models via Manifold Steering](https://neurips.cc/virtual/2025/poster/119969) | NeurIPS 2025 | Internal representations offer clues about a model's tendency to overthink. |
| [Optimizing Test-Time Compute via Meta Reinforcement Finetuning](https://proceedings.mlr.press/v267/qu25g.html) | ICML 2025 | The value of additional thinking depends on whether it improves subsequent attempts. |
| [Reasoning Models Can Be Effective Without Thinking](https://arxiv.org/abs/2504.09858) | Preprint · 2025 | Direct answers can be competitive when reasoning time is limited. |
| [S-GRPO: Early Exit via Reinforcement Learning in Reasoning Models](https://neurips.cc/virtual/2025/poster/115333) | NeurIPS 2025 | Models can learn to stop once intermediate work supports a correct answer. |
| [s1: Simple test-time scaling](https://aclanthology.org/2025.emnlp-main.1025/) | EMNLP 2025 | Extra thinking time can improve performance on competition mathematics. |
| [ShorterBetter: Guiding Reasoning Models to Find Optimal Inference Length for Efficient Reasoning](https://neurips.cc/virtual/2025/poster/118481) | NeurIPS 2025 | The shortest successful attempts can guide models toward more economical reasoning. |
| [Stop Overthinking: A Survey on Efficient Reasoning for Large Language Models](https://openreview.net/forum?id=HvoG8SxggZ) | TMLR 2025 | The survey covers approaches to reducing the cost of reasoning. |
| [The cost of thinking is similar between large reasoning models and humans](https://www.pnas.org/doi/10.1073/pnas.2520077122) | PNAS 2025 | Reasoning length tracks human response times across several types of cognitive task. |
| [The Danger of Overthinking: Examining the Reasoning-Action Dilemma in Agentic Tasks](https://arxiv.org/abs/2502.08235) | Preprint · 2025 | Lengthy deliberation can displace productive action in software-engineering tasks. |
| [The Overthinker's DIET: Cutting Token Calories with DIfficulty-AwarE Training](https://neurips.cc/virtual/2025/poster/117704) | NeurIPS 2025 | The cost of excessive reasoning depends on the difficulty of the question. |
| [Thinkless: LLM Learns When to Think](https://proceedings.neurips.cc/paper_files/paper/2025/hash/de2ad3ed44ee4e675b3be42aa0b615d0-Abstract-Conference.html) | NeurIPS 2025 | Choosing between a short answer and extended reasoning reduces unnecessary deliberation on mathematics tasks. |
| [Thoughts Are All Over the Place: On the Underthinking of Long Reasoning Models](https://papers.neurips.cc/paper_files/paper/2025/hash/2bfc4acb2e5c4af1576d14b0df9a664c-Abstract-Conference.html) | NeurIPS 2025 | Repeatedly abandoning promising strategies can hurt performance on difficult problems. |
| [Towards Thinking-Optimal Scaling of Test-Time Compute for LLM Reasoning](https://neurips.cc/virtual/2025/poster/119802) | NeurIPS 2025 | Models can adapt their reasoning length to the demands of individual math problems. |
