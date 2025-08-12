# Crawler Project Documentation

This documentation covers all public APIs, functions, and components of the distributed crawler project. It includes CLI usage, library APIs, configuration, and examples.

- Overview
- Quickstart
- Installation
- Configuration
- CLI
- Packages & APIs
- Examples

## Overview
This project provides a distributed web crawler with a worker/master architecture, rate limiting, pluggable fetchers and storages, and gRPC + HTTP-Gateway services for control and integration.

## Quickstart

- Build:
```bash
go build ./...
```

- Run worker:
```bash
./crawler worker --http :8080 --grpc :9090 --pprof :9981 --cluster=true
```

- Run master:
```bash
./crawler master --http :8081 --grpc :9091 --pprof :9981 --config config.toml
```

- Print version:
```bash
./crawler version
```

## Installation

```bash
go mod download
go build -o crawler ./
```

## Configuration
See `config.toml` for full example and default values picked in the code.

Key sections:
- `logLevel`: zap log level (e.g., debug, info).
- `Tasks`: array of seed tasks with fields `Name`, `WaitTime`, `Reload`, `MaxDepth`, `Fetcher`, `Limits`, `Cookie`.
- `[fetcher]`: proxy list and timeout.
- `[storage]`: SQL DSN.
- `[GRPCServer]` and `[MasterServer]`: micro service registration and addresses.

Example:
```toml
logLevel = "debug"

[fetcher]
proxy = ["http://127.0.0.1:8888"]
timeout = 3000

[storage]
sqlURL = "root:password@tcp(127.0.0.1:3306)/crawler?charset=utf8"

[GRPCServer]
HTTPListenAddress = ":8080"
GRPCListenAddress = ":9090"
RegistryAddress = "127.0.0.1:2379"
RegisterTTL = 60
RegisterInterval = 15
ClientTimeOut = 10
Name = "go.micro.server.worker"

[MasterServer]
RegistryAddress = "127.0.0.1:2379"
RegisterTTL = 60
RegisterInterval = 15
ClientTimeOut = 10
Name = "go.micro.server.master"
```

## CLI
See `docs/cli.md` for full usage. Top-level commands:
- `crawler worker` – start the worker service
- `crawler master` – start the master service
- `crawler version` – print version info

## Packages & APIs
- `engine`: crawler orchestrator, scheduler, and task store. See `docs/engine.md`.
- `spider`: core crawling types (Task, Request, RuleTree, Context). See `docs/spider.md`.
- `limiter`: rate limiting utilities. See `docs/limiter.md`.
- `log`: logging utilities based on zap. See `docs/log.md`.
- `proxy`: proxy switcher helper. See `docs/proxy.md`.
- `sqldb`: SQL DB helpers. See `docs/sqldb.md`.
- `storage/sqlstorage`: SQL-backed storage implementation. See `docs/storage-sqlstorage.md`.
- `generator`: helper for generating unique IDs from IP. See `docs/generator.md`.
- `extensions`: utility helpers (e.g., random UA). See `docs/extensions.md`.
- `proto/crawler` and `proto/greeter`: gRPC and HTTP-Gateway APIs. See `docs/proto.md`.
- `version`: build version helpers. See `docs/version.md`.

## Examples
- Minimal code to create and run an engine with a simple rule:
```go
package main

import (
    "github.com/dreamerjackson/crawler/engine"
    "github.com/dreamerjackson/crawler/spider"
    "go.uber.org/zap"
)

func main() {
    logger, _ := zap.NewDevelopment()

    // Define a simple task and rule
    t := spider.NewTask(
        spider.WithName("example"),
        spider.WithReload(true),
    )
    t.Rule = spider.RuleTree{
        Root: func() ([]*spider.Request, error) {
            return []*spider.Request{{
                URL:      "https://example.com",
                Method:   "GET",
                RuleName: "parse",
            }}, nil
        },
        Trunk: map[string]*spider.Rule{
            "parse": {ParseFunc: func(ctx *spider.Context) (spider.ParseResult, error) {
                // Process ctx.Body ...
                ctx.Output(map[string]interface{}{ "ok": true })
                return spider.ParseResult{}, nil
            }},
        },
    }

    s, _ := engine.NewEngine(
        engine.WithLogger(logger),
        engine.WithSeeds([]*spider.Task{t}),
        engine.WithScheduler(engine.NewSchedule()),
    )

    go s.Run("worker-1", false)
    select {}
}
```

- CLI-driven run: see `docs/cli.md`.