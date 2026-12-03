---
title: "Brief Halo Proposal"
date: 2026-12-02
---

For HALO I plan to work on a more intelligent pick up / drop off fine-tune of `Qwen3-VL-32B-Instruct`. The [Alpamayo2 Super](https://huggingface.co/blog/JonnaMat/alpamayo2-super) architecture comprises of a `Qwen3-VL-32B` backbone through `Cosmos 3 Super`. This can be confirmed on [HF](https://huggingface.co/nvidia/Alpamayo2-Super/tree/main) via the `config.json`. Halo already supports dense Qwen3-VL at the family level, but the full `Alpamayo2 Super` would require a whole model integration into HALO. As a low watermark, I plan to use the VLM to decide the pickup / drop-off task. Full trajectories from `Alpamayo2 Super` are a high watermark.
