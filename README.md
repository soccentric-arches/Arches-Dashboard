# Arches-Dashboard

## Overview

Arches-Dashboard is a Next.js operator console for Arches validation runs, with views for runs, live results, logs, modules, reporting and OTA settings. It runs in a browser, served from Node.js or a Docker container.

## How it fits

![How Arches-Dashboard fits in](docs/diagrams/system.drawio.svg)

The web UI is written to call a REST and server-sent events API (default `http://localhost:8080`) belonging to Arches-Server. The current Arches-Server code serves only gRPC, so the diagram shows no confirmed connection.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
