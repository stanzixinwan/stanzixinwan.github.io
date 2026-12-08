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
  GPA: 3.76 / 4.00, *magna cum laude*, Dean's List  
  Coursework: Machine Learning, Natural Language Processing, Foundations of LLMs, Computer Systems, Software Development, Data Structures, Statistics, Linear Algebra, Discrete Maths

Experience
======
- **Graduate Research Assistant**, Formal Methods and Reasoning Group (FoRG), Columbia University, New York, NY  
  Sep 2026 – present  
  - Building the backend for Manhattan Reasoning, a cloud platform where users and AI agents run RTL on FPGAs.
  - Developing a FastAPI/Redis job orchestrator that schedules RTL-to-bitstream builds across 7 FPGA boards.
  - Designing cocotb protocol checkers, SVA assertions, and mutation tests to catch bugs in agent-generated RTL.
  - Architecting a reprogrammable protocol-emulator ASIC with a PIO-style I/O core for Jane Street Tiny Tapeout.

- **Research Intern**, SIRIUS Lab, Shanghai Jiao Tong University, Shanghai, China  
  June 2026 – Sep 2026  
  - Set up bimanual SO-101 teleoperation with wrist and RealSense cameras and collected 100+ towel-folding demonstrations.
  - Merged sharded LeRobot recordings into unified training sets, debugging feature-schema mismatches.
  - Trained a two-stage InternVL3-1B-based VLA policy on multi-GPU servers with bf16 and FlashAttention.
  - Ran human-in-the-loop policy rollouts with teleop takeover to collect intervention data for offline RL.

- **Research Assistant**, Van Hooser Lab, Brandeis University, Waltham, MA  
  Sep 2024 – May 2026  
  - Built a MATLAB/Python pipeline converting terabytes of 2-photon imaging data into memory-mapped binaries.
  - Maintained GitHub Actions CI/CD for open-source MATLAB toolboxes (`vhlab-toolbox`, NDI-matlab).
  - Authored and defended an honors thesis on joint-tuning dynamics and functional maps in visual cortex.

Projects
======
- **AssetOpsBench: Agent Harness** · Python, DSPy, vLLM, GCP, MCP, CouchDB  
  - Leading a student team with IBM Research building an LLM agent harness for ambiguous maintenance queries.
  - Beat IBM’s reference agent 0.58 vs. 0.44 (p < 0.05); a 9B open model ties Claude Opus at 1/200 the cost.
  - Cut 9B failed-code runs from 15/23 to 2/23 via reply-code recovery, exact-row prompts, and string checks.
  - Self-hosted Qwen 3.5 9B on vLLM (GCP L4); profiled TTFT/TPOT and found decoding bandwidth-bound.

- **Characterizing Embodied AI Agents on Shared GPUs** · Python, PyTorch, CUDA, MuJoCo  
  - Built a tracing proxy and harness profiling a 4-model embodied-AI agent on A100 GPUs and Jetson Thor.
  - Showed models take 17% of episode time on A100 vs. 40% on Thor; VLA kernels idle 69% of each call.
  - Raised throughput 20% by pairing VLM replicas with cross-episode VLA batching; each alone gave under 6%.
  - Cut episode time 12.6% via lazy artifact I/O; derived share-based bounds that held for every optimization.

Skills
======
- **Languages:** Python, Java, C/C++, JavaScript, Go, C#, SQL, MATLAB, Bash
- **Backend & web:** FastAPI, gRPC/Protobuf, REST APIs, Node.js, React
- **Infra & tools:** Linux, Docker, Redis, PostgreSQL, Git, GitHub Actions (CI/CD)
- **ML & AI:** PyTorch, FlashAttention, CUDA Graphs, Hugging Face, LoRA, FAISS
