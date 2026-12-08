---
title: "AssetOpsBench: Agent Harness"
excerpt: "LLM agent harness for ambiguous maintenance queries. Beat IBM’s reference agent 0.58 vs. 0.44; a 9B model ties Claude Opus at 1/200 the cost."
collection: portfolio
date: 2026-11-01
---

Student team project with IBM Research. The harness answers ambiguous industrial-maintenance queries: it has to recover from bad tool replies, hit the right rows, and keep a small open model from emitting code that fails.

Highlights
======
- Beat IBM’s reference agent, 0.58 vs. 0.44 (p < 0.05).
- A 9B open model ties Claude Opus at about 1/200 the cost.
- Cut 9B failed-code runs from 15/23 to 2/23 with reply-code recovery, exact-row prompts, and string checks.
- Self-hosted Qwen 3.5 9B on vLLM (GCP L4). TTFT/TPOT profiling showed decoding is bandwidth-bound.

Stack: Python, DSPy, vLLM, GCP, MCP, CouchDB.
