# Engineering and architecture

[Home](https://github.com/VolkovDani/project-creator/wiki/Home-en) · [Русская версия](https://github.com/VolkovDani/project-creator/wiki/Engineering-RU)

Architecture contracts, ADRs, local development and CI.

[Project access and archive decisions for #452](https://github.com/VolkovDani/project-creator/wiki/Access-Decisions-452)

## Components

```mermaid
flowchart LR
    UI["Next.js · frontend"] -->|"GraphQL"| API["Go · API"]
    API -->|"SSE · invalidation"| UI
    API --> DB["PostgreSQL · records and indexes"]
    API -.->|"Versioned API"| MC["Models Configurator · optional"]
    MC --> ROLES["Generation, embeddings, classification"]
```

[Architecture contracts (RU)](https://github.com/VolkovDani/project-creator/wiki/Architecture-Contracts) · [ADR-012: model manager](https://github.com/VolkovDani/project-creator/wiki/ADR-012)

## Architecture contracts

| Document | RU | EN |
| --- | --- | --- |
| Архитектурные контракты | [RU](https://github.com/VolkovDani/project-creator/wiki/Architecture-Contracts) | — |

## Architecture decision records

| Document | RU | EN |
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
| ADR-011 — Untitled UI styles for requirements and analysis | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-011-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/ADR-011) |
| ADR-012. Optional same-host model manager | [RU](https://github.com/VolkovDani/project-creator/wiki/ADR-012-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/ADR-012) |

## Repository workflow

| Document | RU | EN |
| --- | --- | --- |
| Development and testing | [RU](https://github.com/VolkovDani/project-creator/wiki/Development-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/Development) |
| Repository Instructions | [RU](https://github.com/VolkovDani/project-creator/wiki/Repository-Instructions-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/Repository-Instructions) |
| GitHub CLI (gh) | [RU](https://github.com/VolkovDani/project-creator/wiki/GitHub-CLI) | — |
| Documentation languages | [RU](https://github.com/VolkovDani/project-creator/wiki/Documentation-Languages-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/Documentation-Languages) |

## CI and dependencies

| Document | RU | EN |
| --- | --- | --- |
| Кеш Docker-сборок в GitHub Actions | [RU](https://github.com/VolkovDani/project-creator/wiki/CI-Docker-Cache) | — |
| Automated dependency updates | [RU](https://github.com/VolkovDani/project-creator/wiki/Dependency-Updates-RU) | [EN](https://github.com/VolkovDani/project-creator/wiki/Dependency-Updates) |
| Зависимости генерации GraphQL | [RU](https://github.com/VolkovDani/project-creator/wiki/GraphQL-Codegen-Dependencies) | — |
