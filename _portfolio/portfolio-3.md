---
title: "DistIE: LLM Inference Server"
excerpt: "Go gRPC gateway, Python GPU worker, and a C++ KV allocator. Continuous batching raised throughput 24×; CUDA Graphs cut p50 TPOT from 29.8 ms to 22.7 ms."
collection: portfolio
date: 2026-10-01
---

An LLM inference server split across a Go gateway, a Python GPU worker, and a C++ KV block allocator. The goal is continuous batching over a paged cache without drifting from Hugging Face outputs.

Highlights
======
- Go gRPC gateway, Python GPU worker, C++ KV block allocator.
- Throughput up 24× via continuous batching over a paged KV cache. Outputs match Hugging Face exactly.
- 83% of vLLM on A100. The high-concurrency gap traces to CPU kernel-launch overhead.
- Batched decode captured as CUDA Graphs: +33% throughput, p50 TPOT from 29.8 ms to 22.7 ms.

Stack: Go, Python, C++, gRPC, PyTorch, CUDA Graphs.
