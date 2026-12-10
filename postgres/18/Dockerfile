# syntax=docker/dockerfile:1

# PGDG has not published pgvector 1.0.0 packages yet, and upstream 1.0.0
# requires PostgreSQL 15+ (PG13/14 support was dropped), so compile it from
# source instead of relying on postgresql-18-pgvector.
FROM postgres:18 AS pgvector-builder
ARG PGVECTOR_VERSION=1.0.0
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential ca-certificates curl postgresql-server-dev-18 \
    && curl -fsSL "https://github.com/pgvector/pgvector/archive/refs/tags/v${PGVECTOR_VERSION}.tar.gz" \
         | tar -xz -C /tmp \
    && make -C "/tmp/pgvector-${PGVECTOR_VERSION}" with_llvm=no \
    && make -C "/tmp/pgvector-${PGVECTOR_VERSION}" with_llvm=no install \
    && rm -rf /var/lib/apt/lists/*

FROM postgres:18

SHELL ["/bin/bash", "-euxo", "pipefail", "-c"]

# Add PostgreSQL PGDG repository
COPY postgresql.gpg /usr/share/keyrings/postgresql.gpg
RUN apt-get update && apt-get install -y --no-install-recommends \
        apt-transport-https ca-certificates curl gnupg \
    && echo "deb [signed-by=/usr/share/keyrings/postgresql.gpg] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main" > /etc/apt/sources.list.d/pgdg.list \
    && rm -rf /var/lib/apt/lists/*

# Add TimescaleDB repository
COPY timescaledb.gpg /usr/share/keyrings/timescaledb.gpg
RUN echo "deb [signed-by=/usr/share/keyrings/timescaledb.gpg] https://packagecloud.io/timescale/timescaledb/debian/ trixie main" \
      > /etc/apt/sources.list.d/timescaledb.list

# Install PGDG-only extensions (no external library dependencies)
RUN apt-get update && apt-get install -y --no-install-recommends \
        postgresql-18-repack \
        postgresql-18-cron \
        postgresql-18-wal2json \
        postgresql-18-pgaudit \
        postgresql-18-orafce \
        postgresql-18-pgtap \
        postgresql-18-hypopg \
        postgresql-18-pglogical \
        postgresql-18-pg-hint-plan \
    && rm -rf /var/lib/apt/lists/*

# Install pgvector 1.0.0 built from source in the pgvector-builder stage.
COPY --from=pgvector-builder /usr/lib/postgresql/18/lib/vector.so /usr/lib/postgresql/18/lib/
COPY --from=pgvector-builder /usr/share/postgresql/18/extension/vector.control /usr/share/postgresql/18/extension/
COPY --from=pgvector-builder /usr/share/postgresql/18/extension/vector--*.sql /usr/share/postgresql/18/extension/

# Install extensions with Debian library dependencies (may fail in restricted networks)
RUN apt-get update && apt-get install -y --no-install-recommends \
        postgresql-18-postgis-3 \
        postgresql-18-postgis-3-scripts \
        postgresql-18-pgrouting \
        postgresql-18-partman \
    || echo "Warning: Some Debian-dependent packages skipped (PostGIS, pgrouting, partman)" \
    && rm -rf /var/lib/apt/lists/*

# Install TimescaleDB separately: upstream only ships amd64 metapackages and has
# dropped older version/arch combinations, so this step is best-effort and must
# never take the PostGIS group above down with it.
RUN apt-get update && apt-get install -y --no-install-recommends \
        timescaledb-2-postgresql-18 \
    || echo "Warning: TimescaleDB skipped for this version/architecture" \
    && rm -rf /var/lib/apt/lists/*

# Add Groonga repository for PGroonga full text search.
COPY groonga-archive-keyring.asc /usr/share/keyrings/groonga-archive-keyring.asc
RUN echo "deb [signed-by=/usr/share/keyrings/groonga-archive-keyring.asc] https://packages.groonga.org/debian trixie main" \
      > /etc/apt/sources.list.d/groonga.list

# Install PGroonga. Kept isolated and best-effort: the Groonga repo
# ships pgdg packages only for amd64/arm64 and for released PG majors,
# so ppc64le and newly released majors must not break other groups.
RUN apt-get update && apt-get install -y --no-install-recommends \
        postgresql-18-pgdg-pgroonga \
    || echo "Warning: PGroonga skipped for this version/architecture" \
    && rm -rf /var/lib/apt/lists/*

# Install pg_jsonschema from upstream release .deb packages. No apt repository
# exists for this extension; Supabase publishes PG14-18 packages for amd64/arm64
# only. Kept isolated and best-effort so ppc64le and unsupported majors are safe.
RUN arch="$(dpkg --print-architecture)"; \
    if [ "$arch" = "amd64" ] || [ "$arch" = "arm64" ]; then \
      apt-get update && apt-get install -y --no-install-recommends curl ca-certificates \
      && curl -fsSL -o /tmp/pg_jsonschema.deb \
         "https://github.com/supabase/pg_jsonschema/releases/download/v0.3.4/pg_jsonschema-v0.3.4-pg18-${arch}-linux-gnu.deb" \
      && apt-get install -y --no-install-recommends /tmp/pg_jsonschema.deb \
      && rm -f /tmp/pg_jsonschema.deb \
      || echo "Warning: pg_jsonschema skipped for this version/architecture"; \
    else \
      echo "Warning: pg_jsonschema skipped (unsupported architecture: $arch)"; \
    fi \
    && rm -rf /var/lib/apt/lists/*

# Optional Groonga tokenizer / token filter plugins (TokenMecab,
# TokenFilterStem). Their failure never costs the PGroonga install.
RUN apt-get update && apt-get install -y --no-install-recommends \
        groonga-tokenizer-mecab \
        groonga-token-filter-stem \
    || echo "Warning: Optional Groonga plugins skipped" \
    && rm -rf /var/lib/apt/lists/*

RUN printf '\nshared_preload_libraries = '\''pg_stat_statements,pg_cron,auto_explain,pgaudit'\''\npg_stat_statements.track = all\npg_cron.database = '\''postgres'\''\n' >> /usr/share/postgresql/postgresql.conf.sample
