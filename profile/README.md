<p align="center">
  <a href="https://everxcloud.ai/en?utm_source=github&utm_medium=social&utm_campaign=brand">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/everxcloud-logo-on-dark.png">
      <img src="assets/everxcloud-logo-on-light.png" alt="EverXCloud: Every GPU. One provider." width="420">
    </picture>
  </a>
</p>

# EverXCloud

[EverXCloud](https://everxcloud.ai/en) is a US GPU marketplace. Developers and teams rent NVIDIA GPUs by the hour
from reviewed suppliers, and GPU owners list their machines and earn from every hour sold.
EverXCloud Inc. is the merchant of record on every rental: one prepaid USD balance, one invoice, tax included in the price shown.

- **Rent GPUs:** [live marketplace](https://everxcloud.ai/en/market) with On-Demand, Time-Sliced, Pay per task, and Reserved [rental models](https://everxcloud.ai/en/formulas)
- **See every price:** [live GPU rental prices](https://everxcloud.ai/en/pricing?utm_source=github&utm_medium=social&utm_campaign=prices_2612), whole GPUs and GPU shares, on-demand and interruptible
- **Sell GPU time:** [list your GPUs](https://everxcloud.ai/en/sell). Rentals that start before January 12, 2027 are commission-free for as long as they run
- **Build on it:** [REST API, scoped keys, and signed webhooks](https://everxcloud.ai/en/developers)
- **Plan a workload:** [LLM VRAM calculator](https://everxcloud.ai/en/tools/llm-vram-calculator) and [GPU specs](https://everxcloud.ai/en/gpu)

## Open source and open data

| Repository | What it is |
|---|---|
| [gpu-vram-calculator](https://github.com/everxcloud/gpu-vram-calculator) | Estimate the GPU memory an LLM needs (weights, KV cache, overhead) and which GPUs fit it |
| [gpu-rental-prices](https://github.com/everxcloud/gpu-rental-prices) | Public cloud GPU rental list prices from 16 providers, CC BY 4.0, from the [EverXCloud GPU Rental Price Report](https://everxcloud.ai/en/reports/gpu-rental-price-report-2026-12) |
| [b300-inference-benchmark](https://github.com/everxcloud/b300-inference-benchmark) | Measured vLLM throughput and latency on one NVIDIA B300 288 GB, CC BY 4.0 |
| [b300-rental-cost](https://github.com/everxcloud/b300-rental-cost) | What a job costs on a B300: whole card or MIG slice |
| [rtx-pro-6000-rental-cost](https://github.com/everxcloud/rtx-pro-6000-rental-cost) | The same choice for the 96 GB RTX PRO 6000 |
| [h100-monthly-budget](https://github.com/everxcloud/h100-monthly-budget) | H100 cost per month from the hours you really use |
| [llama-70b-gpu-memory](https://github.com/everxcloud/llama-70b-gpu-memory) | Which GPUs hold Llama 70B, by precision |
| [everxcloud-mcp](https://github.com/everxcloud/everxcloud-mcp) | MCP server: live GPU prices inside your AI assistant |
| [mcp-gpu-picker](https://github.com/everxcloud/mcp-gpu-picker) | Let an AI agent pick a GPU that fits your model and budget over MCP, read-only |
| [b300-mig-slice-planner](https://github.com/everxcloud/b300-mig-slice-planner) | Which B300 288GB MIG slice fits your model, and its hourly cost |
| [gpu-server-rental-earnings](https://github.com/everxcloud/gpu-server-rental-earnings) | What a GPU server earns rented by the hour: occupancy, electricity, fee |
| [comfyui-flux-gpu-picker](https://github.com/everxcloud/comfyui-flux-gpu-picker) | Which GPU your ComfyUI + Flux setup needs (FP8 or BF16), lowest hourly price in stock |
| [lora-96gb-gpu-fit](https://github.com/everxcloud/lora-96gb-gpu-fit) | LoRA or QLoRA on a rented 96GB GPU: which RTX PRO 6000 slice fits your model, priced from the live feed |
| [rtx-4090-rental-cost](https://github.com/everxcloud/rtx-4090-rental-cost) | Rent an RTX 4090 by the hour: live price and the 24-48 GB cards that replace it, ranked by memory bandwidth per dollar |
| [pytorch-gpu-cloud-wheel-check](https://github.com/everxcloud/pytorch-gpu-cloud-wheel-check) | PyTorch GPU cloud ready to use: which CUDA wheel each rented GPU needs (Blackwell = cu128+), with live prices and a 2-second check |
| [gpu-price-by-region](https://github.com/everxcloud/gpu-price-by-region) | GPU rental price by region: the same card costs up to 3x more depending on where it runs, from the live feed |

Community: [X](https://x.com/Everxcloudai) · [LinkedIn](https://www.linkedin.com/company/everxcloud-ai/) · [Hugging Face](https://huggingface.co/everxcloud) · [YouTube](https://www.youtube.com/@everxcloud) · [Discord](https://discord.gg/ED4SA6tQDj)
