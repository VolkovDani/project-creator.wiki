# Project Creator v0.2.2 — Hardened frontend containers

[Русская версия](https://github.com/VolkovDani/project-creator/wiki/Release-Notes-v0-2-2-RU)

The frontend now builds and runs on Docker Hardened Images with Bun 1.4.5 on Alpine 3.23. The build generates the GraphQL types and runs frontend unit tests before compiling Next.js. The standalone server runs as a non-root user and the Compose health check runs with Bun. [Change details](https://github.com/VolkovDani/project-creator/pull/455)

## Install or update

Run `docker login dhi.io` with a free Docker account before building the frontend from source. Then run your usual `./project-creator setup` or `./project-creator up`. For manual Compose installations, rebuild the stack with `docker compose up -d --build --wait` using the existing Compose project name and settings. [CLI guide](https://github.com/VolkovDani/project-creator/blob/v0.2.2/docs/setup-cli.en.md) · [Compose guide](https://github.com/VolkovDani/project-creator/blob/v0.2.2/docs/compose.md)

## Verification

The CI Compose smoke test uses synthetic model responses. It checks frontend startup, requests through the GraphQL proxy, and data persistence after restarting PostgreSQL and the backend.

[Releases](https://github.com/VolkovDani/project-creator/wiki/Releases)
