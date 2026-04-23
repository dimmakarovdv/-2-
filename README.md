# Домашнее задание: Мониторинг с Prometheus и Telegraf

## Описание
Проект состоит из двух стеков мониторинга для сбора и визуализации метрик хоста.

### 1. Prometheus + Node Exporter + Grafana
* **Инструменты:** Prometheus (сбор данных каждые 36 сек), Node Exporter (метрики системы), Grafana (визуализация).
* **Дашборд:** Node Exporter Full.
* **Запуск:** `cd prometheus && docker compose up -d`

### 2. Telegraf + InfluxDB + Grafana
* **Инструменты:** Telegraf (сбор данных каждые 60 сек), InfluxDB (хранение), Grafana (визуализация).
* **Метрики:** Память (RAM), Swap, Жесткий диск (Disk), Сеть (Network).
* **Дашборд:** Telegraf system dashboard (ID: 928).
* **Запуск:** `cd telegraf && docker compose up -d`

## Скриншоты
В папке `/screenshots` расположены доказательства работы систем в покое (Idle) в течение 15 минут.

## Структура проекта
```text
├── prometheus/       # Конфигурация первого стека
├── telegraf/         # Конфигурация второго стека
└── screenshots/      # Скриншоты графиков