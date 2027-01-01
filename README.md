# Arches-Dashboard

Web front end for Arches-Server.

Operators use it in a browser to choose validation modules, start and stop runs, and read results and logs. It is a Next.js application in `webui/`, written in TypeScript with React, TanStack Query, Recharts and Tailwind CSS.

## Features

- Four run modes: one-shot, monitoring, event and long-run
- Module catalogue with the tests and settings of each module
- Run history with filters, run details and a live run page
- Logs with filters and a live tail
- Modules and tests switched on or off in a file, `data/config/test-plan.yaml`
- Chat about a run with a local Ollama model
- Settings for theme, density, charts, notifications and log retention
- Upload page for OTA bundles
- Module list shown even when the server is offline

## Status

- `make test` runs Vitest unit tests. They cover a few helper functions and the live run state, not the pages.
- Arches-Server has no REST API at present, only gRPC. The dashboard therefore has no live data and shows its built-in module list.
- The dashboard has no login, and the container listens on all network interfaces. Use it only on a trusted network.
- The contract tests need a server with the REST API, so they cannot pass against the current Arches-Server.
- The name shown in the interface is Acadia unless you set it; see Configuration.
- The Reporting page is a placeholder.
- The OTA pages only upload a bundle. They do not start an update.
- No check against a real board is recorded.

## Quick start

You need Linux, Git, Make and Docker that your user can run without sudo. Builds need internet access for packages and fonts.

```sh
git clone https://github.com/soccentric-arches/Arches-Dashboard.git
cd Arches-Dashboard
make setup
make run
```

`make run` builds the image and starts it in the background. Open http://localhost:3010. Stop it with `make stop`.

For development, with Node.js 22 and npm installed:

```sh
make install
make dev
```

The development server is at http://localhost:3000.

## Configuration

| Variable | Purpose (default) |
| --- | --- |
| `NEXT_PUBLIC_PLATFORM_SERVER` | Address of Arches-Server as the browser sees it (`http://localhost:8080`) |
| `NEXT_PUBLIC_PLATFORM_NAME` | Name shown in the interface (`Acadia`; set it to `Arches`) |
| `NEXT_PUBLIC_PLATFORM_SLUG` | Short name used for stored data (`acadia`; set it to `arches`) |

These values are fixed when the application is built. Put them in `webui/.env.local`, which Git ignores, before `make dev` or `make build`:

```sh
NEXT_PUBLIC_PLATFORM_SERVER=http://192.168.1.20:8080
NEXT_PUBLIC_PLATFORM_NAME=Arches
NEXT_PUBLIC_PLATFORM_SLUG=arches
```

The choice of modules and tests is kept in `data/config/test-plan.yaml`. Everything is off by default. Change it in the interface, or edit the file and use the Reload button. `CONFIG_DIR` sets another directory. `make run` mounts `data/config` and `data/logs` into the container.

Display preferences are kept in the browser.

The AI page calls Ollama at `http://localhost:11434` from the browser, with the models `nemotron3:33b` and `nomic-embed-text`. These are fixed in the code. The rest of the dashboard works without Ollama.

## Pages

| Route | Contents |
| --- | --- |
| `/dashboard` | Overview |
| `/modules`, `/modules/[moduleId]` | Module list, and the tests and results of one module |
| `/runs`, `/runs/[runId]` | Run history and details |
| `/runs/[runId]/live` | Live results of a run |
| `/logs` | Logs |
| `/ai-llm` | Chat about a run |
| `/reporting` | Placeholder |
| `/settings`, `/settings/general` | Preferences and retention |
| `/settings/ota-host`, `/settings/ota-device` | OTA bundle upload |

Keyboard: Space starts or stops a run, 1 to 4 choose the mode, Ctrl+K searches modules, `[` and `]` fold the sidebar, and `?` shows help.

## Commands

| Command | What it does |
| --- | --- |
| `make setup` | Check Docker and install buildx for your user |
| `make install` | Install npm packages |
| `make dev` | Start the development server on port 3000 |
| `make run`, `make stop` | Build and start the container, or stop it |
| `make build` | Build the `arches-dashboard` image |
| `make docker-run`, `make docker-stop` | Start or remove the container |
| `make docker-logs`, `make docker-shell` | Follow its log, or open a shell in it |
| `make docker-logs-save` | Append the container log to a file in `data/logs/` |
| `make test`, `make lint` | Run Vitest or ESLint (needs `make install`) |
| `make docker-test`, `make docker-lint` | The same in a Node.js 22 container |
| `make ci` | Run the pipeline stages from `.basecamp.yml` |
| `make clean`, `make docker-clean` | Remove build output, or the image |
| `make help` | List all targets |

## Testing

```sh
make install
make test
make lint
cd webui && npm run type-check
```

`contract-tests/` checks the REST API of a running server. It needs `uv`. The variable keeps the Acadia name:

```sh
ACADIA_SERVER_URL=http://localhost:8080 make -C contract-tests test
```

## Repository layout

| Path | Contents |
| --- | --- |
| `webui/app/` | Pages |
| `webui/components/` | Interface components |
| `webui/lib/` | API client, module catalogue and helpers |
| `webui/state/` | Shared state |
| `contract-tests/` | Python tests of the server API |
| `data/` | Test plan and logs |
| `docker/` | Dockerfile and container targets |
| `docs/` | Overview, getting started and diagram |

## How it fits

![How Arches-Dashboard fits in](docs/diagrams/system.drawio.svg)

The interface is written for a REST and server-sent events API of Arches-Server. The current Arches-Server serves only gRPC, so the diagram shows no confirmed connection.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
