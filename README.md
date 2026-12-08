<div align="center">

# Luma Dream Machine Webui — Creative Web Application

![](assets/uvoeolzgq.png)

[![](assets/rqssbofxq.png)](https://Kaify-lab.github.io/luma-dream-machine-webui/)

[![build](https://img.shields.io/badge/Build-Passing-2ea44f?style=flat&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-5.1%2B-dc2626?style=flat&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Production-2ea44f?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Support this project</h3>
<p><strong>BTC</strong>:&nbsp;<code>1GwT9g3L5AFqZay9boJLxDH8MFDsdBe9HF</code></p>
</div>

</div>

---

## 🔧 Requirements

- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch app

## Overview

To run a local video studio, launch Luma Dream Machine Webui and open its browser-based workspace on the host machine. The workspace keeps checkpoints, LoRAs, and workflow JSON files in one portable folder while serving an OpenAI-compatible API beside the generation interface. GGUF and FP8 quantization lower memory pressure on 8–24 GB Nvidia RTX cards, and accelerated attention kernels raise throughput. And much more.

## What's Included

- **Portable Model and LoRA Directory** — Keeps checkpoints, LoRAs, and workflow JSON files together in one portable folder.
- **One-Click Local WebUI and API Server** — Starts the browser studio at 127.0.0.1:7860 and an OpenAI-compatible API endpoint.
- **GGUF and FP8 Low-VRAM Quantization** — Reduces memory use for 8 GB, 12 GB, 16 GB, and 24 GB Nvidia RTX GPUs.
- **FlashAttention-2 and SageAttention** — Uses accelerated attention kernels to increase generation throughput.
- **Pre-Bundled CUDA 12.8 and Triton** — Supplies a ready-to-run Windows x64 environment without global Python dependency conflicts.
- See the guide for more details.

## Troubleshooting

- **Required peripheral missing after waking** — Reconnect the peripheral before reopening the application.
- **Application crashes after changing preferences** — Restore the application's default preferences using its reset option.
- **Audio engine cannot start in exclusive mode** — Close other applications using the audio device.
- **Network adapter unavailable at launch** — Enable the required adapter in Windows Settings.