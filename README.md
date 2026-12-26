<p align="right"><b>EN</b> · <a href="./README.ru.md">RU</a></p>

<p align="center">
  <img src="./assets/hero-en.svg" width="100%" alt="hvvze — Building AIMTHFR v1. AI chat copilot for sexters and offline Docker evals.">
</p>

<p>
  <a href="https://t.me/ilovemymoggedlife"><img src="./assets/ui/btn-telegram-en.svg" height="36" alt="Telegram @ilovemymoggedlife"></a>
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark"><img src="./assets/ui/btn-benchmark-en.svg" height="36" alt="DeepSWE Pilot 4/4"></a>
</p>

<p>
  <img src="./assets/sections/01-en.svg" width="100%" alt="01 Active Build">
</p>

<p>
  <img src="./assets/cards/aimthfr-head-en.svg" width="100%" alt="AIMTHFR — AI Chat Copilot v1 for Sexters">
</p>

AI chat copilot for sexters. Tracks fan memory and creator voice across long threads, answers price objections in Solo PPV, and puts ready-to-send replies and paid offers one click away.

<p>
  <img src="./assets/media/aimthfr-v1.webp" width="100%" alt="AIMTHFR v1 editorial motion showcase: reading fan memory, drafting natural lowercase replies, and closing a $45 PPV in one click">
</p>

<p><a href="https://t.me/ilovemymoggedlife">Ask about AIMTHFR on Telegram ↗</a></p>

<p>
  <img src="./assets/sections/02-en.svg" width="100%" alt="02 Benchmarks & Evals">
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results"><img src="./assets/cards/aimthfr-bench-head-en.svg" width="100%" alt="AIMTHFR Benchmark v4.2"></a>
</p>

AIMTHFR passed **96/103** cases (93.2%), including **19/19** based on real chats. Median reply time was **4.39 s**, the KV-cache supplied **87.9%** of input tokens, and the estimated cost was **$0.16 per 100 turns**.

<p>
  <img src="./assets/media/aimthfr-v42-headline.svg" width="860" alt="AIMTHFR v4.2 pass rates by category, from 6/8 multi-turn scenarios to 19/19 real chat samples">
</p>

<p>
  <img src="./assets/media/aimthfr-v42-evolution.svg" width="860" alt="AIMTHFR v4.0 to v4.2, with the suite growing from 76 to 103 cases and median reply time falling from 14.16 s in v4.1 to 4.39 s in v4.2">
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results/blob/main/README.md">Results (EN) ↗</a> ·
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results/blob/main/README.ru.md">Results (RU)</a> ·
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results/blob/main/metrics.public.json">metrics.public.json</a>
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark"><img src="./assets/cards/benchmark-head-en.svg" width="100%" alt="Astra + Jev Benchmark — DeepSWE paired pilot"></a>
</p>

Offline Docker test pitting plain Codex CLI (`gpt-6.2-sol`, `high`) against [`teo-nex/jev-codex-harness`](https://github.com/teo-nex/jev-codex-harness) (`cea6502`, `split-v17-terra6.1-default-sol6.2-hard`) by **Teo | Nexcore ([@teo-nex](https://github.com/teo-nex))** on real DeepSWE repository tasks with network disabled.

Over 4 complete pairs (2026-11-24), plain Codex went **4/4** and `jev/auto` went **2/4**. Prompt cache hit rate collapsed from **96.7% to 35.5%**, multiplying uncached input by **22.1×** (`431k → 9.54M`). Zero of its 215 calls down-routed to `gpt-6.1-terra`, 15 calls hit router timeouts, and task #5 halted on `HTTP 429`.

<p>
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark"><img src="./assets/media/benchmark-en.webp" width="100%" alt="DeepSWE paired pilot data-motion: Codex 4/4 vs jev/auto 2/4, 22.1x uncached input, 0/215 down-routed to gpt-6.1-terra, task #5 HTTP 429"></a>
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark">Benchmark repo ↗</a> ·
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark/blob/main/evidence/2026-11-24-deepswe-pilot-10-v1/summary.md">Pilot summary</a> ·
  <a href="https://github.com/teo-nex/jev-codex-harness">jev-codex-harness</a>
</p>

<p>
  <img src="./assets/sections/03-en.svg" width="100%" alt="03 Open Source &amp; Tooling">
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/throne-sdr-toolkit"><img src="./assets/cards/throne-head-en.svg" width="100%" alt="throne-sdr-toolkit — Zero-dependency Windows CLI for Valve SDR bypass and Throne 1.4.5+"></a>
</p>

This Windows CLI tests `VLESS` and `Hysteria2` nodes and builds split-tunnel profiles for Throne so Valve SDR traffic goes directly through the network adapter. Run `doctor` to check the setup and get a fix for each problem. Hourly monitoring tracks outages and recoveries in `status.html`, a static dashboard with no external dependencies.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/media/throne-status-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/media/throne-status-light.png">
    <img src="./assets/media/throne-status-dark.png" width="860" alt="Throne SDR Toolkit status.html dashboard showing node availability and latency">
  </picture>
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/throne-sdr-toolkit">Repository ↗</a> ·
  <a href="https://github.com/hqvdvn-cmd/throne-sdr-toolkit/blob/main/LICENSE">MIT License</a>
</p>

---

**Open to select AI engineering & contract work — production agents and offline eval harnesses.**<br>
Direct message on Telegram: [@ilovemymoggedlife](https://t.me/ilovemymoggedlife).
