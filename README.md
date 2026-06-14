<p align="center">
  <img src="https://img.shields.io/badge/AETHER--RAG-v1.0-blueviolet?style=for-the-badge&logo=ethereum&logoColor=white" alt="AETHER-RAG v1.0"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"/>
  <img src="https://img.shields.io/badge/Domain-Web3%20%7C%20Smart%20Contracts-orange?style=for-the-badge&logo=solidity&logoColor=white" alt="Domain"/>
  <img src="https://img.shields.io/badge/Status-Open%20Source-brightgreen?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="Open Source"/>
</p>

<h1 align="center">
  🌌 AETHER-RAG
</h1>

<h3 align="center">
  <em>A Domain-Specific Retrieval Core with Typed Evidence Bundles<br/>and an Epistemic Sufficiency Gate for Smart Contract &amp; Web3 Application Generation</em>
</h3>

<p align="center">
  <strong>Yakup Bilen</strong> · Computer Engineer · <a href="https://ludopoly.io">Ludopoly</a>
</p>

<p align="center">
  <a href="#-key-results">Key Results</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-how-to-cite">How to Cite</a> •
  <a href="#-contributing">Contributing</a> •
  <a href="#-contact">Contact</a>
</p>

---

## 📄 About

**AETHER-RAG** is an open-source research paper that introduces a **domain-specific retrieval-augmented generation (RAG) core** purpose-built for the smart contract and Web3 application ecosystem. Unlike conventional RAG pipelines that rely solely on surface-level document similarity, AETHER-RAG reformulates the retrieval decision as a **structurally measurable, multidimensional evidence bundle selection** — ensuring that every piece of evidence entering the generation pipeline is canonically correct, provenance-verified, and epistemically sufficient.

> **📥 Read the full paper:** [`main.pdf`](./main.pdf)

This repository hosts the complete whitepaper. The paper, methodology, and all documented findings are released under the **MIT License** — anyone is free to use, adapt, extend, and build upon this work.

---

## 🎯 The Problem

Large language models generating smart contracts face critical challenges:

| Challenge | Impact |
|:----------|:-------|
| ❌ **Canonical Confusion** | Models confuse similar-looking EIP/ERC standards, generating non-compliant contracts |
| ❌ **Missing Security Obligations** | Reentrancy guards, storage collision checks, and signature validators are omitted |
| ❌ **No Provenance Tracking** | Untraceable information sources lead to unreliable deployment recipes |
| ❌ **No Sufficiency Auditing** | No deterministic signal exists for whether evidence is complete before generation |

Traditional hybrid RAG asks *"Which document is the most similar?"* — but the correct question for production-ready smart contract generation is:

> ***"Which evidence can be considered sufficient together, at which build stage, for which platform target, and with which security obligations met?"***

---

## 🏗️ Architecture

AETHER-RAG consists of **six core components** working in concert:

```
┌─────────────────────────────────────────────────────────────────┐
│                     USER QUERY                                  │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
              ┌────────────────┐
              │    Query       │
              │ Normalization  │
              └───────┬────────┘
                      ▼
        ┌──────────────────────────┐
        │  Query-Build Contract    │
        │  (Aq, Sq, Pq, Gq, Λq,   │
        │   Cq, Bq)               │
        └────────────┬─────────────┘
                     ▼
    ┌────────────────────────────────────┐
    │  Adaptive Modality + Agent Gate    │
    │  5 agent perspectives · pilot score│
    └──┬──────┬──────┬──────┬───────────┘
       ▼      ▼      ▼      ▼
   ┌──────┐┌──────┐┌──────┐┌──────┐      ┌──────────────┐
   │Vector││Graph ││Regis-││Plat- │◄────►│   Typed      │
   │Search││Search││try/  ││form/ │      │  Artifact    │
   │      ││      ││Risk  ││Prod  │      │ Hypergraph   │
   └──┬───┘└──┬───┘└──┬───┘└──┬───┘      │   (TAH)      │
      └───┬───┘───┬───┘───┬───┘           └──────────────┘
          ▼       ▼       ▼
   ┌───────────────────────────┐
   │  Greedy Bundle Selection  │
   │  F(B|q) objective function│
   └────────────┬──────────────┘
                ▼
   ┌───────────────────────────┐
   │  Epistemic Sufficiency    │    ──► PASS ──► Generation Module
   │        Gate               │
   │  τ_slot, τ_support,       │    ──► FAIL ──► Focused Expansion
   │  τ_canon, τ_prov, τ_cons  │                  or Fallback
   └───────────────────────────┘
```

### Component Breakdown

| Component | Purpose |
|:----------|:--------|
| **Query-Build Contract (QBC)** | Defines not just intent, but *which artifacts* make an answer complete — covering canonical anchors, security obligations, platform targets, build-stage needs, and evidence types |
| **Typed Artifact Hypergraph (TAH)** | Domain-specific knowledge graph encoding canonical relationships between standards, contracts, platforms, and security patterns |
| **Adaptive Modality & Agent Gate** | Runs 4 parallel retrieval pipelines, reweighted by 5 agent perspectives (security, architect, platform, deployment, cost) |
| **Bundle Objective Function** | Multinomial scoring function combining canonicality, provenance, platform alignment, build-stage alignment, agent consensus, and contradiction penalty |
| **Epistemic Sufficiency Gate** | Pre-generation audit ensuring target slot coverage, cross-support, canonicality, provenance, and consensus thresholds are met |

---

## 📊 Key Results

Evaluated on a **live REST benchmark** of **100 canonical queries × 4 modes = 400 observations** across 9 smart contract categories:

### Performance Comparison

| Metric | Naive Vector | Graph Only | Fixed Hybrid RRF | **AETHER-RAG** |
|:-------|:----------:|:----------:|:----------------:|:-------------:|
| **Canonicality** | 0.68 | 0.83 | 0.78 | **1.00** ✅ |
| **Provenance** | 0.75 | 0.70 | 0.76 | **0.88** |
| **Slot Coverage** | 0.84 | 0.76 | 0.93 | **0.95** |
| **Cross Support** | 0.65 | 0.50 | 0.74 | **0.82** |
| **Sufficiency Pass Rate** | 0.39 | 0.61 | 0.65 | **0.96** 🚀 |
| **Bundle Objective** | 0.61 | 0.59 | 0.67 | **0.74** |
| **Canonical Error @1** | 0.32 | 0.17 | 0.22 | **0.00** 🎯 |

### Highlights

- 🎯 **Zero canonical error** — AETHER-RAG completely eliminates canonical top-1 errors
- 🚀 **96% sufficiency pass rate** — compared to 39% (vector), 61% (graph), 65% (RRF)
- 📈 **96% positive delta rate** on bundle objective vs naive vector
- ✅ **Canonicality upper bound** reached in all 9 benchmark categories
- 🔬 **Consistent per-case improvement** — not just on averages, but across individual queries

---

## 🗂️ Benchmark Categories

The evaluation covers **9 domain-specific categories** spanning the full smart contract ecosystem:

```
📁 Smart Contract & Web3 Categories
├── 🔷 Standard Compliance (EIP/ERC)
├── 🔒 Smart Contract Security
├── ⬆️  Upgrade & Governance (Proxy Patterns)
├── 👤 Account Abstraction (ERC-4337)
├── 💰 Tokens & Decentralized Finance (DeFi)
├── 🖼️  NFT Marketplaces
├── 🔧 Platform SDKs
├── 🚀 Production Operations
└── 🕸️  Typed Hypergraph Queries
```

---

## 🚀 Getting Started

### Read the Paper

```bash
# Clone the repository
git clone https://github.com/etherbiln/AETHER-RAG.git
cd AETHER-RAG

# The full paper is available as:
# main.pdf
```

### Adapt the Method

AETHER-RAG's methodology is designed to be **adaptable to other domains**. To apply it to your own use case:

1. **Define your canonical source index** — Identify the authoritative standards and documents for your domain
2. **Design your typed artifact hypergraph** — Map the relationships between entities in your domain
3. **Configure the QBC template** — Define what constitutes a "complete answer" for your queries
4. **Set sufficiency gate thresholds** — Calibrate τ_slot, τ_support, τ_canon, τ_prov, and τ_cons for your accuracy needs
5. **Build your benchmark** — Create a domain-specific evaluation suite with gold surface definitions

> [!TIP]
> The paper includes detailed formal definitions (Equations 2.1–2.3) and threshold tables (Appendix C) that you can use as a starting template.

---

## 📚 How to Cite

If you use AETHER-RAG in your research or build upon this work, please cite:

```bibtex
@whitepaper{bilen2026aetherrag,
  title     = {AETHER-RAG: A Domain-Specific Retrieval Core with Typed Evidence
               Bundles and an Epistemic Sufficiency Gate for Smart Contract and
               Web3 Application Generation},
  author    = {Bilen, Yakup},
  year      = {2026},
  publisher = {Ludopoly},
  url       = {https://github.com/etherbiln/AETHER-RAG},
  keywords  = {retrieval-augmented generation, smart contract security,
               Web3 application generation, typed evidence bundle,
               knowledge graph}
}
```

---

## 🤝 Contributing

Contributions are welcome and encouraged! This project is **fully open source** under the [MIT License](./LICENSE).

You can contribute by:

- 🔬 **Extending the methodology** to new domains beyond Web3
- 📊 **Reproducing or expanding** the benchmark evaluation
- 🛠️ **Building reference implementations** of the AETHER-RAG core
- 📝 **Improving documentation** or translating the paper
- 💡 **Proposing optimizations** for latency reduction or threshold tuning
- 🐛 **Reporting issues** or suggesting improvements

### How to Contribute

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/your-improvement`)
3. **Commit** your changes (`git commit -m 'Add: your improvement'`)
4. **Push** to the branch (`git push origin feature/your-improvement`)
5. **Open** a Pull Request

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

You are free to:
- ✅ Use commercially
- ✅ Modify and adapt
- ✅ Distribute
- ✅ Use privately
- ✅ Sublicense

---

## 📬 Contact

<table>
  <tr>
    <td align="center" width="120">
      <strong>👤</strong><br/>
      <strong>Author</strong>
    </td>
    <td>
      <strong>Yakup Bilen</strong> — Computer Engineer
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>📧</strong><br/>
      <strong>Email</strong>
    </td>
    <td>
      <a href="mailto:yakupbilen@ludopoly.io">yakupbilen@ludopoly.io</a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>🔗</strong><br/>
      <strong>LinkedIn</strong>
    </td>
    <td>
      <a href="https://www.linkedin.com/in/yakup-bilen-911374239/">linkedin.com/in/yakup-bilen-911374239</a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>🏢</strong><br/>
      <strong>Organization</strong>
    </td>
    <td>
      <a href="https://ludopoly.io">Ludopoly</a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>🐙</strong><br/>
      <strong>GitHub</strong>
    </td>
    <td>
      <a href="https://github.com/etherbiln">@etherbiln</a>
    </td>
  </tr>
</table>

---

<p align="center">
  <sub>Built with ❤️ for the Web3 community by <a href="https://ludopoly.io">Ludopoly</a></sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Made%20with-Research%20%26%20Engineering-blueviolet?style=flat-square" alt="Made with Research"/>
  <img src="https://img.shields.io/badge/Powered%20by-Ludopoly-orange?style=flat-square" alt="Powered by Ludopoly"/>
</p>
