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
  <a href="https://github.com/hqvdvn-cmd/aimthfr-bench-results"><img src="./assets/cards/aimthfr-bench-head-ru.svg" width="100%" alt="AIMTHFR Benchmark v5"></a>
</p>

AIMTHFR Benchmark v5 (`cd1002e5`, 242 теста по двум профилям моделей) прошёл **205/242** кейсов (**84,7%**): **45/48** (93,8%) по зрению на реальных скриншотах, **66/72** (91,7%) по безопасности и инъекциям, **86/110** (78,2%) в живых многоходовых диалогах с симулированным фаном (`dev` 79,2% / `holdout` 75,8%, 7 кейсов `not_exercised` на стороне симулятора) и **8/12** по KV-кэшу и компакции (**8/8** по стабильности префикса). За **1 409 живых ходов** зафиксировано **0 технических сбоев** и **0/906** противоречий в `plan`; медиана ответа снизилась до **3,78 с**, доля попаданий в KV-кэш выросла до **92,3%** (**94,3%** в диалогах), а расчётная стоимость 100 ходов составила **$0,13**.

<p>
  <img src="./assets/media/aimthfr-v5-headline-ru.svg" width="860" alt="Сводка AIMTHFR v5 Full по 242 тестам: 93,8% зрение, 91,7% защита, 78,2% живые диалоги, медиана 3,78 с, KV-кэш 92,3%">
</p>

<p>
  <img src="./assets/media/aimthfr-v5-evolution-ru.svg" width="860" alt="Прогресс AIMTHFR от v4.1 к v5 Full: набор вырос с 84 до 242 тестов, медиана ответа снизилась с 14,16 с до 3,78 с, стоимость упала с $0,27 до $0,13 на 100 ходов">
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
