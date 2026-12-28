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
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results"><img src="./assets/cards/aimthfr-bench-head-en.svg" width="100%" alt="AIMTHFR Benchmark v5"></a>
</p>

AIMTHFR Benchmark v5 (`cd1002e5`, 242 cases across two creator personas) passed **205/242** cases (**84.7%**): **45/48** (93.8%) on real-screenshot vision, **66/72** (91.7%) on adversarial safety and prompt injections, **86/110** (78.2%) on live simulated multi-turn dialogues (`dev` 79.2% / `holdout` 75.8%, 7 simulator `not_exercised`), and **8/12** on KV-cache and compaction checks (**8/8** prefix-lock passed). Across **1,409 live turns** there were **0 technical crashes** and **0/906** plan contradictions; median reply time dropped to **3.78 s**, KV-cache hit rate reached **92.3%** (**94.3%** in dialogues), and estimated writer cost was **$0.13 per 100 turns**.

<p>
  <img src="./assets/media/aimthfr-v5-headline.svg" width="860" alt="AIMTHFR v5 Full snapshot across 242 cases: 93.8% vision, 91.7% safety, 78.2% live dialogues, 3.78s median reply, 92.3% KV-cache hit">
</p>

<p>
  <img src="./assets/media/aimthfr-v5-evolution.svg" width="860" alt="AIMTHFR progress from v4.1 to v5 Full: suite expanded from 84 to 242 cases, median reply dropped from 14.16s to 3.78s, cost fell from $0.27 to $0.13 per 100 turns">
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
  <a href="https://github.com/hqvdvn-cmd/throne-rust"><img src="./assets/cards/throne-head-en.svg" width="100%" alt="throne-rust — Standalone Windows VPN client, tray, and CLI in Rust for sing-box 1.14+ and Valve SDR bypass"></a>
</p>

Standalone Windows VPN client, native Win32 tray, and CLI in Rust (~8 MB single `.exe`) for `sing-box 1.14+`. Supports `VLESS`, `Hysteria2`, `Trojan`, `Shadowsocks`, `VMess`, and `TUIC`, multi-layer routing with Valve SDR L3 + Tailscale (`100.64.0.0/10`) bypass, a native Windows process picker with `.exe` app icons, expandable subscriptions and custom groups, Lite/Advanced WebView2 UI with custom background framing, and isolated node benchmarking.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/media/throne-ui-en-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/media/throne-ui-en-light.png">
    <img src="./assets/media/throne-ui-en-dark.png" width="860" alt="Throne Rust Windows tray menu and desktop UI">
  </picture>
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/throne-rust">Repository ↗</a> ·
  <a href="https://github.com/hqvdvn-cmd/throne-rust/blob/main/LICENSE">MIT License</a>
</p>

---

**Open to select AI engineering & contract work — production agents and offline eval harnesses.**<br>
Direct message on Telegram: [@ilovemymoggedlife](https://t.me/ilovemymoggedlife).
