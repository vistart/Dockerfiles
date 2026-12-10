# syntax=docker/dockerfile:1

# PGDG has not published pgvector 1.0.0 packages yet, and upstream 1.0.0
# requires PostgreSQL 15+ (PG13/14 support was dropped), so compile it from
# source instead of relying on postgresql-19-pgvector.
FROM postgres:19 AS pgvector-builder
ARG PGVECTOR_VERSION=1.0.0
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential ca-certificates curl postgresql-server-dev-19 \
    && curl -fsSL "https://github.com/pgvector/pgvector/archive/refs/tags/v${PGVECTOR_VERSION}.tar.gz" \
         | tar -xz -C /tmp \
    && make -C "/tmp/pgvector-${PGVECTOR_VERSION}" with_llvm=no \
    && make -C "/tmp/pgvector-${PGVECTOR_VERSION}" with_llvm=no install \
    && rm -rf /var/lib/apt/lists/*

FROM postgres:19

SHELL ["/bin/bash", "-euxo", "pipefail", "-c"]

# Add PostgreSQL PGDG repository (PG19 packages live in the "19" component)
COPY postgresql.gpg /usr/share/keyrings/postgresql.gpg
RUN apt-get update && apt-get install -y --no-install-recommends \
        apt-transport-https ca-certificates curl gnupg \
    && echo "deb [signed-by=/usr/share/keyrings/postgresql.gpg] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main 19" > /etc/apt/sources.list.d/pgdg.list \
    && rm -rf /var/lib/apt/lists/*

# Install PGDG-only extensions (no external library dependencies)
# Note: wal2json and TimescaleDB are not yet packaged for PG19
RUN apt-get update && apt-get install -y --no-install-recommends \
        postgresql-19-repack \
        postgresql-19-cron \
        postgresql-19-pgaudit \
        postgresql-19-orafce \
        postgresql-19-pgtap \
        postgresql-19-hypopg \
        postgresql-19-pglogical \
    && rm -rf /var/lib/apt/lists/*

# Install pgvector 1.0.0 built from source in the pgvector-builder stage.
COPY --from=pgvector-builder /usr/lib/postgresql/19/lib/vector.so /usr/lib/postgresql/19/lib/
COPY --from=pgvector-builder /usr/share/postgresql/19/extension/vector.control /usr/share/postgresql/19/extension/
COPY --from=pgvector-builder /usr/share/postgresql/19/extension/vector--*.sql /usr/share/postgresql/19/extension/

# Install extensions with Debian library dependencies (may fail in restricted networks)
RUN apt-get update && apt-get install -y --no-install-recommends \
        postgresql-19-postgis-3 \
        postgresql-19-postgis-3-scripts \
        postgresql-19-pgrouting \
        postgresql-19-partman \
    || echo "Warning: Some Debian-dependent packages skipped (PostGIS, pgrouting, partman)" \
    && rm -rf /var/lib/apt/lists/*

RUN printf '\nshared_preload_libraries = '\''pg_stat_statements,pg_cron,auto_explain,pgaudit'\''\npg_stat_statements.track = all\npg_cron.database = '\''postgres'\''\n' >> /usr/share/postgresql/postgresql.conf.sample