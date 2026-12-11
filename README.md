# Привет, я Владимир

**Go backend разработчик.** Собираю сервисы, где важны не только эндпоинты, но и поведение системы под нагрузкой, при сбоях и повторных попытках.

Люблю Go, PostgreSQL, очереди и наблюдаемость. Делаю проекты в формате, близком к продакшену: Docker Compose, тесты, CI, метрики, документация и честно описанные ограничения.

<p>
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Kafka-3.9-231F20?logo=apachekafka&logoColor=white" alt="Kafka">
  <img src="https://img.shields.io/badge/RabbitMQ-4.1-FF6600?logo=rabbitmq&logoColor=white" alt="RabbitMQ">
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose">
</p>

## Стек

| Слой | Технологии |
|---|---|
| Язык | Go |
| API | REST, gRPC, grpc-gateway |
| Данные | PostgreSQL, Redis, ClickHouse |
| Очереди и стриминг | RabbitMQ, Kafka |
| Наблюдаемость | OpenTelemetry, Prometheus, Grafana, Jaeger |
| Инфраструктура | Docker Compose, GitHub Actions |
| Дополнительно | TypeScript, Next.js, Prisma |

## Проекты

### [NotifyHub](https://github.com/vovkqw/notifyhub) - доставка уведомлений

Сервис асинхронной доставки email- и webhook-уведомлений на Go.

- REST и gRPC на одном proto-контракте, идемпотентный create, scheduled-доставка и отмена.
- Transactional outbox в PostgreSQL, публикация в RabbitMQ, TTL retry, DLQ и replay.
- At-least-once delivery ID, HMAC-подпись webhook, SSRF-защита и шифрование секретов.
- OpenTelemetry, Prometheus, Grafana, alert rules, Docker Compose и CI.
- Ограничения описаны явно: at-least-once, без обещаний exactly-once.

[Код](https://github.com/vovkqw/notifyhub) · [SPEC](https://github.com/vovkqw/notifyhub/blob/main/docs/SPEC.md) · [RUNBOOK](https://github.com/vovkqw/notifyhub/blob/main/docs/RUNBOOK.md)

### [ShortLink Analytics](https://github.com/vovkqw/shortlink-analytics) - ссылки и аналитика кликов

Сервис коротких ссылок с аналитикой в реальном времени.

- Redis cache-aside и `singleflight` на редиректе, PostgreSQL как источник истины.
- Асинхронный pipeline Kafka → ClickHouse: редирект не ждёт аналитическое хранилище.
- Дедупликация событий, at-least-once доставка и коммит offset после записи.
- Локальный benchmark: 500 rps, p99 1,76 мс. Это не SLA.
- Unit, integration на testcontainers, e2e, CI и Grafana dashboard.

[Код](https://github.com/vovkqw/shortlink-analytics) · [SPEC](https://github.com/vovkqw/shortlink-analytics/blob/main/docs/SPEC.md) · [Benchmark](https://github.com/vovkqw/shortlink-analytics/blob/main/bench/results.txt)

### [AutoMarketBY](https://github.com/vovkqw/AutomarketBy) - маркетплейс

MVP автомобильного маркетплейса для Беларуси.

- Каталог, карточки объявлений, избранное, сравнение, кабинеты дилера и админ-панель.
- Next.js App Router, TypeScript, PostgreSQL, Prisma и NextAuth с ролями.
- API routes, валидация через Zod, seed-данные, Vitest и Docker Compose.
- Продуктовый MVP: часть интеграций сознательно вынесена за пределы первой версии.

[Код](https://github.com/vovkqw/AutomarketBy)

## Как я работаю

- Начинаю с контракта, модели данных и сценариев отказа, а потом пишу код.
- Покрываю изменения unit-, integration- и e2e-тестами.
- Смотрю на p95/p99, метрики и трейсы, а не только на среднее время ответа.
- Документирую компромиссы и ограничения, а не прячу их.
- Стараюсь, чтобы проект можно было поднять и проверить одной командой.

## Сейчас

Углубляюсь в распределённые системы: идемпотентность, ретраи, backpressure, at-least-once delivery и observability.

## Контакты

- GitHub: [@vovkqw](https://github.com/vovkqw)
- Email: [vovakalatsei@gmail.com](mailto:vovakalatsei@gmail.com)

Открыт к стажировкам и junior-позициям по Go backend.
