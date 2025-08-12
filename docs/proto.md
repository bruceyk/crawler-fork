# gRPC and HTTP-Gateway APIs

This project exposes gRPC services with an HTTP-Gateway proxy.

## Service: `CrawlerMaster` (package `proto/crawler`)

Methods:
- `AddResource(ResourceSpec) returns (NodeSpec)`
- `DeleteResource(ResourceSpec) returns (google.protobuf.Empty)`

Generated client interfaces:
- `CrawlerMasterClient`
- `CrawlerMasterService` (go-micro)

HTTP-Gateway registration helpers:
- `RegisterCrawlerMasterGwFromEndpoint(ctx, mux, endpoint, opts)`
- `RegisterCrawlerMasterGw(ctx, mux, conn)`

### Messages
- `ResourceSpec { id, name, assigned_node, creation_time }`
- `NodeSpec { id, Address }`

### Example (HTTP-Gateway request)
Assuming the master HTTP endpoint is at `http://localhost:8081` and proxies to gRPC `:9091`.

```bash
# Add resource
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{"id":"res-1","name":"seed-task"}' \
  http://localhost:8081/v1/CrawlerMaster/AddResource

# Delete resource
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{"id":"res-1"}' \
  http://localhost:8081/v1/CrawlerMaster/DeleteResource
```

## Service: `Greeter` (package `proto/greeter`)

Methods:
- `Hello(Request) returns (Response)`

HTTP-Gateway registration helpers:
- `RegisterGreeterGwFromEndpoint(ctx, mux, endpoint, opts)`

### Messages
- `Request { name }`
- `Response { greeting }`

### Example (HTTP-Gateway request)
Assuming the worker HTTP endpoint is at `http://localhost:8080` and proxies to gRPC `:9090`.

```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{"name":"world"}' \
  http://localhost:8080/v1/Greeter/Hello
```