---
layout: archive
title: "CV"
permalink: /cv/
redirect_from:
  - /resume
---

{% include base_path %}

[Download PDF]({{ base_path }}/files/Resume_Zixin_Wan.pdf)

Contact
======
- Phone: 781-547-9050
- Email: [zixinwan04@gmail.com](mailto:zixinwan04@gmail.com)
- GitHub: [stanzixinwan](https://github.com/stanzixinwan)
- LinkedIn: [zixinwan](https://www.linkedin.com/in/zixinwan/)
- Website: [stanzixinwan.github.io](https://stanzixinwan.github.io)

Education
======
- **Columbia University**, New York, NY  
  M.S. in Computer Science, Sep 2026 – Dec 2027 (expected)  
  Coursework: High-Performance Machine Learning, Analysis of Algorithms, AI-native Computing

- **Brandeis University**, Waltham, MA  
  B.S. in Computer Science and Biology, Aug 2022 – May 2026  
  GPA: 3.76 / 4.00, *magna cum laude*  
  Coursework: Machine Learning, Natural Language Processing, Foundations of LLMs, Computer Systems, Software Development, Data Structures, Statistics, Linear Algebra, Discrete Maths

Experience
======
- **Student Researcher**, Columbia University, advisor: Prof. Zishen Wan, New York, NY  
  Sep 2026 – present  
  - Researching multi-model embodied-AI agents on shared GPUs; first-author paper for ISPASS 2027.
  - Built tracing tools (PyTorch, CUDA, Nsight) to profile a 4-model agent on A100 and Jetson Thor/Orin.
  - Raised throughput 19% by combining cross-episode VLA batching with VLM model replicas.
  - Cut segmentation latency 14× by moving mask selection on-GPU, removing a 0.8 GB copy.
  - Showed edge GPUs saturate at 4–8 concurrent episodes vs. 16+ on A100, making batching ineffective.

- **Graduate Research Assistant**, Formal Methods and Reasoning Group (FoRG), Columbia University, New York, NY  
  Sep 2026 – present  
  - Built cocotb protocol checkers, SVA assertions, and mutation tests to catch bugs in agent-generated RTL.
  - Designed a reprogrammable protocol-emulator ASIC with a PIO-style core for Jane Street Tiny Tapeout.

- **Research Intern**, SIRIUS Lab, Shanghai Jiao Tong University, Shanghai, China  
  Jun 2026 – Sep 2026  
  - Built a data pipeline merging sharded 100+ robot recordings into unified training sets, fixing schema mismatches.
  - Ran multi-GPU training of a 1B vision-language-action model with bf16 and FlashAttention.

- **Research Assistant**, Van Hooser Lab, Brandeis University, Waltham, MA  
  Sep 2024 – May 2026  
  - Built a Python/MATLAB pipeline converting terabytes of imaging data to memory-mapped binaries.
  - Contributed independent repositories to the open-sourced libraries `vhlab-toolbox` and NDI-matlab.

Projects
======
- **AssetOpsBench: Agent Harness** · Python, DSPy, vLLM, GCP, MCP, CouchDB · Sep 2026 – present  
  - Built an LLM agent harness for industrial-maintenance queries in a 4-person team mentored by IBM Research.
  - Beat IBM’s reference agent 0.58 vs. 0.44 (same LLM, p < 0.05); a 9B open model tied Claude Opus at $0.01/query.
  - Cut zero-count answers from 15/23 to 2/23 via worked examples, exact-row prompts, and schema checks.
  - Served Qwen 3.5 9B on vLLM (GCP L4); Nsight showed DRAM-bound decode; output caps cut runtime 2.3×.

- **DistIE: LLM Inference Server** · Go, Python, C++, gRPC, PyTorch, CUDA Graphs · Aug 2026 – present  
  - Built an LLM inference server: Go gRPC gateway, Python GPU worker, C++ KV block allocator.
  - Raised throughput 24× via continuous batching over a paged KV cache; output matches HF exactly.
  - Reached 83% of vLLM on A100; traced the high-concurrency gap to CPU kernel-launch overhead.
  - Captured batched decode as CUDA Graphs: +33% throughput, p50 TPOT 29.8 to 22.7 ms.

Skills
======
- **Languages:** Python, C/C++, Java, SQL, Bash, C#, Go, JavaScript
- **ML systems:** PyTorch, CUDA, vLLM, CUDA Graphs, FlashAttention, Hugging Face
- **Backend:** FastAPI, REST, gRPC/Protobuf, Redis, PostgreSQL, Node.js, React
- **Infra & tools:** Linux, Docker, Google Cloud Platform, Git, GitHub Actions (CI/CD)
