# Chain-of-Thought Reasoning in Large Language Models

**A literature survey of methods for generating reasoning traces, testing their faithfulness, and evaluating the decisions that follow.**

A chain of thought (CoT) is a sequence of intermediate steps a language model generates before its answer. Consider a model that writes a correct subtotal and then gives the correct final amount. A direct-answer comparison tests whether writing the steps helped. Changing the subtotal and regenerating the answer tests whether the model used that particular step. These experiments can give different answers about the same trace. [Sprague et al., ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ead542f13a38179d1b55b88610f959a1-Abstract-Conference.html) · [Macar et al., ICLR 2026](https://arxiv.org/abs/2510.27484)

The nine chapters explain **58 representative papers** in depth. The [annotated catalog](catalog/README.md) gives a method summary and source link for **964 works from 2024–2026**. Three earlier papers below introduce the vocabulary.

![A map of nine method families grouped by whether an experiment generates a solution, evaluates the evidence, or interprets the computation.](figures/method-map.svg)

## Three foundations

| Paper | What changes in the method? |
| --- | --- |
| **Chain-of-Thought Prompting Elicits Reasoning in Large Language Models** | Wei et al. include worked solutions in the prompt. On a new question the model generates intermediate steps before answering. Comparing with examples that contain only the final answer isolates the effect of showing how to work through the problem. [NeurIPS 2022](https://proceedings.neurips.cc/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract-Conference.html) |
| **Self-Consistency Improves Chain of Thought Reasoning in Language Models** | Wang et al. sample several reasoning paths for one question and count their final answers. Different paths can support the same answer, so the most frequent answer may differ from the one reached by greedy decoding. [ICLR 2023](https://arxiv.org/abs/2203.11171) |
| **Least-to-Most Prompting Enables Complex Reasoning in Large Language Models** | Zhou et al. first ask the model to decompose a question into simpler subproblems. It then solves them in order, with earlier answers available for later subproblems. Their SCAN experiments test whether this structure transfers to longer compositions than those shown in the prompt. [ICLR 2023](https://arxiv.org/abs/2205.10625) |

## Reading map

### Generating and choosing solutions

| Chapter | One representative experiment | Catalog |
| --- | --- | ---: |
| [Prompting and task decomposition](survey/prompting.md) | **DeLLMa** asks a model to forecast uncertain states and rank outcomes for each possible action. These estimates make it possible to compare actions by expected utility. | [66 works](catalog/prompting.md) |
| [Adaptive inference and stopping](survey/adaptive-compute.md) | **s1** changes how many tokens the same model can spend on a problem. Forcing an answer or extending a trace exposes the effect of a larger inference budget. | [70 works](catalog/adaptive-compute.md) |
| [Verification, self-correction, and answer selection](survey/verification.md) | **Math-Shepherd** completes a partial solution several times. Checking which continuations reach the correct answer supplies a training signal for a step verifier. | [106 works](catalog/verification.md) |

### Evaluating traces and decisions

| Chapter | One representative experiment | Catalog |
| --- | --- | ---: |
| [Faithfulness of reasoning traces](survey/faithfulness.md) | **Thought Branches** edits or removes a reasoning step, then samples fresh continuations. The shift in answer frequencies estimates how much that step influenced the decision. | [101 works](catalog/faithfulness.md) |
| [Uncertainty, calibration, and abstention](survey/uncertainty.md) | **Semantic entropy** groups sampled answers by meaning before measuring disagreement. A model can use several different phrasings while giving the same substantive answer each time. | [127 works](catalog/uncertainty.md) |
| [Model judges and decisions in practice](survey/judges-and-decisions.md) | **Goh et al.** randomize physicians to solve diagnostic cases with or without GPT-4 access. Scoring the physicians’ reasoning and the model’s independent answers distinguishes team performance from model performance. | [142 works](catalog/judges-and-decisions.md) |

### Explaining the underlying computation

| Chapter | One representative experiment | Catalog |
| --- | --- | ---: |
| [Internal reasoning and latent computation](survey/internal-reasoning.md) | **Reasoning Theater** compares the answer decodable from activations with the answer identifiable from an unfinished trace. Their timing differs between easy recall and more demanding questions. | [104 works](catalog/internal-reasoning.md) |
| [Representations, sparse features, and probes](survey/representations.md) | **SAEBench** evaluates sparse autoencoders on tasks such as isolating concepts and preserving model behavior. The comparison shows how the choice of metric changes which learned dictionary looks best. | [116 works](catalog/representations.md) |
| [Causal interventions, circuits, and model auditing](survey/circuits.md) | **Activation patching** transfers an internal state from one run to another. Zhang and Nanda vary both the input corruption and the output metric to test how those choices affect localization. | [132 works](catalog/circuits.md) |

## One trace, two measurements

The unedited arithmetic solution below scores one point for accuracy. To test whether the subtotal influenced the answer, hold the question and sampling settings fixed, change the prefix, and draw multiple continuations. If an edited prefix shifts answers toward 13 while two equivalent correct prefixes produce similar distributions, that difference is evidence of sensitivity to the subtotal. A model that recomputes it can still arrive at 17.

![Worked example showing a correct answer of 17 and a controlled subtotal edit. Fresh samples from original, rephrased and edited prefixes distinguish accuracy from sensitivity to the written step.](figures/trace-intervention.svg)

This example illustrates the experimental design. Changing a subtotal also introduces an arithmetic inconsistency. The size of the shift can therefore depend on whether the model detects and corrects the error. The faithfulness chapter compares resampling with input edits, knowledge interventions, and tests with known intermediate computations. [Read the experimental comparisons](survey/faithfulness.md)

## Scope and sources

The collection covers explicit CoT, continuous or implicit reasoning, and adjacent work on calibration, human decisions, and mechanistic interpretability. Each featured paper was checked against a primary source and selected to illustrate a distinct experimental design within its chapter. The full catalog condenses the supplied review and its supplement, incorporating their publication corrections. [Catalog coverage and counting](catalog/README.md)

The chapter layout draws on two survey repositories, one for its visual taxonomy and the other for its explanations of individual methods. [Compositional Visual Reasoning Survey](https://github.com/pokerme7777/Compositional-Visual-Reasoning-Survey) · [Visual Question Answering academic survey](https://github.com/BDBC-KG-NLP/QA-Survey-CN/blob/master/%E8%A7%86%E8%A7%89%E9%97%AE%E7%AD%94%28Visual_Question_Answering%2CVQA%29-%E5%AD%A6%E6%9C%AF%E7%95%8C.md)
