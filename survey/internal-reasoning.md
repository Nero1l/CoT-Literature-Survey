# Internal reasoning and latent computation

Consider a model answering “Who hosted the Summer Olympics in the year this actor was born?” A correct country could come from recalling the year and then retrieving the host, or from an association between the actor and the country. The studies below distinguish those possibilities by controlling the questions, measuring when intermediate values become readable, and intervening on the states that carry them.

## Identifying the computation behind an answer

### Do Large Language Models Perform Latent Multi-Hop Reasoning without Exploiting Shortcuts?

The authors construct SOCRATES, a two-hop factual benchmark that filters likely training co-occurrences, frequent-answer shortcuts and partial matches. They compare direct answers with answers generated step by step, conditioning the composition test on knowledge of the constituent facts. The best models recovered the answer directly on 80% of eligible questions with a country as the intermediate fact, but only 5% with a year as the intermediate fact. [Yang et al. · Findings of ACL 2025](https://aclanthology.org/2025.findings-acl.205/)

### Arithmetic Without Algorithms: Language Models Solve Math with a Bag of Heuristics

The authors locate neurons that affect the next-token answer to simple arithmetic prompts, then group those neurons by the numerical patterns that activate them. Some respond to operands in a particular range and favor a corresponding set of outputs. Intervening on groups of neurons shows that many such partial rules contribute to the models’ arithmetic accuracy, even on questions with a familiar textbook procedure. [Nikankin et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8c5f30296296d2ae402ebbd09aaa9c12-Abstract-Conference.html)

## Locating an answer in time

### Reasoning Theater: Disentangling Model Beliefs from Chain-of-Thought

At successive points in DeepSeek-R1 and GPT-OSS traces, the authors compare three predictions of the eventual answer. One reads hidden activations, one asks the model to answer immediately, and one reads the reasoning text generated so far. On easy recall questions, activations often reveal the eventual choice well before the text does. On harder questions, backtracking tends to coincide with larger changes in the probe’s predicted answer. [Boppana et al. · ICML 2026](https://proceedings.mlr.press/v306/boppana26a.html)

### LLMs Faithfully and Iteratively Compute Answers During CoT: A Systematic Analysis With Multi-step Arithmetics

Synthetic problems assign variables in a chain, so the value of every intermediate expression is known. The authors train linear probes at successive layers and token positions, then intervene on the states that encode those values. Answers become recoverable during the written calculation, and changing later reasoning states changes the final answer. The claim about faithfulness applies to these controlled arithmetic problems. [Kudo et al. · Findings of EACL 2026](https://aclanthology.org/2026.findings-eacl.59/)

## Looking for alternatives in hidden states

### Internal Planning in Language Models: Characterizing Horizon and Branch Awareness

The authors compress hidden states into discrete codes with a vector-quantized autoencoder. They measure how much information a code carries about upcoming tokens and alternative valid continuations on grammar, path-finding and natural-language data. The distance over which future choices are predictable varies by task, and the codes can retain information about valid branches the model never generates. [Ustaomeroglu et al. · ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/da004051ce3fb70898f12395fc0c1fc3-Abstract-Conference.html)

### Training Large Language Models to Reason in a Continuous Latent Space

Coconut feeds the model’s final hidden state back as the next input embedding. During training, a curriculum progressively replaces written steps with these continuous states. On a graph reasoning task, changing how many latent steps precede verbalization lets the authors inspect which paths the model can still complete. The results suggest that a latent step can keep several candidate paths available. [Hao et al. · COLM 2025](https://arxiv.org/abs/2412.06769)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/internal-reasoning.md)
