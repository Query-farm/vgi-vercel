<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Vercel Projects, Deployments and Build Logs in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-vercel/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-vercel/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-vercel/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-vercel?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/vercel/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-vercel</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A Vercel account or team as SQL, read-only, through the
[Vercel REST API](https://vercel.com/docs/rest-api): projects, deployments and their build
logs and checks, aliases, domains and DNS, environment variable **names**, Edge Config
stores, integrations, firewall rules, team members and the activity log. Deployments are
also exposed as `unified.runs`, so they `UNION ALL` with CI and orchestrator runs from the
other VGI workers.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/vercel/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'vercel' AS vercel (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-vercel'
);

-- The deployments columns (binds only; create a vercel secret and drop
-- LIMIT 0 for rows)
SELECT id, project, environment, state, branch, created_at
FROM vercel.main.deployments
LIMIT 0;

-- The unified.runs columns (binds only; create a vercel secret and drop
-- LIMIT 0 for rows)
SELECT orchestrator, run_id, pipeline, status, duration_seconds
FROM vercel.unified.runs
LIMIT 0;

-- Aliases, regions and function count of one deployment
SELECT id, state, aliases, regions, function_count
FROM vercel.main.deployment('dpl_web3');
```

## Documentation

- **[Orchard: Query Vercel Projects, Deployments and Build Logs](https://query.farm/products/orchard/connectors/vercel/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/vercel/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (state mapping, pushdown translation, paging, backoff)
make test-sql                  # test/sql/*.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
