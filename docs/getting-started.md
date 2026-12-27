# Getting started with Arches-Dashboard

## Prerequisites

- Make and Docker, usable without sudo. `make setup` prepares the host.
- Node.js and npm for the local development and test targets.

## Build

```sh
make build     # Docker image
```

## Run

```sh
make run       # container, port 3010 by default
make stop
make install && make dev   # local development server
```

## Test

```sh
make install
make test      # Vitest
make lint      # ESLint
```

## Troubleshooting

- The API address defaults to `http://localhost:8080`; override it with `NEXT_PUBLIC_PLATFORM_SERVER`.
- Arches-Server in this workspace exposes no REST API, so live data may be unavailable.
