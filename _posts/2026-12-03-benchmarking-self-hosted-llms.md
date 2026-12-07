---
layout: post
header:
  teaser: /assets/images/linkedin.png
  icon: fas fa-fw fa-gauge-high
author: "Mahdi Mohseni"
title: "Benchmarking Self-Hosted LLMs: From GPU Saturation to SLO-Based Capacity Planning"
date: 2026-12-03
tags: ["LLMOps",
"vLLM",
"Quantization",
"GPU_Benchmarking",
"Capacity_Planning",
"Prometheus",
"Grafana",
"Observability"
]
description: "Benchmarking GPU capacity to identify the most cost-effective GPU that meets customer SLO requirements for private LLM deployments, using an end-to-end LLMOps monitoring and benchmarking pipeline built with llama.cpp, vLLM, Prometheus, GuideLLM and Grafana.
"
draft: false
---


Objective: Benchmark GPU capacity to identify the most cost-effective GPU that meets customer SLO requirements for private LLM deployments.

The stack: an end-to-end LLMOps monitoring and benchmarking pipeline:
llama.cpp (GGUF conversion and quantization: 15.2 -> 4.7 GB) -> vLLM (inference and serving) -> Prometheus (GPU and inference metrics) -> GuideLLM (load testing and concurrency sweeps) -> Grafana (monitoring and visualization).

Example SLO: TTFT p95 ≤ 1 s; ITL p95 ≤ 50 ms (approximately 20 tokens/s per user). At one request per minute per active user, SLO-compliant throughput on a 12 GB laptop GPU translates to approximately 30 active users, depending on traffic patterns.


[Read more ...](https://www.linkedin.com/posts/mohsenim_llmops-quantization-vllm-ugcPost-7534177964599447552-GTMB/)
