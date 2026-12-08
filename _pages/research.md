---
permalink: /research/
title: "Research"
---

I work on systems where AI agents meet hardware and robots: scheduling RTL builds onto FPGAs, checking agent-generated RTL, and training vision-language-action policies from demonstrations.

Formal methods and hardware
======
**Graduate research assistant**  
Columbia University, [Formal Methods and Reasoning Group (FoRG)](https://www.cs.columbia.edu/~ms6147/), Sep 2026 – present

I am building the backend for Manhattan Reasoning, a cloud platform where users and AI agents run RTL on FPGAs. The job path is a FastAPI/Redis orchestrator that schedules RTL-to-bitstream builds across 7 FPGA boards. To catch bugs in agent-generated RTL I am designing cocotb protocol checkers, SVA assertions, and mutation tests. I am also architecting a reprogrammable protocol-emulator ASIC with a PIO-style I/O core for Jane Street Tiny Tapeout.

Vision-language-action and manipulation
======
**Research intern**  
Shanghai Jiao Tong University, SIRIUS Lab, June–Sep 2026  
Advisor: [Yutong Ban](https://sirius.sjtu.edu.cn/people.html)

I set up bimanual SO-101 teleoperation with wrist and RealSense cameras and collected 100+ towel-folding demonstrations. I merged sharded LeRobot recordings into unified training sets (including feature-schema mismatches across shards), trained a two-stage InternVL3-1B vision-language-action policy on multi-GPU servers with bf16 and FlashAttention, and ran human-in-the-loop policy rollouts with teleop takeover to collect intervention data for offline RL.

Honors thesis
======
**Joint-tuning dynamics and functional maps in visual cortex**  
Brandeis University, 2024–2026  
Advisor: [Stephen D. Van Hooser](https://www.brandeis.edu/biology/faculty/van-hooser-stephen.html) ([lab](https://www.vhlab.org/))

I wrote and defended a senior honors thesis on joint-tuning dynamics and functional maps in visual cortex. The analysis sits on a MATLAB/Python pipeline that turns terabytes of 2-photon calcium imaging into memory-mapped binaries. I also maintained GitHub Actions CI/CD for the open-source MATLAB toolboxes `vhlab-toolbox` and NDI-matlab.

Publications
======
- Wan, Z. Honors thesis on joint-tuning dynamics and functional maps in visual cortex. Brandeis University, 2026.

[Portfolio](/portfolio/) · [CV](/cv/) · [Download PDF](/files/Resume_Zixin_Wan.pdf)
