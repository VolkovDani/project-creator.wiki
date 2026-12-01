# Project Creator v0.2.1 — Классификация требований с локальным vLLM

[English version](https://github.com/VolkovDani/project-creator/wiki/Release-Notes-v0-2-1)

Для проверки смысла и формы требования можно выбрать D3 на локальном vLLM через Models Configurator v0.1.0. Project Creator передаёт вопрос и варианты в API менеджера и показывает результат для проверки. Подтверждение классификации остаётся за пользователем. [Задача Project Creator](https://github.com/VolkovDani/project-creator/issues/449) · [Адаптер Models Configurator](https://github.com/VolkovDani/models-configurator/issues/36)

## Подключение

1. Разверните vLLM с локальной копией проверенной ревизии D3. Для воспроизведения в руководстве приведены vLLM 0.34.0 и закреплённая ревизия D3 Edge. Настройте в Models Configurator v0.1.0 профиль с провайдером `vllm`, ролью `decision`, именем модели, под которым работает сервер, и SHA-256 манифеста артефакта. [Руководство менеджера](https://github.com/VolkovDani/models-configurator/blob/v0.1.0/docs/decision-models.ru.md)
2. Скопируйте полный ID этого профиля из `GET /v1/models` менеджера. В приватном `.env` Project Creator укажите ID и 64-значный SHA-256, закреплённый в менеджере. Ниже `d3-edge` — имя модели из примера. Для нативного менеджера на том же хосте используйте его доступный локальный адрес.

```dotenv
PROJECT_CREATOR_RECORD_CLASSIFIER=systemone-review
PROJECT_CREATOR_RECORD_CLASSIFIER_RUNTIME=managed
PROJECT_CREATOR_RECORD_CLASSIFIER_URL=http://models-configurator:8317/v1
PROJECT_CREATOR_RECORD_CLASSIFIER_PROFILE=<profile-id>
PROJECT_CREATOR_RECORD_CLASSIFIER_MODEL=d3-edge
PROJECT_CREATOR_RECORD_CLASSIFIER_DIGEST=<artifact-sha256>
```

При работе всех ролей через менеджер свяжите установки командой `./project-creator setup --device remote --models-configurator-dir ../models-configurator`. При смене режима существующей установки добавьте `--switch-device`. Включённый классификатор обрабатывает записи проекта. Откройте «Классификация», выберите запись, проверьте предложенные смысл и форму и сохраните своё решение. [Настройка в Project Creator](https://github.com/VolkovDani/project-creator/blob/v0.2.1/docs/setup-cli.md)

## Что проверяет интеграция

Для проверки контракта используется управляемый HTTP-сервер с фиксированными ответами vLLM. Такой тест проверяет передачу вопроса, вариантов и идентификатора модели между приложениями. Качество классификации и скорость на конкретном оборудовании требуют отдельного прогона с весами модели. Проверку файлов артефакта выполняет оператор развёртывания.

[Выпуски](https://github.com/VolkovDani/project-creator/wiki/Releases-RU)
