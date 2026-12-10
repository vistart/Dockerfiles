# Dockerfiles

Please choose specific branch which fit for your need.

## postgres 分支

基于官方 PostgreSQL 镜像构建，预先安装常用扩展插件。

### 版本与预装扩展

| 版本 | 基础镜像 | 支持架构 | 预装扩展 |
|------|----------|----------|----------|
| 9 | postgres:9 | amd64, arm64, arm, 386 | postgis-2.3, pgrouting, pgtap, orafce, pg_repack, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc |
| 10 (EOL, 已停止构建) | postgres:10 | amd64, arm64 | pg_repack, pg_cron, pglogical, pgaudit, orafce, pgtap, hypopg, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements |
| 11 (EOL, 已停止构建) | postgres:11 | amd64, arm64 | pg_repack, pg_cron, pglogical, pgaudit, orafce, pgtap, hypopg, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements, amcheck, pageinspect |
| 12 | postgres:12 | amd64, arm64, ppc64le | pg_repack, pg_cron, pglogical, pgaudit, orafce, pgtap, hypopg, pgvector, pg_partman*, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements, pgroonga |
| 13 | postgres:13 | amd64, arm64, ppc64le | pg_repack, pg_cron, pglogical, pgaudit, orafce, pgtap, hypopg, pgvector, postgis-3, pgrouting, pg_partman, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements, address_standardizer |
| 14 | postgres:14 | amd64, arm64, ppc64le | pg_repack, pg_cron, pglogical, pgaudit, orafce, pgtap, hypopg, pgvector, postgis-3, pgrouting, pg_partman, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements, pg_surgery, address_standardizer, pgroonga, pg_jsonschema |
| 15 | postgres:15 | amd64, arm64, ppc64le | pg_repack, pg_cron, pglogical, pgaudit, orafce, pgtap, hypopg, pgvector, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements, pg_surgery, pg_walinspect, pgroonga, pg_jsonschema |
| 16 | postgres:16 | amd64, arm64, ppc64le | pg_repack, pg_cron, pglogical, pgaudit, orafce, pgtap, hypopg, pgvector, postgis-3, pgrouting, pg_partman, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements, pg_surgery, pg_walinspect, address_standardizer, pgroonga, pg_jsonschema |
| 17 | postgres:17 | amd64, arm64, ppc64le | pg_repack, pg_cron, pglogical, pgaudit, orafce, pgtap, hypopg, pgvector, postgis-3, pgrouting, pg_partman, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements, pg_surgery, pg_walinspect, address_standardizer, pgroonga, pg_jsonschema |
| 18 | postgres:18 (latest) | amd64, arm64, ppc64le | pg_repack, pg_cron, pglogical, pgaudit, orafce, pgtap, hypopg, pgvector, postgis-3, pgrouting, pg_partman, pg_logicalinspect, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements, pg_surgery, pg_walinspect, address_standardizer, pgroonga, pg_jsonschema |
| 19 | postgres:19 | amd64, arm64, ppc64le | pg_repack, pg_cron, pgaudit, orafce, pgtap, hypopg, pglogical, pgvector, postgis-3, pgrouting, pg_partman, pg_logicalinspect, hstore, intarray, ltree, pg_trgm, pgcrypto, uuid-ossp, tablefunc, bloom, btree_gin, btree_gist, citext, cube, fuzzystrmatch, pg_stat_statements, pg_surgery, pg_walinspect, address_standardizer |

### 构建状态说明

- **PG10 / PG11 已停止构建**：PGDG 已下架 `bullseye-pgdg`（Debian 11 已 EOL）且不再为 PG10/11 打包扩展，
  这两个版本的构建已从工作流中移除。注册表上已有的镜像仍可继续使用，但不再更新。
- **TimescaleDB**：PG15–18 以独立步骤尽力安装（上游元包仅提供 amd64，arm64/ppc64le
  自动跳过）；PG9/12/13/14/19 不安装 TimescaleDB。TimescaleDB 安装失败被单独
  兜底，不会影响 PostGIS/pgrouting/partman 等其他扩展的安装。
- **仓库与基础镜像对齐**：PG13–19 的基础镜像为 trixie，均使用 trixie-pgdg /
  trixie 仓库；PG12 基础镜像为 bookworm，使用 bookworm-pgdg。基础镜像升级导致 dist
  漂移时，需同步调整本节仓库配置（PG15 即为此修复）。
- **PGroonga**：来自 packages.groonga.org（Groonga 仓库），PG12 走 bookworm、PG14–18 走
  trixie；PG13（trixie 仓库无包）、PG19（尚未打包）以及已停更的 PG9/10/11 不安装。Groonga
  仓库仅提供 amd64/arm64 扩展包，ppc64le 构建自动跳过。
- **pg_jsonschema**：上游（supabase/pg_jsonschema）不提供 apt 仓库，改从 GitHub Release
  安装官方 .deb（v0.3.4，包名 `pg-jsonschema-postgresql-<N>`）。仅 PG14–18 提供 amd64/arm64
  包；ppc64le 自动跳过，PG13/PG19（上游未打包）与已停更的 PG9/10/11 不安装。失败被单独兜底。
- **pgvector**：PGDG 尚未发布 1.0.0 包（截至 2026-12 仍为 0.8.7），且上游 1.0.0 仅支持
  PG15+（已放弃 PG13/14）。因此 PG15–19 在独立的构建阶段从源码编译 `v1.0.0`
  （可通过 `PGVECTOR_VERSION` 构建参数调整），PG13/14 继续使用 PGDG 的 0.8.7，
  PG12 使用最后一个可用版本 0.7.4。升级到 1.0.0 需注意：HNSW 默认启用
  iterative index scan，IVFFlat 默认 `probes = sqrt(lists)`，索引支持异步 I/O；
  带距离过滤的查询建议改用 `MATERIALIZED` CTE 或关闭 `hnsw.iterative_scan`。

### 扩展详细矩阵

| 扩展 | PG9 | PG10 | PG11 | PG12 | PG13 | PG14 | PG15 | PG16 | PG17 | PG18 | PG19 |
|------|-----|------|------|------|------|------|------|------|------|------|------|
| **postgis** | 2.3.1 | ✗ | ✗ | ✗ | 3.6.3 | 3.6.3 | ✗ | 3.6.3 | 3.6.3 | 3.6.3 | 3.6.4 |
| **postgis_raster** | ✗ | ✗ | ✗ | ✗ | 3.6.3 | 3.6.3 | ✗ | 3.6.3 | 3.6.3 | 3.6.3 | 3.6.4 |
| **postgis_sfcgal** | 2.3.1 | ✗ | ✗ | ✗ | 3.6.3 | 3.6.3 | ✗ | 3.6.3 | 3.6.3 | 3.6.3 | 3.6.4 |
| **postgis_topology** | 2.3.1 | ✗ | ✗ | ✗ | 3.6.3 | 3.6.3 | ✗ | 3.6.3 | 3.6.3 | 3.6.3 | 3.6.4 |
| **postgis_tiger_geocoder** | 2.3.1 | ✗ | ✗ | ✗ | 3.6.3 | 3.6.3 | ✗ | 3.6.3 | 3.6.3 | 3.6.3 | 3.6.4 |
| **pgrouting** | 2.3.2 | ✗ | ✗ | ✗ | 4.0.1 | 4.0.1 | ✗ | 4.0.1 | 4.0.1 | 4.0.1 | 4.0.1 |
| **pgroonga** | ✗ | ✗ | ✗ | 3.2.4 | ✗ | 4.1.0 | 4.1.0 | 4.1.0 | 4.1.0 | 4.1.0 | ✗ |
| **pg_jsonschema** | ✗ | ✗ | ✗ | ✗ | ✗ | 0.3.4 | 0.3.4 | 0.3.4 | 0.3.4 | 0.3.4 | ✗ |
| **vector** | ✗ | ✗ | ✗ | 0.7.4 | 0.8.7 | 0.8.7 | 1.0.0 | 1.0.0 | 1.0.0 | 1.0.0 | 1.0.0 |
| **pg_partman** | ✗ | ✗ | ✗ | ✗ | 4.7.4 | 5.4.3 | ✗ | 5.4.3 | 5.4.3 | 5.4.3 | 5.5.0 |
| **pg_cron** | ✗ | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 |
| **pg_repack** | 1.3.4 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 |
| **pglogical** | ✗ | 2.4.6 | 2.4.6 | 2.4.6 | 2.4.6 | 2.4.6 | 2.4.6 | 2.4.6 | 2.4.6 | 2.4.6 | 2.4.8 |
| **pgaudit** | ✗ | 1.2.4 | 1.3.4 | 1.4.3 | 1.5.3 | 1.6.3 | 1.7.1 | 16.1 | 17.1 | 18.0 | 19.0 |
| **orafce** | 3.3 | 3.25 | 4.16 | 4.16 | 4.16 | 4.16 | 4.16 | 4.16 | 4.16 | 4.16 | 4.16 |
| **pgtap** | 0.97.0 | 1.3.4 | 1.3.4 | 1.3.4 | 1.3.4 | 1.3.4 | 1.3.4 | 1.3.4 | 1.3.4 | 1.3.4 | 1.3.4 |
| **hypopg** | ✗ | 1.4.2 | 1.4.2 | 1.4.2 | 1.4.2 | 1.4.2 | 1.4.2 | 1.4.2 | 1.4.2 | 1.4.2 | 1.4.3 |
| **address_standardizer** | 2.3.1 | ✗ | ✗ | ✗ | 3.6.3 | 3.6.3 | ✗ | 3.6.3 | 3.6.3 | 3.6.3 | 3.6.4 |
| **pg_surgery** | ✗ | ✗ | ✗ | ✗ | ✗ | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| **pg_walinspect** | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | 1.0 | 1.1 | 1.1 | 1.1 | 1.1 |
| **pg_logicalinspect** | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | 1.0 | 1.0 |
| **hstore** | 1.4 | 1.4 | 1.5 | 1.6 | 1.7 | 1.8 | 1.8 | 1.8 | 1.8 | 1.8 | 1.8 |
| **intarray** | 1.2 | 1.2 | 1.2 | 1.2 | 1.3 | 1.5 | 1.5 | 1.5 | 1.5 | 1.5 | 1.5 |
| **ltree** | 1.1 | 1.1 | 1.1 | 1.1 | 1.2 | 1.2 | 1.2 | 1.2 | 1.3 | 1.3 | 1.3 |
| **pg_trgm** | 1.3 | 1.3 | 1.4 | 1.4 | 1.5 | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 |
| **pgcrypto** | 1.3 | 1.3 | 1.3 | 1.3 | 1.3 | 1.3 | 1.3 | 1.3 | 1.3 | 1.4 | 1.4 |
| **uuid-ossp** | 1.1 | 1.1 | 1.1 | 1.1 | ✗ | ✗ | 1.1 | ✗ | ✗ | ✗ | 1.1 |
| **tablefunc** | 1.0 | 1.0 | 1.0 | 1.0 | ✗ | ✗ | 1.0 | ✗ | ✗ | ✗ | 1.0 |
| **bloom** | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| **btree_gin** | 1.0 | 1.2 | 1.3 | 1.3 | 1.3 | 1.3 | 1.3 | 1.3 | 1.3 | 1.3 | 1.4 |
| **btree_gist** | 1.2 | 1.5 | 1.5 | 1.5 | 1.5 | 1.6 | 1.7 | 1.7 | 1.7 | 1.8 | 1.9 |
| **citext** | 1.3 | 1.4 | 1.5 | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 | 1.6 | 1.8 | 1.8 |
| **cube** | 1.2 | 1.2 | 1.4 | 1.4 | 1.4 | 1.5 | 1.5 | 1.5 | 1.5 | 1.5 | 1.5 |
| **fuzzystrmatch** | 1.1 | 1.1 | 1.1 | 1.1 | 1.1 | 1.1 | 1.1 | 1.2 | 1.2 | 1.2 | 1.2 |
| **pg_stat_statements** | 1.4 | 1.6 | 1.6 | 1.7 | 1.8 | 1.9 | 1.10 | 1.10 | 1.11 | 1.12 | 1.13 |
| **amcheck** | ✗ | 1.0 | 1.1 | 1.2 | 1.2 | 1.3 | 1.3 | 1.3 | 1.4 | 1.5 | 1.5 |
| **pageinspect** | 1.5 | 1.6 | 1.7 | 1.7 | 1.8 | 1.9 | 1.11 | 1.12 | 1.12 | 1.13 | 1.13 |

### PG19 说明

PG19 的部分扩展在 PGDG 仓库中尚未提供，存在以下限制：

- **wal2json**: PGDG 尚未提供 `postgresql-19-wal2json` 包
- **TimescaleDB**: 尚未支持 PG19，未安装

### 架构说明

PGDG (PostgreSQL Global Development Group) APT 仓库仅提供以下架构的扩展包：

- **amd64** / **arm64** / **ppc64le**

因此不支持以下架构：

- **s390x**: PGDG 无此架构的扩展包，已从 PG12/13 中移除
- **i386 (386)**: PGDG 于 2024 年 7 月移除 i386 支持，已从 PG14-18 中移除
- **arm (armv7)**: 仅 PG9 基础镜像支持且无 PGDG 扩展包，仅安装 Debian 官方仓库中可用的扩展

### 扩展说明

- **PostGIS**: 地理空间数据支持（PG9 为 postgis-2.3，PG12+ 为 postgis-3）
- **pgvector**: 向量搜索（PG12+；PG15–19 为 1.0.0，PG13/14 为 0.8.7，PG12 为 0.7.4）
- **pg_cron**: 定时任务（PG10+）
- **pg_repack**: 在线重建表/索引
- **pglogical**: 逻辑复制（PG10+）
- **pgaudit**: 审计日志（PG10+）
- **orafce**: Oracle 兼容函数
- **pgtap**: 数据库测试框架
- **hypopg**: 虚拟索引（PG10+）
- **pgrouting**: 路径规划（PG9, PG12+）
- **PGroonga**: 多语言全文检索（基于 Groonga；PG12、PG14–18，附 TokenMecab / TokenFilterStem 插件）
- **pg_jsonschema**: JSONB 的 JSON Schema 校验（PG14–18；上游 GitHub Release .deb，仅 amd64/arm64）
- **pg_partman**: 分区管理（PG12+）
- **address_standardizer**: 地址标准化（PG12+）
- **pg_surgery**: 损坏数据修复（PG14+）
- **pg_walinspect**: WAL 日志检查（PG15+）
- **pg_logicalinspect**: 逻辑复制检查（PG18+）
- **hstore**: 键值存储
- **intarray**: 整数数组操作
- **ltree**: 层次结构数据
- **pg_trgm**: 模糊文本匹配
- **pgcrypto**: 加密函数
- **uuid-ossp**: UUID 生成
- **tablefunc**: 表函数（crosstab 等）
- **bloom**: 布隆过滤器索引
- **btree_gin / btree_gist**: 复合索引支持
- **citext**: 大小写不敏感文本
- **cube**: 多维立方体数据
- **fuzzystrmatch**: 模糊字符串匹配
- **pg_stat_statements**: SQL 执行统计
- **amcheck**: 索引完整性检查
- **pageinspect**: 页面级检查

### 推送地址

- **Docker Hub**: `vistart/postgres-exts`
- **阿里云（上海）**: `registry.cn-shanghai.aliyuncs.com/vistart_public/postgres-exts`
- **阿里云（美西）**: `registry.us-west-1.aliyuncs.com/vistart_public/postgres-exts`

### TimescaleDB 衍生镜像（仅 amd64）

独立于上面的多架构 `postgres-exts-N` 镜像族，以 `vistart/postgres-exts:<N>` 为基础镜像，仅追加 TimescaleDB。
现有 `postgres-exts-N` 镜像定义与 tag 保持不变（仍为多架构、不含 timescaledb 预加载）。

| PG 版本 | TimescaleDB 包 | 架构 | Docker Hub | 阿里云（上海） |
|---------|----------------|------|------------|----------------|
| 15 | `timescaledb-2-postgresql-15` | linux/amd64 | `vistart/postgres-exts-ts:15` | `registry.cn-shanghai.aliyuncs.com/vistart_public/postgres-exts-ts:15` |
| 16 | `timescaledb-2-postgresql-16` | linux/amd64 | `vistart/postgres-exts-ts:16` | `registry.cn-shanghai.aliyuncs.com/vistart_public/postgres-exts-ts:16` |
| 17 | `timescaledb-2-postgresql-17` | linux/amd64 | `vistart/postgres-exts-ts:17` | `registry.cn-shanghai.aliyuncs.com/vistart_public/postgres-exts-ts:17` |
| 18 | `timescaledb-2-postgresql-18` | linux/amd64 | `vistart/postgres-exts-ts:18` | `registry.cn-shanghai.aliyuncs.com/vistart_public/postgres-exts-ts:18` |

- **版本矩阵**：上游 packagecloud 的 Debian `trixie` 仓库只为 PG15–18 提供
  `timescaledb-2-postgresql-<N>` 包；PG19 尚未打包，PG14 及更早版本不支持，故不构建这些版本。
  （上游同样提供 arm64 包，但本镜像族按约定只构建 `linux/amd64`。）
- **安装策略**：TimescaleDB 单独 best-effort 安装，失败只告警，不影响基础镜像的其它扩展。
- **配置策略**：脚本从基础镜像现有的 `shared_preload_libraries` 读取原值，再追加 `timescaledb`，
  不硬编码覆盖 `pg_stat_statements,pg_cron,auto_explain,pgaudit`；库文件缺失时不会改动配置。
- **构建**：`postgres-timescaledb/<N>/Dockerfile`，CI job 为 `postgres.yml` 中的
  `build-ts-15` … `build-ts-18`（push 到 `postgres` 分支自动触发，platforms 固定 `linux/amd64`）。

```bash
docker pull vistart/postgres-exts-ts:18
docker run -d --name postgres18-ts -e POSTGRES_PASSWORD=secret vistart/postgres-exts-ts:18
docker exec postgres18-ts psql -U postgres -d postgres -c "CREATE EXTENSION IF NOT EXISTS timescaledb;"
docker exec postgres18-ts psql -U postgres -d postgres -c "SHOW shared_preload_libraries;"
```

### 使用示例

```bash
# 从阿里云拉取 latest
docker pull registry.cn-shanghai.aliyuncs.com/vistart_public/postgres-exts:latest

# 从阿里云拉取指定版本
docker pull registry.cn-shanghai.aliyuncs.com/vistart_public/postgres-exts:16

# 从 Docker Hub 拉取
docker pull vistart/postgres-exts:16
```
