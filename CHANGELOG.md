# Changelog

All notable changes to the HAPI Write App (HWA) are documented in this file. The version is `HWA_VERSION` in `hdx_hwa/config/version.py`, and each release is tagged with it.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). From 0.2.7, each entry starts with what a deployment needs to know: the hapi-schema version, whether `alembic upgrade head` changes the database, and how to roll back.

The entries before 0.2.7 are shorter. They were written later from the [GitHub releases](https://github.com/OCHA-DAP/hdx-hapi-write-app/releases) and the differences between the tags, and don't say how to roll back. 0.0.1 and 0.0.2 are tags without a GitHub release.

## 0.2.8

- hapi-schema: 0.9.19
- Migration: none. The alembic head stays `1ea928a90784`.
- Rollback: redeploy 0.2.7.
- SQLAlchemy: not pinned. A new image installs the latest release, 2.1.9 when this was written, which is the version hapi-schema 0.9.19 is tested with.

### Added

- `CHANGELOG.md`, with entries back to 0.0.1.
- `CLAUDE.md`, which points AI assistants to `CONTRIBUTING.md` and tells them not to commit.

### Changed

- hapi-schema 0.9.18 → 0.9.19. It only loosens the `mpi_product_constraint` check on the `poverty_rate` table, which HWA doesn't manage, so there is no migration.
- python-dateutil 2.9 → 4.0, slack-sdk 3.45 → 3.48, alembic 1.20.0 → 1.20.1 (Dependabot #164, #167, #157).
- pytest 9.1 → 9.2, ruff 0.16 → 0.17.6 (Dependabot #162, #168).
- `CONTRIBUTING.md`: how to decide whether a hapi-schema upgrade needs a migration, applying Dependabot PRs together, rules for branches, commits and pull requests, and the changelog step.

## 0.2.7

- hapi-schema: 0.9.18
- Migration: `1ea928a90784`, from `2ee49c67b525`.
- Rollback: with the 0.2.7 image, run `alembic downgrade 2ee49c67b525`, then deploy 0.2.6. The 0.2.6 image doesn't have this migration, so it can't run the downgrade. `is_hxl` comes back as `false` in every row; the old values are lost.
- SQLAlchemy: not pinned. The 0.2.7 CI run installed 2.1.3.

### Removed

- The `is_hxl` column of `resource_vat`, following hapi-schema 0.9.18.

### Changed

- hapi-schema 0.9.17 → 0.9.18.
- Docker base image: Python 3.12 → 3.14.
- python-json-logger 4.0 → 4.2, psycopg2 2.9.10 → 2.9.13, requests 2.32 → 2.34, slack-sdk 3.36 → 3.45, alembic 1.16 → 1.20.
- pytest 8.4 → 9.1, pytest-cov 7.0 → 7.1, ruff 0.13 → 0.16.
- `logging.conf` uses `pythonjsonlogger.json.JsonFormatter`, the formatter's module path in python-json-logger 4.
- CI runs the tests in an image built from the branch's `Dockerfile`, and the linter installs ruff from `dev-requirements.txt`.
- `CONTRIBUTING.md` rewritten: setup, migrations, dependency and hapi-schema upgrades, and CI.

### Fixed

- `docker/docker-compose.yml` set `HAPI_DB_HOST` from `HAPI_DB_NAME`.

## 0.2.6

- hapi-schema: 0.9.17
- Migration: `2ee49c67b525`, from `18ec0e988794`. `funding_vat.appeal_code` goes from 32 to 64 characters.

### Changed

- hapi-schema 0.9.16 → 0.9.17.

## 0.2.5

- hapi-schema: 0.9.16
- Migration: none.

### Changed

- hapi-schema 0.9.15 → 0.9.16.
- python-json-logger 3.3 → 4.0, requests 2.32.3 → 2.32.5, slack-sdk 3.35 → 3.36, alembic 1.15 → 1.16.
- pytest 8.3 → 8.4, pytest-cov 6.0 → 7.0, ruff 0.11 → 0.13.

## 0.2.4

- hapi-schema: 0.9.15. The GitHub release is titled "schema upgrade to 0.9.14", but the tag installs 0.9.15.
- Migrations: `72d2efa4027d`, `0a84c302c248` and `18ec0e988794`, from `47ec461dd69b`.

### Added

- The `rainfall_vat` table (hapi-schema 0.9.11).

### Changed

- hapi-schema 0.9.10 → 0.9.15.
- `funding_vat`: `reference_period_start` is part of the primary key, and `appeal_type` goes from 32 to 64 characters.
- `lat` and `lon` in `wfp_market_vat` and `food_price_vat` can be null.
- python-json-logger 2.0 → 3.3, slack-sdk 3.33 → 3.35, alembic 1.14 → 1.15.
- pytest 8.3.3 → 8.3.5, ruff 0.7 → 0.11.

### Fixed

- Empty values in `Numeric` and `Float` columns of a patch are stored as `NULL`, as for `Integer` and `Decimal` since 0.2.3.

## 0.2.3

- hapi-schema: 0.9.10
- Migration: none.

### Fixed

- Empty values in `Decimal` columns of a patch, for example in funding, are stored as `NULL` instead of failing the insert.

## 0.2.2

- hapi-schema: 0.9.10
- Migrations: `71a8a3d98933` and `47ec461dd69b`, from `2f625bfc45a7`.

### Changed

- hapi-schema 0.9.6 → 0.9.10.
- `wfp_market_vat` gets an `admin_level` column.
- `reference_period_end` is required in most `*_vat` tables.
- Can be null: `reference_period_start` in `admin1_vat` and `location_vat`; `appeal_type`, `requirements_usd` and `funding_pct` in `funding_vat`; `intensity_of_deprivation` in `poverty_rate_vat`.
- psycopg2 2.9.7 → 2.9.10, requests 2.31 → 2.32, slack-sdk 3.28 → 3.33, alembic 1.12 → 1.14.
- pytest 7.4 → 8.3, pytest-cov 4.1 → 6.0, ruff 0.3 → 0.7.

## 0.2.1

- hapi-schema: 0.9.6
- Migration: `2f625bfc45a7`, from `1aea8e675afa`.

### Changed

- hapi-schema 0.9.3 → 0.9.6.
- The subnational `*_vat` tables get an indexed `admin_level` column, set to `-1` in existing rows.
- `data_availability_vat` is dropped and recreated, empty, with an `id` primary key and an `admin_level` column.

## 0.2.0

- hapi-schema: 0.9.3
- Migration: `1aea8e675afa`, from `ed9e8cb917f4`. It deletes all rows of `humanitarian_needs_vat`.

### Changed

- hapi-schema 0.9.0 → 0.9.3.
- `humanitarian_needs_vat` replaces `gender`, `age_range`, `min_age`, `max_age`, `population_group` and `disabled_marker` with a free-form `category` column.

## 0.1.1

- hapi-schema: 0.9.0
- Migration: `ed9e8cb917f4`, from `0d68c20a0946`.

### Changed

- Recreates the primary keys that 0.1.0 dropped, now including `provider_admin1_name` and `provider_admin2_name`.

## 0.1.0

- hapi-schema: 0.9.0
- Migration: none new. 0.1.0 changes migration `0d68c20a0946` from 0.0.7 in place, so a database already upgraded with 0.0.7 doesn't get these changes from `alembic upgrade head`.

### Changed

- `0d68c20a0946` also drops the primary keys of the `conflict_event`, `food_security`, `humanitarian_needs`, `idps`, `operational_presence`, `population` and `poverty_rate` VATs, and adds `Producer` to the `pricetype` enum.

## 0.0.7

- hapi-schema: 0.9.0
- Migration: `0d68c20a0946`, from `2762198a212d`.

### Changed

- hapi-schema 0.8.17 → 0.9.0.
- The subnational `*_vat` tables get `provider_admin1_name` and `provider_admin2_name` columns (`poverty_rate_vat` only `provider_admin1_name`), set to `not set` in existing rows.

## 0.0.6

- hapi-schema: 0.8.17
- Migration: `2762198a212d`, from `ecca1ef814df`.

### Changed

- hapi-schema 0.8.16 → 0.8.17.
- `idps_vat` gets an `operation` column, `reporting_round` is required, and both are part of the primary key.

### Fixed

- HWA registers the `data_availability_vat`, `idps_vat` and `returnees_vat` models with SQLAlchemy, so patches can write to those tables.

## 0.0.5

- hapi-schema: 0.8.16
- Migration: `ecca1ef814df`, from `844d4f958348`.

### Added

- The `data_availability_vat`, `idps_vat` and `returnees_vat` tables.
- `HWA_VERSION` in `hdx_hwa/config/version.py`. The "Finished import process" log and Slack message include it.
- Dependabot opens weekly PRs for the pip requirements.

### Changed

- hapi-schema 0.8.14 → 0.8.16.
- `initialize_db.sh` also grants access to the sequences.

## 0.0.4

- hapi-schema: 0.8.14
- Migration: none.

### Changed

- CI uses Docker Compose v2, and `initialize_db.sh` takes the compose command from `DCOMPOSE`.

## 0.0.3

- hapi-schema: 0.8.14
- Migration: none.

### Changed

- Docker base image: `python:3-base` → `python:3.12-stable`.

## 0.0.2

- hapi-schema: 0.8.14
- Migration: `844d4f958348`, from `a3d008e15c82`.

### Changed

- hapi-schema 0.8.12 → 0.8.14.
- The `*_vat` tables that have a location get `has_hrp` and `in_gho` columns (`refugees_vat` gets them for both origin and asylum).

## 0.0.1

- hapi-schema: 0.8.12
- Migration: `a3d008e15c82` creates the `*_vat` tables and `patch`.

### Added

- First version.
