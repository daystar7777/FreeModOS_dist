# Benchmark Methodology & Fairness Controls

All numbers published in `FreeModOS_dist` are measured directly from live OpenRouter `/v1/chat/completions` API responses (`usage.prompt_tokens`, `usage.completion_tokens`, `usage.total_tokens`, and `usage.cost`). Zero numbers are estimated or mocked.

---

## 1. Host & Virtualization Environment

- **Host OS**: Windows 11 x64 (with Windows Hypervisor Platform / WHPX enabled)
- **Baseline Arm (`Windows Chrome`)**: Real Google Chrome controlled via Chrome DevTools Protocol (CDP), receiving the live page DOM (`document.documentElement.outerHTML`) + viewport PNG screenshot (`detail: "high"`, downscaled to `<= 1024px` wide for fair cross-provider vision billing).
- **FreeModOS Arm (`FreeModOS WHPX Guest`)**: FreeModOS guest VM (`4 vCPU`, `2048 MiB RAM`, `960x580` D3D11 GUI, NAT + host-loopback networking) executing native `hbrowser.elf --ai --max-chars 3600` (returning compact semantic text + `@eN`/`@fN` handles, **0 PNG screenshots**) while mirroring every navigation step live to the native Rust GUI browser view (`fmos_web_view.elf`) on FreeModOS Coast Desktop.

## 2. Identical 5-Step Benchmark Task (`ModShop Pro`)

Both arms target the exact same local storefront (`http://127.0.0.1:18088` on Windows host, `http://10.0.2.2:18088` from FreeModOS NAT guest) with identical instructions, `temperature: 0.0`, and clean session resets (cleared cookies/session state) before every round:

1. Open storefront catalog (18 products across categories)
2. Filter to **Workstations**
3. Locate the workstation matching **AMD Ryzen 7 260 + 64 GB DDR5-5600 ECC** (`FreeMod Blade X1`, SKU `FM-BLADE-X1-64G`) and open its detail page
4. Add to cart and proceed to Enterprise Procurement Checkout
5. Fill & submit checkout (`customer='Daystar Labs'`, `ship_code='KR-SEOUL-01'`, `promo='FREEMOD2026'`), then report SKU, deterministic server-verified Order Confirmation Code (`FM-2026-C2E9`), and discounted Final Total (`$2,241`, 10% off `$2,490`)

Every single run across both sessions (**12 of 12 runs total**) independently returned and verified `FM-BLADE-X1-64G`, `FM-2026-C2E9`, and `$2,241`.

## 3. Anti-Strawman Fairness Hygiene

To avoid artificially inflating Windows Chrome's token count:
- **Latest-Screenshot-Only History Pruning**: On every turn in the Windows Chrome arm, previous viewport PNG screenshots are pruned from conversation history and replaced with a short text placeholder so only the **single latest viewport screenshot** is ever sent to the model (rather than re-sending 6 stacked PNGs on turn 6).
- **1024px Screenshot Cap**: Chrome viewport PNGs are resized to `<= 1024px` width before base64 encoding.
- **Direct OpenRouter API**: No CLI sandbox or middleware filters payloads; both arms call `https://openrouter.ai/api/v1/chat/completions` directly with `usage: {"include": true}`.

## 4. Exact Model IDs & Cache Observations

| Model | OpenRouter Model ID | Cold-Cache Session (`kr.json`) | Warm-Cache Replication (`en.json`) |
|---|---|---|---|
| OpenAI GPT-5.3-Codex | `openai/gpt-5.3-codex` | `-73.9%` tokens · `-75.3%` cost | `-73.9%` tokens · `-64.2%` cost |
| Anthropic Claude Sonnet 4.6 | `anthropic/claude-sonnet-4.6` | `-70.3%` tokens · `-69.0%` cost | `-70.3%` tokens · `-69.0%` cost |
| Google Gemini 3.8 Flash | `google/gemini-3.8-flash` | `-71.2%` tokens · `-52.2%` cost | `-71.2%` tokens · `-10.7%` cost* |
| **3-Model Aggregate** | — | **`-71.8%` tokens · `-68.8%` total USD** | **`-71.8%` tokens · `-66.2%` total USD** |

*\*Note on warm cache*: The EN session ran ~5 minutes after the KR session with identical HTML pages, triggering provider-side prompt caching on OpenAI and Google for the repeated Windows Chrome DOM. Even with warm provider caching active on Windows, FreeModOS still cut total API tokens by **`-71.8%` (3.5×)**, total real USD billing across the 3 models by **`-66.2%` (3.0×)**, wire bytes by **`-98.7%`**, and completed **2.0× faster**.
