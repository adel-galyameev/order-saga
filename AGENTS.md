# AGENTS.md

## Сборка и запуск

```bash
./mvnw clean compile       # Компиляция и генерация DTO/интерфейсов контроллеров OpenAPI
./mvnw spring-boot:run     # Запуск приложения (требуются PostgreSQL и Kafka)
./mvnw test               # Запуск тестов
```

**Обязательный порядок:** выполните `compile` до того, как код будет ссылаться на сгенерированные классы.

## Генерация кода OpenAPI (важно)

DTO и интерфейс `OrderControllerApi` **генерируются автоматически** из `src/main/resources/order-openAPI.yaml`. Сгенерированные файлы размещаются в `target/generated-sources/openapi/`.

- **Не редактируйте** файлы в `target/generated-sources/` — при компиляции они перезаписываются.
- Чтобы изменить контракт API или DTO, отредактируйте `order-openAPI.yaml`, затем повторно выполните компиляцию.
- `OrderControllerImpl` реализует сгенерированный интерфейс `OrderControllerApi`.

## Структура пакетов

- Корневой пакет: `ru.galuameev.order_saga` (обратите внимание: подчёркивание, а не дефис)
- Контроллеры: `ru.galuameev.order_saga.controller`
- Сервисы: `ru.galuameev.order_saga.service`
- DTO (сгенерированные): `ru.galuameev.order_saga.dto`

## Зависимости инфраструктуры

- **PostgreSQL** — требуется во время выполнения (по умолчанию: `localhost:5432/orders`)
- **Kafka** — требуется во время выполнения (по умолчанию: `localhost:9092`)
- **Liquibase** — управляет миграциями БД (`src/main/resources/db/changelog/`)

Настройте подключение с помощью переменных окружения: `DB_HOST_PORT`, `DB_USER`, `DB_PASSWORD`, `KAFKA_BOOTSTRAP_SERVERS`.

## Состояние проекта

Это **каркас проекта**. Методы сервисов пока являются заглушками (возвращают `null`). Контроллер делегирует вызовы стандартным методам сгенерированного интерфейса, которые возвращают `501 NOT_IMPLEMENTED`.
