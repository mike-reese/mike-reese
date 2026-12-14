# Mike Reese

Systems and AI infrastructure engineer. I build formally verified local CI tooling, autonomous agent runtimes, evaluation runners, and LLM inference labs in Rust and Python.

Read more at [mikereese.dev](https://mikereese.dev), connect over MCP at [mikereese.dev/mcp](https://mikereese.dev/mcp), or fetch the plain-text index at [mikereese.dev/llms.txt](https://mikereese.dev/llms.txt).

## Systems and verification

- [mike-reese/local-ci](https://github.com/mike-reese/local-ci). Formally verified Rust local CI coordinator with Bubblewrap sandboxes, Ed25519 receipts, and TLA+ invariants.

## Agent runtimes and evaluation

- [mike-reese/telos-system-core](https://github.com/mike-reese/telos-system-core). Single-binary Rust runtime that accepts declarative tasks over HTTP, plans work orders, and runs coding agents in a bounded loop.
- [mike-reese/telos-experiment-harness](https://github.com/mike-reese/telos-experiment-harness). Experiment runner and local web observer that plans, runs, scores, and compares multi-arm agent evaluations.
- [mike-reese/telos-contracts](https://github.com/mike-reese/telos-contracts). Versioned JSON Schema message contracts shared by the experiment runner, systems under test, and environments.

## Inference and ML systems

- [mike-reese/inference-engineering-practice](https://github.com/mike-reese/inference-engineering-practice). LLM inference labs for llama.cpp and TensorRT-LLM profiling, latency decomposition, and the Inference Command Center devtools.
- [mike-reese/ai-ml-fundamentals-practice](https://github.com/mike-reese/ai-ml-fundamentals-practice). Python and PyTorch implementations of ML and information retrieval algorithms from scratch, with BM25, TF-IDF, MLPs, and FEVER claim verification experiments.
