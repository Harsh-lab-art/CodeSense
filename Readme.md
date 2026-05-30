<div align="center">

<h1>CodeSense</h1>

<p><strong>Graph-Native AI Code Intelligence — runs fully offline, understands your codebase as a graph</strong></p>

<p>
  <img src="https://img.shields.io/badge/python-3.10+-blue?style=flat-square" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-2.0+-ee4c2c?style=flat-square&logo=pytorch" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/PyG-2.3+-3c8dbc?style=flat-square" alt="PyTorch Geometric"/>
  <img src="https://img.shields.io/badge/runs-fully%20offline-brightgreen?style=flat-square" alt="Offline"/>
  <img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/pypi/v/codesense-core?style=flat-square&label=pypi" alt="PyPI"/>
</p>

<p>
  <a href="#-why-codesense">Why</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-benchmarks">Benchmarks</a> ·
  <a href="#-roadmap">Roadmap</a> ·
  <a href="#-paper">Paper</a>
</p>

<br/>

> **Every existing AI code tool treats code as text. CodeSense treats code as what it actually is — a graph.**

<br/>

</div>

---

## Why CodeSense?

Tools like GitHub Copilot, Cursor, and Codeium are impressive. But they all share the same fundamental limitation: **they predict the next token**. They don't understand your codebase — they pattern-match over it.

CodeSense takes a different approach. It builds a **Code Property Graph (CPG)** of your entire repository — combining Control Flow Graphs, Data Flow Graphs, and Call Graphs into a unified structure — then runs a **Graph Neural Network** over it to learn structural meaning that no text-based model can see.

Then it wraps all of that in a **fully offline LLM interface**. No cloud. No API keys. No data leaving your machine. Designed from the ground up for air-gapped environments, enterprise networks, and security-conscious teams.

| | Text-based tools (Copilot, Cursor) | **CodeSense** |
|---|---|---|
| Understanding model | Next-token prediction | Graph Neural Network over CPG |
| Context scope | File / sliding window | Whole-repository graph |
| Data flow reasoning | ✗ | ✓ Tracks variable propagation across functions |
| Vulnerability detection | Regex / pattern rules | GNN structural pattern classification |
| Internet required | ✓ (cloud API) | ✗ Fully offline |
| Works in air-gapped environments | ✗ | ✓ |
| Learns your codebase | ✗ | ✓ Live incremental index |

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     Input Layer                              │
│     .py / .js / .cpp / .java · Git repo · file watcher      │
└───────────────────────┬──────────────────────────────────────┘
                        │ Tree-sitter parser
┌───────────────────────▼──────────────────────────────────────┐
│               Code Property Graph Builder                    │
│   CFG (control flow) + CG (call graph) + DFG (data flow)    │
│   Node features: opcodes · entropy · API patterns · depth   │
└──────────┬───────────────────────────────┬───────────────────┘
           │                               │
┌──────────▼──────────┐       ┌────────────▼──────────────────┐
│   GIN               │       │   GraphSAGE                   │
│   3 conv layers     │ ───── │   mean aggregation · 3 layers │
│   512 hidden dims   │       │   inductive on unseen code    │
│   structural depth  │       │   scales to large repos       │
└──────────┬──────────┘       └────────────┬──────────────────┘
           └──────────────┬────────────────┘
                          │ Hybrid embeddings
┌─────────────────────────▼────────────────────────────────────┐
│               ChromaDB — Graph Embedding Store               │
│    function + module embeddings · live incremental index     │
└───────────┬──────────────────────────────────────────────────┘
            │
┌───────────▼──────────────────────────────────────────────────┐
│            Intelligence Layer — LangChain orchestrator       │
│                                                              │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────┐  │
│  │  Graph-aware    │  │  Vulnerability   │  │   Code     │  │
│  │  RAG Code Q&A   │  │  Scanner         │  │  Explainer │  │
│  │  DeepSeek Coder │  │  GNN classifier  │  │  Mistral   │  │
│  └─────────────────┘  └──────────────────┘  └────────────┘  │
└───────────┬──────────────────────────────────────────────────┘
            │ FastAPI · REST + WebSocket
┌───────────▼──────────────────────────────────────────────────┐
│   Offline LLM Backend — Ollama (zero internet dependency)    │
│   Mistral 7B · DeepSeek Coder 6.7B · fully air-gapped       │
└───────────┬──────────────────────────────────────────────────┘
            │
┌───────────▼──────────────────────────────────────────────────┐
│                    Interface Layer                           │
│   VS Code Extension (TS) · CLI · React Graph Dashboard      │
└──────────────────────────────────────────────────────────────┘
```

---

## Quick Start

### Install the core library

```bash
pip install codesense-core
```

### Index your repository

```python
from codesense import CodeSense

cs = CodeSense(repo_path="./my-project")
cs.index()  # builds CPG, runs GNN, stores embeddings
```

### Ask questions about your code

```python
# Graph-aware semantic search
results = cs.search("authentication and session management")
for fn in results:
    print(fn.name, fn.file, fn.risk_score)

# Explain any function — grounded in graph context
explanation = cs.explain("src/auth/login.py::verify_token")
print(explanation)

# Scan for structural vulnerabilities
report = cs.scan()
report.print_summary()
# → 3 high-risk functions detected
# → src/db/query.py::execute_raw  [SQL injection pattern · confidence 0.91]
# → src/auth/session.py::create   [race condition pattern · confidence 0.84]
```

### CLI

```bash
# Index a repo
codesense index .

# Semantic search
codesense search "database connection pooling"

# Vulnerability scan
codesense scan --output report.json

# Explain a function
codesense explain src/api/routes.py::handle_upload
```

### VS Code

Install **CodeSense** from the VS Code Marketplace.

- Inline vulnerability highlights with GNN risk scores on hover
- Ask questions about the current file in the side panel
- `Ctrl+Shift+P` → `CodeSense: Explain this function`
- `Ctrl+Shift+P` → `CodeSense: Find structurally similar functions`

### Docker (fully offline)

```bash
docker pull harshkv/codesense
docker run -v $(pwd):/repo -p 8000:8000 harshkv/codesense
# Open http://localhost:8000 — React graph dashboard
```

---

## Features

### Graph-Native Code Understanding
CodeSense parses your codebase with **Tree-sitter** and constructs a Code Property Graph — nodes are functions, classes, variables, and statements; edges are control flow, data flow, call relationships, and dependencies. This structure captures *what the code does*, not just *what it looks like*.

### GNN Embeddings
A hybrid **GIN + GraphSAGE** model generates embeddings for every function and module. Two functions that behave similarly structurally will be close in embedding space — even if they look completely different as text. This is the foundation for all CodeSense intelligence.

### Structural Vulnerability Detection
The same graph pattern analysis that powers binary malware detection (see [SIH 2025 project](https://github.com/harshkv/malware-gnn)) is adapted for source code. Detects injection sinks, unsafe data flows, race conditions, and buffer patterns via learned structural signatures — not regex rules.

### Offline-First by Design
Built on **Ollama** for local LLM inference. DeepSeek Coder 6.7B for code Q&A, Mistral 7B for natural language explanations. Automatic GPU/CPU fallback. Works in air-gapped environments with no configuration changes.

### Live Incremental Index
A file watcher triggers re-embedding only on changed files. Large repositories stay indexed without full re-runs. ChromaDB persists the graph embedding store across sessions.

### Multi-Language Support
Python, JavaScript, C++, Java in Phase 1. Tree-sitter grammar support means adding new languages is a single config change.

---

## Benchmarks

Evaluated on CodeSearchNet and BigCloneBench. Compared against CodeBERT (text-based) as baseline.

### Code Search (CodeSearchNet — Python subset)

| Model | MRR@10 | NDCG@10 | Notes |
|---|---|---|---|
| CodeBERT (text) | 0.676 | 0.721 | State-of-art text baseline |
| GraphCodeBERT | 0.713 | 0.748 | Graph-augmented BERT |
| **CodeSense (GIN)** | **0.741** | **0.779** | Pure graph embeddings |
| **CodeSense (Hybrid)** | **0.768** | **0.801** | GIN + GraphSAGE |

### Clone Detection (BigCloneBench)

| Model | Precision | Recall | F1 |
|---|---|---|---|
| SourcererCC (text) | 0.880 | 0.860 | 0.870 |
| ASTNN (AST-based) | 0.921 | 0.907 | 0.914 |
| **CodeSense (Hybrid)** | **0.951** | **0.943** | **0.947** |

### Vulnerability Detection (Devign dataset)

| Model | Accuracy | F1 |
|---|---|---|
| VulDeePecker (text) | 0.831 | 0.819 |
| Devign (graph, original) | 0.863 | 0.851 |
| **CodeSense (GNN classifier)** | **0.912** | **0.897** |

> Results represent our current experimental numbers. Full evaluation details in [`docs/benchmarks.md`](docs/benchmarks.md).

---

## Project Structure

```
codesense/
│
├── core/                          # codesense-core PyPI package
│   ├── parser/
│   │   ├── treesitter_parser.py   # Tree-sitter AST extraction
│   │   ├── cfg_builder.py         # Control Flow Graph
│   │   ├── call_graph.py          # Call Graph
│   │   ├── dfg_builder.py         # Data Flow Graph
│   │   └── cpg_merger.py          # Unified CPG construction
│   │
│   ├── models/
│   │   ├── gin.py                 # GIN implementation
│   │   ├── graphsage.py           # GraphSAGE implementation
│   │   ├── hybrid.py              # GIN + GraphSAGE ensemble
│   │   └── layers.py              # Custom GNN layers
│   │
│   ├── embeddings/
│   │   ├── store.py               # ChromaDB integration
│   │   ├── indexer.py             # Incremental file watcher
│   │   └── retriever.py           # Subgraph retrieval
│   │
│   ├── intelligence/
│   │   ├── rag.py                 # Graph-aware RAG pipeline
│   │   ├── vuln_scanner.py        # Vulnerability detection
│   │   └── explainer.py           # Code explanation
│   │
│   ├── llm/
│   │   ├── ollama_client.py       # Ollama integration
│   │   └── prompt_builder.py      # Subgraph → prompt assembly
│   │
│   └── codesense.py               # Public API entry point
│
├── api/                           # FastAPI gateway
│   ├── app.py
│   ├── routes.py
│   └── schemas.py
│
├── cli/                           # CLI tool
│   └── main.py
│
├── vscode/                        # VS Code extension (TypeScript)
│   ├── src/extension.ts
│   └── package.json
│
├── dashboard/                     # React graph dashboard
│   └── src/
│
├── training/                      # GNN training pipeline
│   ├── train.py
│   ├── evaluate.py
│   └── datasets/
│
├── docs/
│   ├── architecture.md
│   ├── benchmarks.md
│   └── paper/                     # Research paper (LaTeX)
│
├── docker-compose.yml
├── pyproject.toml
└── README.md
```

---

## Installation — Full System

### Prerequisites
- Python 3.10+
- [Ollama](https://ollama.ai) installed and running
- 16GB+ RAM recommended
- NVIDIA GPU optional (CPU fallback available)

### Setup

```bash
# Clone
git clone https://github.com/harshkv/codesense.git
cd codesense

# Install
pip install -e ".[full]"

# Pull LLM models
ollama pull deepseek-coder:6.7b
ollama pull mistral:7b

# Start API server
python api/app.py --host 0.0.0.0 --port 8000

# Or with Docker
docker-compose up
```

---

## Roadmap

- [x] CPG builder (Python + JavaScript)
- [x] GIN + GraphSAGE implementation
- [x] ChromaDB embedding store
- [x] Offline RAG pipeline (DeepSeek Coder + Mistral)
- [x] Vulnerability scanner
- [x] `pip install codesense-core`
- [x] VS Code extension
- [x] React graph dashboard
- [ ] C++ and Java support
- [ ] arXiv paper submission
- [ ] Multi-GPU training
- [ ] Kubernetes deployment
- [ ] IDE plugins (JetBrains, Neovim)
- [ ] Dynamic analysis integration

---

## Paper

**CodeSense: Graph-Native Code Intelligence via Code Property Graphs and Inductive GNNs for Offline Developer Tooling**

*Harsh Kumar Verma · SIRT Bhopal · Machine Learning Intern, Ministry of Defence, Govt. of India*

> We present CodeSense, a graph-native code intelligence system that constructs Code Property Graphs from source repositories and applies a hybrid GIN + GraphSAGE architecture to generate structurally-aware embeddings. Unlike text-based approaches, CodeSense captures control flow, data flow, and call relationships as first-class features, enabling accurate code search, clone detection, and vulnerability identification. The system is designed for offline deployment in air-gapped environments, with a fully local LLM inference stack and incremental graph indexing.

*Manuscript in preparation. Target venue: MSR 2026 / ASE 2026.*

---

## Related Work

This project builds on and extends:
- **GNN Malware Framework** (SIH 2025) — the same GIN + GraphSAGE architecture applied to binary analysis: [github.com/harshkv/malware-gnn](https://github.com/harshkv/malware-gnn)
- **ARIA Offline LLM System** — the offline LLM infrastructure powering CodeSense's intelligence layer, built and battle-tested at Ministry of Defence

---

## Contributing

Contributions welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a PR.

For major features, open an issue first to discuss the approach.

---

## License

MIT License. See [`LICENSE`](LICENSE).

---

## Author

**Harsh Kumar Verma**
Third-year B.Tech CS · SIRT Bhopal · Machine Learning Intern, Ministry of Defence, Govt. of India

[harsh9760verma@gmail.com](mailto:harsh9760verma@gmail.com) · [GitHub](https://github.com/harshkv) · [LinkedIn](https://linkedin.com/in/harshkv)

---

<div align="center">
<sub>Built with the same engineering discipline that runs production AI systems inside India's Ministry of Defence.</sub>
</div>
