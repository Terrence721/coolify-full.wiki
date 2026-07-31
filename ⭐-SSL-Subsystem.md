One CA certificate per server, generated automatically on first use and reused by every database on it; one leaf certificate per database, signed by that CA. Every engine except ClickHouse.

The full model, mount paths, and TLS flags are on the "SSL Subsystem" zoom-in of the **[deployment-pipeline.html](https://terrence721.github.io/coolify-full/diagrams/deployment-pipeline.html)**, alongside the rest of the provisioning pipeline, rather than repeated on a separate page.
