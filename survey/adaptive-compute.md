# Adaptive inference and stopping

Two questions arise when a model can spend extra tokens on a problem. Before generation, which questions warrant a long response? During generation, when has another step stopped paying off? Answering the first can save the entire cost of a reasoning trace. Answering the second allows the decision to use evidence that appears only after the model begins solving the problem.

## Measuring the return on additional tokens

### Do NOT Think That Much for 2+3=? On the Overthinking of Long Reasoning Models

The authors split long responses into successive solution attempts. One metric counts tokens up to the first correct answer, and another counts tokens spent on distinct strategies. Later attempts often repeated an earlier solution, especially on simple questions. Self-training on shortened traces reduced token use while preserving performance across the benchmark sets tested. [Xingyu Chen et al. · ICML 2025](https://proceedings.mlr.press/v267/chen25bx.html) · [Code](https://github.com/galaxyChen/overthinking)

### When More is Less: Understanding Chain-of-Thought Length in LLMs

The authors vary reasoning length in controlled experiments and model how errors accumulate across steps. In the settings studied, accuracy first rose and then fell with length. The peak shifted toward longer chains for harder problems and toward shorter chains for more capable models, so an optimal budget measured on one model–task pair could be a poor choice for another. [Yuyang Wu et al. · ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ce916251b4fe04f54f99c8d304d68877-Abstract-Conference.html)

## Setting the budget or choosing a reasoning mode

### s1: Simple test-time scaling

The authors fine-tune Qwen2.5-32B-Instruct on 1,000 selected question–trace pairs. At inference they can force an answer at a token limit or append “Wait” when the model attempts to finish, allowing it to revisit the solution. Extending the budget increased AIME 2024 accuracy from 50% to 57% in their experiment. [Niklas Muennighoff et al. · EMNLP 2025](https://aclanthology.org/2025.emnlp-main.1025/) · [Code and data](https://github.com/simplescaling/s1)

### Thinkless: LLM Learns When to Think

The model starts each response with a control token that selects a short answer or a long reasoning trace. Decoupled group relative policy optimization gives separate learning signals to the mode choice and the response, so the model can learn which problems benefit from the costlier mode. On three math benchmarks, the frequency of long reasoning fell by 50–90%, a measure of mode use distinct from total tokens saved. [Gongfan Fang et al. · NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/de2ad3ed44ee4e675b3be42aa0b615d0-Abstract-Conference.html)

## Stopping a trace already in progress

### Dynamic Early Exit in Reasoning Models

At points where a model might transition to a new line of reasoning, the method elicits a trial answer. High confidence triggers an exit, and otherwise the model continues its trace. The same procedure required no extra training and reduced generated reasoning length across eleven models evaluated on benchmarks spanning math, science and code. [Chenxu Yang et al. · ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8df90a1440ce782d1f5607b7a38f2531-Abstract-Conference.html)

### Conformal Thinking: Risk Control for Reasoning on a Compute Budget

The authors calibrate two stopping thresholds on validation data. The upper threshold ends a trace once the answer looks sufficiently reliable. The lower threshold stops spending tokens when success looks unlikely, at the risk of abandoning a solvable problem. Choosing thresholds against a specified risk target makes the cost of these two kinds of early exit explicit. [Xi Wang et al. · ICML 2026](https://proceedings.mlr.press/v306/wang26hd.html)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/adaptive-compute.md)
