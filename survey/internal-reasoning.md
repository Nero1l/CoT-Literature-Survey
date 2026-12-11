# Internal reasoning and latent computation

These papers ask when an answer takes shape inside a model and whether the written explanation reflects that process.

## Hidden steps in factual and arithmetic reasoning

- **Do Large Language Models Perform Latent Multi-Hop Reasoning without Exploiting Shortcuts?**<br>
  Composing two known facts proves much easier for some kinds of intermediate information than for others. [Yang et al. · Findings of ACL 2025](https://aclanthology.org/2025.findings-acl.205/)
- **Arithmetic Without Algorithms: Language Models Solve Math with a Bag of Heuristics**<br>
  Several language models answer basic arithmetic questions by combining simple numerical patterns. [Nikankin et al. · ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8c5f30296296d2ae402ebbd09aaa9c12-Abstract-Conference.html)

## When answers emerge

- **Reasoning Theater: Disentangling Model Beliefs from Chain-of-Thought**<br>
  On easy recall questions, the eventual answer often becomes readable before the written explanation reveals it. [Boppana et al. · ICML 2026](https://proceedings.mlr.press/v306/boppana26a.html)
- **LLMs Faithfully and Iteratively Compute Answers During CoT: A Systematic Analysis With Multi-step Arithmetics**<br>
  On controlled arithmetic tasks, intermediate answers emerge as the model writes its reasoning. [Kudo et al. · Findings of EACL 2026](https://aclanthology.org/2026.findings-eacl.59/)

## Planning beyond the written trace

- **Internal Planning in Language Models: Characterizing Horizon and Branch Awareness**<br>
  Models can retain evidence of valid continuations they ultimately leave unexplored. [Ustaomeroglu et al. · ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/da004051ce3fb70898f12395fc0c1fc3-Abstract-Conference.html)
- **Training Large Language Models to Reason in a Continuous Latent Space**<br>
  Continuous hidden states can preserve several candidate paths on logical search tasks. [Hao et al. · COLM 2025](https://arxiv.org/abs/2412.06769) · [Code](https://github.com/facebookresearch/coconut)

[Survey home](../README.md) · [Full annotated catalog for this chapter](../catalog/internal-reasoning.md)
