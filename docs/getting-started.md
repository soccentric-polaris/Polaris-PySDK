# Getting started with Polaris-PySDK

## Prerequisites

uv and Python for local work, or Docker for `make build` and `make docker-test`. Regenerating bindings needs Polaris-HAL.

## Build

```bash
make setup
make build   # sdist and wheel, in Docker
```

## Run

Not applicable: this is a library. See the examples in `polaris-sdk/` and point them at a HalService (default port 50052).

## Test

```bash
make test
make lint
make typecheck
make gen-check
```

## Troubleshooting

- Some docstrings still say "Acadia".
