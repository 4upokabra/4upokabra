# Михаил Новиков

Python-разработчик. Пишу Telegram-ботов, парсеры, автоматизацию и backend, подключаю LLM и делаю утилиты для security / OSINT.

4 года в разработке, из них 3 — коммерческие. CTF: HKCERT. Практика: TryHackMe.

Python developer. Telegram bots, parsers, automation, backend, LLM integrations, security and OSINT tooling.
4 years building software, 3 of them commercial. HKCERT CTF, TryHackMe.

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Go](https://img.shields.io/badge/Go-1.23-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?logo=clickhouse&logoColor=black)](https://clickhouse.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Kafka](https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&logoColor=white)](https://kafka.apache.org/)
[![Airflow](https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white)](https://airflow.apache.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Helm_%2F_Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://helm.sh/)

Дополнительно по репозиториям: Telethon, aiogram, SQLAlchemy, Django, Flask, Celery, httpx, Scrapy, Playwright, Prometheus, Grafana, Nginx.

## Проекты

У каждого проекта есть README со схемой, запуском одной командой (`docker compose up`), CI в GitHub Actions и цифрами, снятыми на настоящих прогонах.

| Проект | Что показывает | Стек |
|---|---|---|
| [event-ingest](https://github.com/4upokabra/event-ingest) | Приём событий через очередь и батчи. Нагрузочный тест на k6: p95 < 3 мс до 2000 RPS, без ошибок до ~4800 RPS на 4 vCPU. Падение ClickHouse без потери событий | FastAPI, Redis Streams, ClickHouse, Nginx, Prometheus, k6 |
| [llm-gateway](https://github.com/4upokabra/llm-gateway) | Шлюз к LLM в формате OpenAI: роутинг, fallback, circuit breaker, кэш (p95 1.6 мс против 359 мс). RAG на pgvector, hit@1 0.85 на 20 вопросах | FastAPI, httpx, Redis, pgvector, SSE |
| [insights-web](https://github.com/4upokabra/insights-web) | Дашборд и чат: SSR, ISR, Server Components, таблица на TanStack, стриминг ответа LLM. Lighthouse 100, бандл страницы −49% | Next.js 15, TypeScript, TanStack Query/Table, Playwright |
| [legacy-to-fastapi](https://github.com/4upokabra/legacy-to-fastapi) | Перенос модуля с Perl без остановки прода: golden master на 1028 кейсов, shadow-трафик, canary, dual write, откат за 0.3 с | Perl/Mojolicious, FastAPI, Nginx, PostgreSQL |
| [go-notify](https://github.com/4upokabra/go-notify) | Уведомления из Kafka: идемпотентность, ретраи, DLQ, graceful shutdown. Helm-чарт с rolling update и rollback в kind, покрытие тестами 85.8% | Go, Kafka, gRPC, pgx, OpenTelemetry, Helm |
| [data-platform-lite](https://github.com/4upokabra/data-platform-lite) | ETL на данных NYC Taxi: слои raw/staging/marts, инкремент по updated_at, проверки качества с write-audit-publish, backfill | Airflow, ClickHouse, PostgreSQL, Grafana |
| [price-crawler](https://github.com/4upokabra/price-crawler) | Краулер цен: robots.txt, пул прокси, условные запросы (−88% трафика при повторном обходе), история цен, Playwright против встроенного JSON | Scrapy, Playwright, Redis, PostgreSQL, FastAPI |

## Ранние проекты

- [trader_v5](https://github.com/4upokabra/trader_v5) — гибридный торговый бот: сигнал, оверлей Claude, арбитраж funding на OKX, Docker и dry-run.
- [portfolio](https://github.com/4upokabra/portfolio) — набор демо-сервисов на FastAPI: агенты, чаты, релизы, аналитика, телеметрия.
- [SEOtgBOT](https://github.com/4upokabra/SEOtgBOT) — Telegram-бот для постов, тональности комментариев и коротких ссылок.
- [parsers_tg_exmpl](https://github.com/4upokabra/parsers_tg_exmpl) — примеры парсеров Telegram-каналов на Telethon.
- [mkbot](https://github.com/4upokabra/mkbot) — бот домашних заданий с PostgreSQL и Docker.
- [News_Parser](https://github.com/4upokabra/News_Parser) — парсер новостей в PostgreSQL.

## Контакты

- GitHub: https://github.com/4upokabra
- FL.ru: https://www.fl.ru/users/10thacountcurso/
