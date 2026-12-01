# Project Creator v0.2.1 — Requirement classification with local vLLM

[Русская версия](https://github.com/VolkovDani/project-creator/wiki/Release-Notes-v0-2-1-RU)

Requirement classification can now use D3 on a local vLLM deployment through Models Configurator v0.1.0. Project Creator sends the question and its options to the manager and shows the suggested meaning and form for review. The user confirms the classification. [Project Creator issue](https://github.com/VolkovDani/project-creator/issues/449) · [Models Configurator adapter](https://github.com/VolkovDani/models-configurator/issues/36)

## Connect the classifier

1. Deploy vLLM with a local copy of a reviewed D3 revision. The guide uses vLLM 0.34.0 and a pinned D3 Edge revision. Configure a Models Configurator v0.1.0 profile with provider `vllm`, role `decision`, the served model name and the SHA-256 of the artifact manifest. [Manager guide](https://github.com/VolkovDani/models-configurator/blob/v0.1.0/docs/decision-models.md)
2. Copy the full profile ID from the manager’s `GET /v1/models`. In Project Creator’s private `.env`, enter the ID and the 64-character artifact SHA-256 pinned by the manager. The example uses the served name `d3-edge`. For a native manager on the same host, use its reachable local address.

```dotenv
PROJECT_CREATOR_RECORD_CLASSIFIER=systemone-review
PROJECT_CREATOR_RECORD_CLASSIFIER_RUNTIME=managed
PROJECT_CREATOR_RECORD_CLASSIFIER_URL=http://models-configurator:8317/v1
PROJECT_CREATOR_RECORD_CLASSIFIER_PROFILE=<profile-id>
PROJECT_CREATOR_RECORD_CLASSIFIER_MODEL=d3-edge
PROJECT_CREATOR_RECORD_CLASSIFIER_DIGEST=<artifact-sha256>
```

When every role uses the manager, link the installations with `./project-creator setup --device remote --models-configurator-dir ../models-configurator`. Add `--switch-device` when switching an existing installation. The enabled classifier processes project records. Open **Classification**, select a record, review the suggested meaning and form and save your decision. [Project Creator setup](https://github.com/VolkovDani/project-creator/blob/v0.2.1/docs/setup-cli.en.md)

## What the integration test covers

The contract test uses an HTTP fixture with deterministic vLLM responses. It checks the exchange of the question, choices and model identity between applications. Classification quality and speed on a particular device require a separate run with the model weights. The deployment operator verifies the artifact files.

[Releases](https://github.com/VolkovDani/project-creator/wiki/Releases)
