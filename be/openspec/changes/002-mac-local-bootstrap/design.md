# Design: Mac Local Bootstrap

## Entry

```bash
cd be
make mac-start
```

`make mac-start` delegates to:

```bash
./scripts/ops/mac_local_start.sh
```

## Checks

The script verifies:

- macOS
- Xcode Command Line Tools
- Homebrew
- Go
- Node.js and npm
- Docker engine readiness (Docker Desktop, colima, or any engine where `docker info` succeeds)
- required local ports, skipping ports owned by the running be_ads stack (`be-ads-*` containers, `run/bi-api.pid`)

## Startup Flow

```text
dependency checks
  -> npm ci under ../fe
  -> make up
  -> wait for GET /healthz
  -> make verify
  -> print URLs and next commands
```

## Options

- `--no-install`: fail instead of installing missing brew packages.
- `--skip-verify`: start only.
- `--check-only`: validate local dependencies without starting.
- `--reset`: run `make down` before startup.

## Environment

- `DOCKER_WAIT_SECONDS=180`: seconds to wait for the docker engine.
- `VERIFY_DATE_FROM` / `VERIFY_DATE_TO`: override the insight window used by `make verify` (default today-30 to today+1).

