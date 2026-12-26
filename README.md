<p align="right"><b>EN</b> · <a href="./README.ru.md">RU</a></p>

<p align="center">
  <img src="./assets/hero-en.svg" width="100%" alt="hvvze — Building AIMTHFR v1. AI chat copilot for OnlyFans and Fansly sexters, and offline Docker evals.">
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

AI chat copilot for OnlyFans and Fansly sexters. Tracks fan memory and creator voice across long threads, answers price objections in Solo PPV, and puts ready-to-send replies and paid offers one click away.

<p>
  <img src="./assets/media/aimthfr-v1.webp" width="100%" alt="AIMTHFR v1 editorial motion showcase: reading fan memory, drafting natural lowercase replies, and closing a $45 PPV in one click">
</p>

<p><a href="https://t.me/ilovemymoggedlife">Ask about AIMTHFR on Telegram ↗</a></p>

<p>
  <img src="./assets/sections/02-en.svg" width="100%" alt="02 Benchmarks & Evals">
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

Zero-dependency Windows CLI written in Node.js 22.13+ ESM with built-in `node:sqlite` and `node:test`. It fetches Valve Steam Datagram Relay subnets into a compiled `.srs` rule set, benchmarks `VLESS` and `Hysteria2` nodes through an isolated `sing-box 1.14+` process pinned to the physical network adapter, and writes verified split-tunnel profiles into `Throne 1.4.5+`.

<p>
  <a href="https://github.com/hqvdvn-cmd/throne-sdr-toolkit">Repository ↗</a> ·
  <a href="https://github.com/hqvdvn-cmd/throne-sdr-toolkit/blob/main/LICENSE">MIT License</a>
</p>

---

**Open to select AI engineering & contract work — production agents and offline eval harnesses.**<br>
Direct message on Telegram: [@ilovemymoggedlife](https://t.me/ilovemymoggedlife).
