# CLI Reference

The `crawler` binary provides subcommands for running the worker and master services and printing version info.

## `crawler worker`
Run a worker process that executes crawl tasks and serves gRPC + HTTP-Gateway.

Flags:
- `--id string` – set worker id; defaults to timestamp or derived from `--podip`
- `--podip string` – IP used to derive a stable numeric id
- `--http string` – HTTP listen address for the HTTP-Gateway (default `:8080`)
- `--grpc string` – gRPC listen address (default `:9090`)
- `--pprof string` – pprof address (default `:9981`)
- `--cluster bool` – run in clustered mode (default `true`)

Examples:
```bash
./crawler worker \
  --http :8080 \
  --grpc :9090 \
  --pprof :9981 \
  --cluster=true
```

Configuration is loaded from `config.toml`. See `docs/README.md` for details.

## `crawler master`
Run the master process that manages resources and proxies HTTP to its gRPC API.

Flags:
- `--id string` – master id; defaults to timestamp or derived from `--podip`
- `--config string` – path to config file (default `config.toml`)
- `--http string` – HTTP listen address (default `:8081`)
- `--grpc string` – gRPC listen address (default `:9091`)
- `--pprof string` – pprof address (default `:9981`)
- `--podip string` – IP used to derive a stable numeric id

Examples:
```bash
./crawler master \
  --config ./config.toml \
  --http :8081 \
  --grpc :9091 \
  --pprof :9981
```

## `crawler version`
Print build/version information.

```bash
./crawler version
```