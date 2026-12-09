---
permalink: /research/
title: "Research"
---

I work on ML systems for agents and models that share real hardware: embodied-AI serving on GPUs, checks on agent-generated RTL, and vision-language-action training.

Embodied AI on shared GPUs
======
**Student researcher**  
Columbia University, advisor: Prof. Zishen Wan, Sep 2026 – present

I study multi-model embodied-AI agents that share a GPU, and I am writing a first-author paper for ISPASS 2027. Tracing tools in PyTorch, CUDA, and Nsight profile a 4-model agent on A100 and Jetson Thor/Orin. Combining cross-episode VLA batching with VLM model replicas raised throughput 19%. Moving mask selection on-GPU cut segmentation latency 14× and removed a 0.8 GB copy. Edge GPUs saturate at 4–8 concurrent episodes, versus 16+ on A100, so the same batching stops helping.

Formal methods and hardware
======
**Graduate research assistant**  
Columbia University, [Formal Methods and Reasoning Group (FoRG)](https://www.cs.columbia.edu/~ms6147/), Sep 2026 – present

I build cocotb protocol checkers, SVA assertions, and mutation tests that catch bugs in agent-generated RTL. I also designed a reprogrammable protocol-emulator ASIC with a PIO-style core for Jane Street Tiny Tapeout.

Vision-language-action
======
**Research intern**  
Shanghai Jiao Tong University, SIRIUS Lab, Jun–Sep 2026

I built a data pipeline that merges sharded 100+ robot recordings into unified training sets and fixes schema mismatches across shards. I then ran multi-GPU training of a 1B vision-language-action model with bf16 and FlashAttention.

Imaging pipelines
======
**Research assistant**  
Brandeis University, Van Hooser Lab, Sep 2024 – May 2026  
Advisor: [Stephen D. Van Hooser](https://www.brandeis.edu/biology/faculty/van-hooser-stephen.html) ([lab](https://www.vhlab.org/))

I built a Python/MATLAB pipeline that converts terabytes of imaging data into memory-mapped binaries, and contributed independent repositories to the open-source libraries `vhlab-toolbox` and NDI-matlab.

Papers
======
- Wan, Z. Multi-model embodied-AI agents on shared GPUs. First-author paper for ISPASS 2027.

[Portfolio](/portfolio/) · [CV](/cv/) · [Download PDF](/files/Resume_Zixin_Wan.pdf)
