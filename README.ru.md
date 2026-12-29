<p align="right"><a href="./README.md">EN</a> · <b>RU</b></p>

<p align="center">
  <img src="./assets/hero-ru.svg" width="100%" alt="hvvze — Строю AIMTHFR v1. ИИ-помощник для секстеров и оффлайн Docker-бенчмарки.">
</p>

<p>
  <a href="https://t.me/ilovemymoggedlife"><img src="./assets/ui/btn-telegram-ru.svg" height="36" alt="Telegram @ilovemymoggedlife"></a>
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark/blob/main/README.ru.md"><img src="./assets/ui/btn-benchmark-ru.svg" height="36" alt="Пилот DeepSWE 4/4"></a>
</p>

<p>
  <img src="./assets/sections/01-ru.svg" width="100%" alt="01 Основной проект">
</p>

<p>
  <img src="./assets/cards/aimthfr-head-ru.svg" width="100%" alt="AIMTHFR — ИИ-помощник v1 для секстеров">
</p>

ИИ-помощник для секстеров. Опирается на память фана и стиль конкретной модели в длинных переписках, отрабатывает возражения по цене в режиме Solo PPV и собирает готовые ответы с офферами под отправку в один клик.

<p>
  <img src="./assets/media/aimthfr-v1.webp" width="100%" alt="Моушн-демо AIMTHFR v1: память фана, естественные ответы и закрытие PPV на $45 в один клик">
</p>

<p><a href="https://t.me/ilovemymoggedlife">Написать про AIMTHFR в Telegram ↗</a></p>

<p>
  <img src="./assets/sections/02-ru.svg" width="100%" alt="02 Бенчмарки и оценки">
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results"><img src="./assets/cards/aimthfr-bench-head-ru.svg" width="100%" alt="Результаты бенчмарка AIMTHFR v5.2, 29 декабря 2026, c66019b3"></a>
</p>

На одних и тех же 258 кейсах AIMTHFR v5.2 в среднем прошёл **93,5%** тестов за три прогона. В одном прогоне v5.1 результат составил **92,2%**. Все три раза система прошла **224** кейса, хотя бы раз — **254**. После обновления слоя 4 доля соседних реплик с повтором одной и той же детали обстановки снизилась с **9,34%** до **0,48%**.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/media/aimthfr-v52-suites-ru-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/media/aimthfr-v52-suites-ru-light.png">
    <img src="./assets/media/aimthfr-v52-suites-ru-dark.png" width="860" alt="Средние результаты v5.2 по наборам. Изображения 97,2%, безопасность 95,4%, диалоги 91,8%, ноябрьские кейсы 100,0%, кэш 75,0%.">
  </picture>
</p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/media/aimthfr-v52-evolution-ru-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/media/aimthfr-v52-evolution-ru-light.png">
    <img src="./assets/media/aimthfr-v52-evolution-ru-dark.png" width="860" alt="За десять версий от v3.0 до v5.2 доля пройденных кейсов выросла с 85,4% до 93,5%, а попаданий в KV-кэш с 88,6% до 92,1%. В v5.2 pass³ составил 86,8%, pass@3 — 98,4%.">
  </picture>
</p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/media/aimthfr-v52-matrix-ru-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/media/aimthfr-v52-matrix-ru-light.png">
    <img src="./assets/media/aimthfr-v52-matrix-ru-dark.png" width="860" alt="Сравнение v5.0, v5.1 и v5.2. После обновления слоя 4 число внезапных упоминаний игрушки снизилось с 7 до 0, доля ответов LIVE с биографическими деталями без запроса — с 0,75% до 0,25%.">
  </picture>
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results/blob/main/README.md">Результаты (EN) ↗</a> ·
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results/blob/main/README.ru.md">Результаты (RU)</a> ·
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results/blob/main/metrics.public.json">metrics.public.json</a>
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark/blob/main/README.ru.md"><img src="./assets/cards/benchmark-head-ru.svg" width="100%" alt="Astra + Jev Benchmark — парный пилот DeepSWE"></a>
</p>

Парный прогон чистого Codex CLI (`gpt-6.2-sol`, `high`) против [`teo-nex/jev-codex-harness`](https://github.com/teo-nex/jev-codex-harness) (`cea6502`, `split-v17-terra6.1-default-sol6.2-hard`) авторства **Teo | Nexcore ([@teo-nex](https://github.com/teo-nex))** на реальных задачах DeepSWE в изолированных Docker-контейнерах без сети.

На 4 полных парах (2026-11-24) чистый Codex закрыл **4/4**, `jev/auto` — **2/4**. Попадания в кэш промпта просели с **96.7% до 35.5%**, из-за чего некэшированный вход вырос в **22.1 раза** (`431k → 9.54M`). В дешёвую `gpt-6.1-terra` не ушёл ни один из 215 вызовов, 15 вызовов отвалились по таймауту роутера, а задача #5 встала на `HTTP 429`.

<p>
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark/blob/main/README.ru.md"><img src="./assets/media/benchmark-ru.webp" width="100%" alt="Моушн-сводка пилота DeepSWE: Codex 4/4 против jev/auto 2/4, 22.1x некэшированный вход, 0/215 в gpt-6.1-terra, задача #5 HTTP 429"></a>
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark/blob/main/README.ru.md">Репозиторий бенчмарка ↗</a> ·
  <a href="https://github.com/hqvdvn-cmd/astra-jev-benchmark/blob/main/evidence/2026-11-24-deepswe-pilot-10-v1/summary.md">Сводка пилота</a> ·
  <a href="https://github.com/teo-nex/jev-codex-harness">jev-codex-harness</a>
</p>

<p>
  <img src="./assets/sections/03-ru.svg" width="100%" alt="03 Open Source и инструменты">
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/throne-rust/blob/main/README.ru.md"><img src="./assets/cards/throne-head-ru.svg" width="100%" alt="throne-rust — Единый Windows-клиент VPN, трей и CLI на Rust для sing-box 1.14+ и Valve SDR"></a>
</p>

Единый Windows-клиент VPN, нативный Win32-трей и CLI на Rust (~8 МБ в одном `.exe`) для `sing-box 1.14+`. Поддерживает `VLESS`, `Hysteria2`, `Trojan`, `Shadowsocks`, `VMess` и `TUIC`, многослойную маршрутизацию с L3-обходом Valve SDR и Tailscale (`100.64.0.0/10`), выбор запущенных Windows-процессов с иконками `.exe`, раскрывающиеся подписки и группы, режимы `Lite`/`Advanced` на WebView2 с кадрированием фона и изолированный бенчмарк узлов.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/media/throne-ui-ru-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/media/throne-ui-ru-light.png">
    <img src="./assets/media/throne-ui-ru-dark.png" width="860" alt="Интерфейс Throne Rust: системный трей Windows и десктопная панель">
  </picture>
</p>

<p>
  <a href="https://github.com/hqvdvn-cmd/throne-rust/blob/main/README.ru.md">Репозиторий ↗</a> ·
  <a href="https://github.com/hqvdvn-cmd/throne-rust/blob/main/LICENSE">Лицензия MIT</a>
</p>

---

**Беру точечные контракты по AI engineering: production-агенты и оффлайн-бенчмарки харнессов.**<br>
Напрямую в Telegram: [@ilovemymoggedlife](https://t.me/ilovemymoggedlife).
