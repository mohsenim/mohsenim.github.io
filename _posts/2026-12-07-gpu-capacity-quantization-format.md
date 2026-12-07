---
layout: post
header:
  teaser: /assets/images/linkedin.png
  icon: fas fa-fw fa-microchip
author: "Mahdi Mohseni"
title: "GPU Capacity & Quantization: the Format Matters for LLM Inference"
date: 2026-12-07
tags: ["Quantization",
"vLLM",
"AWQ",
"GGUF",
"LLMOps",
"GPU_Benchmarking",
"Capacity_Planning",
"Inference_Optimization"
]
description: "GGUF is well suited to CPU/hybrid setups, but when used for quantization and served through vLLM, it uses the GPU inefficiently. Keeping the same model, GPU and vLLM setup but replacing GGUF Q4_K_M with 4-bit AWQ increased SLO-compliant capacity from about 30 to 240 active users.
"
draft: false
---


GGUF is well suited to CPU/hybrid setups, but when used for quantization and served through vLLM, it uses the GPU inefficiently.

In my last post, I benchmarked a self-hosted LLM (EnvGPT) on an RTX 5070 GPU using GGUF (Q4_K_M) with GuideLLM + Prometheus + Grafana. I kept the exact same model, GPU and vLLM setup, but replaced GGUF Q4_K_M with 4-bit AWQ (using llm_compressor and calibrating the model on its fine-tuning data). vLLM runs AWQ models with 4-bit kernels optimized for NVIDIA GPUs.

At one request per minute per active user, GGUF handled about 30 users, while AWQ handled 240, depending on traffic patterns.


[Read more ...](https://www.linkedin.com/posts/mohsenim_gguf-envgpt-q4abrkabrm-ugcPost-7535711709458620418-31d6/)
