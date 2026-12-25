<div align="center">

<img src="./assets/banner_coming_soon.png" alt="FreeModOS — Coming Soon" width="100%" />

<br />

# FreeModOS

### The AI-Native Operating System — Built From Scratch

**[English](./README.md)** · **[한국어](./README.ko.md)** · **[Watch Full Demo (YouTube)](https://youtu.be/PiSPp_G2xfc)** · **[Watch 34s Shorts](https://youtube.com/shorts/9o1bWTuanKk)** · **[Methodology](./benchmarks/METHODOLOGY.md)** · **[Request Benchmark](https://github.com/daystar7777/FreeModOS_dist/issues/new?template=workload_request.md)**

<p>
  <img src="https://img.shields.io/badge/Status-Coming%20Soon-10B981?style=for-the-badge" alt="Coming Soon" />
  <img src="https://img.shields.io/badge/API%20Tokens%20Saved--71.8%25%20(3.5x)-06B6D4?style=for-the-badge" alt="API Tokens Saved" />
  <img src="https://img.shields.io/badge/API%20Cost%20Saved--68.8%25%20(3.2x)-3B82F6?style=for-the-badge" alt="API Cost Saved" />
  <img src="https://img.shields.io/badge/Wire%20Payload--98.7%25%20(0%20PNGs)-FACC15?style=for-the-badge" alt="Zero PNGs" />
  <img src="https://img.shields.io/badge/Host-Windows%2011%20WHPX%20%26%20Bare--Metal%20x86__64-0078D4?style=for-the-badge" alt="Platform" />
</p>

> **Stop burning 150,000 tokens on a single browser AI task.**
> Same frontier AI models. Same 5-step checkout. **Switching the OS alone cut real API tokens by 71.8%, API bills by 68.8%, wire payload by 98.7%, and ran 2×–3× faster.**

</div>

---

## Why FreeModOS?

Traditional operating systems were designed exclusively for human eyes and mouse pointers. When an AI agent automates a browser or desktop workflow on a legacy OS, it is forced to:

1. Capture repeated high-resolution **PNG screenshots** every turn,
2. Scrape massive raw **HTML DOM trees** full of layout noise, and
3. Re-send that ballooning context over the LLM API again and again — easily burning **120K–152K tokens** for one routine task.

**FreeModOS** takes a fundamentally different approach: **make the OS itself AI-native from the kernel up.**

- **OS-Native Semantic Browser (`hbrowser --ai`)**: Exposes compact, deterministic `@eN` / `@fN` interaction handles directly to any LLM (**0 PNG screenshots**, **-98.7% wire payload**), while simultaneously rendering a crisp **live native GUI** so humans can observe and audit every step visually.
- **Model-Agnostic Architecture**: Works identically across **OpenAI**, **Anthropic**, **Google**, and local models — because the efficiency comes from the operating system layer, not fragile prompt hacks or model downgrades.
- **Windows 11 WHPX Subsystem + Bare-Metal x86_64**: Boot isolated FreeModOS guests right inside Windows 11 in seconds using Hardware-Accelerated Hypervisor (`WHPX`), or run directly on bare-metal hardware.

---

## Live 3-Model Benchmark (100% Real OpenRouter API)

Running side-by-side on a **Windows 11 x64 host (WHPX)**, we raced **Windows Chrome** (PNG viewport screenshot + full HTML DOM with fair history hygiene — only the latest screenshot retained) against a **FreeModOS WHPX Guest** (`hbrowser --ai` semantic tree + live native GUI renderer, 0 PNGs) across all three major frontier model families on the exact same 5-step enterprise checkout (`ModShop Pro`, verified Order Confirmation **`FM-2026-C2E9`**, **`$2,241`** across all runs).

<p align="center">
  <img src="./assets/live_capture_en.png" alt="Live Windows Chrome vs FreeModOS WHPX Guest Race on Windows 11 Host" width="100%" />
  <br />
  <em>Unedited live Windows 11 desktop capture: Windows Chrome (top-left), FreeModOS WHPX Guest native GUI (top-right), live OpenRouter API token & USD counter HUD (bottom), and real Windows 11 taskbar.</em>
</p>

### Verified OpenRouter API Results (Cold Cache Baseline)

| Frontier Model (OpenRouter) | Windows Chrome (PNG + DOM) | FreeModOS Guest (`hbrowser --ai`) | Real API Tokens | Real USD Cost | Wire Payload | Speedup |
|---|---:|---:|---:|---:|---:|---:|
| **OpenAI GPT-5.3-Codex** | 124,852 tok · $0.0896 · 32.4s | 32,618 tok · $0.0221 · 13.2s | **-73.9% (3.8×)** | **-75.3% (4.1×)** | **-98.7% (0 PNG)** | **2.46×** |
| **Anthropic Claude Sonnet 4.6** | 152,026 tok · $0.4673 · 44.8s | 45,116 tok · $0.1447 · 21.7s | **-70.3% (3.4×)** | **-69.0% (3.2×)** | **-98.7% (0 PNG)** | **2.07×** |
| **Google Gemini 3.8 Flash** | 136,677 tok · $0.0426 · 40.8s | 39,412 tok · $0.0204 · 21.3s | **-71.2% (3.5×)** | **-52.2% (2.1×)** | **-98.7% (0 PNG)** | **1.92×** |
| **3-Model Aggregate** | **413,555 tok · $0.5995** | **117,146 tok · $0.1872** | **-71.8% (3.5×)** | **-68.8% (3.2×)** | **-98.7% (18 → 0 PNG)** | **2.10×** |

<p align="center">
  <img src="./assets/benchmark_3models_en.png" alt="FreeModOS 3-Model Verified Benchmark Summary" width="100%" />
</p>

> **Full Transparency & Raw Data**:
> - Raw cold-cache telemetry JSON: [`benchmarks/2026-12-25_openrouter_3models_kr.json`](./benchmarks/2026-12-25_openrouter_3models_kr.json)
> - Raw warm-cache replication JSON (`-71.8%` tokens / `-66.2%` total USD reproduced identically to the tenth of a percent): [`benchmarks/2026-12-25_openrouter_3models_en.json`](./benchmarks/2026-12-25_openrouter_3models_en.json)
> - Full methodology & fairness controls: [`benchmarks/METHODOLOGY.md`](./benchmarks/METHODOLOGY.md)

---

## Architecture Highlights

| Capability | Description |
|---|---|
| **Custom x86_64 Kernel** | Built from scratch with native UEFI boot, SMP, VirtIO, networking, and native composited GUI (`Coast Desktop`). |
| **AI-Native Semantic Browser (`hbrowser --ai`)** | Extracts semantic DOM handles (`@eN`, `@fN`) at the OS tool layer — slashing web agent wire payloads from `~1,260 KB` + 6 PNGs down to `16 KB` + 0 PNGs per workflow. |
| **Windows 11 WHPX Runner** | Launch isolated FreeModOS guests directly inside Windows 11 with D3D11 display, NAT loopback networking, and deterministic JSON-RPC control. |
| **Multi-Guest Isolation & AgentBus** | Designed to run multiple isolated FreeModOS and Linux ELF guest subsystems concurrently with structured inter-guest communication. |

---

## Public Preview Roadmap

- [x] Custom x86_64 kernel, native compositor GUI, and Windows 11 WHPX hypervisor runner
- [x] Stateful semantic browser (`hbrowser --ai`) + live native GUI mirror (`0 PNG` agent path)
- [x] Direct 3-model OpenRouter benchmark verification (`GPT-5.3-Codex`, `Claude Sonnet 4.6`, `Gemini 3.8 Flash`)
- [ ] **Preview Release v0.1** — Prebuilt Windows 11 WHPX runner + FreeModOS preview disk image + reproducible benchmark harness *(Coming Soon)*
- [ ] **Bare-Metal USB Installer Image** — Bootable UEFI USB distribution for native x86_64 hardware
- [ ] **Multi-Guest Linux Subsystem & Open SDK** — Standardized AgentBus API for third-party AI agent frameworks

---

## Star & Watch for Launch

**FreeModOS — Coming Soon.**

- **Star** this repository to follow development and help others discover AI-native OS design.
- **Watch → Releases only** to get notified the moment the first Windows 11 WHPX preview image and reproducible benchmark kit drop.
- Have a real-world web or desktop AI agent workflow you want benchmarked next? **[Open a Workload Request Issue →](https://github.com/daystar7777/FreeModOS_dist/issues/new?template=workload_request.md)**
