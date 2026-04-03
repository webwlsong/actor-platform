# Actor Platform Development Guide

## Cursor Cloud specific instructions

### System Requirements

- **Java 8 (JDK 8)** is required. The server uses `-target:jvm-1.8` and checks `java.specification.version == 1.8` at build time. Set `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64` and ensure Java 8 is the default.
- **PostgreSQL 10** is required. Flyway 3.1 (used by the server) is incompatible with PostgreSQL 11+ due to removed `pg_proc.proisagg` column. Configure with `trust` auth for local connections and `max_connections = 500`.
- **SBT 0.13.9 launcher** must be used. The system `sbt` package (1.x) launcher is incompatible with SBT 0.13.9 projects (`compiler-interface-src` not found). Download the launcher from `https://repo.typesafe.com/typesafe/ivy-releases/org.scala-sbt/sbt-launch/0.13.9/sbt-launch.jar`.
- **protobuf-compiler** (`protoc`) must be installed for protobuf code generation.

### Running the Server

```bash
cd actor-server
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
java -Dfile.encoding=UTF-8 -Xms512m -Xmx1024m -Xss4M -XX:ReservedCodeCacheSize=128m \
  -jar /tmp/sbt-launch-0.13.9.jar compile
```

Use `sbt "project actor-tests" test` (via the 0.13.9 launcher) to run tests. See `actor-server/project/Testing.scala` for test configs (unit, integration, e2e).

### Build File Changes Required for Cloud

The following build files have HTTP URLs and dead dependencies that must be patched:

- `actor-server/project/plugins.sbt`: Change `http://` resolver URLs to `https://`. Comment out `flyway-sbt` plugin (unavailable on any repository).
- `actor-server/project/Dependencies.scala`: Use `akka-persistence-jdbc` v1.0.7 (1.1.7 was bintray-only), `eaio.uuid` v3.2 (3.4 unavailable, eaio.com is dead).
- `actor-server/project/Resolvers.scala`: Replace dead `eaio.com` repo URL.
- `aws-wrap` v0.7.2 must be built from source (`git clone --branch v0.7.2 https://github.com/dwhjames/aws-wrap.git && sbt +publishLocal`) since bintray is shut down.

### Web App (actor-apps/app-web)

The web app cannot currently be installed due to dead git dependencies in `package.json`:
- `olegshilov/material-ui` fork has been deleted from GitHub (404).
- `git://` protocol URLs are blocked; must use `https://` via git config rewrites.

### PostgreSQL Setup

```bash
sudo pg_ctlcluster 10 main start
sudo -u postgres createdb actor
```

The server connects to `127.0.0.1:5432` database `actor` as user `postgres` with empty password (see `actor-persist/src/main/resources/reference.conf`).

### Key Gotchas

- The SBT 0.13.9 launcher JAR should be cached at `/tmp/sbt-launch-0.13.9.jar`. If missing, re-download from `https://repo.typesafe.com/typesafe/ivy-releases/org.scala-sbt/sbt-launch/0.13.9/sbt-launch.jar`.
- Many test failures are expected in resource-constrained environments due to Akka cluster timeouts and connection pool exhaustion.
- Git config must include `url."https://github.com/".insteadOf = git://github.com/` to handle old `git://` protocol URLs.
