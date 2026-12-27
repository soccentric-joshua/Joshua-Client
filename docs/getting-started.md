# Getting started with Joshua-Client

## Prerequisites

- Docker usable without sudo, and GNU Make.
- Joshua-HAL checked out as a sibling (`../Joshua-HAL`).

## Build

```bash
make setup
make build
```

## Run

```bash
make run-a     # deploy to IP_A and run the built binaries over SSH
```

On an installed device: `joshua-client --config /etc/joshua/client.conf`.

## Test

```bash
make test      # ctest in Docker (ARM64 via QEMU)
```

## Troubleshooting

- gRPC connection fails: check `server_address` in `/etc/joshua/client.conf` and that Joshua-Server is reachable.
- Spool database locked: stop the other `joshua-client` instance.
- Port 50052 in use: change `hal_service_port`.
- `run.sh` fails `bash -n` (collapsed line breaks).
