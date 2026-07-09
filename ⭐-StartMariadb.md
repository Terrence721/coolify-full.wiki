StartMariadb
StartMariadb is the provisioning action responsible for launching MariaDB containers with secure defaults, persistent volumes, SSL/TLS support, engine‑specific environment variables, and predictable startup behavior. MariaDB is closely related to MySQL, but it has its own configuration requirements, runtime flags, and initialization behavior.

This page explains how StartMariadb works, what it generates, and how it fits into the broader provisioning system.

Purpose of StartMariadb
The StartMariadb action handles all logic required to start a MariaDB instance, including:

Validating configuration

Generating SSL certificates

Creating persistent volumes

Building environment variables

Generating Docker Compose

Applying MariaDB‑specific runtime flags

Configuring healthchecks

Starting the container

It ensures MariaDB is provisioned consistently and securely across all deployments.

MariaDB‑Specific Requirements
Although MariaDB is MySQL‑compatible, it has several engine‑specific differences:

1. Root Password
MariaDB requires:

Code
MARIADB_ROOT_PASSWORD
This is mandatory and injected automatically.

2. Initialization Variables
MariaDB supports:

Code
MARIADB_DATABASE
MARIADB_USER
MARIADB_PASSWORD
These variables mirror MySQL but use MariaDB‑specific names.

3. SSL/TLS Configuration
If SSL is enabled, MariaDB requires:

CA certificate

Server certificate

Server key

TLS configuration in my.cnf

Your StartMariadb action handles this automatically.

4. Data Directory
MariaDB stores data in:

Code
/var/lib/mysql
Even though it is MariaDB, the directory name remains mysql.

StartMariadb Lifecycle
mermaid
flowchart TD
    A[StartMariadb] --> B[Validate Configuration]
    B --> C[Generate SSL Certificates]
    C --> D[Generate Persistent Volumes]
    D --> E[Build Environment Variables]
    E --> F[Generate Docker Compose]
    F --> G[Start MariaDB Container]
1. Validate Configuration
StartMariadb checks:

Port availability

Required root password

Volume paths

SSL settings

Custom runtime options

If any required configuration is missing, the action fails early.

2. Generate SSL Certificates
If SSL is enabled:

A CA certificate is generated

A server certificate is generated

A server key is generated

Certificates are mounted into the container

MariaDB is configured to use TLS

Certificates are stored under:

Code
/data/coolify/ssl/<database-id>/
3. Generate Persistent Volumes
Using GeneratesLocalPersistentVolumes, StartMariadb creates:

Local data directory

SSL directory

Config directory (if needed)

Volumes are mapped into the container:

Code
/var/lib/mysql
/etc/mysql/ssl
This ensures data persists across container restarts.

4. Build Environment Variables
StartMariadb builds a complete environment variable set including:

Required
Code
MARIADB_ROOT_PASSWORD
Optional
Code
MARIADB_DATABASE
MARIADB_USER
MARIADB_PASSWORD
System
Internal variables required for provisioning.

SSL
If TLS is enabled:

Code
MARIADB_SSL_CA
MARIADB_SSL_CERT
MARIADB_SSL_KEY
5. Generate Docker Compose
StartMariadb generates a full Compose service definition including:

Image
Code
mariadb:<version>
Ports
Code
3306:3306
Volumes
Data directory

SSL directory

Config directory

Environment Variables
All normalized variables.

Healthcheck
MariaDB healthcheck typically uses:

Code
mysqladmin ping -h localhost
Runtime Options
MariaDB‑specific flags such as:

TLS enforcement

Custom config overrides

6. Start the Container
The generated Compose file is passed to the provisioning engine, which:

Creates the container

Applies resource limits

Connects networks

Starts MariaDB

Verifies healthcheck

Marks the database as running

Example Compose Snippet
(Conceptual example — your implementation generates this dynamically.)

Code
services:
  mariadb:
    image: mariadb:11
    ports:
      - "3306:3306"
    environment:
      MARIADB_ROOT_PASSWORD: "${MARIADB_ROOT_PASSWORD}"
      MARIADB_DATABASE: "${MARIADB_DATABASE}"
      MARIADB_USER: "${MARIADB_USER}"
      MARIADB_PASSWORD: "${MARIADB_PASSWORD}"
    volumes:
      - /data/coolify/mariadb/<id>/data:/var/lib/mysql
      - /data/coolify/ssl/<id>:/etc/mysql/ssl
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
Why StartMariadb Is Important
StartMariadb ensures:

Secure defaults

Predictable provisioning

Engine‑specific behavior

SSL/TLS support

Persistent storage

Clean environment variable handling

Consistent Docker orchestration

It is the foundation of MariaDB provisioning in your platform.
