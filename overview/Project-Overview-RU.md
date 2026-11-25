<img src="https://raw.githubusercontent.com/VolkovDani/project-creator/9d04799dc35617490cdd4e4ddc8642d9fa8e8433/frontend/public/icon-192.png" width="80" height="80" alt="">

# Project Creator

[English version](https://github.com/VolkovDani/project-creator/wiki/Project-Overview)

Project Creator помогает находить противоречия в бизнес-требованиях одного проекта.
Создавать и редактировать проекты и требования можно без модели. Подключите
модель эмбеддингов для поиска по смыслу или модель генерации для попарного
сравнения. Project Creator покажет возможное противоречие и версии исходных
требований, чтобы вы могли решить, нужна ли правка.

Приложение рассчитано на одного пользователя и работает без облачных ключей.

## Быстрый старт

Для установки нужны нативный Linux x86_64, Python 3 и Docker Engine с Compose 2.20 или новее.

```bash
git clone --branch develop https://github.com/VolkovDani/project-creator.git
cd project-creator
./project-creator setup
```

Команда запустит PostgreSQL, бэкенд и веб-интерфейс. Откройте выведенный адрес (по умолчанию [127.0.0.1:3000](http://127.0.0.1:3000)), чтобы создать проекты и требования.

В шапке рядом с выбором языка включите переключатель «Тёмная тема». Браузер запомнит выбор для следующих посещений.

## Подключение моделей

[Models Configurator](https://github.com/VolkovDani/models-configurator/blob/develop/README.ru.md) — отдельное приложение для подключения локальных и внешних моделей. В его панели можно посмотреть настроенные профили, доступность провайдеров и какие локальные модели загружены в память. Один менеджер могут использовать несколько приложений на одном компьютере.

Запустите менеджер, скопируйте ID профиля для каждой нужной роли и укажите его в приватном `.env` Project Creator. Для генерации и эмбеддингов можно выбрать разных провайдеров. После настройки выполните `./project-creator setup --device remote --switch-device`. В этом же режиме можно подключиться напрямую к OpenAI-совместимому API. Во время переноса существующие установки CPU, GPU и NPU могут продолжать работать с сохранёнными настройками. [Пример подключения](https://github.com/VolkovDani/project-creator/wiki/ADR-012-RU) · [Установка и выбор провайдеров](https://github.com/VolkovDani/project-creator/wiki/Setup-CLI-RU)

## Первая проверка

1. Создайте проект и добавьте два требования об одном правиле. Например, «Хранить журнал 30 дней» и «Удалять записи журнала через 7 дней».
2. Откройте раздел анализа, выберите «Все пары» и запустите проверку.
3. Откройте результат пары и сверьте объяснение с исходными текстами.

Чтобы остановить приложение с сохранением данных и моделей, выполните
`./project-creator down`. Для следующего запуска используйте `./project-creator up`.

## Документация

- [Установка и диагностика](https://github.com/VolkovDani/project-creator/wiki/Setup-CLI-RU) · [Установка с AI-ассистентом](https://github.com/VolkovDani/project-creator/wiki/AI-Assisted-Installation-RU)
- [Запуск вручную через Docker Compose, обновление и резервные копии](https://github.com/VolkovDani/project-creator/wiki/Docker-Compose-RU)
- [Поиск, индексация и анализ требований](https://github.com/VolkovDani/project-creator/wiki/Requirement-Analysis-RU)
- [Внешний ассистент через MCP](https://github.com/VolkovDani/project-creator/wiki/MCP-Integration-RU)
- [Разработка, тесты и CI](https://github.com/VolkovDani/project-creator/wiki/Development-RU) · [Архитектура](https://github.com/VolkovDani/project-creator/wiki/Architecture-Contracts)
- [Возможности и ограничения v0.1.0](https://github.com/VolkovDani/project-creator/wiki/Release-Notes-v0-1-0-RU) · [Цели проекта](https://github.com/VolkovDani/project-creator/wiki/Project-Goals-RU)

[Смысловые типы, формы, ручное подтверждение и фоновая проверка с локальной Laya](https://github.com/VolkovDani/project-creator/wiki/Requirement-Classification-RU).

---

[О проекте](https://github.com/VolkovDani/project-creator/wiki/Overview-RU) · [Исходник](https://github.com/VolkovDani/project-creator/blob/c8a94de8165e4d8ca1c2b321b07d044209e023b8/README.md)
