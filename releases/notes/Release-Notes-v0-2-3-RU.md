# Project Creator v0.2.3 — Обновление безопасности зависимостей

[English version](https://github.com/VolkovDani/project-creator/wiki/Release-Notes-v0-2-3)

## Безопасность

- В отдельном окружении экспорта для Intel NPU используются Optimum Intel 2.3.0 и Transformers 5.15.1. Эта совместимая связка устраняет две уязвимости Transformers, затрагивавшие прежний экспортёр. Прямой runtime NPU использует NumPy 2.5.5. [Задача по безопасности NPU](https://github.com/VolkovDani/project-creator/issues/144)
- Минимальная версия Go повышена до 1.26.11. Обновлены библиотеки GraphQL и MCP, зависимости фронтенда, встроенный Ollama и setup-node. [Изменения зависимостей](https://github.com/VolkovDani/project-creator/pull/458)

## Исправления совместимости

- При миграции профиля Intel NPU сохраняются сведения об экспорте существующих весов, в том числе при запуске установщика на Python 3.10.
- Профиль AMD Vulkan по умолчанию выбирает первое устройство и поддерживает встроенные Radeon. Существующие профили классификации через управляемый vLLM могут закреплять модель по ревизии Git. [PR выпуска](https://github.com/VolkovDani/project-creator/pull/461)

## Установка или обновление

Используйте исходники из тега `v0.2.3`. Для сборки из исходников выполните `docker login dhi.io` с бесплатной учётной записью Docker, затем используйте привычную команду `./project-creator setup` или `./project-creator up`. В существующей прямой установке Intel NPU выполните `./project-creator setup --device npu`, когда генерация не запущена, чтобы перенести проверенный профиль модели. [Руководство по CLI](https://github.com/VolkovDani/project-creator/blob/6d2fc9251f70477947efe7a17c956f48efa8cbb4/docs/setup-cli.md) · [Руководство по зависимостям](https://github.com/VolkovDani/project-creator/blob/6d2fc9251f70477947efe7a17c956f48efa8cbb4/docs/dependency-updates.ru.md)

## Проверки

На Intel Core Ultra 7 268V кандидат на выпуск проанализировал два синтетических требования через GraphQL и нашёл ожидаемое противоречие на Intel AI Boost с Qwen2.5-7B INT4. На перенесённых весах прошли все 14 проверок адаптера, а после отмены генерация восстановилась за 15,32 с. В рамках сводного обновления зависимостей на том же ноутбуке проверили и новый экспорт весов. Проверки AMD Vulkan выполнялись на Radeon 780M. [PR выпуска](https://github.com/VolkovDani/project-creator/pull/461) · [Аппаратные проверки](https://github.com/VolkovDani/project-creator/pull/458)

[Выпуски](https://github.com/VolkovDani/project-creator/wiki/Releases-RU)
