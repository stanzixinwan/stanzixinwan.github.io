---
title: "AssetOpsBench: Agent Harness"
excerpt: "LLM agent harness for industrial-maintenance queries. Beat IBM’s reference agent 0.58 vs. 0.44; a 9B model tied Claude Opus at $0.01/query."
collection: portfolio
date: 2026-11-01
---

A 4-person student team mentored by IBM Research. The harness answers industrial-maintenance queries: it has to follow worked examples, hit the right rows, and keep a small open model from returning empty counts.

Highlights
======
- Beat IBM’s reference agent, 0.58 vs. 0.44 (same LLM, p < 0.05).
- A 9B open model tied Claude Opus at $0.01/query.
- Cut zero-count answers from 15/23 to 2/23 with worked examples, exact-row prompts, and schema checks.
- Served Qwen 3.5 9B on vLLM (GCP L4). Nsight showed DRAM-bound decode; output caps cut runtime 2.3×.

Stack: Python, DSPy, vLLM, GCP, MCP, CouchDB.
