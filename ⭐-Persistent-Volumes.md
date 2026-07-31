Every database gets its own configuration directory (`/data/coolify/databases/<container-name>/`) holding its generated `docker-compose.yml` and README, plus an `ssl/` subdirectory for SSL-enabled engines. Actual data-volume mounts come from real, per-resource storage records rather than one fixed hardcoded path per engine.

Confirmed paths and the full reasoning are on the **[env-vars-and-volumes.html](https://terrence721.github.io/coolify-full/diagrams/env-vars-and-volumes.html)**, alongside [Environment Variable Strategy](./⭐-Environment-Variable-Strategy).
