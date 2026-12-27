# Joshua-Client

## Overview

C++17 agent that runs hardware tests on a Joshua target and reports results. It builds with CMake and Ninja inside Docker for ARM64 and runs on the device as a systemd service.

## How it fits

![How Joshua-Client fits in](docs/diagrams/system.drawio.svg)

It streams to Joshua-Server over gRPC and serves a `HalService` gRPC endpoint that Joshua-PySDK calls. It builds against Joshua-HAL, checked out beside it, and meta-joshua builds it into the image.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
