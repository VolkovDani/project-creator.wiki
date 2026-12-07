# Project Creator v0.2.4 — Deployment compatibility and generation diagnostics

[Русская версия](https://github.com/VolkovDani/project-creator/wiki/Release-Notes-v0-2-4-RU)

## Changes

- The frontend can be built for an optional BFF path such as `/project-creator`. GraphQL and SSE requests, frontend assets, and exported diagram links use the prefix. Portal deployments can enable the BFF CSRF header. [BFF deployment guide](https://github.com/VolkovDani/project-creator/blob/v0.2.4/docs/development.md#nextjs-interface)
- The backend logs structured HTTP outcomes with request IDs and bounded reasons. Analysis results, pair cards, and requirement summaries explain timeouts, token limits, unavailable models, and provider HTTP errors. [Request logs](https://github.com/VolkovDani/project-creator/blob/v0.2.4/docs/development.md#backend-request-logs) · [Generation diagnostics](https://github.com/VolkovDani/project-creator/blob/v0.2.4/docs/adr/012-standalone-model-manager.md#diagnose-failed-generation)
- Technical settings can use the completion ceiling of a managed vLLM profile. Compatible Models Configurator profiles also let operators inherit the reasoning policy, disable thinking, or set a numeric budget within the total completion limit. [Managed chat limits](https://github.com/VolkovDani/project-creator/blob/v0.2.4/docs/development.md)

## Install or update

Use the sources at `v0.2.4`, sign in to Docker Hardened Images with `docker login dhi.io`, and use the usual `./project-creator setup` or `./project-creator up`. Back up PostgreSQL before upgrading. The new schema adds a nullable reasoning setting. To return to v0.2.3 after the migration, use the pre-upgrade backup. [CLI guide](https://github.com/VolkovDani/project-creator/blob/v0.2.4/docs/setup-cli.en.md)

## Verification

A database created by v0.2.3 upgraded from migration 29 to 30 while retaining an existing requirement and the saved model token limits. The rollback test started v0.2.3 with the restored pre-upgrade backup. The mixed old-client/new-manager and new-client/old-manager workflows passed with synthetic providers. The managed vLLM settings test used a real manager binary and a deterministic vLLM endpoint. Live Nemotron acceptance is tracked in Models Configurator. [Release PR](https://github.com/VolkovDani/project-creator/pull/475) · [Live runtime verification](https://github.com/VolkovDani/models-configurator/issues/46)
