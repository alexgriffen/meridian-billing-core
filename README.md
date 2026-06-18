# meridian-billing-core

> Part of the [Meridian](https://github.com/alexgriffen/meridian) billing & revenue platform — split out as its own repository.

Pure proration / tax / rounding logic. No I/O — the math behind every invoice.

**Type:** package · **Owner:** @billing-core

## Depends on

Imports the following Meridian packages (cross-repo edges):

- [`@meridian/shared-types`](https://github.com/alexgriffen/meridian-shared-types)

## Depended on by

- [`meridian-billing-engine`](https://github.com/alexgriffen/meridian-billing-engine)

## Development

This repository is consumed as a git submodule of the [`meridian`](https://github.com/alexgriffen/meridian) umbrella repo,
which provides the pnpm workspace, Postgres, migrations, and docker-compose to run it end to end:

```bash
git clone --recurse-submodules https://github.com/alexgriffen/meridian
cd meridian && docker compose up --build
```
