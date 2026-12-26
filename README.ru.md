<p align="right"><a href="./README.md">EN</a> · <b>RU</b></p>

<p align="center">
  <img src="./assets/hero-ru.svg" width="100%" alt="hvvze — Строю AIMTHFR v1. ИИ-помощник для секстеров на OnlyFans и Fansly и оффлайн Docker-бенчмарки.">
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

ИИ-помощник для секстеров на OnlyFans и Fansly. Опирается на память фана и стиль конкретной модели в длинных переписках, отрабатывает возражения по цене в режиме Solo PPV и собирает готовые ответы с офферами под отправку в один клик.

<p>
  <img src="./assets/media/aimthfr-v1.webp" width="100%" alt="Моушн-демо AIMTHFR v1: память фана, естественные ответы и закрытие PPV на $45 в один клик">
</p>

<p><a href="https://t.me/ilovemymoggedlife">Написать про AIMTHFR в Telegram ↗</a></p>

<p>
  <img src="./assets/sections/02-ru.svg" width="100%" alt="02 Бенчмарки">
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
  <a href="https://github.com/hqvdvn-cmd/throne-sdr-toolkit/blob/main/README.ru.md"><img src="./assets/cards/throne-head-ru.svg" width="100%" alt="throne-sdr-toolkit — Windows CLI без зависимостей для Valve SDR и Throne 1.4.5+"></a>
</p>

Windows CLI на Node.js 22.13+ ESM без внешних зависимостей: использует встроенные `node:sqlite` и `node:test`. Загружает актуальные подсети Valve Steam Datagram Relay в скомпилированный `.srs`, прогоняет узлы `VLESS` и `Hysteria2` через изолированный `sing-box 1.14+` с привязкой к физическому сетевому адаптеру и записывает проверенные профили split-tunnel напрямую в `Throne 1.4.5+`.

<p>
  <a href="https://github.com/hqvdvn-cmd/throne-sdr-toolkit/blob/main/README.ru.md">Репозиторий ↗</a> ·
  <a href="https://github.com/hqvdvn-cmd/throne-sdr-toolkit/blob/main/LICENSE">Лицензия MIT</a>
</p>

---

**Беру точечные контракты по AI engineering: production-агенты и оффлайн-бенчмарки харнессов.**<br>
Напрямую в Telegram: [@ilovemymoggedlife](https://t.me/ilovemymoggedlife).
