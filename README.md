# CPD Online for tool-using agents

Code, corpus and evaluation protocol for **"Entropy Signatures of Adversarial Suffixes for Indirect Prompt Injection in Tool-Using LLM Agents"**, NeurIPS 2026 Workshop on Agents in the Wild.

CPD Online is a change-point monitor that accumulates token-level predictive entropy over each untrusted tool output and raises an alarm before the agent acts. This repository applies it to optimized adversarial suffixes in indirect prompt injection. It compares the monitor with mean and windowed perplexity screens against three benign comparisons:

- broad benign tool traffic;
- benign outputs from the attacked tools themselves;
- safe text matched in form and length.

## Contents (in preparation)

The full release will contain:

- the CPD Online monitor and the perplexity baselines;
- the five-family attack corpus (AdvPrompter, AutoDAN, IterInject, TopicAttack, TAP) against Llama-3.1-8B, Qwen3-4B and Ministral-3-8B, with the benign comparison sets;
- frozen token-level entropy and log-likelihood streams;
- CPU-only scripts that reproduce every table and figure in the paper from those streams, with a table-by-table and figure-by-figure command map.

The original CPD Online implementation is at [cpdonline/cpdonline](https://github.com/cpdonline/cpdonline).

## License

MIT (see `LICENSE`). Third-party components keep their own licenses.
