`StartMysql` provisions MySQL databases through the same 7-step pipeline every engine follows (see [StartActions Overview](./⭐-StartActions-Overview)). MySQL's own specifics — SSL support, cert mount path, healthcheck probe — are covered in the **[database-provisioning-engines.html](https://terrence721.github.io/coolify-full/diagrams/database-provisioning-engines.html)**, alongside the other 7 engines, rather than repeated here.

MySQL supports SSL/TLS through the shared [SSL Subsystem](./⭐-SSL-Subsystem) (one CA per server, one leaf certificate per database).
