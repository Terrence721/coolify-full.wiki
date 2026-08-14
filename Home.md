A professionally enhanced fork of Coolify (a self-hostable PaaS): a live Laravel monolith modernized to React 19 + Inertia incrementally, one page at a time, alongside a sustained static-analysis hardening pass and a full code-review audit. Not affiliated with the [Coolify](https://github.com/coollabsio/coolify) team — a technical portfolio artifact only.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source (the diagram pages, `docs/`, `todo.md`) rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/coolify-full#readme) and [`todo.md`](https://github.com/Terrence721/coolify-full/blob/main/todo.md) in the main repo.

## Architecture

- [Architecture Overview](./⭐-Architecture-Overview) — subsystems, core principles, system diagram
- [System Components](./⭐-System-Components) — one Laravel app, no separate API server, one deployment
- [Deployment Flow](./⭐-Deployment-Flow) — the 7-step provisioning pipeline, end to end
- [React 19 Migration](./⭐-React-19-Migration) — the Livewire → Inertia + React story, page by page
- [Testing Strategy](./⭐-Testing-Strategy) — the Pest/Vitest/browser-smoke 3-layer split, real bugs only one layer caught

## Shared Subsystems

- [SSL Subsystem](./⭐-SSL-Subsystem) — one CA per server, one leaf certificate per database
- [Docker Orchestration](./⭐-Docker-Orchestration) — dynamic Compose generation per database
- [Persistent Volumes](./⭐-Persistent-Volumes) — local data/config/SSL directory creation
- [Environment Variable Strategy](./⭐-Environment-Variable-Strategy) — how each engine's env vars get built
- [StartActions Overview](./⭐-StartActions-Overview) — one dedicated provisioning class per engine

## Database Engines

[StartMysql](./⭐-StartMysql) · [StartMariadb](./⭐-StartMariadb) · [StartPostgresql](./⭐-StartPostgresql) · [StartRedis](./⭐-StartRedis) · [StartKeydb](./⭐-StartKeydb) · [StartDragonfly](./⭐-StartDragonfly) · [StartMongodb](./⭐-StartMongodb) · [StartClickhouse](./⭐-StartClickhouse)

## Elsewhere

- [Diagram pages](https://terrence721.github.io/coolify-full/diagrams/system-architecture.html) — the primary architecture reference the pages above point to
- [Portfolio page](https://terrence721.github.io/coolify-full/portfolio.html)
- [GitHub Project board](https://github.com/users/Terrence721/projects/1)
