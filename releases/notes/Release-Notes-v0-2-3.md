# Project Creator v0.2.3 — Dependency security updates

[Русская версия](https://github.com/VolkovDani/project-creator/wiki/Release-Notes-v0-2-3-RU)

## Security

- The opt-in Intel NPU export environment uses Optimum Intel 2.3.0 and Transformers 5.15.1. That compatible combination fixes two Transformers advisories affecting the previous exporter. The direct NPU runtime uses NumPy 2.5.5. [NPU security issue](https://github.com/VolkovDani/project-creator/issues/144)
- The minimum Go version is 1.26.11. The patch also updates the GraphQL and MCP libraries, frontend dependencies, and the versions of bundled Ollama and setup-node. [Dependency changes](https://github.com/VolkovDani/project-creator/pull/458)

## Compatibility fixes

- Existing Intel NPU weights keep their export provenance during profile migration, including when setup runs on Python 3.10.
- The AMD Vulkan profile selects the first device by default and supports integrated Radeon GPUs. Existing managed vLLM classification profiles can pin the model by Git revision. [Release PR](https://github.com/VolkovDani/project-creator/pull/461)

## Install or update

Use the sources at tag `v0.2.3`. For source builds, run `docker login dhi.io` with a free Docker account and use your usual `./project-creator setup` or `./project-creator up`. For an existing direct Intel NPU installation, run `./project-creator setup --device npu` when no inference is running to migrate the verified model profile. [CLI guide](https://github.com/VolkovDani/project-creator/blob/6d2fc9251f70477947efe7a17c956f48efa8cbb4/docs/setup-cli.en.md) · [Dependency guide](https://github.com/VolkovDani/project-creator/blob/6d2fc9251f70477947efe7a17c956f48efa8cbb4/docs/dependency-updates.md)

## Verification

On an Intel Core Ultra 7 268V, the release candidate analyzed two synthetic requirements through GraphQL and detected the expected conflict on Intel AI Boost with Qwen2.5-7B INT4. All 14 adapter comparison fixtures passed with migrated weights, and generation recovered after cancellation in 15.32 s. The earlier dependency merge also verified a fresh export on the same laptop. The AMD Vulkan checks used a Radeon 780M. [Release PR](https://github.com/VolkovDani/project-creator/pull/461) · [Hardware details](https://github.com/VolkovDani/project-creator/pull/458)

[Releases](https://github.com/VolkovDani/project-creator/wiki/Releases)
