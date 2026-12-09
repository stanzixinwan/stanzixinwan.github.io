---
title: "Embodied AI Agents on Shared GPUs"
excerpt: "Tracing a 4-model agent on A100 and Jetson Thor/Orin. VLA batching plus VLM replicas raised throughput 19%. First-author paper for ISPASS 2027."
collection: portfolio
date: 2026-12-01
---

Student researcher at Columbia University (advisor: Prof. Zishen Wan). The question is how a multi-model embodied-AI agent behaves when several episodes share one GPU, and which serving tricks still move throughput.

Highlights
======
- Tracing tools in PyTorch, CUDA, and Nsight for a 4-model agent on A100 and Jetson Thor/Orin.
- Throughput up 19% by combining cross-episode VLA batching with VLM model replicas.
- Segmentation latency down 14× by moving mask selection on-GPU and removing a 0.8 GB copy.
- Edge GPUs saturate at 4–8 concurrent episodes, versus 16+ on A100, so batching stops helping.
- First-author paper for ISPASS 2027.

More context is on the [Research](/research/) page.
