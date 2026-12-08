---
title: "Characterizing Embodied AI Agents on Shared GPUs"
excerpt: "Tracing harness for a 4-model embodied agent on A100 and Jetson Thor. Pairing VLM replicas with VLA batching raised throughput 20%."
collection: portfolio
date: 2026-10-01
---

A measurement study of a four-model embodied-AI agent sharing a GPU. The question is where episode time actually goes, and which serving tricks move it.

Highlights
======
- Tracing proxy and harness on A100 GPUs and Jetson Thor.
- Models take 17% of episode time on A100 and 40% on Thor. VLA kernels sit idle for 69% of each call.
- Pairing VLM replicas with cross-episode VLA batching raised throughput 20%. Either change alone stayed under 6%.
- Lazy artifact I/O cut episode time 12.6%. Share-based bounds held for every optimization we tried.

Stack: Python, PyTorch, CUDA, MuJoCo.
