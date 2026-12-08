---
title: "Manhattan Reasoning"
excerpt: "Backend for a cloud platform where users and AI agents run RTL on FPGAs: FastAPI/Redis scheduling across 7 boards, plus checks on agent-written RTL."
collection: portfolio
date: 2026-12-01
---

Graduate research at Columbia’s Formal Methods and Reasoning Group. Manhattan Reasoning is a cloud platform where users and AI agents run RTL on FPGAs. I am building the backend that gets a design from source to a bitstream, and the checks that catch bad agent-written RTL before it lands on a board.

Highlights
======
- FastAPI/Redis job orchestrator scheduling RTL-to-bitstream builds across 7 FPGA boards.
- cocotb protocol checkers, SVA assertions, and mutation tests for agent-generated RTL.
- A reprogrammable protocol-emulator ASIC with a PIO-style I/O core for Jane Street Tiny Tapeout.

More context is on the [Research](/research/) page.
