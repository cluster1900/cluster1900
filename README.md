<p align="center">
  <img src="./assets/profile-banner.jpg" alt="Hawk Wu AI systems workspace banner" width="100%" />
</p>

<h1 align="center">Hawk Wu / cluster1900</h1>

<p align="center">
  <strong>AI systems architect | LLM training and inference | Exchange and Web3 infrastructure</strong>
</p>

<p align="center">
  I am a software architect and backend engineer with extensive experience building high-concurrency, high-availability products.<br/>
  I have worked across social and media platforms, healthcare IM, exchanges, multi-chain wallets, DEX infrastructure, distributed systems, coding agents, and applied AI.
</p>

<p align="center">
  I like difficult systems because they force the important questions into the open: what is the source of truth, what happens when a dependency fails, how do we observe the system, and can another engineer reproduce the result?<br/>
  My current work connects those questions across model training, model serving, agent products, and on-chain infrastructure.
</p>

<p align="center">
  <a href="https://apexolab.com"><img src="https://img.shields.io/badge/Website-apexolab.com-0A66C2?style=flat-square" alt="Website" /></a>
  <a href="https://cluster1900.github.io/vllm_reader/"><img src="https://img.shields.io/badge/vLLM%20Reader-vllm__reader-4C6FFF?style=flat-square" alt="vLLM Reader" /></a>
  <a href="https://cluster1900.github.io/apexo-code/"><img src="https://img.shields.io/badge/Apexo%20Code-apexo--code-FF6B35?style=flat-square" alt="Apexo Code" /></a>
  <a href="https://github.com/cluster1900/mini-llm"><img src="https://img.shields.io/badge/Mini%20LLM-mini--llm-00A67E?style=flat-square" alt="Mini LLM" /></a>
  <a href="https://x.com/Wu005887"><img src="https://img.shields.io/badge/X-@Wu005887-111111?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://github.com/cluster1900"><img src="https://img.shields.io/badge/GitHub-cluster1900-24292F?style=flat-square&logo=github" alt="GitHub" /></a>
</p>

---

## What I am building now

### Featured · [Mini Kimi K3 (`mini-llm`)](https://github.com/cluster1900/mini-llm)

1.15B sparse Latent MoE + hybrid linear/sparse-full attention + multimodal vision-language model (**Mini Kimi K3 v1**), built and trained end-to-end from scratch on **3× Tesla V100-SXM2 32GB**.

| | |
| :--- | :--- |
| **Links** | [GitHub](https://github.com/cluster1900/mini-llm) · [Hugging Face weights](https://huggingface.co/HawkWu525/Mini-Kimi-K3-1.15B-v1) · [Release v1.0](https://github.com/cluster1900/mini-llm/releases/tag/v1.0) |
| **Architecture** | 1.15B total / 159.4M active parameters; 13 layers (9 KDA + 4 gated NoPE MLA/CSA2, chunked incremental KV cache); Latent MoE (256 routed top-6 + 2 shared experts); 4-way mHC, Engram, MTP; built-in **MoonViT-V2** (17.35M params; 224×224 RGB → 64 visual tokens) |
| **Pipeline** | SPDX-verified provenance & 13-gram decontamination → 10B 2K pretraining → 8K extension (154.8M tokens; 8K NIAH 36% → 98%) → bilingual SFT v2 → length-normalized DPO v2 → online verifiable GRPO → MoonViT Stage 1 & 2 → frozen-vision GRPO → flagship **`mini-k3-v1-1.15b-vl-8k`** |
| **Verified results** | 2K / 4K / 8K 5-depth NIAH **150/150 (100%)**; exact text & multimodal 10-step KV-cache equivalence; CLEVR **48.8%** vs **20.0%** blind (+28.7 pp), Visual7W **23.3%** vs **10.0%** (+13.3 pp); 8K FP16 inference **5.87 GiB** (5.28 GiB image-text) |

### Current focus

| Focus | Summary |
| :--- | :--- |
| **[vllm_reader](https://github.com/cluster1900/vllm_reader)** | Source-level research and runnable experiments for vLLM V1, covering request lifecycle, Engine and EngineCore, scheduling and continuous batching, KV cache and PagedAttention, model execution, async execution and CUDA Graphs, distributed inference, and performance analysis. The [documentation site](https://cluster1900.github.io/vllm_reader/) provides the reading path and rendered examples. |
| **LLM inference infrastructure** | Deploying Qwen3.6-35B-A3B FP16 on Ascend NPUs, comparing monolithic and disaggregated Prefill/Decode serving with K3s, GitOps, observability, and benchmarks. |
| **Coding Agent** | Developing a practical Rust-based agent harness and exploring tools, memory, context management, evaluation, and reliable execution workflows. |
| **Robust speech recognition** | Working with Qwen3 1.7B ASR, baseline inference, WER/CER evaluation, LoRA, and routing experiments. |
| **Deriw** | Building an AI-operable decentralized perpetual exchange on a dedicated Ethereum L3, spanning smart contracts, cross-chain flows, trading infrastructure, and agent skills. |
| **Sports AI** | Private product work combining agents, sports data, analysis, and user-facing intelligence. |

---

## Selected work

| Project | What it explores | Stack |
| :--- | :--- | :--- |
| **[mini-llm](https://github.com/cluster1900/mini-llm)** · [weights](https://huggingface.co/HawkWu525/Mini-Kimi-K3-1.15B-v1) | **Mini Kimi K3 v1** — 1.15B sparse MoE + hybrid KDA/MLA + MoonViT-V2, end-to-end from 10B pretraining and 8K context extension through SFT, DPO, and GRPO | Python, PyTorch, CUDA, NCCL |
| [vllm_reader](https://github.com/cluster1900/vllm_reader) · [docs](https://cluster1900.github.io/vllm_reader/) | vLLM V1 source architecture, request scheduling, KV cache, execution, distributed inference, and performance experiments | Python, PyTorch, vLLM, CUDA |
| [Deriw](https://github.com/deriwfi) | An AI-operable perpetual DEX, dedicated Ethereum L3, cross-chain flows, and on-chain trading skills | Solidity, Go, JavaScript |
| [APDEX](https://github.com/cluster1900/apdex) | An independently engineered multi-chain DEX backend and trading infrastructure project | Go, Node.js, Solana Anchor |
| [ai-engineering-from-scratch-zh](https://github.com/cluster1900/ai-engineering-from-scratch-zh) | A practical Chinese AI engineering course, from linear algebra to agent systems | Python, TypeScript, Rust, Julia |
| [apexo-code](https://github.com/cluster1900/apexo-code) · [site](https://cluster1900.github.io/apexo-code/) | Apexo: an open-source, general-purpose coding agent (TUI, Web & Desktop) with autonomous goals, workflows, persistent memory, command sandboxing, and first-class Gemini, Grok, and multi-provider support | TypeScript, Bun, Rust, Electron, LLM agents |
| [lora-asr](https://github.com/cluster1900/lora-asr) | Robust ASR based on Qwen3 1.7B, with an evaluation-first path toward LoRA and routing | Python, Transformers |
| [eip7702-fulldemo](https://github.com/cluster1900/eip7702-fulldemo) | A complete EIP-7702 gasless transaction demo | Solidity |
| [ai-engineering-interview-questions-CN](https://github.com/cluster1900/ai-engineering-interview-questions-CN) | Chinese AI engineering interview questions and answers | Markdown |

---

## Engineering track record

| Period / org | Scope |
| :--- | :--- |
| **CoinW** — blockchain and exchange infrastructure | Currently building wallet and on-chain services, including node access, chain data, transaction broadcasting, scanners, asset aggregation, market and coin services, gateway boundaries, signer integration, and reusable chain adapters. |
| **Bitget and KuCoin Wallet platforms** | Designed and operated multi-chain wallet capabilities across 100+ chains and 100+ DEXs, covering DEX aggregation, routing, Market Registry, EVM and UTXO parsing, signing, broadcasting, asset accuracy, retries, and operational alerts. |
| **Chengdu Medlinker** — senior engineer | Led architecture and platform work for healthcare IM, including nearly 300 services, service governance, automated delivery, and an IM system supporting 1M+ concurrent users and 1B+ persisted chat records. |
| **Starmaker** — Golang Expert | Built backend systems for social, audio, video, live-streaming, content distribution, media processing, gateways, monitoring, recommendation, and moderation. |
| **Earlier roles** | Developed high-concurrency services for social products, content and file platforms, business systems, monitoring, and security checks. |

Across these roles I have designed and operated multi-chain wallet foundations, EVM and UTXO scanners, signing and broadcasting systems, cross-chain swap services, DEX aggregation, market data pipelines, certificate and domain automation, service-mesh platforms, and application-security tooling.

---

## How I work

| Principle | In practice |
| :--- | :--- |
| **Start from invariants** | Define ownership, state transitions, failure modes, and acceptance checks before optimizing implementation details. |
| **Keep data traceable** | Record source, version, license, hashes, processing scripts, statistics, and evaluation boundaries when data influences a model or a product. |
| **Make production behavior visible** | Use metrics, logs, checkpoints, smoke tests, reproducible commands, and recovery paths so that a running process is not mistaken for a completed result. |
| **Write for the next engineer** | Keep architecture decisions, trade-offs, failed experiments, and operational procedures close to the code. |

---

## Areas of depth

| Domain | Topics |
| :--- | :--- |
| **AI and model systems** | LLM development, model training, MoE, MLA, KDA, tokenizer and data pipelines, coding agents, RAG, memory, tool use, evaluation loops, LoRA, ASR, inference serving, long-context experiments, AI-native product workflows. |
| **Crypto and Web3** | Exchange systems, wallet infrastructure, EVM, UTXO, Solidity, DEX aggregation, perpetual markets, L3 rollups, account abstraction, gasless transactions, chain indexing, multi-chain assets, signing, broadcasting, cross-chain execution. |
| **Distributed systems** | Go and Rust services, high-concurrency architecture, TCP/UDP/HTTP, Redis, MongoDB, MySQL, Elasticsearch, Kubernetes, K3s, service mesh, observability, CI/CD, GitOps, AWS operations. |

---

## Toolbox

<p align="center">
  <strong>Languages &amp; protocols</strong><br/>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3176C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity" />
</p>

<p align="center">
  <strong>AI &amp; model systems</strong><br/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square" alt="Transformers" />
  <img src="https://img.shields.io/badge/Qwen-615CED?style=flat-square" alt="Qwen" />
  <img src="https://img.shields.io/badge/LoRA%20%2F%20QLoRA-0F9D8A?style=flat-square" alt="LoRA / QLoRA" />
  <img src="https://img.shields.io/badge/LLM%20Agents-FF6B35?style=flat-square" alt="LLM Agents" />
  <img src="https://img.shields.io/badge/RAG-4C6FFF?style=flat-square" alt="RAG" />
  <img src="https://img.shields.io/badge/ASR-00897B?style=flat-square" alt="ASR" />
  <img src="https://img.shields.io/badge/Model%20Serving-6A5ACD?style=flat-square" alt="Model Serving" />
  <img src="https://img.shields.io/badge/Model%20Evaluation-D1495B?style=flat-square" alt="Model Evaluation" />
</p>

<p align="center">
  <strong>Infrastructure &amp; Web3</strong><br/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/K3s-FFC61C?style=flat-square&logo=k3s&logoColor=black" alt="K3s" />
  <img src="https://img.shields.io/badge/Ascend%20NPU-C7000B?style=flat-square" alt="Ascend NPU" />
  <img src="https://img.shields.io/badge/Web3-7B2CBF?style=flat-square" alt="Web3" />
</p>

---

## Find me

<p align="center">
  <a href="https://apexolab.com">apexolab.com</a> ·
  <a href="https://cluster1900.github.io/vllm_reader/">vLLM Reader</a> ·
  <a href="https://cluster1900.github.io/apexo-code/">Apexo Code</a> ·
  <a href="https://github.com/cluster1900/mini-llm">Mini LLM</a> ·
  <a href="https://x.com/Wu005887">@Wu005887</a> ·
  <a href="https://github.com/cluster1900">github.com/cluster1900</a>
</p>