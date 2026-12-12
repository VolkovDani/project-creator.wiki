# Разработка и архитектура

[Главная](https://github.com/VolkovDani/project-creator/wiki/Home) · [English](https://github.com/VolkovDani/project-creator/wiki/Engineering)

Архитектурные контракты, ADR, локальная разработка и CI.

[Права доступа и архив проектов — решения по #452](https://github.com/VolkovDani/project-creator/wiki/Access-Decisions-452-RU)

## Компоненты

```mermaid
flowchart LR
    UI["Next.js · интерфейс"] -->|"GraphQL"| API["Go · API"]
    API -->|"SSE · инвалидация"| UI
    API --> DB["PostgreSQL · требования и индексы"]
    API -.->|"Версионированный API"| MC["Models Configurator · опционально"]
    MC --> ROLES["Генерация, эмбеддинги, классификация"]
```

[Архитектурные контракты](https://github.com/VolkovDani/project-creator/wiki/Architecture-Contracts) · [ADR-012: менеджер моделей](https://github.com/VolkovDani/project-creator/wiki/ADR-012-RU)

## Архитектурные контракты

| Документ | RU | EN |
| --- | --- | --- |
| Архитектурные контракты | [RU](https://github.com/VolkovDani/project-creator/wiki/Architecture-Contracts) | — |

## Архитектурные решения (ADR)

| Документ | RU | EN |
| --- | --- | --- |
| ADR-001: PostgreSQL и pgvector для MVP | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-001) | — |
| ADR-002: явный локальный генератор OpenVINO GenAI на Intel NPU | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-002) | — |
| ADR-003: очередь связанных/всех пар и переиспользование сравнений | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-003) | — |
| ADR-004: Курсорные списки и виртуализация | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-004) | — |
| ADR-005: долговечная фоновая индексация | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-005) | — |
| ADR-006: Компактные live-снимки анализа | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-006) | — |
| ADR-007: явная замена анализа с сохранением текущей пары | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-007) | — |
| ADR-008: локальный двухэтапный анализ пар | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-008) | — |
| ADR-009: версионируемые выжимки требований | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-009) | — |
| ADR-010: Laya как необязательная предварительная классификация | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-010) | — |
| ADR-011 — Стили Untitled UI для требований и анализа | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-011-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/ADR-011) |
| ADR-012. Опциональный менеджер моделей на одном хосте | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-012-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/ADR-012) |

## Работа с репозиторием

| Документ | RU | EN |
| --- | --- | --- |
| Разработка и проверки | [RU](https://github.com/VolkovDani/project-creator/wiki/Development-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/Development) |
| Инструкции для работы в репозитории | [RU](https://github.com/VolkovDani/project-creator/wiki/Repository-Instructions-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/Repository-Instructions) |
| GitHub CLI (gh) | [RU](https://github.com/VolkovDani/project-creator/wiki/GitHub-CLI) | — |
| Языки документации | [RU](https://github.com/VolkovDani/project-creator/wiki/Documentation-Languages-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/Documentation-Languages) |

## CI и зависимости

| Документ | RU | EN |
| --- | --- | --- |
| Кеш Docker-сборок в GitHub Actions | [RU](https://github.com/VolkovDani/project-creator/wiki/CI-Docker-Cache) | — |
| Автоматические обновления зависимостей | [RU](https://github.com/VolkovDani/project-creator/wiki/Dependency-Updates-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/Dependency-Updates) |
| Зависимости генерации GraphQL | [RU](https://github.com/VolkovDani/project-creator/wiki/GraphQL-Codegen-Dependencies) | — |
