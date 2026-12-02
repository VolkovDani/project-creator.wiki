# Project Creator v0.2.2 — Защищённые контейнеры фронтенда

[English version](https://github.com/VolkovDani/project-creator/wiki/Release-Notes-v0-2-2)

Фронтенд собирается и запускается на Docker Hardened Images с Bun 1.4.5 на Alpine 3.23. Перед компиляцией Next.js сборка генерирует типы GraphQL и выполняет unit-тесты фронтенда. Standalone-сервер работает от непривилегированного пользователя, проверка состояния в Compose выполняется через Bun. [Изменения](https://github.com/VolkovDani/project-creator/pull/455)

## Установка или обновление

Перед сборкой фронтенда из исходников выполните `docker login dhi.io` с бесплатной учётной записью Docker. Затем выполните привычную команду `./project-creator setup` или `./project-creator up`. При ручной установке через Compose пересоберите стек командой `docker compose up -d --build --wait` с прежним именем Compose-проекта и настройками. [Руководство по CLI](https://github.com/VolkovDani/project-creator/blob/v0.2.2/docs/setup-cli.md) · [Руководство по Compose](https://github.com/VolkovDani/project-creator/blob/v0.2.2/docs/compose.ru.md)

## Проверки

Compose smoke-тест в CI использует синтетические ответы моделей. Он проверяет запуск фронтенда, запросы через GraphQL-прокси и сохранность данных после перезапуска PostgreSQL и бэкенда.

[Выпуски](https://github.com/VolkovDani/project-creator/wiki/Releases-RU)
